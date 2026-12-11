# Model governance: evidence, approvals, and a promotion gate for registered models: code

Every file in the [Model governance: evidence, approvals, and a promotion gate for registered models](/developer-guide/snowflake-ml-cookbook/model-governance) recipe. To run the recipe, download [model-governance.zip](/static/samples/snowflake-ml-cookbook/model-governance.zip), unzip it, and run the scripts from the `model-governance/` folder as the recipe describes. Comments in the files that say “see README” refer to the [recipe page](/developer-guide/snowflake-ml-cookbook/model-governance); the zip includes it as `README.md`.

## Top-level files

### `.gitignore`

```
evidence/
tests/.logs/
__pycache__/
*.pyc
.venv/
notebooks/evidence_pack.html
*_executed.ipynb
```

### `governance_config.yml`

Copy code

```
# ─────────────────────────────────────────────────────────────────────────────
# ml-model-governance :: configuration
#
# This file is the entire contract. Point it at a model that already exists in a
# Snowflake Model Registry and everything else is derived.
#
# Every section except `model` and `governance` is optional. Missing sources are
# recorded as explicit gaps in the model card rather than causing a failure, so a
# model with no experiment, no scored table and no explain support still produces
# a valid (thinner) card.
# ─────────────────────────────────────────────────────────────────────────────

model:
  fqn: COOKBOOK_MODEL_GOVERNANCE.DEMO.CREDIT_DEFAULT_MODEL
  version: V1

governance:
  database: COOKBOOK_MODEL_GOVERNANCE
  schema: GOVERNANCE
  warehouse: COOKBOOK_MODEL_GOVERNANCE_WH
  # Role the scripts switch to before doing anything, so they do not depend on
  # the connection's default role. This is the role that owns the demo model;
  # approvals are recorded as COOKBOOK_MODEL_GOVERNANCE_APPROVER instead.
  # null = keep the connection's role.
  role: COOKBOOK_MODEL_GOVERNANCE_ADMIN
  # Mirror the lifecycle state onto the model object as a tag. Only meaningful
  # for the default version, since Snowflake has no model-VERSION-level tagging.
  mirror_state_tag: true

# Risk tier decides which evidence is mandatory before promotion.
#   HIGH   -> card + explainability + lineage + fairness all required
#   MEDIUM -> card + explainability + lineage
#   LOW    -> card only
risk_tier: HIGH

# Free-text governance context. None of this can be inferred from the registry,
# and its absence is exactly what makes most model inventories useless.
documentation:
  use_case: Predict probability of loan default within 12 months
  business_owner: risk-analytics@example.com
  intended_use: >
    Decision support for manual underwriting review queue prioritisation.
    Scores are advisory and are reviewed by an underwriter before any action.
  out_of_scope_use: >
    Not for automated adverse action, not for pricing, and not valid for
    commercial lending portfolios (trained on consumer data only).

# Optional. Enables fairness metrics and local (per-prediction) SHAP.
scored_data:
  table: COOKBOOK_MODEL_GOVERNANCE.DEMO.CREDIT_SCORED
  label_column: ACTUAL_DEFAULT       # ground truth; required for performance metrics
  prediction_column: PREDICTION      # hard prediction (0/1 or class label)
  probability_column: DEFAULT_PROBA  # optional, enables threshold-free metrics
  row_key_column: LOAN_ID            # optional, makes local SHAP traceable
  segment_columns:                   # attributes to slice performance across
    - AGE_BAND
    - REGION
  # Segment value to compare all others against. null = use the largest segment.
  reference_segment: null
  # Rows to sample for local SHAP. Global SHAP always uses this sample too.
  explain_sample_rows: 500

# Optional. Enriches the card with training run parameters and metrics.
experiment:
  name: CREDIT_DEFAULT_EXPERIMENT   # created by scripts/seed_demo_model.py
  run_name: null                    # null = most recent run in the experiment

# Optional. Wire segment columns into a Model Monitor so ongoing drift is sliced
# the same way the approval was evaluated.
monitoring:
  create_model_monitor: false
  monitor_name: null              # defaults to <MODEL>_<VERSION>_MONITOR
  source_view: null               # view flattening the inference table
  timestamp_column: null
  baseline_table: null

approval:
  # Four-eyes (the role that owns the model can't certify it) is always
  # enforced, by the RECORD_TRANSITION procedure, so it has no switch here.
  # Roles permitted to record CERTIFIED or REJECTED. RECORD_TRANSITION has the
  # same allowlist, so change both together; tests/test_policy.py checks that
  # they match. An empty list means the default below.
  approver_roles: [COOKBOOK_MODEL_GOVERNANCE_APPROVER]
```

### `pyproject.toml`

Copy code

```
[build-system]
requires = ["setuptools >= 77.0.3"]
build-backend = "setuptools.build_meta"

[project]
name = "ml_governance"
version = "0.1.0"
description = "Model governance layer for models in the Snowflake Model Registry: model cards, explainability, lineage, fairness, approvals, and audit evidence"
readme = "README.md"
requires-python = ">=3.11"
dependencies = [
    "snowflake-snowpark-python==1.59.0",
    "snowflake-ml-python==2.11.0",
    "pyyaml==6.0.4",
    "jinja2==3.1.6",
]

[project.optional-dependencies]
# Only needed to run scripts/seed_demo_model.py and the walkthrough notebook.
demo = [
    "xgboost==3.2.0",
    "scikit-learn==1.9.1",
]
# Only needed to run the console locally (app/streamlit_app.py). Streamlit in
# Snowflake provides these itself.
app = [
    "streamlit==1.68.0",
    "altair==6.3.0",
    "pandas==2.3.3",
]

[tool.setuptools]
packages = ["ml_governance"]

[tool.setuptools.package-data]
ml_governance = ["render/*.j2"]

[tool.ruff]
line-length = 110
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]
```

### `snowflake.yml`

Copy code

```
# Deployment manifest for the Model Governance Console (app/streamlit_app.py).
#
#   snow streamlit deploy --replace --role COOKBOOK_MODEL_GOVERNANCE_ADMIN
#
# Run from the recipe folder, not from app/: the app imports the ml_governance
# package, so the package has to be deployed alongside it.
#
# No pyproject.toml is listed in artifacts on purpose. Everything the app imports
# (streamlit, pandas, altair, snowflake-snowpark-python) is pre-installed in the
# container runtime, and the mere presence of a dependency file would require an
# external access integration for PyPI resolution.
definition_version: 2

entities:
  governance_console:
    type: streamlit
    identifier:
      name: MODEL_GOVERNANCE_CONSOLE
      database: COOKBOOK_MODEL_GOVERNANCE
      schema: GOVERNANCE
    title: Model Governance Console
    comment: Evidence and approval workflow for registered models.
    query_warehouse: COOKBOOK_MODEL_GOVERNANCE_WH
    runtime_name: SYSTEM$ST_CONTAINER_RUNTIME_PY3_11
    compute_pool: SYSTEM_COMPUTE_POOL_CPU
    main_file: app/streamlit_app.py
    artifacts:
      - app/streamlit_app.py
      - app/console/
      - ml_governance/
      - .streamlit/config.toml
```

## `.streamlit/`

### `.streamlit/config.toml`

Copy code

```
[theme]
base = "light"
primaryColor = "#29B5E8"
backgroundColor = "#FFFFFF"
secondaryBackgroundColor = "#F5F8FA"
textColor = "#11567F"
linkColor = "#1279BF"
font = "sans-serif"
codeFont = "monospace"
baseRadius = "0.5rem"
borderColor = "#E1E8ED"
showWidgetBorder = true

[theme.sidebar]
backgroundColor = "#F5F8FA"
secondaryBackgroundColor = "#FFFFFF"
```

## `app/`

### `app/README.md`

Copy code

```
# Model Governance Console

A Streamlit app over the governance store. It shows what evidence exists for every
registered model version, and it is where approvals are recorded.

The app does not implement governance rules. Reads come from
`V_MODEL_GOVERNANCE_STATUS` and the evidence tables; decisions call
`ml_governance.transition`, the same code path `govern_model.py` uses. The state
machine, the four-eyes rule and the evidence gate therefore behave identically
whether a decision is recorded here or from the CLI.

## Views

| View         | Answers                                                                                                                                                                           |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Overview     | How a model gets from training to production, and which parts of that are automated, human, or refused by the platform. Reads no data, so it works before anything is registered. |
| Portfolio    | How many versions exist, what state they are in, which evidence each one has.                                                                                                     |
| Review queue | What is waiting for a decision, and whether its evidence supports one.                                                                                                            |
| Model detail | Everything collected for one version: signature, attribution, provenance, segment performance, card history, approval trail.                                                      |

## Run it locally

From the recipe folder, not from `app/`:

```bash
streamlit run app/streamlit_app.py
```

Requires `sql/01_setup.sql` to have been run and at least one model version
registered. The app reports which is missing if the store is unreachable.

## Deploy to Streamlit in Snowflake

```bash
snow streamlit deploy --replace --role COOKBOOK_MODEL_GOVERNANCE_ADMIN
```

`snowflake.yml` in the recipe folder deploys `app/` and the `ml_governance`
package together. The app imports the package, so it cannot be deployed alone.
Deploy as `COOKBOOK_MODEL_GOVERNANCE_ADMIN`, which owns the target schema. The
manifest uses the `SYSTEM_COMPUTE_POOL_CPU` compute pool; change `compute_pool`
if your account uses another.

## Acting role

Approvals are recorded against the session role, chosen in the sidebar. Four-eyes
refuses a decision by the role that owns the model, so demonstrating certification
means switching from the owning role to an approver role. The switcher also runs
`USE SECONDARY ROLES NONE`, because Snowflake activates all of a user's roles by
default and a broader role's privileges would otherwise leak into the session.

## Demo path

Reset the account to a known starting state first. The script is idempotent —
it creates what is missing and resets what already exists, so it is safe to run
immediately before every demo:

```bash
python scripts/reset_demo.py
```

It checks the governance store, seeds the demo model if absent, collects evidence
if there is none, walks the demo version back to `IN REVIEW` so certification is
available to show live, and reseeds illustrative versions in other states.

1. **Overview** — set up the story: the eight stages, and the three that a human
   drives versus the two the platform refuses to let anyone skip.
2. **Portfolio** — the fleet view a platform team runs. Note that evidence coverage
   is uneven and only certified versions pass the CI gate.
3. **Review queue** — pick the version with complete evidence. Every chip is green
   and the card is at 100%.
4. Choose `CERTIFIED`, enter a rationale, and record it **as the owning role**.
   The state machine refuses: the owner cannot approve their own model.
5. Switch the acting role to the approver role and record the same decision. It
   succeeds, and the version leaves the queue.
6. Pick a version with gaps instead. Certification is refused for a different
   reason — the risk tier's required evidence is missing.
7. **Model detail** — walk the tabs for the certified version. This is the evidence
   an auditor asks for: how the model was trained, what it consumes, which features
   drive it, how it performs by segment, and who approved it and why.

The illustrative versions are governance records only, with no model behind them,
so their detail view is intentionally sparse — use the real demo model to show
evidence. Remove them with `reset_demo.py --clear`.

## Layout

```text
app/
├── streamlit_app.py     # page config, sidebar, routing
└── console/
    ├── data.py          # session handling and cached reads
    ├── overview.py      # process and lifecycle diagrams
    ├── ui.py            # badges, chips, timeline, CSS
    ├── portfolio.py     # fleet view
    ├── review.py        # approval workflow
    └── detail.py        # per-version evidence tabs
```

The theme lives in `.streamlit/config.toml` in the recipe folder. It uses the
browser's default sans-serif and monospace fonts, because Streamlit in Snowflake
cannot fetch remote font URLs at runtime.
```

### `app/console/__init__.py`

Copy code

### `app/console/data.py`

Copy code

```
"""Session handling and cached reads for the governance console.

All reads go through this module so caching and column normalization live in one
place. Writes (state transitions) deliberately do not: they go through
`ml_governance.transition` so the app cannot bypass the state machine.
"""

from __future__ import annotations

import json
import os
from typing import Any

import pandas as pd
import streamlit as st
from snowflake.snowpark import Session

from ml_governance.common import qualify

# Governance store, overridable from the sidebar for a different deployment.
DEFAULT_DB = os.getenv("COOKBOOK_MODEL_GOVERNANCE", "COOKBOOK_MODEL_GOVERNANCE")
DEFAULT_SCHEMA = os.getenv("ML_GOVERNANCE_SCHEMA", "GOVERNANCE")

STATE_ORDER = [
    "DRAFT",
    "TO BE REVIEWED",
    "IN REVIEW",
    "CERTIFIED",
    "REJECTED",
    "DEPRECATED",
]

# States a reviewer acts on, in the order they appear in the queue.
QUEUE_STATES = ["IN REVIEW", "TO BE REVIEWED", "DRAFT"]

@st.cache_resource(show_spinner=False)
def get_session() -> Session:
    """Active SiS session, or one built from a named connection locally."""
    try:
        from snowflake.snowpark.context import get_active_session

        return get_active_session()
    except Exception:  # noqa: BLE001 - normal when running locally
        connection_name = os.getenv("SNOWFLAKE_DEFAULT_CONNECTION_NAME") or "default"
        return Session.builder.config("connection_name", connection_name).create()

def store() -> tuple[str, str]:
    """Governance database and schema currently selected in the sidebar."""
    return (
        st.session_state.get("gov_db", DEFAULT_DB),
        st.session_state.get("gov_schema", DEFAULT_SCHEMA),
    )

def table(name: str) -> str:
    db, schema = store()
    # db and schema can be typed into the sidebar, so check them as identifiers.
    return qualify(f"{db}.{schema}.{name}")

def query(sql: str, params: list[Any] | None = None) -> pd.DataFrame:
    """Run a read query and return a DataFrame. Cached per SQL + params."""
    return _cached_query(sql, tuple(params or ()))

@st.cache_data(ttl=30, show_spinner=False)
def _cached_query(sql: str, params: tuple) -> pd.DataFrame:
    session = get_session()
    return session.sql(sql, params=list(params) if params else None).to_pandas()

def clear_cache() -> None:
    """Drop cached reads after a write so the UI reflects the new state."""
    _cached_query.clear()

# ─── Reads ──────────────────────────────────────────────────────────────────────

def current_role() -> str:
    return str(query("SELECT CURRENT_ROLE() AS R").iloc[0]["R"])

@st.cache_data(ttl=300, show_spinner=False)
def available_roles() -> list[str]:
    """Roles offered in the acting-role switcher.

    SHOW ROLES lists what the session can see; SHOW GRANTS TO USER adds roles granted
    directly to the user. Neither guarantees USE ROLE succeeds, so a failed switch is
    reported in the sidebar rather than filtered out here.
    """
    session = get_session()
    roles: set[str] = set()
    try:
        roles.update(
            str(r.as_dict()["name"]) for r in session.sql("SHOW ROLES").collect() if r.as_dict().get("name")
        )
    except Exception:  # noqa: BLE001
        pass
    try:
        user = str(session.sql("SELECT CURRENT_USER() AS U").collect()[0]["U"])
        rows = session.sql(f'SHOW GRANTS TO USER "{user}"').collect()
        roles.update(str(r.as_dict()["role"]) for r in rows if r.as_dict().get("role"))
    except Exception:  # noqa: BLE001
        pass
    return sorted(roles)

def store_exists() -> bool:
    db, schema = store()
    try:
        # INFORMATION_SCHEMA must be qualified with the target database: unqualified,
        # it resolves against the session's current database, which may be unset.
        df = query(
            f"SELECT COUNT(*) AS N FROM {qualify(db)}.INFORMATION_SCHEMA.SCHEMATA WHERE SCHEMA_NAME = ?",
            [schema],
        )
        return int(df.iloc[0]["N"]) > 0
    except Exception:  # noqa: BLE001 - database itself may not exist
        return False

def fleet() -> pd.DataFrame:
    """One row per model version, from the governance status view."""
    return query(f"SELECT * FROM {table('V_MODEL_GOVERNANCE_STATUS')}")

def inventory() -> pd.DataFrame:
    return query(f"SELECT * FROM {table('MODEL_INVENTORY')} ORDER BY MODEL_FQN, MODEL_VERSION")

def approvals(model_fqn: str, version: str) -> pd.DataFrame:
    return query(
        f"SELECT * FROM {table('MODEL_APPROVALS')} "
        "WHERE MODEL_FQN = ? AND MODEL_VERSION = ? ORDER BY RECORDED_AT",
        [model_fqn, version],
    )

def latest_card(model_fqn: str, version: str) -> tuple[dict[str, Any], int, float] | None:
    """Most recent persisted card as (card, card_version, completeness)."""
    df = query(
        f"SELECT CARD_VERSION, CARD, COMPLETENESS FROM {table('MODEL_CARDS')} "
        "WHERE MODEL_FQN = ? AND MODEL_VERSION = ? "
        "ORDER BY CARD_VERSION DESC LIMIT 1",
        [model_fqn, version],
    )
    if df.empty:
        return None
    row = df.iloc[0]
    card = json.loads(row["CARD"]) if isinstance(row["CARD"], str) else row["CARD"]
    completeness = float(row["COMPLETENESS"]) if pd.notna(row["COMPLETENESS"]) else 0.0
    return card, int(row["CARD_VERSION"]), completeness

def card_history(model_fqn: str, version: str) -> pd.DataFrame:
    return query(
        f"SELECT CARD_VERSION, COMPLETENESS, GENERATED_AT, GENERATED_BY "
        f"FROM {table('MODEL_CARDS')} "
        "WHERE MODEL_FQN = ? AND MODEL_VERSION = ? ORDER BY CARD_VERSION DESC",
        [model_fqn, version],
    )

def explanations_global(model_fqn: str, version: str) -> pd.DataFrame:
    return query(
        "SELECT FEATURE_NAME, CLASS_LABEL, MEAN_ABS_SHAP, MEAN_SHAP, IMPORTANCE_RANK, "
        f"SAMPLE_ROWS, COMPUTED_AT FROM {table('MODEL_EXPLANATIONS_GLOBAL')} "
        "WHERE MODEL_FQN = ? AND MODEL_VERSION = ? "
        "QUALIFY ROW_NUMBER() OVER (PARTITION BY FEATURE_NAME, CLASS_LABEL "
        "  ORDER BY COMPUTED_AT DESC) = 1 "
        "ORDER BY IMPORTANCE_RANK",
        [model_fqn, version],
    )

def explanations_local(model_fqn: str, version: str, keys: int = 50) -> pd.DataFrame:
    """Per-prediction attributions from the most recent collection batch only.

    Every collection run appends a new batch, so without the COMPUTED_AT filter the
    same prediction appears once per run and the chart draws coincident bars.
    """
    return query(
        "WITH latest AS ("
        "  SELECT ROW_KEY, FEATURE_NAME, SHAP_VALUE, FEATURE_VALUE, CLASS_LABEL "
        f"  FROM {table('MODEL_EXPLANATIONS_LOCAL')} "
        "  WHERE MODEL_FQN = ? AND MODEL_VERSION = ? "
        f"    AND COMPUTED_AT = (SELECT MAX(COMPUTED_AT) FROM {table('MODEL_EXPLANATIONS_LOCAL')} "
        "                       WHERE MODEL_FQN = ? AND MODEL_VERSION = ?)"
        "), sampled AS ("
        f"  SELECT DISTINCT ROW_KEY FROM latest ORDER BY ROW_KEY LIMIT {int(keys)}"
        ") "
        "SELECT l.* FROM latest l JOIN sampled s ON l.ROW_KEY = s.ROW_KEY "
        "ORDER BY l.ROW_KEY",
        [model_fqn, version, model_fqn, version],
    )

def lineage(model_fqn: str, version: str) -> pd.DataFrame:
    """Edges from the most recent snapshot only, so the view is point-in-time."""
    return query(
        "SELECT DIRECTION, DISTANCE, SOURCE_NAME, SOURCE_DOMAIN, TARGET_NAME, "
        f"TARGET_DOMAIN, DISCOVERED_VIA, CAPTURED_AT FROM {table('MODEL_LINEAGE_SNAPSHOT')} "
        "WHERE MODEL_FQN = ? AND MODEL_VERSION = ? "
        f"AND SNAPSHOT_ID = (SELECT SNAPSHOT_ID FROM {table('MODEL_LINEAGE_SNAPSHOT')} "
        "  WHERE MODEL_FQN = ? AND MODEL_VERSION = ? ORDER BY CAPTURED_AT DESC LIMIT 1) "
        "ORDER BY DIRECTION, DISTANCE",
        [model_fqn, version, model_fqn, version],
    )

def fairness(model_fqn: str, version: str) -> pd.DataFrame:
    """Metrics from the most recent evaluation."""
    return query(
        "SELECT SEGMENT_COLUMN, SEGMENT_VALUE, IS_REFERENCE, ROW_COUNT, METRIC_NAME, "
        f"METRIC_VALUE, DISPARITY_VS_REF, SCORED_TABLE FROM {table('MODEL_FAIRNESS_METRICS')} "
        "WHERE MODEL_FQN = ? AND MODEL_VERSION = ? "
        f"AND EVALUATION_ID = (SELECT EVALUATION_ID FROM {table('MODEL_FAIRNESS_METRICS')} "
        "  WHERE MODEL_FQN = ? AND MODEL_VERSION = ? ORDER BY COMPUTED_AT DESC LIMIT 1)",
        [model_fqn, version, model_fqn, version],
    )
```

### `app/console/detail.py`

Copy code

```
"""Model detail: every piece of evidence collected for one model version."""

from __future__ import annotations

import json
from typing import Any

import altair as alt
import pandas as pd
import streamlit as st

from ml_governance.config import REQUIRED_EVIDENCE

from . import data, ui

def _fmt(value: Any) -> Any:
    if value is None or (isinstance(value, float) and pd.isna(value)):
        return "—"
    return value

# ─── Tabs ───────────────────────────────────────────────────────────────────────

def _tab_overview(row: pd.Series, card: dict[str, Any] | None) -> None:
    doc = (card or {}).get("documentation", {})
    reg = (card or {}).get("registry_metadata", {})
    train = (card or {}).get("training_run", {})

    left, right = st.columns(2, gap="large")

    with left:
        st.markdown("##### Purpose and scope")
        ui.kv_block(
            [
                ("Use case", _fmt(doc.get("use_case") or row.get("USE_CASE"))),
                ("Business owner", _fmt(doc.get("business_owner") or row.get("BUSINESS_OWNER"))),
                ("Model owner (role)", _fmt(row.get("MODEL_OWNER"))),
                ("Intended use", _fmt(doc.get("intended_use"))),
                ("Out of scope", _fmt(doc.get("out_of_scope_use"))),
            ],
            mono_keys={"Model owner (role)"},
        )

        st.markdown("##### How it was trained")
        if train.get("found"):
            ui.kv_block(
                [
                    ("Experiment", _fmt(train.get("experiment"))),
                    ("Run", _fmt(train.get("run_name"))),
                    ("Started", _fmt(train.get("started_at"))),
                ],
                mono_keys={"Experiment", "Run"},
            )
            params = train.get("parameters") or {}
            if params:
                st.caption("Training parameters")
                rows = {"Parameter": list(params.keys()), "Value": [str(v) for v in params.values()]}
                st.dataframe(
                    pd.DataFrame(rows),
                    hide_index=True,
                    use_container_width=True,
                )
        else:
            ui.empty("No ML Experiments run linked to this version.")

    with right:
        st.markdown("##### Model as registered")
        ui.kv_block(
            [
                ("Model type", _fmt(reg.get("model_type"))),
                ("Task", _fmt(reg.get("task"))),
                ("Registered", _fmt(reg.get("created_on"))),
                ("Default version", _fmt(reg.get("default_version"))),
                ("All versions", _fmt(reg.get("all_versions"))),
                ("Functions", _fmt(", ".join(reg.get("functions", [])) or None)),
                ("Comment", _fmt(reg.get("comment"))),
            ],
            mono_keys={"Model type", "Task", "Default version", "All versions", "Functions"},
        )

        metrics = reg.get("metrics") or {}
        if metrics:
            st.markdown("##### Metrics recorded on the version")
            st.dataframe(
                pd.DataFrame({"Metric": list(metrics.keys()), "Value": list(metrics.values())}),
                hide_index=True,
                use_container_width=True,
                column_config={"Value": st.column_config.NumberColumn(format="%.4f")},
            )

        services = reg.get("inference_services") or []
        st.markdown("##### Inference services")
        if services:
            st.dataframe(pd.DataFrame(services), hide_index=True, use_container_width=True)
        else:
            ui.empty("No inference service is running this version.")

def _tab_signature(card: dict[str, Any] | None) -> None:
    reg = (card or {}).get("registry_metadata", {})
    inputs = reg.get("input_features") or []
    outputs = reg.get("outputs") or []

    if not inputs and not outputs:
        ui.empty(
            "No signature captured for this version.",
            "The card reads the PREDICT function's signature from the registry.",
        )
        return

    left, right = st.columns(2, gap="large")
    with left:
        st.markdown(f"##### Inputs ({len(inputs)})")
        if inputs:
            st.dataframe(
                pd.DataFrame(inputs).rename(columns={"name": "Feature", "dtype": "Type"}),
                hide_index=True,
                use_container_width=True,
            )
        else:
            ui.empty("No inputs recorded.")
    with right:
        st.markdown(f"##### Outputs ({len(outputs)})")
        if outputs:
            st.dataframe(
                pd.DataFrame(outputs).rename(columns={"name": "Output", "dtype": "Type"}),
                hide_index=True,
                use_container_width=True,
            )
        else:
            ui.empty("No outputs recorded.")
    st.caption("Signature of the PREDICT function, as registered in the Model Registry.")

def _tab_explainability(model_fqn: str, version: str) -> None:
    glob = data.explanations_global(model_fqn, version)
    if glob.empty:
        ui.empty(
            "No feature attribution stored for this version.",
            "Requires an EXPLAIN function on the model version. Log with "
            'options={"enable_explainability": True} to guarantee one.',
        )
        return

    classes = sorted({c for c in glob["CLASS_LABEL"].dropna().unique()})
    if classes:
        chosen = st.selectbox("Class", classes, help="Multiclass models produce attributions per class.")
        glob = glob[glob["CLASS_LABEL"] == chosen]

    sample_rows = int(glob["SAMPLE_ROWS"].max()) if "SAMPLE_ROWS" in glob else 0
    st.caption(
        f"Shapley values from the registry's native `explain`, averaged over {sample_rows:,} sampled rows."
    )

    chart = (
        alt.Chart(glob)
        .mark_bar(cornerRadiusEnd=3, color="#29B5E8")
        .encode(
            y=alt.Y("FEATURE_NAME:N", sort="-x", title=None, axis=alt.Axis(labelLimit=260)),
            x=alt.X("MEAN_ABS_SHAP:Q", title="mean |SHAP|"),
            tooltip=[
                alt.Tooltip("FEATURE_NAME", title="Feature"),
                alt.Tooltip("MEAN_ABS_SHAP", title="mean |SHAP|", format=".5f"),
                alt.Tooltip("MEAN_SHAP", title="mean SHAP", format=".5f"),
                alt.Tooltip("IMPORTANCE_RANK", title="Rank"),
            ],
        )
        .properties(height=alt.Step(26))
    )
    st.altair_chart(chart, use_container_width=True)

    with st.expander("Global attribution values"):
        st.dataframe(
            glob[["IMPORTANCE_RANK", "FEATURE_NAME", "MEAN_ABS_SHAP", "MEAN_SHAP", "SAMPLE_ROWS"]],
            hide_index=True,
            use_container_width=True,
            column_config={
                "IMPORTANCE_RANK": "Rank",
                "FEATURE_NAME": "Feature",
                "MEAN_ABS_SHAP": st.column_config.NumberColumn("mean |SHAP|", format="%.5f"),
                "MEAN_SHAP": st.column_config.NumberColumn("mean SHAP", format="%.5f"),
                "SAMPLE_ROWS": "Sample rows",
            },
        )

    local = data.explanations_local(model_fqn, version)
    st.markdown("##### Per-prediction attribution")
    if local.empty:
        ui.empty(
            "No per-prediction attributions stored.",
            "Set scored_data.row_key_column in the config to make local SHAP traceable.",
        )
        return

    keys = [k for k in local["ROW_KEY"].dropna().unique().tolist() if k]
    if not keys:
        ui.empty("Local attributions were stored without a row key, so they cannot be traced.")
        return

    key = st.selectbox(
        "Prediction",
        keys,
        help="This is the evidence behind a per-prediction 'why this score' question.",
    )
    one = local[local["ROW_KEY"] == key].copy()
    one["DIRECTION"] = one["SHAP_VALUE"].apply(lambda v: "increases" if v > 0 else "decreases")
    chart = (
        alt.Chart(one)
        .mark_bar(cornerRadiusEnd=3)
        .encode(
            y=alt.Y("FEATURE_NAME:N", sort="-x", title=None, axis=alt.Axis(labelLimit=260)),
            x=alt.X("SHAP_VALUE:Q", title="SHAP contribution"),
            color=alt.Color(
                "DIRECTION:N",
                scale=alt.Scale(domain=["increases", "decreases"], range=["#C0392B", "#1E8E3E"]),
                legend=alt.Legend(title="Effect on score", orient="bottom"),
            ),
            tooltip=[
                alt.Tooltip("FEATURE_NAME", title="Feature"),
                alt.Tooltip("FEATURE_VALUE", title="Value"),
                alt.Tooltip("SHAP_VALUE", title="SHAP", format=".5f"),
            ],
        )
        .properties(height=alt.Step(26))
    )
    st.altair_chart(chart, use_container_width=True)

# Node fill per object domain, so the shape of the chain is readable without
# reading every label.
DOMAIN_FILLS = {
    "MODEL": ("#E7F6FD", "#29B5E8"),
    "VIEW": ("#F5F8FA", "#8C9BA5"),
    "TABLE": ("#FFFFFF", "#8C9BA5"),
}
DEFAULT_FILL = ("#FFFFFF", "#B6C2CC")

# Solid where the Registry reported the edge itself, dashed where it was found by
# walking the account's object lineage.
VIA_STYLES = {"MODEL_VERSION_API": "solid", "GET_LINEAGE": "dashed"}

def _dot_id(name: str) -> str:
    return str(name).replace('"', '\\"')

def _lineage_dot(edges: pd.DataFrame, model_fqn: str) -> str:
    """Build a left-to-right DOT graph from the captured edges.

    Rendered client-side by st.graphviz_chart, which accepts a DOT string, so this
    needs no graph library and nothing extra at deploy time.
    """
    domains: dict[str, str] = {}
    for _, e in edges.iterrows():
        domains.setdefault(str(e["SOURCE_NAME"]), str(e["SOURCE_DOMAIN"] or ""))
        domains.setdefault(str(e["TARGET_NAME"]), str(e["TARGET_DOMAIN"] or ""))

    lines = [
        "digraph lineage {",
        "  rankdir=LR;",
        '  bgcolor="transparent";',
        "  nodesep=0.35; ranksep=0.55;",
        '  node [shape=box style="rounded,filled" fontname="Inter" fontsize=10 '
        'penwidth=1.2 margin="0.16,0.09"];',
        '  edge [color="#8C9BA5" arrowsize=0.7 penwidth=1.1];',
    ]

    for name, domain in domains.items():
        fill, border = DOMAIN_FILLS.get(domain.upper(), DEFAULT_FILL)
        leaf = name.split(".")[-1]
        is_model = name.upper() == model_fqn.upper()
        # Full name in the tooltip: leaf names keep the boxes narrow enough to read
        # when a chain has many hops.
        lines.append(
            f'  "{_dot_id(name)}" [label="{leaf}\\n{domain}" '
            f'fillcolor="{fill}" color="{border}" '
            f'penwidth={2.2 if is_model else 1.2} tooltip="{_dot_id(name)}"];'
        )

    for _, e in edges.iterrows():
        style = VIA_STYLES.get(str(e["DISCOVERED_VIA"]).upper(), "solid")
        lines.append(
            f'  "{_dot_id(e["SOURCE_NAME"])}" -> "{_dot_id(e["TARGET_NAME"])}" '
            f'[style={style} tooltip="found via {e["DISCOVERED_VIA"]}"];'
        )

    lines.append("}")
    return "\n".join(lines)

def _tab_lineage(model_fqn: str, version: str) -> None:
    edges = data.lineage(model_fqn, version)
    if edges.empty:
        ui.empty(
            "No provenance captured for this version.",
            "Upstream lineage requires the model to have been logged with a Snowpark "
            "DataFrame as sample_input_data.",
        )
        return

    captured = pd.to_datetime(edges["CAPTURED_AT"]).max()
    st.caption(
        f"Point-in-time snapshot captured {captured:%Y-%m-%d %H:%M}, not a live query. "
        "An auditor needs what was true when the model was approved."
    )

    st.graphviz_chart(_lineage_dot(edges, model_fqn), use_container_width=True)
    st.caption(
        "Left to right, data flows into the model. Solid edges were reported by "
        "`ModelVersion.lineage()`; dashed edges were found by walking object lineage "
        "upstream with `GET_LINEAGE`. Hover a box for its fully qualified name."
    )

    with st.expander(f"All captured edges ({len(edges)})"):
        st.dataframe(
            edges[
                [
                    "DIRECTION",
                    "DISTANCE",
                    "SOURCE_NAME",
                    "SOURCE_DOMAIN",
                    "TARGET_NAME",
                    "TARGET_DOMAIN",
                    "DISCOVERED_VIA",
                ]
            ],
            hide_index=True,
            use_container_width=True,
            column_config={
                "DIRECTION": "Direction",
                "DISTANCE": "Hops",
                "SOURCE_NAME": "Source",
                "SOURCE_DOMAIN": "Source domain",
                "TARGET_NAME": "Target",
                "TARGET_DOMAIN": "Target domain",
                "DISCOVERED_VIA": "Found via",
            },
        )

def _tab_performance(model_fqn: str, version: str) -> None:
    fair = data.fairness(model_fqn, version)
    if fair.empty:
        ui.empty(
            "No segment performance stored for this version.",
            "Add a scored_data block with label_column, prediction_column and segment_columns to the config.",
        )
        return

    scored = fair["SCORED_TABLE"].dropna().unique()
    if len(scored):
        st.caption(f"Sliced over `{scored[0]}`. Disparity is a ratio against the reference segment.")

    worst = fair.dropna(subset=["DISPARITY_VS_REF"]).copy()
    if not worst.empty:
        worst["GAP"] = (worst["DISPARITY_VS_REF"] - 1.0).abs()
        top = worst.sort_values("GAP", ascending=False).iloc[0]
        st.metric(
            "Largest divergence from parity",
            f"{top['DISPARITY_VS_REF']:.3f}×",
            help="1.000 means parity with the reference segment.",
        )
        st.caption(f"{top['METRIC_NAME']} for {top['SEGMENT_COLUMN']} = {top['SEGMENT_VALUE']}")

    st.info(
        "This is evidence of outcome differences, not a compliance determination. Which "
        "attributes are protected and what disparity matters are decisions for your risk "
        "and legal functions.",
        icon=":material/balance:",
    )

    for segment_col in sorted(fair["SEGMENT_COLUMN"].unique()):
        block = fair[fair["SEGMENT_COLUMN"] == segment_col]
        reference = block[block["IS_REFERENCE"]]["SEGMENT_VALUE"].unique()
        ref_label = reference[0] if len(reference) else "—"
        st.markdown(f"##### {segment_col}  ·  reference: `{ref_label}`")

        # Pivot on the segment value alone. Row counts are merged back afterwards:
        # carrying ROW_COUNT through the pivot index collides with a metric of the
        # same name when reset_index runs.
        values = block.pivot_table(
            index="SEGMENT_VALUE",
            columns="METRIC_NAME",
            values="METRIC_VALUE",
            aggfunc="first",
        )
        values.columns = [str(c) for c in values.columns]
        values = values.reset_index()
        counts = block.groupby("SEGMENT_VALUE", as_index=False)["ROW_COUNT"].max()
        values = counts.merge(values, on="SEGMENT_VALUE", how="right")
        st.dataframe(
            values,
            hide_index=True,
            use_container_width=True,
            column_config={"SEGMENT_VALUE": "Segment", "ROW_COUNT": "Rows"},
        )

        ratios = block.dropna(subset=["DISPARITY_VS_REF"])
        if not ratios.empty:
            chart = (
                alt.Chart(ratios)
                .mark_bar(cornerRadiusEnd=2)
                .encode(
                    y=alt.Y("SEGMENT_VALUE:N", title=None, axis=alt.Axis(labelLimit=200)),
                    x=alt.X("DISPARITY_VS_REF:Q", title="Disparity vs reference (1.0 = parity)"),
                    color=alt.Color(
                        "METRIC_NAME:N",
                        # Two columns so five long metric names do not run off the
                        # right edge in a narrow layout.
                        legend=alt.Legend(title="Metric", orient="bottom", columns=2),
                    ),
                    yOffset="METRIC_NAME:N",
                    tooltip=[
                        alt.Tooltip("SEGMENT_VALUE", title="Segment"),
                        alt.Tooltip("METRIC_NAME", title="Metric"),
                        alt.Tooltip("METRIC_VALUE", title="Value", format=".4f"),
                        alt.Tooltip("DISPARITY_VS_REF", title="Disparity", format=".3f"),
                    ],
                )
                .properties(height=alt.Step(18))
            )
            rule = (
                alt.Chart(pd.DataFrame({"x": [1.0]}))
                .mark_rule(color="#5D6D7E", strokeDash=[4, 3])
                .encode(x="x:Q")
            )
            st.altair_chart(chart + rule, use_container_width=True)

def _tab_trail(model_fqn: str, version: str) -> None:
    trail = data.approvals(model_fqn, version)
    if trail.empty:
        ui.empty("No decisions recorded for this version.")
        return

    st.caption("Append-only. A reversal appears as a new row, never as an edit.")
    from .review import _render_trail

    _render_trail(trail)

    with st.expander("Trail as a table"):
        st.dataframe(
            trail[
                [
                    "RECORDED_AT",
                    "FROM_STATE",
                    "TO_STATE",
                    "ACTOR_USER",
                    "ACTOR_ROLE",
                    "RATIONALE",
                    "EVIDENCE_REF",
                ]
            ],
            hide_index=True,
            use_container_width=True,
            column_config={
                "RECORDED_AT": st.column_config.DatetimeColumn("Recorded", format="YYYY-MM-DD HH:mm"),
                "FROM_STATE": "From",
                "TO_STATE": "To",
                "ACTOR_USER": "User",
                "ACTOR_ROLE": "Role",
                "RATIONALE": "Rationale",
                "EVIDENCE_REF": "Evidence ref",
            },
        )

def _tab_card(model_fqn: str, version: str, card: dict[str, Any] | None) -> None:
    history = data.card_history(model_fqn, version)
    if history.empty and not card:
        ui.empty(
            "No model card has been generated for this version.",
            "Run scripts/govern_model.py to collect evidence and build one.",
        )
        return

    if not history.empty:
        st.markdown("##### Card versions")
        shown = history.copy()
        shown["COMPLETENESS"] = 100 * shown["COMPLETENESS"]
        st.dataframe(
            shown,
            hide_index=True,
            use_container_width=True,
            column_config={
                "CARD_VERSION": "Version",
                "COMPLETENESS": st.column_config.ProgressColumn(
                    "Completeness",
                    min_value=0,
                    max_value=100,
                    format="%.0f%%",
                    help="Share of the card's expected sections that were collected.",
                ),
                "GENERATED_AT": st.column_config.DatetimeColumn("Generated", format="YYYY-MM-DD HH:mm"),
                "GENERATED_BY": "By",
            },
        )
        st.caption("Recollection increments the version rather than overwriting, so history survives.")

    if not card:
        return

    gaps = card.get("gaps") or []
    st.markdown("##### Known gaps")
    if gaps:
        for g in gaps:
            st.warning(f"**{g.get('section')}** — {g.get('reason')}", icon=":material/report:")
    else:
        st.success("None. Every expected section was collected.", icon=":material/check_circle:")

    with st.expander("Full card JSON"):
        st.json(card, expanded=False)
    st.download_button(
        "Download card JSON",
        data=json.dumps(card, indent=2, default=str),
        file_name=f"model_card_{model_fqn.split('.')[-1]}_{version}.json",
        mime="application/json",
    )

# ─── Entry point ────────────────────────────────────────────────────────────────

def render() -> None:
    fleet = data.fleet()
    if fleet.empty:
        ui.empty("Nothing registered in the governance store yet.")
        return

    models = sorted(fleet["MODEL_FQN"].unique())
    sel_l, sel_r, _ = st.columns([2, 1, 1.4])
    model_fqn = sel_l.selectbox("Model", models, format_func=lambda f: f.split(".")[-1])
    versions = sorted(fleet[fleet["MODEL_FQN"] == model_fqn]["MODEL_VERSION"].unique())
    version = sel_r.selectbox("Version", versions)

    row = fleet[(fleet["MODEL_FQN"] == model_fqn) & (fleet["MODEL_VERSION"] == version)].iloc[0]
    loaded = data.latest_card(model_fqn, version)
    card = loaded[0] if loaded else None

    st.divider()

    head_l, head_r = st.columns([2.2, 1])
    with head_l:
        st.markdown(f"### {model_fqn.split('.')[-1]} · {version}")
        st.markdown(f'<div class="gov-fqn">{model_fqn}</div>', unsafe_allow_html=True)
    with head_r:
        st.markdown(
            ui.state_badge(row["LIFECYCLE_STATE"]) + " " + ui.risk_badge(row.get("RISK_TIER")),
            unsafe_allow_html=True,
        )
        promotable = str(row["LIFECYCLE_STATE"]) == "CERTIFIED"
        st.caption(
            "Promotable. The CI gate passes for this version."
            if promotable
            else "Not promotable. `check_promotion.py` exits non-zero."
        )

    required = REQUIRED_EVIDENCE.get(str(row.get("RISK_TIER") or "MEDIUM"), ())
    present = {
        "card": bool(pd.notna(row.get("CARD_COMPLETENESS"))),
        "explainability": bool(row.get("HAS_EXPLAINABILITY")),
        "lineage": bool(row.get("HAS_LINEAGE")),
        "fairness": bool(row.get("HAS_FAIRNESS")),
    }
    st.markdown("")
    ui.evidence_chips(present, required)
    if loaded:
        ui.completeness_meter(loaded[2], loaded[1])

    tabs = st.tabs(
        [
            "Overview",
            "Signature",
            "Explainability",
            "Provenance",
            "Segment performance",
            "Approval trail",
            "Card & gaps",
        ]
    )
    with tabs[0]:
        _tab_overview(row, card)
    with tabs[1]:
        _tab_signature(card)
    with tabs[2]:
        _tab_explainability(model_fqn, version)
    with tabs[3]:
        _tab_lineage(model_fqn, version)
    with tabs[4]:
        _tab_performance(model_fqn, version)
    with tabs[5]:
        _tab_trail(model_fqn, version)
    with tabs[6]:
        _tab_card(model_fqn, version, card)
```

### `app/console/overview.py`

Copy code

```
"""Overview: how a model moves from training to production, and what governs it.

The stage diagram is hand-authored because it describes the process. The lifecycle
diagram and transition table are generated from LEGAL_TRANSITIONS and
REQUIRED_EVIDENCE, so they cannot drift from the rules the code enforces.
"""

from __future__ import annotations

import pandas as pd
import streamlit as st

from ml_governance.config import REQUIRED_EVIDENCE
from ml_governance.state import ALL_STATES, LEGAL_TRANSITIONS, PROMOTABLE_STATES

from . import ui

# Who or what drives each stage.
AUTOMATED = ("automated", "#29B5E8", "#E7F6FD", "")
HUMAN = ("human decision", "#D9822B", "#FDF2E6", "human")
ENFORCED = ("platform-enforced", "#1E8E3E", "#EAF6EC", "enforced")

# (stage name, what happens, kind, what it writes)
STAGES = [
    (
        "Train and log",
        "A training job logs the model version to the Model Registry.",
        AUTOMATED,
        "Model Registry",
    ),
    (
        "Register",
        "The version enters the governance inventory at DRAFT. Nothing is assumed about it yet.",
        AUTOMATED,
        "MODEL_INVENTORY",
    ),
    (
        "Collect evidence",
        "Card, feature attribution, provenance snapshot and segment metrics are gathered from the platform.",
        AUTOMATED,
        "MODEL_CARDS + evidence tables",
    ),
    (
        "Submit",
        "The owner declares the version ready for review, with a rationale.",
        HUMAN,
        "MODEL_APPROVALS",
    ),
    (
        "Review",
        "A reviewer assesses the evidence. This console is where they read it.",
        HUMAN,
        "MODEL_APPROVALS",
    ),
    (
        "Certify or reject",
        "Refused unless the risk tier's evidence is complete and the approver is not the owner.",
        ENFORCED,
        "MODEL_INVENTORY + model tag",
    ),
    (
        "Promote",
        "The deployment pipeline checks the state and stops if the version is not certified.",
        ENFORCED,
        "check_promotion.py exit code",
    ),
    (
        "Operate and re-review",
        "Drift, retraining or a material change sends a certified version back to "
        "review; retirement deprecates it.",
        HUMAN,
        "MODEL_APPROVALS",
    ),
]

def _flow_diagram() -> str:
    """Stage boxes only. Connectors are drawn in CSS so they follow the grid."""
    parts = []
    for i, (name, desc, kind, writes) in enumerate(STAGES, start=1):
        label, color, bg, css = kind
        parts.append(
            f'<div class="gov-stage {css}">'
            f'<div class="num">{i:02d}</div>'
            f'<div class="name">{name}</div>'
            f'<div class="desc">{desc}</div>'
            f'<span class="tag" style="background:{bg};color:{color}">{label}</span>'
            f'<span class="writes">{writes}</span>'
            f"</div>"
        )
    return f'<div class="gov-flow">{"".join(parts)}</div>'

def _legend() -> str:
    items = []
    for label, color, _bg, _css in (AUTOMATED, HUMAN, ENFORCED):
        items.append(f'<span><span class="swatch" style="background:{color}"></span>{label}</span>')
    return f'<div class="gov-legend">{"".join(items)}</div>'

def _state_diagram() -> str:
    """The happy path in order. Branches are described in the table below it."""
    happy = ["DRAFT", "TO BE REVIEWED", "IN REVIEW", "CERTIFIED", "DEPRECATED"]
    boxes = "".join(
        f'<div class="gov-statebox" style="background:{ui.STATE_COLORS[s]}">{s}</div>' for s in happy
    )
    return f'<div class="gov-states">{boxes}</div>'

def render() -> None:
    st.markdown("##### From a trained model to a governed one")
    st.markdown(
        "Everything before **Submit** runs unattended in a pipeline. The decisions in "
        "the middle are human by design. The two green stages are the ones the platform "
        "refuses to let a human skip."
    )
    st.markdown(_flow_diagram(), unsafe_allow_html=True)
    st.markdown(_legend(), unsafe_allow_html=True)

    st.divider()

    # Three columns of prose, no tables: a dataframe in a narrow column truncates
    # its rightmost columns with no scroll affordance.
    auto_col, human_col, enforced_col = st.columns(3, gap="large")

    with auto_col:
        st.markdown("##### What is automated")
        st.markdown(
            "- **Evidence collection.** Read from the Registry, ML Experiments, "
            "`GET_LINEAGE` and a scored table, then persisted as a versioned card.\n"
            "- **Registration.** A version enters the inventory the first time evidence "
            "is collected, so nothing is governed only by being remembered.\n"
            "- **Gap recording.** A missing explain function or absent experiment is "
            "logged as a gap in the card rather than failing the run.\n"
            "- **The promotion gate.** `check_promotion.py` exits non-zero unless the "
            "version is certified with complete evidence."
        )

    with human_col:
        st.markdown("##### What stays a human decision")
        st.markdown(
            "- **Submitting for review**, with a rationale.\n"
            "- **Certifying or rejecting**, with a rationale. Evidence is assembled "
            "automatically; judging whether it is acceptable is not automatable.\n"
            "- **Setting the risk tier**, which determines what evidence is required.\n"
            "- **Deprecating** a version at retirement."
        )

    with enforced_col:
        st.markdown("##### What the platform enforces")
        st.markdown(
            "- **Legal transitions only.** No jump from DRAFT to CERTIFIED, and no "
            "silent un-certification.\n"
            "- **Risk-tiered evidence.** Certification is refused when the tier's "
            "evidence is missing.\n"
            "- **Four-eyes.** The role that owns the model cannot approve it.\n"
            "- **Mandatory rationale** on every transition.\n"
            "- **Append-only trail.** A reversal is a new row, never an edit."
        )

    st.divider()

    st.markdown("##### Required evidence by risk tier")
    st.caption(
        "Set per model in `governance_config.yml`. Certification is refused until the "
        "tier's evidence is present."
    )
    tiers = pd.DataFrame(
        [
            {
                "Risk tier": tier,
                "Model card": "card" in req,
                "Feature attribution": "explainability" in req,
                "Data provenance": "lineage" in req,
                "Segment performance": "fairness" in req,
            }
            for tier, req in REQUIRED_EVIDENCE.items()
        ]
    )
    st.dataframe(
        tiers,
        hide_index=True,
        use_container_width=True,
        column_config={
            c: st.column_config.CheckboxColumn(c)
            for c in (
                "Model card",
                "Feature attribution",
                "Data provenance",
                "Segment performance",
            )
        },
    )

    st.divider()

    st.markdown("##### Lifecycle states")
    st.caption(
        "State names match `SNOWFLAKE.TAGS.CERTIFICATION_STATUS` exactly, so the "
        "governance state and the Snowflake object tag never disagree."
    )
    st.markdown(_state_diagram(), unsafe_allow_html=True)
    st.markdown(
        f"Only **{', '.join(PROMOTABLE_STATES)}** permits serving traffic. Rejection "
        "returns a version to DRAFT for rework rather than ending its life, and a "
        "certified version can be sent back to review for recertification."
    )

    rows = []
    for state in ALL_STATES:
        allowed = LEGAL_TRANSITIONS.get(state, ())
        rows.append(
            {
                "State": state,
                "Means": ui.STATE_HELP.get(state, ""),
                "Can move to": ", ".join(allowed) if allowed else "— terminal —",
            }
        )
    st.dataframe(
        pd.DataFrame(rows),
        hide_index=True,
        use_container_width=True,
        column_config={
            "State": st.column_config.TextColumn("State", width="small"),
            "Means": st.column_config.TextColumn("Means", width="large"),
            "Can move to": st.column_config.TextColumn("Can move to", width="medium"),
        },
    )
    st.caption("Generated from the state machine in `ml_governance/state.py`.")

    st.divider()

    st.markdown("##### Where this fits in a deployment pipeline")
    st.code(
        """# after training and registering a new version
python scripts/govern_model.py --config projects/credit_risk/governance_config.yml

# immediately before anything that points traffic at a model
python scripts/check_promotion.py   # exits non-zero unless certified
""",
        language="bash",
    )
    st.markdown(
        "There is deliberately no override flag on the gate. Bypassing a control should "
        "require a reviewable change, not a command-line argument."
    )
```

### `app/console/portfolio.py`

Copy code

```
"""Portfolio view: the fleet-level answer to "what is the state of our models?"."""

from __future__ import annotations

import altair as alt
import pandas as pd
import streamlit as st

from . import data, ui

def _state_chart(fleet: pd.DataFrame) -> alt.Chart:
    counts = fleet["LIFECYCLE_STATE"].value_counts().rename_axis("STATE").reset_index(name="VERSIONS")
    order = [s for s in data.STATE_ORDER if s in set(counts["STATE"])]
    return (
        alt.Chart(counts)
        .mark_bar(cornerRadiusEnd=3)
        .encode(
            y=alt.Y("STATE:N", sort=order, title=None, axis=alt.Axis(labelLimit=200)),
            x=alt.X("VERSIONS:Q", title="Model versions", axis=alt.Axis(tickMinStep=1)),
            color=alt.Color(
                "STATE:N",
                scale=alt.Scale(
                    domain=list(ui.STATE_COLORS.keys()),
                    range=list(ui.STATE_COLORS.values()),
                ),
                legend=None,
            ),
            tooltip=["STATE", "VERSIONS"],
        )
        # Step sizes the chart from the band width, so bars keep a constant
        # thickness as categories are added instead of being squeezed together.
        .properties(height=alt.Step(34))
    )

def render() -> None:
    fleet = data.fleet()

    if fleet.empty:
        ui.empty(
            "No model versions are registered in the governance store yet.",
            "Run `python scripts/govern_model.py --connection <conn>` to register and "
            "collect evidence for the model in governance_config.yml.",
        )
        return

    certified = int((fleet["LIFECYCLE_STATE"] == "CERTIFIED").sum())
    in_queue = int(fleet["LIFECYCLE_STATE"].isin(["TO BE REVIEWED", "IN REVIEW"]).sum())
    high_risk = int((fleet["RISK_TIER"] == "HIGH").sum())

    c1, c2, c3, c4 = st.columns(4)
    c1.metric("Model versions", len(fleet))
    c2.metric("Certified", certified, help="The only state the CI promotion gate allows.")
    c3.metric("Awaiting review", in_queue)
    c4.metric("High risk", high_risk, help="HIGH tier requires all four kinds of evidence.")

    st.divider()

    left, right = st.columns([1, 1.35], gap="large")

    with left:
        st.markdown("##### Lifecycle distribution")
        st.altair_chart(_state_chart(fleet), use_container_width=True)

    with right:
        st.markdown("##### Evidence coverage")
        coverage = pd.DataFrame(
            {
                "Evidence": ["Model card", "Feature attribution", "Data provenance", "Segment performance"],
                "Versions with it": [
                    int(fleet["CARD_COMPLETENESS"].notna().sum()),
                    int(fleet["HAS_EXPLAINABILITY"].sum()),
                    int(fleet["HAS_LINEAGE"].sum()),
                    int(fleet["HAS_FAIRNESS"].sum()),
                ],
            }
        )
        # Scaled to 0-100: a printf format string is applied to the raw value, so a
        # fraction with "%.0f%%" would render a complete card as "1%".
        coverage["Coverage"] = 100 * coverage["Versions with it"] / len(fleet)
        st.dataframe(
            coverage,
            hide_index=True,
            use_container_width=True,
            column_config={
                "Coverage": st.column_config.ProgressColumn(
                    "Coverage",
                    min_value=0,
                    max_value=100,
                    format="%.0f%%",
                    help="Share of registered versions that have this evidence.",
                )
            },
        )

    st.divider()
    st.markdown("##### All model versions")

    view = fleet.copy()
    view["MODEL"] = view["MODEL_FQN"].str.split(".").str[-1]
    view["CARD_COMPLETENESS"] = 100 * view["CARD_COMPLETENESS"].fillna(0.0)

    st.dataframe(
        view[
            [
                "MODEL",
                "MODEL_VERSION",
                "LIFECYCLE_STATE",
                "RISK_TIER",
                "CARD_COMPLETENESS",
                "HAS_EXPLAINABILITY",
                "HAS_LINEAGE",
                "HAS_FAIRNESS",
                "MODEL_OWNER",
                "STATE_UPDATED_AT",
            ]
        ],
        hide_index=True,
        use_container_width=True,
        column_config={
            "MODEL": "Model",
            "MODEL_VERSION": "Version",
            "LIFECYCLE_STATE": "State",
            "RISK_TIER": "Risk",
            "CARD_COMPLETENESS": st.column_config.ProgressColumn(
                "Card completeness",
                min_value=0,
                max_value=100,
                format="%.0f%%",
                help=(
                    "Share of the model card's expected sections that were collected. "
                    "Anything missing is recorded as a named gap in the card."
                ),
            ),
            "HAS_EXPLAINABILITY": st.column_config.CheckboxColumn("Explain"),
            "HAS_LINEAGE": st.column_config.CheckboxColumn("Lineage"),
            "HAS_FAIRNESS": st.column_config.CheckboxColumn("Fairness"),
            "MODEL_OWNER": "Owner role",
            "STATE_UPDATED_AT": st.column_config.DatetimeColumn("State updated", format="YYYY-MM-DD HH:mm"),
        },
    )
    st.caption(
        f"Source: `{data.table('V_MODEL_GOVERNANCE_STATUS')}` — one row per model version, "
        "which is the query a platform team runs. Card completeness is the share of the "
        "model card's expected sections that were collected; whatever is missing is "
        "recorded as a named gap in the card."
    )
```

### `app/console/review.py`

Copy code

```
"""Review queue: the approval workflow, including the refusals.

Transitions go through `ml_governance.transition` rather than SQL, so the state
machine, the four-eyes rule and the evidence gate all apply exactly as they do
from the CLI. The refusals are the point of the demo, so they are surfaced rather
than hidden.
"""

from __future__ import annotations

import pandas as pd
import streamlit as st

from ml_governance import EvidenceIncomplete, TransitionError, transition
from ml_governance.config import REQUIRED_EVIDENCE, GovernanceConfig
from ml_governance.state import LEGAL_TRANSITIONS

from . import data, ui

def _config_for(row: pd.Series) -> GovernanceConfig:
    """Build a config for one inventory row, reusing the store the app points at."""
    db, schema = data.store()
    return GovernanceConfig.from_dict(
        {
            "model": {"fqn": row["MODEL_FQN"], "version": row["MODEL_VERSION"]},
            "governance": {"database": db, "schema": schema},
            "risk_tier": row.get("RISK_TIER") or "MEDIUM",
            "documentation": {
                "use_case": row.get("USE_CASE"),
                "business_owner": row.get("BUSINESS_OWNER"),
            },
        }
    )

def _evidence_present(fleet_row: pd.Series) -> dict[str, bool]:
    return {
        "card": bool(pd.notna(fleet_row.get("CARD_COMPLETENESS"))),
        "explainability": bool(fleet_row.get("HAS_EXPLAINABILITY")),
        "lineage": bool(fleet_row.get("HAS_LINEAGE")),
        "fairness": bool(fleet_row.get("HAS_FAIRNESS")),
    }

def _do_transition(cfg: GovernanceConfig, to_state: str, rationale: str) -> None:
    session = data.get_session()
    try:
        transition(session, cfg, to_state, rationale)
    except TransitionError as exc:
        st.session_state["queue_error"] = ("Refused by the state machine", str(exc))
    except EvidenceIncomplete as exc:
        st.session_state["queue_error"] = ("Refused: evidence incomplete", str(exc))
    else:
        st.session_state["queue_error"] = None
        st.session_state["queue_success"] = f"Moved to {to_state}."
    data.clear_cache()

def render() -> None:
    fleet = data.fleet()
    if fleet.empty:
        ui.empty("Nothing registered in the governance store yet.")
        return

    queue = fleet[fleet["LIFECYCLE_STATE"].isin(data.QUEUE_STATES)].copy()
    queue["ORDER"] = queue["LIFECYCLE_STATE"].map({s: i for i, s in enumerate(data.QUEUE_STATES)})
    queue = queue.sort_values(["ORDER", "STATE_UPDATED_AT"])

    if queue.empty:
        ui.empty(
            "No model versions are awaiting review.",
            "Everything registered is CERTIFIED, REJECTED or DEPRECATED. To demo the "
            "workflow, run scripts/reset_demo.py.",
        )
        return

    st.markdown("##### Awaiting a decision")
    label_map = {
        f"{r.MODEL_FQN.split('.')[-1]} {r.MODEL_VERSION}  ·  {r.LIFECYCLE_STATE}"
        f"  ·  {r.RISK_TIER or '—'} risk": idx
        for idx, r in queue.iterrows()
    }
    choice = st.radio(
        "Select a version to review",
        list(label_map.keys()),
        label_visibility="collapsed",
    )
    row = queue.loc[label_map[choice]]
    cfg = _config_for(row)

    st.divider()

    header_l, header_r = st.columns([2.4, 1])
    with header_l:
        st.markdown(f"### {row['MODEL_FQN'].split('.')[-1]} · {row['MODEL_VERSION']}")
        st.markdown(f'<div class="gov-fqn">{row["MODEL_FQN"]}</div>', unsafe_allow_html=True)
    with header_r:
        st.markdown(
            ui.state_badge(row["LIFECYCLE_STATE"]) + " " + ui.risk_badge(row.get("RISK_TIER")),
            unsafe_allow_html=True,
        )
        st.caption(ui.STATE_HELP.get(str(row["LIFECYCLE_STATE"]), ""))

    required = REQUIRED_EVIDENCE.get(str(row.get("RISK_TIER") or "MEDIUM"), ())
    present = _evidence_present(row)

    st.markdown("")
    ui.evidence_chips(present, required)

    card = data.latest_card(row["MODEL_FQN"], row["MODEL_VERSION"])
    if card:
        _, card_version, completeness = card
        ui.completeness_meter(completeness, card_version)

    missing = [k for k in required if not present.get(k)]
    if missing:
        st.warning(
            f"Certification will be refused: {row.get('RISK_TIER')} risk requires "
            f"{', '.join(ui.EVIDENCE_LABELS[m] for m in missing)}.",
            icon=":material/gpp_maybe:",
        )

    st.divider()

    left, right = st.columns([1.15, 1], gap="large")

    with left:
        st.markdown("##### Record a decision")

        legal = LEGAL_TRANSITIONS.get(str(row["LIFECYCLE_STATE"]), ())
        if not legal:
            st.info("This state is terminal. No transitions available.", icon=":material/block:")
        else:
            to_state = st.selectbox(
                "Move to",
                legal,
                help="Only transitions the state machine permits from the current state are listed.",
            )
            rationale = st.text_area(
                "Rationale",
                placeholder="Why this decision? Recorded permanently in MODEL_APPROVALS.",
                height=90,
            )
            acting = st.session_state.get("acting_role", "")
            st.caption(
                f"Recorded as **{acting}**. The model is owned by "
                f"`{row.get('MODEL_OWNER')}`; four-eyes refuses a decision by the owning role."
            )
            if st.button(
                f"Record: {to_state}",
                type="primary",
                disabled=not rationale.strip(),
                use_container_width=True,
            ):
                _do_transition(cfg, to_state, rationale.strip())
                st.rerun()
            if not rationale.strip():
                st.caption("A rationale is mandatory. An audit trail without reasons is not one.")

        err = st.session_state.get("queue_error")
        if err:
            st.error(f"**{err[0]}**\n\n{err[1]}", icon=":material/gavel:")
        ok = st.session_state.pop("queue_success", None)
        if ok:
            st.success(ok, icon=":material/check_circle:")

    with right:
        st.markdown("##### Approval trail so far")
        trail = data.approvals(row["MODEL_FQN"], row["MODEL_VERSION"])
        if trail.empty:
            ui.empty("No decisions recorded yet.")
        else:
            _render_trail(trail.tail(4))
            if len(trail) > 4:
                st.caption(f"Showing the last 4 of {len(trail)} decisions. Full trail in Model detail.")

def _render_trail(trail: pd.DataFrame) -> None:
    blocks = []
    for _, h in trail.iterrows():
        color = ui.STATE_COLORS.get(str(h["TO_STATE"]).upper(), "#8C9BA5")
        frm = h["FROM_STATE"] or "(new)"
        when = pd.to_datetime(h["RECORDED_AT"]).strftime("%Y-%m-%d %H:%M")
        blocks.append(
            f'<div class="gov-step">'
            f'<span class="dot" style="background:{color}"></span>'
            f'<span class="when">{when}</span>'
            f'<div class="what">{frm} &rarr; {h["TO_STATE"]}</div>'
            f'<div class="who">{h["ACTOR_USER"]} / {h["ACTOR_ROLE"]}</div>'
            f'<div class="why">{h["RATIONALE"]}</div>'
            f"</div>"
        )
    st.markdown("".join(blocks), unsafe_allow_html=True)
```

### `app/console/ui.py`

Copy code

```
"""Presentation helpers: state badges, KPI tiles, evidence checklist, CSS."""

from __future__ import annotations

from typing import Any

import pandas as pd
import streamlit as st

# One colour per lifecycle state, used for badges and the state distribution chart.
STATE_COLORS = {
    "DRAFT": "#8C9BA5",
    "TO BE REVIEWED": "#D9822B",
    "IN REVIEW": "#1279BF",
    "CERTIFIED": "#1E8E3E",
    "REJECTED": "#C0392B",
    "DEPRECATED": "#5D6D7E",
}

STATE_HELP = {
    "DRAFT": "Registered in the governance inventory. Not reviewable until submitted.",
    "TO BE REVIEWED": "Submitted by the model owner, waiting for a reviewer to pick up.",
    "IN REVIEW": "A reviewer is assessing the evidence. Next step is certify or reject.",
    "CERTIFIED": "Approved to serve traffic. The CI gate passes only in this state.",
    "REJECTED": "Sent back for rework. Returns to DRAFT rather than being terminal.",
    "DEPRECATED": "Retired. Terminal, no transitions out.",
}

RISK_COLORS = {"HIGH": "#C0392B", "MEDIUM": "#D9822B", "LOW": "#1E8E3E"}

EVIDENCE_LABELS = {
    "card": "Model card",
    "explainability": "Feature attribution",
    "lineage": "Data provenance",
    "fairness": "Segment performance",
}

CSS = """
<style>
  /* Tighten the default vertical rhythm so more evidence fits above the fold. */
  .block-container { padding-top: 2.2rem; max-width: 1400px; }

  .gov-badge {
    display: inline-block; padding: 0.18rem 0.62rem; border-radius: 999px;
    font-size: 0.74rem; font-weight: 600; letter-spacing: 0.04em;
    text-transform: uppercase; color: #fff; white-space: nowrap;
  }
  .gov-fqn {
    font-family: JetBrainsMono, monospace; font-size: 0.82rem; color: #5D6D7E;
  }
  .gov-panel {
    border: 1px solid #E1E8ED; border-radius: 0.5rem; padding: 0.9rem 1.1rem;
    background: #FFFFFF;
  }
  .gov-kv {
    display: flex; gap: 0.75rem; padding: 0.3rem 0; font-size: 0.88rem;
    align-items: baseline;
  }
  .gov-kv .k { color: #5D6D7E; flex: 0 0 40%; }
  .gov-kv .v { color: #11567F; font-weight: 500; flex: 1 1 auto; overflow-wrap: break-word; }
  .gov-kv .mono { font-family: JetBrainsMono, monospace; font-size: 0.82rem; }

  /* Evidence status pills. A single row that does not wrap mid-word, which is
     what st.columns of alert boxes does at narrower widths. */
  .gov-chips { display: flex; flex-wrap: wrap; gap: 0.5rem; margin: 0.25rem 0 0.5rem; }
  .gov-chip {
    display: inline-flex; align-items: center; gap: 0.4rem; white-space: nowrap;
    border: 1px solid; border-radius: 0.5rem; padding: 0.4rem 0.7rem; font-size: 0.85rem;
  }
  .gov-chip .mark { font-weight: 700; }
  .gov-chip .note { font-size: 0.76rem; opacity: 0.85; }

  /* Approval trail: vertical timeline with a marker per decision. */
  .gov-step { border-left: 2px solid #E1E8ED; padding: 0 0 1.05rem 1.1rem; margin-left: 0.4rem; }
  .gov-step:last-child { border-left-color: transparent; padding-bottom: 0; }
  .gov-step .dot {
    width: 11px; height: 11px; border-radius: 50%; margin-left: -1.62rem;
    display: inline-block; border: 2px solid #FFFFFF;
  }
  .gov-step .when { font-size: 0.74rem; color: #8C9BA5; margin-left: 0.5rem; }
  .gov-step .what { font-size: 0.9rem; font-weight: 600; margin-top: 0.25rem; }
  .gov-step .who  { font-size: 0.78rem; color: #5D6D7E; font-family: JetBrainsMono, monospace; }
  .gov-step .why  { font-size: 0.86rem; color: #11567F; margin-top: 0.3rem; }

  /* Process flow: a left-to-right series of connected stage boxes.

     A fixed grid rather than a wrapping flex row. With flex-wrap, an arrow drawn
     between boxes lands at the end of a wrapped row pointing into empty space.
     A grid makes the column count deterministic, so the connector can be drawn as
     a pseudo-element and suppressed on exactly the last column. */
  .gov-flow { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 0.9rem 1.5rem; }
  .gov-stage {
    position: relative; border: 1px solid #E1E8ED; border-radius: 0.5rem;
    padding: 0.6rem 0.7rem; background: #FFFFFF; border-top: 3px solid #29B5E8;
  }
  .gov-stage::after {
    content: "→"; position: absolute; right: -1.15rem; top: 50%;
    transform: translateY(-50%); color: #B6C2CC; font-size: 1rem; line-height: 1;
  }
  .gov-stage:nth-child(4n)::after { content: none; }
  .gov-stage:last-child::after { content: none; }
  .gov-stage.human { border-top-color: #D9822B; }
  .gov-stage.enforced { border-top-color: #1E8E3E; }
  .gov-stage .num { font-family: JetBrainsMono, monospace; font-size: 0.7rem; color: #8C9BA5; }
  .gov-stage .name { font-size: 0.88rem; font-weight: 600; margin: 0.1rem 0 0.25rem; }
  .gov-stage .desc { font-size: 0.76rem; color: #5D6D7E; line-height: 1.35; }
  .gov-stage .tag {
    display: inline-block; margin-top: 0.45rem; font-size: 0.68rem; font-weight: 600;
    letter-spacing: 0.03em; text-transform: uppercase; padding: 0.1rem 0.4rem;
    border-radius: 0.25rem;
  }
  .gov-stage .writes {
    display: block; margin-top: 0.4rem; font-family: JetBrainsMono, monospace;
    font-size: 0.68rem; color: #8C9BA5; overflow-wrap: break-word;
  }

  /* Lifecycle states: same connector technique, five columns. */
  .gov-states { display: grid; grid-template-columns: repeat(5, minmax(0, 1fr)); gap: 0.2rem 1.3rem; }
  .gov-statebox {
    position: relative; border-radius: 0.5rem; padding: 0.45rem 0.5rem; color: #FFFFFF;
    font-size: 0.74rem; font-weight: 600; letter-spacing: 0.02em; text-align: center;
  }
  .gov-statebox::after {
    content: "→"; position: absolute; right: -1.05rem; top: 50%;
    transform: translateY(-50%); color: #B6C2CC; font-size: 1rem; line-height: 1;
  }
  .gov-statebox:last-child::after { content: none; }

  /* Narrow viewports: halve the columns and move the suppressed connector with them. */
  @media (max-width: 1100px) {
    .gov-flow { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .gov-stage::after { content: "→"; }
    .gov-stage:nth-child(2n)::after { content: none; }
    .gov-stage:last-child::after { content: none; }
    .gov-states { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .gov-statebox::after { content: "→"; }
    .gov-statebox:nth-child(2n)::after { content: none; }
    .gov-statebox:last-child::after { content: none; }
  }

  .gov-legend { display: flex; flex-wrap: wrap; gap: 1rem; margin: 0.6rem 0; font-size: 0.78rem; }
  .gov-legend .swatch {
    display: inline-block; width: 24px; height: 3px; margin-right: 0.4rem;
    vertical-align: middle; border-radius: 2px;
  }
</style>
"""

def inject_css() -> None:
    st.markdown(CSS, unsafe_allow_html=True)

def state_badge(state: str) -> str:
    color = STATE_COLORS.get(str(state).upper(), "#8C9BA5")
    return f'<span class="gov-badge" style="background:{color}">{state}</span>'

def risk_badge(tier: str | None) -> str:
    if not tier:
        return ""
    color = RISK_COLORS.get(str(tier).upper(), "#8C9BA5")
    return f'<span class="gov-badge" style="background:{color}">{tier} risk</span>'

def kv(label: str, value: Any, mono: bool = False) -> str:
    shown = "—" if value in (None, "", "nan") or pd.isna(value) else value
    cls = "v mono" if mono else "v"
    return f'<div class="gov-kv"><span class="k">{label}</span><span class="{cls}">{shown}</span></div>'

def kv_block(pairs: list[tuple[str, Any]], mono_keys: set[str] | None = None) -> None:
    mono_keys = mono_keys or set()
    html = "".join(kv(k, v, mono=k in mono_keys) for k, v in pairs)
    st.markdown(html, unsafe_allow_html=True)

def evidence_chips(present: dict[str, bool], required: tuple[str, ...] | list[str]) -> None:
    """Show each evidence type as present / missing / not required for the tier."""
    chips = []
    for key, label in EVIDENCE_LABELS.items():
        if present.get(key):
            color, bg, mark, note = "#1E8E3E", "#EAF6EC", "&#10003;", "collected"
        elif key in required:
            color, bg, mark, note = "#C0392B", "#FBECEA", "&#10005;", "required, missing"
        else:
            color, bg, mark, note = "#5D6D7E", "#F1F4F6", "–", "not required"
        chips.append(
            f'<span class="gov-chip" style="border-color:{color};background:{bg};color:{color}">'
            f'<span class="mark">{mark}</span>{label}'
            f'<span class="note">{note}</span></span>'
        )
    st.markdown(f'<div class="gov-chips">{"".join(chips)}</div>', unsafe_allow_html=True)

def completeness_meter(completeness: float, card_version: int | None) -> None:
    pct = int(round((completeness or 0) * 100))
    caption = f"card v{card_version}" if card_version else "no card yet"
    st.progress(min(max(completeness or 0.0, 0.0), 1.0), text=f"Card completeness {pct}%  ·  {caption}")

def empty(message: str, hint: str | None = None) -> None:
    st.info(message, icon=":material/info:")
    if hint:
        st.caption(hint)
```

### `app/streamlit_app.py`

Copy code

```
"""Model Governance Console.

A read surface over the governance store, plus the approval workflow. Reads come
from V_MODEL_GOVERNANCE_STATUS and the evidence tables; decisions go through
ml_governance.transition so the state machine, four-eyes rule and evidence gate
apply exactly as they do from the CLI.

Local:
    SNOWFLAKE_DEFAULT_CONNECTION_NAME=<conn> streamlit run app/streamlit_app.py

Deployed to Streamlit in Snowflake, the active session is used automatically.
"""

from __future__ import annotations

import sys
from pathlib import Path

import streamlit as st

# The ml_governance package lives one level up from app/. Adding the artifact root
# to sys.path makes the same import work locally and from the SiS stage.
ROOT = Path(__file__).resolve().parent.parent
if str(ROOT) not in sys.path:
    sys.path.insert(0, str(ROOT))

from console import data, detail, overview, portfolio, review, ui  # noqa: E402

st.set_page_config(
    page_title="Model Governance Console",
    page_icon=":material/verified_user:",
    layout="wide",
    initial_sidebar_state="expanded",
)
ui.inject_css()

def _sidebar() -> str:
    with st.sidebar:
        st.markdown("### Model Governance")
        st.caption("Evidence and approvals for models in the Snowflake Model Registry.")

        view = st.radio(
            "View",
            ["Overview", "Portfolio", "Review queue", "Model detail"],
            label_visibility="collapsed",
        )

        st.divider()
        st.markdown("**Acting as**")

        session = data.get_session()
        try:
            current = data.current_role()
        except Exception as exc:  # noqa: BLE001 - surfaced below rather than crashing
            st.error(f"Could not read the current role: {exc}")
            return view

        roles = data.available_roles()
        options = sorted({current, *roles})
        picked = st.selectbox(
            "Role",
            options,
            index=options.index(current) if current in options else 0,
            label_visibility="collapsed",
            help=(
                "Approvals are recorded against this role. Four-eyes refuses a decision "
                "made by the role that owns the model, so switch to an approver role "
                "before certifying."
            ),
        )
        isolate = st.toggle(
            "Isolate role",
            value=True,
            help=(
                "Runs USE SECONDARY ROLES NONE. Snowflake activates all of a user's roles "
                "by default, which would let a broader role's privileges leak into the "
                "session and undercut the append-only guarantee."
            ),
        )

        if picked != current or st.session_state.get("isolate") != isolate:
            try:
                session.sql(f"USE ROLE {picked}").collect()
                session.sql(f"USE SECONDARY ROLES {'NONE' if isolate else 'ALL'}").collect()
                st.session_state["isolate"] = isolate
                data.clear_cache()
            except Exception as exc:  # noqa: BLE001
                st.error(f"Could not switch role: {exc}")

        st.session_state["acting_role"] = data.current_role()
        st.caption(f"Session role: `{st.session_state['acting_role']}`")

        st.divider()
        with st.expander("Governance store"):
            st.text_input("Database", value=data.DEFAULT_DB, key="gov_db")
            st.text_input("Schema", value=data.DEFAULT_SCHEMA, key="gov_schema")
            if st.button("Refresh data", use_container_width=True):
                data.clear_cache()
                st.rerun()

        st.divider()
        st.caption(
            "Certification requires the evidence the risk tier demands: HIGH needs card, "
            "explainability, lineage and fairness; MEDIUM drops fairness; LOW needs a card."
        )

    return view

def main() -> None:
    view = _sidebar()

    # The overview explains the process and reads nothing, so it stays available
    # even when the store is unreachable.
    if view == "Overview":
        st.title("How model governance works")
        st.caption(
            "The path a model version takes from training to production, and which parts "
            "of it are automated, human, or refused by the platform."
        )
        overview.render()
        return

    if not data.store_exists():
        db, schema = data.store()
        st.error(
            f"Governance store `{db}.{schema}` is not reachable with the current role.",
            icon=":material/error:",
        )
        st.markdown(
            "Create it with:\n\n"
            "```bash\n"
            "snow sql -f sql/01_setup.sql\n"
            "```\n\n"
            "If it exists, the acting role may lack `USAGE`. Switch role in the sidebar."
        )
        return

    st.title(
        {
            "Portfolio": "Model portfolio",
            "Review queue": "Review queue",
            "Model detail": "Model detail",
        }[view]
    )
    st.caption(
        {
            "Portfolio": "Every registered model version, its lifecycle state and which evidence exists.",
            "Review queue": "Versions awaiting a decision, with the evidence a reviewer needs to make it.",
            "Model detail": "All evidence collected for one model version.",
        }[view]
    )

    if view == "Portfolio":
        portfolio.render()
    elif view == "Review queue":
        review.render()
    else:
        detail.render()

main()
```

## `ml_governance/`

### `ml_governance/__init__.py`

Copy code

```
"""Model governance for the Snowflake Model Registry.

Produces the evidence needed to defend a model in production: what it is, why it
predicts what it predicts, where its data came from, how it performs across
segments, and who approved it.

Typical use:

    from ml_governance import GovernanceConfig, collect_evidence, get_session

    cfg = GovernanceConfig.from_file("governance_config.yml")
    session = get_session("<conn>")
    result = collect_evidence(session, cfg)
    print(result["card_version"], result["gaps"])
"""

from __future__ import annotations

from typing import Any

from snowflake.snowpark import Session

from .card import build_card, load_latest_card, persist_card
from .common import GapTracker, ensure_context, get_session
from .config import ConfigError, GovernanceConfig
from .evidence import default_output_path, render_evidence_pack
from .explain import compute_explanations
from .fairness import create_model_monitor, evaluate_fairness
from .lineage import capture_lineage
from .state import (
    ALL_STATES,
    CERTIFIED,
    DRAFT,
    IN_REVIEW,
    LEGAL_TRANSITIONS,
    REJECTED,
    TO_BE_REVIEWED,
    EvidenceIncomplete,
    TransitionError,
    approval_history,
    get_state,
    is_promotable,
    missing_evidence,
    register,
    transition,
)

__version__ = "0.1.0"

__all__ = [
    "ALL_STATES",
    "CERTIFIED",
    "DRAFT",
    "IN_REVIEW",
    "LEGAL_TRANSITIONS",
    "REJECTED",
    "TO_BE_REVIEWED",
    "ConfigError",
    "EvidenceIncomplete",
    "GapTracker",
    "GovernanceConfig",
    "TransitionError",
    "ensure_context",
    "approval_history",
    "build_card",
    "load_latest_card",
    "capture_lineage",
    "collect_evidence",
    "compute_explanations",
    "create_model_monitor",
    "default_output_path",
    "evaluate_fairness",
    "get_session",
    "get_state",
    "is_promotable",
    "missing_evidence",
    "persist_card",
    "register",
    "render_evidence_pack",
    "transition",
]

def collect_evidence(
    session: Session,
    cfg: GovernanceConfig,
    *,
    include_explainability: bool = True,
    include_lineage: bool = True,
    include_fairness: bool = True,
    evidence_path: str | None = None,
) -> dict[str, Any]:
    """Run the full collection pass and persist a new model card.

    Individual collectors never raise for expected absences (no explain function,
    no scored table, no experiment). They record a gap instead, so one missing
    source cannot prevent the rest of the evidence being captured.
    """
    gaps = GapTracker()

    # ModelVersion.run needs a current database to create its temporary stage, so
    # anchor the session on the model's own database before anything else.
    ensure_context(session, cfg.model.database, cfg.model.schema)

    register(session, cfg)

    explainability: dict[str, Any] | None = None
    lineage: dict[str, Any] | None = None
    fairness: dict[str, Any] | None = None

    if include_explainability:
        explainability = compute_explanations(session, cfg, gaps)
    if include_lineage:
        lineage = capture_lineage(session, cfg, gaps)
    if include_fairness:
        fairness = evaluate_fairness(session, cfg, gaps)
    if cfg.monitoring.create_model_monitor:
        create_model_monitor(session, cfg, gaps)

    state = get_state(session, cfg) or {}

    card = build_card(
        session,
        cfg,
        gaps,
        explainability=explainability,
        lineage=lineage,
        fairness=fairness,
        governance_state={
            "lifecycle_state": state.get("LIFECYCLE_STATE"),
            "risk_tier": state.get("RISK_TIER"),
            "state_updated_at": str(state.get("STATE_UPDATED_AT") or ""),
            "state_updated_by": state.get("STATE_UPDATED_BY"),
        },
    )

    html, path = render_evidence_pack(
        session,
        cfg,
        card,
        output_path=evidence_path or default_output_path(cfg),
    )
    card_version = persist_card(session, cfg, card, html)

    ok, reason = is_promotable(session, cfg)
    return {
        "card_version": card_version,
        "completeness": card["completeness"],
        "gaps": card["gaps"],
        "evidence_path": str(path) if path else None,
        "lifecycle_state": state.get("LIFECYCLE_STATE"),
        "promotable": ok,
        "promotable_reason": reason,
        "missing_evidence": missing_evidence(session, cfg),
        "explainability": explainability,
        "lineage": lineage,
        "fairness": fairness,
    }
```

### `ml_governance/card.py`

Copy code

```
"""Assemble a versioned model card from everything the platform already knows.

The card is deliberately built from live sources (Registry metadata, Experiments
runs, explainability, lineage, fairness) rather than from a hand-maintained
document, because a hand-maintained document is wrong within a month.

Anything that cannot be collected is recorded as an explicit gap and reflected in
a completeness score. A card that quietly omits a section looks complete and is
therefore worse than one that says "no fairness evaluation was run".
"""

from __future__ import annotations

import json
from typing import Any

from snowflake.ml.registry import Registry
from snowflake.snowpark import Session

from .common import GapTracker, bind_ts, now, qualify, sql_str
from .config import GovernanceConfig

# Sections a complete card is expected to have. Completeness is the fraction of
# these that carry real content.
EXPECTED_SECTIONS = (
    "identity",
    "documentation",
    "registry_metadata",
    "training_run",
    "explainability",
    "lineage",
    "fairness",
    "governance_state",
)

def build_card(
    session: Session,
    cfg: GovernanceConfig,
    gaps: GapTracker,
    explainability: dict[str, Any] | None = None,
    lineage: dict[str, Any] | None = None,
    fairness: dict[str, Any] | None = None,
    governance_state: dict[str, Any] | None = None,
) -> dict[str, Any]:
    """Build the structured card. Persisting it is persist_card's job."""
    card: dict[str, Any] = {
        "identity": {
            "model_fqn": cfg.model.fqn,
            "model_version": cfg.model.version,
            "risk_tier": cfg.risk_tier,
            "generated_at": now().isoformat(),
        },
        "documentation": {
            "use_case": cfg.documentation.use_case,
            "business_owner": cfg.documentation.business_owner,
            "intended_use": cfg.documentation.intended_use,
            "out_of_scope_use": cfg.documentation.out_of_scope_use,
        },
        "registry_metadata": _registry_metadata(session, cfg, gaps),
        "training_run": _training_run(session, cfg, gaps),
        "explainability": explainability or {"available": False},
        "lineage": lineage or {"edge_count": 0},
        "fairness": fairness or {"available": False},
        "governance_state": governance_state or {},
    }

    if not any(card["documentation"].values()):
        gaps.add(
            "documentation",
            "no documentation supplied in config; intended use and out-of-scope use "
            "cannot be inferred from the registry and must be written by a human",
        )

    card["completeness"] = _completeness(card)
    card["gaps"] = gaps.as_list()
    return card

def _completeness(card: dict[str, Any]) -> float:
    """Fraction of expected sections carrying real content."""
    present = 0
    for section in EXPECTED_SECTIONS:
        value = card.get(section)
        if not value:
            continue
        if section == "documentation" and not any(value.values()):
            continue
        if section == "explainability" and not value.get("available"):
            continue
        if section == "fairness" and not value.get("available"):
            continue
        if section == "lineage" and not value.get("edge_count"):
            continue
        if section == "training_run" and not value.get("found"):
            continue
        if isinstance(value, dict) and not any(v not in (None, {}, [], "") for v in value.values()):
            continue
        present += 1
    return round(present / len(EXPECTED_SECTIONS), 3)

def _registry_metadata(session: Session, cfg: GovernanceConfig, gaps: GapTracker) -> dict[str, Any]:
    """Read what the Model Registry knows: signature, metrics, task, owner."""
    out: dict[str, Any] = {}
    try:
        reg = Registry(session, database_name=cfg.model.database, schema_name=cfg.model.schema)
        model = reg.get_model(cfg.model.fqn)
        mv = model.version(cfg.model.version)
    except Exception as exc:  # noqa: BLE001
        gaps.add("registry_metadata", f"could not read model from registry: {exc}")
        return out

    try:
        functions = mv.show_functions()
        out["functions"] = [f["name"] for f in functions]
        signature = next(
            (f.get("signature") for f in functions if f["name"].upper() == "PREDICT"),
            None,
        )
        if signature is not None:
            out["input_features"] = [{"name": s.name, "dtype": str(s._dtype)} for s in signature.inputs]
            out["outputs"] = [{"name": s.name, "dtype": str(s._dtype)} for s in signature.outputs]
            out["feature_count"] = len(signature.inputs)
    except Exception as exc:  # noqa: BLE001
        gaps.add("registry_metadata", f"could not read model signature: {exc}")

    try:
        out["metrics"] = mv.show_metrics() or {}
    except Exception:  # noqa: BLE001
        out["metrics"] = {}
    try:
        out["comment"] = mv.comment
    except Exception:  # noqa: BLE001
        pass
    try:
        out["task"] = str(mv.get_model_task())
    except Exception:  # noqa: BLE001
        pass

    # Model-object level facts come from SHOW MODELS, which is the only place the
    # owning role and default version are exposed.
    try:
        rows = session.sql(
            f"SHOW MODELS LIKE {sql_str(qualify(cfg.model.name))} IN SCHEMA "
            f"{qualify(cfg.model.database + '.' + cfg.model.schema)}"
        ).collect()
        if rows:
            d = rows[0].as_dict()
            out["model_owner"] = d.get("owner")
            out["model_type"] = d.get("model_type")
            out["created_on"] = str(d.get("created_on"))
            out["default_version"] = d.get("default_version_name")
            out["all_versions"] = d.get("versions")
            out["is_default_version"] = (
                str(d.get("default_version_name") or "").upper() == cfg.model.version.upper()
            )
    except Exception as exc:  # noqa: BLE001
        gaps.add("registry_metadata", f"SHOW MODELS failed: {exc}")

    try:
        svcs = mv.list_services()
        out["inference_services"] = svcs.to_dict(orient="records") if hasattr(svcs, "to_dict") else list(svcs)
    except Exception:  # noqa: BLE001
        out["inference_services"] = []

    return out

def _training_run(session: Session, cfg: GovernanceConfig, gaps: GapTracker) -> dict[str, Any]:
    """Pull params and metrics from an ML Experiments run, if one is configured."""
    out: dict[str, Any] = {"found": False}
    if not cfg.experiment.name:
        gaps.add(
            "training_run",
            "no experiment configured; training parameters and metrics are "
            "unavailable, so the card cannot evidence how the model was fit",
        )
        return out

    exp_fqn = f"{cfg.model.database}.{cfg.model.schema}.{cfg.experiment.name}"
    try:
        rows = session.sql(f"SHOW RUNS IN EXPERIMENT {qualify(exp_fqn)}").collect()
    except Exception as exc:  # noqa: BLE001
        gaps.add("training_run", f"could not list runs in {exp_fqn}: {exc}")
        return out

    if not rows:
        gaps.add("training_run", f"experiment {exp_fqn} has no runs")
        return out

    chosen = None
    if cfg.experiment.run_name:
        wanted = cfg.experiment.run_name.upper()
        chosen = next((r for r in rows if str(r.as_dict().get("name", "")).upper() == wanted), None)
        if chosen is None:
            gaps.add(
                "training_run",
                f"run {cfg.experiment.run_name!r} not found in {exp_fqn}; "
                f"available: {[r.as_dict().get('name') for r in rows][:10]}",
            )
            return out
    else:
        chosen = rows[0]  # SHOW RUNS returns most recent first

    d = chosen.as_dict()
    out["found"] = True
    out["experiment"] = exp_fqn
    out["run_name"] = d.get("name")
    out["status"] = d.get("status")
    out["started_on"] = str(d.get("created_on") or d.get("started_on") or "")

    # Metrics and params come back as JSON strings in the SHOW RUNS payload.
    for key, target in (("metrics", "metrics"), ("parameters", "params")):
        blob = d.get(key)
        if not blob:
            continue
        try:
            parsed = json.loads(blob) if isinstance(blob, str) else blob
            out[target] = _flatten_run_payload(parsed)
        except (TypeError, ValueError):
            out[target] = {"raw": str(blob)[:2000]}
    return out

def _flatten_run_payload(payload: Any) -> dict[str, Any]:
    """SHOW RUNS returns metrics/params as a list of {name, value} objects."""
    if isinstance(payload, dict):
        return payload
    if isinstance(payload, list):
        flat: dict[str, Any] = {}
        for item in payload:
            if isinstance(item, dict) and "name" in item:
                flat[str(item["name"])] = item.get("value")
        return flat or {"raw": payload}
    return {"raw": payload}

def persist_card(session: Session, cfg: GovernanceConfig, card: dict[str, Any], html: str | None) -> int:
    """Write the card, auto-incrementing CARD_VERSION. Returns the new version."""
    table = cfg.governance.table("MODEL_CARDS")
    current = session.sql(
        f"SELECT COALESCE(MAX(CARD_VERSION), 0) AS V FROM {qualify(table)} "
        "WHERE MODEL_FQN = ? AND MODEL_VERSION = ?",
        params=[cfg.model.fqn, cfg.model.version],
    ).collect()[0]["V"]
    next_version = int(current) + 1

    actor = session.sql("SELECT CURRENT_USER() AS U").collect()[0]["U"]

    # VARIANT columns cannot be written with a plain VALUES literal, hence
    # INSERT ... SELECT with PARSE_JSON.
    session.sql(
        f"""
        INSERT INTO {qualify(table)}
            (MODEL_FQN, MODEL_VERSION, CARD_VERSION, CARD, CARD_HTML,
             COMPLETENESS, GAPS, GENERATED_AT, GENERATED_BY)
        SELECT ?, ?, ?, PARSE_JSON(?), ?, ?, PARSE_JSON(?), ?, ?
        """,
        params=[
            cfg.model.fqn,
            cfg.model.version,
            next_version,
            json.dumps(card, default=str),
            html,
            card.get("completeness"),
            json.dumps(card.get("gaps", []), default=str),
            bind_ts(now()),
            actor,
        ],
    ).collect()
    return next_version

def load_latest_card(session: Session, cfg: GovernanceConfig) -> tuple[dict[str, Any], int] | None:
    """Read the most recent persisted card for this model version.

    Backs the evidence-only render path, so a pack can be regenerated from evidence
    already collected without recomputing SHAP or re-walking lineage.
    """
    table = cfg.governance.table("MODEL_CARDS")
    rows = session.sql(
        f"SELECT CARD_VERSION, CARD FROM {qualify(table)} "
        "WHERE MODEL_FQN = ? AND MODEL_VERSION = ? "
        "ORDER BY CARD_VERSION DESC LIMIT 1",
        params=[cfg.model.fqn, cfg.model.version],
    ).collect()
    if not rows:
        return None
    return json.loads(rows[0]["CARD"]), int(rows[0]["CARD_VERSION"])
```

### `ml_governance/common.py`

Copy code

```
"""Shared helpers: session handling, identifier quoting, and gap tracking."""

from __future__ import annotations

import uuid
from dataclasses import dataclass, field
from datetime import datetime, timezone
from typing import Any

from snowflake.snowpark import Session

def get_session(connection_name: str | None = None) -> Session:
    """Return the active Snowpark session, or build one from a named connection.

    Works unchanged inside a Snowflake Notebook (where a session already exists)
    and from a local shell (where it does not).
    """
    try:
        from snowflake.snowpark.context import get_active_session

        return get_active_session()
    except Exception:  # noqa: BLE001 - no active session is the normal local case
        builder = Session.builder
        if connection_name:
            builder = builder.config("connection_name", connection_name)
        return builder.create()

def ensure_context(session: Session, database: str, schema: str | None = None) -> None:
    """Set a current database (and schema) on the session.

    Not optional housekeeping: `ModelVersion.run` creates a temporary stage, which
    fails with "Cannot perform CREATE TEMPSTAGE. This session does not have a
    current database" when the session has no database context. A connection that
    only ever ran fully qualified SQL can easily be in that state.
    """
    session.sql(f"USE DATABASE {qualify(database)}").collect()
    if schema:
        session.sql(f"USE SCHEMA {qualify(database + '.' + schema)}").collect()

def use_governance_context(session: Session, cfg: Any) -> None:
    """Switch to the configured role and warehouse, when the config sets them.

    Scripts would otherwise run as whatever default role the connection has,
    which for a new user is often PUBLIC.
    """
    if cfg.governance.role:
        session.sql(f"USE ROLE {qualify(cfg.governance.role)}").collect()
    if cfg.governance.warehouse:
        session.sql(f"USE WAREHOUSE {qualify(cfg.governance.warehouse)}").collect()

def bind_ts(value: datetime) -> str:
    """A timestamp as an ISO string with its UTC offset, for a bind parameter.

    The connector binds a timezone-aware datetime without its offset, so a
    TIMESTAMP_LTZ column reads the UTC wall time as local time. The string
    keeps the offset.
    """
    return value.isoformat()

def now() -> datetime:
    return datetime.now(timezone.utc)

def new_id(prefix: str) -> str:
    return f"{prefix}_{uuid.uuid4().hex[:12].upper()}"

def sql_str(value: Any) -> str:
    """Render a Python value as a SQL literal.

    Escapes backslashes as well as single quotes. The backslash matters: Snowflake
    interprets backslash escapes inside string literals, so a JSON payload
    containing \\n (two characters, as json.dumps emits) would otherwise arrive as
    a real newline and break PARSE_JSON.

    Only for DDL, which takes no bind parameters (ALTER MODEL ... SET TAG, CREATE
    MODEL MONITOR). Every value in a query or DML goes through bind parameters
    instead, and identifiers go through qualify or quote_ident.
    """
    if value is None:
        return "NULL"
    if isinstance(value, bool):
        return "TRUE" if value else "FALSE"
    if isinstance(value, (int, float)):
        return repr(value)
    if isinstance(value, datetime):
        return f"'{value.isoformat()}'"
    escaped = str(value).replace("\\", "\\\\").replace("'", "''")
    return "'" + escaped + "'"

def quote_ident(name: str) -> str:
    """Quote a single identifier, rejecting anything that isn't one.

    Column and segment names come from a config file, and they end up inside
    generated SQL. Rather than trying to escape arbitrary text, refuse anything
    that isn't a plausible unquoted identifier.
    """
    if not name or not name.replace("_", "").replace("$", "").isalnum():
        raise ValueError(f"unsafe identifier {name!r}: expected letters, digits, underscore or $")
    return f'"{name.upper()}"' if not name.isupper() else f'"{name}"'

def qualify(name: str) -> str:
    """Validate a dotted object name and return it unchanged.

    Object names reach us from config and from Snowflake metadata, and are
    interpolated into DDL. Validate each part rather than trusting the string.
    """
    parts = name.split(".")
    if not 1 <= len(parts) <= 3:
        raise ValueError(f"expected a 1-3 part object name, got {name!r}")
    for part in parts:
        stripped = part.strip('"')
        if not stripped or not stripped.replace("_", "").replace("$", "").isalnum():
            raise ValueError(f"unsafe object name part {part!r} in {name!r}")
    return name

@dataclass
class GapTracker:
    """Records what evidence could not be collected, and why.

    A governance artifact that omits a section without saying so looks complete,
    which is worse than one that states what is missing. Every collector reports
    its gaps and they land in the card.
    """

    gaps: list[dict[str, str]] = field(default_factory=list)

    def add(self, section: str, reason: str) -> None:
        self.gaps.append({"section": section, "reason": reason})

    def sections_with_gaps(self) -> set[str]:
        return {g["section"] for g in self.gaps}

    def as_list(self) -> list[dict[str, str]]:
        return list(self.gaps)

    def __bool__(self) -> bool:
        return bool(self.gaps)

def insert_rows(session: Session, table: str, columns: list[str], rows: list[list[Any]]) -> int:
    """Insert rows with an explicit column list and bind parameters, in batches.

    Snowpark's write_pandas would need a pandas dependency in the hot path and
    creates the target table if it is absent; here the tables are pre-created by
    setup.sql and we want a failure if they are missing.
    """
    if not rows:
        return 0
    table = qualify(table)
    for col in columns:
        quote_ident(col)  # column names are code constants; check them anyway
    placeholders = "(" + ", ".join("?" for _ in columns) + ")"
    written = 0
    batch_size = 200
    for start in range(0, len(rows), batch_size):
        batch = rows[start : start + batch_size]
        session.sql(
            f"INSERT INTO {table} ({', '.join(columns)}) VALUES " + ", ".join(placeholders for _ in batch),
            params=[bind_ts(v) if isinstance(v, datetime) else v for row in batch for v in row],
        ).collect()
        written += len(batch)
    return written
```

### `ml_governance/config.py`

Copy code

```
"""Typed configuration for the model governance layer.

The config file is the whole user-facing contract, so it is worth validating
eagerly and failing with a readable message rather than throwing a KeyError from
somewhere three modules deep.
"""

from __future__ import annotations

import os
from dataclasses import dataclass, field
from pathlib import Path
from typing import Any

import yaml

VALID_RISK_TIERS = ("HIGH", "MEDIUM", "LOW")
DEFAULT_APPROVER_ROLES = ("COOKBOOK_MODEL_GOVERNANCE_APPROVER",)

# Which evidence each risk tier requires before a model may be promoted.
REQUIRED_EVIDENCE: dict[str, tuple[str, ...]] = {
    "HIGH": ("card", "explainability", "lineage", "fairness"),
    "MEDIUM": ("card", "explainability", "lineage"),
    "LOW": ("card",),
}

class ConfigError(ValueError):
    """Raised for a malformed or incomplete governance config."""

@dataclass(frozen=True)
class ModelRef:
    fqn: str
    version: str

    def __post_init__(self) -> None:
        if self.fqn.count(".") != 2:
            raise ConfigError(f"model.fqn must be fully qualified as DB.SCHEMA.NAME, got {self.fqn!r}")

    @property
    def database(self) -> str:
        return self.fqn.split(".")[0]

    @property
    def schema(self) -> str:
        return self.fqn.split(".")[1]

    @property
    def name(self) -> str:
        return self.fqn.split(".")[2]

    @property
    def slug(self) -> str:
        """Filesystem- and identifier-safe handle for this model version."""
        return f"{self.name}_{self.version}".replace("-", "_").upper()

@dataclass(frozen=True)
class GovernanceTarget:
    database: str
    schema: str
    warehouse: str | None = None
    role: str | None = None
    mirror_state_tag: bool = True

    @property
    def fqn(self) -> str:
        return f"{self.database}.{self.schema}"

    def table(self, name: str) -> str:
        return f"{self.database}.{self.schema}.{name}"

@dataclass(frozen=True)
class ScoredData:
    table: str
    label_column: str | None = None
    prediction_column: str | None = None
    probability_column: str | None = None
    row_key_column: str | None = None
    segment_columns: tuple[str, ...] = ()
    reference_segment: str | None = None
    explain_sample_rows: int = 500

    @property
    def supports_performance(self) -> bool:
        """Metrics need both a prediction and something to compare it against."""
        return bool(self.label_column and self.prediction_column)

    @property
    def supports_fairness(self) -> bool:
        return self.supports_performance and bool(self.segment_columns)

@dataclass(frozen=True)
class Documentation:
    use_case: str | None = None
    business_owner: str | None = None
    intended_use: str | None = None
    out_of_scope_use: str | None = None

@dataclass(frozen=True)
class ExperimentRef:
    name: str | None = None
    run_name: str | None = None

@dataclass(frozen=True)
class MonitoringConfig:
    create_model_monitor: bool = False
    monitor_name: str | None = None
    source_view: str | None = None
    timestamp_column: str | None = None
    baseline_table: str | None = None

@dataclass(frozen=True)
class ApprovalPolicy:
    # Four-eyes (the owner role can't certify) is always on: RECORD_TRANSITION
    # enforces it, so there is no client-side switch for it.
    # Roles that may record CERTIFIED or REJECTED. RECORD_TRANSITION has the same
    # allowlist; tests/test_policy.py checks that the two match.
    approver_roles: tuple[str, ...] = DEFAULT_APPROVER_ROLES

@dataclass(frozen=True)
class GovernanceConfig:
    model: ModelRef
    governance: GovernanceTarget
    risk_tier: str = "MEDIUM"
    documentation: Documentation = field(default_factory=Documentation)
    scored_data: ScoredData | None = None
    experiment: ExperimentRef = field(default_factory=ExperimentRef)
    monitoring: MonitoringConfig = field(default_factory=MonitoringConfig)
    approval: ApprovalPolicy = field(default_factory=ApprovalPolicy)

    @property
    def required_evidence(self) -> tuple[str, ...]:
        return REQUIRED_EVIDENCE[self.risk_tier]

    @classmethod
    def from_file(cls, path: str | Path) -> GovernanceConfig:
        path = Path(path)
        if not path.exists():
            raise ConfigError(f"config file not found: {path}")
        with path.open() as fh:
            raw = yaml.safe_load(fh) or {}
        return cls.from_dict(raw)

    @classmethod
    def from_dict(cls, raw: dict[str, Any]) -> GovernanceConfig:
        for required in ("model", "governance"):
            if not raw.get(required):
                raise ConfigError(f"config section {required!r} is required")

        model_raw = raw["model"]
        for key in ("fqn", "version"):
            if not model_raw.get(key):
                raise ConfigError(f"model.{key} is required")

        gov_raw = raw["governance"]
        for key in ("database", "schema"):
            if not gov_raw.get(key):
                raise ConfigError(f"governance.{key} is required")

        risk_tier = str(raw.get("risk_tier") or "MEDIUM").upper()
        if risk_tier not in VALID_RISK_TIERS:
            raise ConfigError(f"risk_tier must be one of {VALID_RISK_TIERS}, got {risk_tier!r}")

        scored: ScoredData | None = None
        scored_raw = raw.get("scored_data") or {}
        if scored_raw.get("table"):
            segs = scored_raw.get("segment_columns") or []
            if isinstance(segs, str):  # tolerate a single value written unlisted
                segs = [segs]
            scored = ScoredData(
                table=scored_raw["table"],
                label_column=scored_raw.get("label_column"),
                prediction_column=scored_raw.get("prediction_column"),
                probability_column=scored_raw.get("probability_column"),
                row_key_column=scored_raw.get("row_key_column"),
                segment_columns=tuple(str(s).upper() for s in segs),
                reference_segment=scored_raw.get("reference_segment"),
                explain_sample_rows=int(scored_raw.get("explain_sample_rows") or 500),
            )
            if scored.segment_columns and not scored.supports_performance:
                raise ConfigError(
                    "scored_data.segment_columns requires both label_column and "
                    "prediction_column, otherwise there is no metric to slice"
                )

        doc_raw = raw.get("documentation") or {}
        exp_raw = raw.get("experiment") or {}
        mon_raw = raw.get("monitoring") or {}
        app_raw = raw.get("approval") or {}

        monitoring = MonitoringConfig(
            create_model_monitor=bool(mon_raw.get("create_model_monitor")),
            monitor_name=mon_raw.get("monitor_name"),
            source_view=mon_raw.get("source_view"),
            timestamp_column=mon_raw.get("timestamp_column"),
            baseline_table=mon_raw.get("baseline_table"),
        )
        if monitoring.create_model_monitor and not (monitoring.source_view and monitoring.timestamp_column):
            raise ConfigError("monitoring.create_model_monitor requires source_view and timestamp_column")

        approver_roles = app_raw.get("approver_roles") or list(DEFAULT_APPROVER_ROLES)
        if isinstance(approver_roles, str):
            approver_roles = [approver_roles]

        return cls(
            model=ModelRef(fqn=model_raw["fqn"], version=str(model_raw["version"])),
            governance=GovernanceTarget(
                database=gov_raw["database"],
                schema=gov_raw["schema"],
                warehouse=gov_raw.get("warehouse"),
                role=gov_raw.get("role"),
                mirror_state_tag=bool(gov_raw.get("mirror_state_tag", True)),
            ),
            risk_tier=risk_tier,
            documentation=Documentation(
                use_case=doc_raw.get("use_case"),
                business_owner=doc_raw.get("business_owner"),
                intended_use=doc_raw.get("intended_use"),
                out_of_scope_use=doc_raw.get("out_of_scope_use"),
            ),
            scored_data=scored,
            experiment=ExperimentRef(name=exp_raw.get("name"), run_name=exp_raw.get("run_name")),
            monitoring=monitoring,
            approval=ApprovalPolicy(
                approver_roles=tuple(str(r).upper() for r in approver_roles),
            ),
        )

def default_config_path() -> Path:
    """Config location, overridable so CI can point at a different file."""
    env = os.environ.get("ML_GOVERNANCE_CONFIG")
    if env:
        return Path(env)
    return Path(__file__).resolve().parent.parent / "governance_config.yml"
```

### `ml_governance/evidence.py`

Copy code

```
"""Render the governance evidence pack.

Produces one self-contained HTML file with no external dependencies, so it can be
opened from a file path, emailed to a reviewer, or published to a Snowflake
Workspace without anything breaking.
"""

from __future__ import annotations

from pathlib import Path
from typing import Any

from jinja2 import Environment, FileSystemLoader, select_autoescape
from snowflake.snowpark import Session

from .common import now, qualify
from .config import REQUIRED_EVIDENCE, GovernanceConfig
from .fairness import METRIC_NAMES, drift_history
from .state import approval_history, get_state, is_promotable, missing_evidence

TOOL_VERSION = "0.1.0"
TEMPLATE_DIR = Path(__file__).resolve().parent / "render"

def render_evidence_pack(
    session: Session,
    cfg: GovernanceConfig,
    card: dict[str, Any],
    output_path: str | Path | None = None,
) -> tuple[str, Path | None]:
    """Render the pack. Returns (html, path_written_or_None)."""
    env = Environment(
        loader=FileSystemLoader(str(TEMPLATE_DIR)),
        autoescape=select_autoescape(["html", "j2"]),
        trim_blocks=True,
        lstrip_blocks=True,
    )
    template = env.get_template("evidence_pack.html.j2")

    governance_state = get_state(session, cfg) or {}
    ok, reason = is_promotable(session, cfg)
    missing = missing_evidence(session, cfg)

    # Scope to the latest snapshot: the section is presented as a point-in-time
    # capture, so unioning edges across snapshots would show a chain that never
    # existed at any single moment.
    lineage_edges = [
        r.as_dict()
        for r in session.sql(
            f"SELECT DIRECTION, DISTANCE, SOURCE_NAME, SOURCE_DOMAIN, TARGET_NAME, "
            f"TARGET_DOMAIN, DISCOVERED_VIA "
            f"FROM {qualify(cfg.governance.table('MODEL_LINEAGE_SNAPSHOT'))} "
            "WHERE MODEL_FQN = ? AND MODEL_VERSION = ? "
            f"AND SNAPSHOT_ID = ("
            f"  SELECT SNAPSHOT_ID "
            f"  FROM {qualify(cfg.governance.table('MODEL_LINEAGE_SNAPSHOT'))} "
            "  WHERE MODEL_FQN = ? AND MODEL_VERSION = ? "
            f"  ORDER BY CAPTURED_AT DESC LIMIT 1) "
            f"QUALIFY ROW_NUMBER() OVER ("
            f"  PARTITION BY SOURCE_NAME, TARGET_NAME, DIRECTION ORDER BY CAPTURED_AT DESC) = 1 "
            f"ORDER BY DIRECTION, DISTANCE",
            params=[cfg.model.fqn, cfg.model.version, cfg.model.fqn, cfg.model.version],
        ).collect()
    ]

    top_features = card.get("explainability", {}).get("top_features") or []
    top_shap = max((f["mean_abs_shap"] for f in top_features), default=1.0) or 1.0

    state_value = str(governance_state.get("LIFECYCLE_STATE") or "UNREGISTERED")

    html = template.render(
        card=card,
        governance_state=governance_state,
        state_class=state_value.replace(" ", "-"),
        approvals=approval_history(session, cfg),
        lineage_edges=lineage_edges,
        drift=drift_history(session, cfg),
        promotable={"ok": ok, "reason": reason},
        required_evidence=REQUIRED_EVIDENCE[cfg.risk_tier],
        missing_evidence=missing,
        fairness_metric_order=[m for m in METRIC_NAMES if m != "ROW_COUNT"],
        top_shap=top_shap,
        generated_at=now().strftime("%Y-%m-%d %H:%M:%S UTC"),
        generated_by=session.sql("SELECT CURRENT_USER() AS U").collect()[0]["U"],
        governance_store=cfg.governance.fqn,
        tool_version=TOOL_VERSION,
    )

    written: Path | None = None
    if output_path:
        written = Path(output_path)
        written.parent.mkdir(parents=True, exist_ok=True)
        written.write_text(html, encoding="utf-8")
    return html, written

def default_output_path(cfg: GovernanceConfig, directory: str | Path = "evidence") -> Path:
    stamp = now().strftime("%Y%m%d")
    return Path(directory) / f"evidence_pack_{cfg.model.slug}_{stamp}.html"
```

### `ml_governance/explain.py`

Copy code

```
"""Persist SHAP attributions from the Model Registry's native explain function.

Verified behavior this module is built around (snowflake-ml-python 1.50.0):

* `explain` is exposed as a model function when explainability was enabled at log
  time; passing options={"enable_explainability": True} to log_model makes that
  explicit. Absence is recorded as a gap on the card rather than raising.
* Output columns are named `<FEATURE>_explanation`, one per input feature.
* For binary and regression models each cell is a FLOAT.
* For multiclass each cell is a VARCHAR holding a JSON object keyed by class
  index, e.g. '{"0": 2.15, "1": -1.97, "2": -1.14}'. The shape is detected below
  so multiclass values are parsed and stored per class.
"""

from __future__ import annotations

import json
from typing import Any

from snowflake.ml.registry import Registry
from snowflake.snowpark import Session

from .common import GapTracker, ensure_context, insert_rows, now, qualify, quote_ident
from .config import GovernanceConfig

EXPLANATION_SUFFIX = "_explanation"

class ExplainUnavailable(RuntimeError):
    """The model version has no explain function."""

def has_explain(session: Session, cfg: GovernanceConfig) -> bool:
    reg = Registry(session, database_name=cfg.model.database, schema_name=cfg.model.schema)
    mv = reg.get_model(cfg.model.fqn).version(cfg.model.version)
    return any(f["name"].upper() == "EXPLAIN" for f in mv.show_functions())

def _feature_from_column(column: str) -> str:
    """MEAN_RADIUS_explanation -> MEAN_RADIUS (case-insensitive suffix)."""
    lowered = column.lower()
    if lowered.endswith(EXPLANATION_SUFFIX):
        return column[: -len(EXPLANATION_SUFFIX)]
    return column

def _is_multiclass(values: list[Any]) -> bool:
    """Multiclass explain cells are JSON strings; binary cells are numbers."""
    for v in values:
        if v is None:
            continue
        if isinstance(v, str):
            stripped = v.strip()
            return stripped.startswith("{")
        return False
    return False

def _parse_multiclass(value: Any) -> dict[str, float]:
    if value is None:
        return {}
    if isinstance(value, dict):
        return {str(k): float(v) for k, v in value.items()}
    try:
        return {str(k): float(v) for k, v in json.loads(value).items()}
    except (TypeError, ValueError, json.JSONDecodeError):
        return {}

def compute_explanations(session: Session, cfg: GovernanceConfig, gaps: GapTracker) -> dict[str, Any]:
    """Run explain over a sample and persist global + local attributions.

    Returns a summary dict for the model card. Never raises for the expected
    "model doesn't support explain" or "no scored data" cases; those become gaps.
    """
    summary: dict[str, Any] = {
        "available": False,
        "sample_rows": 0,
        "is_multiclass": False,
        "top_features": [],
    }

    reg = Registry(session, database_name=cfg.model.database, schema_name=cfg.model.schema)
    mv = reg.get_model(cfg.model.fqn).version(cfg.model.version)

    # explain runs through a temporary stage, which requires a current database.
    try:
        ensure_context(session, cfg.model.database, cfg.model.schema)
    except Exception as exc:  # noqa: BLE001
        gaps.add("explainability", f"could not set session context: {exc}")
        return summary

    if not any(f["name"].upper() == "EXPLAIN" for f in mv.show_functions()):
        gaps.add(
            "explainability",
            "model version has no explain function; it must be logged with "
            "options={'enable_explainability': True}",
        )
        return summary

    # Feature names come from the PREDICT signature so we request exactly the
    # columns the model expects, in the order it expects them.
    feature_names = _predict_input_columns(mv)
    if not feature_names:
        gaps.add("explainability", "could not resolve model input signature")
        return summary

    sample_rows = cfg.scored_data.explain_sample_rows if cfg.scored_data else 200
    source_table = cfg.scored_data.table if cfg.scored_data else None
    row_key_col = cfg.scored_data.row_key_column if cfg.scored_data else None

    if not source_table:
        gaps.add(
            "explainability",
            "no scored_data.table configured, so there is no data to explain",
        )
        return summary

    try:
        input_df, keys = _load_sample(session, source_table, feature_names, row_key_col, sample_rows)
    except Exception as exc:  # noqa: BLE001 - surfaced as a gap, not a crash
        gaps.add("explainability", f"could not read scored data: {exc}")
        return summary

    if input_df.empty:
        gaps.add("explainability", f"{source_table} returned no rows")
        return summary

    try:
        raw = mv.run(input_df, function_name="explain")
    except Exception as exc:  # noqa: BLE001
        gaps.add("explainability", f"explain call failed: {exc}")
        return summary

    explanation_cols = [c for c in raw.columns if c.lower().endswith(EXPLANATION_SUFFIX)]
    if not explanation_cols:
        # Some model types return explanations without the suffix; fall back to
        # positional alignment with the known feature list.
        explanation_cols = [c for c in raw.columns if _feature_from_column(c) in feature_names]
    if not explanation_cols:
        gaps.add("explainability", f"explain returned unexpected columns: {list(raw.columns)}")
        return summary

    probe = raw[explanation_cols[0]].tolist()
    multiclass = _is_multiclass(probe)
    summary["is_multiclass"] = multiclass
    summary["available"] = True
    summary["sample_rows"] = int(len(raw))

    global_rows, local_rows = _shape_rows(cfg, raw, explanation_cols, keys, multiclass, input_df)

    gov = cfg.governance
    insert_rows(
        session,
        gov.table("MODEL_EXPLANATIONS_GLOBAL"),
        [
            "MODEL_FQN",
            "MODEL_VERSION",
            "CLASS_LABEL",
            "FEATURE_NAME",
            "MEAN_ABS_SHAP",
            "MEAN_SHAP",
            "IMPORTANCE_RANK",
            "SAMPLE_ROWS",
            "COMPUTED_AT",
        ],
        global_rows,
    )
    insert_rows(
        session,
        gov.table("MODEL_EXPLANATIONS_LOCAL"),
        [
            "MODEL_FQN",
            "MODEL_VERSION",
            "ROW_KEY",
            "CLASS_LABEL",
            "FEATURE_NAME",
            "SHAP_VALUE",
            "FEATURE_VALUE",
            "COMPUTED_AT",
        ],
        local_rows,
    )

    # Top features for the card: rank 1..n, collapsed across classes.
    ranked = sorted(
        [(r[3], r[4], r[2]) for r in global_rows if r[6] <= 10],
        key=lambda t: -t[1],
    )
    seen: set[str] = set()
    top: list[dict[str, Any]] = []
    for feature, mean_abs, class_label in ranked:
        if feature in seen:
            continue
        seen.add(feature)
        top.append({"feature": feature, "mean_abs_shap": round(mean_abs, 6), "class": class_label})
        if len(top) >= 10:
            break
    summary["top_features"] = top
    summary["local_rows_written"] = len(local_rows)
    return summary

def _predict_input_columns(mv: Any) -> list[str]:
    """Pull input feature names off the model's PREDICT signature."""
    for fn in mv.show_functions():
        if fn["name"].upper() in ("PREDICT", "EXPLAIN"):
            sig = fn.get("signature")
            inputs = getattr(sig, "inputs", None)
            if inputs:
                return [spec.name for spec in inputs]
    return []

def _load_sample(
    session: Session,
    table: str,
    feature_names: list[str],
    row_key_col: str | None,
    limit: int,
) -> tuple[Any, list[str | None]]:
    """Read a sample of feature columns (plus optional row key) as pandas."""
    select_cols = [quote_ident(c) for c in feature_names]
    if row_key_col:
        select_cols.append(quote_ident(row_key_col))
    df = session.sql(f"SELECT {', '.join(select_cols)} FROM {qualify(table)} LIMIT {int(limit)}").to_pandas()

    keys: list[str | None]
    if row_key_col and row_key_col.upper() in df.columns:
        keys = [str(v) for v in df[row_key_col.upper()].tolist()]
        df = df.drop(columns=[row_key_col.upper()])
    else:
        keys = [None] * len(df)
    return df, keys

def _shape_rows(
    cfg: GovernanceConfig,
    raw: Any,
    explanation_cols: list[str],
    keys: list[str | None],
    multiclass: bool,
    input_df: Any,
) -> tuple[list[list[Any]], list[list[Any]]]:
    """Turn the explain output into global and local table rows."""
    ts = now()
    fqn, version = cfg.model.fqn, cfg.model.version
    n_rows = int(len(raw))

    # (class_label, feature) -> list of shap values
    buckets: dict[tuple[str | None, str], list[float]] = {}
    local_rows: list[list[Any]] = []

    for col in explanation_cols:
        feature = _feature_from_column(col)
        series = raw[col].tolist()
        feature_values = (
            input_df[feature].tolist()
            if feature in getattr(input_df, "columns", [])
            else [None] * len(series)
        )
        for idx, cell in enumerate(series):
            row_key = keys[idx] if idx < len(keys) else None
            fval = feature_values[idx] if idx < len(feature_values) else None
            if multiclass:
                for class_label, shap in _parse_multiclass(cell).items():
                    buckets.setdefault((class_label, feature), []).append(shap)
                    local_rows.append(
                        [
                            fqn,
                            version,
                            row_key,
                            class_label,
                            feature,
                            shap,
                            None if fval is None else str(fval),
                            ts,
                        ]
                    )
            else:
                if cell is None:
                    continue
                shap = float(cell)
                buckets.setdefault((None, feature), []).append(shap)
                local_rows.append(
                    [fqn, version, row_key, None, feature, shap, None if fval is None else str(fval), ts]
                )

    # Rank features within each class by mean absolute SHAP.
    global_rows: list[list[Any]] = []
    by_class: dict[str | None, list[tuple[str, float, float]]] = {}
    for (class_label, feature), values in buckets.items():
        if not values:
            continue
        mean_abs = sum(abs(v) for v in values) / len(values)
        mean_signed = sum(values) / len(values)
        by_class.setdefault(class_label, []).append((feature, mean_abs, mean_signed))

    for class_label, entries in by_class.items():
        for rank, (feature, mean_abs, mean_signed) in enumerate(
            sorted(entries, key=lambda t: -t[1]), start=1
        ):
            global_rows.append([fqn, version, class_label, feature, mean_abs, mean_signed, rank, n_rows, ts])

    return global_rows, local_rows
```

### `ml_governance/fairness.py`

Copy code

```
"""Segment-sliced performance and disparity ratios.

Scope note, deliberately narrow: this measures whether model performance and
outcome rates differ across segments the user nominates. It does not certify
compliance with any regulation, and it does not decide which attributes are
protected. Those are decisions for the customer's legal and risk functions. The
value here is producing the evidence that a disparity exists (or does not), in a
form an MRM reviewer can read.

All metrics are computed in Snowflake with a single grouped query per segment
column, so this works on scored tables far too large to pull into memory.
"""

from __future__ import annotations

from typing import Any

from snowflake.snowpark import Session

from .common import GapTracker, insert_rows, new_id, now, qualify, quote_ident, sql_str
from .config import GovernanceConfig

# Metrics computed per segment. Kept to the ones that are meaningful without
# assuming a particular positive class encoding beyond truthiness.
METRIC_NAMES = (
    "ROW_COUNT",
    "ACCURACY",
    "SELECTION_RATE",  # rate at which the model predicts the positive class
    "TRUE_POSITIVE_RATE",  # recall / equal-opportunity input
    "FALSE_POSITIVE_RATE",
    "PRECISION",
)

# Disparity is only meaningful for rate-style metrics.
DISPARITY_METRICS = ("ACCURACY", "SELECTION_RATE", "TRUE_POSITIVE_RATE", "FALSE_POSITIVE_RATE", "PRECISION")

def evaluate_fairness(session: Session, cfg: GovernanceConfig, gaps: GapTracker) -> dict[str, Any]:
    """Compute per-segment metrics and disparity vs a reference segment."""
    summary: dict[str, Any] = {
        "available": False,
        "evaluation_id": None,
        "segments": {},
        "max_disparity": None,
        "worst": None,
    }

    scored = cfg.scored_data
    if scored is None:
        gaps.add("fairness", "no scored_data configured")
        return summary
    if not scored.supports_fairness:
        gaps.add(
            "fairness",
            "fairness needs scored_data.label_column, prediction_column and at least one segment_column",
        )
        return summary

    evaluation_id = new_id("FAIR")
    ts = now()
    rows: list[list[Any]] = []
    all_disparities: list[tuple[str, str, str, float]] = []

    for segment_col in scored.segment_columns:
        try:
            seg_rows = _evaluate_segment_column(session, cfg, segment_col)
        except Exception as exc:  # noqa: BLE001
            gaps.add("fairness", f"segment {segment_col} failed: {exc}")
            continue

        if not seg_rows:
            gaps.add("fairness", f"segment column {segment_col} produced no groups")
            continue

        reference = _pick_reference(seg_rows, scored.reference_segment)
        if reference is None:
            gaps.add(
                "fairness",
                f"reference segment {scored.reference_segment!r} not found in "
                f"{segment_col}; values present: {[r['SEGMENT_VALUE'] for r in seg_rows][:10]}",
            )
            continue

        summary["segments"][segment_col] = {
            "reference": reference["SEGMENT_VALUE"],
            "group_count": len(seg_rows),
            "groups": [],
        }

        for row in seg_rows:
            is_ref = row["SEGMENT_VALUE"] == reference["SEGMENT_VALUE"]
            group_summary: dict[str, Any] = {
                "value": row["SEGMENT_VALUE"],
                "row_count": int(row["ROW_COUNT"]),
                "is_reference": is_ref,
                "metrics": {},
            }
            for metric in METRIC_NAMES:
                value = row.get(metric)
                value = None if value is None else float(value)
                disparity = None
                if metric in DISPARITY_METRICS and value is not None:
                    ref_value = reference.get(metric)
                    if ref_value not in (None, 0):
                        disparity = round(value / float(ref_value), 6)
                        if not is_ref:
                            all_disparities.append(
                                (segment_col, str(row["SEGMENT_VALUE"]), metric, disparity)
                            )
                rows.append(
                    [
                        cfg.model.fqn,
                        cfg.model.version,
                        evaluation_id,
                        segment_col,
                        row["SEGMENT_VALUE"],
                        is_ref,
                        int(row["ROW_COUNT"]),
                        metric,
                        value,
                        disparity,
                        scored.table,
                        ts,
                    ]
                )
                group_summary["metrics"][metric] = {
                    "value": None if value is None else round(value, 6),
                    "disparity_vs_ref": disparity,
                }
            summary["segments"][segment_col]["groups"].append(group_summary)

    if not rows:
        return summary

    insert_rows(
        session,
        cfg.governance.table("MODEL_FAIRNESS_METRICS"),
        [
            "MODEL_FQN",
            "MODEL_VERSION",
            "EVALUATION_ID",
            "SEGMENT_COLUMN",
            "SEGMENT_VALUE",
            "IS_REFERENCE",
            "ROW_COUNT",
            "METRIC_NAME",
            "METRIC_VALUE",
            "DISPARITY_VS_REF",
            "SCORED_TABLE",
            "COMPUTED_AT",
        ],
        rows,
    )

    summary["available"] = True
    summary["evaluation_id"] = evaluation_id
    if all_disparities:
        # Distance from parity, so both 0.5x and 2.0x count as equally divergent.
        worst = max(all_disparities, key=lambda t: abs(t[3] - 1.0))
        summary["max_disparity"] = worst[3]
        summary["worst"] = {
            "segment_column": worst[0],
            "segment_value": worst[1],
            "metric": worst[2],
            "disparity_vs_ref": worst[3],
        }
    return summary

def _evaluate_segment_column(
    session: Session, cfg: GovernanceConfig, segment_col: str
) -> list[dict[str, Any]]:
    """One grouped query producing every metric for every value of a segment."""
    scored = cfg.scored_data
    assert scored is not None  # guarded by caller

    table = qualify(scored.table)
    seg = quote_ident(segment_col)
    label = quote_ident(scored.label_column)  # type: ignore[arg-type]
    pred = quote_ident(scored.prediction_column)  # type: ignore[arg-type]

    # Normalize label and prediction to 0/1 so the metric expressions below hold
    # for boolean, numeric and string encodings alike. Anything that isn't
    # recognisably positive is treated as negative.
    positive = "IN (1, '1', TRUE, 'TRUE', 'true', 'Y', 'YES', 'yes')"
    sql = f"""
        WITH base AS (
            SELECT
                CAST({seg} AS VARCHAR)                                    AS SEGMENT_VALUE,
                IFF(CAST({label} AS VARCHAR) {positive}, 1, 0)            AS Y,
                IFF(CAST({pred} AS VARCHAR) {positive}, 1, 0)             AS YHAT
            FROM {table}
            WHERE {label} IS NOT NULL AND {pred} IS NOT NULL
        )
        SELECT
            SEGMENT_VALUE,
            COUNT(*)                                                      AS ROW_COUNT,
            AVG(IFF(Y = YHAT, 1, 0))                                      AS ACCURACY,
            AVG(YHAT)                                                     AS SELECTION_RATE,
            IFF(SUM(Y) = 0, NULL,
                SUM(IFF(Y = 1 AND YHAT = 1, 1, 0)) / SUM(Y))              AS TRUE_POSITIVE_RATE,
            IFF(SUM(1 - Y) = 0, NULL,
                SUM(IFF(Y = 0 AND YHAT = 1, 1, 0)) / SUM(1 - Y))          AS FALSE_POSITIVE_RATE,
            IFF(SUM(YHAT) = 0, NULL,
                SUM(IFF(Y = 1 AND YHAT = 1, 1, 0)) / SUM(YHAT))           AS PRECISION
        FROM base
        GROUP BY SEGMENT_VALUE
        ORDER BY ROW_COUNT DESC
    """
    return [r.as_dict() for r in session.sql(sql).collect()]

def _pick_reference(seg_rows: list[dict[str, Any]], configured: str | None) -> dict[str, Any] | None:
    """Reference segment: the configured one, else the largest by row count."""
    if configured is None:
        return seg_rows[0] if seg_rows else None
    wanted = str(configured)
    return next((r for r in seg_rows if str(r["SEGMENT_VALUE"]) == wanted), None)

def create_model_monitor(session: Session, cfg: GovernanceConfig, gaps: GapTracker) -> str | None:
    """Create a Model Monitor with the same segment columns used for approval.

    Model Monitor is created through DDL. Returns the DDL that was executed (or
    would be executed) for the record.
    """
    mon = cfg.monitoring
    if not mon.create_model_monitor:
        return None

    scored = cfg.scored_data
    segment_clause = ""
    if scored and scored.segment_columns:
        cols = ", ".join(sql_str(quote_ident(c).strip('"')) for c in scored.segment_columns)
        segment_clause = f"\n  SEGMENT_COLUMNS = ({cols})"

    name = mon.monitor_name or f"{cfg.model.name}_{cfg.model.version}_MONITOR"
    monitor_fqn = cfg.governance.table(name)

    baseline = f"\n  BASELINE = {qualify(mon.baseline_table)}" if mon.baseline_table else ""
    warehouse = cfg.governance.warehouse or "CURRENT_WAREHOUSE()"

    # DDL takes no bind parameters: every name is checked by qualify or
    # quote_ident, and the two string values are escaped literals.
    if cfg.governance.warehouse:
        warehouse = qualify(cfg.governance.warehouse)
    ddl = f"""CREATE MODEL MONITOR IF NOT EXISTS {qualify(monitor_fqn)}
  WITH MODEL = {qualify(cfg.model.fqn)}
  VERSION = {sql_str(qualify(cfg.model.version))}
  FUNCTION = 'PREDICT'
  SOURCE = {qualify(mon.source_view)}
  TIMESTAMP_COLUMN = {sql_str(quote_ident(mon.timestamp_column).strip('"'))}
  WAREHOUSE = {warehouse}
  REFRESH_INTERVAL = '1 day'
  AGGREGATION_WINDOW = '1 day'{baseline}{segment_clause}"""

    try:
        session.sql(ddl).collect()
    except Exception as exc:  # noqa: BLE001
        gaps.add("monitoring", f"CREATE MODEL MONITOR failed: {exc}")
        return ddl
    return ddl

def drift_history(
    session: Session,
    cfg: GovernanceConfig,
    metric: str = "POPULATION_STABILITY_INDEX",
    days: int = 30,
) -> list[dict[str, Any]]:
    """Read recent drift for the evidence pack. Empty list if no monitor exists."""
    mon_name = cfg.monitoring.monitor_name or f"{cfg.model.name}_{cfg.model.version}_MONITOR"
    monitor_fqn = cfg.governance.table(mon_name)
    scored = cfg.scored_data
    if not scored:
        return []
    out: list[dict[str, Any]] = []
    # One call per feature; the drift TVF is per-column by design.
    for column in list(scored.segment_columns)[:5]:
        try:
            rows = session.sql(
                "SELECT * FROM TABLE(MODEL_MONITOR_DRIFT_METRIC(?, ?, ?, '1 DAY', "
                "DATEADD('day', ?, CURRENT_DATE()), CURRENT_DATE()))",
                params=[monitor_fqn, metric, column, -int(days)],
            ).collect()
            out.extend({**r.as_dict(), "COLUMN_NAME": column} for r in rows)
        except Exception:  # noqa: BLE001 - no monitor is the normal case
            continue
    return out
```

### `ml_governance/lineage.py`

Copy code

```
"""Capture a point-in-time provenance snapshot for a model version.

Two complementary APIs (verified against snowflake-ml-python 1.50.0):

* `ModelVersion.lineage()` covers the hop from the model version to its immediate
  data source. Those nodes are populated when the model was logged with a Snowpark
  DataFrame as `sample_input_data`; a pandas DataFrame yields an empty list.
* `SNOWFLAKE.CORE.GET_LINEAGE` covers TABLE and VIEW domains, so it walks the rest
  of the chain back to the raw data.

So: use the Python API to get from the model to its immediate data source, then
hand that source to GET_LINEAGE to walk the rest of the chain. Both paths are
recorded in DISCOVERED_VIA so a reader can tell how each edge was found.
"""

from __future__ import annotations

from typing import Any

from snowflake.ml.registry import Registry
from snowflake.snowpark import Session

from .common import GapTracker, insert_rows, new_id, now, qualify
from .config import GovernanceConfig

# Domains GET_LINEAGE will accept for a continued walk.
WALKABLE_DOMAINS = {"TABLE", "VIEW", "MATERIALIZED VIEW", "DYNAMIC TABLE", "DATASET", "STAGE"}
MAX_WALK_DISTANCE = 5

# Snowpark's transient staging objects appear as real lineage edges but describe
# how a client session moved the data, not where it came from. Excluded so
# provenance shows the durable chain.
TRANSIENT_NAME_PREFIXES = ("SNOWPARK_TEMP_",)

def _is_transient(name: str | None) -> bool:
    if not name:
        return False
    leaf = str(name).split(".")[-1].upper()
    return leaf.startswith(TRANSIENT_NAME_PREFIXES)

def _node_attr(node: Any, field: str) -> str:
    """Read a field off a LineageNode.

    LineageNode exposes name/domain/status through its __repr__, but the backing
    attributes are prefixed, e.g. `_lineage_node_name`. Read the prefixed name
    first and fall back to the public one in case a future release promotes them.
    """
    for candidate in (f"_lineage_node_{field}", field):
        value = getattr(node, candidate, None)
        if value not in (None, "", "None"):
            return str(value)
    return ""

def capture_lineage(session: Session, cfg: GovernanceConfig, gaps: GapTracker) -> dict[str, Any]:
    """Snapshot upstream and downstream lineage. Returns a card summary."""
    snapshot_id = new_id("LIN")
    ts = now()
    rows: list[list[Any]] = []
    summary: dict[str, Any] = {
        "snapshot_id": snapshot_id,
        "upstream": [],
        "downstream": [],
        "edge_count": 0,
    }

    reg = Registry(session, database_name=cfg.model.database, schema_name=cfg.model.schema)
    try:
        mv = reg.get_model(cfg.model.fqn).version(cfg.model.version)
    except Exception as exc:  # noqa: BLE001
        gaps.add("lineage", f"could not load model version: {exc}")
        return summary

    direct_sources: list[tuple[str, str]] = []

    for direction in ("upstream", "downstream"):
        try:
            nodes = mv.lineage(direction=direction)
        except Exception as exc:  # noqa: BLE001
            gaps.add("lineage", f"ModelVersion.lineage({direction}) failed: {exc}")
            continue

        if not nodes and direction == "upstream":
            gaps.add(
                "lineage",
                "no upstream lineage recorded for this model version. The model was "
                "most likely logged with a pandas DataFrame as sample_input_data; a "
                "Snowpark DataFrame is required for Snowflake to capture provenance.",
            )

        for node in nodes:
            name = _node_attr(node, "name")
            domain = _node_attr(node, "domain").upper()
            status = _node_attr(node, "status")
            if not name:
                gaps.add(
                    "lineage",
                    f"a {direction} lineage node had no readable name (node repr: {str(node)[:120]})",
                )
                continue
            src, tgt = (name, cfg.model.fqn) if direction == "upstream" else (cfg.model.fqn, name)
            src_domain, tgt_domain = (domain, "MODEL") if direction == "upstream" else ("MODEL", domain)
            rows.append(
                [
                    cfg.model.fqn,
                    cfg.model.version,
                    snapshot_id,
                    direction.upper(),
                    1,
                    src,
                    src_domain,
                    tgt,
                    tgt_domain,
                    status,
                    "MODEL_VERSION_API",
                    ts,
                ]
            )
            summary[direction].append({"name": name, "domain": domain, "distance": 1})
            if direction == "upstream" and domain in WALKABLE_DOMAINS and not _is_transient(name):
                direct_sources.append((name, domain))

    # Continue the upstream walk from each data source using GET_LINEAGE, which
    # does work for tables and views.
    for source_name, source_domain in direct_sources:
        rows.extend(
            _walk_with_get_lineage(session, cfg, snapshot_id, ts, source_name, source_domain, gaps, summary)
        )

    if rows:
        insert_rows(
            session,
            cfg.governance.table("MODEL_LINEAGE_SNAPSHOT"),
            [
                "MODEL_FQN",
                "MODEL_VERSION",
                "SNAPSHOT_ID",
                "DIRECTION",
                "DISTANCE",
                "SOURCE_NAME",
                "SOURCE_DOMAIN",
                "TARGET_NAME",
                "TARGET_DOMAIN",
                "OBJECT_STATUS",
                "DISCOVERED_VIA",
                "CAPTURED_AT",
            ],
            rows,
        )
    summary["edge_count"] = len(rows)
    return summary

def _walk_with_get_lineage(
    session: Session,
    cfg: GovernanceConfig,
    snapshot_id: str,
    ts: Any,
    source_name: str,
    source_domain: str,
    gaps: GapTracker,
    summary: dict[str, Any],
) -> list[list[Any]]:
    """Walk upstream from a table/view using GET_LINEAGE."""
    rows: list[list[Any]] = []
    try:
        result = session.sql(
            "SELECT * FROM TABLE(SNOWFLAKE.CORE.GET_LINEAGE(?, ?, 'UPSTREAM', ?))",
            params=[qualify(source_name), source_domain, MAX_WALK_DISTANCE],
        ).collect()
    except Exception as exc:  # noqa: BLE001
        gaps.add("lineage", f"GET_LINEAGE walk from {source_name} failed: {exc}")
        return rows

    for r in result:
        d = r.as_dict()
        src = _join_name(
            d.get("SOURCE_OBJECT_DATABASE"), d.get("SOURCE_OBJECT_SCHEMA"), d.get("SOURCE_OBJECT_NAME")
        )
        tgt = _join_name(
            d.get("TARGET_OBJECT_DATABASE"), d.get("TARGET_OBJECT_SCHEMA"), d.get("TARGET_OBJECT_NAME")
        )
        if _is_transient(src) or _is_transient(tgt):
            continue
        # +1 because distance is measured from the data source, not the model.
        distance = int(d.get("DISTANCE") or 1) + 1
        rows.append(
            [
                cfg.model.fqn,
                cfg.model.version,
                snapshot_id,
                "UPSTREAM",
                distance,
                src,
                d.get("SOURCE_OBJECT_DOMAIN"),
                tgt,
                d.get("TARGET_OBJECT_DOMAIN"),
                d.get("SOURCE_STATUS"),
                "GET_LINEAGE",
                ts,
            ]
        )
        if src:
            summary["upstream"].append(
                {"name": src, "domain": d.get("SOURCE_OBJECT_DOMAIN"), "distance": distance}
            )
    return rows

def _join_name(db: Any, schema: Any, name: Any) -> str | None:
    parts = [p for p in (db, schema, name) if p]
    return ".".join(str(p) for p in parts) if parts else None
```

### `ml_governance/render/evidence_pack.html.j2`

```
{#
  Model governance evidence pack.

  Self-contained by design: no CDN, no remote fonts, no external scripts, no
  inline event handlers. It has to render in a sandboxed viewer, survive being
  emailed to an auditor, and open from a file:// path years from now.

  All values are escaped by Jinja's autoescape; nothing here uses |safe on
  user-controlled content.
#}<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Model Evidence Pack — {{ card.identity.model_fqn }} {{ card.identity.model_version }}</title>
<style>
  :root {
    --ink: #1a1d21;
    --muted: #5b6470;
    --line: #dfe3e8;
    --bg: #ffffff;
    --panel: #f6f8fa;
    --accent: #29b5e8;
    --ok: #1a7f43;
    --warn: #b45309;
    --bad: #b42318;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0; padding: 0 0 4rem;
    font: 15px/1.55 -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    color: var(--ink); background: var(--bg);
  }
  .wrap { max-width: 1080px; margin: 0 auto; padding: 0 1.5rem; }
  header {
    border-bottom: 3px solid var(--accent); padding: 2rem 0 1.25rem; margin-bottom: 1.5rem;
  }
  h1 { font-size: 1.5rem; margin: 0 0 .35rem; letter-spacing: -.01em; }
  h2 {
    font-size: 1.05rem; margin: 2.25rem 0 .75rem; padding-bottom: .35rem;
    border-bottom: 1px solid var(--line); text-transform: uppercase;
    letter-spacing: .06em; color: var(--muted);
  }
  h3 { font-size: .95rem; margin: 1.25rem 0 .5rem; }
  .sub { color: var(--muted); font-size: .9rem; }
  .mono { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: .85em; }
  .badge {
    display: inline-block; padding: .2rem .6rem; border-radius: 999px;
    font-size: .78rem; font-weight: 600; letter-spacing: .03em; border: 1px solid transparent;
  }
  .badge-CERTIFIED { background: #e7f6ec; color: var(--ok); border-color: #b7e2c5; }
  .badge-REJECTED { background: #fdecea; color: var(--bad); border-color: #f5c2be; }
  .badge-DRAFT, .badge-TO-BE-REVIEWED, .badge-IN-REVIEW { background: #fef6e7; color: var(--warn); border-color: #f5dcae; }
  .badge-DEPRECATED { background: #eceef1; color: var(--muted); border-color: var(--line); }
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: .85rem; }
  .kpi { background: var(--panel); border: 1px solid var(--line); border-radius: 8px; padding: .85rem 1rem; }
  .kpi .label { font-size: .74rem; text-transform: uppercase; letter-spacing: .06em; color: var(--muted); }
  .kpi .value { font-size: 1.25rem; font-weight: 600; margin-top: .2rem; }
  table { width: 100%; border-collapse: collapse; margin: .5rem 0 1rem; font-size: .88rem; }
  th, td { text-align: left; padding: .45rem .6rem; border-bottom: 1px solid var(--line); vertical-align: top; }
  th { background: var(--panel); font-weight: 600; font-size: .78rem; text-transform: uppercase; letter-spacing: .04em; color: var(--muted); }
  td.num, th.num { text-align: right; font-variant-numeric: tabular-nums; }
  tr.ref td { background: #f0f9fd; }
  .bar { display: inline-block; height: 9px; background: var(--accent); border-radius: 2px; vertical-align: middle; }
  .gap { background: #fef6e7; border-left: 3px solid var(--warn); padding: .55rem .8rem; margin: .35rem 0; border-radius: 0 4px 4px 0; }
  .gap .where { font-weight: 600; font-size: .8rem; text-transform: uppercase; letter-spacing: .04em; color: var(--warn); }
  .note { color: var(--muted); font-size: .85rem; font-style: italic; margin: .35rem 0 1rem; }
  .empty { color: var(--muted); font-size: .88rem; padding: .5rem 0; }
  dl.meta { display: grid; grid-template-columns: max-content 1fr; gap: .3rem 1.25rem; margin: .5rem 0 1rem; font-size: .9rem; }
  dl.meta dt { color: var(--muted); }
  dl.meta dd { margin: 0; }
  footer { margin-top: 3rem; padding-top: 1rem; border-top: 1px solid var(--line); color: var(--muted); font-size: .82rem; }
  .disparity-flag { color: var(--bad); font-weight: 600; }
  @media print {
    body { font-size: 11pt; }
    h2 { page-break-after: avoid; }
    table { page-break-inside: avoid; }
  }
</style>
</head>
<body>
<div class="wrap">

<header>
  <h1>Model Evidence Pack</h1>
  <div class="sub mono">{{ card.identity.model_fqn }} &nbsp;·&nbsp; version {{ card.identity.model_version }}</div>
  <div style="margin-top:.75rem">
    <span class="badge badge-{{ state_class }}">{{ governance_state.LIFECYCLE_STATE | default('UNREGISTERED') }}</span>
    <span class="badge badge-DEPRECATED">{{ card.identity.risk_tier }} RISK</span>
    <span class="sub">&nbsp;generated {{ generated_at }}</span>
  </div>
</header>

<div class="grid">
  <div class="kpi">
    <div class="label">Card completeness</div>
    <div class="value">{{ (card.completeness * 100) | round(0) | int }}%</div>
  </div>
  <div class="kpi">
    <div class="label">Evidence gaps</div>
    <div class="value">{{ card.gaps | length }}</div>
  </div>
  <div class="kpi">
    <div class="label">Lineage edges</div>
    <div class="value">{{ card.lineage.edge_count | default(0) }}</div>
  </div>
  <div class="kpi">
    <div class="label">Approval events</div>
    <div class="value">{{ approvals | length }}</div>
  </div>
</div>

{# ─── Promotion readiness: the single question a reviewer opens this for ─── #}
<h2>Promotion readiness</h2>
<dl class="meta">
  <dt>Promotable</dt>
  <dd><strong>{{ 'YES' if promotable.ok else 'NO' }}</strong> — {{ promotable.reason }}</dd>
  <dt>Required for {{ card.identity.risk_tier }} risk</dt>
  <dd class="mono">{{ required_evidence | join(', ') }}</dd>
  <dt>Missing</dt>
  <dd class="mono">{{ missing_evidence | join(', ') if missing_evidence else 'none' }}</dd>
</dl>

{# ─── Identity and intent ─── #}
<h2>Purpose and scope</h2>
<dl class="meta">
  <dt>Use case</dt><dd>{{ card.documentation.use_case | default('—', true) }}</dd>
  <dt>Business owner</dt><dd>{{ card.documentation.business_owner | default('—', true) }}</dd>
  <dt>Model owner (role)</dt><dd class="mono">{{ card.registry_metadata.model_owner | default('—', true) }}</dd>
  <dt>Intended use</dt><dd>{{ card.documentation.intended_use | default('—', true) }}</dd>
  <dt>Out of scope</dt><dd>{{ card.documentation.out_of_scope_use | default('—', true) }}</dd>
</dl>

{# ─── Registry facts ─── #}
<h2>Model as registered</h2>
<dl class="meta">
  <dt>Model type</dt><dd class="mono">{{ card.registry_metadata.model_type | default('—', true) }}</dd>
  <dt>Task</dt><dd class="mono">{{ card.registry_metadata.task | default('—', true) }}</dd>
  <dt>Registered</dt><dd>{{ card.registry_metadata.created_on | default('—', true) }}</dd>
  <dt>Default version</dt>
  <dd class="mono">
    {{ card.registry_metadata.default_version | default('—', true) }}
    {% if card.registry_metadata.is_default_version is defined and not card.registry_metadata.is_default_version %}
      <span class="disparity-flag">(this is not the default version)</span>
    {% endif %}
  </dd>
  <dt>Functions</dt><dd class="mono">{{ card.registry_metadata.functions | join(', ') if card.registry_metadata.functions else '—' }}</dd>
  <dt>Input features</dt><dd>{{ card.registry_metadata.feature_count | default('—', true) }}</dd>
</dl>

{% if card.registry_metadata.metrics %}
<h3>Metrics recorded on the version</h3>
<table>
  <thead><tr><th>Metric</th><th class="num">Value</th></tr></thead>
  <tbody>
  {% for k, v in card.registry_metadata.metrics.items() %}
    <tr><td class="mono">{{ k }}</td><td class="num">{{ v }}</td></tr>
  {% endfor %}
  </tbody>
</table>
{% endif %}

{% if card.registry_metadata.input_features %}
<h3>Input signature</h3>
<table>
  <thead><tr><th>Feature</th><th>Type</th></tr></thead>
  <tbody>
  {% for f in card.registry_metadata.input_features %}
    <tr><td class="mono">{{ f.name }}</td><td class="mono">{{ f.dtype }}</td></tr>
  {% endfor %}
  </tbody>
</table>
{% endif %}

{# ─── Training run ─── #}
<h2>How it was trained</h2>
{% if card.training_run.found %}
<dl class="meta">
  <dt>Experiment</dt><dd class="mono">{{ card.training_run.experiment }}</dd>
  <dt>Run</dt><dd class="mono">{{ card.training_run.run_name }}</dd>
  <dt>Status</dt><dd>{{ card.training_run.status | default('—', true) }}</dd>
  <dt>Started</dt><dd>{{ card.training_run.started_on | default('—', true) }}</dd>
</dl>
{% if card.training_run.params %}
<h3>Parameters</h3>
<table>
  <thead><tr><th>Parameter</th><th>Value</th></tr></thead>
  <tbody>
  {% for k, v in card.training_run.params.items() %}
    <tr><td class="mono">{{ k }}</td><td class="mono">{{ v }}</td></tr>
  {% endfor %}
  </tbody>
</table>
{% endif %}
{% if card.training_run.metrics %}
<h3>Run metrics</h3>
<table>
  <thead><tr><th>Metric</th><th class="num">Value</th></tr></thead>
  <tbody>
  {% for k, v in card.training_run.metrics.items() %}
    <tr><td class="mono">{{ k }}</td><td class="num">{{ v }}</td></tr>
  {% endfor %}
  </tbody>
</table>
{% endif %}
{% else %}
<p class="empty">No training run linked. Parameters and fit metrics are not evidenced.</p>
{% endif %}

{# ─── Explainability ─── #}
<h2>Feature attribution</h2>
{% if card.explainability.available %}
<p class="note">
  Shapley values from the Model Registry's native explain function, averaged over
  {{ card.explainability.sample_rows }} sampled rows.
  {% if card.explainability.is_multiclass %}
  This is a multiclass model, so attributions are per class.
  {% endif %}
</p>
<table>
  <thead>
    <tr>
      <th>Rank</th><th>Feature</th>
      {% if card.explainability.is_multiclass %}<th>Class</th>{% endif %}
      <th class="num">Mean |SHAP|</th><th>Relative</th>
    </tr>
  </thead>
  <tbody>
  {% for f in card.explainability.top_features %}
    <tr>
      <td class="num">{{ loop.index }}</td>
      <td class="mono">{{ f.feature }}</td>
      {% if card.explainability.is_multiclass %}<td class="mono">{{ f.class | default('—', true) }}</td>{% endif %}
      <td class="num">{{ '%.5f' | format(f.mean_abs_shap) }}</td>
      <td><span class="bar" style="width: {{ (f.mean_abs_shap / top_shap * 160) | round(1) }}px"></span></td>
    </tr>
  {% endfor %}
  </tbody>
</table>
{% else %}
<p class="empty">No attributions available for this version.</p>
{% endif %}

{# ─── Lineage ─── #}
<h2>Data provenance</h2>
<p class="note">
  Point-in-time snapshot, not a live query. Edges found via the model version API
  and by walking upstream from the model's data source.
</p>
{% if lineage_edges %}
<table class="lineage">
  <thead>
    <tr><th>Direction</th><th class="num">Hops</th><th>Source</th><th>Target</th><th>Found via</th></tr>
  </thead>
  <tbody>
  {% for e in lineage_edges %}
    <tr>
      <td>{{ e.DIRECTION }}</td>
      <td class="num">{{ e.DISTANCE }}</td>
      <td class="mono">{{ e.SOURCE_NAME | default('—', true) }} <span class="sub">{{ e.SOURCE_DOMAIN }}</span></td>
      <td class="mono">{{ e.TARGET_NAME | default('—', true) }} <span class="sub">{{ e.TARGET_DOMAIN }}</span></td>
      <td class="sub mono">{{ e.DISCOVERED_VIA }}</td>
    </tr>
  {% endfor %}
  </tbody>
</table>
{% else %}
<p class="empty">No lineage captured. Upstream provenance requires the model to have been logged with a Snowpark DataFrame as sample_input_data.</p>
{% endif %}

{# ─── Fairness ─── #}
<h2>Segment performance</h2>
<p class="note">
  Performance sliced across nominated segments, with disparity expressed as a ratio
  against the reference segment (1.000 means parity). This is evidence of outcome
  differences, not a compliance determination; which attributes are protected and
  what threshold matters are decisions for your risk and legal functions.
</p>
{% if card.fairness.available %}
{% if card.fairness.worst %}
<div class="kpi" style="margin-bottom:1rem">
  <div class="label">Largest divergence from parity</div>
  <div class="value">
    {{ '%.3f' | format(card.fairness.worst.disparity_vs_ref) }}&times;
    <span class="sub" style="font-size:.8rem;font-weight:400">
      {{ card.fairness.worst.metric }} for
      {{ card.fairness.worst.segment_column }} = {{ card.fairness.worst.segment_value }}
    </span>
  </div>
</div>
{% endif %}
{% for seg_col, seg in card.fairness.segments.items() %}
<h3>{{ seg_col }} <span class="sub">(reference: {{ seg.reference }})</span></h3>
<table>
  <thead>
    <tr>
      <th>Segment</th><th class="num">Rows</th>
      {% for m in fairness_metric_order %}<th class="num">{{ m | replace('_', ' ') | title }}</th>{% endfor %}
    </tr>
  </thead>
  <tbody>
  {% for g in seg.groups %}
    <tr class="{{ 'ref' if g.is_reference else '' }}">
      <td class="mono">{{ g.value | default('(null)', true) }}{% if g.is_reference %} <span class="sub">ref</span>{% endif %}</td>
      <td class="num">{{ g.row_count }}</td>
      {% for m in fairness_metric_order %}
        {% set cell = g.metrics.get(m) %}
        <td class="num">
          {% if cell and cell.value is not none %}
            {{ '%.4f' | format(cell.value) }}
            {% if cell.disparity_vs_ref is not none and not g.is_reference %}
              <br><span class="sub {{ 'disparity-flag' if (cell.disparity_vs_ref < 0.8 or cell.disparity_vs_ref > 1.25) else '' }}">{{ '%.3f' | format(cell.disparity_vs_ref) }}&times;</span>
            {% endif %}
          {% else %}—{% endif %}
        </td>
      {% endfor %}
    </tr>
  {% endfor %}
  </tbody>
</table>
{% endfor %}
{% else %}
<p class="empty">No segment evaluation run.</p>
{% endif %}

{# ─── Drift ─── #}
{% if drift %}
<h2>Drift history</h2>
<table>
  <thead><tr><th>Window</th><th>Column</th><th>Metric</th><th class="num">Value</th></tr></thead>
  <tbody>
  {% for d in drift %}
    <tr>
      <td>{{ d.get('EVENT_TIMESTAMP') or d.get('WINDOW_START') or '—' }}</td>
      <td class="mono">{{ d.get('COLUMN_NAME') | default('—', true) }}</td>
      <td class="mono">{{ d.get('METRIC_NAME') | default('—', true) }}</td>
      <td class="num">{{ d.get('VALUE') | default('—', true) }}</td>
    </tr>
  {% endfor %}
  </tbody>
</table>
{% endif %}

{# ─── Approval trail ─── #}
<h2>Approval trail</h2>
<p class="note">Append-only. A reversal appears as a new row, never as an edit.</p>
{% if approvals %}
<table>
  <thead>
    <tr><th>Recorded</th><th>Transition</th><th>User</th><th>Role</th><th>Rationale</th><th>Evidence</th></tr>
  </thead>
  <tbody>
  {% for a in approvals %}
    <tr>
      <td>{{ a.RECORDED_AT }}</td>
      <td class="mono">{{ a.FROM_STATE | default('(new)', true) }} &rarr; {{ a.TO_STATE }}</td>
      <td class="mono">{{ a.ACTOR_USER }}</td>
      <td class="mono">{{ a.ACTOR_ROLE }}</td>
      <td>{{ a.RATIONALE }}</td>
      <td class="sub mono">{{ a.EVIDENCE_REF | default('—', true) }}</td>
    </tr>
  {% endfor %}
  </tbody>
</table>
{% else %}
<p class="empty">No approval events recorded.</p>
{% endif %}

{# ─── Gaps: last, and never omitted ─── #}
<h2>Known gaps</h2>
{% if card.gaps %}
<p class="note">Listed explicitly so that an incomplete pack cannot be mistaken for a complete one.</p>
{% for g in card.gaps %}
<div class="gap">
  <div class="where">{{ g.section }}</div>
  <div>{{ g.reason }}</div>
</div>
{% endfor %}
{% else %}
<p class="empty">None. Every expected section was collected.</p>
{% endif %}

<footer>
  Generated by <span class="mono">ml-model-governance</span> ({{ tool_version }}) on
  {{ generated_at }} by <span class="mono">{{ generated_by }}</span>.
  Governance store: <span class="mono">{{ governance_store }}</span>.<br>
  Evidence is drawn from the Snowflake Model Registry, ML Experiments, object
  lineage and the governance tables at the time of generation.
</footer>

</div>
</body>
</html>
```

### `ml_governance/state.py`

Copy code

```
"""Lifecycle state machine, approval trail, and the promotion gate.

Two constraints shape this module, both verified live rather than assumed:

* `ALTER MODEL <fqn> SET TAG ...` works (the object-tagging docs omit MODEL, but
  it does work, including with the CERTIFICATION_STATUS system tag).
* There is NO syntax for tagging an individual model VERSION. Both
  `ALTER MODEL m MODIFY VERSION V1 SET TAG` and `ALTER MODEL m VERSION V1 SET TAG`
  are syntax errors.

Therefore MODEL_INVENTORY is the source of truth for per-version state, and the
model-object tag is a mirror that is only meaningful for the default version. The
mirror is written on a best-effort basis after the state change commits, and never
gates a transition, because a missing tag privilege must not be able to block an
approval record.

Transitions are written by the RECORD_TRANSITION procedure (sql/01_setup.sql),
the approver role's only write path. It re-checks every rule in transition() and
writes each state change with its MODEL_APPROVALS row in one transaction, so the
state can't move without a trail entry. Registration runs as the owner role and
uses the same one-transaction write.
"""

from __future__ import annotations

import json
import sys
from typing import Any

from snowflake.snowpark import Session

from .common import GapTracker, bind_ts, new_id, now, qualify, sql_str
from .config import REQUIRED_EVIDENCE, VALID_RISK_TIERS, GovernanceConfig

DRAFT = "DRAFT"
TO_BE_REVIEWED = "TO BE REVIEWED"
IN_REVIEW = "IN REVIEW"
CERTIFIED = "CERTIFIED"
REJECTED = "REJECTED"
DEPRECATED = "DEPRECATED"

# Values match SNOWFLAKE.TAGS.CERTIFICATION_STATUS exactly, spaces included.
ALL_STATES = (DRAFT, TO_BE_REVIEWED, IN_REVIEW, CERTIFIED, REJECTED, DEPRECATED)

# Legal transitions. Rejection returns to DRAFT for rework rather than being
# terminal, and a certified model can be deprecated but never silently un-certified.
LEGAL_TRANSITIONS: dict[str, tuple[str, ...]] = {
    DRAFT: (TO_BE_REVIEWED, DEPRECATED),
    TO_BE_REVIEWED: (IN_REVIEW, DRAFT, DEPRECATED),
    IN_REVIEW: (CERTIFIED, REJECTED, DRAFT),
    CERTIFIED: (DEPRECATED, IN_REVIEW),
    REJECTED: (DRAFT, DEPRECATED),
    DEPRECATED: (),
}

# States that permit serving traffic.
PROMOTABLE_STATES = (CERTIFIED,)
# Only an approver role may record these, enforced by RECORD_TRANSITION too.
DECISION_STATES = (CERTIFIED, REJECTED)

class TransitionError(RuntimeError):
    """An illegal or unauthorized state transition."""

class EvidenceIncomplete(RuntimeError):
    """Required governance evidence is missing for this risk tier."""

def get_state(session: Session, cfg: GovernanceConfig) -> dict[str, Any] | None:
    """Current inventory row for this model version, or None if unregistered."""
    rows = session.sql(
        f"SELECT * FROM {qualify(cfg.governance.table('MODEL_INVENTORY'))} "
        "WHERE MODEL_FQN = ? AND MODEL_VERSION = ?",
        params=[cfg.model.fqn, cfg.model.version],
    ).collect()
    return rows[0].as_dict() if rows else None

def register(session: Session, cfg: GovernanceConfig) -> dict[str, Any]:
    """Ensure the model version is in the inventory, starting at DRAFT.

    Idempotent: re-registering an existing version leaves its state untouched and
    only refreshes the descriptive documentation fields.
    """
    existing = get_state(session, cfg)
    actor = _current_actor(session)
    inventory = qualify(cfg.governance.table("MODEL_INVENTORY"))
    owner = _model_owner(session, cfg)
    doc = cfg.documentation

    if existing:
        session.sql(
            f"""
            UPDATE {inventory} SET
                RISK_TIER = ?, USE_CASE = ?, BUSINESS_OWNER = ?,
                INTENDED_USE = ?, OUT_OF_SCOPE_USE = ?, MODEL_OWNER = COALESCE(?, MODEL_OWNER)
            WHERE MODEL_FQN = ? AND MODEL_VERSION = ?
            """,
            params=[
                cfg.risk_tier,
                doc.use_case,
                doc.business_owner,
                doc.intended_use,
                doc.out_of_scope_use,
                owner,
                cfg.model.fqn,
                cfg.model.version,
            ],
        ).collect()
        return get_state(session, cfg)  # type: ignore[return-value]

    insert_inventory = (
        f"""
        INSERT INTO {inventory}
            (MODEL_FQN, MODEL_VERSION, LIFECYCLE_STATE, RISK_TIER, USE_CASE,
             MODEL_OWNER, BUSINESS_OWNER, INTENDED_USE, OUT_OF_SCOPE_USE,
             FIRST_REGISTERED_AT, STATE_UPDATED_AT, STATE_UPDATED_BY)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """,
        [
            cfg.model.fqn,
            cfg.model.version,
            DRAFT,
            cfg.risk_tier,
            doc.use_case,
            owner,
            doc.business_owner,
            doc.intended_use,
            doc.out_of_scope_use,
            bind_ts(now()),
            bind_ts(now()),
            actor["user"],
        ],
    )

    _write_atomically(
        session,
        [_approval_statement(cfg, None, DRAFT, "Initial registration", None, actor), insert_inventory],
    )
    _mirror_tag(session, cfg, DRAFT)
    return get_state(session, cfg)  # type: ignore[return-value]

def transition(
    session: Session,
    cfg: GovernanceConfig,
    to_state: str,
    rationale: str,
    evidence_ref: str | None = None,
    enforce_evidence: bool = True,
) -> dict[str, Any]:
    """Move a model version to a new state, recording who did it and why.

    The write goes through the RECORD_TRANSITION procedure, which repeats every
    check below and is the only write path the approver role has. The checks
    here only give a clear error before the call.

    Raises TransitionError for an illegal transition or a policy violation, and
    EvidenceIncomplete when promoting to CERTIFIED without the evidence the risk
    tier requires. With enforce_evidence=False, a certification that skips missing
    evidence is allowed, and its trail row says so.
    """
    to_state = to_state.upper() if to_state.upper() in ALL_STATES else to_state
    if to_state not in ALL_STATES:
        raise TransitionError(f"unknown state {to_state!r}; valid states: {ALL_STATES}")

    if not rationale or not rationale.strip():
        raise TransitionError(
            "a rationale is required for every transition; an audit trail without "
            "reasons is not an audit trail"
        )

    current = get_state(session, cfg)
    if current is None:
        raise TransitionError(
            f"{cfg.model.fqn} version {cfg.model.version} is not registered; call register() first"
        )

    from_state = current["LIFECYCLE_STATE"]
    allowed = LEGAL_TRANSITIONS.get(from_state, ())
    if to_state not in allowed:
        raise TransitionError(
            f"illegal transition {from_state!r} -> {to_state!r}. "
            f"Allowed from {from_state!r}: {allowed or '(terminal state)'}"
        )

    actor = _current_actor(session)

    if to_state == CERTIFIED:
        # Read the owner now, not only at registration, so a later ownership
        # change still counts; fall back to the registered owner.
        owner = _model_owner(session, cfg) or current.get("MODEL_OWNER")
        _check_approver_policy(cfg, owner, actor)
    if to_state in DECISION_STATES:
        _check_decision_role(cfg, to_state, actor)
    if to_state == CERTIFIED:
        missing = missing_evidence(session, cfg)
        if missing and enforce_evidence:
            raise EvidenceIncomplete(
                f"cannot certify a {cfg.risk_tier} risk model: missing "
                f"{', '.join(missing)}. Required for this tier: "
                f"{', '.join(REQUIRED_EVIDENCE[cfg.risk_tier])}"
            )

    rows = session.sql(
        f"CALL {qualify(cfg.governance.table('RECORD_TRANSITION'))}(?, ?, ?, ?, ?, ?, ?, ?)",
        params=[
            cfg.model.fqn,
            cfg.model.version,
            to_state,
            rationale,
            evidence_ref,
            actor["role"],
            not enforce_evidence,
            cfg.governance.mirror_state_tag,
        ],
    ).collect()
    result = json.loads(rows[0][0])
    if not result.get("ok"):
        error = EvidenceIncomplete if result.get("kind") == "evidence" else TransitionError
        raise error(result.get("error", "RECORD_TRANSITION refused the transition"))
    _warn_tag(result.get("tag", ""))
    return get_state(session, cfg)  # type: ignore[return-value]

def missing_evidence(session: Session, cfg: GovernanceConfig) -> list[str]:
    """Which evidence required by this risk tier has not been collected."""
    gov = cfg.governance
    checks = {
        "card": ("MODEL_CARDS", None),
        "explainability": ("MODEL_EXPLANATIONS_GLOBAL", None),
        "lineage": ("MODEL_LINEAGE_SNAPSHOT", None),
        "fairness": ("MODEL_FAIRNESS_METRICS", None),
    }
    missing: list[str] = []
    for evidence in REQUIRED_EVIDENCE[cfg.risk_tier]:
        table, _ = checks[evidence]
        count = session.sql(
            f"SELECT COUNT(*) AS C FROM {qualify(gov.table(table))} "
            "WHERE MODEL_FQN = ? AND MODEL_VERSION = ?",
            params=[cfg.model.fqn, cfg.model.version],
        ).collect()[0]["C"]
        if not count:
            missing.append(evidence)
    return missing

def is_promotable(session: Session, cfg: GovernanceConfig) -> tuple[bool, str]:
    """Whether this version may serve traffic. Returns (ok, human reason)."""
    current = get_state(session, cfg)
    if current is None:
        return False, (
            f"{cfg.model.fqn} version {cfg.model.version} is not registered in "
            f"{cfg.governance.table('MODEL_INVENTORY')}"
        )
    state = current["LIFECYCLE_STATE"]
    if state not in PROMOTABLE_STATES:
        return False, (f"lifecycle state is {state!r}; promotion requires {' or '.join(PROMOTABLE_STATES)}")
    missing = missing_evidence(session, cfg)
    if missing:
        return False, (f"state is {state} but required evidence is missing: {', '.join(missing)}")
    return True, f"{state}, all evidence required for {cfg.risk_tier} risk present"

def approval_history(session: Session, cfg: GovernanceConfig) -> list[dict[str, Any]]:
    rows = session.sql(
        f"SELECT * FROM {qualify(cfg.governance.table('MODEL_APPROVALS'))} "
        "WHERE MODEL_FQN = ? AND MODEL_VERSION = ? ORDER BY RECORDED_AT",
        params=[cfg.model.fqn, cfg.model.version],
    ).collect()
    return [r.as_dict() for r in rows]

# ─── internals ────────────────────────────────────────────────────────────────

def _current_actor(session: Session) -> dict[str, str]:
    row = session.sql("SELECT CURRENT_USER() AS U, CURRENT_ROLE() AS R").collect()[0]
    return {"user": row["U"], "role": row["R"]}

def _model_owner(session: Session, cfg: GovernanceConfig) -> str | None:
    """The role that owns the model, or None if it can't be read.

    None never passes the four-eyes check: _check_approver_policy refuses to
    certify when the owner is unknown.
    """
    try:
        rows = session.sql(
            f"SHOW MODELS LIKE {sql_str(qualify(cfg.model.name))} IN SCHEMA "
            f"{qualify(cfg.model.database + '.' + cfg.model.schema)}"
        ).collect()
        return rows[0].as_dict().get("owner") if rows else None
    except Exception:  # noqa: BLE001 - an unknown owner is handled by the caller
        return None

def _check_approver_policy(cfg: GovernanceConfig, owner: str | None, actor: dict[str, str]) -> None:
    """Client-side copy of the four-eyes rule; RECORD_TRANSITION enforces it again."""
    # Fail closed: if the owner can't be determined, four-eyes can't be shown to
    # hold, so the certification is refused.
    if not owner:
        raise TransitionError(
            "four-eyes policy: the model's owner role can't be determined, so "
            "certification is refused. Check that this role can see the model "
            "(USAGE on its schema and the model), then retry."
        )
    if owner.upper() == actor["role"].upper():
        raise TransitionError(
            f"four-eyes policy: role {actor['role']} owns this model and "
            f"therefore cannot approve it. Approve as a different role."
        )

def _check_decision_role(cfg: GovernanceConfig, to_state: str, actor: dict[str, str]) -> None:
    """Client-side copy of the approver allowlist; RECORD_TRANSITION enforces it again.

    Holding a role isn't enough to decide: every user holds PUBLIC, so naming it
    (or any non-owner role) would otherwise get around four-eyes.
    """
    permitted = cfg.approval.approver_roles
    if actor["role"].upper() not in permitted:
        raise TransitionError(
            f"approver policy: role {actor['role']} is not permitted to record a "
            f"{to_state} decision. Permitted: {', '.join(permitted) or '(none)'}"
        )

def _check_tag_values(state: str, risk_tier: str) -> None:
    if state not in ALL_STATES or risk_tier not in VALID_RISK_TIERS:
        raise ValueError(f"refusing to tag with unexpected values {state!r}, {risk_tier!r}")

def _approval_statement(
    cfg: GovernanceConfig,
    from_state: str | None,
    to_state: str,
    rationale: str,
    evidence_ref: str | None,
    actor: dict[str, str],
) -> tuple[str, list[Any]]:
    """The INSERT for one MODEL_APPROVALS row, as (sql, params)."""
    return (
        f"""
        INSERT INTO {qualify(cfg.governance.table("MODEL_APPROVALS"))}
            (APPROVAL_ID, MODEL_FQN, MODEL_VERSION, FROM_STATE, TO_STATE,
             ACTOR_USER, ACTOR_ROLE, RATIONALE, EVIDENCE_REF, RECORDED_AT)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """,
        [
            new_id("APR"),
            cfg.model.fqn,
            cfg.model.version,
            from_state,
            to_state,
            actor["user"],
            actor["role"],
            rationale,
            evidence_ref,
            bind_ts(now()),
        ],
    )

def _write_atomically(session: Session, statements: list[tuple[str, list[Any]]]) -> None:
    """Run DML statements in one explicit transaction; roll back if any fails."""
    session.sql("BEGIN").collect()
    try:
        for sql, params in statements:
            session.sql(sql, params=params).collect()
        session.sql("COMMIT").collect()
    except BaseException:
        session.sql("ROLLBACK").collect()
        raise

def _warn_tag(status: str) -> None:
    """Report a tag-mirror failure on one line; it never blocks a decision."""
    if status.startswith(("failed", "skipped:")):
        print(f"warning: lifecycle tag not mirrored onto the model ({status})", file=sys.stderr)

def _mirror_tag(session: Session, cfg: GovernanceConfig, state: str) -> None:
    """Mirror state onto the model object at registration, best effort.

    Only meaningful when this version is the default, since Snowflake cannot tag
    an individual version. A failure is reported, not raised: the table is the
    record, and a missing tag privilege must never block registration.
    Transitions mirror the tag inside RECORD_TRANSITION instead.
    """
    if not cfg.governance.mirror_state_tag:
        return
    tag = cfg.governance.table("MODEL_LIFECYCLE_STATE")
    try:
        # DDL takes no bind parameters, so the values are literals, checked
        # against the fixed state and tier lists first.
        _check_tag_values(state, cfg.risk_tier)
        session.sql(
            f"ALTER MODEL {qualify(cfg.model.fqn)} SET TAG {qualify(tag)} = {sql_str(state)}"
        ).collect()
        session.sql(
            f"ALTER MODEL {qualify(cfg.model.fqn)} SET TAG "
            f"{qualify(cfg.governance.table('MODEL_RISK_TIER'))} = {sql_str(cfg.risk_tier)}"
        ).collect()
    except Exception as exc:  # noqa: BLE001 - deliberate; state of record is the table
        _warn_tag(f"failed: {str(exc).splitlines()[0][:160]}")

def sync_tag_from_inventory(
    session: Session, cfg: GovernanceConfig, gaps: GapTracker | None = None
) -> str | None:
    """Set the model-object tag from the DEFAULT version's inventory state.

    Use this rather than _mirror_tag when you care that the tag is correct: it
    looks up which version is actually the default instead of assuming the version
    being governed is it.
    """
    try:
        rows = session.sql(
            f"SHOW MODELS LIKE {sql_str(qualify(cfg.model.name))} IN SCHEMA "
            f"{qualify(cfg.model.database + '.' + cfg.model.schema)}"
        ).collect()
        if not rows:
            return None
        default_version = rows[0].as_dict().get("default_version_name")
        state_rows = session.sql(
            f"SELECT LIFECYCLE_STATE FROM {qualify(cfg.governance.table('MODEL_INVENTORY'))} "
            "WHERE MODEL_FQN = ? AND MODEL_VERSION = ?",
            params=[cfg.model.fqn, default_version],
        ).collect()
        if not state_rows:
            if gaps:
                gaps.add(
                    "governance_state",
                    f"default version {default_version} is not registered, so the "
                    f"model-object tag cannot be synced",
                )
            return None
        state = state_rows[0]["LIFECYCLE_STATE"]
        _check_tag_values(state, cfg.risk_tier)
        session.sql(
            f"ALTER MODEL {qualify(cfg.model.fqn)} SET TAG "
            f"{qualify(cfg.governance.table('MODEL_LIFECYCLE_STATE'))} = {sql_str(state)}"
        ).collect()
        return state
    except Exception as exc:  # noqa: BLE001
        if gaps:
            gaps.add("governance_state", f"could not sync model tag: {exc}")
        return None
```

## `notebooks/`

### `notebooks/01_governance_walkthrough.ipynb`

Jupyter notebook, shown as Python with Markdown cells as comments.

Copy code

```
# %% [markdown]
# # Model governance walkthrough
#
# Takes one model that already exists in a Snowflake Model Registry from undocumented
# to defensible: a model card, SHAP attributions, a provenance snapshot, segment
# performance, an approval trail, and an exportable evidence pack.
#
# **Prerequisites**
#
# 1. Run `sql/01_setup.sql` as `ACCOUNTADMIN` (from the recipe folder:
#    `snow sql -f sql/01_setup.sql`). It grants you both recipe roles.
# 2. Either point `governance_config.yml` at your own model, or create the demo
#    one with `python scripts/seed_demo_model.py` from the recipe folder.
#
# Runs unchanged locally or as a Snowflake Notebook: `get_session()` picks up an
# active session when there is one and builds a connection when there is not.

# %%
import sys

sys.path.insert(0, "..")  # import ml_governance without installing it

from ml_governance import GovernanceConfig, get_session
from ml_governance.common import GapTracker, ensure_context, use_governance_context

cfg = GovernanceConfig.from_file("../governance_config.yml")
# The active session in a Snowflake Notebook; locally, the connection named by
# SNOWFLAKE_DEFAULT_CONNECTION_NAME (or your default connection).
session = get_session()
# Act as the role that owns the demo model (governance.role in the config).
use_governance_context(session, cfg)

# ModelVersion.run creates a temporary stage, which needs a current database.
ensure_context(session, cfg.model.database, cfg.model.schema)

print(f"model      {cfg.model.fqn} version {cfg.model.version}")
print(f"risk tier  {cfg.risk_tier}")
print(f"evidence   {', '.join(cfg.required_evidence)}")
print(f"store      {cfg.governance.fqn}")

# %% [markdown]
# ## 1. Register the model version
#
# Registration puts the version in the inventory at `DRAFT` and writes the first row
# of the approval trail.
#
# Note where state lives. Tags can be applied to a **model** object
# (`ALTER MODEL ... SET TAG`), and governance is inherently per-version, so
# `MODEL_INVENTORY` holds per-version state as the source of truth and the
# model-object tag mirrors the state of the default version. That keeps the
# lifecycle state visible in Horizon alongside everything else in the account.

# %%
from ml_governance import get_state, register

state = register(session, cfg)
print(f"state        {state['LIFECYCLE_STATE']}")
print(f"model owner  {state['MODEL_OWNER']}")
print(f"registered   {state['FIRST_REGISTERED_AT']}")

# %% [markdown]
# ## 2. Explainability
#
# Uses the registry's native `explain` function, so there is no separate SHAP install
# and the computation happens next to the data.
#
# Two notes on configuration:
#
# - Explainability is available when the model version was logged with an EXPLAIN
#   function. Passing `options={"enable_explainability": True}` to `log_model`
#   makes that explicit and is worth doing for any model you intend to govern. If a
#   version has no EXPLAIN function, that is recorded as a gap in the model card
#   rather than failing the run.
# - Output columns are named `<FEATURE>_explanation`. Binary and regression models
#   return a float per cell; multiclass returns a per-class JSON payload keyed by
#   class index. The collector detects which shape it is looking at and parses
#   accordingly, so multiclass attributions land per class in
#   `MODEL_EXPLANATIONS_GLOBAL`.

# %%
from ml_governance import compute_explanations

gaps = GapTracker()
explainability = compute_explanations(session, cfg, gaps)

print(f"available    {explainability['available']}")
print(f"multiclass   {explainability['is_multiclass']}")
print(f"sample rows  {explainability['sample_rows']}\n")
for i, f in enumerate(explainability["top_features"], 1):
    print(f"  {i}. {f['feature']:<24} mean|SHAP| {f['mean_abs_shap']:.4f}")

# %% [markdown]
# ## 3. Provenance snapshot
#
# Live lineage tells you what is true now; an auditor needs what was true when the
# model was approved, so this is snapshotted.
#
# Two APIs are used together, because each covers a different part of the chain:
#
# - `ModelVersion.lineage()` connects the model version to its immediate data
#   source. Those nodes are populated when the model was logged with a Snowpark
#   DataFrame as `sample_input_data`, so that is the recommended way to log a model
#   you want provenance for.
# - `SNOWFLAKE.CORE.GET_LINEAGE` then walks the rest of the chain across tables and
#   views, back to the raw source.
#
# `DISCOVERED_VIA` records which API found each edge, so the snapshot stays
# traceable.

# %%
from ml_governance import capture_lineage

lineage = capture_lineage(session, cfg, gaps)
print(f"edges captured: {lineage['edge_count']}\n")
for node in sorted(lineage["upstream"], key=lambda n: n["distance"]):
    print(f"  {node['distance']} hop  {str(node['domain']):<8} {node['name']}")

# %% [markdown]
# ## 4. Segment performance
#
# Performance sliced across the segments named in the config, with disparity as a
# ratio against a reference segment.
#
# This measures outcome differences. It is **not** a compliance determination, and it
# does not decide which attributes are protected: that is a decision for your risk
# and legal functions, not for this artifact.
#
# The demo data shows why one metric is not enough. The seeded model's *accuracy* is
# roughly equal across regions, because defaults are rare and predicting "no default"
# scores well everywhere. Its *precision* and *recall* for WEST land near 0.25-0.30x
# of the reference region. An accuracy-only review would call this model even-handed.

# %%
from ml_governance import evaluate_fairness

fairness = evaluate_fairness(session, cfg, gaps)

def fmt(v):
    return f"{v:.4f}" if v is not None else "-"

if fairness["available"]:
    for col, seg in fairness["segments"].items():
        print(f"\n{col}  (reference: {seg['reference']})")
        print(f"  {'segment':<12}{'rows':>7}{'accuracy':>11}{'precision':>11}{'recall':>10}")
        for g in seg["groups"]:
            acc = g["metrics"]["ACCURACY"]["value"]
            prec = g["metrics"]["PRECISION"]["value"]
            tpr = g["metrics"]["TRUE_POSITIVE_RATE"]["value"]
            mark = "  <- ref" if g["is_reference"] else ""
            print(
                f"  {str(g['value']):<12}{g['row_count']:>7}{fmt(acc):>11}{fmt(prec):>11}{fmt(tpr):>10}{mark}"
            )
    if fairness["worst"]:
        w = fairness["worst"]
        print(
            f"\nlargest divergence from parity: {w['disparity_vs_ref']:.3f}x "
            f"({w['metric']} for {w['segment_column']}={w['segment_value']})"
        )
else:
    print("not evaluated:", [g for g in gaps.as_list() if g["section"] == "fairness"])

# %% [markdown]
# ## 5. Build and persist the model card
#
# The card is assembled from live sources rather than maintained by hand, because a
# hand-maintained card is wrong within a month.
#
# Anything that could not be collected is recorded as an explicit gap and lowers the
# completeness score. A card that quietly omits a section looks complete, which makes
# it worse than one that admits what is missing.

# %%
from ml_governance import build_card, persist_card, render_evidence_pack

card = build_card(
    session,
    cfg,
    gaps,
    explainability=explainability,
    lineage=lineage,
    fairness=fairness,
    governance_state={"lifecycle_state": get_state(session, cfg)["LIFECYCLE_STATE"]},
)

print(f"completeness  {card['completeness'] * 100:.0f}%")
print(f"gaps          {len(card['gaps'])}")
for g in card["gaps"]:
    print(f"  [{g['section']}] {g['reason'][:100]}")

html, path = render_evidence_pack(session, cfg, card, output_path="evidence_pack.html")
card_version = persist_card(session, cfg, card, html)
print(f"\ncard v{card_version} persisted; evidence pack written to {path}")

# %% [markdown]
# ## 6. The approval gate
#
# What makes this a control rather than a report:
#
# - transitions follow a fixed state machine, so a model cannot jump from `DRAFT` to
#   `CERTIFIED`;
# - every transition requires a rationale;
# - certifying a `HIGH` risk model requires all four kinds of evidence;
# - four-eyes: the role that owns the model cannot approve it, and a version whose
#   owner is unknown cannot be certified at all.
#
# Every decision is written by the `RECORD_TRANSITION` procedure, which repeats
# these checks and writes the state change and its trail row in one transaction.
# It is the approver role's only write path, so the rules can't be skipped with
# plain SQL.
#
# The refusals are the interesting half, so they run first.

# %%
from ml_governance import CERTIFIED, EvidenceIncomplete, TransitionError, transition

# Illegal jump: refused by the state machine.
try:
    transition(session, cfg, CERTIFIED, "skipping review")
except TransitionError as exc:
    print(f"refused (illegal transition): {exc}\n")

# Missing rationale: refused.
try:
    transition(session, cfg, "TO BE REVIEWED", "")
except TransitionError as exc:
    print(f"refused (no rationale): {exc}\n")

# The legal path forward.
for target, why in [
    ("TO BE REVIEWED", "feature set frozen, submitting for model risk review"),
    ("IN REVIEW", "reviewer assigned"),
]:
    state = transition(session, cfg, target, why)
    print(f"-> {state['LIFECYCLE_STATE']}")

# %%
# Four-eyes: the owning role cannot certify its own model.
try:
    state = transition(session, cfg, CERTIFIED, "self-approving", evidence_ref=str(path))
    print(f"certified: {state['LIFECYCLE_STATE']}")
except TransitionError as exc:
    print(f"refused (four-eyes): {exc}\n")
    print("To certify, act as a role that does not own the model (next cell).")
except EvidenceIncomplete as exc:
    print(f"refused (incomplete evidence): {exc}")

# %% [markdown]
# ## 7. Certify as an approver
#
# The approver role can read every governance table but write none of them: it
# records decisions only by calling `RECORD_TRANSITION`, so an approver can't
# erase evidence, add evidence, or change a state without a trail row.
#
# One deployment detail to plan for: Snowflake activates all of a user's roles by
# default, so a user who also holds a broader role such as SYSADMIN retains that
# role's privileges even when the governance role is primary. Running approval
# sessions with `USE SECONDARY ROLES NONE`, as the next cell does, keeps the
# restriction in force. Granting the governance role to approvers or service users
# who hold nothing else achieves the same thing.

# %%
APPROVER_ROLE = "COOKBOOK_MODEL_GOVERNANCE_APPROVER"

session.sql(f"USE ROLE {APPROVER_ROLE}").collect()
session.sql("USE SECONDARY ROLES NONE").collect()
print("acting as:", session.sql("SELECT CURRENT_ROLE() AS R").collect()[0]["R"])

try:
    state = transition(
        session,
        cfg,
        CERTIFIED,
        "Model risk review passed. Segment disparity in WEST documented and "
        "accepted, with ongoing monitoring.",
        evidence_ref=str(path),
    )
    print(f"state: {state['LIFECYCLE_STATE']}")
except (TransitionError, EvidenceIncomplete) as exc:
    print(f"refused: {exc}")

# %%
from ml_governance import approval_history, is_promotable

ok, reason = is_promotable(session, cfg)
print(f"promotable: {ok} - {reason}\n")
print("approval trail:")
for h in approval_history(session, cfg):
    frm = h["FROM_STATE"] or "(new)"
    print(f"  {h['RECORDED_AT']:%Y-%m-%d %H:%M}  {frm} -> {h['TO_STATE']}")
    print(f"    {h['ACTOR_USER']}/{h['ACTOR_ROLE']}: {h['RATIONALE'][:90]}")

# %% [markdown]
# ## 8. Fleet view and the CI gate
#
# `V_MODEL_GOVERNANCE_STATUS` is one row per model version with state and which
# evidence exists, which is the query a platform team actually wants.
#
# In a deployment pipeline, run `scripts/check_promotion.py` immediately before
# anything that points serving traffic at a model. It exits non-zero unless the
# version is certified with complete evidence:
#
# ```bash
# python ../scripts/check_promotion.py --connection <conn>; echo "exit=$?"
# ```

# %%
session.sql("USE SECONDARY ROLES ALL").collect()
session.sql(f"SELECT * FROM {cfg.governance.table('V_MODEL_GOVERNANCE_STATUS')}").show()

# %% [markdown]
# ## Cleanup
#
# From the recipe folder:
#
# ```bash
# python scripts/seed_demo_model.py --teardown   # optional: the demo schema only
# snow sql -f sql/99_teardown.sql                # as ACCOUNTADMIN: everything
# ```
#
# Teardown destroys the approval trail. Export an evidence pack first if the records
# still matter.
```

## `scripts/`

### `scripts/check_promotion.py`

Copy code

```
#!/usr/bin/env python
"""CI gate: block promotion of a model that is not certified.

Exits 0 if the configured model version may serve traffic, 1 if not. Intended to
run in a deployment workflow immediately before any step that points serving
traffic at a model, for example a Gateway target change or a create_service call.

    python scripts/check_promotion.py --config governance_config.yml

GitHub Actions:

    - name: Governance gate
      run: python scripts/check_promotion.py
      env:
        ML_GOVERNANCE_CONFIG: projects/credit_risk/governance_config.yml

Deliberately has no --force flag. Bypassing the gate should require editing the
workflow, which leaves a reviewable diff, rather than passing an argument that
leaves no trace.
"""

from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent.parent))

from ml_governance import (  # noqa: E402
    GovernanceConfig,
    approval_history,
    get_session,
    get_state,
    is_promotable,
    missing_evidence,
)
from ml_governance.common import use_governance_context  # noqa: E402
from ml_governance.config import default_config_path  # noqa: E402

def main() -> int:
    p = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    p.add_argument("--config", default=None)
    p.add_argument("--connection", default=None)
    p.add_argument("--json", action="store_true")
    args = p.parse_args()

    cfg = GovernanceConfig.from_file(args.config or default_config_path())
    session = get_session(args.connection)
    use_governance_context(session, cfg)

    ok, reason = is_promotable(session, cfg)
    state = get_state(session, cfg) or {}
    history = approval_history(session, cfg)
    last = history[-1] if history else None

    payload = {
        "model": cfg.model.fqn,
        "version": cfg.model.version,
        "risk_tier": cfg.risk_tier,
        "lifecycle_state": state.get("LIFECYCLE_STATE"),
        "promotable": ok,
        "reason": reason,
        "missing_evidence": missing_evidence(session, cfg),
        "last_decision": (
            {
                "at": str(last["RECORDED_AT"]),
                "by": f"{last['ACTOR_USER']}/{last['ACTOR_ROLE']}",
                "to_state": last["TO_STATE"],
                "rationale": last["RATIONALE"],
            }
            if last
            else None
        ),
    }

    if args.json:
        print(json.dumps(payload, indent=2, default=str))
    else:
        verdict = "PASS" if ok else "BLOCKED"
        print(f"governance gate: {verdict}")
        print(f"  {cfg.model.fqn} version {cfg.model.version} ({cfg.risk_tier} risk)")
        print(f"  state: {payload['lifecycle_state']}")
        print(f"  {reason}")
        if payload["missing_evidence"]:
            print(f"  missing: {', '.join(payload['missing_evidence'])}")
        if last:
            print(
                f"  last decision: {last['TO_STATE']} by "
                f"{last['ACTOR_USER']}/{last['ACTOR_ROLE']} at {last['RECORDED_AT']}"
            )

    return 0 if ok else 1

if __name__ == "__main__":
    sys.exit(main())
```

### `scripts/govern_model.py`

Copy code

```
#!/usr/bin/env python
"""Collect governance evidence for one model version, and optionally transition it.

    # collect everything and write an evidence pack
    python scripts/govern_model.py --config governance_config.yml

    # submit for review, then certify as a role that does not own the model
    python scripts/govern_model.py --transition "TO BE REVIEWED" --rationale "ready for MRM"
    python scripts/govern_model.py --role COOKBOOK_MODEL_GOVERNANCE_APPROVER \
        --transition CERTIFIED --rationale "MRM review 2026-09-04 passed"

    # regenerate the evidence pack only, without recollecting
    python scripts/govern_model.py --evidence-only
"""

from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path

# Allow running from the recipe folder without installing the package.
sys.path.insert(0, str(Path(__file__).resolve().parent.parent))

from ml_governance import (  # noqa: E402
    EvidenceIncomplete,
    GovernanceConfig,
    TransitionError,
    approval_history,
    collect_evidence,
    default_output_path,
    get_session,
    get_state,
    render_evidence_pack,
    transition,
)
from ml_governance.card import load_latest_card  # noqa: E402
from ml_governance.common import qualify, use_governance_context  # noqa: E402
from ml_governance.config import default_config_path  # noqa: E402

def build_parser() -> argparse.ArgumentParser:
    p = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    p.add_argument("--config", default=None, help="path to governance_config.yml")
    p.add_argument("--connection", default=None, help="Snowflake connection name")
    p.add_argument(
        "--role", default=None, help="act as this role instead of governance.role, with secondary roles off"
    )
    p.add_argument("--output", default=None, help="evidence pack output path")
    p.add_argument("--transition", default=None, help="target lifecycle state")
    p.add_argument("--rationale", default=None, help="why (required with --transition)")
    p.add_argument(
        "--evidence-only",
        action="store_true",
        help="re-render the pack from stored evidence without recollecting",
    )
    p.add_argument("--skip-explainability", action="store_true")
    p.add_argument("--skip-lineage", action="store_true")
    p.add_argument("--skip-fairness", action="store_true")
    p.add_argument(
        "--allow-incomplete-evidence",
        action="store_true",
        help="permit certification without the evidence the risk tier requires "
        "(recorded in the trail; use only to demo the failure path)",
    )
    p.add_argument("--json", action="store_true", help="emit machine-readable output")
    return p

def main() -> int:
    args = build_parser().parse_args()
    cfg_path = args.config or default_config_path()
    cfg = GovernanceConfig.from_file(cfg_path)
    session = get_session(args.connection)
    use_governance_context(session, cfg)
    if args.role:
        # Secondary roles off, so the decision is made with this role's
        # privileges alone and the trail records the role that held them.
        session.sql(f"USE ROLE {qualify(args.role)}").collect()
        session.sql("USE SECONDARY ROLES NONE").collect()

    result: dict = {}

    if args.evidence_only:
        # Render the persisted card, so the pack reflects evidence already
        # collected rather than a card rebuilt without the collectors.
        loaded = load_latest_card(session, cfg)
        if loaded is None:
            print(
                "error: no persisted card for this model version yet; "
                "run a collection pass first (drop --evidence-only)",
                file=sys.stderr,
            )
            return 2
        card, card_version = loaded
        html, path = render_evidence_pack(
            session, cfg, card, output_path=args.output or default_output_path(cfg)
        )
        result = {
            "evidence_path": str(path),
            "completeness": card.get("completeness"),
            "card_version": card_version,
        }
    else:
        result = collect_evidence(
            session,
            cfg,
            include_explainability=not args.skip_explainability,
            include_lineage=not args.skip_lineage,
            include_fairness=not args.skip_fairness,
            evidence_path=args.output,
        )

    if args.transition:
        if not args.rationale:
            print("error: --rationale is required with --transition", file=sys.stderr)
            return 2
        try:
            state = transition(
                session,
                cfg,
                args.transition,
                args.rationale,
                evidence_ref=result.get("evidence_path"),
                enforce_evidence=not args.allow_incomplete_evidence,
            )
            result["lifecycle_state"] = state["LIFECYCLE_STATE"]
            result["transitioned"] = True
        except (TransitionError, EvidenceIncomplete) as exc:
            result["transitioned"] = False
            result["transition_error"] = str(exc)
            if args.json:
                print(json.dumps(result, indent=2, default=str))
            else:
                print(f"\nTRANSITION REFUSED: {exc}", file=sys.stderr)
            return 1

    if args.json:
        print(json.dumps(result, indent=2, default=str))
        return 0

    _print_human(cfg, result, session)
    return 0

def _print_human(cfg, result: dict, session) -> None:
    state = get_state(session, cfg) or {}
    print(f"\n  Model        {cfg.model.fqn} version {cfg.model.version}")
    print(f"  Risk tier    {cfg.risk_tier}")
    print(f"  State        {state.get('LIFECYCLE_STATE', 'UNREGISTERED')}")
    if "card_version" in result:
        print(f"  Card         v{result['card_version']} ({result['completeness'] * 100:.0f}% complete)")
    if result.get("evidence_path"):
        print(f"  Evidence     {result['evidence_path']}")

    if result.get("missing_evidence"):
        print(f"\n  Missing evidence for {cfg.risk_tier} risk: {', '.join(result['missing_evidence'])}")
    if result.get("promotable") is not None:
        verdict = "PROMOTABLE" if result["promotable"] else "NOT PROMOTABLE"
        print(f"\n  {verdict}: {result.get('promotable_reason', '')}")

    gaps = result.get("gaps") or []
    if gaps:
        print(f"\n  {len(gaps)} gap(s):")
        for g in gaps:
            print(f"    [{g['section']}] {g['reason']}")

    history = approval_history(session, cfg)
    if history:
        print("\n  Approval trail:")
        for h in history:
            frm = h["FROM_STATE"] or "(new)"
            print(
                f"    {h['RECORDED_AT']}  {frm} -> {h['TO_STATE']}  "
                f"{h['ACTOR_USER']}/{h['ACTOR_ROLE']}: {h['RATIONALE']}"
            )
    print()

if __name__ == "__main__":
    sys.exit(main())
```

### `scripts/reset_demo.py`

Copy code

```
#!/usr/bin/env python
"""Put the account into a known state for a governance demo.

Idempotent: creates what is missing, resets what already exists. Safe to run
immediately before every demo.

    python scripts/reset_demo.py --connection <conn>

What it does, skipping any step already satisfied:

1. Checks the governance store exists. It does not create it — `sql/01_setup.sql`
   needs ACCOUNTADMIN.
2. Seeds the demo model, tables and experiment if the model version is missing.
3. Collects evidence if no model card exists for that version.
4. Walks the demo version's lifecycle state to `IN REVIEW`, so the certification
   step is available to demonstrate live.
5. Reseeds illustrative versions in other states, so the review queue has more
   than one entry.

The illustrative versions are governance records for models that are not in the
registry. They populate the queue and exercise the state machine; their detail
view is intentionally sparse. Use the real demo model to show evidence.

State changes in step 4 go through the state machine and append to the approval
trail rather than editing it, so a version reset across several demos accumulates
history. That is realistic, and it is what append-only means. `--reset-trail`
deletes that history first if a clean trail matters more for a given audience.

Other options:

    --target-state "TO BE REVIEWED"   stop earlier in the lifecycle
    --refresh-evidence                recollect evidence even if a card exists
    --clear                           remove the illustrative versions and stop
"""

from __future__ import annotations

import argparse
import sys
import uuid
from collections import deque
from datetime import datetime, timedelta, timezone
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
sys.path.insert(0, str(ROOT))
sys.path.insert(0, str(ROOT / "scripts"))

from snowflake.snowpark import Session  # noqa: E402

from ml_governance import collect_evidence, transition  # noqa: E402
from ml_governance.common import bind_ts, get_session, qualify, use_governance_context  # noqa: E402
from ml_governance.config import GovernanceConfig, default_config_path  # noqa: E402
from ml_governance.state import LEGAL_TRANSITIONS, get_state, register  # noqa: E402

DEFAULT_TARGET_STATE = "IN REVIEW"

# Illustrative versions: (model name, version, state, risk tier, use case, owner role)
PLACEHOLDERS = [
    (
        "FRAUD_SCORING_MODEL",
        "V4",
        "TO BE REVIEWED",
        "HIGH",
        "Real-time card-not-present fraud scoring",
        "COOKBOOK_MODEL_GOVERNANCE_ADMIN",
    ),
    (
        "CHURN_PROPENSITY_MODEL",
        "V2",
        "IN REVIEW",
        "MEDIUM",
        "Rank accounts by 90-day churn likelihood for retention outreach",
        "COOKBOOK_MODEL_GOVERNANCE_ADMIN",
    ),
    (
        "MARKETING_UPLIFT_MODEL",
        "V7",
        "DRAFT",
        "LOW",
        "Estimate incremental response to a campaign offer",
        "COOKBOOK_MODEL_GOVERNANCE_ADMIN",
    ),
    (
        "COLLECTIONS_PRIORITY_MODEL",
        "V1",
        "REJECTED",
        "HIGH",
        "Prioritise delinquent accounts for collections outreach",
        "COOKBOOK_MODEL_GOVERNANCE_ADMIN",
    ),
]

# Trails that read like real review history rather than filler.
TRAIL = {
    "TO BE REVIEWED": [
        (None, "DRAFT", "Initial registration"),
        ("DRAFT", "TO BE REVIEWED", "Feature set frozen, submitting for model risk review"),
    ],
    "IN REVIEW": [
        (None, "DRAFT", "Initial registration"),
        ("DRAFT", "TO BE REVIEWED", "Retrained on Q3 data, submitting for review"),
        ("TO BE REVIEWED", "IN REVIEW", "Reviewer assigned from model risk function"),
    ],
    "DRAFT": [(None, "DRAFT", "Initial registration")],
    "REJECTED": [
        (None, "DRAFT", "Initial registration"),
        ("DRAFT", "TO BE REVIEWED", "Submitting for review ahead of pilot"),
        ("TO BE REVIEWED", "IN REVIEW", "Reviewer assigned"),
        (
            "IN REVIEW",
            "REJECTED",
            "Segment performance not evidenced and no explainability available. Rework and resubmit.",
        ),
    ],
}

def _step(n: int, total: int, message: str) -> None:
    print(f"[{n}/{total}] {message}")

def _fqn(cfg: GovernanceConfig, name: str) -> str:
    return f"{cfg.model.database}.{cfg.model.schema}.{name}"

# ─── Step 1: governance store ───────────────────────────────────────────────────

def check_store(session: Session, cfg: GovernanceConfig) -> None:
    db, schema = cfg.governance.database, cfg.governance.schema
    rows = session.sql(
        f"SELECT COUNT(*) AS N FROM {qualify(db)}.INFORMATION_SCHEMA.SCHEMATA WHERE SCHEMA_NAME = ?",
        params=[schema],
    ).collect()
    if not rows or int(rows[0]["N"]) == 0:
        raise SystemExit(
            f"governance store {db}.{schema} not found. Create it as ACCOUNTADMIN:\n\n"
            "  snow sql -f sql/01_setup.sql"
        )
    print(f"      store {db}.{schema} present")

# ─── Step 2: demo model ─────────────────────────────────────────────────────────

def _model_version_exists(session: Session, cfg: GovernanceConfig) -> bool:
    try:
        rows = session.sql(f"SHOW VERSIONS IN MODEL {qualify(cfg.model.fqn)}").collect()
    except Exception:  # noqa: BLE001 - the model itself does not exist
        return False
    wanted = cfg.model.version.upper()
    return any(str(r.as_dict().get("name", "")).upper() == wanted for r in rows)

def _scored_table_exists(session: Session, cfg: GovernanceConfig) -> bool:
    if not cfg.scored_data:
        return True
    try:
        session.sql(f"SELECT 1 FROM {qualify(cfg.scored_data.table)} LIMIT 1").collect()
        return True
    except Exception:  # noqa: BLE001
        return False

def ensure_demo_model(session: Session, cfg: GovernanceConfig, connection: str | None) -> bool:
    """Seed the demo model if it is missing. Returns True if anything was seeded."""
    has_model = _model_version_exists(session, cfg)
    has_scored = _scored_table_exists(session, cfg)
    if has_model and has_scored:
        print(f"      {cfg.model.fqn} {cfg.model.version} already present")
        return False

    if cfg.model.database != "COOKBOOK_MODEL_GOVERNANCE":
        raise SystemExit(
            f"{cfg.model.fqn} {cfg.model.version} was not found, and the config points at "
            "a model outside the bundled demo database. Nothing is seeded for a model this "
            "script did not create. Register the version, then rerun."
        )

    reason = "model version missing" if not has_model else "scored table missing"
    print(f"      {reason}; seeding the demo model (a minute or two)")
    try:
        import seed_demo_model
    except ImportError as exc:  # noqa: BLE001
        raise SystemExit(f"could not import seed_demo_model.py: {exc}") from exc
    try:
        seed_demo_model.seed(connection)
    except ModuleNotFoundError as exc:
        raise SystemExit(
            f'seeding needs the demo extras ({exc.name}). Install them with:\n  pip install -e ".[demo]"'
        ) from exc
    return True

# ─── Step 3: evidence ───────────────────────────────────────────────────────────

def ensure_evidence(session: Session, cfg: GovernanceConfig, refresh: bool) -> None:
    cards = session.sql(
        f"SELECT COUNT(*) AS N FROM {qualify(cfg.governance.table('MODEL_CARDS'))} "
        "WHERE MODEL_FQN = ? AND MODEL_VERSION = ?",
        params=[cfg.model.fqn, cfg.model.version],
    ).collect()
    have_card = int(cards[0]["N"]) > 0 if cards else False

    if have_card and not refresh:
        print("      evidence already collected (--refresh-evidence to recollect)")
        return
    print("      collecting evidence (SHAP and lineage take a minute)")
    result = collect_evidence(session, cfg)
    pct = int(round(result.get("completeness", 0) * 100))
    print(f"      card v{result.get('card_version')} at {pct}% completeness")

# ─── Step 4: lifecycle state ────────────────────────────────────────────────────

def _path_to(from_state: str, to_state: str) -> list[str] | None:
    """Shortest legal route between two states, so the reset never forces a jump."""
    if from_state == to_state:
        return []
    seen = {from_state}
    queue: deque[tuple[str, list[str]]] = deque([(from_state, [])])
    while queue:
        state, route = queue.popleft()
        for nxt in LEGAL_TRANSITIONS.get(state, ()):
            if nxt in seen:
                continue
            if nxt == to_state:
                return [*route, nxt]
            seen.add(nxt)
            queue.append((nxt, [*route, nxt]))
    return None

def reset_state(session: Session, cfg: GovernanceConfig, target: str, reset_trail: bool) -> None:
    current = get_state(session, cfg)
    if current is None:
        register(session, cfg)
        current = get_state(session, cfg)
    state = str(current["LIFECYCLE_STATE"])

    if reset_trail:
        approvals = qualify(cfg.governance.table("MODEL_APPROVALS"))
        session.sql(
            f"DELETE FROM {approvals} WHERE MODEL_FQN = ? AND MODEL_VERSION = ?",
            params=[cfg.model.fqn, cfg.model.version],
        ).collect()
        print("      deleted the existing approval trail (--reset-trail)")

    if state == target:
        print(f"      already at {target}")
        return

    route = _path_to(state, target)
    if route is None:
        raise SystemExit(
            f"no legal route from {state} to {target}. {state} is terminal, so this "
            "version cannot be reused for a demo; seed a new version instead."
        )

    for nxt in route:
        # enforce_evidence is left on: if someone resets straight to CERTIFIED, the
        # risk tier's evidence requirement should still apply.
        transition(session, cfg, nxt, "Reset for governance demo")
        print(f"      {state} -> {nxt}")
        state = nxt

# ─── Step 5: illustrative versions ──────────────────────────────────────────────

def seed_placeholders(session: Session, cfg: GovernanceConfig) -> None:
    inventory = qualify(cfg.governance.table("MODEL_INVENTORY"))
    approvals = qualify(cfg.governance.table("MODEL_APPROVALS"))
    actor = session.sql("SELECT CURRENT_USER() AS U").collect()[0]["U"]
    now = datetime.now(timezone.utc)

    for name, version, state, tier, use_case, owner in PLACEHOLDERS:
        fqn = _fqn(cfg, name)
        for target in (inventory, approvals):
            session.sql(
                f"DELETE FROM {target} WHERE MODEL_FQN = ? AND MODEL_VERSION = ?",
                params=[fqn, version],
            ).collect()

        session.sql(
            f"""
            INSERT INTO {inventory}
                (MODEL_FQN, MODEL_VERSION, LIFECYCLE_STATE, RISK_TIER, USE_CASE,
                 MODEL_OWNER, BUSINESS_OWNER, FIRST_REGISTERED_AT, STATE_UPDATED_AT,
                 STATE_UPDATED_BY)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            """,
            params=[
                fqn,
                version,
                state,
                tier,
                use_case,
                owner,
                "model-risk@example.com",
                bind_ts(now - timedelta(days=9)),
                bind_ts(now - timedelta(days=2)),
                actor,
            ],
        ).collect()

        for i, (frm, to, why) in enumerate(TRAIL[state]):
            recorded = now - timedelta(days=9 - i * 2)
            role = owner if to in ("DRAFT", "TO BE REVIEWED") else "COOKBOOK_MODEL_GOVERNANCE_APPROVER"
            session.sql(
                f"""
                INSERT INTO {approvals}
                    (APPROVAL_ID, MODEL_FQN, MODEL_VERSION, FROM_STATE, TO_STATE,
                     ACTOR_USER, ACTOR_ROLE, RATIONALE, RECORDED_AT)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
                """,
                params=[
                    "APR_" + uuid.uuid4().hex[:12],
                    fqn,
                    version,
                    frm,
                    to,
                    actor,
                    role,
                    why,
                    bind_ts(recorded),
                ],
            ).collect()
        print(f"      {name} {version} at {state}")

def clear_placeholders(session: Session, cfg: GovernanceConfig) -> None:
    for table in ("MODEL_INVENTORY", "MODEL_APPROVALS"):
        target = qualify(cfg.governance.table(table))
        for name, version, *_ in PLACEHOLDERS:
            session.sql(
                f"DELETE FROM {target} WHERE MODEL_FQN = ? AND MODEL_VERSION = ?",
                params=[_fqn(cfg, name), version],
            ).collect()
    print(f"removed {len(PLACEHOLDERS)} illustrative versions")

# ─── Entry point ────────────────────────────────────────────────────────────────

def run(args: argparse.Namespace) -> None:
    cfg = GovernanceConfig.from_file(args.config or default_config_path())
    session = get_session(args.connection)
    use_governance_context(session, cfg)

    if args.clear:
        clear_placeholders(session, cfg)
        return

    total = 5
    _step(1, total, "governance store")
    check_store(session, cfg)

    _step(2, total, "demo model")
    seeded = ensure_demo_model(session, cfg, args.connection)

    _step(3, total, "evidence")
    # A reseeded model invalidates any card collected against the previous one, so
    # recollect whether or not --refresh-evidence was passed.
    ensure_evidence(session, cfg, args.refresh_evidence or seeded)

    _step(4, total, f"lifecycle state -> {args.target_state}")
    reset_state(session, cfg, args.target_state, args.reset_trail)

    _step(5, total, "illustrative versions for the review queue")
    seed_placeholders(session, cfg)

    print(
        f"\nready. {cfg.model.fqn.split('.')[-1]} {cfg.model.version} is at "
        f"{args.target_state} with evidence collected.\n\n"
        "Open the console:\n"
        f"  SNOWFLAKE_DEFAULT_CONNECTION_NAME={args.connection or '<conn>'} "
        "streamlit run app/streamlit_app.py\n\n"
        "Demo path: certify as the owning role (refused by four-eyes), switch the acting "
        "role, then certify again."
    )

def main() -> int:
    p = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    p.add_argument("--connection", default=None)
    p.add_argument("--config", default=None)
    p.add_argument(
        "--target-state",
        default=DEFAULT_TARGET_STATE,
        help=f"lifecycle state to leave the demo version in (default: {DEFAULT_TARGET_STATE})",
    )
    p.add_argument(
        "--refresh-evidence",
        action="store_true",
        help="recollect evidence even if a card already exists",
    )
    p.add_argument(
        "--reset-trail",
        action="store_true",
        help="delete the demo version's approval history first, for a clean trail",
    )
    p.add_argument(
        "--clear",
        action="store_true",
        help="remove the illustrative versions and exit",
    )
    args = p.parse_args()
    run(args)
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

### `scripts/seed_demo_model.py`

Copy code

```
#!/usr/bin/env python
"""Seed a throwaway model so the governance flow can be verified end to end.

This exists only to make the artifact testable and demoable without a customer
model. It is not part of the governance layer.

Deliberately exercises the fragile paths found while building this:

* logs with a SNOWPARK DataFrame as sample_input_data, because upstream lineage is
  not captured otherwise;
* passes options={"enable_explainability": True} explicitly, because the flag is
  not reliably on by default;
* creates a source table and an intermediate view, so there is a real multi-hop
  upstream chain to snapshot;
* writes a scored table with segment columns and a deliberately injected
  performance disparity, so the fairness output is non-trivial;
* logs an ML Experiments run so the card has training provenance to read.

    python scripts/seed_demo_model.py --connection <conn>
    python scripts/seed_demo_model.py --connection <conn> --teardown
"""

from __future__ import annotations

import argparse
import sys
from pathlib import Path

import numpy as np
import pandas as pd

sys.path.insert(0, str(Path(__file__).resolve().parent.parent))

from ml_governance.common import get_session, use_governance_context  # noqa: E402
from ml_governance.config import GovernanceConfig, default_config_path  # noqa: E402

DEMO_DB = "COOKBOOK_MODEL_GOVERNANCE"
DEMO_SCHEMA = "DEMO"
MODEL_NAME = "CREDIT_DEFAULT_MODEL"
MODEL_VERSION = "V1"
# Records approvals. It must see the model to evaluate the four-eyes rule.
APPROVER_ROLE = "COOKBOOK_MODEL_GOVERNANCE_APPROVER"
EXPERIMENT = "CREDIT_DEFAULT_EXPERIMENT"
N_ROWS = 4000
RANDOM_SEED = 7

def synth(n: int = N_ROWS) -> pd.DataFrame:
    """Synthetic consumer lending data with a planted segment disparity.

    REGION 'WEST' gets extra noise added to the outcome logit, so the relationship
    between features and default is genuinely weaker there and the model
    discriminates worse for that group.

    Worth knowing what this actually produces, because it is the whole argument
    for slicing more than one metric: WEST's ACCURACY comes out roughly in line
    with everyone else (defaults are rare, so predicting "no default" scores well
    everywhere), while its PRECISION and TRUE_POSITIVE_RATE collapse to around
    0.25-0.30x of the reference region. A fairness review that looked only at
    accuracy would conclude this model treats all regions equally. It does not.

    The model itself is deliberately unremarkable: recall is low across the board
    because of class imbalance at a 0.5 threshold. The point is the governance
    evidence, not the model.
    """
    rng = np.random.default_rng(RANDOM_SEED)
    region = rng.choice(["NORTH", "SOUTH", "EAST", "WEST"], size=n, p=[0.35, 0.3, 0.2, 0.15])
    age = rng.integers(21, 78, size=n)

    df = pd.DataFrame(
        {
            "LOAN_ID": [f"L{i:07d}" for i in range(n)],
            "CREDIT_SCORE": rng.normal(680, 70, n).clip(300, 850).round(0),
            "DEBT_TO_INCOME": rng.beta(2, 5, n).round(4) * 100,
            "LOAN_AMOUNT": rng.lognormal(9.9, 0.5, n).round(2),
            "MONTHS_EMPLOYED": rng.integers(0, 300, n),
            "PRIOR_DELINQUENCIES": rng.poisson(0.4, n),
            "AGE": age,
            "REGION": region,
        }
    )
    df["AGE_BAND"] = pd.cut(
        df["AGE"], bins=[20, 30, 45, 60, 100], labels=["21-30", "31-45", "46-60", "60+"]
    ).astype(str)

    # True signal, plus extra noise for WEST so a real disparity exists.
    logit = (
        -3.2
        + (700 - df["CREDIT_SCORE"]) * 0.011
        + df["DEBT_TO_INCOME"] * 0.035
        + df["PRIOR_DELINQUENCIES"] * 0.55
        - df["MONTHS_EMPLOYED"] * 0.004
    )
    noise = rng.normal(0, 0.4, n) + np.where(df["REGION"] == "WEST", rng.normal(0, 1.6, n), 0)
    prob = 1 / (1 + np.exp(-(logit + noise)))
    df["ACTUAL_DEFAULT"] = (rng.random(n) < prob).astype(int)
    return df

FEATURES = [
    "CREDIT_SCORE",
    "DEBT_TO_INCOME",
    "LOAN_AMOUNT",
    "MONTHS_EMPLOYED",
    "PRIOR_DELINQUENCIES",
]

def seed(connection: str | None) -> None:
    import xgboost as xgb
    from sklearn.metrics import accuracy_score, roc_auc_score
    from sklearn.model_selection import train_test_split
    from snowflake.ml.experiment import ExperimentTracking
    from snowflake.ml.registry import Registry

    session = get_session(connection)
    # The database and schema come from sql/01_setup.sql; the configured role
    # owns them, so the model it logs is owned by that role.
    use_governance_context(session, GovernanceConfig.from_file(default_config_path()))
    session.sql(f"CREATE SCHEMA IF NOT EXISTS {DEMO_DB}.{DEMO_SCHEMA}").collect()
    session.use_database(DEMO_DB)
    session.use_schema(DEMO_SCHEMA)

    df = synth()

    # Raw table -> curated view. Gives lineage a multi-hop chain to walk.
    session.create_dataframe(df).write.mode("overwrite").save_as_table(
        f"{DEMO_DB}.{DEMO_SCHEMA}.RAW_LOAN_APPLICATIONS"
    )
    session.sql(
        f"""
        CREATE OR REPLACE VIEW {DEMO_DB}.{DEMO_SCHEMA}.CURATED_LOAN_FEATURES AS
        SELECT LOAN_ID, {", ".join(FEATURES)}, AGE, AGE_BAND, REGION, ACTUAL_DEFAULT
        FROM {DEMO_DB}.{DEMO_SCHEMA}.RAW_LOAN_APPLICATIONS
        WHERE CREDIT_SCORE IS NOT NULL
        """
    ).collect()
    print(f"seeded RAW_LOAN_APPLICATIONS ({len(df)} rows) and CURATED_LOAN_FEATURES")

    curated = session.table(f"{DEMO_DB}.{DEMO_SCHEMA}.CURATED_LOAN_FEATURES")
    pdf = curated.to_pandas()

    X_train, X_test, y_train, y_test = train_test_split(
        pdf[FEATURES], pdf["ACTUAL_DEFAULT"], test_size=0.3, random_state=RANDOM_SEED
    )
    params = {"n_estimators": 120, "max_depth": 4, "learning_rate": 0.1, "subsample": 0.9}
    model = xgb.XGBClassifier(**params, eval_metric="logloss").fit(X_train, y_train)

    proba = model.predict_proba(X_test)[:, 1]
    preds = model.predict(X_test)
    metrics = {
        "accuracy": float(accuracy_score(y_test, preds)),
        "roc_auc": float(roc_auc_score(y_test, proba)),
    }
    print(f"trained: {metrics}")

    # ML Experiments run, so the card has training provenance.
    try:
        exp = ExperimentTracking(session, database_name=DEMO_DB, schema_name=DEMO_SCHEMA)
        exp.set_experiment(EXPERIMENT)
        with exp.start_run("BASELINE_XGB"):
            exp.log_params(params)
            # log_metrics rejects bools, and isinstance(True, int) is True in
            # Python, so a naive numeric filter would leak them through.
            exp.log_metrics(
                {k: v for k, v in metrics.items() if isinstance(v, (int, float)) and not isinstance(v, bool)}
            )
        print(f"logged experiment run to {EXPERIMENT}")
    except Exception as exc:  # noqa: BLE001
        print(f"warning: experiment logging failed ({exc}); card will show a gap")

    # Scored table for fairness and local SHAP.
    scored = pdf.loc[X_test.index, ["LOAN_ID", *FEATURES, "AGE_BAND", "REGION", "ACTUAL_DEFAULT"]].copy()
    scored["PREDICTION"] = preds.astype(int)
    scored["DEFAULT_PROBA"] = proba.round(6)
    session.create_dataframe(scored).write.mode("overwrite").save_as_table(
        f"{DEMO_DB}.{DEMO_SCHEMA}.CREDIT_SCORED"
    )
    print(f"wrote CREDIT_SCORED ({len(scored)} rows)")

    reg = Registry(session, database_name=DEMO_DB, schema_name=DEMO_SCHEMA)

    # Drop the whole model, not just the version: delete_version refuses to remove
    # a version that is the model's default, so re-running the seed would fail.
    try:
        session.sql(f"DROP MODEL IF EXISTS {DEMO_DB}.{DEMO_SCHEMA}.{MODEL_NAME}").collect()
        print(f"dropped {MODEL_NAME} if it existed")
    except Exception as exc:  # noqa: BLE001 - normal on first run
        print(f"note: could not drop pre-existing model ({exc})")

    # Snowpark DF (not pandas) so upstream lineage is captured, and the
    # explainability flag set explicitly so an EXPLAIN function exists.
    mv = reg.log_model(
        model,
        model_name=MODEL_NAME,
        version_name=MODEL_VERSION,
        sample_input_data=curated.select(*FEATURES).limit(200),
        comment="Demo consumer lending default model, seeded for governance testing",
        metrics=metrics,
        options={"enable_explainability": True},
    )
    print(f"logged {mv.fully_qualified_model_name} {MODEL_VERSION}")
    # Granted here rather than in setup because dropping and recreating the
    # schema (--teardown, then a reseed) would discard a future grant.
    for grant in (
        f"GRANT USAGE ON SCHEMA {DEMO_DB}.{DEMO_SCHEMA} TO ROLE {APPROVER_ROLE}",
        f"GRANT USAGE ON MODEL {DEMO_DB}.{DEMO_SCHEMA}.{MODEL_NAME} TO ROLE {APPROVER_ROLE}",
    ):
        session.sql(grant).collect()
    print(f"  functions: {[f['name'] for f in mv.show_functions()]}")
    print(f"  upstream lineage nodes: {len(mv.lineage(direction='upstream'))}")
    print("\nseed complete. Now run:\n  python scripts/govern_model.py --connection <conn>")

def teardown(connection: str | None) -> None:
    session = get_session(connection)
    use_governance_context(session, GovernanceConfig.from_file(default_config_path()))
    # Only the demo schema: the database also holds the governance store, which
    # sql/99_teardown.sql removes. A reseed recreates the schema.
    session.sql(f"DROP SCHEMA IF EXISTS {DEMO_DB}.{DEMO_SCHEMA}").collect()
    print(f"dropped {DEMO_DB}.{DEMO_SCHEMA}")

def main() -> int:
    p = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    p.add_argument("--connection", default=None)
    p.add_argument("--teardown", action="store_true", help="drop the demo schema")
    args = p.parse_args()
    if args.teardown:
        teardown(args.connection)
    else:
        seed(args.connection)
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

## `sql/`

### `sql/01_setup.sql`

Copy code

```
-- =============================================================================
-- 01_setup.sql
-- Model governance: roles, warehouse, database, the governance store (tags,
-- seven tables, the RECORD_TRANSITION procedure, status view), and the schema
-- the demo model is logged into.
--
-- The first block runs as ACCOUNTADMIN and only creates or grants to this
-- recipe's own COOKBOOK_ objects:
--   COOKBOOK_MODEL_GOVERNANCE_ADMIN     owns the database, the governance
--     store, the demo model, and the RECORD_TRANSITION procedure. It is the
--     "model owner" that the four-eyes rule refuses to let certify its own model.
--   COOKBOOK_MODEL_GOVERNANCE_APPROVER  reads evidence and records decisions
--     only by calling RECORD_TRANSITION. It has no INSERT, UPDATE, DELETE, or
--     TRUNCATE on any governance table, so it can't change a state, write a
--     trail row, or add evidence any other way.
-- Both roles are granted to the user running this script.
--
-- No account-level privileges or parameters are changed. The procedure runs
-- with its owner's rights, so it can write the tables and tag the model the
-- admin role owns without granting the approver those privileges.
--
-- Idempotent. Tables use CREATE TABLE IF NOT EXISTS, never CREATE OR REPLACE,
-- because the approval trail is an audit record: rerunning this script never
-- drops evidence. Only 99_teardown.sql removes data.
-- =============================================================================

SET cookbook_db       = 'COOKBOOK_MODEL_GOVERNANCE';
SET cookbook_wh       = 'COOKBOOK_MODEL_GOVERNANCE_WH';
SET cookbook_role     = 'COOKBOOK_MODEL_GOVERNANCE_ADMIN';
SET cookbook_approver = 'COOKBOOK_MODEL_GOVERNANCE_APPROVER';
SET gov_schema        = 'COOKBOOK_MODEL_GOVERNANCE.GOVERNANCE';
SET me                = '"' || CURRENT_USER() || '"';

USE ROLE ACCOUNTADMIN;

CREATE ROLE IF NOT EXISTS IDENTIFIER($cookbook_role)
  COMMENT = 'Cookbook model-governance: owns the governance store and the demo model.';
CREATE ROLE IF NOT EXISTS IDENTIFIER($cookbook_approver)
  COMMENT = 'Cookbook model-governance: records approvals and reads governance evidence.';
-- Granting the roles to SYSADMIN lets ACCOUNTADMIN, which inherits SYSADMIN,
-- drop what they own in 99_teardown.sql without relying on secondary roles.
-- The approver is NOT granted to the admin role: if it were, the model owner
-- would inherit the approver's privileges.
GRANT ROLE IDENTIFIER($cookbook_role) TO ROLE SYSADMIN;
GRANT ROLE IDENTIFIER($cookbook_approver) TO ROLE SYSADMIN;
GRANT ROLE IDENTIFIER($cookbook_role) TO USER IDENTIFIER($me);
GRANT ROLE IDENTIFIER($cookbook_approver) TO USER IDENTIFIER($me);

-- Evidence collection is light SQL. SHAP and scoring run as model functions on
-- this warehouse too; XSMALL is enough for the demo model's 500-row sample.
CREATE WAREHOUSE IF NOT EXISTS IDENTIFIER($cookbook_wh)
  WAREHOUSE_SIZE = XSMALL AUTO_SUSPEND = 60 AUTO_RESUME = TRUE INITIALLY_SUSPENDED = TRUE
  COMMENT = 'Cookbook model-governance';
GRANT USAGE ON WAREHOUSE IDENTIFIER($cookbook_wh) TO ROLE IDENTIFIER($cookbook_role);
GRANT USAGE ON WAREHOUSE IDENTIFIER($cookbook_wh) TO ROLE IDENTIFIER($cookbook_approver);

CREATE DATABASE IF NOT EXISTS IDENTIFIER($cookbook_db)
  COMMENT = 'Cookbook model-governance';
GRANT OWNERSHIP ON DATABASE IDENTIFIER($cookbook_db) TO ROLE IDENTIFIER($cookbook_role) COPY CURRENT GRANTS;

-- ---------------------------------------------------------------------------
-- From here on, run as the recipe admin role.
-- ---------------------------------------------------------------------------
USE ROLE IDENTIFIER($cookbook_role);
USE WAREHOUSE IDENTIFIER($cookbook_wh);
USE DATABASE IDENTIFIER($cookbook_db);

CREATE SCHEMA IF NOT EXISTS GOVERNANCE
  COMMENT = 'Governance evidence tables. Append-mostly; MODEL_APPROVALS is append-only.';
CREATE SCHEMA IF NOT EXISTS DEMO
  COMMENT = 'Demo model, its source table and view, scored table, and experiment.';

GRANT USAGE ON DATABASE IDENTIFIER($cookbook_db) TO ROLE IDENTIFIER($cookbook_approver);
GRANT USAGE ON SCHEMA IDENTIFIER($gov_schema) TO ROLE IDENTIFIER($cookbook_approver);
-- The approver's four-eyes pre-check reads the model's owner, so it must be
-- able to see the model. scripts/seed_demo_model.py grants USAGE on the DEMO
-- schema and the demo model when it logs it. For your own model, grant USAGE
-- on its schema and the model to this role.

USE SCHEMA GOVERNANCE;

-- ─── Lifecycle state tag ──────────────────────────────────────────────────────
-- Values match SNOWFLAKE.TAGS.CERTIFICATION_STATUS exactly (note SPACES, not
-- underscores, in the multi-word values), so governance state reads the same
-- as certification elsewhere in Horizon. ALLOWED_VALUES is enforced by
-- Snowflake, which is the cheapest guard against a typo'd state.
CREATE TAG IF NOT EXISTS MODEL_LIFECYCLE_STATE
  ALLOWED_VALUES 'DRAFT', 'TO BE REVIEWED', 'IN REVIEW', 'CERTIFIED', 'REJECTED', 'DEPRECATED'
  COMMENT = 'Governance lifecycle state of a model. Mirrors MODEL_INVENTORY for the default version.';

-- Risk tier drives which evidence is mandatory before promotion.
CREATE TAG IF NOT EXISTS MODEL_RISK_TIER
  ALLOWED_VALUES 'HIGH', 'MEDIUM', 'LOW'
  COMMENT = 'Governance risk tier. HIGH requires card + explainability + lineage + fairness to promote.';

-- ─── 1 of 7. Inventory: current state, one row per model version ─────────────
-- Tags apply to a MODEL object, and governance is per-version, so per-version
-- state lives here as the source of truth and is mirrored onto the model as a
-- tag that reflects the default version. Keep that direction.
CREATE TABLE IF NOT EXISTS MODEL_INVENTORY (
    MODEL_FQN            VARCHAR        NOT NULL,
    MODEL_VERSION        VARCHAR        NOT NULL,
    LIFECYCLE_STATE      VARCHAR        NOT NULL,
    RISK_TIER            VARCHAR,
    USE_CASE             VARCHAR,
    MODEL_OWNER          VARCHAR,        -- Snowflake role that owns the model object
    BUSINESS_OWNER       VARCHAR,        -- accountable human, from config
    INTENDED_USE         VARCHAR,
    OUT_OF_SCOPE_USE     VARCHAR,
    FIRST_REGISTERED_AT  TIMESTAMP_LTZ,
    STATE_UPDATED_AT     TIMESTAMP_LTZ   NOT NULL,
    STATE_UPDATED_BY     VARCHAR         NOT NULL,
    PRIMARY KEY (MODEL_FQN, MODEL_VERSION)
)
COMMENT = 'Source of truth for per-version governance state. Model-object tags mirror the default version only.';

-- ─── 2. Approvals: append-only audit trail ────────────────────────────────────
CREATE TABLE IF NOT EXISTS MODEL_APPROVALS (
    APPROVAL_ID       VARCHAR        NOT NULL,
    MODEL_FQN         VARCHAR        NOT NULL,
    MODEL_VERSION     VARCHAR        NOT NULL,
    FROM_STATE        VARCHAR,
    TO_STATE          VARCHAR        NOT NULL,
    ACTOR_USER        VARCHAR        NOT NULL,
    ACTOR_ROLE        VARCHAR        NOT NULL,
    RATIONALE         VARCHAR        NOT NULL,
    EVIDENCE_REF      VARCHAR,        -- card version / evidence pack this decision was made against
    RECORDED_AT       TIMESTAMP_LTZ  NOT NULL
)
COMMENT = 'APPEND-ONLY. Never UPDATE or DELETE: a reversal is a new row, not an edit.';

-- ─── 3. Model cards ───────────────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS MODEL_CARDS (
    MODEL_FQN         VARCHAR        NOT NULL,
    MODEL_VERSION     VARCHAR        NOT NULL,
    CARD_VERSION      NUMBER         NOT NULL,   -- monotonic per (model, version)
    CARD              VARIANT        NOT NULL,   -- full structured card, queryable
    CARD_HTML         VARCHAR,                   -- rendered for humans
    COMPLETENESS      FLOAT,                     -- 0-1, fraction of expected sections present
    GAPS              VARIANT,                   -- explicit list of what could not be collected
    GENERATED_AT      TIMESTAMP_LTZ  NOT NULL,
    GENERATED_BY      VARCHAR        NOT NULL
)
COMMENT = 'Versioned model cards. CARD is VARIANT so cards stay queryable across the fleet.';

-- ─── 4. Explainability ────────────────────────────────────────────────────────
-- Split global/local: global is small and always worth keeping, local can be
-- large and is sampled.
CREATE TABLE IF NOT EXISTS MODEL_EXPLANATIONS_GLOBAL (
    MODEL_FQN         VARCHAR        NOT NULL,
    MODEL_VERSION     VARCHAR        NOT NULL,
    CLASS_LABEL       VARCHAR,                   -- NULL for binary/regression, class index for multiclass
    FEATURE_NAME      VARCHAR        NOT NULL,
    MEAN_ABS_SHAP     FLOAT          NOT NULL,
    MEAN_SHAP         FLOAT,
    IMPORTANCE_RANK   NUMBER         NOT NULL,
    SAMPLE_ROWS       NUMBER         NOT NULL,   -- how many rows this was computed over
    COMPUTED_AT       TIMESTAMP_LTZ  NOT NULL
)
COMMENT = 'Global feature attribution. CLASS_LABEL is populated for multiclass models, whose explain output is per-class.';

CREATE TABLE IF NOT EXISTS MODEL_EXPLANATIONS_LOCAL (
    MODEL_FQN         VARCHAR        NOT NULL,
    MODEL_VERSION     VARCHAR        NOT NULL,
    ROW_KEY           VARCHAR,                   -- identifier from the scored table, if available
    CLASS_LABEL       VARCHAR,
    FEATURE_NAME      VARCHAR        NOT NULL,
    SHAP_VALUE        FLOAT          NOT NULL,
    FEATURE_VALUE     VARCHAR,
    COMPUTED_AT       TIMESTAMP_LTZ  NOT NULL
)
COMMENT = 'Per-prediction attributions (sampled). Supports per-prediction "why this score" questions.';

-- ─── 5. Lineage snapshot ──────────────────────────────────────────────────────
-- Live lineage tells you what is true now. An auditor needs what was true at
-- approval time, hence a snapshot.
CREATE TABLE IF NOT EXISTS MODEL_LINEAGE_SNAPSHOT (
    MODEL_FQN         VARCHAR        NOT NULL,
    MODEL_VERSION     VARCHAR        NOT NULL,
    SNAPSHOT_ID       VARCHAR        NOT NULL,
    DIRECTION         VARCHAR        NOT NULL,   -- UPSTREAM | DOWNSTREAM
    DISTANCE          NUMBER         NOT NULL,
    SOURCE_NAME       VARCHAR,
    SOURCE_DOMAIN     VARCHAR,
    TARGET_NAME       VARCHAR,
    TARGET_DOMAIN     VARCHAR,
    OBJECT_STATUS     VARCHAR,
    DISCOVERED_VIA    VARCHAR        NOT NULL,   -- MODEL_VERSION_API | GET_LINEAGE
    CAPTURED_AT       TIMESTAMP_LTZ  NOT NULL
)
COMMENT = 'Point-in-time provenance. DISCOVERED_VIA records which API found the edge: the Python model API supplies the model-to-source hop, GET_LINEAGE walks the table and view hops beyond it.';

-- ─── 6. Fairness / segment performance ────────────────────────────────────────
-- Measures outcome disparity across segments you nominate. It does not certify
-- legal compliance, and which attributes are protected is your decision.
CREATE TABLE IF NOT EXISTS MODEL_FAIRNESS_METRICS (
    MODEL_FQN            VARCHAR        NOT NULL,
    MODEL_VERSION        VARCHAR        NOT NULL,
    EVALUATION_ID        VARCHAR        NOT NULL,
    SEGMENT_COLUMN       VARCHAR        NOT NULL,
    SEGMENT_VALUE        VARCHAR,
    IS_REFERENCE         BOOLEAN        NOT NULL,
    ROW_COUNT            NUMBER         NOT NULL,
    METRIC_NAME          VARCHAR        NOT NULL,
    METRIC_VALUE         FLOAT,
    DISPARITY_VS_REF     FLOAT,                  -- ratio, 1.0 == parity with reference segment
    SCORED_TABLE         VARCHAR,
    COMPUTED_AT          TIMESTAMP_LTZ  NOT NULL
)
COMMENT = 'Segment-sliced performance and disparity ratios. Not a compliance verdict.';

-- ─── Grants to the approver ───────────────────────────────────────────────────
-- Read everything; write nothing directly. Every decision goes through
-- RECORD_TRANSITION below, so a holder of this role can't set a state, add a
-- trail row, or add evidence any other way. Snowflake activates all of a user's
-- roles by default, so run approval sessions with USE SECONDARY ROLES NONE to
-- keep that in force. ALL, not FUTURE: a future grant in a regular schema needs
-- MANAGE GRANTS on the account, and the table set is fixed.
GRANT SELECT ON ALL TABLES IN SCHEMA IDENTIFIER($gov_schema) TO ROLE IDENTIFIER($cookbook_approver);
-- Revoking a privilege that was never granted is a no-op, so this keeps a rerun
-- over an earlier deployment of this recipe read-only too.
REVOKE INSERT, UPDATE, DELETE, TRUNCATE ON ALL TABLES IN SCHEMA IDENTIFIER($gov_schema)
  FROM ROLE IDENTIFIER($cookbook_approver);

-- ─── The only write path for decisions ────────────────────────────────────────
-- Owner's rights, deliberately: the approver must be able to record a decision
-- without holding any write privilege that would let it skip the checks. The
-- procedure enforces every rule itself, so calling it directly gains nothing:
-- legal transitions, a non-empty rationale, four-eyes against the registered
-- owner (refused when the owner is unknown), and the risk tier's evidence
-- (missing evidence is refused, or recorded as an override in the rationale).
-- The state change is conditioned on the state it read and commits in one
-- transaction with its trail row. The tag is mirrored after the commit, and a
-- failure there is reported, not fatal: the table is the record.
--
-- CURRENT_ROLE() returns the owner's role inside an owner's-rights procedure,
-- so the caller names its role in P_ACTING_ROLE and the procedure checks that
-- the calling user holds it (CURRENT_AVAILABLE_ROLES() and CURRENT_USER()
-- describe the caller). Holding a role proves nothing about whether it may
-- decide: every user holds PUBLIC, and the owner role can always call this
-- procedure. So CERTIFIED and REJECTED are refused unless the acting role is
-- in the approver allowlist below. A user granted both recipe roles can still
-- act as either, as they could with USE ROLE: grant the approver role to
-- people who don't hold the owner role.
--
-- Keep the approver allowlist in step with approval.approver_roles in
-- governance_config.yml; tests/test_policy.py checks that they match.
--
-- Keep the transition list and the per-tier evidence in step with
-- LEGAL_TRANSITIONS in ml_governance/state.py and REQUIRED_EVIDENCE in
-- ml_governance/config.py; tests/test_policy.py checks both against this file.
CREATE OR REPLACE PROCEDURE RECORD_TRANSITION(
    P_MODEL_FQN                  VARCHAR,
    P_MODEL_VERSION              VARCHAR,
    P_TO_STATE                   VARCHAR,
    P_RATIONALE                  VARCHAR,
    P_EVIDENCE_REF               VARCHAR,
    P_ACTING_ROLE                VARCHAR,
    P_ALLOW_INCOMPLETE_EVIDENCE  BOOLEAN,
    P_MIRROR_TAG                 BOOLEAN
)
RETURNS VARIANT
LANGUAGE SQL
COMMENT = 'The only write path for lifecycle decisions. Enforces transitions, four-eyes, and evidence; writes state and trail atomically.'
EXECUTE AS OWNER
AS
$$
DECLARE
    n            INTEGER;
    holds_role   BOOLEAN;
    acting_role  VARCHAR;
    from_state   VARCHAR;
    owner_role   VARCHAR;
    risk_tier    VARCHAR;
    allowed      VARCHAR;
    missing      ARRAY;
    rationale    VARCHAR;
    approval_id  VARCHAR;
    updated      INTEGER;
    tag_status   VARCHAR DEFAULT 'skipped';
BEGIN
    acting_role := UPPER(TRIM(COALESCE(P_ACTING_ROLE, '')));
    rationale := TRIM(COALESCE(P_RATIONALE, ''));

    IF (COALESCE(P_TO_STATE, '') NOT IN ('DRAFT', 'TO BE REVIEWED', 'IN REVIEW', 'CERTIFIED', 'REJECTED', 'DEPRECATED')) THEN
        RETURN OBJECT_CONSTRUCT('ok', FALSE, 'kind', 'transition',
            'error', 'unknown state ' || COALESCE(P_TO_STATE, 'NULL'));
    END IF;
    IF (rationale = '') THEN
        RETURN OBJECT_CONSTRUCT('ok', FALSE, 'kind', 'transition',
            'error', 'a rationale is required for every transition; an audit trail without reasons is not an audit trail');
    END IF;

    -- The acting role must be one the calling user actually holds.
    SELECT ARRAY_CONTAINS(:acting_role::VARIANT, PARSE_JSON(CURRENT_AVAILABLE_ROLES())) INTO :holds_role;
    IF (NOT COALESCE(holds_role, FALSE)) THEN
        RETURN OBJECT_CONSTRUCT('ok', FALSE, 'kind', 'transition',
            'error', 'acting role ' || acting_role || ' is not granted to user ' || CURRENT_USER());
    END IF;

    SELECT COUNT(*) INTO :n FROM MODEL_INVENTORY
     WHERE MODEL_FQN = :P_MODEL_FQN AND MODEL_VERSION = :P_MODEL_VERSION;
    IF (n = 0) THEN
        RETURN OBJECT_CONSTRUCT('ok', FALSE, 'kind', 'transition',
            'error', P_MODEL_FQN || ' version ' || P_MODEL_VERSION || ' is not registered');
    END IF;
    SELECT LIFECYCLE_STATE, MODEL_OWNER, COALESCE(RISK_TIER, 'HIGH')
      INTO :from_state, :owner_role, :risk_tier
      FROM MODEL_INVENTORY
     WHERE MODEL_FQN = :P_MODEL_FQN AND MODEL_VERSION = :P_MODEL_VERSION;

    -- Delimited lists, so a state can't match part of another.
    allowed := CASE from_state
        WHEN 'DRAFT'          THEN '|TO BE REVIEWED|DEPRECATED|'
        WHEN 'TO BE REVIEWED' THEN '|IN REVIEW|DRAFT|DEPRECATED|'
        WHEN 'IN REVIEW'      THEN '|CERTIFIED|REJECTED|DRAFT|'
        WHEN 'CERTIFIED'      THEN '|DEPRECATED|IN REVIEW|'
        WHEN 'REJECTED'       THEN '|DRAFT|DEPRECATED|'
        ELSE '||'
    END;
    IF (NOT CONTAINS(allowed, '|' || P_TO_STATE || '|')) THEN
        RETURN OBJECT_CONSTRUCT('ok', FALSE, 'kind', 'transition',
            'error', 'illegal transition ''' || from_state || ''' -> ''' || P_TO_STATE || '''');
    END IF;

    IF (P_TO_STATE = 'CERTIFIED') THEN
        -- Four-eyes fails closed: an unknown owner is refused, not skipped.
        IF (owner_role IS NULL) THEN
            RETURN OBJECT_CONSTRUCT('ok', FALSE, 'kind', 'transition',
                'error', 'four-eyes policy: the model''s owner role can''t be determined, so certification is refused. Re-register the version as its owner, then retry.');
        END IF;
        IF (UPPER(owner_role) = acting_role) THEN
            RETURN OBJECT_CONSTRUCT('ok', FALSE, 'kind', 'transition',
                'error', 'four-eyes policy: role ' || acting_role || ' owns this model and therefore cannot approve it');
        END IF;
    END IF;

    -- Decisions are reserved to the approver allowlist: naming another role the
    -- caller holds, such as PUBLIC, doesn't get around four-eyes.
    IF (P_TO_STATE IN ('CERTIFIED', 'REJECTED')
        AND acting_role NOT IN ('COOKBOOK_MODEL_GOVERNANCE_APPROVER')) THEN
        RETURN OBJECT_CONSTRUCT('ok', FALSE, 'kind', 'transition',
            'error', 'approver policy: role ' || acting_role || ' is not permitted to record a ' || P_TO_STATE || ' decision');
    END IF;

    IF (P_TO_STATE = 'CERTIFIED') THEN
        -- Per tier: HIGH needs all four, MEDIUM drops fairness, LOW needs a card.
        missing := ARRAY_CONSTRUCT();
        SELECT COUNT(*) INTO :n FROM MODEL_CARDS
         WHERE MODEL_FQN = :P_MODEL_FQN AND MODEL_VERSION = :P_MODEL_VERSION;
        IF (n = 0) THEN missing := ARRAY_APPEND(missing, 'card'); END IF;
        IF (risk_tier IN ('HIGH', 'MEDIUM')) THEN
            SELECT COUNT(*) INTO :n FROM MODEL_EXPLANATIONS_GLOBAL
             WHERE MODEL_FQN = :P_MODEL_FQN AND MODEL_VERSION = :P_MODEL_VERSION;
            IF (n = 0) THEN missing := ARRAY_APPEND(missing, 'explainability'); END IF;
            SELECT COUNT(*) INTO :n FROM MODEL_LINEAGE_SNAPSHOT
             WHERE MODEL_FQN = :P_MODEL_FQN AND MODEL_VERSION = :P_MODEL_VERSION;
            IF (n = 0) THEN missing := ARRAY_APPEND(missing, 'lineage'); END IF;
        END IF;
        IF (risk_tier = 'HIGH') THEN
            SELECT COUNT(*) INTO :n FROM MODEL_FAIRNESS_METRICS
             WHERE MODEL_FQN = :P_MODEL_FQN AND MODEL_VERSION = :P_MODEL_VERSION;
            IF (n = 0) THEN missing := ARRAY_APPEND(missing, 'fairness'); END IF;
        END IF;
        IF (ARRAY_SIZE(missing) > 0) THEN
            IF (NOT COALESCE(P_ALLOW_INCOMPLETE_EVIDENCE, FALSE)) THEN
                RETURN OBJECT_CONSTRUCT('ok', FALSE, 'kind', 'evidence', 'missing', missing,
                    'error', 'cannot certify a ' || risk_tier || ' risk model: missing ' || ARRAY_TO_STRING(missing, ', '));
            END IF;
            -- The override is part of the decision, so it goes in the trail.
            rationale := '[EVIDENCE OVERRIDE: missing ' || ARRAY_TO_STRING(missing, ', ') || '] ' || rationale;
        END IF;
    END IF;

    approval_id := 'APR_' || UUID_STRING();
    BEGIN
        BEGIN TRANSACTION;
        -- Conditioned on the state read above, so a concurrent transition that
        -- got there first makes this one update nothing and roll back.
        UPDATE MODEL_INVENTORY
           SET LIFECYCLE_STATE = :P_TO_STATE,
               STATE_UPDATED_AT = CURRENT_TIMESTAMP(),
               STATE_UPDATED_BY = CURRENT_USER()
         WHERE MODEL_FQN = :P_MODEL_FQN AND MODEL_VERSION = :P_MODEL_VERSION
           AND LIFECYCLE_STATE = :from_state;
        updated := SQLROWCOUNT;
        IF (updated <> 1) THEN
            ROLLBACK;
            RETURN OBJECT_CONSTRUCT('ok', FALSE, 'kind', 'conflict',
                'error', 'the state changed from ''' || from_state || ''' while this transition ran; nothing was recorded, so read the state and retry');
        END IF;
        INSERT INTO MODEL_APPROVALS
            (APPROVAL_ID, MODEL_FQN, MODEL_VERSION, FROM_STATE, TO_STATE,
             ACTOR_USER, ACTOR_ROLE, RATIONALE, EVIDENCE_REF, RECORDED_AT)
        VALUES (:approval_id, :P_MODEL_FQN, :P_MODEL_VERSION, :from_state, :P_TO_STATE,
                CURRENT_USER(), :acting_role, :rationale, :P_EVIDENCE_REF, CURRENT_TIMESTAMP());
        COMMIT;
    EXCEPTION
        WHEN OTHER THEN
            ROLLBACK;
            RAISE;
    END;

    -- After the commit: a tag failure must not undo a recorded decision. DDL
    -- takes no bind variables, so the model name must be a plain three-part
    -- identifier, and the values come from the fixed state and tier lists.
    IF (COALESCE(P_MIRROR_TAG, FALSE)) THEN
        IF (NOT RLIKE(P_MODEL_FQN, '^[A-Za-z_][A-Za-z0-9_$]*[.][A-Za-z_][A-Za-z0-9_$]*[.][A-Za-z_][A-Za-z0-9_$]*$')
            OR risk_tier NOT IN ('HIGH', 'MEDIUM', 'LOW')) THEN
            tag_status := 'skipped: the model name is not a plain three-part identifier';
        ELSE
            BEGIN
                EXECUTE IMMEDIATE 'ALTER MODEL ' || P_MODEL_FQN || ' SET TAG '
                    || 'COOKBOOK_MODEL_GOVERNANCE.GOVERNANCE.MODEL_LIFECYCLE_STATE = ''' || P_TO_STATE || ''', '
                    || 'COOKBOOK_MODEL_GOVERNANCE.GOVERNANCE.MODEL_RISK_TIER = ''' || risk_tier || '''';
                tag_status := 'mirrored';
            EXCEPTION
                WHEN OTHER THEN
                    tag_status := 'failed: ' || SQLERRM;
            END;
        END IF;
    END IF;

    RETURN OBJECT_CONSTRUCT('ok', TRUE, 'from_state', from_state, 'to_state', P_TO_STATE,
        'approval_id', approval_id, 'tag', tag_status);
END;
$$;

GRANT USAGE ON PROCEDURE RECORD_TRANSITION(VARCHAR, VARCHAR, VARCHAR, VARCHAR, VARCHAR, VARCHAR, BOOLEAN, BOOLEAN)
  TO ROLE IDENTIFIER($cookbook_approver);

-- ─── Status view ──────────────────────────────────────────────────────────────
CREATE OR REPLACE VIEW V_MODEL_GOVERNANCE_STATUS
  COPY GRANTS
  COMMENT = 'One row per model version: state, latest card, and which evidence exists.'
AS
SELECT
    i.MODEL_FQN,
    i.MODEL_VERSION,
    i.LIFECYCLE_STATE,
    i.RISK_TIER,
    i.USE_CASE,
    i.MODEL_OWNER,
    i.BUSINESS_OWNER,
    i.STATE_UPDATED_AT,
    i.STATE_UPDATED_BY,
    c.LATEST_CARD_VERSION,
    c.CARD_GENERATED_AT,
    c.COMPLETENESS                                       AS CARD_COMPLETENESS,
    COALESCE(e.HAS_EXPLAINABILITY, FALSE)                AS HAS_EXPLAINABILITY,
    COALESCE(l.HAS_LINEAGE, FALSE)                       AS HAS_LINEAGE,
    COALESCE(f.HAS_FAIRNESS, FALSE)                      AS HAS_FAIRNESS,
    a.APPROVAL_COUNT,
    a.LAST_DECISION_AT
FROM MODEL_INVENTORY i
LEFT JOIN (
    SELECT MODEL_FQN, MODEL_VERSION,
           MAX(CARD_VERSION)                             AS LATEST_CARD_VERSION,
           MAX(GENERATED_AT)                             AS CARD_GENERATED_AT,
           MAX(COMPLETENESS)                             AS COMPLETENESS
    FROM MODEL_CARDS GROUP BY 1, 2
) c ON c.MODEL_FQN = i.MODEL_FQN AND c.MODEL_VERSION = i.MODEL_VERSION
LEFT JOIN (
    SELECT DISTINCT MODEL_FQN, MODEL_VERSION, TRUE AS HAS_EXPLAINABILITY
    FROM MODEL_EXPLANATIONS_GLOBAL
) e ON e.MODEL_FQN = i.MODEL_FQN AND e.MODEL_VERSION = i.MODEL_VERSION
LEFT JOIN (
    SELECT DISTINCT MODEL_FQN, MODEL_VERSION, TRUE AS HAS_LINEAGE
    FROM MODEL_LINEAGE_SNAPSHOT
) l ON l.MODEL_FQN = i.MODEL_FQN AND l.MODEL_VERSION = i.MODEL_VERSION
LEFT JOIN (
    SELECT DISTINCT MODEL_FQN, MODEL_VERSION, TRUE AS HAS_FAIRNESS
    FROM MODEL_FAIRNESS_METRICS
) f ON f.MODEL_FQN = i.MODEL_FQN AND f.MODEL_VERSION = i.MODEL_VERSION
LEFT JOIN (
    SELECT MODEL_FQN, MODEL_VERSION,
           COUNT(*)          AS APPROVAL_COUNT,
           MAX(RECORDED_AT)  AS LAST_DECISION_AT
    FROM MODEL_APPROVALS GROUP BY 1, 2
) a ON a.MODEL_FQN = i.MODEL_FQN AND a.MODEL_VERSION = i.MODEL_VERSION;

GRANT SELECT ON VIEW V_MODEL_GOVERNANCE_STATUS TO ROLE IDENTIFIER($cookbook_approver);

SELECT CURRENT_ACCOUNT(), CURRENT_REGION(), CURRENT_ROLE(), CURRENT_WAREHOUSE(), CURRENT_DATABASE();
```

### `sql/99_teardown.sql`

Copy code

```
-- =============================================================================
-- 99_teardown.sql
-- Removes everything this recipe created.
--
-- WARNING: this destroys the approval audit trail. Export an evidence pack
-- first (scripts/govern_model.py --evidence-only) if the records still matter.
--
-- Dropping the database removes the governance store, both tags, the
-- RECORD_TRANSITION procedure, the demo model and its versions, the experiment,
-- any Model Monitor created in the recipe schemas, and a deployed console. The
-- lifecycle and risk tags are only applied to models inside this database, so no
-- tag references are left on objects elsewhere. Then the warehouse and both roles
-- are dropped. Setup changes no account-level privileges or parameters, so there
-- is nothing else to restore.
--
-- If you pointed governance_config.yml at a model OUTSIDE this database, the
-- tags were applied to it. Dropping the database drops the tags, which clears
-- those references too (UNDROP TAG within the retention period restores both).
--
-- Run as ACCOUNTADMIN. Safe to rerun.
-- =============================================================================

SET cookbook_db       = 'COOKBOOK_MODEL_GOVERNANCE';
SET cookbook_wh       = 'COOKBOOK_MODEL_GOVERNANCE_WH';
SET cookbook_role     = 'COOKBOOK_MODEL_GOVERNANCE_ADMIN';
SET cookbook_approver = 'COOKBOOK_MODEL_GOVERNANCE_APPROVER';

USE ROLE ACCOUNTADMIN;
DROP DATABASE IF EXISTS IDENTIFIER($cookbook_db);
DROP WAREHOUSE IF EXISTS IDENTIFIER($cookbook_wh);
DROP ROLE IF EXISTS IDENTIFIER($cookbook_approver);
DROP ROLE IF EXISTS IDENTIFIER($cookbook_role);

-- Each of these should return no rows.
SHOW DATABASES LIKE 'COOKBOOK_MODEL_GOVERNANCE%';
SHOW WAREHOUSES LIKE 'COOKBOOK_MODEL_GOVERNANCE%';
SHOW ROLES LIKE 'COOKBOOK_MODEL_GOVERNANCE%';
-- No row should have database_name COOKBOOK_MODEL_GOVERNANCE. A tag with this
-- name in another database is not this recipe's.
SHOW TAGS LIKE 'MODEL_LIFECYCLE_STATE' IN ACCOUNT;
```

## `tests/`

### `tests/check_html.py`

Copy code

```
"""Verify the rendered evidence pack has no unrendered template artifacts."""

import re
import sys
from pathlib import Path

path = Path(sys.argv[1])
html = path.read_text(encoding="utf-8")

problems = []
for token in ("{{", "{%", "Undefined"):
    count = html.count(token)
    print(f"{token!r}: {count}")
    if count:
        problems.append(f"{token} appears {count} times")

# "None" leaking into rendered output means a missing default filter.
none_hits = re.findall(r">\s*None\s*<", html)
print(f"bare 'None' cells: {len(none_hits)}")
if none_hits:
    problems.append(f"bare None rendered {len(none_hits)} times")

print("\nsections:")
for heading in re.findall(r"<h2>(.*?)</h2>", html, re.S):
    print("  -", re.sub(r"\s+", " ", heading).strip())

print("\ntables:", html.count("<table>"))
print("rows:", html.count("<tr>"))

if problems:
    print("\nPROBLEMS: " + "; ".join(problems))
    sys.exit(1)
print("\nclean")
```

### `tests/common.sh`

Copy code

```
#!/usr/bin/env bash
# Shared helpers for the ml-model-governance verification suite.
#
# Sourced by stage1/2/3. Resolves paths from the script location so the suite runs
# from anywhere, and derives the current Snowflake user rather than hardcoding one.

set -uo pipefail

CONN="${CONN:-${1:-default}}"
TESTS_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ART_DIR="$(cd "$TESTS_DIR/.." && pwd)"
LOG_DIR="${LOG_DIR:-$TESTS_DIR/.logs}"
mkdir -p "$LOG_DIR"

GOV_DB="${GOV_DB:-COOKBOOK_MODEL_GOVERNANCE}"
GOV_SCHEMA="${GOV_SCHEMA:-GOVERNANCE}"
GOV_WH="${GOV_WH:-COOKBOOK_MODEL_GOVERNANCE_WH}"
GOV_ROLE="${GOV_ROLE:-COOKBOOK_MODEL_GOVERNANCE_APPROVER}"
ADMIN_ROLE="${ADMIN_ROLE:-COOKBOOK_MODEL_GOVERNANCE_ADMIN}"
DEMO_MODEL="${DEMO_MODEL:-$GOV_DB.DEMO.CREDIT_DEFAULT_MODEL}"

pass=0
fail=0

check() {
  if [ "$1" -eq 0 ]; then
    echo "  [PASS] $2"
    pass=$((pass + 1))
  else
    echo "  [FAIL] $2"
    fail=$((fail + 1))
  fi
}

# First column of the first row, or EMPTY / ERR.
q() {
  snow sql -c "$CONN" -q "$1" --format json 2>/dev/null | python3 -c "
import json, sys
try:
    d = json.load(sys.stdin)
    print(list(d[0].values())[0] if d else 'EMPTY')
except Exception:
    print('ERR')
"
}

# Row count of a SHOW command.
count() {
  snow sql -c "$CONN" -q "$1" --format json 2>/dev/null | python3 -c "
import json, sys
try:
    print(len(json.load(sys.stdin)))
except Exception:
    print('ERR')
"
}

current_user() { q "SELECT CURRENT_USER() AS U"; }

finish() {
  echo "$1: $pass passed, $fail failed"
  exit $((fail > 0 ? 1 : 0))
}
```

### `tests/run_all.sh`

Copy code

```
#!/usr/bin/env bash
# Full verification suite for ml-model-governance.
#
#   ./tests/run_all.sh [connection]
#
# Destructive by design: drops and recreates the governance store and the demo
# database, so run it against a sandbox account, never one holding real evidence.
#
# Runs as three stages because the whole suite takes 10-20 minutes (model logging
# and SHAP dominate) and staging makes a failure easier to locate. Each stage can
# be run on its own.
set -uo pipefail

CONN="${1:-default}"
TESTS_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

echo "ml-model-governance verification suite"
echo "connection: $CONN"
echo

total_fail=0
for stage in stage1 stage2 stage3; do
  bash "$TESTS_DIR/$stage.sh" "$CONN"
  rc=$?
  echo
  [ "$rc" -ne 0 ] && total_fail=$((total_fail + 1))
done

echo "═══════════════════════════════════════"
if [ "$total_fail" -eq 0 ]; then
  echo "  all stages passed"
else
  echo "  $total_fail stage(s) failed; see tests/.logs/"
fi
echo "═══════════════════════════════════════"
exit $((total_fail > 0 ? 1 : 0))
```

### `tests/stage1.sh`

Copy code

```
#!/usr/bin/env bash
# Stage 1: clean slate, setup from nothing, setup idempotency, seed a model.
#   ./tests/stage1.sh [connection]
source "$(dirname "${BASH_SOURCE[0]}")/common.sh"
cd "$ART_DIR" || exit 1

echo "=== 0. Clean slate ==="
timeout 300 snow sql -c "$CONN" -f sql/99_teardown.sql >"$LOG_DIR/s1_teardown.log" 2>&1
check $? "99_teardown.sql succeeds when a store exists"
# Idempotency: teardown must also succeed when there is nothing left to remove.
timeout 300 snow sql -c "$CONN" -f sql/99_teardown.sql >"$LOG_DIR/s1_teardown2.log" 2>&1
check $? "99_teardown.sql succeeds on an already-empty account (idempotent)"
rm -rf evidence

echo "=== 1. 01_setup.sql from nothing ==="
timeout 300 snow sql -c "$CONN" -f sql/01_setup.sql >"$LOG_DIR/s1_setup1.log" 2>&1
check $? "01_setup.sql succeeds on an empty account"
n=$(q "SELECT COUNT(*) AS C FROM $GOV_DB.INFORMATION_SCHEMA.TABLES
       WHERE TABLE_SCHEMA='$GOV_SCHEMA' AND TABLE_TYPE='BASE TABLE'")
[ "$n" = "7" ]; check $? "7 governance tables created (got $n)"
v=$(q "SELECT COUNT(*) AS C FROM $GOV_DB.INFORMATION_SCHEMA.TABLES
       WHERE TABLE_SCHEMA='$GOV_SCHEMA' AND TABLE_TYPE='VIEW'")
[ "$v" = "1" ]; check $? "status view created (got $v)"

echo "=== 2. 01_setup.sql is idempotent ==="
timeout 300 snow sql -c "$CONN" -f sql/01_setup.sql >"$LOG_DIR/s1_setup2.log" 2>&1
check $? "re-running 01_setup.sql succeeds"
n2=$(q "SELECT COUNT(*) AS C FROM $GOV_DB.INFORMATION_SCHEMA.TABLES
        WHERE TABLE_SCHEMA='$GOV_SCHEMA' AND TABLE_TYPE='BASE TABLE'")
[ "$n2" = "7" ]; check $? "still 7 tables after rerun (got $n2)"

echo "=== 3. Seed a model ==="
timeout 900 python3 scripts/seed_demo_model.py --connection "$CONN" >"$LOG_DIR/s1_seed.log" 2>&1
check $? "seed_demo_model.py succeeds"
grep -q "EXPLAIN" "$LOG_DIR/s1_seed.log"
check $? "model exposes an EXPLAIN function (enable_explainability was honored)"
grep -q "upstream lineage nodes: 1" "$LOG_DIR/s1_seed.log"
check $? "upstream lineage captured (Snowpark DataFrame as sample_input_data)"

# The seed grants the approver USAGE on the model so it can evaluate four-eyes.
grants=$(count "SHOW GRANTS ON MODEL $DEMO_MODEL")
[ "$grants" -ge 2 ] 2>/dev/null; check $? "model shows owner and approver grants (got $grants)"

finish STAGE1
```

### `tests/stage2.sh`

Copy code

```
#!/usr/bin/env bash
# Stage 2: evidence collection, substance checks, idempotent recollection, gate blocks.
#   ./tests/stage2.sh [connection]
source "$(dirname "${BASH_SOURCE[0]}")/common.sh"
cd "$ART_DIR" || exit 1

GOV="$GOV_DB.$GOV_SCHEMA"

echo "=== 4. Evidence collection ==="
timeout 900 python3 scripts/govern_model.py --connection "$CONN" >"$LOG_DIR/s2_collect1.log" 2>&1
check $? "govern_model.py succeeds"
grep -q "100% complete" "$LOG_DIR/s2_collect1.log"; check $? "card is 100% complete"
if grep -qE "gap\(s\):" "$LOG_DIR/s2_collect1.log"; then
  check 1 "no gaps reported"
else
  check 0 "no gaps reported"
fi
ls evidence/*.html >/dev/null 2>&1; check $? "evidence pack written"
timeout 120 python3 "$TESTS_DIR/check_html.py" evidence/*.html >"$LOG_DIR/s2_html.log" 2>&1
check $? "evidence pack has no unrendered template artifacts"
if grep -qiE 'https?://|<script|cdn\.|onclick=' evidence/*.html; then
  check 1 "evidence pack is fully self-contained (no CDN, script or inline handlers)"
else
  check 0 "evidence pack is fully self-contained (no CDN, script or inline handlers)"
fi

echo "=== 5. Evidence substance ==="
sh=$(q "SELECT COUNT(*) AS C FROM $GOV.MODEL_EXPLANATIONS_GLOBAL")
[ "$sh" -ge 5 ] 2>/dev/null; check $? "global SHAP rows persisted (got $sh)"
loc=$(q "SELECT COUNT(*) AS C FROM $GOV.MODEL_EXPLANATIONS_LOCAL")
[ "$loc" -gt 100 ] 2>/dev/null; check $? "local SHAP rows persisted (got $loc)"
lin=$(q "SELECT COUNT(*) AS C FROM $GOV.MODEL_LINEAGE_SNAPSHOT")
[ "$lin" -ge 2 ] 2>/dev/null; check $? "multi-hop lineage persisted (got $lin edges)"
via=$(q "SELECT COUNT(DISTINCT DISCOVERED_VIA) AS C FROM $GOV.MODEL_LINEAGE_SNAPSHOT")
[ "$via" = "2" ]
check $? "both lineage paths used: ModelVersion API plus GET_LINEAGE (got $via)"
fr=$(q "SELECT COUNT(*) AS C FROM $GOV.MODEL_FAIRNESS_METRICS")
[ "$fr" -gt 20 ] 2>/dev/null; check $? "fairness metrics persisted (got $fr)"

# The seed plants extra outcome noise in the WEST region. Accuracy barely moves
# (defaults are rare), but precision should collapse well below parity. If this
# assertion ever passes trivially, the fairness maths is not doing anything.
disp=$(q "SELECT ROUND(MIN(DISPARITY_VS_REF), 3) AS C FROM $GOV.MODEL_FAIRNESS_METRICS
          WHERE SEGMENT_COLUMN='REGION' AND METRIC_NAME='PRECISION' AND NOT IS_REFERENCE")
python3 -c "import sys; sys.exit(0 if float('$disp') < 0.8 else 1)" 2>/dev/null
check $? "seeded segment disparity detected (min precision ratio $disp)"

echo "=== 6. Idempotent recollection ==="
timeout 900 python3 scripts/govern_model.py --connection "$CONN" >"$LOG_DIR/s2_collect2.log" 2>&1
check $? "second collection pass succeeds"
cv=$(q "SELECT MAX(CARD_VERSION) AS C FROM $GOV.MODEL_CARDS")
[ "$cv" = "2" ]; check $? "card version incremented to 2 rather than overwriting (got $cv)"
inv=$(q "SELECT COUNT(*) AS C FROM $GOV.MODEL_INVENTORY")
[ "$inv" = "1" ]; check $? "inventory not duplicated, still 1 row (got $inv)"

echo "=== 7. Gate blocks an uncertified model ==="
timeout 300 python3 scripts/check_promotion.py --connection "$CONN" >"$LOG_DIR/s2_gate1.log" 2>&1
rc=$?
[ "$rc" -eq 1 ]; check $? "check_promotion.py exits 1 while DRAFT (got $rc)"
grep -q "BLOCKED" "$LOG_DIR/s2_gate1.log"; check $? "gate reports BLOCKED"

finish STAGE2
```

### `tests/stage3.sh`

Copy code

```
#!/usr/bin/env bash
# Stage 3: state machine, certification, gate passes, tag mirror, teardown.
#   ./tests/stage3.sh [connection]
source "$(dirname "${BASH_SOURCE[0]}")/common.sh"
cd "$ART_DIR" || exit 1

GOV="$GOV_DB.$GOV_SCHEMA"
export CONN

echo "=== 8. State machine refusals and transitions ==="
timeout 120 python3 "$TESTS_DIR/test_policy.py" >"$LOG_DIR/s3_policy.log" 2>&1
grep -q "15/15 passed" "$LOG_DIR/s3_policy.log"
check $? "policy 15/15 offline (four-eyes fails closed, only approvers decide, trail and state commit together, procedure matches the Python rules)"
timeout 600 python3 "$TESTS_DIR/test_state.py" >"$LOG_DIR/s3_state.log" 2>&1
grep -q "6/6 passed" "$LOG_DIR/s3_state.log"
check $? "state machine 6/6 (illegal jumps, missing rationale, unknown state, four-eyes)"

echo "=== 9. Certification, RBAC, evidence gate ==="
timeout 900 python3 "$TESTS_DIR/test_certify.py" >"$LOG_DIR/s3_certify.log" 2>&1
grep -q "13/13 passed" "$LOG_DIR/s3_certify.log"
check $? "certification 13/13 (no direct writes, evidence gate, four-eyes, and the approver allowlist in client and procedure, override recorded, certify as non-owner, no silent revert)"

echo "=== 10. Gate passes once certified ==="
timeout 300 python3 scripts/check_promotion.py --connection "$CONN" >"$LOG_DIR/s3_gate2.log" 2>&1
rc=$?
[ "$rc" -eq 0 ]; check $? "check_promotion.py exits 0 when CERTIFIED (got $rc)"
grep -q "PASS" "$LOG_DIR/s3_gate2.log"; check $? "gate reports PASS"

echo "=== 11. Tag mirror and audit trail ==="
tag=$(q "SELECT SYSTEM\$GET_TAG('$GOV.MODEL_LIFECYCLE_STATE', '$DEMO_MODEL', 'MODEL') AS C")
[ "$tag" = "CERTIFIED" ]; check $? "model-object tag mirrors CERTIFIED (got $tag)"
apr=$(q "SELECT COUNT(*) AS C FROM $GOV.MODEL_APPROVALS")
[ "$apr" -ge 4 ] 2>/dev/null; check $? "approval trail retains full history (got $apr rows)"
roles=$(q "SELECT COUNT(DISTINCT ACTOR_ROLE) AS C FROM $GOV.MODEL_APPROVALS")
[ "$roles" = "2" ]
check $? "trail records two distinct actor roles, evidencing four-eyes (got $roles)"

echo "=== 12. Status view ==="
st=$(q "SELECT LIFECYCLE_STATE || '|' || HAS_EXPLAINABILITY || '|' || HAS_LINEAGE
        || '|' || HAS_FAIRNESS AS C FROM $GOV.V_MODEL_GOVERNANCE_STATUS")
# The CLI renders BOOLEAN lowercase in JSON output, so compare case-insensitively.
[ "$(echo "$st" | tr 'A-Z' 'a-z')" = "certified|true|true|true" ]
check $? "status view reports complete evidence (got $st)"

echo "=== 13. Teardown leaves nothing behind ==="
timeout 300 python3 scripts/seed_demo_model.py --connection "$CONN" --teardown >"$LOG_DIR/s3_demodrop.log" 2>&1
check $? "demo schema dropped"
timeout 300 snow sql -c "$CONN" -f sql/99_teardown.sql >"$LOG_DIR/s3_teardown.log" 2>&1
check $? "99_teardown.sql succeeds"
for pair in "DATABASES:$GOV_DB" "WAREHOUSES:$GOV_WH" "ROLES:$GOV_ROLE" "ROLES:$ADMIN_ROLE"; do
  kind="${pair%%:*}"; name="${pair##*:}"
  left=$(count "SHOW $kind LIKE '$name'")
  [ "$left" = "0" ]; check $? "$name removed (found $left)"
done
orph=$(q "SHOW TAGS LIKE 'MODEL_LIFECYCLE_STATE' IN ACCOUNT ->> SELECT COUNT(*) FROM \$1 WHERE \"database_name\" = '$GOV_DB'")
[ "$orph" = "0" ]
check $? "lifecycle tag removed, so no dangling tag references on model objects (found $orph)"

finish STAGE3
```

### `tests/test_certify.py`

Copy code

```
"""Verify certification by a non-owner role, and that the evidence gate blocks.

Uses one session with explicit role switching. Two sessions would not help:
`get_session()` returns the ACTIVE session when there is one, so asking for a
second gives you the same object back.

Evidence is manipulated as an admin role because the governance role deliberately
has no DELETE on the audit tables. Decisions are taken as the governance role,
which is the point of the four-eyes policy.

    python3 tests/test_certify.py [connection]

Expects the configured version at IN REVIEW, as tests/test_state.py or
scripts/reset_demo.py leaves it.
"""

from __future__ import annotations

import json
import os
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent.parent))

from ml_governance import (  # noqa: E402
    CERTIFIED,
    EvidenceIncomplete,
    GovernanceConfig,
    TransitionError,
    approval_history,
    get_session,
    get_state,
    is_promotable,
    missing_evidence,
    transition,
)
from ml_governance.common import ensure_context, use_governance_context  # noqa: E402

CONN = sys.argv[1] if len(sys.argv) > 1 else os.environ.get("CONN", "default")
CONFIG = Path(__file__).resolve().parent.parent / "governance_config.yml"
ADMIN_ROLE = os.environ.get("ADMIN_ROLE", "COOKBOOK_MODEL_GOVERNANCE_ADMIN")
APPROVER_ROLE = os.environ.get("GOV_ROLE", "COOKBOOK_MODEL_GOVERNANCE_APPROVER")

cfg = GovernanceConfig.from_file(CONFIG)
session = get_session(CONN)
use_governance_context(session, cfg)
ensure_context(session, cfg.governance.database, cfg.governance.schema)

fair_table = cfg.governance.table("MODEL_FAIRNESS_METRICS")
backup_table = cfg.governance.table("FAIR_BACKUP_TEST")
passed: list[str] = []
failed: list[str] = []

def as_role(role: str, secondary: str = "ALL"):
    session.sql(f"USE ROLE {role}").collect()
    # Snowflake activates ALL of a user's roles by default, which silently defeats
    # role-based restrictions. Pin secondary roles when asserting on privileges.
    session.sql(f"USE SECONDARY ROLES {secondary}").collect()
    return session

def record(ok: bool, label: str, detail: str = "") -> None:
    (passed if ok else failed).append(label)
    print(f"  [{'PASS' if ok else 'FAIL'}] {label}" + (f"\n         {detail}" if detail else ""))

def advance_to_in_review() -> str | None:
    """Get the model to IN REVIEW as its owner, so certification can be tested."""
    as_role(ADMIN_ROLE)
    state = (get_state(session, cfg) or {}).get("LIFECYCLE_STATE")
    path = {
        "DRAFT": ["TO BE REVIEWED", "IN REVIEW"],
        "TO BE REVIEWED": ["IN REVIEW"],
        "IN REVIEW": [],
        "CERTIFIED": [],
    }.get(state)
    if path is None:
        raise SystemExit(f"cannot reach IN REVIEW from state {state!r}")
    for target in path:
        transition(session, cfg, target, f"test prelude: advancing to {target}")
    return (get_state(session, cfg) or {}).get("LIFECYCLE_STATE")

print("state:", (get_state(session, cfg) or {}).get("LIFECYCLE_STATE"))
print("missing evidence:", missing_evidence(session, cfg))
print("prelude state:", advance_to_in_review())

# ── 0. Back up before the destructive assertion.
as_role(ADMIN_ROLE)
before = session.sql(
    f"SELECT COUNT(*) AS C FROM {fair_table} WHERE MODEL_FQN = ?", params=[cfg.model.fqn]
).collect()[0]["C"]
session.sql(
    f"CREATE OR REPLACE TABLE {backup_table} AS SELECT * FROM {fair_table} WHERE MODEL_FQN = ?",
    params=[cfg.model.fqn],
).collect()
print(f"backed up {before} fairness rows")

# The governance role alone must not be able to erase audit evidence.
as_role(APPROVER_ROLE, secondary="NONE")
try:
    session.sql(f"DELETE FROM {fair_table} WHERE MODEL_FQN = ?", params=[cfg.model.fqn]).collect()
    record(
        False, "governance role cannot delete evidence", "DELETE succeeded; the audit trail is not protected"
    )
except Exception as exc:  # noqa: BLE001
    record(True, "governance role cannot delete evidence", str(exc)[:130])

# Nor write state, trail, or evidence directly: RECORD_TRANSITION is its only
# write path, so the checks can't be skipped with plain SQL.
inventory_table = cfg.governance.table("MODEL_INVENTORY")
approvals_table = cfg.governance.table("MODEL_APPROVALS")
direct_writes = {
    "governance role cannot set a state directly": (
        f"UPDATE {inventory_table} SET LIFECYCLE_STATE = 'CERTIFIED' WHERE MODEL_FQN = ?",
        [cfg.model.fqn],
    ),
    "governance role cannot write a trail row directly": (
        f"INSERT INTO {approvals_table} (APPROVAL_ID, MODEL_FQN, MODEL_VERSION, TO_STATE, "
        "ACTOR_USER, ACTOR_ROLE, RATIONALE, RECORDED_AT) "
        "VALUES ('APR_TEST', ?, ?, 'CERTIFIED', CURRENT_USER(), CURRENT_ROLE(), 'forged', CURRENT_TIMESTAMP())",
        [cfg.model.fqn, cfg.model.version],
    ),
    "governance role cannot add evidence directly": (
        f"INSERT INTO {fair_table} SELECT * FROM {fair_table} WHERE MODEL_FQN = ? LIMIT 1",
        [cfg.model.fqn],
    ),
}
for label, (sql, params) in direct_writes.items():
    try:
        session.sql(sql, params=params).collect()
        record(False, label, "the statement succeeded")
    except Exception as exc:  # noqa: BLE001
        record("Insufficient privileges" in str(exc), label, str(exc)[:130])

# ── 1. Evidence gate: remove fairness evidence from a HIGH risk model.
as_role(ADMIN_ROLE)
session.sql(f"DELETE FROM {fair_table} WHERE MODEL_FQN = ?", params=[cfg.model.fqn]).collect()
print(f"\ntemporarily removed {before} fairness rows to test the gate")

as_role(APPROVER_ROLE)
try:
    transition(session, cfg, CERTIFIED, "attempting to certify without fairness evidence")
    record(
        False,
        "evidence gate blocks certification when fairness is missing",
        "certification succeeded when it should have been refused",
    )
except EvidenceIncomplete as exc:
    record(True, "evidence gate blocks certification when fairness is missing", str(exc)[:180])
except Exception as exc:  # noqa: BLE001
    record(
        False,
        "evidence gate blocks certification when fairness is missing",
        f"wrong exception {type(exc).__name__}: {exc}",
    )

# The procedure enforces the gate itself, so calling it directly, without the
# Python pre-check, is refused too.
try:
    raw = session.sql(
        f"CALL {cfg.governance.table('RECORD_TRANSITION')}(?, ?, 'CERTIFIED', ?, NULL, ?, FALSE, FALSE)",
        params=[cfg.model.fqn, cfg.model.version, "calling the procedure directly", APPROVER_ROLE],
    ).collect()[0][0]
    result = json.loads(raw)
    record(
        result.get("ok") is False and result.get("kind") == "evidence",
        "the procedure refuses missing evidence when called directly",
        str(result.get("error"))[:150],
    )
except Exception as exc:  # noqa: BLE001
    record(False, "the procedure refuses missing evidence when called directly", f"{type(exc).__name__}: {exc}")

# Four-eyes is enforced by the procedure too: the owner role is refused even
# when it calls the procedure directly, skipping the Python pre-check.
as_role(ADMIN_ROLE)
try:
    raw = session.sql(
        f"CALL {cfg.governance.table('RECORD_TRANSITION')}(?, ?, 'CERTIFIED', ?, NULL, ?, TRUE, FALSE)",
        params=[cfg.model.fqn, cfg.model.version, "owner calling the procedure directly", ADMIN_ROLE],
    ).collect()[0][0]
    result = json.loads(raw)
    record(
        result.get("ok") is False and "four-eyes" in str(result.get("error")),
        "the procedure refuses the owner role when called directly",
        str(result.get("error"))[:150],
    )
except Exception as exc:  # noqa: BLE001
    record(False, "the procedure refuses the owner role when called directly", f"{type(exc).__name__}: {exc}")

# Naming another role the owner holds doesn't get around four-eyes: every user
# holds PUBLIC, so the procedure accepts decisions only from its allowlist.
try:
    raw = session.sql(
        f"CALL {cfg.governance.table('RECORD_TRANSITION')}(?, ?, 'CERTIFIED', ?, NULL, ?, TRUE, FALSE)",
        params=[cfg.model.fqn, cfg.model.version, "owner acting as PUBLIC", "PUBLIC"],
    ).collect()[0][0]
    result = json.loads(raw)
    record(
        result.get("ok") is False and "approver policy" in str(result.get("error")),
        "the procedure refuses the owner acting as PUBLIC",
        str(result.get("error"))[:150],
    )
except Exception as exc:  # noqa: BLE001
    record(False, "the procedure refuses the owner acting as PUBLIC", f"{type(exc).__name__}: {exc}")
as_role(APPROVER_ROLE)

# ── 1b. Overriding the gate is allowed only on the record: the trail row names it.
try:
    transition(
        session,
        cfg,
        CERTIFIED,
        "forced certification to test the override record",
        enforce_evidence=False,
    )
    last = approval_history(session, cfg)[-1]
    record(
        last["TO_STATE"] == CERTIFIED and last["RATIONALE"].startswith("[EVIDENCE OVERRIDE: missing fairness]"),
        "an evidence override is recorded in the trail",
        last["RATIONALE"][:120],
    )
    # Back to IN REVIEW (a legal move from CERTIFIED), so the real certification
    # below starts from the same state as before.
    transition(session, cfg, "IN REVIEW", "test cleanup: undo the forced certification")
except Exception as exc:  # noqa: BLE001
    record(False, "an evidence override is recorded in the trail", f"{type(exc).__name__}: {exc}")

# ── 2. Restore and certify for real.
as_role(ADMIN_ROLE)
session.sql(f"INSERT INTO {fair_table} SELECT * FROM {backup_table}").collect()
after = session.sql(
    f"SELECT COUNT(*) AS C FROM {fair_table} WHERE MODEL_FQN = ?", params=[cfg.model.fqn]
).collect()[0]["C"]
session.sql(f"DROP TABLE IF EXISTS {backup_table}").collect()
record(after == before, "fairness evidence restored intact", f"{after} rows")

as_role(APPROVER_ROLE)
try:
    state = transition(
        session,
        cfg,
        CERTIFIED,
        "Model risk review passed. Segment disparity in WEST documented and "
        "accepted, with ongoing monitoring.",
        evidence_ref="tests/test_certify.py",
    )
    record(
        state["LIFECYCLE_STATE"] == CERTIFIED,
        "non-owner role can certify with complete evidence",
        f"state is now {state['LIFECYCLE_STATE']}",
    )
except Exception as exc:  # noqa: BLE001
    record(False, "non-owner role can certify with complete evidence", f"{type(exc).__name__}: {exc}")

ok, reason = is_promotable(session, cfg)
record(ok, "model is promotable once certified", reason)

# ── 3. A certified model must not silently revert.
try:
    transition(session, cfg, "DRAFT", "trying to quietly revert a certified model")
    record(False, "CERTIFIED cannot jump straight back to DRAFT")
except TransitionError as exc:
    record(True, "CERTIFIED cannot jump straight back to DRAFT", str(exc)[:140])
except Exception as exc:  # noqa: BLE001
    record(
        False, "CERTIFIED cannot jump straight back to DRAFT", f"wrong exception {type(exc).__name__}: {exc}"
    )

print(f"\n{len(passed)}/{len(passed) + len(failed)} passed")
sys.exit(1 if failed else 0)
```

### `tests/test_policy.py`

Copy code

```
"""Offline checks for the parts of the state machine that must fail closed.

Needs no Snowflake connection: a fake session records each statement and can be
told to fail one, which a live account can't do on demand. Also checks that the
RECORD_TRANSITION procedure in sql/01_setup.sql enforces the same transitions
and per-tier evidence as the Python client.

    python3 tests/test_policy.py
"""

from __future__ import annotations

import re
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent.parent))

from ml_governance import CERTIFIED, GovernanceConfig, TransitionError  # noqa: E402
from ml_governance import state  # noqa: E402
from ml_governance.config import REQUIRED_EVIDENCE  # noqa: E402

CONFIG = Path(__file__).resolve().parent.parent / "governance_config.yml"
cfg = GovernanceConfig.from_file(CONFIG)
OWNER = "COOKBOOK_MODEL_GOVERNANCE_ADMIN"
APPROVER = {"user": "REVIEWER@EXAMPLE.COM", "role": "COOKBOOK_MODEL_GOVERNANCE_APPROVER"}
results: list[tuple[str, bool, str]] = []

def check(label: str, fn, expect_error: type[BaseException] | None = None) -> None:
    try:
        out = fn()
        ok = expect_error is None
        results.append((label, ok, "OK" if ok else f"UNEXPECTED SUCCESS: {out}"))
    except Exception as exc:  # noqa: BLE001 - the suite asserts on exception types
        ok = expect_error is not None and isinstance(exc, expect_error)
        results.append((label, ok, f"{type(exc).__name__}: {str(exc)[:120]}"))

def expect(condition: bool, detail: object) -> None:
    if not condition:
        raise AssertionError(detail)

class FakeSession:
    """Records SQL; fails the first statement containing `fail_on`."""

    def __init__(self, fail_on: str | None = None):
        self.fail_on = fail_on
        self.log: list[str] = []

    def sql(self, query: str, params=None):
        session = self

        class _Result:
            def collect(self):
                text = " ".join(query.split())
                if session.fail_on and session.fail_on in text:
                    session.log.append(f"FAILED {text[:40]}")
                    raise RuntimeError(f"simulated failure: {session.fail_on}")
                session.log.append(text[:40])
                return []

        return _Result()

# Four-eyes must refuse when the owner is unknown, not skip the check.
check(
    "four-eyes refuses when the owner is unknown",
    lambda: state._check_approver_policy(cfg, None, APPROVER),
    expect_error=TransitionError,
)
check(
    "four-eyes refuses the owner role",
    lambda: state._check_approver_policy(cfg, OWNER, {"user": "X", "role": OWNER}),
    expect_error=TransitionError,
)
check(
    "four-eyes allows a non-owner role",
    lambda: state._check_approver_policy(cfg, OWNER, APPROVER),
)

# Holding a non-owner role isn't enough to decide: every user holds PUBLIC.
for decision in state.DECISION_STATES:
    for role in ("PUBLIC", OWNER):
        check(
            f"the approver allowlist refuses {role} recording {decision}",
            lambda d=decision, r=role: state._check_decision_role(cfg, d, {"user": "X", "role": r}),
            expect_error=TransitionError,
        )
    check(
        f"the approver allowlist permits the approver recording {decision}",
        lambda d=decision: state._check_decision_role(cfg, d, APPROVER),
    )

# The trail row and the state change commit together or not at all.
approval = state._approval_statement(cfg, "IN REVIEW", CERTIFIED, "why", None, APPROVER)
update = ("UPDATE GOV.MODEL_INVENTORY SET LIFECYCLE_STATE = ?", [CERTIFIED])

ok_session = FakeSession()
state._write_atomically(ok_session, [approval, update])
check(
    "trail row is written before the state, then committed",
    lambda: expect(
        [s.split()[0] for s in ok_session.log] == ["BEGIN", "INSERT", "UPDATE", "COMMIT"], ok_session.log
    ),
)

failing = FakeSession(fail_on="INSERT INTO")
check(
    "a failed trail insert rolls back and never changes the state",
    lambda: state._write_atomically(failing, [approval, update]),
    expect_error=RuntimeError,
)
check(
    "after the failure: ROLLBACK issued, no UPDATE, no COMMIT",
    lambda: expect(
        failing.log[-1] == "ROLLBACK" and not any(s.startswith(("UPDATE", "COMMIT")) for s in failing.log),
        failing.log,
    ),
)

# RECORD_TRANSITION repeats the state machine and the evidence rules in SQL, so
# they must match the Python copies the client-side checks use.
SETUP_SQL = (Path(__file__).resolve().parent.parent / "sql" / "01_setup.sql").read_text()

def sql_transitions() -> dict[str, tuple[str, ...]]:
    found = re.findall(r"WHEN '([A-Z ]+)'\s+THEN '\|([A-Z |]*)\|'", SETUP_SQL)
    table = {state_: tuple(s for s in targets.split("|") if s) for state_, targets in found}
    return {s: table.get(s, ()) for s in state.ALL_STATES}

def sql_evidence() -> dict[str, tuple[str, ...]]:
    """Which evidence the procedure requires per tier, read from its IF guards."""
    tiers = ("HIGH", "MEDIUM", "LOW")
    required: dict[str, list[str]] = {t: [] for t in tiers}
    guard: list[str] | None = None
    for line in SETUP_SQL.splitlines():
        listed = re.match(r"^ {8}IF \(risk_tier IN \(([^)]*)\)\) THEN$", line)
        single = re.match(r"^ {8}IF \(risk_tier = '([A-Z]+)'\) THEN$", line)
        if listed:
            guard = re.findall(r"'([A-Z]+)'", listed.group(1))
        elif single:
            guard = [single.group(1)]
        elif line == " " * 8 + "END IF;":
            guard = None
        name = re.search(r"ARRAY_APPEND\(missing, '(\w+)'\)", line)
        if name:
            for tier in guard or tiers:
                required[tier].append(name.group(1))
    return {t: tuple(v) for t, v in required.items()}

def sql_approver_roles() -> set[str]:
    found = re.search(r"AND acting_role NOT IN \(([^)]*)\)\) THEN", SETUP_SQL)
    return set(re.findall(r"'([A-Z0-9_$]+)'", found.group(1))) if found else set()

check(
    "the procedure's transitions match LEGAL_TRANSITIONS",
    lambda: expect(
        {k: set(v) for k, v in sql_transitions().items()} == {k: set(v) for k, v in state.LEGAL_TRANSITIONS.items()},
        sql_transitions(),
    ),
)
check(
    "the procedure's per-tier evidence matches REQUIRED_EVIDENCE",
    lambda: expect(
        {k: set(v) for k, v in sql_evidence().items()} == {k: set(v) for k, v in REQUIRED_EVIDENCE.items()},
        sql_evidence(),
    ),
)
check(
    "the procedure's approver allowlist matches approval.approver_roles",
    lambda: expect(
        sql_approver_roles() == set(cfg.approval.approver_roles),
        sql_approver_roles(),
    ),
)

for label, ok, detail in results:
    print(f"  [{'PASS' if ok else 'FAIL'}] {label}\n         {detail}")
passed = sum(ok for _, ok, _ in results)
print(f"\n{passed}/{len(results)} passed")
sys.exit(0 if passed == len(results) else 1)
```

### `tests/test_state.py`

Copy code

```
"""Verify the lifecycle state machine, including the paths that must refuse.

Run from the artifact root, or via tests/stage3.sh:
    python3 tests/test_state.py [connection]

Expects the configured version freshly registered at DRAFT (as tests/run_all.sh leaves
it), and leaves it at IN REVIEW for tests/test_certify.py.
"""

from __future__ import annotations

import os
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent.parent))

from ml_governance import (  # noqa: E402
    CERTIFIED,
    GovernanceConfig,
    TransitionError,
    get_session,
    get_state,
    is_promotable,
    transition,
)
from ml_governance.common import ensure_context, use_governance_context  # noqa: E402

CONN = sys.argv[1] if len(sys.argv) > 1 else os.environ.get("CONN", "default")
CONFIG = Path(__file__).resolve().parent.parent / "governance_config.yml"

cfg = GovernanceConfig.from_file(CONFIG)
session = get_session(CONN)
use_governance_context(session, cfg)
ensure_context(session, cfg.governance.database, cfg.governance.schema)

results: list[tuple[str, str, bool]] = []

def check(label, fn, expect_error=None):
    try:
        out = fn()
        ok = expect_error is None
        results.append((label, "OK" if ok else f"UNEXPECTED SUCCESS: {out}", ok))
    except Exception as exc:  # noqa: BLE001 - the suite asserts on exception types
        matched = expect_error is not None and isinstance(exc, expect_error)
        results.append((label, f"{type(exc).__name__}: {str(exc)[:150]}", matched))

print("current state:", (get_state(session, cfg) or {}).get("LIFECYCLE_STATE"))

# A model must not be able to skip review.
check(
    "DRAFT -> CERTIFIED rejected as illegal",
    lambda: transition(session, cfg, CERTIFIED, "trying to skip review"),
    expect_error=TransitionError,
)

# An audit trail without reasons is not an audit trail.
check(
    "empty rationale refused",
    lambda: transition(session, cfg, "TO BE REVIEWED", "   "),
    expect_error=TransitionError,
)

# Typo'd states must not silently create a new one.
check(
    "unknown state refused",
    lambda: transition(session, cfg, "APPROVED-ISH", "typo state"),
    expect_error=TransitionError,
)

check(
    "DRAFT -> TO BE REVIEWED",
    lambda: transition(session, cfg, "TO BE REVIEWED", "feature set frozen, submitting to model risk review"),
)
check("TO BE REVIEWED -> IN REVIEW", lambda: transition(session, cfg, "IN REVIEW", "reviewer assigned"))

# Four-eyes: only meaningful to assert when the acting role does own the model.
owner = (get_state(session, cfg) or {}).get("MODEL_OWNER")
current_role = session.sql("SELECT CURRENT_ROLE() AS R").collect()[0]["R"]
print(f"model owner={owner} current_role={current_role}")
if owner and owner.upper() == current_role.upper():
    check(
        "four-eyes blocks the owner from certifying",
        lambda: transition(session, cfg, CERTIFIED, "self-approving"),
        expect_error=TransitionError,
    )
else:
    results.append(("four-eyes not exercised (acting role differs from owner)", "SKIP", True))

print()
for label, detail, ok in results:
    print(f"  [{'PASS' if ok else 'FAIL'}] {label}\n         {detail}")

print("\nfinal state:", (get_state(session, cfg) or {}).get("LIFECYCLE_STATE"))
print("promotable:", is_promotable(session, cfg))
failed = [r for r in results if not r[2]]
print(f"\n{len(results) - len(failed)}/{len(results)} passed")
sys.exit(1 if failed else 0)
```
