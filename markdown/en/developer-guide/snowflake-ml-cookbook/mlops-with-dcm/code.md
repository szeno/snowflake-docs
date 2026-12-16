# MLOps CI/CD with DCM Projects: code

Every file in the [MLOps CI/CD with DCM Projects](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm) recipe. To run the recipe, download [mlops-with-dcm.zip](/static/samples/snowflake-ml-cookbook/mlops-with-dcm.zip), unzip it, and run the scripts from the `mlops-with-dcm/` folder as the recipe describes. Comments in the files that say “see README” refer to the [recipe page](/developer-guide/snowflake-ml-cookbook/mlops-with-dcm); the zip includes it as `README.md`.

## `app/`

### `app/ml_pipeline/assets/deploy_service.py`

Copy code

```
# Copyright 2026 Snowflake Inc.
# SPDX-License-Identifier: Apache-2.0
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

from snowflake.snowpark.session import Session
from snowflake.ml.registry import Registry
from snowflake.core.task.context import TaskContext
import json

def main(session: Session, model_version: str) -> dict:
    db = session.get_current_database().replace('"', '')
    schema = session.get_current_schema().replace('"', '')

    reg = Registry(session=session)
    model_name = "MORTGAGE_LENDING_MODEL"
    base_model = reg.get_model(model_name)
    mv = base_model.version(model_version)

    service_name = "MORTGAGE_LENDING_PREDICTION_SERVICE"
    extended_service_name = f"{db}.{schema}.{service_name}"

    # The database is <prefix>_<ENV> (for example COOKBOOK_MLOPS_WITH_DCM_DEV), and
    # sql/01_setup.sql or sql/05_cicd.sql creates the pool as <prefix>_INFERENCE_CP_<ENV>.
    prefix, env = db.rsplit("_", 1)
    cp_name = f"{prefix}_INFERENCE_CP_{env}"

    # Replace the service so it always serves the current default version.
    session.sql(f"DROP SERVICE IF EXISTS {extended_service_name}").collect()

    # SQL inference only: no public endpoint, so the deployer role does not need
    # BIND SERVICE ENDPOINT.
    mv.create_service(
        service_name=extended_service_name,
        service_compute_pool=cp_name,
        ingress_enabled=False,
        max_instances=2,
    )

    print(f"Deployed model {model_name} version {model_version} as service {extended_service_name}")
    session.sql(f"SHOW ENDPOINTS IN SERVICE {extended_service_name}").show()

    return {
        "model_version": model_version,
        "service_name": extended_service_name,
    }

if __name__ == "__main__":
    session = Session.builder.getOrCreate()

    # Serve the registry's default version. The training pipeline's evaluate
    # step sets it (base_model.default = mv); this pipeline never changes it.
    reg = Registry(session=session)
    mv = reg.get_model("MORTGAGE_LENDING_MODEL").default
    model_version = mv.version_name

    ctx = TaskContext(session)
    result = main(session=session, model_version=model_version)
    ctx.set_return_value(json.dumps(result))
```

### `app/ml_pipeline/assets/evaluate.ipynb`

Jupyter notebook, shown as Python with Markdown cells as comments.

Copy code

```
# %% [markdown]
# <!--
# Copyright 2026 Snowflake Inc.
# SPDX-License-Identifier: Apache-2.0
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
# -->

# %%
import sys
import os

import numpy as np
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score, confusion_matrix

from snowflake.snowpark import Session
from snowflake.ml.registry import Registry
from snowflake.ml.dataset import Dataset

session = Session.builder.getOrCreate()

db = os.environ.get("DCM_DATABASE")
schema = os.environ.get("DCM_SCHEMA")
if db:
    session.use_database(db)
if schema:
    session.use_schema(schema)

# %%
reg = Registry(session=session)

model_name = "MORTGAGE_LENDING_MODEL"
base_model = reg.get_model(model_name)
mv = base_model.last()
print(f"Evaluating model version: {mv.version_name}")

# %%
test_ds_name = "TEST_DATASET"
test_ds = Dataset.create(session=session, name=test_ds_name, exist_ok=True)
test_df = test_ds.select_version(mv.get_metric("dataset_version")).read.to_snowpark_dataframe()

X_test = test_df.drop("MORTGAGERESPONSE")
y_test = test_df.select("MORTGAGERESPONSE")

print(f"Test dataset rows: {test_df.count()}")
print(f"Feature columns: {X_test.columns}")
test_df.show(5)

# %%
predictions = mv.run(X_test, function_name="predict")
predictions.show(5)

# %%
from snowflake.snowpark import functions as F, Window

row_spec = Window.order_by(F.lit(1))
pred_with_idx = predictions.with_column("_ROW_IDX", F.row_number().over(row_spec))
y_with_idx = y_test.with_column("_ROW_IDX", F.row_number().over(row_spec))

results_df = pred_with_idx.join(y_with_idx, on="_ROW_IDX").drop("_ROW_IDX").to_pandas()

y_true = results_df["MORTGAGERESPONSE"].values
y_pred = results_df["output_feature_0"].values

accuracy = accuracy_score(y_true, y_pred)
precision = precision_score(y_true, y_pred, zero_division=0)
recall = recall_score(y_true, y_pred, zero_division=0)
f1 = f1_score(y_true, y_pred, zero_division=0)
cm = confusion_matrix(y_true, y_pred)

print(f"Accuracy:  {accuracy:.4f}")
print(f"Precision: {precision:.4f}")
print(f"Recall:    {recall:.4f}")
print(f"F1 Score:  {f1:.4f}")
print(f"Confusion Matrix:\n{cm}")

# %%
mv.set_metric("accuracy", accuracy)
mv.set_metric("precision", precision)
mv.set_metric("recall", recall)
mv.set_metric("f1_score", f1)

print("Metrics logged:")
mv.show_metrics()

# %%
base_model.default = mv
print(f"Model '{model_name}' default version set to: {mv.version_name}")

# %%
# Model Explainability - SHAP-style feature importance
explanations = mv.run(X_test, function_name="explain")
print("Feature explanations:")
explanations.show(10)

# %%
# Model Lineage - trace data provenance
try:
    lineage = mv.lineage()
    print("Model lineage:")
    print(lineage)
except Exception as e:
    print(f"Lineage information not available: {e}")
```

### `app/ml_pipeline/assets/monitor_model.py`

Copy code

```
# Copyright 2026 Snowflake Inc.
# SPDX-License-Identifier: Apache-2.0
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

from snowflake.snowpark.session import Session
from snowflake.snowpark import functions as F
from snowflake.ml.registry import Registry
from snowflake.ml.feature_store import FeatureStore, CreationMode
from snowflake.core.task.context import TaskContext
from datetime import datetime
import json

def main(session: Session, model_version: str) -> dict:
    db = session.get_current_database().replace('"', '')
    schema = session.get_current_schema().replace('"', '')
    wh = session.get_current_warehouse().replace('"', '')

    reg = Registry(session=session)
    model_name = "MORTGAGE_LENDING_MODEL"
    base_model = reg.get_model(model_name)
    mv = base_model.version(model_version)

    # Read directly from feature store + raw data (not from dataset)
    fs = FeatureStore(
        session=session, database=db, name=schema,
        default_warehouse=wh, creation_mode=CreationMode.CREATE_IF_NOT_EXIST
    )
    fv = fs.get_feature_view("EXAMPLE_FEATURES", version="1")
    fv_df = fs.read_feature_view(fv)

    # Get LOAN_PURPOSE_NAME from raw data and join
    raw_df = session.table(f"{db}.DATA.MORTGAGE_LENDING_DEMO_DATA")
    max_ts = datetime.fromisoformat(str(raw_df.select(F.max("TS")).collect()[0][0]))
    timedelta = datetime.now() - max_ts
    raw_df = raw_df.with_column("EVENT_TIMESTAMP", F.date_add(F.to_timestamp("TS"), timedelta.days - 1))

    inference_df = fv_df.join(
        raw_df.select("LOAN_ID", "LOAN_PURPOSE_NAME", "EVENT_TIMESTAMP"),
        "LOAN_ID"
    )

    # OHE LOAN_PURPOSE_NAME
    loan_purposes = [row[0] for row in inference_df.select("LOAN_PURPOSE_NAME").distinct().collect()]
    for purpose in sorted(loan_purposes):
        col_name = f"LOAN_PURPOSE_{purpose.upper().replace(' ', '_')}"
        inference_df = inference_df.with_column(col_name, F.iff(F.col("LOAN_PURPOSE_NAME") == purpose, 1, 0))
    inference_df = inference_df.drop("LOAN_PURPOSE_NAME")

    # Drop non-feature columns, sample for inference log
    drop_cols = ["LOAN_ID"]
    feature_cols = [c for c in inference_df.columns if c not in drop_cols + ["EVENT_TIMESTAMP", "TIMESTAMP"]]
    inference_df = inference_df.select(feature_cols + ["EVENT_TIMESTAMP"]).filter("INCOME IS NOT NULL").fillna(0)

    # Run inference
    predictions = mv.run(inference_df, function_name="predict")

    # Build inference log with all feature columns for drift monitoring
    feature_cols = [c for c in inference_df.columns if c not in ["MORTGAGERESPONSE", "EVENT_TIMESTAMP"]]
    inference_log = (
        predictions
        .with_column("PREDICTION_CLASS", F.col('"output_feature_0"').cast("INTEGER"))
        .with_column("ACTUAL_CLASS", F.col("MORTGAGERESPONSE").cast("INTEGER"))
        .with_column("TIMESTAMP", F.col("EVENT_TIMESTAMP").cast("TIMESTAMP_NTZ"))
        .with_column("MODEL_VERSION", F.lit(model_version))
        .select(*feature_cols, "PREDICTION_CLASS", "ACTUAL_CLASS", "TIMESTAMP", "MODEL_VERSION")
    )

    log_table = f"{db}.{schema}.MORTGAGE_LENDING_INFERENCE_LOGS"
    inference_log.write.mode("overwrite").save_as_table(log_table)
    print(f"Wrote {inference_log.count()} prediction log rows to {log_table}")

    # Create model monitor via SQL
    monitor_name = f"MORTGAGE_LENDING_MONITOR_{model_version}"

    # IF NOT EXISTS: a rerun that keeps the same default version reuses its monitor.
    monitor_sql = f"""
    CREATE MODEL MONITOR IF NOT EXISTS {db}.{schema}.{monitor_name} WITH
        MODEL = {db}.{schema}.{model_name}
        VERSION = '{model_version}'
        FUNCTION = 'predict'
        SOURCE = {log_table}
        WAREHOUSE = {wh}
        REFRESH_INTERVAL = '1 day'
        AGGREGATION_WINDOW = '1 day'
        TIMESTAMP_COLUMN = TIMESTAMP
        PREDICTION_CLASS_COLUMNS = ('PREDICTION_CLASS')
        ACTUAL_CLASS_COLUMNS = ('ACTUAL_CLASS')
        BASELINE = {log_table}
    """

    session.sql(monitor_sql).collect()
    print(f"Created model monitor: {monitor_name}")

    # Verify monitor is active
    result = session.sql(f"DESC MODEL MONITOR {db}.{schema}.{monitor_name}").collect()
    for row in result:
        print(row)

    return {
        "model_version": model_version,
        "monitor_name": monitor_name,
        "log_table": log_table,
    }

if __name__ == "__main__":
    session = Session.builder.getOrCreate()

    # Score the registry's default version, the one deploy_service just served.
    reg = Registry(session=session)
    mv = reg.get_model("MORTGAGE_LENDING_MODEL").default
    model_version = mv.version_name

    ctx = TaskContext(session)
    result = main(session=session, model_version=model_version)
    ctx.set_return_value(json.dumps(result))
```

### `app/ml_pipeline/assets/prepare_data.py`

Copy code

```
from snowflake.snowpark.session import Session
from snowflake.snowpark import functions as F
from snowflake.ml.dataset import Dataset
from snowflake.ml.feature_store import FeatureStore, CreationMode
from snowflake.core.task.context import TaskContext
from datetime import datetime
import json

def main(session: Session) -> dict:

    db = session.get_current_database()
    schema = session.get_current_schema()
    wh = session.get_current_warehouse()

    fs = FeatureStore(
        session=session,
        database=db,
        name=schema,
        default_warehouse=wh,
        creation_mode=CreationMode.CREATE_IF_NOT_EXIST
    )

    fv = fs.get_feature_view("EXAMPLE_FEATURES", version="1")

    # Read raw data and apply same feature engineering as the feature view
    df = session.table(f"{db}.DATA.MORTGAGE_LENDING_DEMO_DATA")

    max_ts = datetime.fromisoformat(str(df.select(F.max("TS")).collect()[0][0]))
    timedelta = datetime.now() - max_ts

    df = df.with_column("SPINE_TS", F.date_add(F.to_timestamp("TS"), timedelta.days - 1))

    # Generate dataset from feature store; the spine carries LOAN_PURPOSE_NAME through
    # MORTGAGERESPONSE is already in the feature view, so exclude from spine to avoid ambiguity
    ds = fs.generate_dataset(
        name="MORTGAGE_DATASET_FULL",
        spine_df=df.select("LOAN_ID", "SPINE_TS", "LOAN_PURPOSE_NAME"),
        features=[fv],
        spine_timestamp_col="SPINE_TS",
    )
    ds_sp = ds.read.to_snowpark_dataframe()
    ds_sp = ds_sp.drop("SPINE_TS")

    # One-hot encode LOAN_PURPOSE_NAME using pure Snowpark
    loan_purposes = [row[0] for row in ds_sp.select("LOAN_PURPOSE_NAME").distinct().collect()]
    for purpose in sorted(loan_purposes):
        col_name = f"LOAN_PURPOSE_{purpose.upper().replace(' ', '_')}"
        ds_sp = ds_sp.with_column(col_name, F.iff(F.col("LOAN_PURPOSE_NAME") == purpose, 1, 0))
    ds_sp = ds_sp.drop("LOAN_PURPOSE_NAME")

    # Train/test split
    train, test = ds_sp.random_split(weights=[0.70, 0.30], seed=0)

    # Drop non-feature columns
    drop_cols = ["LOAN_ID", "TIMESTAMP"]
    feature_cols = [c for c in train.columns if c not in drop_cols]
    train = train.select(feature_cols)
    test = test.select(feature_cols)

    # Save as versioned datasets
    version_name = "VERSION_" + datetime.now().strftime('%Y-%m-%d_%H.%M.%S')

    ds_train = Dataset.create(session=session, name="TRAIN_DATASET", exist_ok=True)
    ds_train.create_version(version=version_name, input_dataframe=train, label_cols=["MORTGAGERESPONSE"])

    ds_test = Dataset.create(session=session, name="TEST_DATASET", exist_ok=True)
    ds_test.create_version(version=version_name, input_dataframe=test, label_cols=["MORTGAGERESPONSE"])

    return {"dataset_version": version_name}

if __name__ == "__main__":
    session = Session.builder.getOrCreate()
    result = main(session=session)
    ctx = TaskContext(session)
    ctx.set_return_value(json.dumps(result))
```

### `app/ml_pipeline/assets/requirements.txt`

```
snowflake-snowpark-python==1.59.0
snowflake-ml-python==2.11.0
snowflake-core==1.15.0
```

### `app/ml_pipeline/assets/training.py`

Copy code

```
# Copyright 2026 Snowflake Inc.
# SPDX-License-Identifier: Apache-2.0
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

from snowflake.snowpark.session import Session
from snowflake.ml.registry import Registry
from snowflake.ml.dataset import Dataset
from snowflake.ml.data.data_connector import DataConnector
from snowflake.ml.experiment import ExperimentTracking
from snowflake.ml.modeling import tune
from snowflake.ml.modeling.tune import Tuner, TunerConfig, get_tuner_context
from snowflake.ml.modeling.tune.search import BayesOpt
from snowflake.core.task.context import TaskContext
from sklearn.metrics import accuracy_score
from xgboost import XGBClassifier
from argparse import ArgumentParser
import psutil
import json

def train_func():
    ctx = get_tuner_context()
    config = ctx.get_hyper_params()
    dm = ctx.get_dataset_map()

    train_df = dm["train"].to_pandas()
    test_df = dm["test"].to_pandas()

    input_cols = [c for c in train_df.columns if c != "MORTGAGERESPONSE"]
    label_col = "MORTGAGERESPONSE"

    model = XGBClassifier(
        objective="binary:logistic",
        eval_metric="logloss",
        max_depth=int(config["max_depth"]),
        learning_rate=config["learning_rate"],
        min_child_weight=config["min_child_weight"],
        subsample=config["subsample"],
        colsample_bytree=config["colsample_bytree"],
        n_estimators=int(config["n_estimators"]),
        tree_method="hist",
        use_label_encoder=False,
    )

    model.fit(
        train_df[input_cols],
        train_df[label_col],
        eval_set=[(test_df[input_cols], test_df[label_col])],
        verbose=False,
    )

    acc = model.score(test_df[input_cols], test_df[label_col])

    ctx.report(metrics={"accuracy": acc}, model=model)

def main(session: Session, dataset_version: str) -> dict:

    ds_name = "TRAIN_DATASET"
    ds = Dataset.create(session=session, name=ds_name, exist_ok=True)
    sdf = ds.select_version(dataset_version).read.to_snowpark_dataframe()

    test_ds_name = "TEST_DATASET"
    test_ds = Dataset.create(session=session, name=test_ds_name, exist_ok=True)
    test_sdf = test_ds.select_version(dataset_version).read.to_snowpark_dataframe()

    dataset_map = {
        "train": DataConnector.from_dataframe(sdf.cache_result()),
        "test": DataConnector.from_dataframe(test_sdf.cache_result()),
    }

    search_space = {
        "max_depth": tune.uniform(3, 10),
        "learning_rate": tune.uniform(0.01, 0.3),
        "min_child_weight": tune.uniform(1, 10),
        "subsample": tune.uniform(0.5, 1.0),
        "colsample_bytree": tune.uniform(0.5, 1.0),
        "n_estimators": tune.uniform(50, 300),
    }

    # Trials run in parallel across this node's cores. To train or tune across
    # several nodes, see the distributed training and hyperparameter tuning
    # recipes in the Snowflake ML Cookbook.
    tuner_config = TunerConfig(
        metric="accuracy",
        mode="max",
        search_alg=BayesOpt(),
        num_trials=3,
        max_concurrent_trials=psutil.cpu_count(logical=False),
        uses_snowflake_trainer=False,
    )

    tuner = Tuner(train_func, search_space, tuner_config)
    results = tuner.run(dataset_map=dataset_map)

    print(results.results)
    print(f"Best result: {results.best_result}")

    best_model = results.best_model
    best_accuracy = float(results.best_result["accuracy"].iloc[0])

    import xgboost
    import sklearn

    input_cols = [c for c in sdf.columns if c != "MORTGAGERESPONSE"]
    reg = Registry(session=session)
    model_name = "MORTGAGE_LENDING_MODEL"

    # Experiment tracking: one experiment per pipeline run, each trial as a run
    exp = ExperimentTracking(session=session)
    experiment_name = f"MORTGAGE_LENDING_{dataset_version}".replace("-", "_").replace(".", "_")
    exp.set_experiment(experiment_name)

    all_trials = results.results.to_dict(orient="records")
    for i, trial in enumerate(all_trials):
        trial_run_name = f"TRIAL_{i}"
        with exp.start_run(trial_run_name):
            exp.log_params({
                "max_depth": trial.get("config/max_depth", ""),
                "learning_rate": trial.get("config/learning_rate", ""),
                "min_child_weight": trial.get("config/min_child_weight", ""),
                "subsample": trial.get("config/subsample", ""),
                "colsample_bytree": trial.get("config/colsample_bytree", ""),
                "n_estimators": trial.get("config/n_estimators", ""),
                "dataset_version": dataset_version,
            })
            exp.log_metrics({"accuracy": float(trial.get("accuracy", 0))})

    # Log and register the best model in a final run
    with exp.start_run("BEST_MODEL"):
        best_config = results.best_result.to_dict(orient="records")[0]
        exp.log_params({
            "max_depth": best_config.get("config/max_depth", ""),
            "learning_rate": best_config.get("config/learning_rate", ""),
            "min_child_weight": best_config.get("config/min_child_weight", ""),
            "subsample": best_config.get("config/subsample", ""),
            "colsample_bytree": best_config.get("config/colsample_bytree", ""),
            "n_estimators": best_config.get("config/n_estimators", ""),
            "dataset_version": dataset_version,
            "num_trials": tuner_config.num_trials,
        })
        exp.log_metrics({"accuracy": best_accuracy})

        mv = reg.log_model(
            model=best_model,
            model_name=model_name,
            sample_input_data=sdf.drop("MORTGAGERESPONSE").limit(100),
            target_platforms=["WAREHOUSE", "SNOWPARK_CONTAINER_SERVICES"],
            metrics={"accuracy": best_accuracy, "dataset_version": dataset_version},
            options={"enable_explainability": True},
            conda_dependencies=[
                f"xgboost=={xgboost.__version__}",
                f"scikit-learn=={sklearn.__version__}",
            ],
        )

    return {"model_version": mv.version_name}

if __name__ == "__main__":

    session = Session.builder.getOrCreate()

    ctx = TaskContext(session)
    results = ctx.get_predecessor_return_value().replace("'",'"')
    dataset_version = json.loads(results)['dataset_version']

    result = main(session=session, dataset_version=dataset_version)
    ctx.set_return_value(json.dumps(result))
```

### `app/ml_pipeline/manifest.yml`

Copy code

```
manifest_version: 2
type: DCM_PROJECT

default_target: DEV

# Replace MYORG-MYACCOUNT with the value sql/01_setup.sql prints
# (CURRENT_ORGANIZATION_NAME() || '-' || CURRENT_ACCOUNT_NAME()).
targets:
  DEV:
    account_identifier: MYORG-MYACCOUNT
    project_name: COOKBOOK_MLOPS_WITH_DCM.PROJECTS.ML_PIPELINE_DEV
    project_owner: COOKBOOK_MLOPS_WITH_DCM_ROLE
    templating_config: DEV
  STAGE:
    account_identifier: MYORG-MYACCOUNT
    project_name: COOKBOOK_MLOPS_WITH_DCM.PROJECTS.ML_PIPELINE_STAGE
    project_owner: COOKBOOK_MLOPS_WITH_DCM_DEPLOYER_STAGE
    templating_config: STAGE
  PROD:
    account_identifier: MYORG-MYACCOUNT
    project_name: COOKBOOK_MLOPS_WITH_DCM.PROJECTS.ML_PIPELINE_PROD
    project_owner: COOKBOOK_MLOPS_WITH_DCM_DEPLOYER_PROD
    templating_config: PROD

templating:
  defaults:
    env_prefix: "COOKBOOK_MLOPS_WITH_DCM"
    # Pass a verified email address at deploy time to get a completion email:
    #   snow dcm deploy --target DEV -D "notification_email=you@example.com"
    # Left empty, the training and inference finalizer tasks skip the email.
    notification_email: ""
  configurations:
    DEV:
      env_suffix: "_DEV"
    STAGE:
      env_suffix: "_STAGE"
    PROD:
      env_suffix: "_PROD"

assets:
  project:
    path: 'assets/*'
```

### `app/ml_pipeline/sources/definitions/code_bundle.yml`

Copy code

```
# The Code Bundle both task graphs run: every file in the project's assets/ folder.
definitions:
  - resource: code_bundle
    name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.mlops_pipeline'
    from:
      type: asset
      asset: project
```

### `app/ml_pipeline/sources/definitions/inference_pipeline.yml`

Copy code

```
# Inference pipeline: deploy_service -> monitor_model. Both read the registry's
# default model version, so run the training pipeline at least once first.
definitions:
  - resource: task
    name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.inference_pipeline'
    warehouse: '{{ env_prefix }}_WH{{ env_suffix }}'
    definition:
      type: code_bundle
      name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.mlops_pipeline'
      entrypoint: deploy_service.py
      specification:
        bundle:
          type: custom
          compute_type: warehouse
          compute_options:
            runtime_version: '3.12'
          language: python
          properties:
            requirements_file: requirements.txt
  - resource: task
    name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.monitor_model'
    warehouse: '{{ env_prefix }}_WH{{ env_suffix }}'
    predecessors:
      - '{{ env_prefix }}{{ env_suffix }}.PIPELINE.inference_pipeline'
    state: started
    definition:
      type: code_bundle
      name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.mlops_pipeline'
      entrypoint: monitor_model.py
      specification:
        bundle:
          type: custom
          compute_type: warehouse
          compute_options:
            runtime_version: '3.12'
          language: python
          properties:
            requirements_file: requirements.txt
  - resource: task
    name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.notify_inference'
    warehouse: '{{ env_prefix }}_WH{{ env_suffix }}'
    finalize: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.inference_pipeline'
    state: started
    definition:
      type: sql
      value: |-
        BEGIN
          IF ('{{ notification_email }}' = '') THEN
            RETURN 'No notification_email set at deploy time; email skipped.';
          END IF;
          CALL SYSTEM$SEND_EMAIL(
            '{{ env_prefix }}_EMAIL_INT',
            '{{ notification_email }}',
            'Inference pipeline complete: {{ env_prefix }}{{ env_suffix }}',
            'The inference_pipeline task graph has completed. Check TASK_HISTORY for the status of each task.'
          );
          RETURN 'Email sent.';
        END
```

### `app/ml_pipeline/sources/definitions/training_pipeline.yml`

Copy code

```
# Training pipeline: prepare_data -> training -> evaluate. evaluate sets the
# registry's default model version, which the inference pipeline serves.
definitions:
  - resource: task
    name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.train_pipeline'
    warehouse: '{{ env_prefix }}_WH{{ env_suffix }}'
    definition:
      type: code_bundle
      name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.mlops_pipeline'
      entrypoint: prepare_data.py
      specification:
        bundle:
          type: custom
          compute_type: warehouse
          compute_options:
            runtime_version: '3.12'
          language: python
          properties:
            requirements_file: requirements.txt
  - resource: task
    name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.training'
    warehouse: '{{ env_prefix }}_WH{{ env_suffix }}'
    predecessors:
      - '{{ env_prefix }}{{ env_suffix }}.PIPELINE.train_pipeline'
    state: started
    definition:
      type: code_bundle
      name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.mlops_pipeline'
      entrypoint: training.py
      arguments:
        - ''
      specification:
        bundle:
          type: ml
          compute_type: compute_pool
          compute_options:
            compute_pool: '{{ env_prefix }}_CPU{{ env_suffix }}'
            query_warehouse: '{{ env_prefix }}_WH{{ env_suffix }}'
            runtime_version: ''
          language: python
          properties:
            result_stage: '@{{ env_prefix }}{{ env_suffix }}.PIPELINE.JOB_STAGE'
  - resource: task
    name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.evaluate'
    warehouse: '{{ env_prefix }}_WH{{ env_suffix }}'
    predecessors:
      - '{{ env_prefix }}{{ env_suffix }}.PIPELINE.training'
    state: started
    definition:
      type: code_bundle
      name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.mlops_pipeline'
      entrypoint: evaluate.ipynb
      specification:
        bundle:
          type: custom
          compute_type: compute_pool
          compute_options:
            runtime_version: V2.9-CPU-PY3.12
            compute_pool: '{{ env_prefix }}_CPU{{ env_suffix }}'
            query_warehouse: '{{ env_prefix }}_WH{{ env_suffix }}'
          language: python
          env_vars:
            - DCM_DATABASE: '{{ env_prefix }}{{ env_suffix }}'
            - DCM_SCHEMA: PIPELINE
  - resource: task
    name: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.notify_training'
    warehouse: '{{ env_prefix }}_WH{{ env_suffix }}'
    finalize: '{{ env_prefix }}{{ env_suffix }}.PIPELINE.train_pipeline'
    state: started
    definition:
      type: sql
      value: |-
        BEGIN
          IF ('{{ notification_email }}' = '') THEN
            RETURN 'No notification_email set at deploy time; email skipped.';
          END IF;
          CALL SYSTEM$SEND_EMAIL(
            '{{ env_prefix }}_EMAIL_INT',
            '{{ notification_email }}',
            'Training pipeline complete: {{ env_prefix }}{{ env_suffix }}',
            'The train_pipeline task graph has completed. Check TASK_HISTORY for the status of each task.'
          );
          RETURN 'Email sent.';
        END
```

## `ci/`

### `ci/github/deploy-dcm.yml`

Copy code

```
# Deploys the ML pipeline DCM project with GitHub Actions.
#   Push to any branch other than main -> STAGE
#   Push to main                       -> PROD
# Sign-in is workload identity federation (OIDC): the job's GitHub environment
# (STAGE or PROD) must match the SUBJECT of the service user that
# sql/05_cicd.sql created, and the repository stores no Snowflake secret other
# than the account identifier.
#
# The STAGE and PROD databases, warehouses, and data must already exist: run
# sql/05_cicd.sql, then sql/02_environment.sql for each environment.
#
# To use it, put the recipe's app/ folder at the root of your repository and
# copy this file to .github/workflows/deploy-dcm.yml. If app/ lives elsewhere,
# change every app/ path below.

name: Deploy ML pipeline

on:
  push:
    paths: ["app/ml_pipeline/**"]

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ github.ref == 'refs/heads/main' && 'PROD' || 'STAGE' }}
    env:
      TARGET: ${{ github.ref == 'refs/heads/main' && 'PROD' || 'STAGE' }}
      SNOWFLAKE_ACCOUNT: ${{ secrets.SNOWFLAKE_ACCOUNT }}
      SNOWFLAKE_ROLE: ${{ github.ref == 'refs/heads/main' && 'COOKBOOK_MLOPS_WITH_DCM_DEPLOYER_PROD' || 'COOKBOOK_MLOPS_WITH_DCM_DEPLOYER_STAGE' }}
      SNOWFLAKE_WAREHOUSE: COOKBOOK_MLOPS_WITH_DCM_WH
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false

      - uses: snowflakedb/snowflake-actions@v3
        with:
          cli-version: "latest"
          use-oidc: true

      - name: Plan and deploy ML pipeline
        working-directory: app/ml_pipeline
        run: |
          snow dcm plan --target "$TARGET" -x
          snow dcm deploy --target "$TARGET" -x
```

## `sql/`

### `sql/01_setup.sql`

Copy code

```
-- =============================================================================
-- MLOps CI/CD with DCM Projects: setup
-- Creates the recipe role, a deploy warehouse, the database that holds the DCM
-- project object, the DEV compute pools, and an email notification
-- integration. sql/02_environment.sql then creates the DEV database and data,
-- and DCM deploys the training and inference pipelines (Code Bundle and two
-- task graphs) from
-- app/ml_pipeline.
-- =============================================================================

-- Object names are fixed: they also appear in the manifests, the Python
-- assets, later scripts, and teardown. Readers may change only pool sizes.
SET DB             = 'COOKBOOK_MLOPS_WITH_DCM';
SET PROJECTS       = 'COOKBOOK_MLOPS_WITH_DCM.PROJECTS';
SET PROJECT_ML     = 'COOKBOOK_MLOPS_WITH_DCM.PROJECTS.ML_PIPELINE_DEV';
SET WH             = 'COOKBOOK_MLOPS_WITH_DCM_WH';
SET ROLE_NAME      = 'COOKBOOK_MLOPS_WITH_DCM_ROLE';
SET TRAIN_POOL     = 'COOKBOOK_MLOPS_WITH_DCM_CPU_DEV';
SET INFERENCE_POOL = 'COOKBOOK_MLOPS_WITH_DCM_INFERENCE_CP_DEV';
SET EMAIL_INT      = 'COOKBOOK_MLOPS_WITH_DCM_EMAIL_INT';
-- Quoted, so SCIM-style user names (jane.doe@example.com) parse inside IDENTIFIER().
SET CUR_USER       = '"' || CURRENT_USER() || '"';

-- -----------------------------------------------------------------------------
-- 1. Account objects (ACCOUNTADMIN only for these statements)
-- -----------------------------------------------------------------------------
USE ROLE ACCOUNTADMIN;

CREATE ROLE IF NOT EXISTS IDENTIFIER($ROLE_NAME)
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (DEV deploys)';
GRANT ROLE IDENTIFIER($ROLE_NAME) TO USER IDENTIFIER($CUR_USER);
-- Keeps the recipe role in the system hierarchy so ACCOUNTADMIN can drop its objects in teardown.
GRANT ROLE IDENTIFIER($ROLE_NAME) TO ROLE SYSADMIN;

-- The task graphs run as the DCM project owner, so the role needs EXECUTE
-- TASK. It needs no CREATE DATABASE or CREATE WAREHOUSE: sql/02_environment.sql
-- creates the environment as ACCOUNTADMIN and hands it to this role. It does not get CREATE COMPUTE POOL or CREATE INTEGRATION: the
-- pools and the integration are created here, outside DCM.
GRANT EXECUTE TASK ON ACCOUNT TO ROLE IDENTIFIER($ROLE_NAME);

-- The warehouse that setup and deploy sessions use outside an environment.
CREATE WAREHOUSE IF NOT EXISTS IDENTIFIER($WH)
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (deploys)';
GRANT USAGE, OPERATE ON WAREHOUSE IDENTIFIER($WH) TO ROLE IDENTIFIER($ROLE_NAME);

-- Training and evaluation each run as a single-node ML Job on this pool.
CREATE COMPUTE POOL IF NOT EXISTS IDENTIFIER($TRAIN_POOL)
  MIN_NODES = 1
  MAX_NODES = 1
  INSTANCE_FAMILY = CPU_X64_S
  AUTO_RESUME = TRUE
  AUTO_SUSPEND_SECS = 300
  INITIALLY_SUSPENDED = TRUE
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (DEV training)';
GRANT USAGE, MONITOR, OPERATE ON COMPUTE POOL IDENTIFIER($TRAIN_POOL) TO ROLE IDENTIFIER($ROLE_NAME);

-- The inference service for the default model version runs on this pool.
CREATE COMPUTE POOL IF NOT EXISTS IDENTIFIER($INFERENCE_POOL)
  MIN_NODES = 1
  MAX_NODES = 2
  INSTANCE_FAMILY = CPU_X64_L
  AUTO_RESUME = TRUE
  AUTO_SUSPEND_SECS = 300
  INITIALLY_SUSPENDED = TRUE
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (DEV inference)';
GRANT USAGE, MONITOR, OPERATE ON COMPUTE POOL IDENTIFIER($INFERENCE_POOL) TO ROLE IDENTIFIER($ROLE_NAME);

-- Without ALLOWED_RECIPIENTS, the integration can email any user in this
-- account whose email address is verified.
CREATE NOTIFICATION INTEGRATION IF NOT EXISTS IDENTIFIER($EMAIL_INT)
  TYPE = EMAIL
  ENABLED = TRUE
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm';
GRANT USAGE ON INTEGRATION IDENTIFIER($EMAIL_INT) TO ROLE IDENTIFIER($ROLE_NAME);

CREATE DATABASE IF NOT EXISTS IDENTIFIER($DB)
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (DCM project object)';
GRANT OWNERSHIP ON DATABASE IDENTIFIER($DB) TO ROLE IDENTIFIER($ROLE_NAME) COPY CURRENT GRANTS;

-- -----------------------------------------------------------------------------
-- 2. Everything else runs as the recipe role
-- -----------------------------------------------------------------------------
USE ROLE IDENTIFIER($ROLE_NAME);
USE WAREHOUSE IDENTIFIER($WH);

CREATE SCHEMA IF NOT EXISTS IDENTIFIER($PROJECTS)
  COMMENT = 'DCM project objects for the ML pipeline, one per environment';

-- The DCM project object for DEV. The DEV target in app/ml_pipeline/manifest.yml
-- points at this name.
CREATE DCM PROJECT IF NOT EXISTS IDENTIFIER($PROJECT_ML);

SHOW DCM PROJECTS IN SCHEMA IDENTIFIER($PROJECTS);

-- Put this value in account_identifier in app/ml_pipeline/manifest.yml.
SELECT CURRENT_ORGANIZATION_NAME() || '-' || CURRENT_ACCOUNT_NAME() AS ACCOUNT_IDENTIFIER;
```

### `sql/02_environment.sql`

Copy code

```
-- =============================================================================
-- MLOps CI/CD with DCM Projects: environment and data
-- Creates one environment's database, warehouse, DATA and PIPELINE schemas,
-- job stage, and source table, fills the table with synthetic mortgage
-- lending data, and registers the EXAMPLE_FEATURES feature view the pipeline
-- trains from. Runs as ACCOUNTADMIN, then hands ownership of everything to the
-- environment's owner role. Run after 01_setup.sql for DEV, and again for
-- STAGE and PROD after 05_cicd.sql. Rerunning replaces the data and the
-- feature view.
-- =============================================================================

-- Set ENV to DEV, STAGE, or PROD. Every other name follows from it and must
-- match the names app/ml_pipeline/manifest.yml derives for that target.
SET ENV          = 'DEV';
SET WH_SIZE      = 'XSMALL';   -- The recipe uses SMALL for PROD.

-- The environment's owner: the recipe role for DEV, the deployer role for
-- STAGE and PROD. Section 4 gives it everything below, so it owns the
-- environment as it owns the DCM project object.
SET OWNER_ROLE   = IFF($ENV = 'DEV', 'COOKBOOK_MLOPS_WITH_DCM_ROLE',
                       'COOKBOOK_MLOPS_WITH_DCM_DEPLOYER_' || $ENV);
SET ENV_DB       = 'COOKBOOK_MLOPS_WITH_DCM_' || $ENV;
SET ENV_WH       = 'COOKBOOK_MLOPS_WITH_DCM_WH_' || $ENV;
SET DATA_SCHEMA  = $ENV_DB || '.DATA';
SET PIPELINE     = $ENV_DB || '.PIPELINE';
SET JOB_STAGE    = $ENV_DB || '.PIPELINE.JOB_STAGE';
SET SOURCE_TABLE = $ENV_DB || '.DATA.MORTGAGE_LENDING_DEMO_DATA';

USE ROLE ACCOUNTADMIN;

-- -----------------------------------------------------------------------------
-- 1. Environment objects
-- -----------------------------------------------------------------------------
CREATE WAREHOUSE IF NOT EXISTS IDENTIFIER($ENV_WH)
  WAREHOUSE_SIZE = $WH_SIZE
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm';
USE WAREHOUSE IDENTIFIER($ENV_WH);

CREATE DATABASE IF NOT EXISTS IDENTIFIER($ENV_DB)
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm';
CREATE SCHEMA IF NOT EXISTS IDENTIFIER($DATA_SCHEMA)
  COMMENT = 'Source tables for the ML pipeline';
-- The DCM deploy of app/ml_pipeline puts the Code Bundle and both task graphs here,
-- and the tasks create the Feature Store datasets, models, and services here.
CREATE SCHEMA IF NOT EXISTS IDENTIFIER($PIPELINE)
  COMMENT = 'Feature Store, task graphs, model registry, and inference service';
CREATE STAGE IF NOT EXISTS IDENTIFIER($JOB_STAGE)
  DIRECTORY = (ENABLE = TRUE)
  COMMENT = 'Result stage for ML Job runs';

CREATE TABLE IF NOT EXISTS IDENTIFIER($SOURCE_TABLE) (
    LOAN_ID NUMBER,
    TS TIMESTAMP_NTZ,
    LOAN_TYPE_NAME VARCHAR,
    LOAN_PURPOSE_NAME VARCHAR,
    APPLICANT_INCOME_000S FLOAT,
    LOAN_AMOUNT_000S NUMBER,
    COUNTY_NAME VARCHAR,
    MORTGAGERESPONSE NUMBER
)
COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm. Synthetic mortgage lending data';

-- -----------------------------------------------------------------------------
-- 2. Synthetic source data: 369,245 loans
-- -----------------------------------------------------------------------------
-- Truncate first so a rerun replaces the data instead of doubling it.
TRUNCATE TABLE IDENTIFIER($SOURCE_TABLE);

INSERT INTO IDENTIFIER($SOURCE_TABLE)
    (LOAN_ID, TS, LOAN_TYPE_NAME, LOAN_PURPOSE_NAME,
     APPLICANT_INCOME_000S, LOAN_AMOUNT_000S, COUNTY_NAME, MORTGAGERESPONSE)
WITH
row_gen AS (
    SELECT ROW_NUMBER() OVER (ORDER BY SEQ4()) AS rn,
           UNIFORM(0::FLOAT, 1::FLOAT, RANDOM()) AS r_loan_type,
           UNIFORM(0::FLOAT, 1::FLOAT, RANDOM()) AS r_purpose,
           UNIFORM(0::FLOAT, 1::FLOAT, RANDOM()) AS r_county,
           UNIFORM(0::FLOAT, 1::FLOAT, RANDOM()) AS r_income_null,
           UNIFORM(0::FLOAT, 1::FLOAT, RANDOM()) AS r_response,
           RANDOM()                               AS seed_ts,
           RANDOM()                               AS seed_income,
           RANDOM()                               AS seed_loan_amt
    FROM TABLE(GENERATOR(ROWCOUNT => 369245))
)
SELECT
    99999 + rn,
    DATEADD('second', UNIFORM(0, 31535999, seed_ts)::INT, '2024-01-01'::TIMESTAMP_NTZ),
    CASE
        WHEN r_loan_type < 0.765 THEN 'Conventional'
        WHEN r_loan_type < 0.954 THEN 'FHA-insured'
        WHEN r_loan_type < 0.991 THEN 'VA-guaranteed'
        ELSE 'FSA/RHS-guaranteed'
    END,
    CASE
        WHEN r_purpose < 0.522 THEN 'Home purchase'
        WHEN r_purpose < 0.888 THEN 'Refinancing'
        ELSE 'Home improvement'
    END,
    CASE
        WHEN r_income_null < 0.145 THEN NULL
        ELSE ROUND(GREATEST(1, LEAST(9999, EXP(UNIFORM(0::FLOAT, 1::FLOAT, seed_income) * 6.0 + 0.7))), 0)
    END,
    GREATEST(1, LEAST(99999, ROUND(EXP(UNIFORM(0::FLOAT, 1::FLOAT, seed_loan_amt) * 4.5 + 2.0))))::NUMBER,
    CASE
        WHEN r_county < 0.1019 THEN 'Suffolk County'
        WHEN r_county < 0.1878 THEN 'Nassau County'
        WHEN r_county < 0.2710 THEN 'Queens County'
        WHEN r_county < 0.3441 THEN 'Kings County'
        WHEN r_county < 0.4050 THEN 'Erie County'
        WHEN r_county < 0.4622 THEN 'Monroe County'
        WHEN r_county < 0.5168 THEN 'New York County'
        WHEN r_county < 0.5706 THEN 'Westchester County'
        WHEN r_county < 0.6052 THEN 'Onondaga County'
        WHEN r_county < 0.6322 THEN 'Richmond County'
        WHEN r_county < 0.6562 THEN 'Bronx County'
        WHEN r_county < 0.6783 THEN 'Orange County'
        WHEN r_county < 0.6999 THEN 'Albany County'
        WHEN r_county < 0.7206 THEN 'Saratoga County'
        WHEN r_county < 0.7378 THEN 'Dutchess County'
        WHEN r_county < 0.7544 THEN 'Rockland County'
        WHEN r_county < 0.7705 THEN 'Oneida County'
        WHEN r_county < 0.7839 THEN 'Niagara County'
        WHEN r_county < 0.7952 THEN 'Schenectady County'
        WHEN r_county < 0.8066 THEN 'Rensselaer County'
        WHEN r_county < 0.8175 THEN 'Ontario County'
        WHEN r_county < 0.8281 THEN 'Broome County'
        WHEN r_county < 0.8383 THEN 'Ulster County'
        WHEN r_county < 0.8469 THEN 'Oswego County'
        WHEN r_county < 0.8552 THEN 'Jefferson County'
        WHEN r_county < 0.8633 THEN 'Wayne County'
        WHEN r_county < 0.8711 THEN 'Steuben County'
        WHEN r_county < 0.8777 THEN 'Chemung County'
        WHEN r_county < 0.8843 THEN 'Chautauqua County'
        WHEN r_county < 0.8908 THEN 'Putnam County'
        WHEN r_county < 0.8965 THEN 'Warren County'
        WHEN r_county < 0.9019 THEN 'Cayuga County'
        WHEN r_county < 0.9072 THEN 'Madison County'
        WHEN r_county < 0.9123 THEN 'Tompkins County'
        WHEN r_county < 0.9173 THEN 'Clinton County'
        WHEN r_county < 0.9220 THEN 'Herkimer County'
        WHEN r_county < 0.9266 THEN 'Livingston County'
        WHEN r_county < 0.9310 THEN 'St. Lawrence County'
        WHEN r_county < 0.9353 THEN 'Cattaraugus County'
        WHEN r_county < 0.9396 THEN 'Columbia County'
        WHEN r_county < 0.9437 THEN 'Washington County'
        WHEN r_county < 0.9475 THEN 'Otsego County'
        WHEN r_county < 0.9513 THEN 'Genesee County'
        WHEN r_county < 0.9550 THEN 'Greene County'
        WHEN r_county < 0.9583 THEN 'Sullivan County'
        WHEN r_county < 0.9616 THEN 'Tioga County'
        WHEN r_county < 0.9645 THEN 'Fulton County'
        WHEN r_county < 0.9674 THEN 'Cortland County'
        WHEN r_county < 0.9702 THEN 'Orleans County'
        WHEN r_county < 0.9729 THEN 'Essex County'
        WHEN r_county < 0.9756 THEN 'Franklin County'
        WHEN r_county < 0.9782 THEN 'Wyoming County'
        WHEN r_county < 0.9808 THEN 'Chenango County'
        WHEN r_county < 0.9834 THEN 'Allegany County'
        WHEN r_county < 0.9859 THEN 'Montgomery County'
        WHEN r_county < 0.9882 THEN 'Seneca County'
        WHEN r_county < 0.9905 THEN 'Lewis County'
        WHEN r_county < 0.9927 THEN 'Yates County'
        WHEN r_county < 0.9947 THEN 'Delaware County'
        WHEN r_county < 0.9967 THEN 'Schoharie County'
        WHEN r_county < 0.9982 THEN 'Schuyler County'
        WHEN r_county < 0.9996 THEN 'UNKNOWN'
        ELSE 'Hamilton County'
    END,
    IFF(r_response < 0.784, 1, 0)
FROM row_gen;

-- -----------------------------------------------------------------------------
-- 3. Feature Store and the EXAMPLE_FEATURES feature view (daily refresh)
-- -----------------------------------------------------------------------------
-- The anonymous procedure creates the Feature Store in the session's current
-- schema. It must be PIPELINE, where the tasks look for it.
USE SCHEMA IDENTIFIER($PIPELINE);

WITH CREATE_EXAMPLE_FEATURES AS PROCEDURE ()
RETURNS VARIANT
LANGUAGE PYTHON
RUNTIME_VERSION = '3.11'
PACKAGES = ('snowflake-snowpark-python', 'snowflake-ml-python')
HANDLER = 'main'
AS
$$
from snowflake.snowpark.session import Session
from snowflake.snowpark import functions as F
from snowflake.ml.feature_store import FeatureStore, FeatureView, Entity, CreationMode
from datetime import datetime

def main(session: Session) -> dict:
    db = session.get_current_database()
    schema = session.get_current_schema()
    wh = session.get_current_warehouse()

    fs = FeatureStore(
        session=session,
        database=db,
        name=schema,
        default_warehouse=wh,
        creation_mode=CreationMode.CREATE_IF_NOT_EXIST
    )

    loan_entity = Entity(name="LOAN", join_keys=["LOAN_ID"])
    fs.register_entity(loan_entity)

    df = session.table(f"{db}.DATA.MORTGAGE_LENDING_DEMO_DATA")

    current_time = datetime.now()
    df_max_time = datetime.fromisoformat(
        str(df.select(F.max("TS")).collect()[0][0])
    )
    timedelta = current_time - df_max_time

    feature_eng_dict = dict()
    feature_eng_dict["TIMESTAMP"] = F.date_add(F.to_timestamp("TS"), timedelta.days - 1)
    feature_eng_dict["MONTH"] = F.month("TIMESTAMP")
    feature_eng_dict["DAY_OF_YEAR"] = F.dayofyear("TIMESTAMP")
    feature_eng_dict["DOTW"] = F.dayofweek("TIMESTAMP")
    feature_eng_dict["LOAN_AMOUNT"] = F.col("LOAN_AMOUNT_000S") * 1000
    feature_eng_dict["INCOME"] = F.col("APPLICANT_INCOME_000S") * 1000
    feature_eng_dict["INCOME_LOAN_RATIO"] = F.col("INCOME") / F.col("LOAN_AMOUNT")

    df = df.with_columns(feature_eng_dict.keys(), feature_eng_dict.values())
    feature_df = df.select(["LOAN_ID", "MORTGAGERESPONSE"] + list(feature_eng_dict.keys()))

    fv = FeatureView(
        name="EXAMPLE_FEATURES",
        entities=[loan_entity],
        feature_df=feature_df,
        refresh_freq="1 day",
        desc="Daily-refreshed feature view with engineered mortgage lending features"
    )
    fs.register_feature_view(feature_view=fv, version="1", overwrite=True)

    return {"status": "SUCCESS", "feature_view": "EXAMPLE_FEATURES", "version": "1"}
$$
CALL CREATE_EXAMPLE_FEATURES();

-- -----------------------------------------------------------------------------
-- 4. Hand the environment to its owner role
-- -----------------------------------------------------------------------------
-- Objects first, then their containers. The Feature Store's entity is a tag
-- (granted one at a time below) and its feature view is a dynamic table that refreshes on ENV_WH, so the
-- owner role gets the warehouse too.
GRANT OWNERSHIP ON ALL TABLES         IN DATABASE IDENTIFIER($ENV_DB) TO ROLE IDENTIFIER($OWNER_ROLE) COPY CURRENT GRANTS;
GRANT OWNERSHIP ON ALL DYNAMIC TABLES IN DATABASE IDENTIFIER($ENV_DB) TO ROLE IDENTIFIER($OWNER_ROLE) COPY CURRENT GRANTS;
GRANT OWNERSHIP ON ALL VIEWS          IN DATABASE IDENTIFIER($ENV_DB) TO ROLE IDENTIFIER($OWNER_ROLE) COPY CURRENT GRANTS;
GRANT OWNERSHIP ON ALL STAGES         IN DATABASE IDENTIFIER($ENV_DB) TO ROLE IDENTIFIER($OWNER_ROLE) COPY CURRENT GRANTS;

-- Tags have no bulk ownership grant, so transfer them one by one.
EXECUTE IMMEDIATE $$
DECLARE
  owner_role STRING DEFAULT $OWNER_ROLE;
  stmt STRING;
  n INTEGER DEFAULT 0;
  rs RESULTSET;
BEGIN
  SHOW TAGS IN DATABASE IDENTIFIER($ENV_DB);
  rs := (SELECT '"' || "database_name" || '"."' || "schema_name" || '"."' || "name" || '"' AS fqn
         FROM TABLE(RESULT_SCAN(LAST_QUERY_ID())));
  FOR t IN rs DO
    stmt := 'GRANT OWNERSHIP ON TAG ' || t.fqn || ' TO ROLE "' || owner_role || '" COPY CURRENT GRANTS';
    EXECUTE IMMEDIATE :stmt;
    n := n + 1;
  END FOR;
  RETURN n || ' tag(s) transferred to ' || owner_role;
END;
$$;

GRANT OWNERSHIP ON ALL SCHEMAS        IN DATABASE IDENTIFIER($ENV_DB) TO ROLE IDENTIFIER($OWNER_ROLE) COPY CURRENT GRANTS;
GRANT OWNERSHIP ON DATABASE  IDENTIFIER($ENV_DB) TO ROLE IDENTIFIER($OWNER_ROLE) COPY CURRENT GRANTS;
GRANT OWNERSHIP ON WAREHOUSE IDENTIFIER($ENV_WH) TO ROLE IDENTIFIER($OWNER_ROLE) COPY CURRENT GRANTS;

-- Expect every row to show OWNER_ROLE as the owner.
SHOW SCHEMAS IN DATABASE IDENTIFIER($ENV_DB);

SELECT COUNT(*) AS SOURCE_ROWS FROM IDENTIFIER($SOURCE_TABLE);
```

### `sql/03_run_training.sql`

Copy code

```
-- =============================================================================
-- MLOps CI/CD with DCM Projects: run the training pipeline
-- Runs the DEV training task graph once (prepare_data -> training -> evaluate)
-- and waits for it to finish, then shows the status of each task in that run.
-- evaluate sets the model's default version, which 04_run_inference.sql
-- serves. A run takes roughly 10 to 20 minutes, most of it starting the
-- training compute pool.
-- =============================================================================

SET ROLE_NAME = 'COOKBOOK_MLOPS_WITH_DCM_ROLE';
SET ENV_WH    = 'COOKBOOK_MLOPS_WITH_DCM_WH_DEV';
SET PIPELINE  = 'COOKBOOK_MLOPS_WITH_DCM_DEV.PIPELINE';
SET ROOT_TASK = 'COOKBOOK_MLOPS_WITH_DCM_DEV.PIPELINE.TRAIN_PIPELINE';

USE ROLE IDENTIFIER($ROLE_NAME);
USE WAREHOUSE IDENTIFIER($ENV_WH);
USE SCHEMA IDENTIFIER($PIPELINE);

-- AWAIT returns when the whole graph, including the finalizer, has finished.
EXECUTE TASK IDENTIFIER($ROOT_TASK) AWAIT;

-- One row per task in the latest run. Expect SUCCEEDED for all four
-- (three steps and the finalizer).
WITH history AS (
  SELECT *
  FROM TABLE(INFORMATION_SCHEMA.TASK_HISTORY(RESULT_LIMIT => 1000))
  WHERE DATABASE_NAME = 'COOKBOOK_MLOPS_WITH_DCM_DEV' AND SCHEMA_NAME = 'PIPELINE'
),
latest AS (
  SELECT GRAPH_RUN_GROUP_ID
  FROM history
  WHERE NAME = 'TRAIN_PIPELINE'
  ORDER BY SCHEDULED_TIME DESC
  LIMIT 1
)
SELECT h.NAME, h.STATE, h.RETURN_VALUE, h.ERROR_MESSAGE,
       DATEDIFF('second', h.QUERY_START_TIME, h.COMPLETED_TIME) AS SECONDS
FROM history h
JOIN latest USING (GRAPH_RUN_GROUP_ID)
ORDER BY h.QUERY_START_TIME;
```

### `sql/04_run_inference.sql`

Copy code

```
-- =============================================================================
-- MLOps CI/CD with DCM Projects: run the inference pipeline
-- Runs the DEV inference task graph once (deploy_service -> monitor_model)
-- and waits for it to finish, then shows the status of each task in that run.
-- It serves and scores the model's default version, so run
-- 03_run_training.sql at least once first. A run takes roughly 10 minutes,
-- most of it starting the inference compute pool and service.
-- =============================================================================

SET ROLE_NAME = 'COOKBOOK_MLOPS_WITH_DCM_ROLE';
SET ENV_WH    = 'COOKBOOK_MLOPS_WITH_DCM_WH_DEV';
SET PIPELINE  = 'COOKBOOK_MLOPS_WITH_DCM_DEV.PIPELINE';
SET ROOT_TASK = 'COOKBOOK_MLOPS_WITH_DCM_DEV.PIPELINE.INFERENCE_PIPELINE';

USE ROLE IDENTIFIER($ROLE_NAME);
USE WAREHOUSE IDENTIFIER($ENV_WH);
USE SCHEMA IDENTIFIER($PIPELINE);

-- AWAIT returns when the whole graph, including the finalizer, has finished.
EXECUTE TASK IDENTIFIER($ROOT_TASK) AWAIT;

-- One row per task in the latest run. Expect SUCCEEDED for all three
-- (two steps and the finalizer).
WITH history AS (
  SELECT *
  FROM TABLE(INFORMATION_SCHEMA.TASK_HISTORY(RESULT_LIMIT => 1000))
  WHERE DATABASE_NAME = 'COOKBOOK_MLOPS_WITH_DCM_DEV' AND SCHEMA_NAME = 'PIPELINE'
),
latest AS (
  SELECT GRAPH_RUN_GROUP_ID
  FROM history
  WHERE NAME = 'INFERENCE_PIPELINE'
  ORDER BY SCHEDULED_TIME DESC
  LIMIT 1
)
SELECT h.NAME, h.STATE, h.RETURN_VALUE, h.ERROR_MESSAGE,
       DATEDIFF('second', h.QUERY_START_TIME, h.COMPLETED_TIME) AS SECONDS
FROM history h
JOIN latest USING (GRAPH_RUN_GROUP_ID)
ORDER BY h.QUERY_START_TIME;
```

### `sql/05_cicd.sql`

Copy code

```
-- =============================================================================
-- MLOps CI/CD with DCM Projects: CI/CD environments (optional)
-- Adds STAGE and PROD: their compute pools and ML pipeline DCM project
-- objects, a deployer role per environment, and a GitHub Actions service user
-- per environment that signs in with workload identity federation (OIDC), so
-- no Snowflake secret is stored in GitHub. Run after 01_setup.sql, then run
-- sql/02_environment.sql once with ENV = 'STAGE' and once with ENV = 'PROD'.
-- =============================================================================

-- Set GITHUB_REPO to the owner/name of the repository that holds this recipe.
-- It is the only value here you must change; the other names are fixed.
SET GITHUB_REPO   = 'my-org/mlops-with-dcm';

SET DB            = 'COOKBOOK_MLOPS_WITH_DCM';
SET WH            = 'COOKBOOK_MLOPS_WITH_DCM_WH';
SET EMAIL_INT     = 'COOKBOOK_MLOPS_WITH_DCM_EMAIL_INT';
SET NET_POLICY    = 'COOKBOOK_MLOPS_WITH_DCM_GITHUB_POLICY';

SET STAGE_ROLE    = 'COOKBOOK_MLOPS_WITH_DCM_DEPLOYER_STAGE';
SET STAGE_USER    = 'COOKBOOK_MLOPS_WITH_DCM_CI_STAGE';
SET STAGE_TRAIN   = 'COOKBOOK_MLOPS_WITH_DCM_CPU_STAGE';
SET STAGE_INFER   = 'COOKBOOK_MLOPS_WITH_DCM_INFERENCE_CP_STAGE';
SET STAGE_P_ML    = 'COOKBOOK_MLOPS_WITH_DCM.PROJECTS.ML_PIPELINE_STAGE';

SET PROD_ROLE     = 'COOKBOOK_MLOPS_WITH_DCM_DEPLOYER_PROD';
SET PROD_USER     = 'COOKBOOK_MLOPS_WITH_DCM_CI_PROD';
SET PROD_TRAIN    = 'COOKBOOK_MLOPS_WITH_DCM_CPU_PROD';
SET PROD_INFER    = 'COOKBOOK_MLOPS_WITH_DCM_INFERENCE_CP_PROD';
SET PROD_P_ML     = 'COOKBOOK_MLOPS_WITH_DCM.PROJECTS.ML_PIPELINE_PROD';

-- GitHub's OIDC subject claim for a job that runs in a GitHub environment.
SET STAGE_SUBJECT = 'repo:' || $GITHUB_REPO || ':environment:STAGE';
SET PROD_SUBJECT  = 'repo:' || $GITHUB_REPO || ':environment:PROD';

USE ROLE ACCOUNTADMIN;

-- -----------------------------------------------------------------------------
-- 1. Network policy: GitHub-hosted runner IP ranges, maintained by Snowflake
-- -----------------------------------------------------------------------------
CREATE NETWORK POLICY IF NOT EXISTS IDENTIFIER($NET_POLICY)
  ALLOWED_NETWORK_RULE_LIST = ('SNOWFLAKE.NETWORK_SECURITY.GITHUBACTIONS_GLOBAL')
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (CI service users only)';

-- -----------------------------------------------------------------------------
-- 2. Compute pools
-- -----------------------------------------------------------------------------
CREATE COMPUTE POOL IF NOT EXISTS IDENTIFIER($STAGE_TRAIN)
  MIN_NODES = 1 MAX_NODES = 1 INSTANCE_FAMILY = CPU_X64_S
  AUTO_RESUME = TRUE AUTO_SUSPEND_SECS = 300 INITIALLY_SUSPENDED = TRUE
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (STAGE training)';
CREATE COMPUTE POOL IF NOT EXISTS IDENTIFIER($STAGE_INFER)
  MIN_NODES = 1 MAX_NODES = 2 INSTANCE_FAMILY = CPU_X64_L
  AUTO_RESUME = TRUE AUTO_SUSPEND_SECS = 300 INITIALLY_SUSPENDED = TRUE
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (STAGE inference)';
CREATE COMPUTE POOL IF NOT EXISTS IDENTIFIER($PROD_TRAIN)
  MIN_NODES = 1 MAX_NODES = 1 INSTANCE_FAMILY = CPU_X64_S
  AUTO_RESUME = TRUE AUTO_SUSPEND_SECS = 300 INITIALLY_SUSPENDED = TRUE
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (PROD training)';
CREATE COMPUTE POOL IF NOT EXISTS IDENTIFIER($PROD_INFER)
  MIN_NODES = 1 MAX_NODES = 2 INSTANCE_FAMILY = CPU_X64_L
  AUTO_RESUME = TRUE AUTO_SUSPEND_SECS = 300 INITIALLY_SUSPENDED = TRUE
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (PROD inference)';

-- -----------------------------------------------------------------------------
-- 3. Deployer roles: the same privileges as the DEV recipe role, scoped to
--    one environment's pools and DCM project object
-- -----------------------------------------------------------------------------
CREATE ROLE IF NOT EXISTS IDENTIFIER($STAGE_ROLE) COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (STAGE deploys)';
CREATE ROLE IF NOT EXISTS IDENTIFIER($PROD_ROLE)  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (PROD deploys)';
GRANT ROLE IDENTIFIER($STAGE_ROLE) TO ROLE SYSADMIN;
GRANT ROLE IDENTIFIER($PROD_ROLE)  TO ROLE SYSADMIN;

-- sql/02_environment.sql creates each environment as ACCOUNTADMIN and hands
-- it to the deployer role, so the role needs no CREATE DATABASE or
-- CREATE WAREHOUSE.
GRANT EXECUTE TASK ON ACCOUNT TO ROLE IDENTIFIER($STAGE_ROLE);
GRANT EXECUTE TASK ON ACCOUNT TO ROLE IDENTIFIER($PROD_ROLE);

GRANT USAGE ON DATABASE IDENTIFIER($DB) TO ROLE IDENTIFIER($STAGE_ROLE);
GRANT USAGE ON DATABASE IDENTIFIER($DB) TO ROLE IDENTIFIER($PROD_ROLE);
GRANT USAGE ON SCHEMA COOKBOOK_MLOPS_WITH_DCM.PROJECTS TO ROLE IDENTIFIER($STAGE_ROLE);
GRANT USAGE ON SCHEMA COOKBOOK_MLOPS_WITH_DCM.PROJECTS TO ROLE IDENTIFIER($PROD_ROLE);

GRANT USAGE ON WAREHOUSE IDENTIFIER($WH) TO ROLE IDENTIFIER($STAGE_ROLE);
GRANT USAGE ON WAREHOUSE IDENTIFIER($WH) TO ROLE IDENTIFIER($PROD_ROLE);
GRANT USAGE ON INTEGRATION IDENTIFIER($EMAIL_INT) TO ROLE IDENTIFIER($STAGE_ROLE);
GRANT USAGE ON INTEGRATION IDENTIFIER($EMAIL_INT) TO ROLE IDENTIFIER($PROD_ROLE);

GRANT USAGE, MONITOR, OPERATE ON COMPUTE POOL IDENTIFIER($STAGE_TRAIN) TO ROLE IDENTIFIER($STAGE_ROLE);
GRANT USAGE, MONITOR, OPERATE ON COMPUTE POOL IDENTIFIER($STAGE_INFER) TO ROLE IDENTIFIER($STAGE_ROLE);
GRANT USAGE, MONITOR, OPERATE ON COMPUTE POOL IDENTIFIER($PROD_TRAIN)  TO ROLE IDENTIFIER($PROD_ROLE);
GRANT USAGE, MONITOR, OPERATE ON COMPUTE POOL IDENTIFIER($PROD_INFER)  TO ROLE IDENTIFIER($PROD_ROLE);

-- -----------------------------------------------------------------------------
-- 4. ML pipeline DCM project objects, each owned by its environment's deployer role
-- -----------------------------------------------------------------------------
CREATE DCM PROJECT IF NOT EXISTS IDENTIFIER($STAGE_P_ML);
CREATE DCM PROJECT IF NOT EXISTS IDENTIFIER($PROD_P_ML);
GRANT OWNERSHIP ON DCM PROJECT IDENTIFIER($STAGE_P_ML) TO ROLE IDENTIFIER($STAGE_ROLE) COPY CURRENT GRANTS;
GRANT OWNERSHIP ON DCM PROJECT IDENTIFIER($PROD_P_ML)  TO ROLE IDENTIFIER($PROD_ROLE)  COPY CURRENT GRANTS;

-- -----------------------------------------------------------------------------
-- 5. GitHub Actions service users: OIDC sign-in, no password or key, and the
--    network policy applied to these users only (not the account)
-- -----------------------------------------------------------------------------
CREATE USER IF NOT EXISTS IDENTIFIER($STAGE_USER)
  TYPE = SERVICE
  WORKLOAD_IDENTITY = (
    TYPE = OIDC
    ISSUER = 'https://token.actions.githubusercontent.com'
    SUBJECT = $STAGE_SUBJECT
  )
  DEFAULT_ROLE = $STAGE_ROLE
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (GitHub Actions, STAGE)';
CREATE USER IF NOT EXISTS IDENTIFIER($PROD_USER)
  TYPE = SERVICE
  WORKLOAD_IDENTITY = (
    TYPE = OIDC
    ISSUER = 'https://token.actions.githubusercontent.com'
    SUBJECT = $PROD_SUBJECT
  )
  DEFAULT_ROLE = $PROD_ROLE
  COMMENT = 'Snowflake ML Cookbook: mlops-with-dcm (GitHub Actions, PROD)';

GRANT ROLE IDENTIFIER($STAGE_ROLE) TO USER IDENTIFIER($STAGE_USER);
GRANT ROLE IDENTIFIER($PROD_ROLE)  TO USER IDENTIFIER($PROD_USER);
ALTER USER IDENTIFIER($STAGE_USER) SET NETWORK_POLICY = $NET_POLICY;
ALTER USER IDENTIFIER($PROD_USER)  SET NETWORK_POLICY = $NET_POLICY;

DESC USER IDENTIFIER($STAGE_USER);
```

### `sql/99_teardown.sql`

Copy code

```
-- =============================================================================
-- MLOps CI/CD with DCM Projects: teardown
-- Drops everything the recipe created, and nothing it did not: the objects
-- from 01_setup.sql and 05_cicd.sql, and each environment's database and
-- warehouse from 02_environment.sql. Safe to run when
-- 05_cicd.sql was never run. No account-level setting is changed by setup.
-- =============================================================================

-- The same SET values as setup, never separate literals.
SET DB             = 'COOKBOOK_MLOPS_WITH_DCM';
SET WH             = 'COOKBOOK_MLOPS_WITH_DCM_WH';
SET ROLE_NAME      = 'COOKBOOK_MLOPS_WITH_DCM_ROLE';
SET EMAIL_INT      = 'COOKBOOK_MLOPS_WITH_DCM_EMAIL_INT';
SET NET_POLICY     = 'COOKBOOK_MLOPS_WITH_DCM_GITHUB_POLICY';
SET STAGE_ROLE     = 'COOKBOOK_MLOPS_WITH_DCM_DEPLOYER_STAGE';
SET PROD_ROLE      = 'COOKBOOK_MLOPS_WITH_DCM_DEPLOYER_PROD';
SET STAGE_USER     = 'COOKBOOK_MLOPS_WITH_DCM_CI_STAGE';
SET PROD_USER      = 'COOKBOOK_MLOPS_WITH_DCM_CI_PROD';

SET DEV_TRAIN      = 'COOKBOOK_MLOPS_WITH_DCM_CPU_DEV';
SET DEV_INFER      = 'COOKBOOK_MLOPS_WITH_DCM_INFERENCE_CP_DEV';
SET STAGE_TRAIN    = 'COOKBOOK_MLOPS_WITH_DCM_CPU_STAGE';
SET STAGE_INFER    = 'COOKBOOK_MLOPS_WITH_DCM_INFERENCE_CP_STAGE';
SET PROD_TRAIN     = 'COOKBOOK_MLOPS_WITH_DCM_CPU_PROD';
SET PROD_INFER     = 'COOKBOOK_MLOPS_WITH_DCM_INFERENCE_CP_PROD';

-- Created by sql/02_environment.sql, one set per environment.
SET DEV_DB         = 'COOKBOOK_MLOPS_WITH_DCM_DEV';
SET DEV_WH         = 'COOKBOOK_MLOPS_WITH_DCM_WH_DEV';
SET STAGE_DB       = 'COOKBOOK_MLOPS_WITH_DCM_STAGE';
SET STAGE_WH       = 'COOKBOOK_MLOPS_WITH_DCM_WH_STAGE';
SET PROD_DB        = 'COOKBOOK_MLOPS_WITH_DCM_PROD';
SET PROD_WH        = 'COOKBOOK_MLOPS_WITH_DCM_WH_PROD';

USE ROLE ACCOUNTADMIN;

-- 1. Stop the pools first: STOP ALL deletes the inference services and any
--    running ML Job, so the pools and databases can be dropped.
ALTER COMPUTE POOL IF EXISTS IDENTIFIER($DEV_INFER)   STOP ALL;
ALTER COMPUTE POOL IF EXISTS IDENTIFIER($DEV_TRAIN)   STOP ALL;
ALTER COMPUTE POOL IF EXISTS IDENTIFIER($STAGE_INFER) STOP ALL;
ALTER COMPUTE POOL IF EXISTS IDENTIFIER($STAGE_TRAIN) STOP ALL;
ALTER COMPUTE POOL IF EXISTS IDENTIFIER($PROD_INFER)  STOP ALL;
ALTER COMPUTE POOL IF EXISTS IDENTIFIER($PROD_TRAIN)  STOP ALL;

-- 2. Environment databases and warehouses. Dropping a database also drops the
--    tasks and Code Bundle DCM deployed into it, and the Feature Store,
--    datasets, models, monitors, and experiments the pipeline created.
DROP DATABASE  IF EXISTS IDENTIFIER($DEV_DB);
DROP DATABASE  IF EXISTS IDENTIFIER($STAGE_DB);
DROP DATABASE  IF EXISTS IDENTIFIER($PROD_DB);
DROP WAREHOUSE IF EXISTS IDENTIFIER($DEV_WH);
DROP WAREHOUSE IF EXISTS IDENTIFIER($STAGE_WH);
DROP WAREHOUSE IF EXISTS IDENTIFIER($PROD_WH);

-- 3. Objects from 05_cicd.sql. Users go before the network policy they use.
DROP USER           IF EXISTS IDENTIFIER($STAGE_USER);
DROP USER           IF EXISTS IDENTIFIER($PROD_USER);
DROP NETWORK POLICY IF EXISTS IDENTIFIER($NET_POLICY);

-- 4. Account objects from 01_setup.sql and 05_cicd.sql. The DCM project
--    objects live in the recipe database and go with it.
DROP COMPUTE POOL IF EXISTS IDENTIFIER($DEV_INFER);
DROP COMPUTE POOL IF EXISTS IDENTIFIER($DEV_TRAIN);
DROP COMPUTE POOL IF EXISTS IDENTIFIER($STAGE_INFER);
DROP COMPUTE POOL IF EXISTS IDENTIFIER($STAGE_TRAIN);
DROP COMPUTE POOL IF EXISTS IDENTIFIER($PROD_INFER);
DROP COMPUTE POOL IF EXISTS IDENTIFIER($PROD_TRAIN);
DROP INTEGRATION  IF EXISTS IDENTIFIER($EMAIL_INT);
DROP DATABASE     IF EXISTS IDENTIFIER($DB);
DROP WAREHOUSE    IF EXISTS IDENTIFIER($WH);
DROP ROLE         IF EXISTS IDENTIFIER($STAGE_ROLE);
DROP ROLE         IF EXISTS IDENTIFIER($PROD_ROLE);
DROP ROLE         IF EXISTS IDENTIFIER($ROLE_NAME);

-- Confirm nothing is left. Every SHOW returns zero rows.
SHOW DATABASES        LIKE 'COOKBOOK_MLOPS_WITH_DCM%';
SHOW WAREHOUSES       LIKE 'COOKBOOK_MLOPS_WITH_DCM%';
SHOW ROLES            LIKE 'COOKBOOK_MLOPS_WITH_DCM%';
SHOW COMPUTE POOLS    LIKE 'COOKBOOK_MLOPS_WITH_DCM%';
SHOW INTEGRATIONS     LIKE 'COOKBOOK_MLOPS_WITH_DCM%';
SHOW USERS            LIKE 'COOKBOOK_MLOPS_WITH_DCM%';
SHOW NETWORK POLICIES LIKE 'COOKBOOK_MLOPS_WITH_DCM%';
```
