Schemas:
:   [ACCOUNT\_USAGE](/sql-reference/account-usage#label-account-usage-views), [READER\_ACCOUNT\_USAGE](/sql-reference/account-usage#label-reader-account-usage-views)

# LOGIN\_HISTORY view

This Account Usage view can be used to query login attempts by Snowflake users within the last 365 days (1 year).

Details about the error codes/messages for login attempts that were unsuccessful can be found in the following documentation:

- [Federated authentication & SSO error codes](/user-guide/errors-saml)
- [Multi-factor authentication (MFA) error codes](/user-guide/security-mfa-duo#label-mfa-error-codes)
- [OAuth error codes](/user-guide/oauth-snowflake-overview#label-oauth-snowflake-error-codes)

## Columns

| Column Name | Data Type | Description |
| --- | --- | --- |
| READER\_ACCOUNT\_NAME | VARCHAR | Name of the reader account for the user authentication event. This column is only included in the view in the READER\_ACCOUNT\_USAGE schema. |
| EVENT\_ID | NUMBER | Internal/system-generated identifier for the login attempt. |
| EVENT\_TIMESTAMP | TIMESTAMP\_LTZ | Time (in the UTC time zone) of the event occurrence. |
| EVENT\_TYPE | VARCHAR | Event type, such as LOGIN for authentication events. |
| USER\_NAME | VARCHAR | User associated with this event. If the user could not be identified during a failed authentication attempt, this value is NULL. |
| CLIENT\_IP | VARCHAR | IP address where the request originated. This value can be an IPv4 or IPv6 address. |
| REPORTED\_CLIENT\_TYPE | VARCHAR | Reported type of the client software, such as JDBC\_DRIVER, ODBC\_DRIVER, and so on. For the list of values, see [Reported client type](#label-login-history-reported-client-type). This information is not authenticated. |
| REPORTED\_CLIENT\_VERSION | VARCHAR | Reported version of the client software. This information is not authenticated. |
| FIRST\_AUTHENTICATION\_FACTOR | VARCHAR | Method used to authenticate the user (the first factor in multi-factor authentication, if used). |
| SECOND\_AUTHENTICATION\_FACTOR | VARCHAR | The second factor in multi-factor authentication. If the user did not use multi-factor authentication, this value is NULL. |
| IS\_SUCCESS | VARCHAR | Whether the user’s request was successful or not. |
| ERROR\_CODE | NUMBER | Error code, if the request was not successful. |
| ERROR\_MESSAGE | VARCHAR | Error message returned to the user, if the request was not successful. |
| RELATED\_EVENT\_ID | NUMBER | Reserved for future use. |
| CONNECTION | VARCHAR | Name of the connection used by the client, or NULL if the client is not using a connection URL. A connection is a Snowflake object that is part of [Client Redirect](/user-guide/client-redirect). It represents a connection URL that you can use to fail over to another account for business continuity and disaster recovery.     NOTE: If a client authenticates through an identity provider (IdP) that is configured with the account URL rather than the connection URL, the IdP directs the client to the account URL after authentication is complete. The CONNECTION column for this login event is NULL. See [Authentication and Client Redirect](/user-guide/client-redirect#label-authentication-and-client-redirect). |
| CLIENT\_PRIVATE\_LINK\_ID | VARCHAR | If the user logged in using [private connectivity](/user-guide/private-connectivity-inbound), specifies the identifier of the endpoint from which the request originated. |
| FIRST\_AUTHENTICATION\_FACTOR\_ID | VARCHAR | ID of the [credential](/sql-reference/account-usage/credentials) used to authenticate the user (the first factor in multi-factor authentication, if used). |
| SECOND\_AUTHENTICATION\_FACTOR\_ID | VARCHAR | ID of the [credential](/sql-reference/account-usage/credentials) used for the second factor in multi-factor authentication. If the user did not use multi-factor authentication, this value is NULL. |
| LOGIN\_DETAILS | VARCHAR | A JSON object containing details for each login event, including the malicious IP protection category name, the risk category, and the blocking status. |
| AUTHORIZING\_INTEGRATION\_NAME | VARCHAR | Name of the security integration that authorized the login. For OAuth logins, this is the security integration used to grant access. If no security integration authorized the login, this value is NULL. |

Expand

Show lessSee more

## Reported client type

The `REPORTED_CLIENT_TYPE` column contains the client type that Snowflake determines from the application identifier that the client sends when it connects. Snowflake compares the identifier to the known client types without regard to case. If the client doesn’t send an identifier, or the identifier doesn’t match a known client type, the column contains `OTHER`. Because the client sends the identifier, this information is not authenticated.

The column can contain the following values:

| Value | Client |
| --- | --- |
| `OTHER` | Unknown client, or a client that is not in this list |
| `SNOWFLAKE_UI` | Snowsight |
| `SNOWSQL_CLI` | SnowSQL |
| `JDBC_DRIVER` | Snowflake JDBC driver |
| `ODBC_DRIVER` | Snowflake ODBC driver |
| `PYTHON_DRIVER` | Snowflake Connector for Python |
| `JAVASCRIPT_DRIVER` | Snowflake Node.js driver |
| `SQL_API` | Snowflake SQL API |
| `SNOWPIPE_STREAMING_CLIENT_SDK` | Snowpipe Streaming client SDK |
| `SNOWFLAKE_CLI` | Snowflake CLI |
| `C_DRIVER` | Libsnowflakeclient C driver |
| `DOTNET_DRIVER` | Snowflake .NET driver |
| `GO_DRIVER` | Snowflake Go driver |
| `PHP_DRIVER` | Snowflake PHP PDO driver |
| `PY_CORE` | Snowflake Python API (`snowflake.core`) |
| `PYTHON_SNOWPARK` | Snowpark Python |
| `SQL_ALCHEMY` | Snowflake SQLAlchemy |
| `SNOWPARK` | Snowpark Java and Scala |
| `UNIVERSAL_DRIVER` | Snowflake Universal Driver |
| `SNOWFLAKE_OPENFLOW` | Snowflake Openflow |

Expand

Show lessSee more

`SNOWFLAKE_CLI` is reported only if the Snowflake CLI identifies itself as such. Otherwise, the column contains the type of the connector that the CLI uses, for example `PYTHON_DRIVER`.

The `UNIVERSAL_DRIVER` and `SNOWFLAKE_OPENFLOW` values were added in 2026.

Starting in version 9.20, the following values are reported for clients that were previously reported as `OTHER`: `C_DRIVER`, `DOTNET_DRIVER`, `GO_DRIVER`, `PHP_DRIVER`, `PY_CORE`, `PYTHON_SNOWPARK`, `SQL_ALCHEMY`, and `SNOWPARK`. For more information, see [Login history: More specific reported client types](/release-notes/2025/9_20#label-9-20-release-notes-login-history-reported-client-type).

## Usage notes

- Latency for the view may be up to 120 minutes (2 hours).

- `INTERNAL_SNOWFLAKE_IP/0.0.0.0` appears as the client IP for login events triggered by internal Snowflake operations that support
  your usage. For example:

  - Because worksheets exist as unique sessions, when a user accesses a worksheet in [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in),
    Snowflake creates a login event that originates from `INTERNAL_SNOWFLAKE_IP/0.0.0.0`.
  - When a Snowpark Container Services [service](/developer-guide/snowpark-container-services/overview) logs into Snowflake, the client
    IP is masked to `INTERNAL_SNOWFLAKE_IP/0.0.0.0`.
- This view doesn’t record the activity of internal users the system defines to perform various operations, such as maintaining
  Snowsight worksheets.
- Failed authentication attempts where the user could not be identified appear with a NULL USER\_NAME. These events
  occur when authentication fails before the user can be resolved, such as when OAuth client credentials are invalid or
  when a key pair authentication attempt references an unrecognized user.
- To see the blocking status of potentially malicious IP addresses, examine the LOGIN\_DETAILS column output. For examples, see [View network login details](/user-guide/malicious-ip-protection#label-malicious-ip-view-login-details).
