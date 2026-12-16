# snow bundle history

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Returns the execution history of code bundles.

## Syntax

Copy code

```
snow bundle history
  --bundle-name <bundle_name>
  --bundle-database <bundle_database>
  --bundle-schema <bundle_schema>
  --entrypoint <entrypoint>
  --start-time-range-start <start_time_range_start>
  --start-time-range-end <start_time_range_end>
  --bundle-types <bundle_types>
  --compute-types <compute_types>
  --language-types <language_types>
  --status <status>
  --execution-name <execution_name>
  --result-limit <result_limit>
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

None

## Options

`--bundle-name TEXT`
:   Filter the history to a specific code bundle name.

`--bundle-database TEXT`
:   Filter the history to code bundles in the given database.

`--bundle-schema TEXT`
:   Filter the history to code bundles in the given schema.

`--entrypoint TEXT`
:   Filter the history to executions with the given entrypoint.

`--start-time-range-start TEXT`
:   Filter the history to executions that started at or after this timestamp.

`--start-time-range-end TEXT`
:   Filter the history to executions that started at or before this timestamp.

`--bundle-types TEXT`
:   Filter the history to the given bundle types. Can be specified multiple times.

`--compute-types TEXT`
:   Filter the history to the given compute types. Can be specified multiple times.

`--language-types TEXT`
:   Filter the history to the given language types. Can be specified multiple times.

`--status TEXT`
:   Filter the history to executions with the given status.

`--execution-name TEXT`
:   Filter the history to the execution with the given name.

`--result-limit INTEGER`
:   Maximum number of history rows to return. Default: 100.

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

The `snow bundle history` command returns code bundle executions from the `SNOWFLAKE.INFORMATION_SCHEMA.CODE_BUNDLE_HISTORY` table function. All options are optional filters. Without filters, the command returns up to 100 recent executions.

- `--bundle-name` accepts a fully qualified name or a bare name. Combine a bare name with `--bundle-database` and `--bundle-schema`.
- `--start-time-range-start` and `--start-time-range-end` accept a timestamp string; for example, `2026-07-01`. Both bounds are inclusive.
- `--bundle-types` accepts `custom`, `spark`, and `ml`. `--compute-types` accepts `warehouse` and `compute_pool`. `--language-types` accepts `python`, `java`, and `scala`. You can specify each of these options multiple times.
- `--status` accepts a single value: `pending`, `running`, `done`, `failed`, `cancelled`, or `deleted`.

## Examples

- Show recent executions of all code bundles:

  Copy code

  ```
  snow bundle history
  ```
- Show the five most recent executions of a code bundle:

  Copy code

  ```
  snow bundle history --bundle-name MY_DB.MY_SCHEMA.MY_BUNDLE --result-limit 5
  ```
- Show failed executions that started on or after a date:

  Copy code

  ```
  snow bundle history --status failed --start-time-range-start 2026-07-01
  ```
