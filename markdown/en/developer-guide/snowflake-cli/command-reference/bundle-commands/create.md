# snow bundle create

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Creates a code bundle.

## Syntax

Copy code

```
snow bundle create
  <identifier>
  --source <source>
  --comment <comment>
  --overwrite
  --skip-if-exists
  --exclude <exclude>
  --connection <connection>
  --host <host>
  --port <port>
  --protocol <protocol>
  --account <account>
  --user <user>
  --password <password>
  --authenticator <authenticator>
  --workload-identity-provider <workload_identity_provider>
  --private-key-file <private_key_file>
  --token <token>
  --token-file-path <token_file_path>
  --database <database>
  --schema <schema>
  --role <role>
  --warehouse <warehouse>
  --temporary-connection
  --mfa-passcode <mfa_passcode>
  --enable-diag
  --diag-log-path <diag_log_path>
  --diag-allowlist-path <diag_allowlist_path>
  --oauth-client-id <oauth_client_id>
  --oauth-client-secret <oauth_client_secret>
  --oauth-authorization-url <oauth_authorization_url>
  --oauth-token-request-url <oauth_token_request_url>
  --oauth-redirect-uri <oauth_redirect_uri>
  --oauth-scope <oauth_scope>
  --oauth-disable-pkce
  --oauth-enable-refresh-tokens
  --oauth-enable-single-use-refresh-tokens
  --client-store-temporary-credential
  --secondary-roles <secondary_roles>
  --server-session-keep-alive
  --format <format>
  --verbose
  --debug
  --silent
  --enhanced-exit-codes
  --decimal-precision <decimal_precision>
```

## Arguments

`identifier`
:   *Required*

    Identifier of the code bundle; for example: MY\_CODE\_BUNDLE.

## Options

`--source, -s TEXT`
:   Source location for the code bundle. Supports stage path (starting with ‘@’), workspace path (starting with ‘snow://workspace/’), or local file system path (starting with ‘file://’ or no protocol prefix).

`--comment TEXT`
:   Comment for the code bundle.

`--overwrite`
:   Replace the code bundle if it already exists (CREATE OR REPLACE). Default: False.

`--skip-if-exists`
:   Skip creation if the code bundle already exists (CREATE … IF NOT EXISTS). Default: False.

`--exclude TEXT`
:   Glob pattern for files or directories to exclude when uploading a local source directory. Can be specified multiple times. Patterns are matched against each path component, so a pattern like ‘venv’ excludes any file or directory named ‘venv’ at any depth (e.g. both /venv/ and /dir/venv/), while ‘\*.pyc’ excludes all .pyc files anywhere in the tree. Only applies when –source is a local path; ignored for stage or workspace sources.

`--connection, -c, --environment TEXT`
:   Name of the connection, as defined in your `config.toml` file. Default: `default`.

`--host TEXT`
:   Host address for the connection. Overrides the value specified for the connection.

`--port INTEGER`
:   Port for the connection. Overrides the value specified for the connection.

`--protocol TEXT`
:   Protocol to use for the connection, for example `https`. Overrides the value specified for the connection.

`--account, --accountname TEXT`
:   Name assigned to your Snowflake account. Overrides the value specified for the connection.

`--user, --username TEXT`
:   Username to connect to Snowflake. Overrides the value specified for the connection.

`--password TEXT`
:   Snowflake password. Overrides the value specified for the connection.

`--authenticator TEXT`
:   Snowflake authenticator. Overrides the value specified for the connection.

`--workload-identity-provider TEXT`
:   Workload identity provider (AWS, AZURE, GCP, OIDC). Overrides the value specified for the connection.

`--private-key-file, --private-key-path TEXT`
:   Snowflake private key file path. Overrides the value specified for the connection.

`--token TEXT`
:   OAuth token to use when connecting to Snowflake.

`--token-file-path TEXT`
:   Path to file with an OAuth token to use when connecting to Snowflake.

`--database, --dbname TEXT`
:   Database to use. Overrides the value specified for the connection.

`--schema, --schemaname TEXT`
:   Database schema to use. Overrides the value specified for the connection.

`--role, --rolename TEXT`
:   Role to use. Overrides the value specified for the connection.

`--warehouse TEXT`
:   Warehouse to use. Overrides the value specified for the connection.

`--temporary-connection, -x`
:   Uses a connection defined with command-line parameters, instead of one defined in config. Default: False.

`--mfa-passcode TEXT`
:   Token to use for multi-factor authentication (MFA).

`--enable-diag`
:   Whether to generate a connection diagnostic report. Default: False.

`--diag-log-path TEXT`
:   Path for the generated report. Defaults to system temporary directory. Default: <system\_temporary\_directory>.

`--diag-allowlist-path TEXT`
:   Path to a JSON file that contains allowlist parameters.

`--oauth-client-id TEXT`
:   Value of client id provided by the Identity Provider for Snowflake integration.

`--oauth-client-secret TEXT`
:   Value of the client secret provided by the Identity Provider for Snowflake integration.

`--oauth-authorization-url TEXT`
:   Identity Provider endpoint supplying the authorization code to the driver.

`--oauth-token-request-url TEXT`
:   Identity Provider endpoint supplying the access tokens to the driver.

`--oauth-redirect-uri TEXT`
:   URI to use for authorization code redirection.

`--oauth-scope TEXT`
:   Scope requested in the Identity Provider authorization request.

`--oauth-disable-pkce`
:   Disables Proof Key for Code Exchange (PKCE). Default: `False`.

`--oauth-enable-refresh-tokens`
:   Enables a silent re-authentication when the actual access token becomes outdated. Default: `False`.

`--oauth-enable-single-use-refresh-tokens`
:   Whether to opt-in to single-use refresh token semantics. Default: `False`.

`--client-store-temporary-credential`
:   Store the temporary credential.

`--secondary-roles TEXT`
:   Secondary roles mode applied when the session starts. Supported values are `ALL` and `NONE`; pass `NONE` to run the session only with the primary role.

`--server-session-keep-alive`
:   Keep the session active indefinitely, even if there is no activity from the user.

`--format [TABLE|JSON|JSON_EXT|CSV|PLAIN]`
:   Specifies the output format. [env var: SNOWFLAKE\_CLI\_OUTPUT\_FORMAT | config: cli.output\_format]. Default: TABLE.

`--verbose, -v`
:   Displays log entries for log levels `info` and higher. Default: False.

`--debug`
:   Displays log entries for log levels `debug` and higher; debug logs contain additional information. Default: False.

`--silent`
:   Turns off intermediate output to console. Default: False.

`--enhanced-exit-codes`
:   Differentiate exit error codes based on failure type. Default: False.

`--decimal-precision INTEGER`
:   Number of decimal places to display for decimal values. Uses Python’s default precision if not specified. [env var: SNOWFLAKE\_DECIMAL\_PRECISION].

`--help`
:   Displays the help text for this command.

## Usage notes

The `snow bundle create` command creates a code bundle by running `CREATE CODE BUNDLE`. The `--source` option accepts the following source types:

- A stage path that starts with `@`; for example, `@my_stage/project`.
- A workspace path that starts with `snow://workspace/`.
- A local directory, given as a path with no protocol prefix or with the `file://` prefix. Snowflake CLI creates a temporary stage, uploads the directory recursively, and creates the code bundle from that stage.

Place a `code_bundle.yml` file in the root of the source directory to configure how the code bundle runs.

Use `--exclude` to skip files or directories when uploading a local directory. Each pattern is matched against every path component, so `venv` excludes any file or directory named `venv` at any depth, and `*.pyc` excludes all `.pyc` files. You can specify `--exclude` multiple times. The option is ignored for stage and workspace sources.

Note

The `--overwrite` and `--skip-if-exists` options are mutually exclusive.

## Examples

- Create a code bundle from a local directory, excluding the `venv` directory:

  Copy code

  ```
  snow bundle create MY_BUNDLE --source ./my_project --exclude "venv"
  ```
- Create or replace a code bundle from files on a stage:

  Copy code

  ```
  snow bundle create MY_BUNDLE --source @MY_STAGE/project --overwrite
  ```
- Create a code bundle from a workspace:

  Copy code

  ```
  snow bundle create MY_BUNDLE --source 'snow://workspace/"USER$"."PUBLIC"."DEFAULT$"/versions/live'
  ```
