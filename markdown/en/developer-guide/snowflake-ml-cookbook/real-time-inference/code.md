# Real-time inference behind a stable gateway URL: code

Every file in the [Real-time inference behind a stable gateway URL](/developer-guide/snowflake-ml-cookbook/real-time-inference) recipe. To run the recipe, download [real-time-inference.zip](/static/samples/snowflake-ml-cookbook/real-time-inference.zip), unzip it, and run the scripts from the `real-time-inference/` folder as the recipe describes. Comments in the files that say “see README” refer to the [recipe page](/developer-guide/snowflake-ml-cookbook/real-time-inference); the zip includes it as `README.md`.

## `notebooks/`

### `notebooks/01_real_time_inference.ipynb`

Jupyter notebook, shown as Python with Markdown cells as comments.

Copy code

```
# %% [markdown]
# # Real-time inference behind a stable gateway URL
#
# Deploy two versions of a loan-default classifier from the **Model Registry** as **real-time inference
# services** on Snowpark Container Services, with **Auto-Capture** logging every request and response.
# Call the services from **SQL** and **Python**, put a **gateway** in front of both, call it over **REST**,
# reroute all traffic to V2 without changing the URL, and read the captured requests.
#
# Before you run it:
#
# 1. Run `sql/01_setup.sql` and `sql/02_data.sql` as described in the recipe README.
# 2. In a separate terminal, outside any coding-agent session, run `sql/03_client_pat.sql` and export
#    the token it prints as `COOKBOOK_INFERENCE_PAT` in the environment that starts Jupyter. Steps 8
#    and 9 need it.
# 3. Run the notebook locally (Jupyter or VS Code) after `pip install -r requirements.txt`, with a
#    Snowflake connection for your own user (for example
#    `SNOWFLAKE_DEFAULT_CONNECTION_NAME=<your connection>`), from the same network address that
#    `sql/01` allowed for the service user.
#
# Step 4 starts two services with `min_instances=1`, so they bill until `sql/99_teardown.sql` drops them.

# %%
import pandas as pd
import xgboost as xgb
from sklearn.metrics import roc_auc_score
from snowflake.ml.registry import Registry
from snowflake.snowpark import Session

# %% [markdown]
# ## Configuration
#
# Object names match the SQL scripts and are fixed. The two versions differ only in their
# hyperparameters, so V2 stands in for a retrained challenger.

# %%
DATABASE = "COOKBOOK_REAL_TIME_INFERENCE"
SCHEMA = "ML"
ROLE = "COOKBOOK_REAL_TIME_INFERENCE_ADMIN"
WAREHOUSE = "COOKBOOK_REAL_TIME_INFERENCE_WH"
COMPUTE_POOL = "COOKBOOK_REAL_TIME_INFERENCE_POOL"

SOURCE_TABLE = f"{DATABASE}.{SCHEMA}.LOAN_APPLICATIONS"
LABEL_COL = "IS_DEFAULT"
ID_COL = "LOAN_ID"
TEST_PCT = 20

MODEL_NAME = "LOAN_DEFAULT_ONLINE"
VERSIONS = {
    "V1": {"n_estimators": 100, "max_depth": 3, "learning_rate": 0.1},
    "V2": {"n_estimators": 250, "max_depth": 5, "learning_rate": 0.05},
}
SERVICES = {"V1": "LOAN_DEFAULT_V1_SVC", "V2": "LOAN_DEFAULT_V2_SVC"}

# %% [markdown]
# ## Step 1: Connect to Snowflake
#
# Inside a Snowflake Notebook the active session is reused. Locally, `Session.builder.getOrCreate()`
# reads your connection from `~/.snowflake/connections.toml` (set `SNOWFLAKE_DEFAULT_CONNECTION_NAME`
# to choose one). No credentials live in the notebook. The session then switches to the recipe role,
# warehouse, and schema.

# %%
try:
    from snowflake.snowpark.context import get_active_session

    session = get_active_session()
except Exception:
    session = Session.builder.getOrCreate()

session.use_role(ROLE)
session.use_warehouse(WAREHOUSE)
session.use_schema(f"{DATABASE}.{SCHEMA}")
print(session.sql("SELECT CURRENT_ROLE(), CURRENT_WAREHOUSE(), CURRENT_SCHEMA()").collect()[0])

# %% [markdown]
# ## Step 2: Train two model versions
#
# Both versions train locally on the same deterministic hash split of `LOAN_ID`. Any model the Model
# Registry can log works the same way from here on.

# %%
df = session.table(SOURCE_TABLE).to_pandas()
is_test = (pd.util.hash_pandas_object(df[ID_COL], index=False) % 100) < TEST_PCT
FEATURES = [c for c in df.columns if c not in (ID_COL, LABEL_COL)]
train, test = df[~is_test], df[is_test]

models = {}
for version, params in VERSIONS.items():
    model = xgb.XGBClassifier(**params, tree_method="hist", n_jobs=-1)
    model.fit(train[FEATURES], train[LABEL_COL])
    auc = roc_auc_score(test[LABEL_COL], model.predict_proba(test[FEATURES])[:, 1])
    models[version] = (model, auc)
    print(f"{version}: hold-out ROC AUC {auc:.4f}")

# %% [markdown]
# ## Step 3: Register both versions
#
# `target_platforms=["SNOWPARK_CONTAINER_SERVICES"]` logs each version for container serving. A model
# created now has an inference table, which Auto-Capture writes to. Models created before January 23,
# 2026 have none and must be cloned with `CREATE MODEL ... FROM MODEL` first.

# %%
registry = Registry(session=session, database_name=DATABASE, schema_name=SCHEMA)
shown = registry.show_models()
registered = not shown.empty and MODEL_NAME in shown["name"].tolist()
existing = {v.version_name for v in registry.get_model(MODEL_NAME).versions()} if registered else set()

for version, (model, auc) in models.items():
    if version in existing:
        print(f"{version} already registered")
        continue
    registry.log_model(
        model,
        model_name=MODEL_NAME,
        version_name=version,
        sample_input_data=train[FEATURES].head(100),
        metrics={"roc_auc": auc},
        target_platforms=["SNOWPARK_CONTAINER_SERVICES"],
        comment=f"Loan default classifier {version} for real-time inference",
    )
    print(f"Registered {MODEL_NAME} {version}")

model_ref = registry.get_model(MODEL_NAME)
print("Functions:", [f["name"] for f in model_ref.version("V1").show_functions()])

# %% [markdown]
# ## Step 4: Create one service per version, with Auto-Capture
#
# `create_service` builds a container image for the model (the first build takes about 10 minutes) and
# starts the service on the recipe's compute pool:
#
# - `ingress_enabled=True` creates a public HTTPS endpoint, which the gateway routes to.
# - `autocapture=True` logs every successful request and response to the model's inference table. The
#   setting is immutable: changing it means recreating the service.
# - `min_instances=1` keeps one instance running. With the default of 0, a service suspends after 30
#   idle minutes and the next request waits for it to resume.
#
# Calling it again for an existing service does nothing, so this cell is safe to rerun.

# %%
running = {s["name"] for s in session.sql(f"SHOW SERVICES IN SCHEMA {DATABASE}.{SCHEMA}").collect()}

for version, service in SERVICES.items():
    if service in running:
        print(f"{service} already exists")
        continue
    print(f"Creating {service} for {version} ...")
    model_ref.version(version).create_service(
        service_name=service,
        service_compute_pool=COMPUTE_POOL,
        ingress_enabled=True,
        min_instances=1,
        max_instances=1,
        autocapture=True,
    )
    print(f"{service} created")

# %%
for version in SERVICES:
    print(
        model_ref.version(version)
        .list_services()[["name", "status", "autocapture_enabled", "inference_endpoint"]]
        .to_string(index=False)
    )

# %% [markdown]
# ## Step 5: Call a service from SQL
#
# A model service is callable as `<service>!<method>(...)` with one argument per input column. Underscores
# stay in SQL method names; the result is an object with one key per output.

# %%
args = ", ".join(FEATURES)
session.sql(f"""
    SELECT {ID_COL}, {LABEL_COL},
           LOAN_DEFAULT_V1_SVC!PREDICT_PROBA({args}):output_feature_1::FLOAT AS v1_default_probability,
           LOAN_DEFAULT_V2_SVC!PREDICT_PROBA({args}):output_feature_1::FLOAT AS v2_default_probability
    FROM {SOURCE_TABLE}
    LIMIT 5
""").to_pandas().round(4)

# %% [markdown]
# ## Step 6: Call a service from Python
#
# `ModelVersion.run(..., service_name=...)` sends a pandas or Snowpark DataFrame to the service instead of
# running the model in a warehouse.

# %%
sample = test[FEATURES].head(5)
scored = model_ref.version("V2").run(sample, function_name="predict_proba", service_name=SERVICES["V2"])
scored[["output_feature_0", "output_feature_1"]].round(4)

# %% [markdown]
# ## Step 7: Put a gateway in front of both services
#
# A gateway gives clients one stable URL. Its hostname is allocated at creation and does not change for the
# lifetime of the gateway, while `ALTER GATEWAY` changes where requests go. This `traffic_split` gateway
# sends 80% of requests to V1 and 20% to V2. Model services expose one endpoint, named `inference`.
#
# Callers are authorized by `USAGE` on the gateway, so the client role needs no service role on the
# services behind it. The cell creates the gateway once and resets its split on reruns, so the hostname
# never changes; it then waits for a new gateway's hostname to finish provisioning.

# %%
import time

GATEWAY = "LOAN_DEFAULT_GATEWAY"

def gateway_spec(v1_weight: int, v2_weight: int) -> str:
    return f"""
spec:
  type: traffic_split
  split_type: custom
  targets:
  - type: endpoint
    value: {DATABASE}.{SCHEMA}.{SERVICES["V1"]}!inference
    weight: {v1_weight}
  - type: endpoint
    value: {DATABASE}.{SCHEMA}.{SERVICES["V2"]}!inference
    weight: {v2_weight}
"""

session.sql(f"CREATE GATEWAY IF NOT EXISTS {GATEWAY} FROM SPECIFICATION $${gateway_spec(80, 20)}$$").collect()
# A rerun keeps the same gateway (and hostname) and resets the split to 80/20.
session.sql(f"ALTER GATEWAY {GATEWAY} FROM SPECIFICATION $${gateway_spec(80, 20)}$$").collect()
session.sql(f"GRANT USAGE ON GATEWAY {GATEWAY} TO ROLE COOKBOOK_REAL_TIME_INFERENCE_CLIENT").collect()

# A new gateway's hostname takes a few minutes to provision. Until then,
# ingress_url holds a status message instead of a hostname.
for _ in range(40):
    gateway_host = session.sql(f"DESCRIBE GATEWAY {GATEWAY}").collect()[0]["ingress_url"]
    if gateway_host and " " not in gateway_host:
        break
    time.sleep(15)
else:
    raise TimeoutError(f"Gateway hostname not ready: {gateway_host}")
GATEWAY_URL = f"https://{gateway_host}/predict-proba"
print("Gateway URL:", GATEWAY_URL)

# %% [markdown]
# ## Step 8: Call the gateway over REST
#
# This is how an application outside Snowflake calls the model. The request uses the service user's
# programmatic access token from `sql/03_client_pat.sql`, which you issued in a separate terminal and
# exported as `COOKBOOK_INFERENCE_PAT`. The notebook reads it from the environment and never prints it.
#
# Each request uses the `dataframe_split` format and carries a `REQUEST_ID` in `extra_columns`. The model
# never sees that column, but Auto-Capture logs it, so captured predictions can be joined back to the
# caller's records. A new gateway can take about a minute to start routing, so the first calls retry.

# %%
import collections
import os
import time
import uuid

import requests

PAT = os.environ["COOKBOOK_INFERENCE_PAT"]
HEADERS = {"Authorization": f'Snowflake Token="{PAT}"', "Content-Type": "application/json"}
rows = test[FEATURES].sample(200, random_state=7).values.tolist()

def call_gateway(phase: str, n: int) -> collections.Counter:
    statuses = collections.Counter()
    latencies = []
    for i in range(n):
        payload = {
            "dataframe_split": {
                "index": [0],
                "columns": FEATURES + ["REQUEST_ID"],
                "data": [rows[i % len(rows)] + [f"{phase}-{uuid.uuid4().hex[:12]}"]],
            },
            "extra_columns": ["REQUEST_ID"],
        }
        for attempt in range(12):  # up to about two minutes for a new or changed gateway
            start = time.perf_counter()
            response = requests.post(GATEWAY_URL, json=payload, headers=HEADERS, timeout=60)
            if response.status_code == 200 or i > 0:
                break
            time.sleep(10)
        latencies.append((time.perf_counter() - start) * 1000)
        statuses[response.status_code] += 1
    latencies.sort()
    print(f"{phase}: {n} requests, status codes {dict(statuses)}, p50 latency {latencies[len(latencies) // 2]:.0f} ms")
    print("  last response:", response.text[:200])
    return statuses

_ = call_gateway("split", 100)

# %% [markdown]
# ## Step 9: Reroute all traffic to V2 behind the same URL
#
# Promoting V2 is one `ALTER GATEWAY`. The URL does not change, and V1 keeps running at 0% for a quick
# rollback. A target at 0% never receives failover traffic. Changes take effect within about a minute, so
# the cell waits before sending the next batch.

# %%
session.sql(f"ALTER GATEWAY {GATEWAY} FROM SPECIFICATION $${gateway_spec(0, 100)}$$").collect()
print("Spec now:", session.sql(f"DESCRIBE GATEWAY {GATEWAY}").collect()[0]["spec"])
assert session.sql(f"DESCRIBE GATEWAY {GATEWAY}").collect()[0]["ingress_url"] == gateway_host
time.sleep(90)
_ = call_gateway("reroute", 50)

# %% [markdown]
# ## Step 10: Read what Auto-Capture recorded
#
# `INFERENCE_TABLE` returns every successful request and response, with the model version that answered
# and the gateway it came through. The recipe role owns the model, which reading it requires. Captures can
# take a few minutes to appear, so the cell waits for the REST requests to show up.

# %%
CAPTURE_SQL = f"""
SELECT
  RESOURCE_ATTRIBUTES:"snow.model.version.name"::STRING                                   AS model_version,
  SPLIT_PART(RECORD_ATTRIBUTES:"snow.model_serving.request.extra_columns.REQUEST_ID"::STRING, '-', 1) AS phase,
  IFF(RECORD_ATTRIBUTES:"snow.model_serving.last_hop_id" IS NULL, 'direct', 'gateway')    AS entry_point,
  COUNT(*)                                                                                AS requests
FROM TABLE(INFERENCE_TABLE('{MODEL_NAME}'))
WHERE TIMESTAMP > DATEADD('hour', -6, CURRENT_TIMESTAMP())
GROUP BY ALL
ORDER BY entry_point, phase, model_version
"""

for _ in range(20):
    captured = session.sql(CAPTURE_SQL).to_pandas()
    if captured.loc[captured["PHASE"] == "reroute", "REQUESTS"].sum() >= 50:
        break
    time.sleep(30)
captured

# %% [markdown]
# The `split` rows should come out close to 80/20 between V1 and V2 (100 requests, so expect some
# noise), and every `reroute` row should be V2. The table holds REST requests; the SQL and Python calls
# from steps 5 and 6 did not appear in it when this recipe was verified, so the query keeps an
# `entry_point` column in case they do in your account.
#
# The captured payload is queryable like any other data, for debugging, retraining sets, or joining to
# ground truth on the `REQUEST_ID`:

# %%
session.sql(f"""
SELECT
  TIMESTAMP,
  RESOURCE_ATTRIBUTES:"snow.model.version.name"::STRING                            AS model_version,
  RECORD_ATTRIBUTES:"snow.model_serving.request.extra_columns.REQUEST_ID"::STRING  AS request_id,
  RECORD_ATTRIBUTES:"snow.model_serving.request.data.CREDIT_SCORE"::NUMBER         AS credit_score,
  RECORD_ATTRIBUTES:"snow.model_serving.response.data.output_feature_1"::FLOAT     AS default_probability,
  RECORD_ATTRIBUTES:"snow.model_serving.response.code"::NUMBER                     AS http_status
FROM TABLE(INFERENCE_TABLE('{MODEL_NAME}', GATEWAY => '{GATEWAY}'))
WHERE TIMESTAMP > DATEADD('hour', -6, CURRENT_TIMESTAMP())
ORDER BY TIMESTAMP DESC
LIMIT 10
""").to_pandas()

# %% [markdown]
# ## Cleanup
#
# The services, gateway, model, and inference table live in the recipe database. Run
# `sql/99_teardown.sql` to remove them with the compute pool, service user, warehouse, and roles.
# Dropping the model permanently deletes its inference table.
```

### `notebooks/requirements.txt`

```
# Notebook (notebooks/01_real_time_inference.ipynb), run locally. The model services run on
# Snowpark Container Services.
snowflake-ml-python==2.5.0
snowflake-snowpark-python==1.55.1
pandas==2.3.3
scikit-learn==1.9.1
xgboost==3.4.1
requests==2.32.5
ipython==9.17.1
```

## `sql/`

### `sql/01_setup.sql`

Copy code

```
-- =============================================================================
-- 01_setup.sql
-- Real-time inference: roles, warehouse, compute pool, database, schema, and
-- the REST client's service user.
--
-- Runs as ACCOUNTADMIN and only creates or grants to this recipe's own
-- COOKBOOK_ objects:
--   COOKBOOK_REAL_TIME_INFERENCE_ADMIN   owns the data, model, services, and gateway
--   COOKBOOK_REAL_TIME_INFERENCE_CLIENT  may call the gateway and nothing else
--   COOKBOOK_REAL_TIME_INFERENCE_SVC     TYPE = SERVICE user for the REST client
--   COOKBOOK_REAL_TIME_INFERENCE_POOL    CPU pool that runs the two model services
--
-- Account-level changes:
--   - BIND SERVICE ENDPOINT ON ACCOUNT to the ADMIN role (public endpoints and
--     the gateway need it).
--   - A service user and a network policy set on that user only. A TYPE =
--     SERVICE user can use a programmatic access token only while it is subject
--     to a network policy. The account-level network policy is not changed.
-- 99_teardown.sql removes all of these.
--
-- Idempotent.
-- =============================================================================

SET cookbook_db      = 'COOKBOOK_REAL_TIME_INFERENCE';
SET cookbook_wh      = 'COOKBOOK_REAL_TIME_INFERENCE_WH';
SET cookbook_pool    = 'COOKBOOK_REAL_TIME_INFERENCE_POOL';
SET admin_role       = 'COOKBOOK_REAL_TIME_INFERENCE_ADMIN';
SET client_role      = 'COOKBOOK_REAL_TIME_INFERENCE_CLIENT';
SET svc_user         = 'COOKBOOK_REAL_TIME_INFERENCE_SVC';
SET svc_network_rule = 'COOKBOOK_REAL_TIME_INFERENCE.ML.COOKBOOK_REAL_TIME_INFERENCE_SVC_CLIENTS';
SET svc_network_pol  = 'COOKBOOK_REAL_TIME_INFERENCE_SVC_POLICY';
SET me               = '"' || CURRENT_USER() || '"';

-- Where the REST client calls the gateway from. The default is this session's
-- egress address. If the client runs on another host, set it to that host's
-- address instead, for example
--   SET client_cidr = '203.0.113.10/32';
SET client_cidr      = CURRENT_IP_ADDRESS() || '/32';

USE ROLE ACCOUNTADMIN;

-- Roles -----------------------------------------------------------------------
CREATE ROLE IF NOT EXISTS IDENTIFIER($admin_role)
  COMMENT = 'Cookbook real-time-inference: owns the data, model, services, and gateway.';
CREATE ROLE IF NOT EXISTS IDENTIFIER($client_role)
  COMMENT = 'Cookbook real-time-inference: may call the gateway and nothing else.';
-- Granting the roles to SYSADMIN lets ACCOUNTADMIN, which inherits SYSADMIN,
-- drop what they own in 99_teardown.sql without relying on secondary roles.
GRANT ROLE IDENTIFIER($admin_role)  TO ROLE SYSADMIN;
GRANT ROLE IDENTIFIER($client_role) TO ROLE SYSADMIN;
GRANT ROLE IDENTIFIER($admin_role)  TO USER IDENTIFIER($me);

-- Warehouse, compute pool, database -------------------------------------------
-- The warehouse runs the data script, the SQL calls, and the inference-table
-- queries. Model inference itself runs on the compute pool.
CREATE WAREHOUSE IF NOT EXISTS IDENTIFIER($cookbook_wh)
  WAREHOUSE_SIZE = XSMALL AUTO_SUSPEND = 60 AUTO_RESUME = TRUE INITIALLY_SUSPENDED = TRUE
  COMMENT = 'Cookbook real-time-inference';
GRANT USAGE ON WAREHOUSE IDENTIFIER($cookbook_wh) TO ROLE IDENTIFIER($admin_role);

-- Each model service instance requests a whole node by default, so two services
-- (V1 and V2) need two nodes, plus headroom for the image build. The pool bills
-- per active node and suspends after 10 idle minutes once the services are gone.
CREATE COMPUTE POOL IF NOT EXISTS IDENTIFIER($cookbook_pool)
  MIN_NODES = 1
  MAX_NODES = 3
  INSTANCE_FAMILY = CPU_X64_S
  AUTO_RESUME = TRUE
  AUTO_SUSPEND_SECS = 600
  INITIALLY_SUSPENDED = TRUE
  COMMENT = 'Cookbook real-time-inference: model services';
GRANT USAGE, MONITOR ON COMPUTE POOL IDENTIFIER($cookbook_pool) TO ROLE IDENTIFIER($admin_role);

-- Public service endpoints and the gateway's hostname need this privilege.
GRANT BIND SERVICE ENDPOINT ON ACCOUNT TO ROLE IDENTIFIER($admin_role);

CREATE DATABASE IF NOT EXISTS IDENTIFIER($cookbook_db)
  COMMENT = 'Cookbook real-time-inference';
GRANT OWNERSHIP ON DATABASE IDENTIFIER($cookbook_db) TO ROLE IDENTIFIER($admin_role) COPY CURRENT GRANTS;
USE DATABASE IDENTIFIER($cookbook_db);
CREATE SCHEMA IF NOT EXISTS ML
  COMMENT = 'Loan data, the model and its services, the gateway, and the client network rule';
GRANT OWNERSHIP ON SCHEMA ML TO ROLE IDENTIFIER($admin_role) COPY CURRENT GRANTS;

-- The client role reaches the gateway only. A gateway is authorized by USAGE on
-- the gateway object (granted in the notebook), plus USAGE on its database and schema.
GRANT USAGE ON DATABASE IDENTIFIER($cookbook_db) TO ROLE IDENTIFIER($client_role);
GRANT USAGE ON SCHEMA ML TO ROLE IDENTIFIER($client_role);

-- REST client identity --------------------------------------------------------
CREATE USER IF NOT EXISTS IDENTIFIER($svc_user)
  TYPE = SERVICE
  DEFAULT_ROLE = $client_role
  COMMENT = 'Cookbook real-time-inference: REST client identity';
GRANT ROLE IDENTIFIER($client_role) TO USER IDENTIFIER($svc_user);

-- Stop here unless client_cidr is a single IPv4 address or range from /16 to
-- /32: an IPv6 address, a malformed value, or a broad range such as 0.0.0.0/0
-- is refused.
EXECUTE IMMEDIATE $$
DECLARE
  bad_cidr EXCEPTION (-20002, 'client_cidr must be one IPv4 address or range from /16 to /32, for example 203.0.113.10/32');
  cidr VARCHAR DEFAULT $client_cidr;
BEGIN
  IF (cidr IS NULL OR NOT REGEXP_LIKE(cidr,
      '^((25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])[.]){3}(25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])/(1[6-9]|2[0-9]|3[0-2])$')) THEN
    RAISE bad_cidr;
  END IF;
  RETURN 'service user network policy will allow ' || cidr;
END;
$$;

CREATE NETWORK RULE IF NOT EXISTS IDENTIFIER($svc_network_rule)
  TYPE = IPV4 MODE = INGRESS VALUE_LIST = ($client_cidr)
  COMMENT = 'Cookbook: addresses the real-time-inference REST client may connect from';
ALTER NETWORK RULE IDENTIFIER($svc_network_rule) SET VALUE_LIST = ($client_cidr);   -- a rerun picks up a new address
CREATE NETWORK POLICY IF NOT EXISTS IDENTIFIER($svc_network_pol)
  ALLOWED_NETWORK_RULE_LIST = ($svc_network_rule)
  COMMENT = 'Cookbook: real-time-inference service user only';
ALTER USER IDENTIFIER($svc_user) SET NETWORK_POLICY = $svc_network_pol;

-- ---------------------------------------------------------------------------
-- From here on, run as the recipe role.
-- ---------------------------------------------------------------------------
USE ROLE IDENTIFIER($admin_role);
USE WAREHOUSE IDENTIFIER($cookbook_wh);
SELECT CURRENT_ACCOUNT(), CURRENT_REGION(), CURRENT_ROLE(), CURRENT_WAREHOUSE(), CURRENT_DATABASE();
```

### `sql/02_data.sql`

Copy code

```
-- =============================================================================
-- 02_data.sql
-- Synthetic loan-default data: 200,000 rows, 18 numeric features, label IS_DEFAULT.
--
-- Generated entirely in Snowflake with GENERATOR, so nothing leaves the account.
-- Categorical fields are integer-encoded so XGBoost can use them directly. The
-- label is drawn from a logistic function of the features plus noise, which
-- gives a learnable signal and a default rate of roughly 15 to 20 percent.
--
-- Runs as the recipe role. Idempotent (CREATE OR REPLACE).
-- =============================================================================

SET cookbook_db   = 'COOKBOOK_REAL_TIME_INFERENCE';
SET cookbook_wh   = 'COOKBOOK_REAL_TIME_INFERENCE_WH';
SET cookbook_role = 'COOKBOOK_REAL_TIME_INFERENCE_ADMIN';

USE ROLE IDENTIFIER($cookbook_role);
USE WAREHOUSE IDENTIFIER($cookbook_wh);
USE DATABASE IDENTIFIER($cookbook_db);
USE SCHEMA ML;

CREATE OR REPLACE TABLE LOAN_APPLICATIONS
  COMMENT = 'Synthetic loan applications with a binary IS_DEFAULT label'
AS
WITH base AS (
  SELECT
    SEQ8()                                                              AS LOAN_ID,
    UNIFORM(21, 75, RANDOM(1))::INT                                     AS AGE,
    ROUND(EXP(NORMAL(11, 0.5, RANDOM(2))), 0)                           AS ANNUAL_INCOME,
    ROUND(UNIFORM(1000, 50000, RANDOM(3))::FLOAT, 0)                    AS LOAN_AMOUNT,
    CASE UNIFORM(0, 2, RANDOM(4)) WHEN 0 THEN 12 WHEN 1 THEN 36 ELSE 60 END AS LOAN_TERM_MONTHS,
    ROUND(UNIFORM(3::FLOAT, 25::FLOAT, RANDOM(5)), 2)                   AS INTEREST_RATE,
    LEAST(850, GREATEST(300, ROUND(NORMAL(680, 70, RANDOM(6)), 0)))::INT AS CREDIT_SCORE,
    ROUND(UNIFORM(0::FLOAT, 0.6::FLOAT, RANDOM(7)), 3)                  AS DEBT_TO_INCOME,
    UNIFORM(0, 40, RANDOM(8))::INT                                      AS EMPLOYMENT_YEARS,
    UNIFORM(1, 30, RANDOM(9))::INT                                      AS NUM_CREDIT_LINES,
    IFF(UNIFORM(0, 100, RANDOM(10)) < 80, 0, UNIFORM(1, 6, RANDOM(11)))::INT AS NUM_DELINQUENCIES,
    UNIFORM(0, 8, RANDOM(12))::INT                                      AS NUM_INQUIRIES_6M,
    ROUND(UNIFORM(0::FLOAT, 1::FLOAT, RANDOM(13)), 3)                   AS CREDIT_UTILIZATION,
    UNIFORM(0, 2, RANDOM(14))::INT                                      AS HOME_OWNERSHIP,
    UNIFORM(0, 5, RANDOM(15))::INT                                      AS LOAN_PURPOSE,
    IFF(UNIFORM(0, 100, RANDOM(16)) < 15, 1, 0)                         AS HAS_COSIGNER,
    UNIFORM(0, 120, RANDOM(17))::INT                                    AS MONTHS_SINCE_LAST_DELINQ,
    ROUND(EXP(NORMAL(8.5, 1.2, RANDOM(18))), 0)                         AS SAVINGS_BALANCE,
    UNIFORM(0::FLOAT, 1::FLOAT, RANDOM(19))                             AS _U
  FROM TABLE(GENERATOR(ROWCOUNT => 200000))
),
scored AS (
  SELECT
    *,
    ROUND(LOAN_AMOUNT / ANNUAL_INCOME, 4) AS LOAN_TO_INCOME,
    -2.9
    + (-0.012) * (CREDIT_SCORE - 680)
    + 3.0 * (DEBT_TO_INCOME - 0.3)
    + 1.6 * (LOAN_AMOUNT / ANNUAL_INCOME - 0.25)
    + 0.08 * (INTEREST_RATE - 14)
    + 0.35 * NUM_DELINQUENCIES
    + 0.12 * NUM_INQUIRIES_6M
    + 1.2 * POWER(CREDIT_UTILIZATION - 0.3, 2) * SIGN(CREDIT_UTILIZATION - 0.3)
    + (-0.03) * LEAST(EMPLOYMENT_YEARS, 15)
    + (-0.5) * HAS_COSIGNER
    + IFF(HOME_OWNERSHIP = 2, -0.3, 0)
    + IFF(LOAN_PURPOSE = 4, 0.4, 0)
    + IFF(AGE < 25, 0.3, 0)
    + IFF(LOAN_TERM_MONTHS = 60, 0.25, 0)
    + (-0.15) * LN(1 + SAVINGS_BALANCE / 10000)
    + NORMAL(0, 0.5, RANDOM(20)) AS _LOGIT
  FROM base
)
SELECT
  LOAN_ID, AGE, ANNUAL_INCOME, LOAN_AMOUNT, LOAN_TERM_MONTHS, INTEREST_RATE,
  CREDIT_SCORE, DEBT_TO_INCOME, EMPLOYMENT_YEARS, NUM_CREDIT_LINES,
  NUM_DELINQUENCIES, NUM_INQUIRIES_6M, CREDIT_UTILIZATION, HOME_OWNERSHIP,
  LOAN_PURPOSE, HAS_COSIGNER, MONTHS_SINCE_LAST_DELINQ, SAVINGS_BALANCE,
  LOAN_TO_INCOME,
  IFF(_U < 1 / (1 + EXP(-_LOGIT)), 1, 0) AS IS_DEFAULT
FROM scored;

-- Expect 200,000 rows and a default rate between 0.15 and 0.20.
SELECT COUNT(*) AS n_rows, ROUND(AVG(IS_DEFAULT), 4) AS default_rate
FROM LOAN_APPLICATIONS;
```

### `sql/03_client_pat.sql`

Copy code

```
-- =============================================================================
-- 03_client_pat.sql
-- Issue a programmatic access token (PAT) for the REST client's service user.
--
-- Run this yourself, not through a coding agent, in a separate terminal:
--   snow sql -f sql/03_client_pat.sql
-- Run it as ACCOUNTADMIN from a normal (password, SSO, or key-pair) session: a
-- session that itself signed in with a PAT cannot issue a token restricted to a
-- different role. Rerunning revokes the previous token and issues a new one.
--
-- The token secret is shown ONCE in the result of the ADD statement. Copy it
-- into an environment variable on the machine that runs the client:
--   export COOKBOOK_INFERENCE_PAT='<token_secret>'
-- and never commit it. ROLE_RESTRICTION pins every session the token opens to
-- the client role, which can call the gateway and nothing else.
-- =============================================================================

SET svc_user    = 'COOKBOOK_REAL_TIME_INFERENCE_SVC';
SET client_role = 'COOKBOOK_REAL_TIME_INFERENCE_CLIENT';

USE ROLE ACCOUNTADMIN;

ALTER USER IDENTIFIER($svc_user) REMOVE PROGRAMMATIC ACCESS TOKEN IF EXISTS COOKBOOK_INFERENCE_CLIENT_PAT;
ALTER USER IDENTIFIER($svc_user) ADD PROGRAMMATIC ACCESS TOKEN COOKBOOK_INFERENCE_CLIENT_PAT
  ROLE_RESTRICTION = $client_role
  DAYS_TO_EXPIRY = 7
  COMMENT = 'Cookbook: real-time-inference REST client token';
```

### `sql/99_teardown.sql`

Copy code

```
-- =============================================================================
-- 99_teardown.sql
-- Removes everything this recipe created.
--
-- Order matters: the services are dropped before the model (a model version in
-- use by a service cannot be dropped), the network policy is removed from the
-- service user before the user and the policy are dropped, and the compute pool
-- is stopped before it is dropped. Dropping the database removes the gateway,
-- the model with its versions and its inference table (all captured requests),
-- the table, and the network rule. Dropping the user revokes its token. Then the
-- warehouse and both roles are dropped, which removes their grants, including
-- BIND SERVICE ENDPOINT ON ACCOUNT. There are no account parameters to restore.
--
-- Run as ACCOUNTADMIN. Safe to rerun.
-- =============================================================================

SET cookbook_db     = 'COOKBOOK_REAL_TIME_INFERENCE';
SET cookbook_wh     = 'COOKBOOK_REAL_TIME_INFERENCE_WH';
SET cookbook_pool   = 'COOKBOOK_REAL_TIME_INFERENCE_POOL';
SET admin_role      = 'COOKBOOK_REAL_TIME_INFERENCE_ADMIN';
SET client_role     = 'COOKBOOK_REAL_TIME_INFERENCE_CLIENT';
SET svc_user        = 'COOKBOOK_REAL_TIME_INFERENCE_SVC';
SET svc_network_pol = 'COOKBOOK_REAL_TIME_INFERENCE_SVC_POLICY';
SET v1_service      = 'COOKBOOK_REAL_TIME_INFERENCE.ML.LOAN_DEFAULT_V1_SVC';
SET v2_service      = 'COOKBOOK_REAL_TIME_INFERENCE.ML.LOAN_DEFAULT_V2_SVC';
SET gateway         = 'COOKBOOK_REAL_TIME_INFERENCE.ML.LOAN_DEFAULT_GATEWAY';

USE ROLE ACCOUNTADMIN;
-- The scripting blocks below need a warehouse. This one is the recipe's own and
-- is dropped in step 3; creating it here keeps a rerun working after it is gone.
CREATE WAREHOUSE IF NOT EXISTS IDENTIFIER($cookbook_wh)
  WAREHOUSE_SIZE = XSMALL AUTO_SUSPEND = 60 AUTO_RESUME = TRUE INITIALLY_SUSPENDED = TRUE;
USE WAREHOUSE IDENTIFIER($cookbook_wh);

-- 1. Gateway and services. IF EXISTS fails when the database itself is gone, so
--    each drop is skipped quietly on a rerun.
EXECUTE IMMEDIATE $$
DECLARE
  dropped INTEGER DEFAULT 0;
BEGIN
  BEGIN DROP GATEWAY IF EXISTS IDENTIFIER($gateway);    dropped := dropped + 1; EXCEPTION WHEN STATEMENT_ERROR THEN NULL; END;
  BEGIN DROP SERVICE IF EXISTS IDENTIFIER($v1_service); dropped := dropped + 1; EXCEPTION WHEN STATEMENT_ERROR THEN NULL; END;
  BEGIN DROP SERVICE IF EXISTS IDENTIFIER($v2_service); dropped := dropped + 1; EXCEPTION WHEN STATEMENT_ERROR THEN NULL; END;
  RETURN dropped || ' of 3 gateway and service drops ran';
END;
$$;
ALTER COMPUTE POOL IF EXISTS IDENTIFIER($cookbook_pool) STOP ALL;
DROP COMPUTE POOL IF EXISTS IDENTIFIER($cookbook_pool);

-- 2. Service user and its network policy.
EXECUTE IMMEDIATE $$
BEGIN
  ALTER USER IF EXISTS IDENTIFIER($svc_user) UNSET NETWORK_POLICY;
  RETURN 'network policy removed from service user';
EXCEPTION
  WHEN STATEMENT_ERROR THEN RETURN 'SKIPPED: ' || SQLERRM;
END;
$$;
DROP USER IF EXISTS IDENTIFIER($svc_user);
DROP NETWORK POLICY IF EXISTS IDENTIFIER($svc_network_pol);

-- 3. Database (gateway, model and inference table, table, network rule),
--    warehouse, roles.
DROP DATABASE IF EXISTS IDENTIFIER($cookbook_db);
DROP WAREHOUSE IF EXISTS IDENTIFIER($cookbook_wh);
DROP ROLE IF EXISTS IDENTIFIER($client_role);
DROP ROLE IF EXISTS IDENTIFIER($admin_role);

-- Each of these should return no rows.
SHOW COMPUTE POOLS LIKE 'COOKBOOK_REAL_TIME_INFERENCE%';
SHOW DATABASES LIKE 'COOKBOOK_REAL_TIME_INFERENCE%';
SHOW WAREHOUSES LIKE 'COOKBOOK_REAL_TIME_INFERENCE%';
SHOW USERS LIKE 'COOKBOOK_REAL_TIME_INFERENCE%';
SHOW NETWORK POLICIES LIKE 'COOKBOOK_REAL_TIME_INFERENCE%';
SHOW ROLES LIKE 'COOKBOOK_REAL_TIME_INFERENCE%';
```
