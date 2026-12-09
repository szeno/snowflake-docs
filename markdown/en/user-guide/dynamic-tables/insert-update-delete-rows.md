# Insert, update, and delete rows in dynamic tables

Data engineers and data stewards can run [DML statements](/sql-reference/sql-dml) directly on two kinds of dynamic
tables to correct rows or delete personal data, such as for a
[GDPR erasure request](#label-dynamic-tables-row-changes-erasure), without
reprocessing the rest of the table; deleted rows stay in
[Time Travel](/user-guide/data-time-travel#label-time-travel-data-retention-period) and [Fail-safe](/user-guide/data-failsafe)
until their retention periods end. A dynamic table with a [frozen region](/user-guide/dynamic-tables/frozen-regions) accepts [INSERT](/sql-reference/sql/insert),
[UPDATE](/sql-reference/sql/update), [DELETE](/sql-reference/sql/delete), and [MERGE](/sql-reference/sql/merge) on rows
in that region only, and a [custom incremental dynamic table](/user-guide/dynamic-tables/custom-incrementalization)
accepts INSERT, UPDATE, DELETE, MERGE, [TRUNCATE TABLE](/sql-reference/sql/truncate-table), and
[INSERT OVERWRITE](/sql-reference/sql/insert) on any row.

## Check which dynamic tables accept row changes

The statements that a dynamic table accepts depend on how you define it:

| Dynamic table | INSERT, UPDATE, DELETE, MERGE | TRUNCATE TABLE, INSERT OVERWRITE | Rows you can change |
| --- | --- | --- | --- |
| SELECT-based, without a frozen region | Not supported ([error 002706](/user-guide/dynamic-tables/error-codes#error-002706)) | Not supported ([error 002706](/user-guide/dynamic-tables/error-codes#error-002706)) | None |
| SELECT-based, with a [frozen region](#label-dynamic-tables-row-changes-frozen) | Supported | Not supported ([error 002706](/user-guide/dynamic-tables/error-codes#error-002706)) | Rows in the frozen region |
| [Custom incremental](#label-dynamic-tables-row-changes-ci) | Supported | Supported, including conditional overwrite with `DELETING WHERE` | Any row |

Expand

Show lessSee more

## Change rows in a frozen region

The following example adds the frozen region from [Frozen regions and backfill](/user-guide/dynamic-tables/frozen-regions) to `dt_orders`, then
deletes an order with a filter that selects only rows in the frozen region:

Copy code

```
ALTER DYNAMIC TABLE dt_orders
  SET FROZEN WHERE (order_date < CURRENT_TIMESTAMP() - INTERVAL '30 days');

DELETE FROM dt_orders
  WHERE customer_id = 2
    AND order_date < '2025-01-16';
```

The constant bound `'2025-01-16'` is more than 30 days before the most recent refresh. On the sample data from
[Create a dynamic table](/user-guide/dynamic-tables/create), the statement deletes order 1002.

### Restrictions on changes in a frozen region

The following restrictions apply:

- If the statement inserts, updates, or deletes any row outside the frozen region, the whole statement fails with
  [error 002849](/user-guide/dynamic-tables/error-codes#error-002849). A row for which the frozen region predicate
  evaluates to NULL isn’t in the frozen region.
- Time functions in the frozen region predicate, such as `CURRENT_TIMESTAMP()`, resolve to the
  [data timestamp](/sql-reference/functions/dynamic_table_refresh_history) of the most recent successful refresh. In the
  statement’s filter, they resolve to the current time, so use a constant value instead.
- An UPDATE statement or MERGE update clause can’t assign a column that the frozen region predicate references, even
  to the same value. An INSERT statement or MERGE insert clause must assign each of those columns, and a MERGE insert
  clause can’t assign NULL to them. A statement that breaks either rule fails with
  [error 002850](/user-guide/dynamic-tables/error-codes#error-002850).
- After you change an existing frozen region predicate, statements can change only rows that are in both the new frozen
  region and the frozen region as of the last completed refresh, until the next refresh completes.
- If the frozen region predicate changes while a statement runs, the statement, or its multi-statement transaction,
  fails with [error 002858](/user-guide/dynamic-tables/error-codes#error-002858). Retry the statement or the
  transaction.
- The dynamic table must be initialized. Otherwise, the statement fails with
  [error 002741](/user-guide/dynamic-tables/error-codes#error-002741).

### Know whether a refresh or reinitialization keeps your changes

Refreshes skip rows in the frozen region, so your changes stay and don’t appear in the refresh history. If changing or
removing the frozen region triggers reinitialization, the next refresh reprocesses every row in the new active region
from the definition. Your changes to those rows are lost: a deleted row comes back if the definition still produces it,
and an inserted row is removed unless the definition produces it. For the changes that trigger reinitialization, see
[What triggers reinitialization](/user-guide/dynamic-tables/modify#label-dynamic-tables-evolving-reinitialization-triggers).

## Change rows in a custom incremental dynamic table

A custom incremental dynamic table accepts INSERT, UPDATE, DELETE, MERGE, TRUNCATE TABLE, and INSERT OVERWRITE on any row.

### Correct rows between refreshes

The following example creates a custom incremental dynamic table from `raw_orders` in
[Create a dynamic table](/user-guide/dynamic-tables/create), under a new name because CREATE OR ALTER can’t convert the SELECT-based
`dt_orders`:

Copy code

```
CREATE OR ALTER DYNAMIC TABLE dt_order_status (
  order_id INT,
  order_status VARCHAR
)
  TARGET_LAG = '10 minutes'
  WAREHOUSE = transform_wh
  REFRESH USING (
    MERGE INTO SELF AS tgt
    USING (
      SELECT order_id, order_status
      FROM raw_orders CHANGES(INFORMATION => APPEND_ONLY)
    ) AS src
    ON tgt.order_id = src.order_id
    WHEN MATCHED THEN UPDATE SET order_status = src.order_status
    WHEN NOT MATCHED THEN INSERT (order_id, order_status)
      VALUES (src.order_id, src.order_status)
  );
```

The initial refresh inserts a row for each order. The following statements change three rows:

Copy code

```
UPDATE dt_order_status SET order_status = 'cancelled' WHERE order_id = 1003;
DELETE FROM dt_order_status WHERE order_id = 1005;
INSERT INTO dt_order_status (order_id, order_status) VALUES (9001, 'manual_adjustment');
```

Insert a new order into `raw_orders`, then refresh the dynamic table:

Copy code

```
INSERT INTO raw_orders (order_id, customer_id, order_date, product_name, quantity, unit_price, order_status)
  VALUES (1006, 3, '2025-01-17 09:00:00', 'Gadget X', 2, 12.50, 'pending');

ALTER DYNAMIC TABLE dt_order_status REFRESH;

SELECT order_id, order_status FROM dt_order_status ORDER BY order_id;
```

```
+----------+-------------------+
| ORDER_ID | ORDER_STATUS      |
|----------+-------------------|
|     1001 | completed         |
|     1002 | completed         |
|     1003 | cancelled         |
|     1004 | completed         |
|     1006 | pending           |
|     9001 | manual_adjustment |
+----------+-------------------+
```

Orders 1003, 1005, and 9001 keep your changes because no new `raw_orders` row matched them.

### Replace rows with a conditional overwrite

To replace the rows that match a predicate, run `INSERT OVERWRITE ... DELETING WHERE`. The following example replaces
the four rows for fact 4 in `dt_fact_audiences` from
[Replace all dimension combinations for changed facts (INSERT OVERWRITE)](/user-guide/dynamic-tables/custom-incrementalization#label-dynamic-tables-custom-incremental-multiple-matches) with
one row:

Copy code

```
INSERT OVERWRITE INTO dt_fact_audiences
  DELETING WHERE (fact_key = 4)
  VALUES (4, 10, 20, 450);
```

The next refresh applies its `REFRESH USING` statement on top of the result. For syntax, see [INSERT](/sql-reference/sql/insert).

### Predict how the next refresh treats your changes

Snowflake doesn’t reconcile a custom incremental dynamic table with its
[`REFRESH USING`](/sql-reference/sql/create-dynamic-table#label-create-dt-refresh-using) statement, so a row that you
change keeps your change until a refresh changes it:

- A [`MERGE INTO SELF`](/user-guide/dynamic-tables/custom-incrementalization#label-dynamic-tables-custom-incremental-merge)
  statement changes your row only when a row from its `USING` subquery, such as a new row from
  [`CHANGES()`](/sql-reference/constructs/changes), matches it in the `ON` condition. If you deleted a row, only a
  `WHEN NOT MATCHED` branch can insert it again, when a new row with the same key arrives.
- An [`INSERT OVERWRITE INTO SELF ... DELETING WHERE`](/user-guide/dynamic-tables/custom-incrementalization#label-dynamic-tables-custom-incremental-insert-overwrite)
  statement removes every row that matches its predicate, including rows that you changed.
- An [`INSERT INTO SELF`](/user-guide/dynamic-tables/custom-incrementalization#label-dynamic-tables-custom-incremental-insert)
  statement only appends rows.

A `REFRESH USING` statement that reads from
[`SELF`](/user-guide/dynamic-tables/custom-incrementalization#label-dynamic-tables-custom-incremental-self) sees your
changes. If a refresh and your statement change the same row at the same time, one waits for the other, and the later
change applies on top of the earlier one.

### Restrictions on changes in a custom incremental dynamic table

The following restrictions apply:

- The dynamic table must be initialized. With
  [`INITIALIZE = ON_SCHEDULE`](/sql-reference/sql/create-dynamic-table#label-create-dt-initialize), statements fail with
  [error 002741](/user-guide/dynamic-tables/error-codes#error-002741) until the initial refresh completes.
- A custom incremental dynamic table can’t have a frozen region. Adding a
  [`FROZEN WHERE`](/user-guide/dynamic-tables/frozen-regions#label-dynamic-tables-frozen-where) clause fails with
  [error 002704](/user-guide/dynamic-tables/error-codes#error-002704).
- [Backfill](/sql-reference/sql/create-dynamic-table#label-create-dt-backfill-from) isn’t supported on dynamic Iceberg
  tables. For details, see
  [Limitations](/user-guide/dynamic-tables/create-iceberg#label-dynamic-tables-create-iceberg-limitations).

## Delete personal data for an erasure request

To honor a right-to-erasure request, such as a GDPR erasure request, delete the person’s rows from the base tables, and
delete them from the dynamic table when a refresh doesn’t remove them. How the rows leave the dynamic table depends on
where they are:

| Where the rows are | How to delete them |
| --- | --- |
| Active region of a SELECT-based dynamic table | Delete the rows from the base table. The next refresh removes the rows that the definition derived from them. |
| [Frozen region](#label-dynamic-tables-row-changes-frozen) | Refreshes skip the frozen region, so deleting the rows from the base table doesn’t remove them. Run a DELETE statement on the dynamic table with a filter that selects only rows in the frozen region; for the rules, see [Restrictions on changes in a frozen region](#label-dynamic-tables-row-changes-frozen-restrictions). Also delete the rows from the base table: if you later change or remove the frozen region, the [reinitialization](#label-dynamic-tables-row-changes-frozen-persist) brings back each row that the definition still produces. |
| [Custom incremental dynamic table](#label-dynamic-tables-row-changes-ci) | Run a DELETE statement on the dynamic table. A refresh removes rows that you deleted from the base table only if the `REFRESH USING` statement of the dynamic table applies deletes; for example, `CHANGES(INFORMATION => APPEND_ONLY)` ignores them. A later refresh can also insert a deleted row again; see [Predict how the next refresh treats your changes](#label-dynamic-tables-row-changes-ci-refresh). |

Expand

Show lessSee more

Test delete propagation on a small dataset before you rely on it for compliance. If you can’t confirm it for your
definition, use a dynamic table with `REFRESH_MODE = FULL` and no frozen region, which recomputes every row on each
refresh.

Deleted rows stay in [Time Travel](/user-guide/data-time-travel#label-time-travel-data-retention-period) for the
retention period of the table. In a permanent table, they then stay in [Fail-safe](/user-guide/data-failsafe), so
Snowflake removes the personal data from storage only after both periods end. The same applies to rows that you delete
from the base table, according to the base table’s own periods.

## Grant the privileges to change rows

Each statement requires the matching privileges on the dynamic table, or OWNERSHIP; see
[Dynamic table privileges](/user-guide/security-access-control-privileges#label-dynamic-table-privileges) and the example grant in
[Grant privileges to run user DML](/user-guide/dynamic-tables/privileges#label-dynamic-tables-privileges-dml). Refreshes run with the owner role, not
the role that changed the rows; see
[Understand the owner-role refresh model](/user-guide/dynamic-tables/privileges#label-dynamic-tables-privileges-owner-role-refresh). For error 003001, see
[Can’t change rows in a dynamic table](/user-guide/dynamic-tables/troubleshoot-permissions#label-dynamic-tables-troubleshoot-permissions-row-changes).

## Resolve errors when you change rows

For the errors that these statements return, see
[Row-change errors (fix the statement)](/user-guide/dynamic-tables/error-codes#label-dynamic-tables-error-codes-row-changes).

## What’s next

- To check which rows are in the frozen region, see
  [Verify a frozen region](/user-guide/dynamic-tables/frozen-regions#label-dynamic-tables-frozen-verify).
- To check refreshes after you change rows, see [Monitor dynamic tables](/user-guide/dynamic-tables/monitoring).
