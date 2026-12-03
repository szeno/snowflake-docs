Categories:
:   [System functions](/sql-reference/functions-system) (System Control)

# SYSTEM$SYNC\_ZEROCOPY\_OBJECTS

Starts one discovery cycle for a catalog-linked database that was created from a Zero-Copy connector, without waiting for the next scheduled cycle.
A discovery cycle finds schemas and tables that the partner added or removed.

The function schedules the cycle and returns immediately. It doesn’t wait for discovery to finish, and it doesn’t refresh table metadata.

## Syntax

Copy code

```
SYSTEM$SYNC_ZEROCOPY_OBJECTS('<database_name>')
```

## Arguments

`database_name`
:   The name of the catalog-linked database to sync. Specify it as a string literal enclosed in single quotes.

    The database must be a catalog-linked database that was created with
    [CREATE DATABASE … LINKED\_ZEROCOPY\_CONNECTOR](/sql-reference/sql/create-database-zerocopy-linked).

## Returns

Returns a string that contains a JSON object.

| Field | Description |
| --- | --- |
| `status` | `SCHEDULED` if a discovery cycle was scheduled, `NOT_SCHEDULED` if none was, or `ERROR` if scheduling failed. |
| `reason` | For `NOT_SCHEDULED`, either `ALREADY_RUNNING` (a discovery cycle is already in progress) or `INELIGIBLE` (discovery is suspended or the database isn’t eligible). Otherwise `null`. |
| `message` | Explanation for the `NOT_SCHEDULED` and `ERROR` outcomes. |
| `database` | Name of the database. |

Expand

Show lessSee more

## Usage notes

- To follow the progress of the sync, use [SYSTEM$CATALOG\_LINK\_STATUS](/sql-reference/functions/system_catalog_link_status).
- If the reason is `INELIGIBLE` because discovery is suspended, resume it with
  [ALTER DATABASE … RESUME DISCOVERY](/sql-reference/sql/alter-database-zerocopy-linked), which requires the OWNERSHIP privilege on the database,
  and call the function again.
- To change how often discovery runs, set `SYNC_INTERVAL_SECONDS` with
  [ALTER DATABASE … UPDATE LINKED\_ZEROCOPY\_CONNECTOR](/sql-reference/sql/alter-database-zerocopy-linked).
- The function fails for a database that wasn’t created from a Zero-Copy connector.
- The function changes which schemas and tables exist in the database. To make existing tables pick up the partner’s latest table metadata sooner,
  change the connector’s interval with [SYSTEM$SET\_ZEROCOPY\_METADATA\_AUTO\_REFRESH\_INTERVAL](/sql-reference/functions/system_set_zerocopy_metadata_auto_refresh_interval).

## Access control requirements

A role used to execute this operation must have the MODIFY or OWNERSHIP privilege on the catalog-linked database.

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Examples

Start a discovery cycle for a catalog-linked database named `my_sales_order`:

Copy code

```
SELECT SYSTEM$SYNC_ZEROCOPY_OBJECTS('my_sales_order');
```

Copy code

```
{
  "status": "SCHEDULED",
  "reason": null,
  "database": "MY_SALES_ORDER"
}
```

A call while a cycle is still running:

Copy code

```
{
  "status": "NOT_SCHEDULED",
  "reason": "ALREADY_RUNNING",
  "message": "A catalog sync is already in progress for this database; no new run was scheduled.",
  "database": "MY_SALES_ORDER"
}
```
