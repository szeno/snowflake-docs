# Real-time inference behind a stable gateway URL

Serve two Model Registry versions as real-time services, call them from SQL, Python, and REST through one stable gateway URL, reroute traffic, and query every captured request.

|  |  |
| --- | --- |
| Stage | Operate, Build, Secure |
| Topics | Snowflake ML |
| Status | GA |
| Time to complete | 60min |
| Edition | Any edition with Snowpark Container Services |
| Regions | Any region with Snowpark Container Services compute pools |
| Privileges | ACCOUNTADMIN for sql/01\_setup.sql (roles, warehouse, compute pool, BIND SERVICE ENDPOINT, service user and its network policy), sql/03\_client\_pat.sql, and sql/99\_teardown.sql; sql/02 and the notebook run as COOKBOOK\_REAL\_TIME\_INFERENCE\_ADMIN |
| Related skills | `machine-learning` (bundled with Cortex Code) |
| Last verified | 2026-12-11 |
| Authors | Trace Smith |
| Code | [View all files](/developer-guide/snowflake-ml-cookbook/real-time-inference/code) or download [real-time-inference.zip](/static/samples/snowflake-ml-cookbook/real-time-inference.zip), which includes this page as `README.md`. Teardown: [sql/99\_teardown.sql](/developer-guide/snowflake-ml-cookbook/real-time-inference/code#label-cookbook-real-time-inference-sql-99-teardown-sql) |

Expand

Show lessSee more

This recipe is a reference implementation: review the code and adapt it to your environment before production use.

Serve a Model Registry model as a low-latency HTTP endpoint and run it like a production service. Two versions of a loan-default classifier each get their own real-time inference service on Snowpark Container Services, with Auto-Capture logging every request and response. The notebook calls them from SQL and Python, puts one stable gateway URL in front of both with an 80/20 traffic split, and calls that gateway over REST as an outside application would, with a service user’s token. It then promotes V2 to 100% of traffic without changing the URL, and reads back what Auto-Capture recorded: which version answered each gateway request, with the caller’s own request IDs.

## When to use this

- An application, API, or user-facing product needs predictions in milliseconds, one request at a time.
- You need to ship new model versions behind a URL that never changes, with a canary split and an instant rollback.
- You want a record of every production request and prediction for debugging, retraining, and comparing versions, without building a logging pipeline.

When not to use it:

- You score tables in bulk. Call the model in a warehouse with `mv.run()` or SQL, or run a batch job with `mv.run_batch()`; see the bundled `machine-learning` skill. A service bills per node while it runs.
- The model is a large language model served with vLLM. Auto-Capture does not support vLLM.

## How it works

[![Diagram: How it works](/static/images/snowflake-ml-cookbook/real-time-inference/diagram-e536f091.svg)](/static/images/snowflake-ml-cookbook/real-time-inference/diagram-e536f091.svg)

- **One service per model version.** `ModelVersion.create_service()` builds a container image for the model and runs it as an HTTP server on a compute pool, with an `inference` endpoint on port 5000. Each model method becomes a path (`predict_proba` becomes `/predict-proba`) and a SQL function (`SVC!PREDICT_PROBA`).
- **The gateway owns the URL.** A gateway’s hostname is allocated when it is created and stays the same for its lifetime. `ALTER GATEWAY` changes where traffic goes within about a minute, so clients never learn about service names, versions, or rebuilds. Callers need only `USAGE` on the gateway.
- **Auto-Capture is the request log.** With `autocapture=True`, each successful request and its response land in the model’s inference table, tagged with the model version and the gateway hop. Values the caller sends in `extra_columns` are logged too but never reach the model.
- **REST callers are Snowflake identities.** The application authenticates with a programmatic access token (PAT) for a `TYPE = SERVICE` user whose only role can use the gateway. The token works only from the network addresses the user’s network policy allows.

## Prerequisites

| Requirement | Notes |
| --- | --- |
| Snowpark Container Services in your region | Model services and gateways run on SPCS compute pools. |
| `ACCOUNTADMIN` | For `sql/01_setup.sql`, `sql/03_client_pat.sql`, and `sql/99_teardown.sql`. `sql/01` grants `BIND SERVICE ENDPOINT ON ACCOUNT` to the recipe role and creates a service user with its own network policy; teardown removes both. `sql/02` and the notebook run as `COOKBOOK_REAL_TIME_INFERENCE_ADMIN`. |
| Compute pool quota for 3 `CPU_X64_S` nodes | Each service instance takes a whole node, so V1 and V2 use two. The services run with `min_instances=1` and bill until teardown. |
| The REST client’s IPv4 address | `sql/01` sets `client_cidr` to the setup session’s `CURRENT_IP_ADDRESS()` as a `/32` and refuses anything broader than `/16`. Run the notebook from that address, or set `client_cidr` to the client host’s address and rerun `sql/01`. |
| Python 3.11+ locally | `pip install -r notebooks/requirements.txt`, plus Jupyter or VS Code. Real-time inference is GA from `snowflake-ml-python` 1.25.0. |
| A Snowflake connection for your own user | The notebook uses the active Snowpark session, or `Session.builder.getOrCreate()` with `SNOWFLAKE_DEFAULT_CONNECTION_NAME`. |

Expand

Show lessSee more

## Quickstart

Object names are fixed. Besides the warehouse size, you may change the pool’s `INSTANCE_FAMILY` and `MAX_NODES` and `client_cidr` in `sql/01`, the hyperparameters in the notebook’s `VERSIONS`, and the gateway weights.

1. `sql/01_setup.sql` as `ACCOUNTADMIN`: roles, warehouse, compute pool, `BIND SERVICE ENDPOINT`, database and `ML` schema, and the service user with its network policy.
2. `sql/02_data.sql`: builds `ML.LOAN_APPLICATIONS` (200,000 rows) and prints its row count and default rate.
3. `sql/03_client_pat.sql`: issues the service user’s token. Run it yourself in a separate terminal (`snow sql -f sql/03_client_pat.sql`), then `export COOKBOOK_INFERENCE_PAT='<token_secret>'` in the shell that starts Jupyter.
4. `notebooks/01_real_time_inference.ipynb`: run every cell. Step 4 builds both services, which takes 10 to 20 minutes on the first run.
5. `sql/99_teardown.sql` as `ACCOUNTADMIN`.

## Walkthrough

### Deploy with Auto-Capture (notebook steps 3 and 4)

Copy code

```
registry.log_model(model, model_name="LOAN_DEFAULT_ONLINE", version_name="V1",
                   sample_input_data=train[FEATURES].head(100),
                   target_platforms=["SNOWPARK_CONTAINER_SERVICES"])

mv.create_service(service_name="LOAN_DEFAULT_V1_SVC", service_compute_pool=COMPUTE_POOL,
                  ingress_enabled=True, min_instances=1, max_instances=1, autocapture=True)
```

A model created now has an inference table; models created before January 23, 2026 do not and must be cloned with `CREATE MODEL ... FROM MODEL` first. `autocapture` can’t be changed on an existing service, only by recreating it, which is one more reason to put a gateway in front. `min_instances=1` keeps an instance warm; the default of 0 suspends the service after 30 idle minutes, and the next request waits for it to resume.

### Call from SQL and Python (steps 5 and 6)

Copy code

```
SELECT LOAN_ID,
       LOAN_DEFAULT_V1_SVC!PREDICT_PROBA(AGE, ANNUAL_INCOME, ...):output_feature_1::FLOAT AS default_probability
FROM LOAN_APPLICATIONS LIMIT 5;
```

Copy code

```
mv.run(sample_df, function_name="predict_proba", service_name="LOAN_DEFAULT_V2_SVC")
```

Both calls route the rows to the running service instead of a warehouse. The service function returns an object with one key per output.

### Gateway, REST, and rerouting (steps 7 to 9)

Copy code

```
CREATE GATEWAY IF NOT EXISTS LOAN_DEFAULT_GATEWAY FROM SPECIFICATION $$
spec:
  type: traffic_split
  split_type: custom
  targets:
  - type: endpoint
    value: COOKBOOK_REAL_TIME_INFERENCE.ML.LOAN_DEFAULT_V1_SVC!inference
    weight: 80
  - type: endpoint
    value: COOKBOOK_REAL_TIME_INFERENCE.ML.LOAN_DEFAULT_V2_SVC!inference
    weight: 20
$$;
GRANT USAGE ON GATEWAY LOAN_DEFAULT_GATEWAY TO ROLE COOKBOOK_REAL_TIME_INFERENCE_CLIENT;
```

Copy code

```
requests.post(f"https://{gateway_host}/predict-proba",
              headers={"Authorization": f'Snowflake Token="{PAT}"'},
              json={"dataframe_split": {"index": [0], "columns": FEATURES + ["REQUEST_ID"],
                                        "data": [row + [request_id]]},
                    "extra_columns": ["REQUEST_ID"]})
```

Weights must sum to 100. `ALTER GATEWAY ... FROM SPECIFICATION` replaces the whole specification; the notebook promotes V2 with weights 0 and 100 and checks that `ingress_url` did not change. V1 keeps running at 0% for rollback and is never used for failover. The notebook creates the gateway once and uses `ALTER` on reruns, so the hostname never changes. A new gateway’s hostname takes a few minutes to provision, and the notebook waits for it before calling.

### Read the captured requests (step 10)

Copy code

```
SELECT RESOURCE_ATTRIBUTES:"snow.model.version.name"::STRING AS model_version,
       SPLIT_PART(RECORD_ATTRIBUTES:"snow.model_serving.request.extra_columns.REQUEST_ID"::STRING, '-', 1) AS phase,
       IFF(RECORD_ATTRIBUTES:"snow.model_serving.last_hop_id" IS NULL, 'direct', 'gateway') AS entry_point,
       COUNT(*) AS requests
FROM TABLE(INFERENCE_TABLE('LOAN_DEFAULT_ONLINE'))
WHERE TIMESTAMP > DATEADD('hour', -6, CURRENT_TIMESTAMP())
GROUP BY ALL;
```

Reading the inference table requires `OWNERSHIP` on the model, which the recipe role has, and `USAGE` on any service or gateway passed as a filter. Filter on `TIMESTAMP` for performance. Only successful requests are captured, and each event is limited to 1 MB, with larger payloads truncated.

## Verify

- `sql/02` returns `n_rows = 200000` and a `default_rate` between 0.15 and 0.20.
- Step 2 prints a hold-out ROC AUC for V1 and V2, both well above 0.5.
- Step 4 output lists both services `RUNNING` with `autocapture_enabled` true.
- Steps 5 and 6 return default probabilities between 0 and 1 from each service.
- Step 7 prints the gateway URL. Step 8 prints `split: 100 requests, status codes {200: 100}`. Step 9 prints the new spec with weights 0 and 100 and `reroute: 50 requests, status codes {200: 50}`.
- Step 10 shows the `split` phase divided roughly 80/20 between V1 and V2 (a verified run gave 78/22) and the `reroute` phase all on V2. The last cell lists recent gateway requests with their `REQUEST_ID`, `CREDIT_SCORE`, and `default_probability`.
- In SQL, as the recipe role:

  Copy code

  ```
  SHOW SERVICES IN SCHEMA COOKBOOK_REAL_TIME_INFERENCE.ML;
  DESCRIBE GATEWAY COOKBOOK_REAL_TIME_INFERENCE.ML.LOAN_DEFAULT_GATEWAY;
  ```

  The first lists both services `RUNNING`; the second shows the 0/100 specification.

## Gotchas

| Symptom | Cause | Fix |
| --- | --- | --- |
| REST calls return HTTP 404 | Every authorization failure is a 404: a wrong or expired token, a client address outside `client_cidr`, a role without `USAGE` on the gateway, or a wrong path | Check the path (`/predict-proba`, dashes), that the token is current, that the client calls from `client_cidr`, and that the client role has `USAGE` on the gateway |
| `ingress_url` reads “Endpoints provisioning in progress… check back in a few minutes” | A new gateway’s hostname is still being provisioned | Wait; notebook step 7 polls until it is a hostname |
| The first calls to a new or altered gateway fail, then succeed | Gateway changes take up to about a minute to apply | Wait; the notebook retries the first request |
| `create_service` fails with an inference table error | The model was created before Auto-Capture existed | `CREATE MODEL <new> WITH VERSION <v> FROM MODEL <old> VERSION <v>`, then create the service from the new model |
| Auto-Capture has to be turned on or off | The setting is immutable on a service | Recreate the service; a gateway keeps the client URL stable while you do |
| The SQL and Python calls from steps 5 and 6 are not in `INFERENCE_TABLE` | In the verified run only REST requests were captured | Use REST (directly or through the gateway) for traffic you need logged |
| `INFERENCE_TABLE` returns nothing right after the calls | Captures arrive after a short delay | Wait a few minutes; the notebook polls |
| `INFERENCE_TABLE` with `SERVICE =>` or `GATEWAY =>` errors | The named entity no longer exists, or the role lacks `USAGE` on it | Filter only on existing entities; query without filters to see history for dropped ones |
| `log_model` fails with a `TypeError` about `_estimator_type` | An XGBoost release older than the installed scikit-learn | `pip install -r notebooks/requirements.txt` (pins a compatible pair) |
| A service takes its first request slowly after a quiet period | `min_instances=0` suspended it after 30 idle minutes | Keep `min_instances=1` for latency-sensitive traffic, at the cost of an always-on node |
| Issuing the token fails with a network policy error | The service user is not under a network policy | Rerun `sql/01`; a `TYPE = SERVICE` user can use a PAT only under a network policy |

Expand

Show lessSee more

## Teardown

Run `sql/99_teardown.sql` as `ACCOUNTADMIN`. It drops the gateway and both services first, because a model version in use by a service can’t be dropped, then stops and drops the compute pool. It removes the network policy from the service user, drops the user (which revokes its token) and the policy, and drops the database, which removes the model with its versions and its inference table, the data table, and the network rule. Last, it drops the warehouse and both roles, which removes the `BIND SERVICE ENDPOINT` grant. Every name comes from the script’s `SET` block, and the script ends with `SHOW` statements that should all return no rows.

Dropping the model permanently deletes every captured request. Copy what you need out of `INFERENCE_TABLE` first.

## Adapt this recipe

Keep these, so a customized version keeps the recipe’s security model:

- Least privilege: `ACCOUNTADMIN` only for `sql/01_setup.sql`, `sql/03_client_pat.sql`, and `sql/99_teardown.sql`; the data, model, services, and gateway are owned by `COOKBOOK_REAL_TIME_INFERENCE_ADMIN`.
- REST callers are a `TYPE = SERVICE` user whose token is restricted to a client role that has only `USAGE` on the gateway, not on the services or the model.
- The service user’s network policy allows only the client’s addresses, never broader than `/16`.
- No grants to `PUBLIC`.
- Credentials: issue the token yourself, in a separate terminal, and read it from an environment variable. Never put it in a script or give it to an agent.

Change these to fit your use case:

- Object names. Rename them in every script, including teardown, and in the notebook’s configuration cell, then check that teardown still removes everything.
- The model and data: point `sql/02` and the notebook at your own table and features, and log your own model versions with `sample_input_data` from that table.
- Compute: the pool’s `INSTANCE_FAMILY` and `MAX_NODES`, each service’s `min_instances` and `max_instances`, and the gateway weights.
- `client_cidr`: set it to your application’s egress addresses.

To have a coding agent adapt it:

```
Adapt the real-time-inference recipe in real-time-inference/ (unzipped from real-time-inference.zip) to <describe your use case>.
Read README.md first. Keep everything the "Adapt this recipe" section says to keep.
Change only names, roles and personas, data, and models.
Show me each changed file before you run anything, then run the recipe's Verify steps.
```

## Run it with a coding agent

```
Run the recipe in real-time-inference/ against my current Snowflake connection.
Enable the bundled machine-learning skill and use it for any follow-up questions about model
services, gateways, or inference logs; this recipe does not repeat what that skill covers.

1. Run SELECT CURRENT_ACCOUNT(), CURRENT_REGION(), CURRENT_ROLE(), CURRENT_IP_ADDRESS(); and show
   me the result. Stop if it fails.
2. Before sql/01, tell me what it changes at account level: BIND SERVICE ENDPOINT ON ACCOUNT to the
   recipe role, a TYPE = SERVICE user, a network policy on that user only that allows client_cidr
   (show me the value), and a compute pool of up to 3 CPU_X64_S nodes. Wait for my yes, then run
   sql/01_setup.sql and sql/02_data.sql in order with snow sql -f.
3. Ask me to issue the token myself in a separate terminal, outside this session, with
   snow sql -f sql/03_client_pat.sql, and to export COOKBOOK_INFERENCE_PAT in the environment that
   runs the notebook. Never run sql/03 yourself, and never print, read, or store the token.
4. Tell me the notebook starts two always-on services that bill until teardown. Wait for my yes,
   then pip install -r notebooks/requirements.txt and run notebooks/01_real_time_inference.ipynb
   from the notebooks folder. Report each service's status, the HTTP status counts for the split
   and reroute phases, and the step 10 table of requests by version, phase, and entry point.
5. When I say so, run sql/99_teardown.sql and show that every SHOW at the end returns no rows.
Never drop or alter objects that do not start with COOKBOOK_.
```

## Related skills

- `machine-learning` (bundled): its `spcs-inference` and `inference-logs` sub-skills cover deploying any registered model as a service, sizing pools, REST setup, and querying inference logs. This recipe covers one production pattern end to end; that skill covers the general workflow and debugging.

## References

- [Deploy models for real-time inference (REST API)](/developer-guide/snowflake-ml/inference/real-time-inference-rest-api)
- [Stable Endpoints & API Reference](/developer-guide/snowflake-ml/inference/stable-endpoints-api-reference)
- [Autocapture inference logs for realtime inference](/developer-guide/snowflake-ml/inference/auto-capture-inference-logs)
- [Service Management & Scaling](/developer-guide/snowflake-ml/inference/service-management)
- [CREATE GATEWAY](/sql-reference/sql/create-gateway)
- [ALTER GATEWAY](/sql-reference/sql/alter-gateway)
- [Use Gateways to route ingress requests to multiple endpoints](/developer-guide/snowpark-container-services/gateway)
- [Using programmatic access tokens for authentication](/user-guide/programmatic-access-tokens)
