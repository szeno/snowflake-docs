Categories:
:   [System functions](/sql-reference/functions-system) (Control)

# SYSTEM$GDS\_REQUEST\_LISTING

Requests data from a listing that you have access to. Use the [CALL](/sql-reference/sql/call)
to call this stored procedure.

Calling this stored procedure requires a role with the IMPORT SHARE privilege.

## Syntax

Copy code

```
CALL SYSTEM$GDS_REQUEST_LISTING(
  '<listing_id>'
  );
```

## Arguments

`listing_id`
:   Specifies the ID of the listing shared with you.

## Returns

Returns data from the associated listing.
