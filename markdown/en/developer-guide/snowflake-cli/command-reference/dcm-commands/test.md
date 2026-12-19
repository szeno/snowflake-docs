# snow dcm test

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

The current behavior of the `TEST` command, which checks the data quality expectations attached to deployed objects
(`EXECUTE DCM PROJECT ... TEST ALL` and `snow dcm test`), is planned for deprecation in favor of a new testing capability in DCM Projects. To avoid disruption when the behavior changes, remove these commands from existing workflows and CI/CD
pipelines, and don’t add them to new ones.

Tests all expectations defined in the DCM project. It applies only to deployed objects.

To show `snow dcm test` in `snow dcm --help`, set `SNOWFLAKE_CLI_FEATURES_ENABLE_DCM_PREVIEW_FEATURES=true`.

## Syntax

Copy code

```
snow dcm test
  <identifier>
  --from <from_location>
  --target <target>
  --save-output
  --connection <connection>
  --host <host>
  --port <port>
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
  --format <format>
  --verbose
  --debug
  --silent
  --enhanced-exit-codes
  --decimal-precision <decimal_precision>
```

## Arguments

`identifier`
:   Identifier of the DCM project. Example: MY\_DB.MY\_SCHEMA.MY\_PROJECT. Supports fully qualified (recommended) or simple names. If unqualified, it defaults to the connection’s database and schema. Optional if *–target* or *default\_target* is defined in the manifest.

## Options

`--from PATH`
:   Local directory path containing DCM project files. Omit to use current directory.

`--target TEXT`
:   Target profile from *manifest.yml* to use. Uses *default\_target* if not specified.

`--save-output`
:   Save command response and artifacts to local ‘out/’ directory. Default: False.

`--connection, -c, --environment TEXT`
:   Name of the connection, as defined in your *config.toml* file. Default: *default*.

`--host TEXT`
:   Host address for the connection. Overrides the value specified for the connection.

`--port INTEGER`
:   Port for the connection. Overrides the value specified for the connection.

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
:   Disables Proof Key for Code Exchange (PKCE). Default: *False*.

`--oauth-enable-refresh-tokens`
:   Enables a silent re-authentication when the actual access token becomes outdated. Default: *False*.

`--oauth-enable-single-use-refresh-tokens`
:   Whether to opt-in to single-use refresh token semantics. Default: *False*.

`--client-store-temporary-credential`
:   Store the temporary credential.

`--format [TABLE|JSON|JSON_EXT|CSV]`
:   Specifies the output format. Default: TABLE.

`--verbose, -v`
:   Displays log entries for log levels *info* and higher. Default: False.

`--debug`
:   Displays log entries for log levels *debug* and higher; debug logs contain additional information. Default: False.

`--silent`
:   Turns off intermediate output to console. Default: False.

`--enhanced-exit-codes`
:   Differentiate exit error codes based on failure type. Default: False.

`--decimal-precision INTEGER`
:   Number of decimal places to display for decimal values. Uses Python’s default precision if not specified. [env var: SNOWFLAKE\_DECIMAL\_PRECISION].

`--help`
:   Displays the help text for this command.

## Usage notes

The `snow dcm test` command runs all expectations (data metric functions) defined in your DCM project object. Expectations are data quality rules that validate conditions on your tables.

Run this command after your tasks and dynamic tables have finished processing new data. TEST evaluates the current state of the data in
your environment, so running it before your pipelines have processed the latest transformation logic may produce results that don’t
reflect your latest changes.

The command returns:

- Exit code `0` if all tests pass
- Exit code `1` if any test fails

Use the `--save-output` option to save the test results to a local `out/test_result.json` file.

## Examples

- Test all expectations in a DCM project object, where the project name is specified in the `default_target` property in the manifest:

  Copy code

  ```
  snow dcm test
  ```
- Test all expectations in a DCM project project where the project name is specified in the `DEV` target in the manifest:

  Copy code

  ```
  snow dcm test --target DEV
  ```
- Test all expectations in a DCM project object with an explicit fully qualified name:

  Copy code

  ```
  snow dcm test MY_DB.MY_SCHEMA.MY_PROJECT
  ```
- Test and save the results to the `out/` directory:

  Copy code

  ```
  snow dcm test --save-output
  ```
