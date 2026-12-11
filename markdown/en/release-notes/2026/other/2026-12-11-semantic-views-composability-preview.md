# Dec 11, 2026: Composable semantic views (*Preview*)

Composable semantic views are now in preview. You can use the `IMPORTS` clause of
[CREATE SEMANTIC VIEW](/sql-reference/sql/create-semantic-view) to build a semantic view from the logical tables, relationships, facts,
dimensions, and metrics of other semantic views. Common business definitions are authored once and reused by many
semantic views.

Copy code

```
CREATE SEMANTIC VIEW sales_by_customer
  IMPORTS (
    sv_customers,
    sv_orders METRICS (orders.total_revenue)
  );
```

In YAML, use the `imports` block:

Copy code

```
imports:
  - database_name: my_db
    schema_name: my_schema
    name: sv_customers
  - database_name: my_db
    schema_name: my_schema
    name: sv_orders
    metrics_selection:
      - table: orders
        calculation: total_revenue
```

You can also:

- Import only selected facts, dimensions, and metrics from a semantic view.
- Choose whether to inherit the AI instructions, question categorization, and verified queries of an imported semantic view.
- Add local logical tables, relationships, and calculations to a composed semantic view.

The following commands and views show the imports of a semantic view:

- [DESCRIBE SEMANTIC VIEW](/sql-reference/sql/desc-semantic-view) (new `MODE` option and `IMPORT` rows)
- [SHOW SEMANTIC VIEWS](/sql-reference/sql/show-semantic-views) (new `imports` column)
- [SEMANTIC\_VIEW\_IMPORTS view](/sql-reference/info-schema/semantic_view_imports)

For more information, see [Composable semantic views](/user-guide/views-semantic/composable-semantic-views).
