# Dec 11, 2026: Caller’s-rights semantic views (*Preview*)

Caller’s-rights semantic views are now in preview. By default, a semantic view runs with owner’s rights: a role with the
SELECT privilege on the semantic view can query it without having privileges on the underlying tables. When you create a
semantic view with caller’s rights, Snowflake authorizes access to the underlying tables and functions as the querying role
instead, so the semantic view doesn’t widen access to the underlying data.

To create a caller’s-rights semantic view, specify `EXECUTE AS CALLER` in [CREATE SEMANTIC VIEW](/sql-reference/sql/create-semantic-view)
or set `execute_as: CALLER` in the [YAML specification](/user-guide/views-semantic/semantic-view-yaml-spec):

Copy code

```
CREATE OR REPLACE SEMANTIC VIEW sales_sv
  TABLES ( ... )
  DIMENSIONS ( ... )
  METRICS ( ... )
  EXECUTE AS CALLER;
```

You can also create and manage caller’s-rights semantic views in Snowsight.

This feature is in preview and is available to all accounts.

For more information, see [Caller’s-rights semantic views](/user-guide/views-semantic/callers-rights).
