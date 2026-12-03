Categories:
:   [System functions](/sql-reference/functions-system) (System Information)

# SYSTEM$GDS\_GET\_AVAILABLE\_LISTINGS

Returns the listings that are accessible from the current VPS account.
Use the [CALL](/sql-reference/sql/call) to call this system stored procedure.

## Arguments

None.

## Returns

Returns the listings that you can access from your account.

## Examples

Copy code

```
SELECT * FROM TABLE(SYSTEM$GDS_GET_AVAILABLE_LISTINGS());
```
