# FUNCTION\_INVERSES view

This Information Schema view displays a row for each inverse function relationship that you declare by using the
[ALTER FUNCTION … SET INVERSE FUNCTION](/sql-reference/sql/alter-function) command in the specified (or current) database.

For more information about inverse functions, see [Declaring an inverse function for query optimization](/developer-guide/udf/udf-overview#label-udf-inverse-function).

## Columns

| Column Name | Data Type | Description |
| --- | --- | --- |
| FUNCTION\_CATALOG | VARCHAR | Database to which the function belongs. |
| FUNCTION\_SCHEMA | VARCHAR | Schema to which the function belongs. |
| FUNCTION\_NAME | VARCHAR | Name of the function. |
| ARGUMENT\_SIGNATURE | VARCHAR | Type signature of the function’s arguments. |
| INVERSE\_FUNCTION\_CATALOG | VARCHAR | Database to which the inverse function belongs. NULL if Snowflake can’t resolve the inverse function. |
| INVERSE\_FUNCTION\_SCHEMA | VARCHAR | Schema to which the inverse function belongs. NULL if Snowflake can’t resolve the inverse function. |
| INVERSE\_FUNCTION\_NAME | VARCHAR | Name of the inverse function. NULL if Snowflake can’t resolve the inverse function. |
| INVERSE\_ARGUMENT\_SIGNATURE | VARCHAR | Type signature of the inverse function’s arguments. |
| RELY | VARCHAR(3) | `YES` if the query optimizer can rely on the inverse relationship. |
| RELATIONSHIP\_STATUS | VARCHAR | Status of the inverse function reference:   - `RESOLVED`: Snowflake can find the inverse function. - `UNRESOLVED`: Snowflake can’t find the inverse function, so the optimizer doesn’t use the relationship. |
| RELATIONSHIP\_STATUS\_REASON | VARCHAR | Reason that the relationship is unresolved. NULL if the relationship is resolved. For example, `INVERSE_FUNCTION_NOT_ACTIVE_OR_NOT_AUTHORIZED`. |
| CREATED | TIMESTAMP\_LTZ | Creation time of the function. |
| LAST\_ALTERED | TIMESTAMP\_LTZ | Date and time the function was last altered. |

Expand

Show lessSee more

## Usage notes

- The view displays a row only for functions on which the current role has the USAGE privilege.
- If the current role doesn’t have the USAGE privilege on the inverse function, the row has the status `UNRESOLVED`, and the
  `INVERSE_FUNCTION_CATALOG`, `INVERSE_FUNCTION_SCHEMA`, and `INVERSE_FUNCTION_NAME` columns are NULL.
- If you drop the inverse function, or replace it by using CREATE OR REPLACE, the view keeps the row with the status `UNRESOLVED`. The
  query optimizer stops using the relationship until you declare the inverse function again.

## Examples

Show the inverse function relationships in the current database:

Copy code

```
SELECT function_name,
       argument_signature,
       inverse_function_name,
       inverse_argument_signature,
       rely,
       relationship_status
  FROM INFORMATION_SCHEMA.FUNCTION_INVERSES;
```
