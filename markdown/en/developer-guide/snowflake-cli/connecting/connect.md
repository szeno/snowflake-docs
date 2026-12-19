# Sign in and run your first query

Sign in to your Snowflake account, verify your connection, and run a test query from your terminal.

## Connect to Snowflake for the first time

On macOS and Linux, start with `snow auth login` (preview). If you’re on Windows or can’t use the preview, [use another sign-in method](#label-snowcli-alternate-sign-in).

### Sign in on macOS and Linux

Preview: snow auth login

`snow auth login` requires [Snowflake CLI 3.36.0](https://github.com/snowflakedb/snowflake-cli/releases/tag/v3.36.0) or later and an enabled [`SNOWFLAKE$LOCAL_APPLICATION` integration](/user-guide/oauth-local-applications).
If you can’t use the command, [see the sign-in alternatives](#label-snowcli-alternate-sign-in).

Enable the preview in your current terminal:

Copy code

```
export SNOWFLAKE_CLI_FEATURES_ENABLE_AUTH_COMMANDS=true
```

Replace `myorg-myaccount` with your [account identifier](/user-guide/admin-account-identifier) or the private Snowflake account URL from your organization:

Copy code

```
snow auth login myorg-myaccount
```

Finish signing in through your browser. If the browser doesn’t open, use the sign-in link in your terminal.
Snowflake CLI saves the connection and makes it your default, so you don’t need to pass `-c`.

### Use another sign-in method

If you can’t use `snow auth login`, including on Windows, [configure local OAuth manually](/developer-guide/snowflake-cli/connecting/configure-connections#label-snowcli-oauth-local) if your account has local OAuth enabled.

If local OAuth isn’t available, see the [full connection configuration guide](/developer-guide/snowflake-cli/connecting/configure-connections) for other authentication methods. If you’re not sure which method to use, ask your Snowflake administrator.

After you create a connection, [make it the default](/developer-guide/snowflake-cli/command-reference/connection-commands/set-default-connection).

### Verify your connection

Test the default connection before running your first query:

Copy code

```
snow connection test
```

In the output, check for `Status: OK`. Confirm that `Connection name` and `Account` identify the connection and account you intend to use.

## Run your first query

Run a SQL query using the default connection:

Copy code

```
snow sql -q "SELECT 1 AS READY"
```

The result has one row with `1` in the `READY` column. For more examples, see
[Executing SQL statements](/developer-guide/snowflake-cli/sql/execute-sql).

## Optional: Upload the result to a stage

Use a named internal stage on which your role has [`WRITE` and `READ`](/user-guide/security-access-control-privileges#stage-privileges),
or create one in a development schema where your role has `CREATE STAGE`.
Uploading a file to a stage doesn’t load the file into a table.

1. Save the query result to a CSV file in your current directory. This command replaces any existing `first-query.csv`.

   Copy code

   ```
   snow sql -q "SELECT 1 AS READY" --format CSV > first-query.csv
   ```

   Before you continue, check that the command succeeded and the file contains the `READY` header and a row with `1`.
2. If you need a stage, create one. Replace `MY_DB.MY_SCHEMA` with your development database and schema:

   Copy code

   ```
   snow stage create MY_DB.MY_SCHEMA.FIRST_QUERY_STAGE
   ```
3. Upload the CSV file and verify that the stage lists it. In both commands, replace
   `MY_DB.MY_SCHEMA.FIRST_QUERY_STAGE` with the fully qualified name of the stage you created or selected:

   Copy code

   ```
   snow stage copy first-query.csv "@MY_DB.MY_SCHEMA.FIRST_QUERY_STAGE"
   snow stage list-files "@MY_DB.MY_SCHEMA.FIRST_QUERY_STAGE"
   ```

   Check for `UPLOADED` in the copy output, then look for `first-query.csv` in the file list.
   The copy command doesn’t overwrite an existing staged file by default. For details, see
   [Copy files to and from a stage](/developer-guide/snowflake-cli/stages/manage-stages#label-snowcli-stage-copy).

## Learn more

- [Connection reference](/developer-guide/snowflake-cli/connecting/configure-connections#connection-reference): Connect to another account, use a different role, or change your default connection.
- [Use OIDC with workload identity federation](/developer-guide/snowflake-cli/connecting/configure-connections#label-snowcli-wif) for CI/CD pipelines and other unattended jobs that can obtain an OIDC token.
