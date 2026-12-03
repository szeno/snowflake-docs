Categories:
:   [System functions](/sql-reference/functions-system) (System Information)

# SYSTEM$SHOW\_ALLOWED\_PROVIDER\_ORGANIZATIONS

Lists the providers that are allowed to share private listings with the current VPS account.

Calling this system function requires the ORGADMIN role.

## Syntax

Copy code

```
SYSTEM$SHOW_ALLOWED_PROVIDER_ORGANIZATIONS();
```

## Arguments

None.

## Returns

Returns the list of providers allowed to share with your VPS. To remove a provider from this list,
contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).
