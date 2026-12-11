# Model governance: evidence, approvals, and a promotion gate for registered models

Generate a model card, SHAP attributions, a lineage snapshot, and segment performance for any registered model, then gate promotion on a four-eyes approval trail that approvers can’t alter.

|  |  |
| --- | --- |
| Stage | Operate, Secure, Evaluate |
| Topics | Snowflake ML |
| Status | GA |
| Time to complete | 45min |
| Edition | Enterprise (object tagging) |
| Regions | Any region with the Model Registry; the optional console needs the Streamlit in Snowflake container runtime |
| Privileges | ACCOUNTADMIN for sql/01\_setup.sql (roles, warehouse, database) and sql/99\_teardown.sql; the scripts, notebook, and console run as COOKBOOK\_MODEL\_GOVERNANCE\_ADMIN and COOKBOOK\_MODEL\_GOVERNANCE\_APPROVER |
| Related skills | `machine-learning`, `lineage`, `data-governance` (bundled with Cortex Code) |
| Last verified | 2026-12-02 |
| Authors | Chris Caudill |
| Code | [View all files](/developer-guide/snowflake-ml-cookbook/model-governance/code) or download [model-governance.zip](/static/samples/snowflake-ml-cookbook/model-governance.zip), which includes this page as `README.md`. Teardown: [sql/99\_teardown.sql](/developer-guide/snowflake-ml-cookbook/model-governance/code#label-cookbook-model-governance-sql-99-teardown-sql) |

Expand

Show lessSee more

This recipe is a reference implementation: review the code and adapt it to your environment before production use.

Produce the evidence a model risk reviewer asks for, from the platform rather than from a slide deck: what the model is, why it predicts what it predicts, where its data came from, how it performs across segments, and who approved it. A small Python package reads any model already in a Snowflake Model Registry, writes that evidence to a governance store that approvers can read but not change, and moves each version through a lifecycle state machine. Certification requires the evidence the model’s risk tier demands and a role other than the model’s owner, and a CI gate refuses to promote anything that isn’t certified.

## When to use this

- Models reach production in a regulated setting, and a review board needs a model card, feature attribution, provenance, and segment performance for each version.
- You want approvals recorded as data (who, which role, when, why) rather than in email, and want deployment blocked until a version is approved.
- Models come from several teams or tools, and you want one governance process for anything that ends up in the Model Registry.

When not to use it:

- You only need to mark a table, view, or model as trusted in Horizon Catalog. Apply the [`SNOWFLAKE.TAGS.CERTIFICATION_STATUS`](/user-guide/object-tagging/snowflake-provided-tags) tag directly; the bundled `data-governance` skill covers it.
- You need a compliance determination. The segment performance component measures outcome differences across segments you nominate; it doesn’t decide which attributes are protected or what disparity is acceptable.
- You need to monitor drift after deployment. That is [ML Observability](/developer-guide/snowflake-ml/model-registry/model-observability); this recipe can create a model monitor sliced by the same segments (`monitoring` in the config), but doesn’t replace it.

Related recipes: [Scheduled retraining with a task graph and a quality gate](/developer-guide/snowflake-ml-cookbook/ml-pipeline-orchestration) promotes a version automatically when a metric clears a threshold; this recipe adds the human review, evidence, and audit trail you would put in front of that promotion. [Make ML predictions human-interpretable with a Cortex Agent](/developer-guide/cortex-ai-cookbook/explain-model-predictions) answers per-prediction “why” questions through a Cortex Agent; this recipe stores attributions as approval evidence.

## How it works

[![Diagram: How it works](/static/images/snowflake-ml-cookbook/model-governance/diagram-5cc06e08.svg)](/static/images/snowflake-ml-cookbook/model-governance/diagram-5cc06e08.svg)

- **One config file is the contract.** `governance_config.yml` names the model version, the risk tier, the scored table and its segment columns, and the documentation nothing in the registry can supply (use case, business owner, intended and out-of-scope use). Every source except the model is optional; whatever can’t be collected is recorded as a gap in the card and lowers its completeness score.
- **Evidence is generated, then snapshotted.** The card comes from registry metadata and the ML Experiments run. Attribution uses the registry’s native `explain` function. Provenance combines `ModelVersion.lineage()` (model to its source) with `SNOWFLAKE.CORE.GET_LINEAGE` (the table and view hops beyond it), stored as of collection time because an auditor needs what was true at approval. Segment performance is grouped SQL over the scored table, expressed as a ratio to a reference segment.
- **State is per version, mirrored to a tag.** `MODEL_INVENTORY` is the source of truth. Snowflake can tag a model but not a model version, so the `MODEL_LIFECYCLE_STATE` tag on the model mirrors its default version. The tag’s allowed values match `SNOWFLAKE.TAGS.CERTIFICATION_STATUS`.
- **The gate is a control, not a report.** Transitions follow a fixed state machine (`DRAFT` → `TO BE REVIEWED` → `IN REVIEW` → `CERTIFIED`), each needs a rationale, `CERTIFIED` needs the risk tier’s evidence (`HIGH`: card, explainability, lineage, fairness; `MEDIUM` drops fairness; `LOW` needs a card), and the role that owns the model can’t certify it; if the owner can’t be read, certification is refused rather than allowed. Only the approver role can record `CERTIFIED` or `REJECTED`, so naming another role the owner holds, such as `PUBLIC`, doesn’t get around four-eyes. `MODEL_APPROVALS` is append-only: a reversal is a new row, never an edit.
- **Two roles, one write path.** `COOKBOOK_MODEL_GOVERNANCE_ADMIN` owns the store, the demo model, and the `RECORD_TRANSITION` procedure, and collects evidence. `COOKBOOK_MODEL_GOVERNANCE_APPROVER` can read every governance table and call that procedure, and nothing else, so there is no SQL path around the rules. The procedure runs with its owner’s rights for exactly that reason: the approver records a decision without holding any write privilege. It checks every rule again, writes the state change and its trail row in one transaction conditioned on the state it read, and mirrors the tag after the commit, reporting a tag failure without undoing the decision. The approver isn’t granted to the admin role, so the owner can’t inherit it. The owner role can still write the tables directly, so keep owners out of approval sessions.

## Prerequisites

| Requirement | Notes |
| --- | --- |
| `ACCOUNTADMIN` | For `sql/01_setup.sql` and `sql/99_teardown.sql`. Setup creates both roles and grants them to you; it changes no account-level privileges or parameters. Everything else runs as the recipe roles. |
| Enterprise Edition | Object tagging. |
| Python 3.11+ locally | `python -m venv .venv && source .venv/bin/activate && pip install -e ".[demo,app]"` from the recipe folder. `demo` adds XGBoost and scikit-learn for the seed model, and `app` adds Streamlit for the console. `pyproject.toml` pins every dependency, including `snowflake-ml-python` 2.11.0. |
| A Snowflake connection for your own user | Scripts and the notebook use `SNOWFLAKE_DEFAULT_CONNECTION_NAME` or your default connection, or `--connection <name>`. They switch to `governance.role` from the config, so your default role doesn’t matter. |
| Optional: compute pool `SYSTEM_COMPUTE_POOL_CPU` | Only to deploy the console to Streamlit in Snowflake on the container runtime. |

Expand

Show lessSee more

## Quickstart

Run everything from the `model-governance` folder. Object names are fixed; you can change the warehouse size in `sql/01_setup.sql`, and every value in `governance_config.yml` except the `governance` database, schema, and role.

1. [sql/01\_setup.sql](/developer-guide/snowflake-ml-cookbook/model-governance/code#label-cookbook-model-governance-sql-01-setup-sql) (`snow sql -f sql/01_setup.sql`) as `ACCOUNTADMIN`: roles, warehouse, database, the `GOVERNANCE` store, and the empty `DEMO` schema.
2. [scripts/seed\_demo\_model.py](/developer-guide/snowflake-ml-cookbook/model-governance/code#label-cookbook-model-governance-scripts-seed-demo-model-py) (`python scripts/seed_demo_model.py`): a synthetic lending dataset, a view over it, an XGBoost model logged with explainability, a scored table, and an experiment run, all in `DEMO` (one to two minutes). Skip this and edit `model` and `scored_data` in the config to govern your own model instead; grant the approver `USAGE` on that model’s schema and the model.
3. [notebooks/01\_governance\_walkthrough.ipynb](/developer-guide/snowflake-ml-cookbook/model-governance/code#label-cookbook-model-governance-notebooks-01-governance-walkthrough-ipynb): run every cell from the `notebooks` folder. It registers the version, collects each kind of evidence, writes an evidence pack, shows the refusals, then certifies as the approver.

   Or run the same flow from the command line with [scripts/govern\_model.py](/developer-guide/snowflake-ml-cookbook/model-governance/code#label-cookbook-model-governance-scripts-govern-model-py) and [scripts/check\_promotion.py](/developer-guide/snowflake-ml-cookbook/model-governance/code#label-cookbook-model-governance-scripts-check-promotion-py):

   Copy code

   ```
   python scripts/govern_model.py
   python scripts/govern_model.py --transition "TO BE REVIEWED" --rationale "Feature set frozen"
   python scripts/govern_model.py --transition "IN REVIEW" --rationale "Reviewer assigned"
   python scripts/govern_model.py --role COOKBOOK_MODEL_GOVERNANCE_APPROVER --evidence-only \
     --transition CERTIFIED --rationale "Model risk review passed"
   python scripts/check_promotion.py; echo "exit=$?"
   ```

   The approver’s step passes `--evidence-only` because the approver reads evidence but can’t write it; the steps before it collect evidence as the owner role.
4. Optional: the console. [scripts/reset\_demo.py](/developer-guide/snowflake-ml-cookbook/model-governance/code#label-cookbook-model-governance-scripts-reset-demo-py) (`python scripts/reset_demo.py`) puts the demo version at `IN REVIEW` and adds four illustrative versions to the review queue; then run `streamlit run app/streamlit_app.py`. [app/README.md](/developer-guide/snowflake-ml-cookbook/model-governance/code#label-cookbook-model-governance-app-readme-md) has a demo path through it.
5. Run the queries in [Verify](#verify).
6. [sql/99\_teardown.sql](/developer-guide/snowflake-ml-cookbook/model-governance/code#label-cookbook-model-governance-sql-99-teardown-sql) (`snow sql -f sql/99_teardown.sql`) as `ACCOUNTADMIN`.

## Walkthrough

### Setup (`sql/01_setup.sql`)

Copy code

```
GRANT ROLE IDENTIFIER($cookbook_role) TO USER IDENTIFIER($me);
GRANT ROLE IDENTIFIER($cookbook_approver) TO USER IDENTIFIER($me);
GRANT OWNERSHIP ON DATABASE IDENTIFIER($cookbook_db) TO ROLE IDENTIFIER($cookbook_role) COPY CURRENT GRANTS;
...
GRANT SELECT ON ALL TABLES IN SCHEMA IDENTIFIER($gov_schema) TO ROLE IDENTIFIER($cookbook_approver);
CREATE OR REPLACE PROCEDURE RECORD_TRANSITION(P_MODEL_FQN VARCHAR, ..., P_MIRROR_TAG BOOLEAN)
  RETURNS VARIANT LANGUAGE SQL EXECUTE AS OWNER AS $$ ... $$;
GRANT USAGE ON PROCEDURE RECORD_TRANSITION(VARCHAR, VARCHAR, VARCHAR, VARCHAR, VARCHAR, VARCHAR, BOOLEAN, BOOLEAN)
  TO ROLE IDENTIFIER($cookbook_approver);
```

The tables use `CREATE TABLE IF NOT EXISTS`, never `CREATE OR REPLACE`, so rerunning setup never drops evidence. The approver gets `SELECT` on every governance table and `USAGE` on `RECORD_TRANSITION`, and no privilege that writes. Inside an owner’s-rights procedure `CURRENT_ROLE()` returns the owner’s role, so the caller passes its role and the procedure checks that the calling user holds it. Setup also grants both roles to `SYSADMIN` so that `ACCOUNTADMIN` can drop what they own at teardown; as a result, anyone who holds `SYSADMIN` or `ACCOUNTADMIN` holds both roles.

### Logging a model that can be governed (`scripts/seed_demo_model.py`)

Copy code

```
mv = reg.log_model(
    model, model_name=MODEL_NAME, version_name=MODEL_VERSION,
    sample_input_data=curated.select(*FEATURES).limit(200),   # a Snowpark DataFrame
    metrics=metrics,
    options={"enable_explainability": True},
)
```

Two logging choices make a model easier to govern later. A Snowpark DataFrame as `sample_input_data` is what populates `ModelVersion.lineage()`, the model-to-source hop of the provenance snapshot. `enable_explainability` makes the `EXPLAIN` function explicit rather than depending on the model flavor’s default. The seed also grants the approver `USAGE` on the model, because the four-eyes check reads the model’s owner.

### Collecting evidence (notebook steps 1 to 5)

Copy code

```
state = register(session, cfg)                        # DRAFT, first row of the trail
explainability = compute_explanations(session, cfg, gaps)
lineage = capture_lineage(session, cfg, gaps)
fairness = evaluate_fairness(session, cfg, gaps)
card = build_card(session, cfg, gaps, explainability=explainability,
                  lineage=lineage, fairness=fairness, governance_state=...)
html, path = render_evidence_pack(session, cfg, card, output_path="evidence_pack.html")
```

`collect_evidence(session, cfg)` runs all of these in one call, which is what `govern_model.py` does. Each collector reports what it couldn’t collect to the `GapTracker`, and the card records those gaps rather than omitting the section. Recollecting increments `CARD_VERSION`; it never overwrites a card. `docs/sample/` (in [model-governance.zip](/static/samples/snowflake-ml-cookbook/model-governance.zip)) holds a pack generated from the demo model.

The demo data shows why one metric isn’t enough: the seeded model’s accuracy is roughly equal across regions, because defaults are rare and predicting “no default” scores well everywhere, while its true positive rate for `WEST` is around a quarter of the reference region’s.

### The approval gate (notebook steps 6 and 7)

Copy code

```
transition(session, cfg, CERTIFIED, "skipping review")    # refused: illegal jump
transition(session, cfg, "TO BE REVIEWED", "")            # refused: no rationale
...
transition(session, cfg, CERTIFIED, "self-approving")     # refused: four-eyes, owner role

session.sql("USE ROLE COOKBOOK_MODEL_GOVERNANCE_APPROVER").collect()
session.sql("USE SECONDARY ROLES NONE").collect()
transition(session, cfg, CERTIFIED, "Model risk review passed. ...", evidence_ref=str(path))
```

The refusals are the point, so the notebook runs them first. Each `transition` call checks the rules in Python for a clear error, then calls `RECORD_TRANSITION`, which checks them again and records the decision. `USE SECONDARY ROLES NONE` matters: Snowflake activates all of a user’s granted roles by default, so without it the approver session would also carry the admin role’s privileges, including `DELETE` on the evidence tables.

### The CI gate (`scripts/check_promotion.py`)

Copy code

```
- name: Governance gate
  run: python scripts/check_promotion.py
  env:
    ML_GOVERNANCE_CONFIG: projects/credit_risk/governance_config.yml
```

`check_promotion.py` exits non-zero unless the version is `CERTIFIED` with the risk tier’s evidence present. Put it immediately before any step that points serving traffic at a model. There is no `--force` flag, so bypassing the gate requires a reviewable change to the workflow.

### The console (`app/`)

A Streamlit app over the same store: an overview of the process, a portfolio of every registered version, a review queue where decisions are recorded, and a per-version view of all collected evidence. It enforces nothing itself; decisions call the same `transition` function, so the same refusals apply and are shown. `docs/RESOURCE_INVENTORY.md` (in [model-governance.zip](/static/samples/snowflake-ml-cookbook/model-governance.zip)) lists every object the recipe and the console create.

## Verify

- `sql/01_setup.sql` ends with a row showing `COOKBOOK_MODEL_GOVERNANCE_ADMIN`, `COOKBOOK_MODEL_GOVERNANCE_WH`, and `COOKBOOK_MODEL_GOVERNANCE`.
- `seed_demo_model.py` prints `functions:` including `EXPLAIN`, and `upstream lineage nodes: 1`.
- Notebook step 5 (or `govern_model.py`) reports card completeness `100%` and no gaps. Step 6 prints three refusals: illegal transition, no rationale, and four-eyes. Step 7 prints `state: CERTIFIED` and `promotable: True`.
- `python scripts/check_promotion.py` prints `PASS` and exits 0.
- In SQL, as `COOKBOOK_MODEL_GOVERNANCE_ADMIN` on `COOKBOOK_MODEL_GOVERNANCE_WH`:

  Copy code

  ```
  SELECT LIFECYCLE_STATE, HAS_EXPLAINABILITY, HAS_LINEAGE, HAS_FAIRNESS, CARD_COMPLETENESS
  FROM COOKBOOK_MODEL_GOVERNANCE.GOVERNANCE.V_MODEL_GOVERNANCE_STATUS
  WHERE MODEL_FQN = 'COOKBOOK_MODEL_GOVERNANCE.DEMO.CREDIT_DEFAULT_MODEL';

  SELECT SYSTEM$GET_TAG('COOKBOOK_MODEL_GOVERNANCE.GOVERNANCE.MODEL_LIFECYCLE_STATE',
                        'COOKBOOK_MODEL_GOVERNANCE.DEMO.CREDIT_DEFAULT_MODEL', 'MODEL');

  SELECT TO_STATE, ACTOR_ROLE
  FROM COOKBOOK_MODEL_GOVERNANCE.GOVERNANCE.MODEL_APPROVALS
  WHERE MODEL_FQN = 'COOKBOOK_MODEL_GOVERNANCE.DEMO.CREDIT_DEFAULT_MODEL'
  ORDER BY RECORDED_AT;
  ```

  The first returns `CERTIFIED`, `TRUE`, `TRUE`, `TRUE`, `1`. The second returns `CERTIFIED`. The third returns four rows, with `CERTIFIED` recorded by `COOKBOOK_MODEL_GOVERNANCE_APPROVER` and the earlier transitions by `COOKBOOK_MODEL_GOVERNANCE_ADMIN`. Every later decision adds a row, so after `reset_demo.py` and another certification it returns six.
- As the approver with secondary roles off, `DELETE FROM COOKBOOK_MODEL_GOVERNANCE.GOVERNANCE.MODEL_APPROVALS` and `UPDATE COOKBOOK_MODEL_GOVERNANCE.GOVERNANCE.MODEL_INVENTORY SET LIFECYCLE_STATE = 'CERTIFIED'` both fail with an insufficient privileges error.

`tests/run_all.sh <connection>` automates all of this (44 assertions, 10 to 20 minutes). It runs teardown and setup itself, so the connection must be able to use `ACCOUNTADMIN`, and you should point it only at a sandbox account. Run the Python tests on their own only in the suite’s order: `tests/test_state.py` expects a freshly registered `DRAFT` version, and `tests/test_certify.py` runs after it. `tests/test_policy.py` needs no connection and runs anywhere.

## Gotchas

| Symptom | Cause | Fix |
| --- | --- | --- |
| Certifying as the admin role fails with “four-eyes policy” | Expected: that role owns the model | Certify as `COOKBOOK_MODEL_GOVERNANCE_APPROVER` (`--role` on `govern_model.py`, notebook step 7, or the console’s role switcher) |
| Certification fails with missing evidence | The risk tier requires evidence that wasn’t collected, for example no `scored_data` for a `HIGH` model | Collect it, or lower `risk_tier` if the tier was wrong; `--allow-incomplete-evidence` exists only to demonstrate the failure path, and its trail row’s rationale starts with `[EVIDENCE OVERRIDE: missing ...]` |
| The approver can still delete evidence | Secondary roles: the session also holds the admin role | `USE SECONDARY ROLES NONE` in approval sessions; grant the approver role to people who hold nothing broader |
| Four-eyes passes for a user who owns the model | The check compares roles, not users | Grant the approver role to different people from the model owners |
| Certifying or rejecting fails with “approver policy” | Only roles in the approver allowlist can record those decisions | Act as `COOKBOOK_MODEL_GOVERNANCE_APPROVER`; to add a reviewer role, add it to `approval.approver_roles` and to the allowlist in `RECORD_TRANSITION` |
| No explainability section; a gap says there is no `EXPLAIN` function | The version was logged without explainability | Log with `options={"enable_explainability": True}` |
| Provenance has no model-to-source edge | The version was logged with a pandas DataFrame as `sample_input_data` | Log with a Snowpark DataFrame |
| `explain` fails creating a temporary stage | The session has no current database | `ensure_context(session, db, schema)`, as the notebook does |
| The approver can’t see a model you configured, or certification fails with “the model’s owner role can’t be determined” | It lacks `USAGE` on that model’s schema and the model | Grant both to `COOKBOOK_MODEL_GOVERNANCE_APPROVER` |
| `govern_model.py --role COOKBOOK_MODEL_GOVERNANCE_APPROVER` fails with insufficient privileges on `MODEL_CARDS` | Without `--evidence-only` it collects evidence first, and the approver can’t write evidence | Add `--evidence-only`, or collect as the owner role first |
| A decision fails with “the state changed … while this transition ran” | Another decision on the same version committed first | Read the state again and retry; nothing was recorded |
| `warning: lifecycle tag not mirrored onto the model` | `RECORD_TRANSITION` runs as the admin role, which can’t tag a model it doesn’t own | Grant `APPLY TAG ON ACCOUNT` to `COOKBOOK_MODEL_GOVERNANCE_ADMIN`, or set `mirror_state_tag: false`; the decision is recorded either way |
| In the deployed console, decisions aren’t recorded as the approver | Streamlit in Snowflake runs queries with the app owner’s rights by default, so the session acts as the owner role, not the viewer’s | Deploy as the admin role and use the deployed app to read evidence; record approvals from a local console, the CLI, or the notebook |
| Reseeding breaks the approver’s access to the model | `--teardown` dropped the `DEMO` schema and its grants | Reseed with `seed_demo_model.py`, which regrants `USAGE` |

Expand

Show lessSee more

## Teardown

Run `sql/99_teardown.sql` as `ACCOUNTADMIN`. It drops the database, which removes the governance store (its tables, tags, and `RECORD_TRANSITION`), the demo model and its versions, the experiment, and a deployed console or model monitor in the recipe’s schemas. Then it drops the warehouse and both roles. Setup changes no account-level privileges or parameters, so there is nothing else to restore. Every name comes from the script’s `SET` block. It ends with `SHOW` statements: the database, warehouse, and role checks should return no rows, and no tag row should be in `COOKBOOK_MODEL_GOVERNANCE`.

Teardown destroys the approval trail. Export an evidence pack first (`python scripts/govern_model.py --evidence-only`) if the records still matter. `python scripts/seed_demo_model.py --teardown` removes only the `DEMO` schema, if you want to keep the store and govern your own model.

## Adapt this recipe

Keep these, so a customized version keeps the recipe’s security model:

- Least privilege: `ACCOUNTADMIN` only for `sql/01_setup.sql` and `sql/99_teardown.sql`; everything else runs as the recipe’s two roles.
- Separation of duties: it holds only when different people hold the owner and approver roles. Setup grants both roles to you so one person can run the demo; don’t copy that grant. The approver role is never granted to the owner role, approval sessions run with `USE SECONDARY ROLES NONE`, and the approver has no write privilege on any governance table: it records decisions only through `RECORD_TRANSITION`. In production, don’t grant the approver role to `SYSADMIN` as setup does for the demo, so administrators don’t inherit both roles.
- `RECORD_TRANSITION` keeps every check and its owner’s rights. With caller’s rights the approver would need write privileges, which would reopen a path around the checks. Its approver allowlist stays: without it, any role the caller holds, including `PUBLIC`, could record a decision.
- An append-only trail: `MODEL_APPROVALS` only gets inserts, and recollecting evidence adds a card version instead of overwriting one.
- The gate stays a control: `check_promotion.py` has no override flag, and it runs before any step that points serving traffic at a model.
- No grants to `PUBLIC`. Queries and DML use bind parameters; the few DDL and `SHOW` statements that can’t bind check their values against fixed lists or an identifier allowlist first.

Change these to fit your use case:

- The model: point `model` and `scored_data` in `governance_config.yml` at your own registered model and scored table, and grant the approver `USAGE` on that model’s schema and the model. To mirror the tag onto a model the admin role doesn’t own, grant `APPLY TAG ON ACCOUNT` to that role, or set `mirror_state_tag: false`.
- Risk tiers and the evidence each requires, in `REQUIRED_EVIDENCE` in `ml_governance/config.py` and the matching block in `RECORD_TRANSITION`; `tests/test_policy.py` fails if the two differ.
- Segment columns and the reference segment, under `scored_data` in the config.
- Who holds the approver role: map it to your model risk reviewers, never to model owners. To add a reviewer role, list it in `approval.approver_roles` and in the allowlist in `RECORD_TRANSITION`; `tests/test_policy.py` fails if the two differ. Four-eyes compares roles; if reviewers must also differ by person, add a check that refuses `CURRENT_USER()` when it’s the user who registered the version.
- The warehouse size.

To have a coding agent adapt it:

```
Adapt the model-governance recipe in model-governance/ (unzipped from model-governance.zip) to govern <describe your model>.
Read README.md first. Keep everything the "Adapt this recipe" section says to keep.
Change only governance_config.yml, the risk-tier evidence rules, and role membership.
Show me each changed file before you run anything, then run the recipe's Verify steps.
```

## Run it with a coding agent

```
Run the recipe in model-governance/ (unzipped from model-governance.zip) against my current Snowflake
connection. Enable the bundled machine-learning, lineage, and data-governance skills and
use them for follow-up questions about logging models, lineage, and tagging; this recipe
does not repeat what those skills cover.

1. Run SELECT CURRENT_ACCOUNT(), CURRENT_REGION(), CURRENT_ROLE(), CURRENT_WAREHOUSE(); and
   show me the result. Stop if it fails.
2. Tell me that sql/01_setup.sql creates two roles, an XSMALL warehouse, and a database named
   COOKBOOK_MODEL_GOVERNANCE*, grants both roles to me, and creates RECORD_TRANSITION, an
   owner's-rights procedure that is the approver's only write path. It changes no account-level
   privileges or parameters. Wait for my yes, then run it from the recipe folder with
   snow sql -f and report the last row.
3. Create a virtual environment, pip install -e ".[demo,app]", and run
   python scripts/seed_demo_model.py. Report the functions and the upstream lineage count.
4. Run notebooks/01_governance_walkthrough.ipynb from the notebooks folder, cell by cell.
   Report the card completeness and gaps, each refusal in step 6, and the state and
   promotable result in step 7.
5. Run python scripts/check_promotion.py and report its output and exit code. Then run the SQL
   queries under Verify in the README and report the results.
6. When I say so, run sql/99_teardown.sql and show that the database, warehouse, and role SHOWs at the end return no rows.
Never drop or alter objects that do not start with COOKBOOK_.
```

## Related skills

- `machine-learning` (bundled): training, logging, deploying, and monitoring models on Snowflake, including Model Registry explainability and lineage. This recipe governs a model after it is logged; use the skill to build the model or set up its model monitor.
- `lineage` (bundled): tracing upstream and downstream dependencies with `GET_LINEAGE`. This recipe snapshots one model’s upstream chain; use the skill for impact analysis and ad hoc tracing.
- `data-governance` (bundled): tags, `CERTIFICATION_STATUS`, policies, and access audits. This recipe applies one lifecycle tag to models; use the skill for the rest of the account.

## References

- [Snowflake Model Registry](/developer-guide/snowflake-ml/model-registry/overview)
- [Model explainability](/developer-guide/snowflake-ml/model-registry/model-explainability)
- [Run an experiment to compare and select models](/developer-guide/snowflake-ml/experiments)
- [GET\_LINEAGE (SNOWFLAKE.CORE)](/sql-reference/functions/get_lineage-snowflake-core)
- [Introduction to object tagging](/user-guide/object-tagging/introduction)
- [Model monitoring with ML Observability](/developer-guide/snowflake-ml/model-registry/model-observability)
- [Runtime environments for Streamlit apps](/developer-guide/streamlit/app-development/runtime-environments)
- [USE SECONDARY ROLES](/sql-reference/sql/use-secondary-roles)
