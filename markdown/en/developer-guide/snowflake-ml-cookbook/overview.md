# Snowflake ML Cookbook

The Snowflake ML Cookbook collects deployment patterns for Snowflake ML, drawn from real Snowflake deployments. Each recipe explains the design and the security model, then gives you verified code to run in your own account and adapt.

Every recipe follows the same shape:

- **When to use this:** the problem the pattern solves, and when a simpler option is better.
- **How it works:** the architecture and the security model.
- **Quickstart and walkthrough:** numbered SQL scripts and notebooks that build the pattern, with a teardown script that removes everything.
- **Verify:** queries that prove the pattern works in your account.

Each recipe has a code page that shows every file, and a zip file with all of them to download. Each recipe is a reference implementation: review it and adapt it to your environment before production use.

For agents, semantic views, and Cortex AI Functions, see the [Cortex AI Cookbook](/developer-guide/cortex-ai-cookbook/overview).

## Recipes

Recipes follow the ML lifecycle, in reading order: start at Build and work through to Operate. Select stages to filter.

Build5→Secure2→Evaluate2→Operate4

SearchTopicAllSnowflake MLStatusAllGAPreview

| Recipe | Stage | Topics | Status |
| --- | --- | --- | --- |
| [Distributed training as a multi-node ML Job](/en/developer-guide/snowflake-ml-cookbook/distributed-training) Train one XGBoost model across several compute pool nodes with XGBEstimator, submitted as an ML Job, then register it and score it from a warehouse. | Build | Snowflake ML | GA |
| [Parallel hyperparameter tuning as a multi-node ML Job](/en/developer-guide/snowflake-ml-cookbook/hyperparameter-tuning) Run an XGBoost hyperparameter search across a multi-node compute pool with snowflake.ml.modeling.tune, log the trials as an experiment, and register the best model. | BuildEvaluate | Snowflake ML | GA |
| [Scheduled retraining with a task graph and a quality gate](/en/developer-guide/snowflake-ml-cookbook/ml-pipeline-orchestration) Retrain, evaluate, and promote a model on a schedule: Python procedures as a Snowflake task graph that share config, pass return values, and gate the default version on AUC. | OperateBuild | Snowflake ML | GA |
| [MLOps CI/CD with DCM Projects](/en/developer-guide/snowflake-ml-cookbook/mlops-with-dcm) Deploy ML training and inference pipelines as code with DCM Projects, and promote the same definitions from DEV to STAGE to PROD with GitHub Actions and OIDC. | OperateBuild | Snowflake ML | GA |
| [Model governance: evidence, approvals, and a promotion gate for registered models](/en/developer-guide/snowflake-ml-cookbook/model-governance) Generate a model card, SHAP attributions, a lineage snapshot, and segment performance for any registered model, then gate promotion on a four-eyes approval trail that approvers can't alter. | OperateSecureEvaluate | Snowflake ML | GA |
| [Real-time inference behind a stable gateway URL](/en/developer-guide/snowflake-ml-cookbook/real-time-inference) Serve two Model Registry versions as real-time services, call them from SQL, Python, and REST through one stable gateway URL, reroute traffic, and query every captured request. | OperateBuildSecure | Snowflake ML | GA |

Expand

Show lessSee more
