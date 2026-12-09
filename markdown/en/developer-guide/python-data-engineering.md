# Python data engineering on Snowflake

Load, transform, test and schedule your pipelines in the Python you already write (pandas, DataFrames, dbt or plain Python). Your code runs on Snowflake compute, next to your governed data. No data to copy out, and no clusters to provision, tune or patch.

Develop your Python in the IDE you already use, test it against Snowflake, deploy it from Git as a [Code Bundle](/developer-guide/code-bundles/code-bundles), and [run it on a schedule with a Snowflake task](/developer-guide/code-bundles/code-bundles#scheduling-with-tasks), with no rewrite into stored procedures. Snowflake runs it on the right compute: a warehouse for data work, or [Snowpark Container Services](/developer-guide/snowpark-container-services/overview) when you need GPUs or a custom image. When your pipeline feeds machine learning, the same DataFrames flow into [Snowflake ML](/developer-guide/snowflake-ml/overview) for features, training and inference.

## Start here in Python

Pick the first job you want to try. Each example shows what to install, connects with your default connection, and runs on Snowflake compute.

Note

These examples use the default connection in your `connections.toml` file. Set a warehouse in that connection, plus a database and schema where you can create temporary objects. The UDF and Polars examples create temporary objects there, and fail if the connection doesn’t set a database and schema. The connector looks for the file in `SNOWFLAKE_HOME`, then `~/.snowflake/`, then OS-specific paths. For setup, see [Connecting using the connections.toml file](/developer-guide/python-connector/python-connector-connect#label-python-connection-toml).

The examples query the `SNOWFLAKE_SAMPLE_DATA` database. If you don’t see it in your account, see [Use the sample database](/user-guide/sample-data-using).

Snowpark DataFrameSnowpark + PolarsYour own Python function (UDF)pandas on Snowflake

Copy code

```
# pip install snowflake-snowpark-python
from snowflake.snowpark import Session
from snowflake.snowpark.functions import col, sum as sum_

session = Session.builder.create()  # uses your default connection
orders = session.table("SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.ORDERS")
(orders.group_by("O_ORDERSTATUS")
       .agg(sum_(col("O_TOTALPRICE")).alias("REVENUE"))
       .show())
```

Copy code

```
# pip install snowflake-snowpark-python "polars>=1.0"
from snowflake.snowpark import Session
from snowflake.snowpark.functions import col, sum as sum_

session = Session.builder.create()  # uses your default connection
revenue = (session.table("SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.ORDERS")
           .group_by("O_ORDERSTATUS")
           .agg(sum_(col("O_TOTALPRICE")).alias("REVENUE")))  # runs on the warehouse
df = revenue.to_polars()  # only the small result comes back, as a Polars DataFrame
print(df.sort("REVENUE", descending=True))
```

Do the heavy filtering, joining and aggregation with Snowpark DataFrames, then call `to_polars()` to keep working in Polars. Only the result comes back to your machine.

Copy code

```
# pip install snowflake-snowpark-python
from snowflake.snowpark import Session
from snowflake.snowpark.functions import udf, col

session = Session.builder.create()

@udf  # your Python runs on Snowflake compute, next to the data
def order_size(price: float) -> str:
    return "large" if price > 300000 else "standard"

orders = session.table("SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.ORDERS")
(orders.select("O_ORDERKEY", order_size(col("O_TOTALPRICE")).alias("SIZE"))
      .show())
```

Copy code

```
# pip install "snowflake-snowpark-python[modin]"
import modin.pandas as pd
import snowflake.snowpark.modin.plugin  # registers pandas on Snowflake
from snowflake.snowpark import Session

Session.builder.create()  # pandas on Snowflake needs an active session
df = pd.read_snowflake("SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.ORDERS")
print(df.groupby("O_ORDERSTATUS")["O_TOTALPRICE"].sum())
```

### More examples and tutorials

When you’re ready for a complete pipeline, try one of these:

- [Getting Started with Data Engineering using Snowflake Notebooks](https://www.snowflake.com/en/developers/guides/data-engineering-with-notebooks/): Ingest Excel files with Snowpark, transform and aggregate data with Snowpark DataFrames, schedule the pipeline as a task graph, and deploy it with Git, Snowflake CLI and GitHub Actions.
- [Data Engineering Pipeline with pandas on Snowflake](https://www.snowflake.com/en/developers/guides/data-engineering-pipelines-with-snowpark-pandas/): Build a customer profile table from sample data with pandas on Snowflake, then schedule it with a serverless task.
- [Tutorial 2: Create and manage tasks and task graphs (DAGs)](/developer-guide/snowflake-python-api/tutorials/tutorial-2): Define, deploy and run a task graph in Python with the Snowflake Python APIs.
- [Snowpark for Python demos](https://github.com/Snowflake-Labs/snowpark-python-demos): End-to-end examples on GitHub, including data engineering pipelines, machine learning workflows, Apache Iceberg™ tables and PySpark migration.

## What do you need to do?

Find the job you’re doing. Each row gives the Python way to do it on Snowflake, where your code runs, and the page to start from:

| Job | The Python way on Snowflake | Where it runs | Start here |
| --- | --- | --- | --- |
| Load data from files, APIs and databases | Snowpark DataFrame readers for files on stages (including large XML files with the rowTag reader), the Snowpark DB-API and JDBC readers for external databases, Python stored procedures with [external network access](/developer-guide/external-network-access/external-network-access-overview) for APIs, [Openflow](/user-guide/data-integration/openflow/about) for managed connectors | Warehouse, next to the data | [Load data with Python](/developer-guide/snowpark/python/working-with-dataframes#label-snowpark-python-dataframe-stages); [Ingest data with Snowpark](#label-python-data-engineering-ingest) |
| Clean and transform data | pandas on Snowflake (same pandas API, no local memory limit) or Snowpark DataFrames. Bring the reduced result into Polars with `to_polars()`. | Pushed down as SQL to a warehouse. `to_polars()` results come back to your Python client. | [pandas on Snowflake guide](/developer-guide/snowpark/python/pandas-on-snowflake); [Snowpark DataFrames](/developer-guide/snowpark/python/working-with-dataframes); [to\_polars() reference](https://docs.snowflake.com/en/developer-guide/snowpark/reference/python/latest/snowpark/api/snowflake.snowpark.DataFrame.to_polars) |
| Apply custom Python and open-source libraries | UDFs, UDTFs and vectorized UDFs, with PyPI packages from [Artifact Repository](/developer-guide/udf/python/udf-python-packages) | Python sandbox on the warehouse | [Snowpark Python developer guide](/developer-guide/snowpark/python/index) |
| Prepare features and train, register and run ML models | Snowflake ML: Feature Store feature views defined on Snowpark DataFrames, training on Container Runtime, Model Registry, and batch inference on Snowpark DataFrames | Warehouse for feature pipelines, Container Runtime for training and inference | [Extend your pipelines to ML](#label-python-data-engineering-ml); [Snowflake ML](/developer-guide/snowflake-ml/overview) |
| Model and test transforms with dbt | dbt Projects on Snowflake, including Python models | Warehouse | [dbt Projects guide](/user-guide/data-engineering/dbt-projects-on-snowflake) |
| Test before you deploy | pytest against a Snowflake session, using a development database or schema | Your laptop or CI, running on a Snowflake warehouse | [Writing tests for Snowpark Python](/developer-guide/snowpark/python/testing-python-snowpark) |
| Package and deploy | Code Bundles, deployed from Git and CI with Snowflake CLI or GitHub Actions, with dependencies from Artifact Repository | CI, then Snowflake | [Code Bundles](/developer-guide/code-bundles/code-bundles); [Build, test and ship](#label-python-data-engineering-build-test-ship) |
| Schedule and orchestrate | Snowflake tasks and task graphs that run your Code Bundles, stored procedures or dbt projects, or Airflow, Dagster and Prefect | Snowflake tasks, or your orchestrator calling Snowflake | [Schedule and orchestrate](#label-python-data-engineering-schedule) |
| Monitor and debug | Logging and tracing to event tables, query history, Cortex Code | Snowflake | [Observability for Python](/developer-guide/logging-tracing/logging-tracing-overview) |
| Run heavy, GPU or custom-image jobs | Snowflake Container Runtime, Snowpark Container Services | Snowflake-managed containers | [Container Runtime guide](/developer-guide/container-runtime/overview) |
| Move existing connector and pandas jobs in | Replace `fetch_pandas_all()` and local transforms with pandas on Snowflake or Snowpark, then deploy the job as a Code Bundle and schedule it with a task | Warehouse instead of Airflow, ECS or Lambda workers | [Bring existing Python jobs into Snowflake](#label-python-data-engineering-migrate) |
| Bring existing PySpark code | Snowpark Connect for Spark | Warehouse | [Snowpark Connect overview](/developer-guide/snowpark-connect/snowpark-connect-overview) |

Expand

Show lessSee more

## Where does my code run?

Your Python starts wherever you run it, but the heavy work runs in Snowflake. There are three ways your code runs, and each is triggered by the code you write:

| Where | What runs there | Triggered by |
| --- | --- | --- |
| Your client | Where your code starts: your laptop, Airflow, CI or a notebook. The heavy work runs in Snowflake. | `Session.builder.create()` |
| Warehouse | SQL pushdown for DataFrame and pandas operations, plus the Python sandbox where UDFs, stored procedures and tasks run. Only results you collect (`to_pandas()`, `to_polars()`, `collect()`, `show()`) come back to your machine. [Serverless tasks](/user-guide/tasks-intro#label-tasks-compute-resources-serverless) get compute without a warehouse you manage. | DataFrame and pandas operations (pushed down as SQL); UDFs, UDTFs, vectorized UDFs and stored procedures (Python sandbox); Code Bundles on a warehouse; Snowpark Connect Spark jobs |
| Containers | Snowflake Container Runtime and Snowpark Container Services, for GPU, custom-image or system-dependency jobs. | Container Runtime jobs, Snowpark Container Services services, Code Bundles on a compute pool |

Expand

Show lessSee more

### Which should I use?

Use the following table to choose where your job runs:

| If your job… | Use | Why |
| --- | --- | --- |
| Is filters, joins, aggregations or reshaping you’d write in pandas or SQL | pandas on Snowflake or Snowpark DataFrames | Pushed down as SQL, scales with the warehouse, no local memory limit |
| Is analysis or last-mile reshaping you’d rather write in Polars, on a result that fits in memory | Snowpark DataFrames to filter, join and aggregate, then `to_polars()` | The heavy work runs on the warehouse. Only the reduced result comes back, as a Polars DataFrame |
| Needs your own Python logic or an open-source library per row or per batch | UDFs, UDTFs or vectorized UDFs | Runs your Python in a sandbox on the warehouse, next to the data |
| Needs a GPU, a custom image, or system-level dependencies | Snowflake Container Runtime or Snowpark Container Services | Snowflake-managed containers with your image and dependencies |
| Turns prepared data into features, trained models or predictions | Snowflake ML, starting from your Snowpark DataFrames | Features, training and inference stay next to the governed data your pipeline already produced |
| Is a multi-step job that should run without your laptop or an external worker | A Code Bundle, scheduled with a Snowflake task | Runs your Python project on a schedule in Snowflake, with no client or external worker and no rewrite into a stored procedure |

Expand

Show lessSee more

## Build, test and ship

- **Write:** Write code in a local IDE (VS Code, PyCharm, Jupyter), or in Workspaces and Snowflake Notebooks. Cortex Code helps write, migrate and debug Snowpark code. See [Workspaces](/user-guide/ui-snowsight/workspaces), [Notebooks in Workspaces](/user-guide/ui-snowsight/notebooks-in-workspaces/notebooks-in-workspaces-overview) and [Cortex Code](/user-guide/cortex-code/cortex-code).
- **Test:** Run your pytest suite against a Snowflake session, using a development database or schema, so your tests exercise the same engine your pipeline runs on in production. Use a pytest fixture to create the session once and share it across tests of your DataFrame transformations, UDFs and stored procedures. See [Writing tests for Snowpark Python](/developer-guide/snowpark/python/testing-python-snowpark).
- **Package and deploy with Code Bundles:** Code Bundles are the recommended way to deploy Python code to Snowflake. Keep your project in Git, describe it in a `code_bundle.yml` file, and upload and run it with a single command from your CI pipeline, with no containers to build and no rewrite into stored procedures. Snowflake injects a Snowpark session at runtime, so your code doesn’t manage connection credentials. Run a bundle on a warehouse or a compute pool. See [Code Bundles](/developer-guide/code-bundles/code-bundles).
- **Manage dependencies:** Use Artifact Repository with the shared PyPI repository (`snowflake.snowpark.pypi_shared_repository`), [customer-hosted repositories](/developer-guide/udf/python/customer-hosted-python-artifact-repositories) or private wheels. See [Using third-party packages](/developer-guide/udf/python/udf-python-packages).
- **Automate:** Drive Code Bundle deployments from CI with Snowflake CLI and Git in Snowflake, and manage the surrounding objects with DCM Projects. See [Snowflake CLI](/developer-guide/snowflake-cli/index), [Git in Snowflake](/developer-guide/git/git-overview), [DCM Projects](/developer-guide/snowflake-cli/data-pipelines/dcm-projects) and [DevOps with Snowflake](/developer-guide/builders/devops-with-snowflake).
- **Monitor and debug:** Use logging and tracing to event tables, query history for pushed-down DataFrame work, and Cortex Code to explain failures. See [Logging, tracing, and metrics](/developer-guide/logging-tracing/logging-tracing-overview), [Query History](/user-guide/ui-snowsight-activity) and [Cortex Code](/user-guide/cortex-code/cortex-code).

The following diagram shows where these tools fit in the DevOps lifecycle:

![DevOps lifecycle with Snowflake, shown as a CI/CD loop. Code and build use Snowflake Notebooks, Snowpark APIs, Git integration and Code Bundles. Release and deploy use Snowflake CLI, EXECUTE IMMEDIATE FROM, the Python API and DCM CREATE OR ALTER. Operate and monitor use Snowflake Trail.](/static/images/devops-lifecycle-snowflake.png)

## Schedule and orchestrate

- [Code Bundles, scheduled with Snowflake tasks](/developer-guide/code-bundles/code-bundles#scheduling-with-tasks): run your Python project on a schedule, with no rewrite into a UDF or stored procedure.
- [Tasks and task graphs, defined in Python (Snowflake Python APIs)](/developer-guide/snowflake-python-api/snowflake-python-managing-tasks)
- [dbt Projects schedules](/user-guide/data-engineering/dbt-projects-on-snowflake)
- Apache Airflow with the [Snowflake provider](https://airflow.apache.org/docs/apache-airflow-providers-snowflake/stable/index.html)
- [Dagster](https://dagster.io/docs/integrations/libraries/snowflake) and [Prefect](https://www.prefect.io/docs/integrations/prefect-snowflake) integrations

## Ingest data with Snowpark

Pull data into Snowflake from the same Python code that transforms it. Each of these readers returns a Snowpark DataFrame that you can keep transforming or save to a table:

- **External databases with the DB-API:** `session.read.dbapi()` reads from SQL Server, Oracle, PostgreSQL, MySQL and Databricks through standard Python DB-API 2.0 drivers, and can split the read into partitions that run in parallel. See [Using the Snowpark Python DB-API](/developer-guide/snowpark/python/reading-data-from-external-sources).
- **External databases with JDBC (preview):** `session.read.jdbc()` reads through JDBC drivers, with parameters similar to the Spark JDBC API. See [Using the Snowpark Python JDBC](/developer-guide/snowpark/python/snowpark-jdbc).
- **Large XML files:** `session.read.option("rowTag", "<tag>").xml()` loads each matching XML element as a separate row, instead of loading the whole document as a single object. See [Using the Snowpark XML RowTag Reader](/developer-guide/snowpark/python/snowpark-xml-rowtag-reader).

## Work with open formats

- Read and query Snowflake-managed and catalog-linked [Apache Iceberg™ tables](/user-guide/tables-iceberg) from Snowpark DataFrames and pandas on Snowflake, like other tables.
- Read files from [external stages](/user-guide/data-load-overview#label-data-load-overview-external-stages).

## Extend your pipelines to ML

Snowflake ML picks up where your data pipeline leaves off. The Snowpark DataFrames you build for data engineering are the starting point for features, training and inference, so you don’t copy data out to a separate ML platform:

- **Engineer features:** Define Feature Store feature views directly on Snowpark DataFrames. The Feature Store refreshes them incrementally as new data arrives, and serves the same features for training and inference. See [Snowflake Feature Store](/developer-guide/snowflake-ml/feature-store/overview) and [Engineer features](/developer-guide/snowflake-ml/transform-data).
- **Train:** Load training data from Snowpark DataFrames with the DataConnector, and train on Container Runtime with packages such as PyTorch, XGBoost or scikit-learn, on CPUs or GPUs. To start training from your own IDE, dispatch it to Snowflake with ML Jobs. See [Load and write data](/developer-guide/snowflake-ml/load-data), [Container Runtime for ML](/developer-guide/snowflake-ml/container-runtime-ml) and [Snowflake ML Jobs](/developer-guide/snowflake-ml/ml-jobs/overview).
- **Register and run models:** Log models in the Model Registry, then run batch inference on a Snowpark DataFrame as a step in your pipeline. See [Snowflake Model Registry](/developer-guide/snowflake-ml/model-registry/overview) and [Batch inference jobs](/developer-guide/snowflake-ml/inference/batch-inference-jobs).

## Performance and cost, explained for Python developers

- Your DataFrame and pandas work runs on a [virtual warehouse](/user-guide/warehouses-overview) instead of your laptop, a container, or a cluster that you size and patch yourself.
- [pandas on Snowflake](/developer-guide/snowpark/python/pandas-on-snowflake) and Snowpark DataFrames push your operations down to SQL that runs on the warehouse, so local memory no longer limits how much data you can process.
- Use [vectorized UDFs](/developer-guide/udf/python/udf-python-batch) when your Python logic works on batches of rows as pandas DataFrames, and scalar UDFs when it works on one row at a time.
- When you bring results into Polars, `to_polars()` moves large results as parallel Parquet by default. Pass `transport="arrow"` for small results or when you need exact timestamp types. See [to\_polars() reference](https://docs.snowflake.com/en/developer-guide/snowpark/reference/python/latest/snowpark/api/snowflake.snowpark.DataFrame.to_polars).
- You pay for warehouse compute while it runs. See [Understanding compute cost](/user-guide/cost-understanding-compute).

## Bring existing Python jobs into Snowflake

1. **Snowflake Connector for Python and pandas jobs on Airflow, ECS or Lambda:** Move the transform into Snowpark or pandas on Snowflake. Replace `fetch_pandas_all()` and local pandas transforms, then deploy the job as a [Code Bundle](/developer-guide/code-bundles/code-bundles) and schedule it with a task. See [pandas on Snowflake](/developer-guide/snowpark/python/pandas-on-snowflake).
2. **pandas scripts:** Switch to [pandas on Snowflake](/developer-guide/snowpark/python/pandas-on-snowflake).
3. **Polars scripts:** If they read through ADBC, `to_pandas()` + `pl.from_pandas()`, or `COPY INTO` + `pl.scan_parquet()`, replace the read with `to_polars()`. Move filters, joins and aggregations into Snowpark DataFrames first, so less data leaves Snowflake. See [to\_polars() reference](https://docs.snowflake.com/en/developer-guide/snowpark/reference/python/latest/snowpark/api/snowflake.snowpark.DataFrame.to_polars).
4. **Airflow PythonOperator jobs:** Package the Python step as a [Code Bundle](/developer-guide/code-bundles/code-bundles), in the Python you already wrote, and run it on Snowflake compute. Keep Airflow for orchestration if you want it.
5. **Spark jobs:** See [Migrating to Snowpark Connect](/developer-guide/snowpark-connect/snowpark-connect-migration-agent).

## Python package map

Snowflake publishes several Python packages. Use the following table to pick the one you need. For the Python versions that Snowflake supports and how long each one stays supported, see [Snowflake Python Runtime Support](/developer-guide/python-runtime-support-policy).

| Package | Install | Use it for |
| --- | --- | --- |
| [snowflake-snowpark-python](/developer-guide/snowpark/python/index) | `pip install snowflake-snowpark-python` | DataFrames, UDFs, stored procedures |
| [snowflake-snowpark-python[modin]](/developer-guide/snowpark/python/pandas-on-snowflake) | `pip install "snowflake-snowpark-python[modin]"` | pandas on Snowflake |
| polars (with Snowpark) | `pip install snowflake-snowpark-python "polars>=1.0"` | Bring Snowpark query results into Polars DataFrames with `to_polars()` |
| [snowflake (Python APIs)](/developer-guide/snowflake-python-api/snowflake-python-overview) | `pip install snowflake` | Managing objects and resources (includes core and the connector) |
| [snowflake-ml-python](/developer-guide/snowflake-ml/overview) | `pip install snowflake-ml-python` | Feature Store, training, Model Registry |
| [snowflake-connector-python](/developer-guide/python-connector/python-connector) | `pip install snowflake-connector-python` | Low-level SQL client (DB-API) |
| [snowflake-cli](/developer-guide/snowflake-cli/index) | `pip install snowflake-cli` | CLI for deployments, CI/CD, dbt and Git |
| [snowflake-sqlalchemy](/developer-guide/sqlalchemy/sqlalchemy) | `pip install snowflake-sqlalchemy` | SQLAlchemy and Alembic |
| [snowpark-connect](/developer-guide/snowpark-connect/snowpark-connect-overview) | `pip install "snowpark-connect[jdk]"` (add `[iceberg]` for Iceberg) | Running PySpark on Snowflake |

Expand

Show lessSee more
