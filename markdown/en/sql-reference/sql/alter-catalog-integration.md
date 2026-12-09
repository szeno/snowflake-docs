# ALTER CATALOG INTEGRATION

Modifies the properties of an existing [catalog integration](/user-guide/tables-iceberg#label-tables-iceberg-catalog-integration-def).

See also:
:   [CREATE CATALOG INTEGRATION](/sql-reference/sql/create-catalog-integration) , [DESCRIBE CATALOG INTEGRATION](/sql-reference/sql/desc-catalog-integration), [DROP CATALOG INTEGRATION](/sql-reference/sql/drop-catalog-integration) , [SHOW CATALOG INTEGRATIONS](/sql-reference/sql/show-catalog-integrations)

## Syntax

Copy code

```
ALTER CATALOG INTEGRATION [ IF EXISTS ] <name> SET
  [ REST_AUTHENTICATION = (
      restAuthenticationParams
    ) ]
  [ DEFAULT_STORAGE_CONFIG = (
      USE_PRIVATELINK_ENDPOINT = { TRUE | FALSE }
    ) ]
  [ ENABLED = { TRUE | FALSE } ]
  [ REFRESH_INTERVAL_SECONDS = <value> ]
  [ COMMENT = '<string_literal>' ]
```

Specify at least one property to change. The `restAuthenticationParams` are as follows, depending on your authentication method:

**OAuth**

Copy code

```
restAuthenticationParams (for OAuth) ::=

  OAUTH_CLIENT_SECRET = '<oauth_client_secret>'
```

**Bearer token**

Copy code

```
restAuthenticationParams (for Bearer token) ::=

  BEARER_TOKEN = '<bearer_token>'
```

## Parameters

`name`
:   Specifies the identifier for the catalog integration to alter.

    If the identifier contains spaces or special characters, the entire string must be enclosed in double quotes.
    Identifiers enclosed in double quotes are also case-sensitive.

    For more information, see [Identifier requirements](/sql-reference/identifiers-syntax).

`SET ...`
:   Sets one or more properties of the catalog integration:

    `REST_AUTHENTICATION = ( restAuthenticationParams )`
    :   Specifies the credentials that the catalog integration uses to authenticate with the REST catalog. For the supported parameters, see
        [REST authentication parameters (restAuthenticationParams)](#label-alter-catalog-integration-rest-auth).

    `ENABLED = { TRUE | FALSE }`
    :   Specifies whether the catalog integration is available to use for Iceberg tables.

        > - `TRUE` allows users to create new Iceberg tables that reference this integration.
        > - `FALSE` prevents users from creating new Iceberg tables that reference this integration.

        The value is case-insensitive.

    `DEFAULT_STORAGE_CONFIG = ( USE_PRIVATELINK_ENDPOINT = { TRUE | FALSE } )`
    :   Specifies whether Snowflake uses private connectivity to access table storage with catalog-vended credentials. Set
        `USE_PRIVATELINK_ENDPOINT = TRUE` to enable private storage access, or `FALSE` to use public connectivity. The catalog integration must use
        `ACCESS_DELEGATION_MODE = VENDED_CREDENTIALS`.

        This setting is independent of the connection to the catalog API. For cloud requirements and endpoint setup, see
        [Configure private connectivity to storage for catalog-vended credentials](/user-guide/tables-iceberg-vended-credentials-private-connectivity).

    `REFRESH_INTERVAL_SECONDS = value`
    :   Specifies the number of seconds that Snowflake waits between attempts to poll the external Iceberg catalog for metadata updates
        for [automated refresh](/user-guide/tables-iceberg-auto-refresh).

        For Delta-based tables, specifies the number of seconds that Snowflake waits between attempts to poll your external cloud storage for
        new metadata.

        Values: 30 to 86400, inclusive

        Default: 30 seconds

    `COMMENT = 'string_literal'`
    :   String (literal) that specifies a comment for the integration.

        Default: No value

### REST authentication parameters (restAuthenticationParams)

**OAuth**

> `OAUTH_CLIENT_SECRET = oauth_client_secret`
> :   Your OAuth2 client secret.

**Bearer token**

> `BEARER_TOKEN = bearer_token`
> :   The bearer token for your identity provider. You can alternatively specify a personal access token (PAT).

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| OWNERSHIP | Integration (catalog) | OWNERSHIP is a special privilege on an object that is automatically granted to the role that created the object, but can also be transferred using the [GRANT OWNERSHIP](/sql-reference/sql/grant-ownership) command to a different role by the owning role (or any role with the MANAGE GRANTS privilege). |

Expand

Show lessSee more

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Usage notes

- Regarding metadata:

  Attention

  Customers should ensure that no personal data (other than for a User object), sensitive data, export-controlled data, or other regulated data is entered as metadata when using the Snowflake service. For more information, see [Metadata fields in Snowflake](/sql-reference/metadata).

## Examples

The following example updates the refresh interval for automated refresh to 30 seconds:

Copy code

```
ALTER CATALOG INTEGRATION myCatalogIntegration SET REFRESH_INTERVAL_SECONDS = 30;
```

The following example enables private connectivity to table storage for a catalog integration that uses vended credentials:

Copy code

```
ALTER CATALOG INTEGRATION horizon_catalog_int
  SET DEFAULT_STORAGE_CONFIG = (USE_PRIVATELINK_ENDPOINT = TRUE);
```
