Schema:
:   [ACCOUNT\_USAGE](/sql-reference/account-usage#label-account-usage-views)

# DBT\_PROJECT\_EXECUTION\_HISTORY view

This Account Usage view displays the execution history of [dbt Projects on Snowflake](/user-guide/data-engineering/dbt-projects-on-snowflake). The view retains data for 365 days (1 year).

See also:
:   [DBT\_PROJECT\_EXECUTION\_HISTORY](/sql-reference/functions/dbt_project_execution_history) (Information Schema table function)

## Columns

| Column Name | Data Type | Description |
| --- | --- | --- |
| QUERY\_ID | TEXT | ID of the query associated with the execution. |
| QUERY\_START\_TIME | TIMESTAMP\_LTZ | Time the execution started. |
| QUERY\_END\_TIME | TIMESTAMP\_LTZ | Time the execution ended. |
| USER\_ID | TEXT | Internal/system-generated identifier for the user that initiated the execution. Empty for system-initiated runs. |
| USER\_NAME | TEXT | Name of the user that initiated the execution. Displays SYSTEM for system-initiated runs. |
| OBJECT\_NAME | TEXT | Name of the workspace or dbt project object the execution belonged to. |
| OBJECT\_TYPE | TEXT | Type of object. Possible values: - DBT\_PROJECT - WORKSPACE |
| DATABASE\_ID | TEXT | Internal/system-generated identifier for the database containing the object. |
| DATABASE\_NAME | TEXT | Name of the database containing the object. |
| SCHEMA\_ID | TEXT | Internal/system-generated identifier for the schema containing the object. |
| SCHEMA\_NAME | TEXT | Name of the schema containing the object. |
| WAREHOUSE\_ID | NUMBER | Internal/system-generated identifier for the warehouse used for the execution. |
| WAREHOUSE\_NAME | TEXT | Name of the warehouse used for the execution. |
| COMMAND | TEXT | The [dbt command](https://docs.getdbt.com/reference/dbt-commands) that was run. |
| ARGS | TEXT | The arguments passed to the dbt command. For example, `--target prod`. |
| ERROR\_CODE | TEXT | Error code for the execution, if applicable. |
| ERROR\_MESSAGE | TEXT | Error message describing why the execution failed, if applicable. |
| STATE | TEXT | State of the execution. One of the following values:  - `SUCCESS`: The dbt command completed successfully. - `HANDLED_ERROR`: The dbt command ran but reported a failure, such as a failed model or test. - `UNHANDLED_ERROR`: The execution failed before completing all of its models or tests, for example because the query was canceled or the `profiles.yml` file is invalid.  The distinction between `HANDLED_ERROR` and `UNHANDLED_ERROR` applies only to dbt 1.x projects. For dbt 2.x projects, a failed execution is reported as `HANDLED_ERROR`, even if it fails before running any models or tests (for example, because the `dbt_project.yml` file is invalid). |
| DBT\_VERSION | TEXT | The version of dbt Core used to run the project, such as `1.10.15`. This is the version of the dbt engine, not a version of your dbt project. |
| DBT\_SNOWFLAKE\_VERSION | TEXT | The version of the dbt-snowflake adapter package used for the execution, such as `1.10.3`. This is not a version of your dbt project. |
| ENVIRONMENT | TEXT | The environment (defined in the `env.yml` file) used for this run. For more information, see [Use SQL environment variables and private Git packages](/user-guide/data-engineering/dbt-projects-on-snowflake-environment-variables). |
| WRITEBACK | BOOLEAN | Whether the execution wrote its generated target and log files back to the live version of the dbt project object. This is the effective value for the execution: the `WRITEBACK` value specified in [EXECUTE DBT PROJECT](/sql-reference/sql/execute-dbt-project) if present; otherwise, the object’s `DEFAULT_WRITEBACK` value. `NULL` for executions recorded before this column was available. |
| TARGET\_PATH | TEXT | The dbt target directory used for the execution, relative to the dbt project root, such as `target`. Reflects the `--target-path` flag or a target path environment variable, such as `DBT_TARGET_PATH`, if set; otherwise, the dbt default. `NULL` if the path wasn’t recorded for the execution. |
| LOG\_PATH | TEXT | The dbt log directory used for the execution, relative to the dbt project root, such as `logs`. Reflects the `--log-path` flag or a log path environment variable, such as `DBT_LOG_PATH`, if set; otherwise, the dbt default. `NULL` if the path wasn’t recorded for the execution. |
| LAST\_DEPLOYED\_FROM | VARIANT | An OBJECT that describes the source of the most recent deployment, if the deployment included Git information. It contains `stage_url` when the project was deployed from a Git repository stage without a Git URL, or `git_url` when a Git URL was specified. It also contains `git_commit`, `git_branch`, `user`, and `timestamp` fields. The value is recorded when the execution starts, so later deployments of the project don’t change it. `NULL` for workspace executions, for deployments without Git information, such as deployments from a stage that isn’t a Git repository stage, and for executions recorded before this column was available. This value comes from the `last_deployed_from` column returned by [SHOW DBT PROJECTS](/sql-reference/sql/show-dbt-projects), which has examples of each case. |

Expand

Show lessSee more

## Usage notes

- The latency for this view can be up to 120 minutes (2 hours).
- Data is retained for 365 days (1 year).
- This view includes executions from both dbt project objects and workspaces.
- This view is queried with standard SQL `WHERE` clauses. It doesn’t support the `=>` named-parameter filtering available in the [Information Schema table function](/sql-reference/functions/dbt_project_execution_history). If you only need the last 7 days of history, use the Information Schema table function instead.

## Examples

### Query recent executions for a specific dbt project object

Copy code

```
SELECT
    object_name,
    object_type,
    command,
    args,
    state,
    query_start_time,
    query_end_time,
    user_name
FROM SNOWFLAKE.ACCOUNT_USAGE.DBT_PROJECT_EXECUTION_HISTORY
WHERE database_name = 'ANALYTICS_DB'
  AND schema_name = 'DBT_PROD'
  AND object_name = 'FINANCE_ANALYTICS'
ORDER BY query_start_time DESC
LIMIT 20;
```

### Find failed executions for a specific dbt project object

Copy code

```
SELECT
    object_name,
    database_name,
    schema_name,
    command,
    args,
    error_code,
    error_message,
    query_start_time,
    user_name
FROM SNOWFLAKE.ACCOUNT_USAGE.DBT_PROJECT_EXECUTION_HISTORY
WHERE state != 'SUCCESS'
  AND database_name = 'ANALYTICS_DB'
  AND schema_name = 'DBT_PROD'
ORDER BY query_start_time DESC;
```

### Track dbt version usage across executions

Copy code

```
SELECT
    dbt_version,
    dbt_snowflake_version,
    COUNT(*) AS execution_count,
    MIN(query_start_time) AS first_seen,
    MAX(query_start_time) AS last_seen
FROM SNOWFLAKE.ACCOUNT_USAGE.DBT_PROJECT_EXECUTION_HISTORY
GROUP BY dbt_version, dbt_snowflake_version
ORDER BY last_seen DESC;
```
