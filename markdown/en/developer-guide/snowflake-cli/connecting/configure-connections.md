# Managing Snowflake connections

Start with the recommended path for your workflow:

- **Signing in yourself:** use [`snow auth login`](/developer-guide/snowflake-cli/connecting/connect#sign-in-on-macos-and-linux) (preview) where available on macOS and Linux. It saves the connection and makes it your default.
- **Signing in without `snow auth login`, including on Windows:** [configure local OAuth manually](#label-snowcli-oauth-local) if your account has it enabled. Otherwise, [choose an authentication method](#label-snowcli-auth-choose) that your organization supports.
- **Running a CI/CD pipeline or other unattended job:** [use OpenID Connect (OIDC) with workload identity federation (WIF)](#label-snowcli-wif) when your runtime can provide an OIDC token.

If you’re looking up settings or commands for an existing connection, see [Connection reference](#connection-reference).

## Configure local OAuth manually

If you can’t use `snow auth login`, you can sign in through your browser if your account has [Snowflake OAuth for local applications](/user-guide/oauth-local-applications) enabled.

### Add the connection

Add this to [`config.toml`](/developer-guide/snowflake-cli/connecting/configure-cli#label-cli-config-locations). If `connections.toml` exists in the configuration directory, add it there instead and change the header to `[myconnection]`.

Copy code

```
[connections.myconnection]
account = "myorganization-myaccount"
user = "JDOE"
authenticator = "OAUTH_AUTHORIZATION_CODE"
oauth_scope = "refresh_token"
oauth_enable_refresh_tokens = true
client_store_temporary_credential = true
```

Replace `myorganization-myaccount` with your [account identifier](/user-guide/admin-account-identifier) and `JDOE` with your Snowflake user name. If needed, [set a specific role](#label-snowcli-oauth-local-role).

### Test the connection

Copy code

```
snow connection test -c myconnection
```

Sign in when the browser opens, or open the link from the terminal. Check for `Status: OK`.

To [run your first query](/developer-guide/snowflake-cli/connecting/connect#label-snowcli-first-query) using this connection, run `snow connection set-default myconnection` or add `-c myconnection` to the query command.

## Authenticate unattended jobs with OIDC

Use OpenID Connect (OIDC) with workload identity federation (WIF) to run `snow` commands as a Snowflake service user without storing a password or private key.

### Get an OIDC ID token

[Configure a Snowflake service user to trust your workload](/user-guide/workload-identity-federation#label-wif-oidc-custom-configure-snowflake). Have your job request a fresh ID token for the configured audience. The token’s issuer and subject must match the service user’s configuration.

For platform-specific steps to get the token and pass it to `snow`, see [GitHub Actions](/developer-guide/cicd/github-action#label-github-action-oidc), [GitLab](/developer-guide/cicd/gitlab-component#label-gitlab-component-oidc), or [Azure DevOps](/developer-guide/cicd/azure-devops-extension#label-ado-extension-wif).

### Run a command with the token

This Bash example passes the job’s `OIDC_ID_TOKEN` to Snowflake CLI as `SNOWFLAKE_TOKEN`. If your integration already sets `SNOWFLAKE_TOKEN` in this step, skip the first `export`. Replace `myorg-myaccount` with your [account identifier](/user-guide/admin-account-identifier).

Copy code

```
export SNOWFLAKE_TOKEN="$OIDC_ID_TOKEN"
export SNOWFLAKE_ACCOUNT="myorg-myaccount"
export SNOWFLAKE_AUTHENTICATOR=WORKLOAD_IDENTITY
export SNOWFLAKE_WORKLOAD_IDENTITY_PROVIDER=OIDC

snow sql -x -q "SELECT CURRENT_USER();"
```

`-x` uses those settings without loading a saved connection. The query returns the Snowflake service user. To check the connection without running SQL, use `snow connection test -x` with the same environment variables.

For saved connections, token files, or command-line flags, see [OIDC token options](#label-snowcli-oidc-token-options).

If your runtime can’t provide an OIDC token, check which [other authentication methods](#label-snowcli-auth-choose) your organization supports.

## Connection reference

Use this reference to look up configuration files, connection commands, or authentication methods beyond the setup paths above.

### How connections work

A named connection saves settings you can reuse. A temporary connection uses parameters from the command line and environment without loading a saved connection.

#### Connection files

In `config.toml`, define each connection under a section named `[connections.<name>]`. For a complete example, see [Configure local OAuth manually](#label-snowcli-oauth-local). Connection definitions support the same options as the [Snowflake Connector for Python](/developer-guide/python-connector/python-connector-api#label-snowflake-connector-methods-connect).

To select a default connection in the file, set `default_connection_name` at the top of `config.toml`, outside any connection definition:

Copy code

```
default_connection_name = "myconnection"
```

Note

For macOS and Linux systems, Snowflake CLI requires the `config.toml` file to limit its file permissions to read and write for the file owner only. To set the required file permissions, execute the following commands:

Copy code

```
chown $USER config.toml
chmod 0600 config.toml
```

You can relax this check for files with `0644` permissions (readable by group or others) by setting `SF_SKIP_TOKEN_FILE_PERMISSIONS_VERIFICATION=true` or `SKIP_TOKEN_FILE_PERMISSIONS_VERIFICATION=true`. With either variable set, `config.toml` and `connections.toml` files with `0644` permissions emit a warning instead of a hard error, which aligns with the behavior of `snowflake-connector-python`. Files that are writable by group or others remain a hard error regardless of these environment variables.

##### Use `connections.toml` to share connections with other tools

Snowflake CLI and other Snowflake developer tools (VS Code Extension, Cortex Code, SnowConvert) all read `connections.toml`, so connections you define there work across all of them.

Pick the setup that matches your tools:

- **Snowflake CLI only:** keep both connections and CLI settings in `config.toml`. You don’t need `connections.toml`.
- **Multiple Snowflake tools:** put shared connections in `connections.toml` and keep CLI-specific settings (such as `default_connection_name`) in `config.toml`.

Place `connections.toml` in the [same directory](/developer-guide/snowflake-cli/connecting/configure-cli#label-cli-config-locations) as `config.toml`. It should contain only connections, with section names that omit the `connections` prefix: `[connections.myconnection]` becomes `[myconnection]`.

Note

If both `config.toml` and `connections.toml` exist, Snowflake CLI reads connections from `connections.toml` and ignores those in `config.toml`.

#### Connection parameter precedence

When a connection parameter is set in more than one place, Snowflake CLI uses this order, highest priority first:

1. Command-line parameters.
2. Environment variables for a named connection, such as `SNOWFLAKE_CONNECTIONS_MYCONNECTION_ROLE`.
3. Values from the connection defined in `config.toml` or `connections.toml`.
4. Generic environment variables, such as `SNOWFLAKE_ROLE`.

To skip loading a saved connection, [use a temporary connection](#label-snowcli-temporary-connection).

#### Use a temporary connection

Use `--temporary-connection` (`-x`) to run a command without a saved connection. Supply connection parameters through command-line flags and [generic environment variables](#label-snowcli-environment-creds). Snowflake CLI doesn’t load connection definitions from `config.toml` or `connections.toml`. The [OIDC example](#label-snowcli-wif) uses this option.

For [key-pair authentication](#label-snowcli-private-key), set `SNOWFLAKE_AUTHENTICATOR=SNOWFLAKE_JWT` and supply the key in one of two ways:

- If the key file is available, set `SNOWFLAKE_PRIVATE_KEY_FILE` to its path.
- If the runner gets the key from a secrets store, pass its contents through `SNOWFLAKE_PRIVATE_KEY_RAW`. Don’t also set `SNOWFLAKE_PRIVATE_KEY_FILE`.

If you use password authentication, set `SNOWFLAKE_PASSWORD` in the environment.

#### Use environment variables for Snowflake credentials

You can supply Snowflake credentials with system environment variables.
The following generic variables fill a connection parameter only when a command-line flag and the selected connection haven’t already set that parameter.
With `--temporary-connection` (`-x`), no saved connection is loaded, so these variables supply the parameters:

- `SNOWFLAKE_ACCOUNT`
- `SNOWFLAKE_USER`
- `SNOWFLAKE_PASSWORD`
- `SNOWFLAKE_DATABASE`
- `SNOWFLAKE_SCHEMA`
- `SNOWFLAKE_ROLE`
- `SNOWFLAKE_WAREHOUSE`
- `SNOWFLAKE_HOST`
- `SNOWFLAKE_PORT`
- `SNOWFLAKE_PROTOCOL`
- `SNOWFLAKE_AUTHENTICATOR`
- `SNOWFLAKE_PRIVATE_KEY_FILE`
- `SNOWFLAKE_PRIVATE_KEY_PATH`
- `SNOWFLAKE_PRIVATE_KEY_RAW`
- `SNOWFLAKE_SESSION_TOKEN`
- `SNOWFLAKE_MASTER_TOKEN`
- `SNOWFLAKE_TOKEN`
- `SNOWFLAKE_TOKEN_FILE_PATH`
- `SNOWFLAKE_OAUTH_CLIENT_ID`
- `SNOWFLAKE_OAUTH_CLIENT_SECRET`
- `SNOWFLAKE_OAUTH_AUTHORIZATION_URL`
- `SNOWFLAKE_OAUTH_TOKEN_REQUEST_URL`
- `SNOWFLAKE_OAUTH_REDIRECT_URI`
- `SNOWFLAKE_OAUTH_SCOPE`
- `SNOWFLAKE_OAUTH_DISABLE_PKCE`
- `SNOWFLAKE_OAUTH_ENABLE_REFRESH_TOKENS`
- `SNOWFLAKE_OAUTH_ENABLE_SINGLE_USE_REFRESH_TOKENS`
- `SNOWFLAKE_CLIENT_STORE_TEMPORARY_CREDENTIAL`
- `SNOWFLAKE_WORKLOAD_IDENTITY_PROVIDER`

`SNOWFLAKE_PRIVATE_KEY_FILE` and `SNOWFLAKE_PRIVATE_KEY_PATH` both set the private key file. If the connection doesn’t already have a key file, `SNOWFLAKE_PRIVATE_KEY_FILE` is applied first.
To replace one key of a connection that already exists, set `SNOWFLAKE_CONNECTIONS_<NAME>_<KEY>`. `<NAME>` is the connection name in uppercase, and `<KEY>` is the Snowflake CLI parameter name, such as `PASSWORD` or `PRIVATE_KEY_FILE`. This variable replaces that key from the file. It doesn’t create a connection that isn’t already defined.
For an encrypted private key, set `PRIVATE_KEY_PASSPHRASE`. That variable takes precedence over `private_key_passphrase` or `private_key_file_pwd` on the connection. It isn’t one of the `SNOWFLAKE_*` fill-in variables in the previous list.

If you use password authentication, supply the password through `SNOWFLAKE_CONNECTIONS_<NAME>_PASSWORD` for a named connection or `SNOWFLAKE_PASSWORD` for a temporary connection. Don’t store it in a configuration file or pass it as a command-line argument.

#### Pass connection parameters to the `snow` command

You can pass connection parameters directly in every `snow` command that requires a connection. For a full list of connection configuration parameters, execute the `snow sql --help` command, as shown. Note that the output shows only the section with the connection configuration options.

Copy code

```
snow sql --help
```

```
╭─ Connection configuration ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ --connection,--environment             -c      TEXT     Name of the connection, as defined in your config.toml. Default: default.
│ --host                                         TEXT     Host address for the connection. Overrides the value specified for the connection.
│ --port                                         INTEGER  Port for the connection. Overrides the value specified for the connection.
│ --account,--accountname                        TEXT     Name assigned to your Snowflake account. Overrides the value specified for the connection.
│ --user,--username                              TEXT     Username to connect to Snowflake. Overrides the value specified for the connection.
│ --password                                     TEXT     Snowflake password. Overrides the value specified for the connection.
│ --authenticator                                TEXT     Snowflake authenticator. Overrides the value specified for the connection.
│ --private-key-file,--private-key-path          TEXT     Snowflake private key file path. Overrides the value specified for the connection.
│ --token                                        TEXT     OAuth token to use when connecting to Snowflake.
│ --token-file-path                              TEXT     Path to file with an OAuth token that should be used when connecting to Snowflake.
│ --database,--dbname                            TEXT     Database to use. Overrides the value specified for the connection.
│ --schema,--schemaname                          TEXT     Database schema to use. Overrides the value specified for the connection.
│ --role,--rolename                              TEXT     Role to use. Overrides the value specified for the connection.
│ --warehouse                                    TEXT     Warehouse to use. Overrides the value specified for the connection.
│ --temporary-connection                 -x               Uses connection defined with command-line parameters, instead of one defined in config.
│ --mfa-passcode                                 TEXT     Token to use for multi-factor authentication (MFA).
│ --oauth-client-id                              TEXT     Value of the client ID provided by the identity provider for Snowflake integration.
│ --oauth-client-secret                          TEXT     Value of the client secret provided by the identity provider for Snowflake integration.
│ --oauth-authorization-url                      TEXT     Identity provider endpoint supplying the authorization code to the driver.
│ --oauth-token-request-url                      TEXT     Identity provider endpoint supplying the access tokens to the driver.
│ --oauth-redirect-uri                           TEXT     URI to use for the authorization code.
│ --oauth-scope                                  TEXT     Scope requested in the identity provider authorization request.
│ --oauth-disable-pkce                                    Disables Proof Key for Code Exchange (PKCE). Default: False.
│ --oauth-enable-refresh-tokens                           Enables a silent re-authentication when the actual access token becomes outdated. Default: False.
│ --oauth-enable-single-use-refresh-tokens                Whether to opt in to single-use refresh token semantics. Default: False.
│ --client-store-temporary-credential                     Store the temporary credential.
│ --enable-diag                                           Run the python connector diagnostic test.
│ --diag-log-path                                TEXT     Diagnostic report path.
│ --diag-allowlist-path                          TEXT     Diagnostic report path to optional allowlist.
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

#### Local OAuth configuration options

The following table describes the recommended set of parameters for signing in through the browser and having Snowflake CLI remember the sign-in between commands:

| Parameter | Value | What it does |
| --- | --- | --- |
| `account` | Your account identifier | Identifies the account to sign in to. |
| `user` | Your Snowflake user name | The user that signs in through the browser. |
| `authenticator` | `"OAUTH_AUTHORIZATION_CODE"` | Selects the browser sign-in. With no `oauth_client_id`, Snowflake CLI uses the built-in `SNOWFLAKE$LOCAL_APPLICATION` integration. |
| `oauth_scope` | `"refresh_token"` | Asks Snowflake to issue a refresh token along with the access token. Without it, the access token expires in 10 minutes by default, and the next command prompts you to sign in again. |
| `oauth_enable_refresh_tokens` | `true` | Tells Snowflake CLI to use the refresh token to get a new access token when the current one expires, without prompting you to sign in. |
| `client_store_temporary_credential` | `true` | Saves the tokens in the credential store on this computer so a later `snow` command can find them. Without it, every command starts a new sign-in. |

Expand

Show lessSee more

You can also set the following optional parameters:

| Parameter | Use it to |
| --- | --- |
| `role`, `warehouse`, `database`, `schema` | Set session defaults. If you set `role`, also add it to `oauth_scope`. See [Use a specific role](#label-snowcli-oauth-local-role). |
| `host` | Connect to a specific host name, such as `myorganization-myaccount.snowflakecomputing.com`. You typically don’t need it, because Snowflake CLI builds the host from the account identifier. |

Expand

Show lessSee more

#### Use a specific role

If the connection also sets `role`, include that role in `oauth_scope`. A scope you set replaces the role scope Snowflake CLI would have added:

Copy code

```
role = "MY_ROLE"
oauth_scope = "refresh_token session:role:MY_ROLE"
```

### Other authentication methods

If you can’t use [local OAuth](#label-snowcli-oauth-local) for interactive sign-in or [OIDC](#label-snowcli-wif) for unattended jobs, choose a method your organization supports:

- **Interactive sign-in:** [use an external browser with SAML single sign-on](#label-snowcli-externalbrowser) or [use your own OAuth client](#label-snowcli-oauth-code-flow). See also [Use SSO (single sign-on)](#label-snowcli-sso), [Use multi-factor authentication (MFA)](#label-snowcli-mfa), and [Use MFA caching](#label-snowcli-mfa-caching).
- **Unattended jobs without OIDC:** [use key-pair authentication](#label-snowcli-private-key), an [OAuth client credentials flow](#label-snowcli-oauth-client-flow) configured by your organization, or [a native cloud identity with WIF](#use-workload-identity-federation-wif).
- **Existing tokens:** use [an OAuth access token from a file](#label-snowcli-oauth) or [a programmatic access token](#label-snowcli-pat).

#### Use an external browser

You can use your browser to authenticate your Snowflake CLI connection with any SAML 2.0 compliant identity provider (IdP), such as Okta or Active Directory Federation Services.

Note

The `externalbrowser` authenticator is only supported in terminal windows that have web browser access. For example, a terminal window on a remote machine accessed through an SSH (Secure Shell) session might require additional setup to open a web browser.

If you don’t have access to a web browser, but your IdP is Okta, you can use native Okta by setting the authenticator to `https://<okta_account_name>.okta.com`.

To use external browser authentication, use one of the following methods:

- Use the `snow connection add --authenticator` command option:

  Copy code

  ```
  snow connection add --authenticator EXTERNALBROWSER
  ```
- Set `authenticator` to `EXTERNALBROWSER` in your `config.toml` file:

  Copy code

  ```
  [connections.externalbrowser]
  account = "my_account"
  user = "jdoe"
  authenticator = "EXTERNALBROWSER"
  ```

#### Use SSO (single sign-on)

If you have [configured Snowflake to use single sign-on (SSO)](/user-guide/admin-security-fed-auth-overview), you can configure your client application to use SSO for authentication. See [Using SSO with client applications that connect to Snowflake](/user-guide/admin-security-fed-auth-use#label-sso-with-command-line-clients) for details and configure your connection using the instructions for Python.

#### Use your own OAuth client (authorization code)

Use this when the account requires your own OAuth client ID and client secret. For Snowflake’s built-in local application, see [Configure local OAuth manually](#label-snowcli-oauth-local). For more information about this flow and its parameters, see [Enable the OAuth 2.0 Authorization Code flow](/developer-guide/python-connector/python-connector-connect#label-python-oauth-code-flow) in the Snowflake Connector for Python documentation.

Add a connection definition to your `config.toml` file similar to the following:

Copy code

```
[connections.oauth]
authenticator = "OAUTH_AUTHORIZATION_CODE"
user = "user"
account = "account"
oauth_client_id = "client_id"
oauth_client_secret = "client_secret"
oauth_redirect_uri = "http://localhost:8001/snowflake/oauth-redirect"
oauth_scope = "refresh_token session:role:PUBLIC"
oauth_enable_refresh_tokens = true
client_store_temporary_credential = true
```

`refresh_token` in `oauth_scope`, plus `oauth_enable_refresh_tokens` and `client_store_temporary_credential`, let a later command reuse your sign-in without prompting. See [Snowflake OAuth for local applications](#label-snowcli-oauth-local).

#### Use multi-factor authentication (MFA)

To use MFA:

1. Set up [multi-factor authentication](/user-guide/security-mfa) in Snowflake and set the `authenticator` parameter to `SNOWFLAKE` (which is a default value).
2. If you want to use a Duo-generated passcode instead of the push mechanism, use either the `--mfa-passcode <passcode>` option or set `passcode_in_password = true` in the `config.toml` file and include the passcode in your password as described in [Using MFA with Python](/user-guide/security-mfa#label-security-mfa-python).

   Note

   If you want to use the passcode in the password for authentication, after executing the first `snow` command, you can no longer provide the passcode as long as the token is valid. You must do the following:

   - Remove the passcode from the password.
   - Remove or comment the `passcode_in_password = true` in the `config.toml` file.

#### Use MFA caching

MFA caching is a security feature that reduces the frequency of Multi-Factor Authentication (MFA) prompts during logins. Frequent MFA prompts can disrupt workflow and decrease productivity. MFA caching addresses this issue by securely storing MFA session information for a specified period. Using MFA caching lets you authenticate without repeatedly entering MFA codes, as long as they are within the cached session’s timeframe.

To enable MFA caching:

1. For your account, set `ALLOW_CLIENT_MFA_CACHING = true`:

   Copy code

   ```
   ALTER ACCOUNT SET ALLOW_CLIENT_MFA_CACHING = TRUE;
   ```
2. In your `config.toml` file, add `authenticator = "USERNAME_PASSWORD_MFA"` to your connection:

   Copy code

   ```
   [connections.myconnection]
   account = "my_account"
   user = "jdoe"
   password = "my_password"
   authenticator = "USERNAME_PASSWORD_MFA"
   ```

With MFA caching enabled, you approve the MFA prompt once, and subsequent `snow` commands reuse the
cached token until it expires. Without it, every `snow` command that opens a new connection issues a
new MFA prompt.

Note

On Linux, token caching also requires secure credential storage, such as keyring with a Secret
Service backend. Without it, you are prompted on every connection even when the account parameter
and the connection are both configured as described.

For more information, see [Using MFA token caching to minimize the number of prompts during authentication — \*optional\*](/user-guide/security-mfa#label-mfa-token-caching).

#### Use a private key file for authentication

To use a private key file for authentication, your connection configuration requires you to set the `authenticator`
parameter to `SNOWFLAKE_JWT` and provide the path to the file with your private key similar to the following:

- Specify the `--private-key-file` option in the `snow connection add` command, as shown:

  Copy code

  ```
  snow connection add \
  --connection-name jwt \
  --authenticator SNOWFLAKE_JWT \
  --private-key-file ~/.ssh/sf_private_key.p8
  ```
- Use the configuration file:

  Copy code

  ```
  [connections.jwt]
  account = "my_account"
  user = "jdoe"
  authenticator = "SNOWFLAKE_JWT"
  private_key_file = "~/sf_private_key.p8"
  ```

For more details on configuring key pair authentication, see [Key-pair authentication and key-pair rotation](/user-guide/key-pair-auth).

Snowflake CLI looks for the private key in the connection parameters in the following order:

1. If `private_key_file` is specified, Snowflake CLI reads the key from the specified file path.
2. If `private_key_path` is specified, Snowflake CLI reads the key from the specified file path.
3. If `private_key_file` or `private_key_path` are not specified, Snowflake CLI reads the key directly from the `private_key_raw` parameter.

Caution

If you specify your private key in the `private_key_raw` parameter,
Snowflake recommends using either the `SNOWFLAKE_CONNECTIONS_<NAME>_PRIVATE_KEY_RAW`
or the `SNOWFLAKE_PRIVATE_KEY_RAW` environment variables for improved security.

Note

If your private key is passphrase-protected, set the `PRIVATE_KEY_PASSPHRASE` environment variable to that passphrase.

#### Use the OAuth 2.0 Client Credentials flow

Use this for a service that signs in as itself. There is no person to sign in. For interactive sign-in, see [Sign in and run your first query](/developer-guide/snowflake-cli/connecting/connect#connect-to-snowflake-for-the-first-time). For more information about this flow and its parameters, see [Enable the OAuth 2.0 Client Credentials flow](/developer-guide/python-connector/python-connector-connect#label-python-oauth-client-flow) in the Snowflake Connector for Python documentation.

Add a connection definition to your `config.toml` file similar to the following:

Copy code

```
[connections.oauth]
authenticator = "OAUTH_CLIENT_CREDENTIALS"
user = "user"
account = "account"
oauth_client_id = "client_id"
oauth_client_secret = "client_secret"
oauth_token_request_url = "http://identity.provider.com/token"
oauth_scope = "session:role:PUBLIC"
```

#### Use workload identity federation (WIF)

For a CLI example with an OIDC token, see [Authenticate unattended jobs with OIDC](#label-snowcli-wif). WIF also supports native AWS, Azure, and Google Cloud identities. For details, see [Workload identity federation](/user-guide/workload-identity-federation).

##### Set up WIF connections

To set up a WIF connection, you need to create a service account in Snowflake using the following steps:

1. Create a service user in Snowflake with the proper WORKLOAD\_IDENTITY:

> Copy code
>
> ```
> CREATE USER <username>
> WORKLOAD_IDENTITY = (
>   TYPE = <WIF type>
>   // ...
> )
> TYPE = SERVICE
> DEFAULT_ROLE = PUBLIC;
> ```

1. Configure a connection in Snowflake CLI using either of the following methods
   - Add the connection to the `config.toml` file

     Copy code

     ```
     [connections.my_wif_conn]
     account = "my_account"
     authenticator = "WORKLOAD_IDENTITY"
     workload_identity_provider = "<provider type>"
     ```
   - Use the `snow connection add` command:

     Copy code

     ```
     snow connection add \
      --connection-name my_wif_conn \
      --account <account> \
      --authenticator WORKLOAD_IDENTITY \
      --workload-identity-provider <provider type>
     ```

where:

> `<provider type>` is one of the following:
>
> - AWS
> - AZURE
> - GCP
> - OIDC

##### OIDC token options

Use a fresh ID token from your OIDC provider. If you use a saved WIF connection, set `workload_identity_provider = "OIDC"` and select it with `-c <name>` instead of `-x`.

- **Environment variable:** Set `SNOWFLAKE_TOKEN`, or use `SNOWFLAKE_CONNECTIONS_<NAME>_TOKEN` for a specific saved connection. Use uppercase for `<NAME>`.
- **Token file:** Pass the file path with `--token-file-path` or set `token_file_path` in a saved connection.
- **Command-line token:** Pass the token with `--token`. Prefer an environment variable or a file to keep the value out of command-line arguments.

##### Connect to Snowflake using a temporary WIF connection

The following example uses a native AWS identity with a [temporary connection](#label-snowcli-temporary-connection):

Copy code

```
snow sql -x \
--authenticator WORKLOAD_IDENTITY \
--workload-identity-provider AWS \
--account <my_account> \
-q 'select current_user()'

select current_user();
+----------------+
| CURRENT_USER() |
|----------------|
| <user name>    |
+----------------+
```

#### Use an OAuth access token from a file

Use this when you already have an OAuth access token. To sign in interactively, see [Sign in and run your first query](/developer-guide/snowflake-cli/connecting/connect#connect-to-snowflake-for-the-first-time).

To connect with a token file, you can do either of the following:

- Specify the `--token-file-path` option in the `snow connection add` command, as shown:

  Copy code

  ```
  snow connection add --token-file-path "my-token.txt"
  ```
- In the `config.toml` file, set `authenticator = "OAUTH"`, and add the `token_file_path` parameter to the connection definition, as shown:

  Copy code

  ```
  [connections.oauth]
  account = "my_account"
  user = "jdoe"
  authenticator = "OAUTH"
  token_file_path = "my-token.txt"
  ```

#### Use PAT (Programmatic Access Token)

Programmatic Access Token (PAT) is a Snowflake-specific authentication method. The feature must be enabled for the account before usage (see the [Prerequisites](/user-guide/programmatic-access-tokens#label-pat-prerequisites) for more information). Authentication with PAT doesn’t involve any human interaction.

To use PAT with the connection, set `authenticator` to `PROGRAMMATIC_ACCESS_TOKEN` and `token_file_path` to point to the file with the token, as shown:

Copy code

```
[connections.externalbrowser]
account = "my_account"
user = "jdoe"
authenticator = "PROGRAMMATIC_ACCESS_TOKEN"
token_file_path = "path-to-pat-token"
```

For more information about PATs, see [Using programmatic access tokens for authentication](/user-guide/programmatic-access-tokens).

### Manage and troubleshoot connections

The `snow connection` commands let you create, manage, and test Snowflake connections.

#### Add a connection

Note

If you need to add a connection for Snowflake Open Catalog, see [Create a Snowflake CLI connection for Open Catalog](https://other-docs.snowflake.com/opencatalog/sso-configure-open-catalog#create-a-snowflake-cli-connection-for-open-catalog) in the
Open Catalog documentation. You might need to add this connection for tasks like configuring Open Catalog to use SSO.

The prompts in this section lead to password authentication unless you enter a different authenticator. For browser sign-in, see [Sign in and run your first query](/developer-guide/snowflake-cli/connecting/connect#connect-to-snowflake-for-the-first-time). If you use `snow connection add` to set up local OAuth manually, add `oauth_scope` and `oauth_enable_refresh_tokens` to the configuration file.

To create a new connection and add it to the [configuration file](/developer-guide/snowflake-cli/connecting/configure-cli#label-cli-config-locations), do the following:

1. Execute the `snow connection add` command:

   Copy code

   ```
   snow connection add
   ```
2. When prompted, supply the required connection, account, and username parameters, as well as any other desired optional parameters. Note that additional parameters might be required depending on the authentication method you choose. For a description and the expected format of each value, see [`snow connection add`](/developer-guide/snowflake-cli/command-reference/connection-commands/add-connection).

   ```
   Enter connection name: <connection_name>
   Enter account: <account>
   Enter user: <user-name>
   Enter password: <password>
   Enter role: <role-name>
   Enter warehouse: <warehouse-name>
   Enter database: <database-name>
   Enter schema: <schema-name>
   Enter host: <host-name>
   Enter port: <port-number>
   Enter region: <region-name>
   Enter authenticator: <authentication-method>
   Enter workload identity provider: <workload-identity-provider>
   Enter private key file: <path-to-private-key-file>
   Enter token file path: <path-to-mfa-token>
   Wrote new connection <connection-name> to config.toml
   ```

You can also add values for specific parameters on the command line, as shown:

Copy code

```
snow --config-file config.toml connection add -n myconnection2 --account myaccount2 --user jdoe2
```

Note

If the command finishes with an error, such as if the `--private-key-file` option references a non-existing file, the connection is not saved in the `config.toml` configuration file.

By default, the `snow connection add` command prompts for optional parameters if they are not specified on the command line. If you want to add connections without specifying some optional parameter, like `account`, and skip the interactive prompts, you can use the `--no-interactive` option, as shown:

Copy code

```
snow connection add -n myconnection2 --user jdoe2 --no-interactive
```

After adding a connection, you can [test the connection](#label-cli-test-connection) to make sure it works correctly.

#### List defined connections

To list the available connections, enter the `snow connection list` command, as shown:

Copy code

```
snow connection list
```

```
+-------------------------------------------------------------------------------------------------+
| connection_name | parameters                                                       | is_default |
|-----------------+------------------------------------------------------------------+------------|
| myconnection    | {'account': 'myaccount', 'user': 'jondoe', 'password': '****',   | False      |
|                 | 'database': 'my_db', 'schema': 'my_schema', 'warehouse':         |            |
|                 | 'my-wh'}                                                         |            |
| myconnection2   | {'account': 'myaccount2', 'user': 'jdoe2'}                       | False      |
+-------------------------------------------------------------------------------------------------+
```

#### Test and diagnose a connection

To test whether a connection can successfully connect to Snowflake, enter the `snow connection test` command, similar to the following:

Copy code

```
snow connection test -c myconnection2
```

```
+--------------------------------------------------+
| key             | value                          |
|-----------------+--------------------------------|
| Connection name | myconnection2                  |
| Status          | OK                             |
| Host            | example.snowflakecomputing.com |
| Account         | myaccount2                     |
| User            | jdoe2                          |
| Role            | ACCOUNTADMIN                   |
| Database        | not set                        |
| Warehouse       | not set                        |
+--------------------------------------------------+
```

If you encounter connectivity issues, you can run diagnostics directly within Snowflake CLI. Snowflake Support might also request this information to help you with connectivity issues.

The diagnostics collection uses the following `snow connection test` command options:

- `--enable-diag` to generate a diagnostic report.
- `--diag-log-path` to specify the absolute path for the generated report.
- `--diag-allowlist-path` to specify the absolute path to a JSON file containing the output of the SYSTEM$ALLOWLIST() or SYSTEM$ALLOWLIST\_PRIVATELINK() SQL commands. This option is required only if the user defined in the connection does not have permission to run the system allowlist functions or if connecting to the account URL fails.

The following example generates a diagnostic report for the `myconnection2` connection and stores it in the `~/report/SnowflakeConnectionTestReport.txt` file:

Copy code

```
snow connection test -c myconnection2 --enable-diag --diag-log-path $HOME/report
```

```
+----------------------------------------------------------------------------+
| key                  | value                                               |
|----------------------+-----------------------------------------------------|
| Connection name      | myconnection2                                       |
| Status               | OK                                                  |
| Host                 | example.snowflakecomputing.com                      |
| Account              | myaccount2                                          |
| User                 | jdoe2                                               |
| Role                 | ACCOUNTADMIN                                        |
| Database             | not set                                             |
| Warehouse            | not set                                             |
| Diag Report Location | /Users/<username>/SnowflakeConnectionTestReport.txt |
+----------------------------------------------------------------------------+
```

You can review the report for any connectivity issues and discuss them with your network team. You can also provide the report to Snowflake Support for additional assistance.

#### Remove a connection

You can use the `snow connection remove` command to delete a specific connection, similar to the following:

Copy code

```
snow connection remove bad_connection
```

```
Removed connection bad_connection from /Users/jdoe/.snowflake/config.toml.
```

#### Set the default connection

You can use the `snow connection set-default` command to specify which configuration Snowflake CLI should use as the default, overriding the `default_connection_name`
configuration file and `SNOWFLAKE_DEFAULT_CONNECTION_NAME` variables, if set.

The following example sets the default connection to `myconnection2`:

Copy code

```
snow connection set-default myconnection2
```

```
Default connection set to: myconnection2
```

Note

If both files exist, Snowflake CLI uses only connections from `connections.toml`. Snowflake CLI reads `default_connection_name` from `config.toml` only.

### Import connections from SnowSQL

Run this command once to copy your SnowSQL connections to Snowflake CLI:

Copy code

```
snow helpers import-snowsql-connections
```

The command saves connections in `connections.toml` if it exists, or in `config.toml` otherwise. It asks before replacing an existing connection. To verify an imported connection, run `snow connection test -c <name>`.

See the [command reference](/developer-guide/snowflake-cli/command-reference/helpers-commands/import-snowsql-connections) for what gets copied and how the default connection is handled. For other settings, see the [SnowSQL migration guide](/user-guide/snowsql-migrate).
