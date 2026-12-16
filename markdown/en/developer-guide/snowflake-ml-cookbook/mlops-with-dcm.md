# MLOps CI/CD with DCM Projects

Deploy ML training and inference pipelines as code with DCM Projects, and promote the same definitions from DEV to STAGE to PROD with GitHub Actions and OIDC.

|  |  |
| --- | --- |
| Stage | Operate, Build |
| Topics | Snowflake ML |
| Status | GA |
| Time to complete | 1h |
| Edition | Enterprise Edition or higher |
| Regions | Any region with Snowpark Container Services |
| Privileges | ACCOUNTADMIN for sql/01\_setup.sql, sql/02\_environment.sql, sql/05\_cicd.sql, and sql/99\_teardown.sql; the DEV pipeline deploys and runs as COOKBOOK\_MLOPS\_WITH\_DCM\_ROLE, STAGE and PROD as their deployer roles |
| Related skills | `dcm` (bundled with Cortex Code), `machine-learning` (bundled with Cortex Code), `snowflake-tasks` (bundled with Cortex Code), `ci-cd` (bundled with Cortex Code), `deploy-to-spcs` (bundled with Cortex Code) |
| Last verified | 2026-12-09 |
| Authors | Allie Feras |
| Code | [View all files](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code) or download [mlops-with-dcm.zip](/static/samples/snowflake-ml-cookbook/mlops-with-dcm.zip), which includes this page as `README.md`. Teardown: [sql/99\_teardown.sql](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-99-teardown-sql) |

Expand

Show lessSee more

This recipe is a reference implementation: review the code and adapt it to your environment before production use.

Deploy a training pipeline (Feature Store, hyperparameter tuning, evaluation) and an inference pipeline (an inference service and model monitoring) as code with DCM Projects, and promote the same definitions from DEV to STAGE to PROD with GitHub Actions.

## When to use this

- Several people change an ML pipeline, and you want every change reviewed in Git and deployed the same way to every environment.
- You need DEV, STAGE, and PROD copies of the pipeline that differ only in names and sizes, not in hand-applied DDL.
- You want the pipelines’ task graphs and code to be deployed, altered, and dropped together, with a plan you can read before each deploy.
- Your CI/CD system should sign in to Snowflake without a stored password, key, or token.

When not to use it:

- You only need scheduled retraining with a promotion gate in one environment. See [Scheduled retraining with a task graph and a quality gate](/developer-guide/snowflake-ml-cookbook/ml-pipeline-orchestration).
- You need training or tuning to scale across nodes. This recipe trains on one node; see [Distributed training as a multi-node ML Job](/developer-guide/snowflake-ml-cookbook/distributed-training) and [Parallel hyperparameter tuning as a multi-node ML Job](/developer-guide/snowflake-ml-cookbook/hyperparameter-tuning).
- Promotion must wait for a human approval or for model risk evidence. This recipe promotes on merge; add an approval workflow on top of it.
- You are deploying a Cortex Agent rather than a model. See [Agent CI/CD with dbt](/developer-guide/cortex-ai-cookbook/agent-ci-cd-with-dbt).

## How it works

[![Diagram: How it works](/static/images/snowflake-ml-cookbook/mlops-with-dcm/diagram-175c80e1.svg)](/static/images/snowflake-ml-cookbook/mlops-with-dcm/diagram-175c80e1.svg)

- **Setup scripts prepare an environment; DCM deploys the pipelines.** Plain SQL scripts create each environment’s warehouse, database, `DATA` and `PIPELINE` schemas, job stage, synthetic source data, and the `EXAMPLE_FEATURES` feature view. The one DCM project, `app/ml_pipeline`, defines a Code Bundle built from `assets/` and the two task graphs that run it, and `snow dcm plan` shows exactly what each deploy will create, alter, or drop.
- **One definition, many environments.** Every name in the definitions is a template, `{{env_prefix}}{{env_suffix}}`. Each manifest target (DEV, STAGE, PROD) picks a templating configuration that sets the suffix, and points at its own DCM project object and owner role. Promoting is deploying the same commit to the next target.
- **Two pipelines, joined by the registry.** The training and inference pipelines are separate task graphs, so you can retrain without redeploying and redeploy or rescore without retraining. The only handoff is the model’s default version in the Model Registry: training sets it, and inference serves it.
- **Training pipeline.** `prepare_data` builds versioned train and test datasets from the `EXAMPLE_FEATURES` feature view. `training` runs as a single-node ML Job and tunes XGBoost with `snowflake.ml.modeling.tune`, running trials in parallel across the node’s cores, and logs the best model to the registry. To scale training across nodes, see [Distributed training as a multi-node ML Job](/developer-guide/snowflake-ml-cookbook/distributed-training). `evaluate` runs the `evaluate.ipynb` notebook to record metrics and SHAP explanations and set the default version. Steps pass values with task return values.
- **Inference pipeline.** `inference_pipeline` (the root task, running `deploy_service.py`) serves the default version from Snowpark Container Services, and `monitor_model` scores it, writes an inference log, and creates a model monitor.
- **Notifications.** Each graph has a finalizer, `notify_training` or `notify_inference`, that sends an email when the graph finishes.
- **Security model.** Each environment has its own owner role: `COOKBOOK_MLOPS_WITH_DCM_ROLE` for DEV and one deployer role each for STAGE and PROD. A role can deploy only to the DCM project objects it owns and can use only its environment’s compute pools. Compute pools, the email integration, and each environment’s database and warehouse are created by `ACCOUNTADMIN` outside DCM and handed over, so no deploy role holds `CREATE COMPUTE POOL`, `CREATE INTEGRATION`, `CREATE DATABASE`, or `CREATE WAREHOUSE`. GitHub Actions signs in as a service user with workload identity federation: the GitHub OIDC token’s subject must name the repository and GitHub environment, the user has no password or key, and a network policy limits it to GitHub-hosted runner addresses. The inference service has no public endpoint, so no role needs `BIND SERVICE ENDPOINT`.

## Prerequisites

| Requirement | Notes |
| --- | --- |
| Snowflake account | Enterprise edition or higher, in a region with Snowpark Container Services. |
| `ACCOUNTADMIN` | For `sql/01_setup.sql`, `sql/02_environment.sql`, `sql/05_cicd.sql`, and `sql/99_teardown.sql`. |
| Snowflake CLI | Version 3.24 or later, with a connection for your user. `snow dcm` deploys the pipeline. |
| Verified email address | Optional. Needed only for the completion email; verify it in Snowsight under your profile. |
| GitHub repository | Optional. Needed only for STAGE and PROD. GitHub environments named `STAGE` and `PROD`, each with a `SNOWFLAKE_ACCOUNT` secret. |

Expand

Show lessSee more

## Quickstart

1. Run [`sql/01_setup.sql`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-01-setup-sql). Copy the `ACCOUNT_IDENTIFIER` it prints into `account_identifier` in [`app/ml_pipeline/manifest.yml`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-app-ml-pipeline-manifest-yml).
2. Run [`sql/02_environment.sql`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-02-environment-sql) to create the DEV database, warehouse, source data, and feature view.
3. Deploy the pipeline:

   Copy code

   ```
   cd app/ml_pipeline
   snow dcm deploy --target DEV --role COOKBOOK_MLOPS_WITH_DCM_ROLE --warehouse COOKBOOK_MLOPS_WITH_DCM_WH
   ```

   Add `-D "notification_email=you@example.com"` with your verified address to get the completion emails.
4. Run [`sql/03_run_training.sql`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-03-run-training-sql), then [`sql/04_run_inference.sql`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-04-run-inference-sql). Each runs one task graph and waits for it to finish.
5. Optional: run [`sql/05_cicd.sql`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-05-cicd-sql), run `sql/02_environment.sql` with `ENV` set to `STAGE` and then `PROD`, and add [`ci/github/deploy-dcm.yml`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-ci-github-deploy-dcm-yml) to your repository for STAGE and PROD.
6. Run the queries in [Verify](#verify), then [`sql/99_teardown.sql`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-99-teardown-sql).

## Walkthrough

### 1. Create the account objects and the DCM project object

[`sql/01_setup.sql`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-01-setup-sql) runs its first section as `ACCOUNTADMIN`: the recipe role, a small warehouse for setup and deploy sessions, the two DEV compute pools, the email integration, and the `COOKBOOK_MLOPS_WITH_DCM` database. The role gets one account privilege, for the task graphs:

Copy code

```
GRANT EXECUTE TASK ON ACCOUNT TO ROLE IDENTIFIER($ROLE_NAME);
```

The rest runs as the recipe role and creates the DEV DCM project object for the ML pipeline. A DCM project object is the deploy target: it records each deployment and owns the objects the deployment manages.

Copy code

```
CREATE DCM PROJECT IF NOT EXISTS IDENTIFIER($PROJECT_ML);  -- ...PROJECTS.ML_PIPELINE_DEV
```

### 2. Create the environment and its data

[`sql/02_environment.sql`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-02-environment-sql) runs as `ACCOUNTADMIN`. It creates the warehouse `COOKBOOK_MLOPS_WITH_DCM_WH_DEV`, the database `COOKBOOK_MLOPS_WITH_DCM_DEV` with its `DATA` and `PIPELINE` schemas, the job stage, and the source table. It then fills the table with 369,245 rows of synthetic loans, and runs an anonymous Python procedure from the `PIPELINE` schema. That procedure creates the Feature Store and registers the `EXAMPLE_FEATURES` feature view with a daily refresh:

Copy code

```
SET ENV = 'DEV';
...
USE SCHEMA IDENTIFIER($PIPELINE);
WITH CREATE_EXAMPLE_FEATURES AS PROCEDURE () ...
CALL CREATE_EXAMPLE_FEATURES();
```

Its last section transfers ownership of every object, the schemas, the database, and the warehouse to the environment’s owner role (`COOKBOOK_MLOPS_WITH_DCM_ROLE` for DEV, the deployer role for STAGE and PROD), so no deploy role holds `CREATE DATABASE` or `CREATE WAREHOUSE`:

Copy code

```
GRANT OWNERSHIP ON ALL SCHEMAS IN DATABASE IDENTIFIER($ENV_DB) TO ROLE IDENTIFIER($OWNER_ROLE) COPY CURRENT GRANTS;
GRANT OWNERSHIP ON DATABASE  IDENTIFIER($ENV_DB) TO ROLE IDENTIFIER($OWNER_ROLE) COPY CURRENT GRANTS;
GRANT OWNERSHIP ON WAREHOUSE IDENTIFIER($ENV_WH) TO ROLE IDENTIFIER($OWNER_ROLE) COPY CURRENT GRANTS;
```

Every name follows from `ENV`, so the same script creates STAGE and PROD later. Rerunning it replaces the data and the feature view.

### 3. Read the manifest

`app/ml_pipeline/manifest.yml` maps each target to a DCM project object, its owner role, and a templating configuration:

Copy code

```
targets:
  DEV:
    account_identifier: MYORG-MYACCOUNT
    project_name: COOKBOOK_MLOPS_WITH_DCM.PROJECTS.ML_PIPELINE_DEV
    project_owner: COOKBOOK_MLOPS_WITH_DCM_ROLE
    templating_config: DEV
templating:
  defaults:
    env_prefix: "COOKBOOK_MLOPS_WITH_DCM"
  configurations:
    DEV:
      env_suffix: "_DEV"
```

The definitions under `sources/definitions/` use these values, so `{{ env_prefix }}{{ env_suffix }}.PIPELINE` becomes `COOKBOOK_MLOPS_WITH_DCM_DEV.PIPELINE` for DEV and `COOKBOOK_MLOPS_WITH_DCM_PROD.PIPELINE` for PROD. These are the names `sql/02_environment.sql` creates.

### 4. Deploy the pipelines

The definitions are split by pipeline:

- [`code_bundle.yml`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-app-ml-pipeline-sources-definitions-code-bundle-yml) defines the Code Bundle from the project’s `assets/` folder.
- [`training_pipeline.yml`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-app-ml-pipeline-sources-definitions-training-pipeline-yml) defines `train_pipeline` → `training` → `evaluate` and the `notify_training` finalizer.
- [`inference_pipeline.yml`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-app-ml-pipeline-sources-definitions-inference-pipeline-yml) defines `inference_pipeline` → `monitor_model` and the `notify_inference` finalizer.

One deploy creates both graphs. A task’s `specification` says where it runs: a warehouse for the light steps, or a compute pool for training and the notebook:

Copy code

```
- resource: task
  name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.training'
  predecessors:
    - '{{ env_prefix }}{{ env_suffix }}.PIPELINE.train_pipeline'
  definition:
    type: code_bundle
    name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.mlops_pipeline'
    entrypoint: training.py
    specification:
      bundle:
        type: ml
        compute_type: compute_pool
        compute_options:
          compute_pool: '{{ env_prefix }}_CPU{{ env_suffix }}'
```

Copy code

```
cd app/ml_pipeline
snow dcm plan   --target DEV --role COOKBOOK_MLOPS_WITH_DCM_ROLE --warehouse COOKBOOK_MLOPS_WITH_DCM_WH
snow dcm deploy --target DEV --role COOKBOOK_MLOPS_WITH_DCM_ROLE --warehouse COOKBOOK_MLOPS_WITH_DCM_WH \
  -D "notification_email=you@example.com"
```

When `notification_email` is empty (the default), both finalizers return without sending email.

### 5. Run training, then inference

[`sql/03_run_training.sql`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-03-run-training-sql) and [`sql/04_run_inference.sql`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-04-run-inference-sql) each run one graph synchronously and list the status of each task in that run:

Copy code

```
EXECUTE TASK IDENTIFIER($ROOT_TASK) AWAIT;  -- TRAIN_PIPELINE, then INFERENCE_PIPELINE
```

Within the training pipeline, the steps hand values to each other with task return values: `prepare_data` returns the dataset version, and `training` reads it with `TaskContext.get_predecessor_return_value()` and returns the model version it registered. The inference pipeline takes nothing from the training run. It reads the registry’s default version, so it serves whichever version `evaluate` last promoted. Run training at least once before inference.

### 6. Add STAGE and PROD

[`sql/05_cicd.sql`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-05-cicd-sql) creates, for each of STAGE and PROD, two compute pools, the ML pipeline DCM project object, a deployer role that owns it, and a service user. Then run `sql/02_environment.sql` with `ENV = 'STAGE'` and `ENV = 'PROD'` (with `WH_SIZE = 'SMALL'` for PROD); each environment is handed to its deployer role. Set `GITHUB_REPO` to your repository’s `owner/name` first. The user trusts only GitHub’s OIDC tokens for that repository and environment:

Copy code

```
CREATE USER IF NOT EXISTS IDENTIFIER($PROD_USER)
  TYPE = SERVICE
  WORKLOAD_IDENTITY = (
    TYPE = OIDC
    ISSUER = 'https://token.actions.githubusercontent.com'
    SUBJECT = $PROD_SUBJECT   -- repo:<owner>/<name>:environment:PROD
  )
  DEFAULT_ROLE = $PROD_ROLE;
ALTER USER IDENTIFIER($PROD_USER) SET NETWORK_POLICY = $NET_POLICY;
```

Copy [`ci/github/deploy-dcm.yml`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-ci-github-deploy-dcm-yml) to `.github/workflows/` and put `app/` at the repository root. A push to any branch other than `main` deploys to STAGE, and a push to `main` deploys to PROD. Each job runs `snow dcm plan` and then `snow dcm deploy` for `app/ml_pipeline`, which updates both pipelines. It doesn’t run them. The workflow doesn’t create environments or data; the setup scripts do that once per environment.

## Verify

Run these as `COOKBOOK_MLOPS_WITH_DCM_ROLE` after `sql/03_run_training.sql` and `sql/04_run_inference.sql`.

Copy code

```
USE ROLE COOKBOOK_MLOPS_WITH_DCM_ROLE;
USE WAREHOUSE COOKBOOK_MLOPS_WITH_DCM_WH_DEV;
USE SCHEMA COOKBOOK_MLOPS_WITH_DCM_DEV.PIPELINE;

-- 1a. Every task in the latest training run succeeded. Expect 4 rows, all SUCCEEDED.
SELECT NAME, STATE, ERROR_MESSAGE
FROM TABLE(INFORMATION_SCHEMA.TASK_HISTORY(RESULT_LIMIT => 1000))
WHERE DATABASE_NAME = 'COOKBOOK_MLOPS_WITH_DCM_DEV'
  AND GRAPH_RUN_GROUP_ID = (
    SELECT GRAPH_RUN_GROUP_ID FROM TABLE(INFORMATION_SCHEMA.TASK_HISTORY(RESULT_LIMIT => 1000))
    WHERE DATABASE_NAME = 'COOKBOOK_MLOPS_WITH_DCM_DEV' AND NAME = 'TRAIN_PIPELINE'
    ORDER BY SCHEDULED_TIME DESC LIMIT 1);

-- 1b. Every task in the latest inference run succeeded. Expect 3 rows, all SUCCEEDED.
SELECT NAME, STATE, ERROR_MESSAGE
FROM TABLE(INFORMATION_SCHEMA.TASK_HISTORY(RESULT_LIMIT => 1000))
WHERE DATABASE_NAME = 'COOKBOOK_MLOPS_WITH_DCM_DEV'
  AND GRAPH_RUN_GROUP_ID = (
    SELECT GRAPH_RUN_GROUP_ID FROM TABLE(INFORMATION_SCHEMA.TASK_HISTORY(RESULT_LIMIT => 1000))
    WHERE DATABASE_NAME = 'COOKBOOK_MLOPS_WITH_DCM_DEV' AND NAME = 'INFERENCE_PIPELINE'
    ORDER BY SCHEDULED_TIME DESC LIMIT 1);

-- 2. The model has a default version with evaluation metrics.
--    Expect one row with is_default_version = true and accuracy, precision,
--    recall, and f1_score in the metadata.
SHOW VERSIONS IN MODEL MORTGAGE_LENDING_MODEL;
SELECT "name", "is_default_version", "metadata"
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID())) WHERE "is_default_version" = 'true';

-- 3. The inference service is running. Expect status READY.
SHOW SERVICE CONTAINERS IN SERVICE MORTGAGE_LENDING_PREDICTION_SERVICE;

-- 4. The inference log has predictions for the default version, and the
--    monitor exists. Expect about 316,000 rows and an accuracy near 0.78.
SELECT MODEL_VERSION, COUNT(*) AS ROWS_LOGGED,
       ROUND(AVG(IFF(PREDICTION_CLASS = ACTUAL_CLASS, 1, 0)), 3) AS ACCURACY
FROM MORTGAGE_LENDING_INFERENCE_LOGS GROUP BY MODEL_VERSION;
SHOW MODEL MONITORS LIKE 'MORTGAGE_LENDING_MONITOR%';
```

Deploys are declarative: a second deploy of an unchanged project changes nothing. Expect `snow dcm plan` to report no changes:

Copy code

```
cd app/ml_pipeline
snow dcm plan --target DEV --role COOKBOOK_MLOPS_WITH_DCM_ROLE --warehouse COOKBOOK_MLOPS_WITH_DCM_WH
```

## Gotchas

| Symptom | Cause | Fix |
| --- | --- | --- |
| `snow dcm deploy` fails with an account mismatch. | `account_identifier` in the manifest is still `MYORG-MYACCOUNT`. | Use the value `sql/01_setup.sql` prints. |
| `snow dcm deploy` fails: database or schema `COOKBOOK_MLOPS_WITH_DCM_<ENV>` does not exist. | `sql/02_environment.sql` wasn’t run for that environment. | Run it with `ENV` set to the target. |
| `prepare_data` fails: feature view `EXAMPLE_FEATURES` not found. | `sql/02_environment.sql` wasn’t run, or its last section ran outside the `PIPELINE` schema. The procedure creates the Feature Store in the current schema. | Rerun `sql/02_environment.sql` as written. |
| `training` stays in EXECUTING for several minutes before any output. | The compute pool starts suspended and needs to start a node. | Wait; later runs are faster while the pool is active. |
| `deploy_service` fails: model has no default version, or `MORTGAGE_LENDING_MODEL` does not exist. | The inference pipeline ran before any training run finished `evaluate`. | Run `sql/03_run_training.sql`, then `sql/04_run_inference.sql`. |
| `deploy_service` fails: compute pool does not exist or not authorized. | The pool name is derived from the database name, `<prefix>_INFERENCE_CP_<ENV>`, and the pool for that environment wasn’t created. | Run `sql/01_setup.sql` for DEV or `sql/05_cicd.sql` for STAGE and PROD. |
| The run succeeds but no email arrives. | `notification_email` was empty, or the address isn’t verified. | Verify the address, then redeploy `app/ml_pipeline` with `-D "notification_email=..."`. |
| GitHub Actions fails to sign in. | The OIDC subject doesn’t match: the job didn’t run in a GitHub environment named `STAGE` or `PROD`, or `GITHUB_REPO` in `sql/05_cicd.sql` differs from the repository. If your organization customizes its OIDC subject claim, the default `repo:<owner>/<name>:environment:<ENV>` form doesn’t apply. | Match the subject to the token’s `sub` claim, then rerun `sql/05_cicd.sql`. |
| Accuracy is about 0.78 whatever the hyperparameters. | The synthetic labels are drawn independently of the features, so the best model predicts the majority class. | Expected. The recipe shows the deployment workflow, not model quality. Use your own data to see real differences. |
| Teardown fails to drop a compute pool. | A service or job is still running on it. | Teardown stops each pool with `STOP ALL` first; rerun `sql/99_teardown.sql`. |

Expand

Show lessSee more

## Teardown

Run [`sql/99_teardown.sql`](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm/code#label-cookbook-mlops-with-dcm-sql-99-teardown-sql) as `ACCOUNTADMIN`. It stops the compute pools (which deletes the inference services), drops each environment’s database and warehouse (with everything DCM and the pipeline created in them), then the CI/CD users and network policy, the compute pools, the email integration, the recipe database (with its DCM project objects), the deploy warehouse, and the recipe and deployer roles. It’s safe to run when `sql/05_cicd.sql` was never run. Setup changes no account-level parameter, so there’s nothing to restore. The final `SHOW` statements return no rows when everything is gone.

DCM doesn’t drop the objects a project manages when the project object is dropped, which is why teardown drops them by name. To remove only what a project deployed and keep the project, use `snow dcm purge`.

## Adapt this recipe

Keep:

- One owner role per environment, each owning only its DCM project objects and using only its own compute pools.
- Compute pools and integrations created outside DCM by an administrator, so deploy roles never hold `CREATE COMPUTE POOL` or `CREATE INTEGRATION`.
- Workload identity federation for CI/CD, scoped to one repository and GitHub environment, with a network policy on the service users.
- `snow dcm plan` before every deploy, so a reviewer can see each change before it lands.

Change:

- Replace `DATA.MORTGAGE_LENDING_DEMO_DATA` and the synthetic data in `sql/02_environment.sql` with your source tables, and the feature engineering in `CREATE_EXAMPLE_FEATURES` with your own feature views.
- Replace the model and search space in `training.py`. `evaluate.ipynb` sets every new version as the default; add a threshold before `base_model.default = mv` to gate promotion.
- Schedule each pipeline on its own: for example, retrain weekly with a schedule on `train_pipeline`, and rescore and refresh monitoring daily with one on `inference_pipeline`. Or keep running them on demand.
- To train across nodes, set `target_instances` on the `training` task and raise the training pool’s `MAX_NODES`. See [Distributed training as a multi-node ML Job](/developer-guide/snowflake-ml-cookbook/distributed-training).
- Size the warehouse per environment with `WH_SIZE` in `sql/02_environment.sql`.

Adapt prompt:

```
Adapt the mlops-with-dcm recipe in this folder to my data. Use the dcm and machine-learning skills.
My source table is <DB.SCHEMA.TABLE>, the label column is <COLUMN>, and the entity key is <COLUMN>.
Keep the security model: one owner role per environment, compute pools and the email integration
created outside DCM, and OIDC service users for CI/CD. Keep every object name prefixed
COOKBOOK_MLOPS_WITH_DCM. Change the source table, data, and feature view in sql/02_environment.sql,
and training.py, and add an accuracy threshold in evaluate.ipynb before the default
version moves. Show me the snow dcm plan output before deploying anything.
```

## Run it with a coding agent

```
Run the mlops-with-dcm Snowflake ML Cookbook recipe in this folder end to end in DEV. Use the dcm,
machine-learning, snowflake-tasks, ci-cd, and deploy-to-spcs skills.

1. Confirm the target first: run SELECT CURRENT_ACCOUNT(), CURRENT_ORGANIZATION_NAME(),
   CURRENT_ACCOUNT_NAME(), CURRENT_USER(), CURRENT_ROLE() and show me the result.
2. Show me the ACCOUNTADMIN section of sql/01_setup.sql (a role, a warehouse, two compute pools,
   an email integration, a database, and one account privilege) and wait for my approval
   before running it. Then run the whole script.
3. Put the printed ACCOUNT_IDENTIFIER into account_identifier in app/ml_pipeline/manifest.yml.
4. Run sql/02_environment.sql with ENV = 'DEV'. It runs as ACCOUNTADMIN and hands the environment
   to COOKBOOK_MLOPS_WITH_DCM_ROLE; confirm the SHOW SCHEMAS owners.
5. In app/ml_pipeline, run snow dcm plan and then snow dcm deploy with --target DEV
   --role COOKBOOK_MLOPS_WITH_DCM_ROLE --warehouse COOKBOOK_MLOPS_WITH_DCM_WH. Run
   sql/03_run_training.sql, then sql/04_run_inference.sql, and report each task's state.
6. Run the Verify queries from README.md and compare the results with the expected values.
7. Don't run sql/05_cicd.sql or set up GitHub unless I ask.
8. When I confirm, run sql/99_teardown.sql and show me that every SHOW at the end returns no rows.
```

## Related skills

- `dcm`: DCM project layout, manifest, definitions, plan and deploy.
- `machine-learning`: Feature Store, ML Jobs, tuning, Model Registry, model serving, and monitoring.
- `snowflake-tasks`: task graphs, finalizers, return values, and task history.
- `ci-cd`: GitHub Actions with OIDC authentication and network policies for runners.
- `deploy-to-spcs`: compute pools and services in Snowpark Container Services.

## References

- [DCM Projects overview](/user-guide/dcm-projects/dcm-projects-overview)
- [Snowflake Code Bundles for ML](/developer-guide/code-bundles/ml-code-bundles)
- [CREATE CODE BUNDLE](/sql-reference/sql/create-code-bundle)
- [EXECUTE TASK](/sql-reference/sql/execute-task)
- [Snowflake Feature Store](/developer-guide/snowflake-ml/feature-store/overview)
- [Snowflake Model Registry](/developer-guide/snowflake-ml/model-registry/overview)
- [Model monitoring](/developer-guide/snowflake-ml/model-registry/model-observability)
- [Workload identity federation](/user-guide/workload-identity-federation)
- [Snowflake CLI](/developer-guide/snowflake-cli/introduction/introduction)
