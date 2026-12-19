# Snowflake CLI

Use Snowflake CLI to run SQL, transfer files, and deploy Snowflake workloads from your terminal.

Snowflake CLI is the preferred command-line client for new installs and new work. It’s an open-source project
available in the [Snowflake CLI Git repository](https://github.com/snowflakedb/snowflake-cli).
SnowSQL is a legacy client and won’t receive new features. Snowflake supports SnowSQL 1.5.x through April 16, 2028.

## Get started

1. [Install Snowflake CLI](/developer-guide/snowflake-cli/installation).
2. Choose how to connect:

   - **At your terminal:** [Sign in and run your first query](/developer-guide/snowflake-cli/connecting/connect) with `snow auth login` (preview) where available. Otherwise, [configure local OAuth manually](/developer-guide/snowflake-cli/connecting/configure-connections#label-snowcli-oauth-local) if your account has it enabled.
   - **In CI/CD or a script:** [Connect with OIDC and workload identity federation](/developer-guide/snowflake-cli/connecting/configure-connections#label-snowcli-wif) if your job can obtain an OIDC token.

## SQL and files

- [SQL statements and scripts](/developer-guide/snowflake-cli/sql/execute-sql): execute SQL from the terminal or a file.
- [Files and stages](/developer-guide/snowflake-cli/stages/manage-stages): upload, download, and list files.

## Projects and deployments

- [Project templates](/developer-guide/snowflake-cli/bootstrap-project/bootstrap): use a Snowflake template or create your own.
- Manage [dbt projects](/developer-guide/snowflake-cli/data-pipelines/dbt-projects) and
  [DCM projects](/developer-guide/snowflake-cli/data-pipelines/dcm-projects) from the CLI.
- Build or deploy with [Snowpark](/developer-guide/snowflake-cli/snowpark/overview),
  [Notebooks](/developer-guide/snowflake-cli/notebooks/use-notebooks),
  [Streamlit](/developer-guide/snowflake-cli/streamlit-apps/overview),
  [Snowflake Native Apps](/developer-guide/snowflake-cli/native-apps/overview), or
  [Snowpark Container Services](/developer-guide/snowflake-cli/services/overview).
- [Sync a remote Git repository](/developer-guide/snowflake-cli/git/overview) to a read-only clone in Snowflake.

## Security considerations

Caution

Some Snowflake CLI commands execute code from your project directory, including subdirectories, or fetch and execute content from remote URLs. Only run Snowflake CLI commands on projects, packages, and SQL sources you trust.

## Reference

- [Connection setup](/developer-guide/snowflake-cli/connecting/configure-connections)
- [Configuration](/developer-guide/snowflake-cli/connecting/configure-cli)
- [About project definition files](/developer-guide/snowflake-cli/project-definitions/about)
- [SnowSQL migration](/user-guide/snowsql-migrate)
- [Snowflake CLI command reference](/developer-guide/snowflake-cli/command-reference/overview)
- [release notes](/release-notes/clients-drivers/snowflake-cli)
