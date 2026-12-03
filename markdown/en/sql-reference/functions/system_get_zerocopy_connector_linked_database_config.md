Categories:
:   [System functions](/sql-reference/functions-system) (System Information)

# SYSTEM$GET\_ZEROCOPY\_CONNECTOR\_LINKED\_DATABASE\_CONFIG

Returns the Zero-Copy connector configuration of a
[catalog-linked database](/user-guide/tables-iceberg-catalog-linked-database) that was created from a
Zero-Copy connector with [CREATE DATABASE … LINKED\_ZEROCOPY\_CONNECTOR](/sql-reference/sql/create-database-zerocopy-linked).
The output is in JSON format.

To get the properties that every catalog-linked database has, such as `sync_interval_seconds`, use
[SYSTEM$GET\_CATALOG\_LINKED\_DATABASE\_CONFIG](/sql-reference/functions/system_get_catalog_linked_database_config).

## Syntax

Copy code

```
SYSTEM$GET_ZEROCOPY_CONNECTOR_LINKED_DATABASE_CONFIG('<database_name>')
```

## Arguments

`database_name`
:   The name of the catalog-linked database you want to get the configuration for.

    Specify it as a string literal enclosed in single quotes.

## Returns

The function returns a string that contains a JSON object with the database’s Zero-Copy connector
configuration.

| Field | Description |
| --- | --- |
| `zerocopy_connector` | Fully qualified name of the Zero-Copy connector the database is mounted from. |
| `zerocopy_partner_type` | Partner type of that connector, such as `SALESFORCE`, `SAP_BDC`, or `WORKDAY`. |
| `legacy_salesforce_schema_alias` | Whether each mounted share is also exposed under its Data Cloud V1 schema name. Returned only for a Salesforce connector. |
| `salesforce_user_friendly_name` | Whether each share’s schema also exposes the short-named views. Returned only for a Salesforce connector. |

Expand

Show lessSee more

The two Salesforce fields are returned only for Salesforce databases. To change them, use
[ALTER DATABASE … UPDATE LINKED\_ZEROCOPY\_CONNECTOR](/sql-reference/sql/alter-database-zerocopy-linked).

## Access control requirements

A role used to execute this operation must have the MONITOR or OWNERSHIP privilege on the database.

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Examples

Get the Zero-Copy connector configuration for a catalog-linked database named `my_sfdc_db`:

Copy code

```
SELECT SYSTEM$GET_ZEROCOPY_CONNECTOR_LINKED_DATABASE_CONFIG('my_sfdc_db');
```

An example output for a Salesforce connector:

Copy code

```
{
  "zerocopy_connector": "MY_DB.MY_SCHEMA.MY_SFDC_CONNECTOR",
  "zerocopy_partner_type": "SALESFORCE",
  "legacy_salesforce_schema_alias": false,
  "salesforce_user_friendly_name": true
}
```

An example output for a SAP® BDC connector:

Copy code

```
{
  "zerocopy_connector": "MY_DB.MY_SCHEMA.MY_SAP_CONNECTOR",
  "zerocopy_partner_type": "SAP_BDC"
}
```
