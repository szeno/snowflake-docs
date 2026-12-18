# snow postgres test-connection

Tests network connectivity to a Snowflake Postgres instance.

## Syntax

Copy code

```
snow postgres test-connection
  <url>
  --instance-name <instance_name>
  --pg-host <pg_host>
  --pg-port <pg_port>
  --pg-database <pg_database>
  --pg-username <pg_username>
  --pg-password <pg_password>
  --timeout <timeout>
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

`url`
:   *Optional*

    Full or partial URL, for example postgres://user:password@host:5432/database or just a host name. Options override URL parts.

## Options

`--instance-name TEXT`
:   Name of the Snowflake Postgres instance. Looks up the host over the Snowflake connection. Cannot be combined with a URL or –pg-host.

`--pg-host TEXT`
:   Host name of the Postgres instance. Required unless given in the URL or looked up with –instance-name.

`--pg-port INTEGER`
:   Port of the Postgres instance. Defaults to 5432.

`--pg-database TEXT`
:   Database for the authentication check. Defaults to postgres.

`--pg-username TEXT`
:   User name for the authentication check. The check is skipped without a user name and password.

`--pg-password TEXT`
:   Password for the authentication check. The check is skipped without a user name and password.

`--timeout INTEGER`
:   Timeout in seconds for each check. Default: 10.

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

Tests network connectivity from this machine to a Snowflake Postgres instance. The result has one row per check with the columns check, status (PASS, FAIL, or SKIP), code, and detail. The code is 0 for PASS and SKIP, and the failure code below for FAIL.

The instance is identified by an optional URL argument, which may be fully qualified (postgres://user:password@host:5432/database) or partial (for example just a host name). Anything the URL leaves out can be given with `--pg-host`, `--pg-port`, `--pg-database`, `--pg-username` and `--pg-password`. When both are given, the option wins over the URL. A host is required, and the port defaults to 5432.

Alternatively, give `--instance-name` to look up the host with DESCRIBE POSTGRES INSTANCE over a Snowflake connection, instead of copying the URL. The Snowflake connection uses the standard connection options, such as `--connection` and `--temporary-connection`, and is opened only for this lookup. The port and database still default to 5432 and postgres, and can be overridden with `--pg-port` and `--pg-database`. Credentials for the authentication check are still given with `--pg-username` and `--pg-password`. `--instance-name` cannot be combined with a URL argument or `--pg-host`. The lookup needs OPERATE or OWNERSHIP on the instance.

Checks run in order and stop at the first failure:

- DNS resolution of the host.
- TCP reachability of the host and port.
- TLS handshake.
- Authenticated login, only when both a user name and a password are supplied, in the URL or as options.

When a check fails, the command prints the result, then fails with a connection error whose message starts with the failure code: 5410 DNS resolution, 5411 TCP timeout, 5412 TCP connection refused, 5413 TLS handshake, 5414 authentication. The command exits with 1, or with 3 when `--enhanced-exit-codes` is set, and with 0 when every check passed.

Standard output carries the result table, one row per check, and is the place to look for which check failed. Standard error carries the single-line error that starts with the failure code. Scripts should read the exit code and the code column rather than the error text. The login check needs the psql client on PATH. Without it, the login row shows SKIP and a warning is printed.

## Examples

- Test connectivity using a host name:

  Copy code

  ```
  snow postgres test-connection abc123.postgres.snowflake.app
  ```
- Test connectivity and login using a full URL:

  Copy code

  ```
  snow postgres test-connection postgres://snowflake_admin:...@abc123.postgres.snowflake.app:5432/postgres
  ```
- Look up the host from the instance name and test login:

  Copy code

  ```
  snow postgres test-connection --instance-name my_instance --connection my_snowflake --pg-username snowflake_admin --pg-password ...
  ```
- Supply each part as a separate option:

  Copy code

  ```
  snow postgres test-connection --pg-host abc123.postgres.snowflake.app --pg-port 5432 --pg-database postgres --pg-username snowflake_admin --pg-password ...
  ```
- A failed check prints the result table on standard output, then the error on standard error. The check stops the run. Here the TCP connection was refused:

  Copy code

  ```
  snow postgres test-connection localhost --pg-port 1
  ```

  ```
  +--------------------------------------------------------------+
  | check | status | code | detail                               |
  |-------+--------+------+--------------------------------------|
  | dns   | PASS   | 0    | Resolved localhost to ::1, 127.0.0.1 |
  | tcp   | FAIL   | 5412 | Connection refused on port 1         |
  +--------------------------------------------------------------+

  ╭─ Error ──────────────────────────────────────────────────────────────╮
  │ 5412: tcp check failed. Connection refused on port 1. Check that the │
  │ instance is running and the port is correct.                         │
  ╰──────────────────────────────────────────────────────────────────────╯
  ```
- A host that is reachable but does not speak the Postgres protocol fails the TLS check:

  Copy code

  ```
  snow postgres test-connection example.com --pg-port 443 --timeout 5
  ```

  ```
  +-------------------------------------------------------------------------------+
  | check | status | code | detail                                                |
  |-------+--------+------+-------------------------------------------------------|
  | dns   | PASS   | 0    | Resolved example.com to 104.20.23.154, 172.66.147.243 |
  | tcp   | PASS   | 0    | Connected to 104.20.23.154:443 in 5 ms                |
  | tls   | FAIL   | 5413 | The server did not answer the Postgres SSLRequest     |
  +-------------------------------------------------------------------------------+

  5413: tls check failed. The server did not answer the Postgres SSLRequest. A proxy or firewall may be blocking or intercepting TLS on this port.
  ```
