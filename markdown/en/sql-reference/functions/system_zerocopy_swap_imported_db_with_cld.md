Categories:
:   [System functions](/sql-reference/functions-system) (System Control)

# SYSTEM$ZEROCOPY\_SWAP\_IMPORTED\_DB\_WITH\_CLD

Exchanges the names of a database that was created from a legacy Salesforce data share and a catalog-linked database that was created from a Salesforce Zero-Copy connector.

Use this function to move queries and references from the legacy database to the catalog-linked database without changing the names that they use.

## Syntax

Copy code

```
SYSTEM$ZEROCOPY_SWAP_IMPORTED_DB_WITH_CLD('<imported_db>', '<cld_db>')
```

## Arguments

`imported_db`
:   The name of the database that was created from a share. Specify it as a string literal. A fully qualified name isn’t needed, because database names are unique.

`cld_db`
:   The name of the catalog-linked database that was created from a Salesforce Zero-Copy connector, as a string literal.

Both databases must be in your account. The arguments aren’t interchangeable.

## Returns

Returns a string that confirms the swap.

## Usage notes

- The function renames the databases in one transaction. It doesn’t move privileges: each database keeps its own grants and ownership.
  After the swap, roles that had access to the legacy database have no access to the catalog-linked database that now carries its name.
  Grant USAGE on the database and its schemas, and SELECT on its views, to those roles.
- Before you swap, check that the connector is connected and that schema names match.
- To undo the swap, call the function again with the names as they are after the swap: the database that was imported first,
  and the catalog-linked database second.
- References to the legacy schema names (`schema_<share>`) keep resolving only if the catalog-linked database has `LEGACY_SALESFORCE_SCHEMA_ALIAS = TRUE`.
  To set it, use [ALTER DATABASE … UPDATE LINKED\_ZEROCOPY\_CONNECTOR](/sql-reference/sql/alter-database-zerocopy-linked).
- The function fails if the first argument isn’t a database created from a share, or the second isn’t a catalog-linked database of a Salesforce connector.

## Access control requirements

A role used to execute this operation must have the following privileges at a minimum:

| Privilege | Object |
| --- | --- |
| OWNERSHIP | The database that was created from a share (`imported_db`). |
| OWNERSHIP | The catalog-linked database (`cld_db`). |

Expand

Show lessSee more

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Examples

Swap the legacy database `SFDC_LEGACY` with the catalog-linked database `SFDC_V2`:

Copy code

```
SELECT SYSTEM$ZEROCOPY_SWAP_IMPORTED_DB_WITH_CLD('SFDC_LEGACY', 'SFDC_V2');
```

Undo the swap. The database that was imported is now named `SFDC_V2`:

Copy code

```
SELECT SYSTEM$ZEROCOPY_SWAP_IMPORTED_DB_WITH_CLD('SFDC_V2', 'SFDC_LEGACY');
```
