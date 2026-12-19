# Python Connector API

The Snowflake Connector for Python implements the Python Database API v2.0 specification
(PEP-249). This topic covers the standard
API and the Snowflake-specific extensions.

For more information, see the [PEP-249](https://www.python.org/dev/peps/pep-0249/) documentation.

## Module: `snowflake.connector`

The main module is `snowflake.connector`, which creates a `Connection` object and provides
`Error` classes.

### Constants

apilevel
:   String constant stating the supported API level. The connector supports API
    `"2.0"`.

threadsafety
:   Integer constant stating the level of thread safety the interface supports. The
    Snowflake Connector for Python supports level `2`, which states that threads can share
    the module and connections.

paramstyle
:   String constant stating the type of parameter marker formatting expected
    by the interface. The connector supports the `"pyformat"` type by default, which applies to
    Python extended format codes (e.g. `...WHERE name=%s` or `...WHERE name=%(name)s`).
    `Connection.connect` can override `paramstyle` to change the bind variable formats to
    `"qmark"` or `"numeric"`, where the variables are `?` or `:N`, respectively.

    For example:

    Copy code

    ```
    format: .execute("... WHERE my_column = %s", (value,))
    pyformat: .execute("... WHERE my_column = %(name)s", {"name": value})
    qmark: .execute("... WHERE my_column = ?", (value,))
    numeric: .execute("... WHERE my_column = :1", (value,))
    ```

    Note

    The binding variable occurs on the client side if `paramstyle` is `"pyformat"` or
    `"format"`, and on the server side if `"qmark"` or `"numeric"`. Currently,
    there is no significant difference between those options in terms of performance or features
    because the connector doesn’t support compiling SQL text followed by
    multiple executions. Instead, the `"qmark"` and `"numeric"` options align with the query text
    compatibility of other drivers (i.e. JDBC, ODBC, Go Snowflake Driver), which support server
    side bindings with the variable format `?` or `:N`.

### Functions

connect(parameters…)
:   Purpose:
    :   Constructor for creating a connection to the database. Returns a `Connection` object.

        By default, autocommit mode is enabled (i.e. if the connection is closed, all changes are committed). If you need a
        transaction, use the [BEGIN](/sql-reference/sql/begin) command to start the transaction, and [COMMIT](/sql-reference/sql/commit)
        or [ROLLBACK](/sql-reference/sql/rollback) to commit or roll back any changes.

    Parameters:
    :   The valid input parameters are:

        | Parameter | Required | Description |
        | --- | --- | --- |
        | `account` | Yes | Your account identifier. The account identifier does not include the `snowflakecomputing.com` suffix.     For details and examples, see [Usage Notes](#label-account-format-info) (in this topic). |
        | `user` | Yes | Login name for the user. Specify the user’s `LOGIN_NAME` property, not the user’s `NAME`, when the values differ. See [CREATE USER](/sql-reference/sql/create-user). |
        | `password` | Yes | Password for the user. |
        | `application` |  | Name that identifies the application making the connection. |
        | `region` |  | Unknown connection parameter. `connect()` warns and forwards the value as a login session parameter named `REGION`. It is not used to build the hostname, and `Connection` has no `region` property. Pass a fully qualified `account` identifier, such as `myaccount.us-east-1`, or set `host`.  Note  Before version 5.0, `region` was used to build the Snowflake hostname, and reading `Connection.region` returned the value and emitted a `PendingDeprecationWarning`. |
        | `host` |  | Host name. |
        | `port` |  | Port number (`443` by default). |
        | `database` |  | Name of the default database to use. After login, you can use [USE DATABASE](/sql-reference/sql/use-database) to change the database. |
        | `schema` |  | Name of the default schema to use for the database. After login, you can use [USE SCHEMA](/sql-reference/sql/use-schema) to change the schema. |
        | `role` |  | Name of the default role to use. After login, you can use [USE ROLE](/sql-reference/sql/use-role) to change the role. |
        | `warehouse` |  | Name of the default warehouse to use. After login, you can use [USE WAREHOUSE](/sql-reference/sql/use-warehouse) to change the warehouse.. |
        | `service_name` |  | Snowflake service name for the connection. The connector reads the live `SERVICE_NAME` session parameter, so the value tracks cluster reassignments made by query responses. Set it on `connect()` or assign `connection.service_name` after login. |
        | `passcode_in_password` |  | `False` by default. Set this to `True` if the MFA (Multi-Factor Authentication) passcode is embedded in the login password. |
        | `passcode` |  | The passcode provided by Duo when using MFA (Multi-Factor Authentication) for login. |
        | `private_key` |  | The private key used for authentication. Pass PEM or base64 text, DER bytes, an `RSAPrivateKey`, or an `EllipticCurvePrivateKey`. For more information, see [Using key-pair authentication and key-pair rotation](/developer-guide/python-connector/python-connector-connect#label-python-key-pair-authn-rotation). |
        | `private_key_file` |  | Specifies the path to the private key file for the specified user. See [Using key-pair authentication and key-pair rotation](/developer-guide/python-connector/python-connector-connect#label-python-key-pair-authn-rotation). |
        | `private_key_password` |  | Specifies the passphrase to decrypt the private key file for the specified user. See [Using key-pair authentication and key-pair rotation](/developer-guide/python-connector/python-connector-connect#label-python-key-pair-authn-rotation). The connector still accepts `private_key_file_pwd` and `private_key_passphrase` and maps them to `private_key_password`, but using them emits a `DeprecationWarning`.  Note  Before version 5.0, this parameter was named `private_key_file_pwd` (and `private_key_passphrase` was also accepted). |
        | `autocommit` |  | `None` by default, which honors the Snowflake parameter [AUTOCOMMIT](/sql-reference/parameters). Set to `True` or `False` to enable or disable autocommit mode in the session, respectively. |
        | `client_fetch_use_mp` |  | Accepted and ignored. Passing it emits a `DeprecationWarning`. Chunk download always uses a thread pool.  Note  Before version 5.0, `True` switched chunk fetching from a thread pool to a process pool. The default was `False`. |
        | `client_prefetch_threads` |  | Number of threads used to download the result sets. Omit it to leave `CLIENT_PREFETCH_THREADS` off the login request. The connector then uses the session parameter, or 4 threads when that parameter is also unset. Increasing the value improves fetch performance but requires more memory. `client_fetch_threads` is still accepted as an alias and emits a `DeprecationWarning`.  Note  Before version 5.0, `client_fetch_threads` set this pool size and defaulted to `client_prefetch_threads`. |
        | `client_session_keep_alive` |  | To keep the session active indefinitely (even if there is no activity from the user), set this to `True`. When setting this to `True`, call the `close` method to terminate the thread properly; otherwise, the process might hang.  In version 5.1.0 and later, the default is `None`. Pass `True` or `False` to send that value as the `CLIENT_SESSION_KEEP_ALIVE` session parameter. That value overrides the account or user setting of [CLIENT\_SESSION\_KEEP\_ALIVE](/sql-reference/parameters#label-client-session-keep-alive) for the session. Omit the argument to leave `CLIENT_SESSION_KEEP_ALIVE` off the login request. The account or user parameter then applies.  Note   - **Version 5.0.0:** `False` by default. The connector sends that value as `CLIENT_SESSION_KEEP_ALIVE`, including when you omit the argument. The session uses `false` when the account or user parameter is `TRUE`. Pass `True` to send `true`. - **Version 2.4.6 through 4.x:** `None` by default. When the value is `None`, the [CLIENT\_SESSION\_KEEP\_ALIVE](/sql-reference/parameters#label-client-session-keep-alive) session parameter takes precedence. To override the session parameter, pass `True` or `False`. - **Version 2.4.5 and earlier:** `False` by default. When the value is `False`, either because you pass it or because you omit the argument, the [CLIENT\_SESSION\_KEEP\_ALIVE](/sql-reference/parameters#label-client-session-keep-alive) session parameter takes precedence. Passing `client_session_keep_alive=False` does not override `TRUE` in that session parameter. |
        | `client_session_keep_alive_heartbeat_frequency` |  | Seconds between session heartbeat requests. Pass it to `connect()`. Omit it to leave `CLIENT_SESSION_KEEP_ALIVE_HEARTBEAT_FREQUENCY` off the login request. A value you set is clamped to 900–3600 seconds and sent as that session parameter. |
        | `login_timeout` |  | Timeout in seconds for login, including retries. The default is 120. The property returns `120` when unset. See [Managing connection timeouts](/developer-guide/python-connector/python-connector-connect#label-python-manage-timeouts).  Note  Before version 5.0, the connector applied a 120-second budget internally, but `conn.login_timeout` returned `None` when you did not set the parameter. |
        | `query_timeout` |  | Client-side wall-clock timeout in seconds for running a query, including its submission, the retries, and the status checks while it runs. When the time runs out, the connector cancels the query and raises an error. When you pass `timeout` to `execute()`, the connector stops waiting 60 seconds after that timeout, or at `query_timeout` if that comes first. `query_timeout` doesn’t apply to a result that you fetch by query ID. The default is `0` (no timeout). See [Managing connection timeouts](/developer-guide/python-connector/python-connector-connect#label-python-manage-timeouts).  Note  Before version 5.4.0, the `timeout` argument of `execute()` didn’t set a client-side timeout. |
        | `request_timeout` |  | Wall-clock timeout in seconds for other requests to Snowflake, such as heartbeats, including retries. The default is 120. `0` means no timeout. For a result that you fetch by query ID, for example with `get_results_from_sfqid()`, retries can start only within this time, and an attempt that has started isn’t cut off when this time runs out. |
        | `network_timeout` |  | Deprecated. Passing it emits a `DeprecationWarning` and copies the value to `query_timeout` and `request_timeout`, except to a parameter that you set yourself. `conn.network_timeout` returns `request_timeout`.  Note  Before version 5.0, this was a single wall-clock budget for non-login HTTP operations, defaulting to no cap, and the property returned `None` when unset. |
        | `ocsp_response_cache_filename` |  | Unknown connection parameter. `connect()` warns and forwards the value as a login session parameter. It does not configure revocation. Revocation checking uses CRLs. See [Certificate revocation checking](/developer-guide/python-connector/python-connector-connect#label-python-crl).  Note  Before version 5.0, this was the URI of the OCSP response cache file. The default locations were `~/.cache/snowflake/ocsp_response_cache` on Linux, `~/Library/Caches/Snowflake/ocsp_response_cache` on macOS, and `%USERPROFILE%\AppData\Local\Snowflake\Caches\ocsp_response_cache` on Windows. |
        | `authenticator` |  | Authenticator for Snowflake:   - `snowflake` (default) to use the internal Snowflake authenticator. - `externalbrowser` to authenticate using your web browser and Okta, AD FS, or any other SAML 2.0-compliant identity provider (IdP) that has been defined for your account.   You can enable the `SNOWFLAKE_AUTH_FORCE_SERVER` environment variable to force re-authentication through the browser even if a valid SSO session exists. For more information, see [Using connection caching to minimize the number of prompts for authentication — \*Optional\*](/user-guide/admin-security-fed-auth-use#label-browser-based-sso-connection-caching).   - `https://<okta_account_name>.okta.com` (i.e. the URL endpoint for your Okta account) to authenticate through native Okta. - `oauth` to authenticate using OAuth. You must also specify the `token` parameter and set its value to the OAuth access token. - `username_password_mfa` to authenticate with MFA token caching. For more details, see [Using MFA token caching to minimize the number of prompts during authentication — \*optional\*](/user-guide/security-mfa#label-mfa-token-caching). - `OAUTH_AUTHORIZATION_CODE` to use the OAuth 2.0 Authorization Code flow. - `OAUTH_CLIENT_CREDENTIALS` to use the OAuth 2.0 Client Credentials flow. - `WORKLOAD_IDENTITY` to authenticate with the [workload identity federation (WIF)](/user-guide/workload-identity-federation) authenticator.   If the value is not `snowflake`, the user and password parameters must be your login credentials for the IdP. |
        | `validate_default_parameters` |  | Omit it to leave `CLIENT_VALIDATE_DEFAULT_PARAMETERS` off the login request, so the account or user parameter applies. Pass `True` or `False` to send that value. Reading the property when you did not set the parameter returns `False`. When you pass `True`:   - Raise an exception if the specified database, schema, or warehouse doesn’t exist. - Print a warning to stderr if an invalid argument name or an argument value of the wrong data type is passed. |
        | `paramstyle` |  | `pyformat` by default for client side binding. Specify `qmark` or `numeric` to change bind variable formats for server side binding. |
        | `timezone` |  | `None` by default, which honors the Snowflake parameter [TIMEZONE](/sql-reference/parameters). Set to a valid time zone (e.g. `America/Los_Angeles`) to set the session time zone. To use a different time zone for one statement, pass `TIMEZONE` in `_statement_params` on `execute()`. That value is sent on the query request and does not change the session. |
        | `arrow_number_to_decimal` |  | `False` by default, which means that [NUMBER](/sql-reference/data-types-numeric#label-data-type-number) column values are returned as double-precision floating point numbers (`float64`).     Set this to `True` to return DECIMAL column values as decimal numbers (`decimal.Decimal`) when calling the `fetch_pandas_all()` and `fetch_pandas_batches()` methods.     This parameter was introduced in version 2.4.3 of the Snowflake Connector for Python. |
        | `force_microsecond_precision` |  | `False` by default. When `True`, `fetch_arrow_*` and `fetch_pandas_*` convert timestamp columns to microsecond precision if the call omits `force_microsecond_precision`. A per-call argument overrides this setting. Enabling it truncates sub-microsecond precision (scale 7-9). |
        | `token_file_path` |  | Path to a file that contains a PAT, OAuth, or OIDC bearer token. A path that starts with `~`, such as `~/.snowflake/pat.token`, is read from the home directory. When both `token` and `token_file_path` are set, the file contents are used. See [Authenticating with a programmatic access token (PAT)](/developer-guide/python-connector/python-connector-connect#label-python-authenticate-pat). |
        | `connect_timeout` |  | Timeout in seconds for establishing a single HTTP connection, including name resolution, the TCP connection, and the TLS handshake. The default is 60. `0` means no timeout.  Note  Before version 5.2.0, there was no default timeout. |
        | `retry_timeout` |  | Timeout in seconds for one HTTP attempt to Snowflake, including the response body. `0` removes the limit. When you leave it unset, requests to Snowflake are limited to 300 seconds per attempt, except an attempt to submit a query, check its status, or fetch its result by query ID, which has no total time limit while response data keeps arriving. A value that you set applies to all of them. Whether or not you set it, those query attempts end, and are retried, when no response headers or body data arrive for 60 seconds or when the response is cut off. Snowflake can hold a query or status request for about 45 seconds before it responds, so a value below about 45 can end an attempt before the response arrives. Leave `retry_timeout` unset or set it to 60 or more. See [Managing connection timeouts](/developer-guide/python-connector/python-connector-connect#label-python-manage-timeouts).  PUT and GET file transfers and result chunk downloads don’t use this limit. In version 5.3.0 and later, result chunk downloads use an inactivity timeout instead: `chunk_download_read_timeout`, or the `retry_timeout` value when you set `retry_timeout` and leave `chunk_download_read_timeout` unset.  Note  Before version 5.4.0, the 300-second default applied to all requests to Snowflake, including query and status requests, there was no limit for gaps in the response, and a query or status response that was cut off wasn’t retried. Before version 5.2.0, there was no default limit. |
        | `chunk_download_read_timeout` |  | Seconds a result chunk download can receive no data, while waiting for the response or between body reads, before the connector retries the download. The default is 30. `0` or a negative value disables the timer. When you leave it unset and set `retry_timeout`, the `retry_timeout` value is used. See [Managing connection timeouts](/developer-guide/python-connector/python-connector-connect#label-python-manage-timeouts). |
        | `socket_timeout` |  | Deprecated. Passing it emits a `DeprecationWarning` and copies the value to `connect_timeout`, unless you set `connect_timeout` yourself. `conn.socket_timeout` returns the `connect_timeout` value that was set. When neither parameter is set, it returns `None`, not the 60-second default.  Note  In versions 5.0 to 5.3.0, the value was also copied to `retry_timeout`, and `conn.socket_timeout` returned `retry_timeout`. A value below about 45 could end query and status requests before Snowflake responded. In version 5.3.0, result chunk downloads also used the value as an inactivity timeout unless you set `chunk_download_read_timeout`. Before version 5.0, this was a per-attempt timeout for connecting and for read inactivity, and it defaulted to 60 seconds. The read timeout reset when bytes arrived, so an active download did not trip it. |
        | `retry_max_attempts` |  | Maximum total attempts, including the first one, for a request to Snowflake or a result chunk download. `1` means no retry. A value less than 1 uses the default. When you leave it unset:   - Query submission, including `execute_async()`, login, and the status checks of a query that Snowflake has accepted have no attempt limit. They retry until they succeed, or until `query_timeout`, the `timeout` of `execute()`, `login_timeout`, or cancellation stops them. - Other requests to Snowflake, such as fetching a result by query ID, are limited to 16 attempts. - Result chunk downloads are limited to 6 attempts.   When `query_timeout` or the `timeout` of `execute()` applies, the status checks of an accepted query keep retrying until that timeout, even when you set `retry_max_attempts`. PUT and GET file transfers use `put_get_max_attempts` instead. See [Managing retry backoff](/developer-guide/python-connector/python-connector-connect#label-python-manage-retries).  Note  Before version 5.4.0, the default was 6 for requests to Snowflake, including query submission and login. With the default backoff settings, a query request that Snowflake kept rejecting, for example with HTTP 503 responses during throttling, failed after at most about 42 seconds of waits. Before version 5.3.0, result chunk downloads didn’t use `retry_max_attempts`. |
        | `put_get_max_attempts` |  | Maximum total attempts, including the first one, for each PUT or GET file transfer. The default is 6. `1` means no retry. A value less than 1 uses the default. There’s no upper limit. |
        | `retry_extra_status_codes` |  | Comma-separated list of additional HTTP status codes to retry, for example `"403,404"`. The connector already retries responses with status 307, 308, 408, 429, and 5xx. It applies to requests to Snowflake, such as login, query submission, and result polling, and in version 5.3.0 and later to result chunk downloads. Entries that aren’t numbers from 100 to 599 are ignored with a warning. By default, no additional codes are retried. |
        | `retry_backoff_base_ms` |  | Initial wait in milliseconds between attempts. When you leave it unset, it’s 1000 for requests to Snowflake, and 250 for result chunk downloads and PUT and GET file transfers. A value that you set applies to all of them. Values from 0 to 300000 are accepted, and any other value uses the default.  Note  Before version 5.4.0, the default was 250 for all requests. Before version 5.0, the default initial delay was 1 second, set through `backoff_policy`. |
        | `retry_backoff_factor` |  | Multiplier applied to the wait after each attempt. The `symmetric`, `full`, and `none` jitter strategies use it, and `decorrelated` doesn’t. The default is 2. A value of 0 or less uses the default.  Note  Before version 5.4.0, the default `decorrelated` strategy didn’t use it for requests to Snowflake. |
        | `retry_backoff_cap_ms` |  | Maximum computed wait in milliseconds between attempts. When you leave it unset, it’s 60000 for requests to Snowflake, and 16000 for result chunk downloads and PUT and GET file transfers. A value that you set applies to all of them. Values from 0 to 300000 are accepted, and any other value uses the default. Set it to at least `retry_backoff_base_ms`.  Note  Before version 5.4.0, the default was 16000 for all requests. |
        | `retry_backoff_jitter` |  | Jitter strategy for the wait between attempts of requests to Snowflake and result chunk downloads. When you leave it unset, it’s `symmetric` for requests to Snowflake and `decorrelated` for result chunk downloads. A value that you set applies to both.   - `symmetric`: a nominal wait starts at `retry_backoff_base_ms` and is multiplied by `retry_backoff_factor` after each attempt, up to `retry_backoff_cap_ms`. Each wait is the nominal wait multiplied by a random value from 0.5 to 1.5, up to `retry_backoff_cap_ms`. - `decorrelated`: a random wait between `retry_backoff_base_ms` and three times the previous wait, up to `retry_backoff_cap_ms`. - `full`: a random wait between 0 and the previous wait multiplied by `retry_backoff_factor`, up to `retry_backoff_cap_ms`. - `none`: the previous wait multiplied by `retry_backoff_factor`, up to `retry_backoff_cap_ms`.   For the first wait with `decorrelated`, `full`, or `none`, the previous wait counts as `retry_backoff_base_ms`. With `full`, a previous wait shorter than `retry_backoff_base_ms` also counts as `retry_backoff_base_ms`. The value isn’t case-sensitive, and an unknown value uses the default. When a response includes a `Retry-After` header with a number of seconds, the connector waits at least that long. If that wait doesn’t fit in the time left for the request, the request fails.  Note  Before version 5.4.0, the default was `decorrelated` for all requests, `symmetric` wasn’t available, and a `Retry-After` header replaced the computed wait. Before version 5.0, the default was full jitter. |
        | `backoff_policy` |  | Not used. Passing it emits a `DeprecationWarning` and has no effect. Set `retry_backoff_base_ms`, `retry_backoff_factor`, `retry_backoff_cap_ms`, and `retry_backoff_jitter` instead. See [Managing retry backoff](/developer-guide/python-connector/python-connector-connect#label-python-manage-retries).  Note  Before version 5.0, this was a generator, such as `exponential_backoff()` or a custom function, that computed the delay before each retry. |
        | `enable_connection_diag` |  | Whether to generate a connectivity diagnostic report. Default is `False`. |
        | `connection_diag_log_path` |  | Absolute path for the location of the diagnostic report. Used only if `enable_connection_diag` is `True`. Default is the default temp directory for your operating system, such as `/tmp` for Linux or Mac. |
        | `connection_diag_allowlist_path` |  | Absolute path to a JSON file containing the output of `SYSTEM$ALLOWLIST()` or `SYSTEM$ALLOWLIST_PRIVATELINK()`. Required only if the user defined in the connection does not have permission to run the system allowlist functions or if connecting to the account URL fails. |
        | `iobound_tpe_limit` |  | Accepted and ignored. Passing it emits a `DeprecationWarning`. `Connection.iobound_tpe_limit` does not exist.  Note  Before version 5.0, this capped the number of I/O worker threads for PUT and GET. When unset, the cap was the lesser of the number of files and the number of CPU cores. |
        | `unsafe_file_write` |  | Specifies which file permissions to assign to files downloaded from a stage using a GET command. `False` (default) sets the file permissions to `600`, which means only the owner can access the files. `True` sets the permissions to `644`, which gives the owner read and write permissions and read-only permissions to everyone else. For more information, see [Downloading data](/developer-guide/python-connector/python-connector-example#label-python-connector-downloading-data). |
        | `oauth_client_id` |  | Value of `client id` provided by the Identity Provider for Snowflake integration (Snowflake security integration metadata). |
        | `oauth_client_secret` |  | Value of the `client secret` provided by the Identity Provider for Snowflake integration (Snowflake security integration metadata). |
        | `oauth_authorization_url` |  | Identity Provider endpoint supplying the authorization code to the driver. When using Snowflake as an Identity Provider ,this value is derived from the `server` or `account` parameters. |
        | `oauth_token_request_url` |  | Identity Provider endpoint supplying the access tokens to the driver. When using Snowflake as an Identity Provider ,this value is derived from the `server` or `account` parameters. |
        | `oauth_scope` |  | Scope requested in the Identity Provider authorization request. By default, it is derived from the role. When multiple scopes are required, the value should be a space-separated list of multiple scopes. |
        | `oauth_redirect_uri` |  | URI to use for authorization code redirection (Snowflake security integration metadata). Default: `http://127.0.0.1:{randomAvailablePort}`. |
        | `oauth_disable_pkce` |  | Disables Proof Key for Code Exchange (PKCE), a security enhancement that ensures that even if malicious attackers intercept an Authorization Code, they won’t be able to change it to a valid access token. |
        | `oauth_enable_refresh_tokens` |  | Accepted and ignored. Passing it emits a `DeprecationWarning`. The connector always uses a refresh token when the identity provider returns one. Use `client_store_temporary_credential` to control caching.  Note  Before version 5.0, this parameter defaulted to `True` and, when `False`, the connector did not use the refresh token to renew an expired access token. |
        | `oauth_enable_single_use_refresh_tokens` |  | Whether to opt-in to single-use refresh token semantics. |
        | `oauth_credentials_in_body` |  | When `True`, send `client_id` and `client_secret` in the token-request body only (the default is `False`, which uses HTTP Basic).  Note  Before version 5.0, `True` added the credentials to the body and still sent the HTTP Basic header, so the secret was in both places. |
        | `oauth_socket_uri` |  | URI to use for the OAuth socket connection. Default: `http://127.0.0.1:{randomAvailablePort}`. |
        | `open_external_browser_callback` |  | A callable that receives the login URL as a string instead of the connector opening the system browser. It applies to the `EXTERNALBROWSER` and `OAUTH_AUTHORIZATION_CODE` authenticators. The connector keeps listening for the identity provider redirect while the callback runs, so the callback can complete the login itself before it returns. A synchronous connection calls it on the thread that calls `connect()`. An asynchronous connection calls it on the event loop, and it can return an awaitable. An exception that the callback raises fails the login. You can’t combine it with `mfa_callback`. See [Using single sign-on (SSO) for authentication](/developer-guide/python-connector/python-connector-connect#label-python-sso). |
        | `client_store_temporary_credential` |  | Whether to cache ID, OAuth, and MFA tokens on the client. Caching must also be enabled on the server. See [Using connection caching to minimize the number of prompts for authentication — \*Optional\*](/user-guide/admin-security-fed-auth-use#label-browser-based-sso-connection-caching) and [Using MFA token caching to minimize the number of prompts during authentication — \*optional\*](/user-guide/security-mfa#label-mfa-token-caching). The default is `True` on every platform. Set it to `False` to disable caching, including external-browser login on macOS and Windows. `client_request_mfa_token` is a deprecated alias and still maps to this parameter with a `DeprecationWarning`.  Note  Before version 5.0, the parameter defaulted to `False`. External-browser login on macOS and Windows still cached an ID token when you omitted the flag. Linux and OAuth authorization-code caching followed the parameter. `client_request_mfa_token` enabled MFA token caching only. |
        | `workload_identity_provider` |  | Platform of the workload identity provider. Possible values include: `AWS`, `AZURE`, `GCP`, and `OIDC`. |
        | `workload_identity_impersonation_path` |  | An array of strings that provide an identity chain to use when connecting to Snowflake. Array elements are either a full service account address or a service account’s unique ID.  Impersonation works by following each array entry in order to obtain a token that allows authorization of the next service account. Each account in the identity chain needs permissions to impersonate the next account only. The final account in the list obtains your Snowflake connection token and is used to connect to Snowflake.  Account impersonation is supported only for Google Cloud and AWS workloads. |
        | `enable_dpop_bound_session` |  | Whether to bind the session to a DPoP (Demonstrating Proof of Possession, RFC 9449) key that the connector generates at login. Every request then carries a proof signed with that key, so a copied session token can’t be used without it. The default is `False`. It works only with key-pair authentication (`SNOWFLAKE_JWT`) and the `WORKLOAD_IDENTITY` authenticator; with another authenticator, `connect()` fails. The account must support DPoP-bound sessions. See [Binding a session to a DPoP key](/developer-guide/python-connector/python-connector-connect#label-python-dpop). |
        | `unsafe_skip_file_permissions_check` |  | Whether to skip permissions checks on file access. Default is `False`. |
        | `tls_prefer_post_quantum` |  | Whether to list the post-quantum `X25519MLKEM768` key exchange group first in the TLS handshake. The default is `False`: the connector sends a classical key share first so that the ClientHello fits in one packet. Servers that honor the client’s order negotiate the preferred group. It applies to the connection’s login, query, and stage transfer requests. See [Choosing the TLS key exchange group](/developer-guide/python-connector/python-connector-connect#label-python-tls-key-exchange). |
        | `crl_check_mode` |  | CRL check mode: `DISABLED` (default), `ADVISORY`, or `ENABLED`. See [Module:](#label-python-crl-validation-options). `cert_revocation_check_mode` is still accepted as a silent alias.  Note  Before version 5.0, the parameter was `cert_revocation_check_mode` and took the `CertRevocationCheckMode` enum. |
        | `crl_allow_certificates_without_crl_url` |  | Whether to allow certificates without certificate revocation list distribution points. Default is `False`. `allow_certificates_without_crl_url` is still accepted as a silent alias.  Note  Before version 5.0, the parameter was named `allow_certificates_without_crl_url`. |
        | `crl_connection_timeout` |  | The connection timeout for certificate revocation list downloads, in seconds. Default is `10`. `crl_connection_timeout_ms` is still accepted and converted to seconds.  Note  Before version 5.0, `crl_connection_timeout_ms` set the same timeout in milliseconds (default `3000`). |
        | `crl_http_timeout` |  | The HTTP timeout for certificate revocation list downloads, in seconds. Default is `10`. `crl_read_timeout_ms` is still accepted and converted to seconds.  Note  Before version 5.0, `crl_read_timeout_ms` set this in milliseconds (default `3000`). |
        | `crl_validity_time` |  | How long a cached certificate revocation list stays valid, in seconds. Default is `86400` (24 hours). `crl_cache_validity_hours` is still accepted and converted to seconds.  Note  Before version 5.0, `crl_cache_validity_hours` set this in hours (default `24`). |
        | `crl_enable_memory_caching` |  | Whether to cache certificate revocation lists in memory. Default is `True`. `enable_crl_memory_cache` is still accepted as a silent alias. `enable_crl_cache` is accepted, emits a `DeprecationWarning`, and has no effect.  Note  Before version 5.0, `enable_crl_memory_cache` was this switch, and `enable_crl_cache=False` disabled it along with the disk cache. |
        | `crl_enable_disk_caching` |  | Whether to cache certificate revocation lists on disk. Default is `True`. It is independent of `crl_enable_memory_caching`. `enable_crl_file_cache` is still accepted as a silent alias.  Note  Before version 5.0, `enable_crl_file_cache` applied only when `enable_crl_cache` was `True`. |
        | `crl_cache_dir` |  | The directory to store the certificate revocation list cache in. Used when `crl_enable_disk_caching` is `True`. |
        | `crl_on_disk_cache_removal_delay` |  | How long to keep expired certificate revocation list files on disk, in seconds. Default is `604800` (7 days). `crl_cache_removal_delay_days` is still accepted and converted to seconds.  Note  Before version 5.0, `crl_cache_removal_delay_days` set this in days (default `7`). |
        | `crl_cache_cleanup_interval` |  | How often to clean the certificate revocation list cache, in seconds. Default is `3600`. `crl_cache_cleanup_interval_hours` is still accepted and converted to seconds.  Note  Before version 5.0, `crl_cache_cleanup_interval_hours` set this in hours (default `1`). |
        | `crl_cache_start_cleanup` |  | Whether to run certificate revocation list cleanup activities in the background. Default is `False`. |
        | `ocsp_root_certs_dict_lock_timeout` |  | Unknown connection parameter. `connect()` warns and forwards the value as a login session parameter. It does not configure revocation.  Note  Before version 5.0, this was the timeout, in seconds, for acquiring the lock on the OCSP root certificates dictionary. A value of `-1` disabled the timeout. The default was `-1`. |
        | `use_proxy_env` |  | When `True` (the default), read `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY`. Pass `False` to ignore them. Explicit `proxy_host` and `proxy_port` win over those variables. See [Using a proxy server](/developer-guide/python-connector/python-connector-connect#label-python-using-a-proxy-server).  Note  Before version 5.0 (since 3.17.0), the connector always read the variables, and they overrode explicit proxy parameters. |
        | `use_s3_regional_url` |  | When `True`, PUT and GET use the S3 regional endpoint. The default is `False`. Required for PrivateLink-to-S3 and for Snowpipe Streaming. `enable_stage_s3_privatelink_for_us_east_1` is still accepted and emits a `DeprecationWarning`.  Note  Before version 5.0, the parameter was `enable_stage_s3_privatelink_for_us_east_1`. The `_for_us_east_1` suffix was historical: the setting applied to every S3 region. |
        | `no_proxy` |  | Comma-separated list of hostnames that should bypass the proxy. See [Using a proxy server](/developer-guide/python-connector/python-connector-connect#label-python-using-a-proxy-server). When `use_proxy_env` is `True` (the default), `NO_PROXY` is also read. An explicit `no_proxy` value wins. |

        Expand

        Show lessSee more

### Attributes

Error, Warning, …
:   All exception classes defined by the Python database API standard. The Snowflake
    Connector for Python provides the attributes `msg`, `errno`, `sqlstate`,
    `sfqid` and `raw_msg`.

### Usage notes for the `account` parameter (for the `connect` method)

For the required `account` parameter, specify your [account identifier](/user-guide/gen-conn-config).

Note that the account identifier does not include the `snowflakecomputing.com` domain name. Snowflake automatically
appends this when creating the connection.

The following example uses the [account name as an identifier](/user-guide/admin-account-identifier#label-account-name-using) for the account `myaccount` in
the organization `myorganization`.

Copy code

```
ctx = snowflake.connector.connect(
    user='<user_name>',
    password='<password>',
    account='myorganization-myaccount',
    ... )
```

The following example uses the [account locator](/user-guide/admin-account-identifier#label-account-locator) `xy12345` as the account identifier:

Copy code

```
ctx = snowflake.connector.connect(
    user='<user_name>',
    password='<password>',
    account='xy12345',
    ... )
```

Note that this example uses an account in the AWS US West (Oregon) region. If the account is in a different region or if the
account uses a different cloud provider, you need to
[specify additional segments after the account locator](/user-guide/admin-account-identifier#label-account-locator).

## Object: `Connection`

A `Connection` object holds the connection and session information to keep the database connection active. If it is closed or the session expires, any subsequent operations will fail.

### Methods

autocommit(True|False)
:   Purpose:
    :   Enables or disables autocommit mode. By default, autocommit is enabled (`True`).

close()
:   Purpose:
    :   Closes the connection. If a transaction is still open when the connection is closed, the
        changes are rolled back.

        Closing the connection explicitly removes the active session from the server; otherwise, the active session continues until it is eventually purged from the server, limiting the number of concurrent queries.

        For example:

        Copy code

        ```
        # context manager ensures the connection is closed
        with snowflake.connector.connect(...) as con:
            con.cursor().execute(...)

        # try & finally to ensure the connection is closed.
        con = snowflake.connector.connect(...)
        try:
            con.cursor().execute(...)
        finally:
            con.close()
        ```

commit()
:   Purpose:
    :   If autocommit is disabled, commits the current transaction. If autocommit is enabled, this
        method is ignored.

rollback()
:   Purpose:
    :   If autocommit is disabled, rolls back the current transaction. If autocommit is enabled,
        this method is ignored.

cursor()
:   Purpose:
    :   Constructor for creating a `Cursor` object. The return values from
        `fetch*()` calls will be a single sequence or list of sequences.

cursor(snowflake.connector.DictCursor)
:   Purpose:
    :   Constructor for creating a `DictCursor` object. The return values from
        `fetch*()` calls will be a single dict or list of dict objects. This
        is useful for fetching values by column name from the results.

execute\_string(sql\_text, remove\_comments=False, return\_cursors=True)
:   Purpose:
    :   Execute one or more SQL statements passed as strings. If `remove_comments` is set to `True`,
        comments are removed from the query. If `return_cursors` is set to `True`, this
        method returns a sequence of `Cursor` objects in the order of execution.

    Example:
    :   This example shows executing multiple commands in a single string and then using the sequence of
        cursors that is returned:

        Copy code

        ```
        cursor_list = connection1.execute_string(
            "SELECT * FROM testtable WHERE col1 LIKE 'T%';"
            "SELECT * FROM testtable WHERE col2 LIKE 'A%';"
            )

        for cursor in cursor_list:
           for row in cursor:
              print(row[0], row[1])
        ```

    Note

    Methods such as `execute_string()` that allow multiple SQL statements in a single
    string are vulnerable to SQL injection attacks. Avoid using string concatenation,
    or functions such as Python’s `format()` function, to dynamically compose a SQL statement
    by combining SQL with data from users unless you have validated the user data. The example
    below demonstrates the problem:

    Copy code

    ```
    # "Binding" data via the format() function (UNSAFE EXAMPLE)
    value1_from_user = "'ok3'); DELETE FROM testtable WHERE col1 = 'ok1'; select pi("
    sql_cmd = "insert into testtable(col1) values('ok1'); "                  \
              "insert into testtable(col1) values('ok2'); "                  \
              "insert into testtable(col1) values({col1});".format(col1=value1_from_user)
    # Show what SQL Injection can do to a composed statement.
    print(sql_cmd)

    connection1.execute_string(sql_cmd)
    ```

    The dynamically-composed statement looks like the following (newlines have
    been added for readability):

    Copy code

    ```
    insert into testtable(col1) values('ok1');
    insert into testtable(col1) values('ok2');
    insert into testtable(col1) values('ok3');
    DELETE FROM testtable WHERE col1 = 'ok1';
    select pi();
    ```

    If you are combining SQL statements with strings entered by untrusted users,
    then it is safer to bind data to a statement than to compose a string.
    The `execute_string()` method doesn’t take binding parameters, so to bind parameters
    use `Cursor.execute()` or `Cursor.executemany()`.

execute\_stream(sql\_stream, remove\_comments=False)
:   Purpose:
    :   Execute one or more SQL statements passed as a stream object. If `remove_comments` is set to `True`,
        comments are removed from the query. This generator yields each `Cursor` object as SQL statements run.

        If `sql_stream` ends with comment lines, you must set `remove_comments` to `True`, similar to the following:

        Copy code

        ```
        sql_script = """
        -- This is first comment line;
        select 1;
        select 2;
        -- This is comment in middle;
        -- With some extra comment lines;
        select 3;
        -- This is the end with last line comment;
        """
        sql_stream = StringIO(sql_script)
        with con.cursor() as cur:
                for result_cursor in con.execute_stream(sql_stream,remove_comments=True):
                    for result in result_cursor:
                        print(f"Result: {result}")
        ```

get\_query\_status(query\_id)
:   Purpose:
    :   Returns the status of a query.

    Parameters:
    :   `query_id`

        > The ID of the query. See [Retrieving the Snowflake query ID](/developer-guide/python-connector/python-connector-example#label-python-connector-retrieve-query-id).

    Returns:
    :   Returns the `QueryStatus` object that represents the status of the query.

    Example:
    :   See [Checking the status of a query](/developer-guide/python-connector/python-connector-example#label-python-connector-check-query-status).

get\_query\_status\_info(query\_id)
:   Purpose:
    :   Returns the status of a query together with the execution details that Snowflake reports. Use it instead of `get_query_status` when you also need timings, warehouse details, or the error of a failed query. Version 5.3.0 and later.

    Parameters:
    :   `query_id`

        > The ID of the query. See [Retrieving the Snowflake query ID](/developer-guide/python-connector/python-connector-example#label-python-connector-retrieve-query-id).

    Returns:
    :   Returns a `QueryStatusInfo` object with these attributes:

        - `status`: The `QueryStatus` value that `get_query_status` returns.
        - `query_id`, `session_id`, `sql_text`, and `state`: The query ID, the session ID, the SQL text, and the state name that Snowflake reports.
        - `start_time` and `end_time`: Start and end of the query in milliseconds since the Unix epoch.
        - `total_duration`: Duration of the query in milliseconds.
        - `error_code` and `error_message`: The error of a failed query, or `None` when Snowflake doesn’t report one.
        - `warehouse_id`, `warehouse_name`, `warehouse_external_size`, and `warehouse_server_type`: Details of the warehouse that ran the query. The name, size, and type are `None` when Snowflake omits them.

        The object also has the methods `is_still_running()`, `is_an_error()`, and `is_success()`. The `get_query_status` method still returns only the `QueryStatus` value.

get\_query\_status\_throw\_if\_error(query\_id)
:   Purpose:
    :   Returns the status of a query. If the query results in an error, this method raises a `ProgrammingError` (as the
        `execute()` method would).

    Parameters:
    :   `query_id`

        > The ID of the query. See [Retrieving the Snowflake query ID](/developer-guide/python-connector/python-connector-example#label-python-connector-retrieve-query-id).

    Returns:
    :   Returns the `QueryStatus` object that represents the status of the query.

    Example:
    :   See [Checking the status of a query](/developer-guide/python-connector/python-connector-example#label-python-connector-check-query-status).

is\_valid()
:   Purpose:
    :   Returns `True` if the connection is stable enough to receive queries.

is\_still\_running(query\_status)
:   Purpose:
    :   Returns `True` if the query status indicates that the query has not yet completed or is still in process.

    Parameters:
    :   `query_status`

        > The `QueryStatus` object that represents the status of the query. To get this object for a query, see
        > [Checking the status of a query](/developer-guide/python-connector/python-connector-example#label-python-connector-check-query-status).

    Example:
    :   See [Checking the status of a query](/developer-guide/python-connector/python-connector-example#label-python-connector-check-query-status).

is\_an\_error(query\_status)
:   Purpose:
    :   Returns `True` if the query status indicates that the query resulted in an error.

    Parameters:
    :   `query_status`

        > The `QueryStatus` object that represents the status of the query. To get this object for a query, see
        > [Checking the status of a query](/developer-guide/python-connector/python-connector-example#label-python-connector-check-query-status).

    Example:
    :   See [Checking the status of a query](/developer-guide/python-connector/python-connector-example#label-python-connector-check-query-status).

### Attributes

expired
:   Tracks whether the connection’s master token has expired.

messages
:   The list object including sequences (exception class, exception value) for all
    messages received from the underlying database for this connection.

    The list is cleared automatically by any method call.

errorhandler
:   Read/Write attribute that references an error handler to call in case an
    error condition is met.

    The handler must be a Python callable that accepts the following arguments:

    > `errorhandler(connection, cursor, errorclass, errorvalue)`

Error, Warning, …
:   All exception classes defined by the Python database API standard.

## Object: `Cursor`

A `Cursor` object represents a database cursor for execute and fetch operations.
Each cursor has its own attributes, `description` and `rowcount`, such that
cursors are isolated.

### Methods

close()
:   Purpose:
    :   Closes the cursor object.

describe(command [, parameters][, timeout][, file\_stream])
:   Purpose:
    :   Returns metadata about the result set without executing a database command. This returns the same metadata that is
        available in the `description` attribute after executing a query.

        This method was introduced in version 2.4.6 of the Snowflake Connector for Python.

    Parameters:
    :   See the parameters for the `execute()` method.

    Returns:
    :   Returns a list of [ResultMetadata](#label-python-connector-resultmetadata-object) objects that describe the columns
        in the result set.

    Example:
    :   See [Retrieving column metadata](/developer-guide/python-connector/python-connector-example#label-python-connector-column-metadata).

execute(command [, parameters][, timeout][, file\_stream][, statement\_parameters])
:   Purpose:
    :   Prepares and executes a database command.

    Parameters:
    :   `command`

        > A string containing the SQL statement to execute.

        `parameters`

        > (Optional) If you used parameters for [binding data](/developer-guide/python-connector/python-connector-example#label-python-connector-binding-data) in the SQL
        > statement, set this to the list or dictionary of variables that should be bound to those parameters.
        >
        > For more information about mapping the Python data types for the variables to the SQL data types of the corresponding
        > columns, see [Data type mappings for and bindings](#label-python-connector-data-type-mappings).

        `timeout`

        > (Optional) Number of seconds the query can run, rounded up to a whole second. The connector sends it as
        > `STATEMENT_TIMEOUT_IN_SECONDS` for this query only. If the query runs longer, Snowflake cancels it and the call raises
        > the timeout error. In version 5.4.0 and later, the connector also stops waiting 60 seconds after this timeout, or at
        > `query_timeout` if that comes first. `None`, or a value of `0` or less, keeps the statement timeout of the session.
        >
        > In versions before 5.3.0, the connector ignored this argument.

        `file_stream`

        > (Optional) When executing a PUT command, you can use this parameter to upload an in-memory file-like object (e.g. the
        > I/O object returned from the Python `open()` function), rather than a file on the filesystem. Set this
        > parameter to that I/O object.
        >
        > When specifying the URI for the data file in the PUT command:
        >
        > - You can use any directory path. The directory path that you specify in the URI is ignored.
        > - For the filename, specify the name of the file that should be created on the stage.
        >
        > For example, to upload a file from a file stream to a file named:
        >
        > Copy code
        >
        > ```
        > @mystage/myfile.csv
        > ```
        >
        > use the following call:
        >
        > Copy code
        >
        > ```
        > cursor.execute(
        >     "PUT file://this_directory_path/is_ignored/myfile.csv @mystage",
        >     file_stream=<io_object>)
        > ```

        `statement_parameters`

        > (Optional) Parameters to send with this query only, such as `TIMEZONE`, `QUERY_TAG`, or `CLIENT_RESULT_CHUNK_SIZE`. The
        > values do not change the session and are not kept on the cursor. The `execute_async` method accepts the same argument.
        >
        > Copy code
        >
        > ```
        > cursor.execute(
        >     "SELECT CURRENT_TIMESTAMP()",
        >     statement_parameters={"TIMEZONE": "America/Los_Angeles"})
        > ```

        `_statement_params`

        > Deprecated name of `statement_parameters`. It still works and emits a `DeprecationWarning`. When you pass both, the connector uses
        > `statement_parameters`.

        Other keyword arguments

        > The connector emits a warning for a keyword argument that `execute` doesn’t recognize and ignores it. Before version 5.3.0, an
        > unknown keyword argument raised `TypeError`.

    Returns:
    :   Returns the reference of a `Cursor` object.

executemany(command, seq\_of\_parameters)
:   Purpose:
    :   Prepares a database command and executes it against all parameter sequences
        found in `seq_of_parameters`. You can use this method to
        [perform a batch insert operation](/developer-guide/python-connector/python-connector-example#label-python-connector-binding-batch-inserts).

    Parameters:
    :   `command`

        > The command is a string containing the code to execute.
        > The string should contain one or more placeholders (such as
        > question marks) for [Binding data](/developer-guide/python-connector/python-connector-example#label-python-connector-binding-data).
        >
        > For example:
        >
        > Copy code
        >
        > ```
        > "insert into testy (v1, v2) values (?, ?)"
        > ```

        `seq_of_parameters`

        > This should be a sequence (list or tuple) of lists or tuples. See the example code below for example
        > sequences.

    Returns:
    :   Returns the reference of a `Cursor` object.

    Example:
    :   Copy code

        ```
        # This example uses qmark (question mark) binding, so
        # you must configure the connector to use this binding style.
        from snowflake import connector
        connector.paramstyle='qmark'

        stmt1 = "create table testy (V1 varchar, V2 varchar)"
        cs.execute(stmt1)

        # A list of lists
        sequence_of_parameters1 = [ ['Smith', 'Ann'], ['Jones', 'Ed'] ]
        # A tuple of tuples
        sequence_of_parameters2 = ( ('Cho', 'Kim'), ('Cooper', 'Pat') )

        stmt2 = "insert into testy (v1, v2) values (?, ?)"
        cs.executemany(stmt2, sequence_of_parameters1)
        cs.executemany(stmt2, sequence_of_parameters2)
        ```

    Internally, multiple `execute` methods are called and the result set from the
    last `execute` call will remain.

    Note

    The `executemany` method can only be used to execute a single parameterized SQL statement
    and pass multiple bind values to it.

    Executing multiple SQL statements separated by a semicolon in one `execute` call is not supported.
    Instead, issue a separate `execute` call for each statement.

execute\_async(…)
:   Purpose:
    :   Prepares and submits a database command for asynchronous execution.
        See [Performing an asynchronous query](/developer-guide/python-connector/python-connector-example#label-python-connector-querying-data-asynchronous).

    Parameters:
    :   This method uses the same parameters as the `execute()` method.

    Returns:
    :   Returns the reference of a `Cursor` object.

    Example:
    :   See [Examples of asynchronous queries](/developer-guide/python-connector/python-connector-example#label-python-connector-asynchronous-query-examples).

fetch\_arrow\_all()
:   Purpose:
    :   This method fetches all the rows in a cursor and loads them into a PyArrow table.

    Parameters:
    :   `force_microsecond_precision`

        > When the argument is omitted, the connection parameter `force_microsecond_precision` is used (`False` by default). Pass `True` or `False` to override that setting for this call. When `True`, all timestamp columns are converted to microsecond precision, ensuring consistent schema across all batches. This feature is useful when your data contains timestamps outside the nanosecond range (1677-2262), such as ’9999-12-31’ or ’0001-01-01’. When `False`, precision is determined per-batch based on the data, which might cause pyarrow schema mismatch errors when combining batches. Enabling this truncates sub-microsecond precision (scale 7-9).

    Returns:
    :   Returns a PyArrow table containing all the rows from the result set.

        If there are no rows, this returns None.

    Example:
    :   See [Distributing workloads that fetch results with the Snowflake Connector for Python](/developer-guide/python-connector/python-connector-distributed-fetch).

fetch\_arrow\_batches()
:   Purpose:
    :   This method fetches a subset of the rows in a cursor and delivers them to a PyArrow table.

    Parameters:
    :   `force_microsecond_precision`

        > When the argument is omitted, the connection parameter `force_microsecond_precision` is used (`False` by default). Pass `True` or `False` to override that setting for this call. When `True`, all timestamp columns are converted to microsecond precision, ensuring consistent schema across all batches. This feature is useful when your data contains timestamps outside the nanosecond range (1677-2262), such as ’9999-12-31’ or ’0001-01-01’. When `False`, precision is determined per-batch based on the data, which might cause pyarrow schema mismatch errors when combining batches. Enabling this truncates sub-microsecond precision (scale 7-9).

    Returns:
    :   Returns a PyArrow table containing a subset of the rows from the result set.

        Returns None if there are no more rows to fetch.

    Example:
    :   See [Distributing workloads that fetch results with the Snowflake Connector for Python](/developer-guide/python-connector/python-connector-distributed-fetch).

get\_result\_batches()
:   Purpose:
    :   Returns a list of [ResultBatch](#label-python-connector-resultbatch-object) objects that you can use to fetch a
        subset of rows from the result set.

    Parameters:
    :   None.

    Returns:
    :   Returns a list of [ResultBatch](#label-python-connector-resultbatch-object) objects or `None` if the query has
        not finished executing.

    Example:
    :   See [Distributing workloads that fetch results with the Snowflake Connector for Python](/developer-guide/python-connector/python-connector-distributed-fetch).

get\_results\_from\_sfqid(query\_id)
:   Purpose:
    :   Retrieves the results of an asynchronous query or a previously submitted synchronous query.

    Parameters:
    :   `query_id`

        > The ID of the query. See [Retrieving the Snowflake query ID](/developer-guide/python-connector/python-connector-example#label-python-connector-retrieve-query-id).

    Example:
    :   See [Using the query ID to retrieve the results of a query](/developer-guide/python-connector/python-connector-example#label-python-connector-retrieve-results).

fetchone()
:   Purpose:
    :   Fetches the next row of a query result set and returns a single sequence/dict or
        `None` when no more data is available.

fetchmany([size=cursor.arraysize])
:   Purpose:
    :   Fetches the next rows of a query result set and returns a list of
        sequences/dict. An empty sequence is returned when no more rows are available.

fetchall()
:   Purpose:
    :   Fetches all or remaining rows of a query result set and returns a list of
        sequences/dict.

fetch\_pandas\_all()
:   Purpose:
    :   This method fetches all the rows in a cursor and loads them into a pandas DataFrame.

    Parameters:
    :   `force_microsecond_precision`

        > When the argument is omitted, the connection parameter `force_microsecond_precision` is used (`False` by default). Pass `True` or `False` to override that setting for this call. When `True`, all timestamp columns are converted to microsecond precision, ensuring consistent schema across all batches. This feature is useful when your data contains timestamps outside the nanosecond range (1677-2262), such as ’9999-12-31’ or ’0001-01-01’. When `False`, precision is determined per-batch based on the data, which might cause pyarrow schema mismatch errors when combining batches. Enabling this truncates sub-microsecond precision (scale 7-9).

    Returns:
    :   Returns a DataFrame containing all the rows from the result set.

        For more information about pandas data frames, see the [pandas DataFrame](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html) documentation .

        If there are no rows, this returns `None`.

    Usage Notes:
    :   - This method is not a complete replacement for the `read_sql()` method of pandas; this method is to provide
          a fast way to retrieve data from a SELECT query and store the data in a pandas DataFrame.
        - Currently, this method works only for SELECT statements.

    Examples:
    :   Copy code

        ```
        ctx = snowflake.connector.connect()

        # Create a cursor object.
        cur = ctx.cursor()

        # Execute a statement that will generate a result set.
        sql = "select * from t"
        cur.execute(sql)

        # Fetch the result set from the cursor and deliver it as the pandas DataFrame.
        df = cur.fetch_pandas_all()

        # ...
        ```

fetch\_pandas\_batches()
:   Purpose:
    :   This method fetches a subset of the rows in a cursor and delivers them to a pandas DataFrame.

    Parameters:
    :   `force_microsecond_precision`

        > When the argument is omitted, the connection parameter `force_microsecond_precision` is used (`False` by default). Pass `True` or `False` to override that setting for this call. When `True`, all timestamp columns are converted to microsecond precision, ensuring consistent schema across all batches. This feature is useful when your data contains timestamps outside the nanosecond range (1677-2262), such as ’9999-12-31’ or ’0001-01-01’. When `False`, precision is determined per-batch based on the data, which might cause pyarrow schema mismatch errors when combining batches. Enabling this truncates sub-microsecond precision (scale 7-9).

    Returns:
    :   Returns a DataFrame containing a subset of the rows from the result set.

        For more information about pandas data frames, see the [pandas DataFrame](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html) documentation.

        Returns `None` if there are no more rows to fetch.

    Usage Notes:
    :   - Depending upon the number of rows in the result set, as well as the number of rows specified in the method
          call, the method might need to be called more than once, or it might return all rows in a single batch if
          they all fit.
        - This method is not a complete replacement for the `read_sql()` method of pandas; this method is to provide
          a fast way to retrieve data from a SELECT query and store the data in a pandas DataFrame.
        - Currently, this method works only for SELECT statements.

    Examples:
    :   Copy code

        ```
        ctx = snowflake.connector.connect()

        # Create a cursor object.
        cur = ctx.cursor()

        # Execute a statement that will generate a result set.
        sql = "select * from t"
        cur.execute(sql)

        # Fetch the result set from the cursor and deliver it as the pandas DataFrame.
        for df in cur.fetch_pandas_batches():
            my_dataframe_processing_function(df)

        # ...
        ```

**iter**()
:   Returns self to make cursors compatible with the iteration protocol.

### Attributes

description
:   Read-only attribute that returns metadata about the columns in the result set.

    This attribute is set after you call the `execute()` method to execute the query. (In version 2.4.6 or later, you can
    retrieve this metadata without executing the query by calling the `describe()` method.)

    This attribute is set to one of the following:

    - **Versions 2.4.5 and earlier:** This attribute is set to a list of tuples.
    - **Versions 2.4.6 and later:** This attribute is set to a list of
      [ResultMetadata](#label-python-connector-resultmetadata-object) objects.

    Each tuple or `ResultMetadata` object contains the metadata that describes a column in the result set. You can access
    the metadata by index or, in versions 2.4.6 and later, by `ResultMetadata` object attribute:

    | Index of Value | ResultMetadata Attribute | Description |
    | --- | --- | --- |
    | `0` | `name` | Column name. |
    | `1` | `type_code` | Internal [type code](#label-python-connector-type-codes). |
    | `2` | `display_size` | (Not used. Same as internal\_size.) |
    | `3` | `internal_size` | Internal data size. |
    | `4` | `precision` | Precision of numeric data. |
    | `5` | `scale` | Scale for numeric data. |
    | `6` | `is_nullable` | `True` if NULL values allowed for the column or `False`. |

    Expand

    Show lessSee more

    For examples of getting this attribute, see [Retrieving column metadata](/developer-guide/python-connector/python-connector-example#label-python-connector-column-metadata).

rowcount
:   Read-only attribute that returns the number of rows in the last `execute` produced.
    The value is `-1` or `None` if no `execute` is executed.

sfqid
:   Read-only attribute that returns the Snowflake query ID in the last `execute` or `execute_async` executed.

arraysize
:   Read/write attribute that specifies the number of rows to fetch at a time with `fetchmany()`.
    It defaults to `1` meaning to fetch a single row at a time.

connection
:   Read-only attribute that returns a reference to the `Connection` object on which the cursor
    was created.

messages
:   List object that includes the sequences (exception class, exception value) for all messages
    which it received from the underlying database for the cursor.

    The list is cleared automatically by any method call except for `fetch*()` calls.

errorhandler
:   Read/write attribute that references an error handler to call in case an error condition is
    met.

    The handler must be a Python callable that accepts the following arguments:

    > `errorhandler(connection, cursor, errorclass, errorvalue)`

stats
:   Provides detailed row-level statistics for DML operations, particularly useful for CTAS (CREATE TABLE AS SELECT) statements where DML statistics were previously unavailable.

    Returns a `QueryResultStats` `NamedTuple` with four fields:

    - `num_rows_inserted` : Number of rows inserted (`int` | `None`)
    - `num_rows_deleted` : Number of rows deleted (`int` | `None`)
    - `num_rows_updated` : Number of rows updated (`int` | `None`)
    - `num_dml_duplicates` : Number of duplicate rows in DML statement (`int` | `None`)

    If no DML stats are available, returns a `QueryResultStats` instance with all fields set to `None`, including the following situations:

    - DML operations where no rows were affected (such as a DELETE … clause with a WHERE condition returning `FALSE` for all entries)
    - Non-DML type of SQL statements (such as DDL and DQL)
    - Multi-statements
    - Async queries (`execute_async)`
    - Result retrieval with QueryID (`get_results_from_sfqid`)

    Note that the `stats` property does not return `None` in these cases; it always returns a `QueryResultStats` instance with all fields set to `None`.

### Type codes

In the `Cursor` object, the `description` attribute and the `describe()` method provide a list of tuples
(or, in versions 2.4.6 and later, [ResultMetadata](#label-python-connector-resultmetadata-object) objects) that describe the
columns in the result set.

In a tuple, the value at the index `1` (the `type_code` attribute In the `ResultMetadata` object) represents the
column data type. The Snowflake Connector for Python uses the following map to get the string representation, based on the type
code. The `snowflake.connector.constants` module has a constant for each type code, such as `FIXED`, `TEXT`, and
`VARIANT`, and the `FIELD_ID_TO_NAME` dictionary that maps a code to its name. Version 5.3.0 added the type-code constants and
`FIELD_NAME_TO_ID`, the inverse of `FIELD_ID_TO_NAME`. `IPADDRESS` values are returned as `ipaddress.IPv4Address` or
`ipaddress.IPv6Address` objects.

| type\_code | String Representation | Data Type |
| --- | --- | --- |
| 0 | FIXED | NUMBER/INT |
| 1 | REAL | REAL |
| 2 | TEXT | VARCHAR/STRING |
| 3 | DATE | DATE |
| 4 | TIMESTAMP | TIMESTAMP |
| 5 | VARIANT | VARIANT |
| 6 | TIMESTAMP\_LTZ | TIMESTAMP\_LTZ |
| 7 | TIMESTAMP\_TZ | TIMESTAMP\_TZ |
| 8 | TIMESTAMP\_NTZ | TIMESTAMP\_TZ |
| 9 | OBJECT | OBJECT |
| 10 | ARRAY | ARRAY |
| 11 | BINARY | BINARY |
| 12 | TIME | TIME |
| 13 | BOOLEAN | BOOLEAN |
| 14 | GEOGRAPHY | GEOGRAPHY |
| 15 | GEOMETRY | GEOMETRY |
| 16 | VECTOR | VECTOR |
| 21 | IPADDRESS | IPADDRESS |

Expand

Show lessSee more

### Data type mappings for `qmark` and `numeric` bindings

If `paramstyle` is either `"qmark"` or `"numeric"`, the following default mappings from
Python to Snowflake data type are used:

| Python Data Type | Data Type in Snowflake |
| --- | --- |
| `int` | NUMBER(38, 0) |
| `long` | NUMBER(38, 0) |
| `decimal` | NUMBER(38, <scale>) |
| `float` | REAL |
| `str` | TEXT |
| `unicode` | TEXT |
| `bytes` | BINARY |
| `bytearray` | BINARY |
| `bool` | BOOLEAN |
| `date` | DATE |
| `time` | TIME |
| `timedelta` | TIME |
| `datetime` | TIMESTAMP\_NTZ |
| `struct_time` | TIMESTAMP\_NTZ |
| `ipaddress.IPv4Address`, `ipaddress.IPv6Address` | IPADDRESS |

Expand

Show lessSee more

If you need to map to another Snowflake type (e.g. `datetime` to `TIMESTAMP_LTZ`), specify the
Snowflake data type in a tuple consisting of the Snowflake data type followed by the value. See
[Binding datetime with TIMESTAMP](/developer-guide/python-connector/python-connector-example#label-python-connector-binding-timestmamp-qmark) for examples.

## Object: `Exception`

PEP-249 defines the exceptions that the
Snowflake Connector for Python can raise in case of errors or warnings. The application must
handle them properly and decide to continue or stop running the code.

For more information, see the [PEP-249](https://www.python.org/dev/peps/pep-0249/) documentation.

### Methods

No methods are available for `Exception` objects.

### Attributes

errno
:   Snowflake DB error code.

msg
:   Error message including error code, SQL State code and query ID.

raw\_msg
:   Error message. No error code, SQL State code or query ID is included.

sqlstate
:   ANSI-compliant SQL State code

sfqid
:   Snowflake query ID.

## Object `ResultBatch`

A `ResultBatch` object encapsulates a function that retrieves a subset of rows in a result set. To
[distribute the work of fetching results across multiple workers or nodes](/developer-guide/python-connector/python-connector-distributed-fetch), you can call
`get_result_batches()` method in the [Cursor](#label-python-connector-cursor-object) object to retrieve a list of
`ResultBatch` objects and distribute these objects to different workers or nodes for processing.

### Attributes

#### rowcount

Read-only attribute that returns the number of rows in the result batch.

#### compressed\_size

Read-only attribute that returns the size of the data (when compressed) in the result batch.

#### uncompressed\_size

Read-only attribute that returns the size of the data (uncompressed) in the result batch.

### Methods

to\_arrow()
:   Purpose:
    :   This method returns a PyArrow table containing the rows in the `ResultBatch` object.

    Parameters:
    :   None.

    Returns:
    :   Returns a PyArrow table containing the rows from the `ResultBatch` object.

        If there are no rows, this returns None.

to\_pandas()
:   Purpose:
    :   This method returns a pandas DataFrame containing the rows in the `ResultBatch` object.

    Parameters:
    :   None.

    Returns:
    :   Returns a pandas DataFrame containing the rows from the `ResultBatch` object.

        If there are no rows, this returns an empty pandas DataFrame.

## Object: `ResultMetadata`

A `ResultMetadata` object represents metadata about a column in the result set.
A list of these objects is returned by the `description` attribute and `describe` method of the `Cursor`
object.

This object was introduced in version 2.4.6 of the Snowflake Connector for Python.

### Methods

None.

### Attributes

name
:   Name of the column

type\_code
:   Internal [type code](#label-python-connector-type-codes).

display\_size
:   Not used. Same as internal\_size.

internal\_size
:   Internal data size.

precision
:   Precision of numeric data.

scale
:   Scale for numeric data.

is\_nullable
:   `True` if NULL values allowed for the column or `False`.

## Module: `snowflake.connector.constants`

The `snowflake.connector.constants` module defines constants used in the API.

### Enums

QueryStatus
:   Represents the status of an asynchronous query. This enum has the following constants:

    | Enum Constant | Description |
    | --- | --- |
    | RUNNING | The query is still running. |
    | ABORTING | The query is in the process of being aborted on the server side. |
    | SUCCESS | The query finished successfully. |
    | FAILED\_WITH\_ERROR | The query finished unsuccessfully. |
    | QUEUED | The query is queued for execution (i.e. has not yet started running), typically because it is waiting for resources. |
    | DISCONNECTED | The session’s connection is broken. The query’s state will change to “FAILED\_WITH\_ERROR” soon. |
    | RESUMING\_WAREHOUSE | The warehouse is starting up and the query is not yet running. |
    | BLOCKED | The statement is waiting on a lock held by another statement. |
    | NO\_DATA | Data about the statement is not yet available, typically because the statement has not yet started executing. |

    Expand

    Show lessSee more

CertRevocationCheckMode
:   `crl_check_mode` is a string. Pass one of the following values. The `CertRevocationCheckMode` enum does not exist. The old parameter name is still accepted as a silent alias.

    Note

    Before version 5.0, the same values were constants on the `CertRevocationCheckMode` enum, passed as `cert_revocation_check_mode`.

    | Value | Description |
    | --- | --- |
    | DISABLED | No revocation check is done. |
    | ADVISORY | Only a revoked certificate can invalidate the chain. Errors related to the CRL don’t revoke a certificate. |
    | ENABLED | Each certificate must have at least one valid CRL. Errors in connection, parsing, or validation of all associated CRLs revokes a certificate. |

    Expand

    Show lessSee more

## Module: `snowflake.connector.pandas_tools`

The `snowflake.connector.pandas_tools` module provides functions for
working with the pandas data analysis library.

For more information, see the [pandas data analysis library](https://pandas.pydata.org/) documentation.

### Functions

write\_pandas(parameters…)
:   Purpose:
    :   Writes a pandas DataFrame to a table in a Snowflake database.

        To write the data to the table, the function saves the data to Parquet files, uses the [PUT](/sql-reference/sql/put) command to upload these files to a temporary stage, and uses the [COPY INTO <table>](/sql-reference/sql/copy-into-table) command to copy the data from the files to the table. You can use some of the function parameters to control how the `PUT` and `COPY INTO <table>` statements are executed.

    Parameters:
    :   The valid input parameters are:

        | Parameter | Required | Description |
        | --- | --- | --- |
        | `conn` | Yes | `Connection` object that holds the connection to the Snowflake database. |
        | `df` | Yes | `pandas.DataFrame` object containing the data to be copied into the table. |
        | `table_name` | Yes | Name of the table where the data should be copied. |
        | `database` |  | Name of the database containing the table. By default, the function writes to the database that is currently in use in the session. Note: If you specify this parameter, you must also specify the `schema` parameter. |
        | `schema` |  | Name of the schema containing the table. By default, the function writes to the table in the schema that is currently in use in the session. |
        | `bulk_upload_chunks` |  | Setting this parameter to `True` changes the behavior of the `write_pandas` function to first write all the data chunks to the local disk and then perform the wildcard upload of the chunks folder to the stage. When set to `False` (default), the chunks are saved, uploaded, and deleted one by one. |
        | `chunk_size` |  | Number of elements to insert at a time. By default, the function inserts all elements at once in one chunk. |
        | `compression` |  | The compression algorithm to use for the Parquet files. You can specify either `"gzip"` for better compression or `"snappy"` for faster compression. By default, the function uses `"gzip"`. |
        | `on_error` |  | Specifies how errors should be handled. Set this to one of the string values documented in the `ON_ERROR` [copy option](/sql-reference/sql/copy-into-table#label-copy-into-table-copyoptions). By default, the function uses `"ABORT_STATEMENT"`. |
        | `parallel` |  | Number of threads to use when uploading the Parquet files to the temporary stage. For the default number of threads used and guidelines on choosing the number of threads, see [the parallel parameter of the PUT command](/sql-reference/sql/put#label-put-parameter-parallel). |
        | `quote_identifiers` |  | If `False`, prevents the connector from [putting double quotes around identifiers](/sql-reference/identifiers-syntax) before sending the identifiers to the server. By default, the connector puts double quotes around identifiers. When `False`, a column name that is not a valid unquoted identifier is rejected. |
        | `table_type` |  | Table kind to create when the function creates the table: `temp`, `temporary`, `transient`, or an empty string (the default) for a permanent table. The connector does not accept `create_temp_table`. Passing it raises `TypeError`.  Note  Before version 5.0, `create_temp_table=True` was a deprecated alias for `table_type='temp'` and emitted a `DeprecationWarning`. |

        Expand

        Show lessSee more

    Returns:
    :   Returns a tuple of `(success, num_chunks, num_rows, output)` where:

        - `success` is `True` if the function successfully wrote the data to the table.
        - `num_chunks` is the number of chunks of data that the function copied.
        - `num_rows` is the number of rows that the function inserted.
        - `output` is the output of the `COPY INTO <table>` command.

    Example:
    :   The following example writes the data from a pandas DataFrame to the table named ‘customers’.

        Copy code

        ```
        import pandas
        from snowflake.connector.pandas_tools import write_pandas

        # Create the connection to the Snowflake database.
        cnx = snowflake.connector.connect(...)

        # Create a DataFrame containing data about customers
        df = pandas.DataFrame([('Mark', 10), ('Luke', 20)], columns=['name', 'balance'])

        # Write the data from the DataFrame to the table named "customers".
        success, nchunks, nrows, _ = write_pandas(cnx, df, 'customers')
        ```

pd\_writer(parameters…)
:   Purpose:
    :   `pd_writer` is an
        insertion method for inserting data into
        a Snowflake database.

        When calling `pandas.DataFrame.to_sql`,
        pass in `method=pd_writer` to specify that you want to use `pd_writer` as the method for inserting data.
        (You do not need to call `pd_writer` from your own code. The `to_sql` method calls `pd_writer` and
        supplies the input parameters needed.)

        For more information see:

        - [insertion method](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html#io-sql-method) documentation.
        - [pandas](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.to_sql.html) documentation.

        Note

        Please note that when column names in the pandas `DataFrame` contain only lowercase letters, you must enclose
        the column names in double quotes; otherwise the connector raises a `ProgrammingError`.

        The `snowflake-sqlalchemy` library does not quote lowercase column names when creating a table,
        while `pd_writer` quotes column names by default. The issue arises because the COPY INTO
        command expects column names to be quoted.

        Future improvements will be made in the `snowflake-sqlalchemy` library.

        For example:

        Copy code

        ```
        import pandas as pd
        from snowflake.connector.pandas_tools import pd_writer

        sf_connector_version_df = pd.DataFrame([('snowflake-connector-python', '1.0')], columns=['NAME', 'NEWEST_VERSION'])

        # Specify that the to_sql method should use the pd_writer function
        # to write the data from the DataFrame to the table named "driver_versions"
        # in the Snowflake database.
        sf_connector_version_df.to_sql('driver_versions', engine, index=False, method=pd_writer)

        # When the column names consist of only lower case letters, quote the column names
        sf_connector_version_df = pd.DataFrame([('snowflake-connector-python', '1.0')], columns=['"name"', '"newest_version"'])
        sf_connector_version_df.to_sql('driver_versions', engine, index=False, method=pd_writer)
        ```

        The `pd_writer` function uses the `write_pandas()` function to write the data in the DataFrame to the
        Snowflake database.

    Parameters:
    :   The valid input parameters are:

        | Parameter | Required | Description |
        | --- | --- | --- |
        | `table` | Yes | `pandas.io.sql.SQLTable` object for the table. |
        | `conn` | Yes | `sqlalchemy.engine.Engine` or `sqlalchemy.engine.Connection` object used to connect to the Snowflake database. |
        | `keys` | Yes | Names of the table columns for the data to be inserted. |
        | `data_iter` | Yes | Iterator for the rows containing the data to be inserted. |

        Expand

        Show lessSee more

    Example:
    :   The following example passes `method=pd_writer` to the `pandas.DataFrame.to_sql` method, which in turn calls
        the `pd_writer` function to write the data in the pandas DataFrame to a Snowflake database.

        Copy code

        ```
        import pandas
        from snowflake.connector.pandas_tools import pd_writer

        # Create a DataFrame containing data about customers
        df = pandas.DataFrame([('Mark', 10), ('Luke', 20)], columns=['name', 'balance'])

        # Specify that the to_sql method should use the pd_writer function
        # to write the data from the DataFrame to the table named "customers"
        # in the Snowflake database.
        df.to_sql('customers', engine, index=False, method=pd_writer)
        ```

## Date and timestamp support

Snowflake supports multiple DATE and TIMESTAMP data types, and the Snowflake Connector
allows binding native `datetime` and `date` objects for update and fetch operations.

### Fetching data

When fetching date and time data, the Snowflake data types are converted into Python data types:

| Snowflake Data Types | Python Data Type | Behavior |
| --- | --- | --- |
| TIMESTAMP\_TZ | [datetime](https://docs.python.org/2/library/datetime.html#datetime.datetime) with [tzinfo](https://docs.python.org/2/library/datetime.html#tzinfo-objects) | Fetches data, including the time zone offset, and translates it into a `datetime` with `tzinfo` object. |
| TIMESTAMP\_LTZ, TIMESTAMP | [datetime](https://docs.python.org/2/library/datetime.html#datetime.datetime) with [tzinfo](https://docs.python.org/2/library/datetime.html#tzinfo-objects) | Fetches data, translates it into a `datetime` object, and attaches `tzinfo` based on the [TIMESTAMP\_TYPE\_MAPPING](/sql-reference/parameters#label-timestamp-type-mapping) session parameter. |
| TIMESTAMP\_NTZ | [datetime](https://docs.python.org/2/library/datetime.html#datetime.datetime) | Fetches data and translates it into a `datetime` object. No time zone information is attached to the object. |
| DATE | [date](https://docs.python.org/2/library/datetime.html#datetime.date) | Fetches data and translates it into a `date` object. No time zone information is attached to the object. |

Expand

Show lessSee more

Note

`tzinfo` is a UTC offset-based time zone object and not IANA time zone
names. The time zone names might not match, but equivalent offset-based
time zone objects are considered identical.

### Updating data

When updating date and time data, the Python data types are converted to Snowflake data types:

| Python Data Type | Snowflake Data Types | Behavior |
| --- | --- | --- |
| datetime | TIMESTAMP\_TZ, TIMESTAMP\_LTZ, TIMESTAMP\_NTZ, DATE | Converts a datetime object into a string in the format of `YYYY-MM-DD HH24:MI:SS.FF TZH:TZM` and updates it. If no time zone offset is provided, the string will be in the format of `YYYY-MM-DD HH24:MI:SS.FF`. The user is responsible for setting the `tzinfo` for the `datetime` object. |
| struct\_time | TIMESTAMP\_TZ, TIMESTAMP\_LTZ, TIMESTAMP\_NTZ, DATE | Converts a struct\_time object into a string in the format of `YYYY-MM-DD HH24:MI:SS.FF TZH:TZM` and updates it. The time zone information is retrieved from `time.timezone`, which includes the time zone offset from UTC. The user is responsible for setting the TZ environment variable for `time.timezone`. |
| date | TIMESTAMP\_TZ, TIMESTAMP\_LTZ, TIMESTAMP\_NTZ, DATE | Converts a date object into a string in the format of `YYYY-MM-DD`. No time zone is considered. |
| time | TIMESTAMP\_TZ, TIMESTAMP\_LTZ, TIMESTAMP\_NTZ, DATE | Converts a time object into a string in the format of `HH24:MI:SS.FF`. No time zone is considered. |
| timedelta | TIMESTAMP\_TZ, TIMESTAMP\_LTZ, TIMESTAMP\_NTZ, DATE | Converts a timedelta object into a string in the format of `HH24:MI:SS.FF`. No time zone is considered. |

Expand

Show lessSee more
