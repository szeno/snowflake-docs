# Dec 11, 2026: Materialized virtual columns (*General availability*)

With this release, materialized virtual columns are generally available. A materialized virtual column stores values that are computed from an expression when rows are written, so queries can read the stored values instead of recomputing the expression for every row.

You can define a materialized virtual column when you create or alter a table by adding the `MATERIALIZED` keyword to a virtual column definition:

Copy code

```
CREATE OR REPLACE TABLE product_metrics (
  product_id INT,
  quantity   INT,
  unit_price NUMBER(10,2),
  line_total NUMBER(38,2) AS (quantity * unit_price) MATERIALIZED
);

ALTER TABLE product_metrics
  ADD COLUMN discounted NUMBER(38,3) AS ((quantity * unit_price) * 0.9) MATERIALIZED;
```

Materialized virtual columns support the following capabilities:

- Store computed values in table files so queries can avoid recomputing expensive expressions.
- Use the stored column’s statistics for file pruning, including for expressions that normally can’t prune.
- Fall back to evaluating the defining expression for files that don’t yet store the column, such as files written before the column was added.

For more information, see [Materialized virtual columns](/sql-reference/virtual-columns#label-materialized-virtual-columns).
