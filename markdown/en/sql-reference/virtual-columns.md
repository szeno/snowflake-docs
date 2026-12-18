# Virtual Columns

A virtual column contains values that are calculated from an expression rather than supplied by INSERT or UPDATE statements. The expression can reference other columns in the same table or use deterministic system-defined functions.

Snowflake supports two kinds of virtual columns:

- **Virtual columns** (default): Snowflake computes the column’s values from the expression at query time. Values aren’t stored, so these columns have no storage cost.
- **Materialized virtual columns**: Snowflake stores the computed values in the table’s files when rows are written. Queries can read the stored values directly, which can improve pruning and reduce recomputation for expensive expressions. Materialized virtual columns use storage.

Virtual columns serve a similar purpose to a derived column in a [view](/sql-reference/sql/create-view), but live on the table itself, so a single table with virtual columns can replace a table-and-view pair when you only need to expose computed values. Queries can reference them directly without going through a separate object.

## Syntax

To define a virtual column, include an `AS` clause with an expression in a [CREATE TABLE](/sql-reference/sql/create-table) or [ALTER TABLE](/sql-reference/sql/alter-table) statement. Add the `MATERIALIZED` keyword to store the computed values:

Copy code

```
CREATE OR REPLACE TABLE <table> (
  <col_name> <col_type> [ GENERATED ALWAYS ] AS ( <expr> ) [ VIRTUAL | MATERIALIZED ]
)

ALTER TABLE <table> ADD [ COLUMN ] <col_name> <col_type>
  [ GENERATED ALWAYS ] AS ( <expr> ) [ VIRTUAL | MATERIALIZED ]
```

`AS ( expr )` indicates that the column is virtual and defines the expression used to compute its values. The optional `GENERATED ALWAYS` prefix is ANSI SQL syntax that Snowflake accepts for compatibility; it doesn’t change the column’s behavior.

- Omit `VIRTUAL` and `MATERIALIZED`, or specify `VIRTUAL`, to create a non-materialized virtual column. Snowflake computes values at query time and doesn’t store them.
- Specify `MATERIALIZED` to create a materialized virtual column. Snowflake stores the computed values when rows are written.

The column data type is required and must be compatible with the inferred type of the expression (see ).

## Materialized virtual columns

A materialized virtual column stores the result of its expression in each micro-partition when the row is written. When you query the column, Snowflake can read the stored value instead of recomputing the expression for every row. Files written before the column was added, or files where the expression couldn’t be stored for a row, fall back to evaluating the defining expression at query time.

### Problem solved and benefits

Teams often need a derived value, such as a field extracted from a JSON document, a normalized string, or a computed measure, that queries filter on repeatedly. Without materialization, each option has a cost:

- Computing the expression in every query (a non-materialized virtual column or an inline expression) re-evaluates it for every row that’s read. Filters on the expression often can’t skip files, so queries scan more data than they need to.
- Maintaining an ETL pipeline that writes the derived value to a regular column means you own the pipeline, and changing which values you extract means changing and re-running it.
- Precomputing the values in a [materialized view](/user-guide/views-materialized) means redefining and rebuilding the view from scratch whenever the set of values you need changes.

Materialized virtual columns compute the value once, when rows are written, and keep the definition on the table. To add a new derived value, run a single `ALTER TABLE ... ADD COLUMN` statement. Benefits include:

- **Pruning on derived values**: Snowflake stores statistics (such as minimum and maximum values) for the stored values, so filters on the column can skip files. This works even for expressions that normally can’t prune, such as `UPPER(col)` or `id * 2`.
- **Control over semi-structured data extraction**: you choose the exact paths to extract from `VARIANT` columns, for example `data:customer_id::NUMBER(10,0)`, instead of relying on Snowflake’s default selection of paths to optimize.
- **Less recomputation**: an expensive expression is evaluated once per written row instead of once per query.
- **Less I/O**: when a file stores the value, a query that needs only the derived value doesn’t have to read the base column from storage.
- **No pipeline to maintain**: Snowflake keeps the column populated on INSERT, UPDATE, MERGE, and COPY.
- **No table rewrite to add a column**: new data is populated immediately. See .

The trade-off is storage and write-time compute: stored values use storage, and Snowflake evaluates the expression whenever rows are written.

### When to use materialized virtual columns

Use a materialized virtual column when:

- Queries filter or join on the computed value often enough that reading a stored value is cheaper than recomputing the expression.
- You extract specific fields from large `VARIANT` (JSON) documents and want those fields to prune files, and the set of fields you need changes over time.
- The expression is expensive to evaluate and is read far more often than the data is written.
- The values you need exist only in newly loaded data, for example when you start capturing a new JSON field. Existing rows aren’t backfilled (see ).
- The expression is deterministic and safe to evaluate at write time.
- You accept the additional storage used by the stored values.

Use a non-materialized virtual column when you want a derived value with no storage cost and the expression is inexpensive to evaluate at query time, or when the table type doesn’t support materialized virtual columns (see ).

The following example stores a field extracted from a `VARIANT` column. A filter on `customer_id` can use the stored statistics to skip files:

Copy code

```
CREATE OR REPLACE TABLE orders (
  id          INT,
  data        VARIANT,
  customer_id NUMBER(10,0) AS (data:customer_id::NUMBER(10,0)) MATERIALIZED
);

-- Add a materialized virtual column to an existing table.
ALTER TABLE orders
  ADD COLUMN order_total NUMBER(12,2) AS (data:total::NUMBER(12,2)) MATERIALIZED;

SELECT id FROM orders WHERE customer_id = 42;
```

### Behavior at write time

When you INSERT, UPDATE, MERGE, COPY, or otherwise write rows to a table that has a materialized virtual column:

- Snowflake evaluates the expression for each written row and stores the result with the other column data.
- You don’t include the materialized virtual column in the insert column list. Snowflake computes it from the base columns, the same way as a non-materialized virtual column.
- If the expression fails for a row during a write (for example, division by zero or a cast that can’t convert the input), the write still succeeds. Snowflake omits the materialized virtual column from the affected file and evaluates the expression at query time for rows in that file. Other files that already store the column keep their stored values. Queries that read the column for those rows return the expression’s error.

When Snowflake rewrites files, such as for Automatic Clustering, UPDATE, MERGE, DELETE, and small-file garbage collection, it recomputes the expression for the rewritten rows instead of reusing the stored values. For expensive expressions, this uses additional compute.

### Behavior at query time

For files that store the materialized value, queries read the stored column. For files that don’t store it (files written before the column was added, or files where a write-time expression error omitted the column), Snowflake evaluates the defining expression against the base columns.

### Existing data

Snowflake doesn’t backfill materialized virtual columns. When you add one to a table that already contains data:

- Files written before you added the column don’t contain stored values. Snowflake evaluates the defining expression for those files when you query them, so results are correct.
- Files written after you added the column store the value.

Backfill isn’t performed because it requires rewriting the whole table, which can be expensive and isn’t needed when the values you care about exist only in new data. To store values for existing rows, rewrite the data, for example by using `CREATE TABLE ... AS SELECT`.

### Pruning

Snowflake can use expression properties (such as min and max statistics) on materialized virtual columns to prune files during query execution, including files written before the column was added. You can’t use a materialized virtual column in a [clustering key](/user-guide/tables-micro-partitions) (see ).

### Interaction with other features

- **Streams**: a stream on a table with materialized virtual columns returns them like any other non-virtual column.
- **Dynamic tables and materialized views**: you can use tables with materialized virtual columns as sources. Refreshes and rebuilds read the stored values, and fall back to evaluating the defining expression for files that don’t store the value or when a policy applies. You can’t define a materialized virtual column in the column list of a [CREATE DYNAMIC TABLE](/sql-reference/sql/create-dynamic-table) statement.
- **Masking, projection, and privacy policies**: if a base column that the expression references has a masking or projection policy, or if a privacy policy applies, Snowflake doesn’t use the stored value. It evaluates the expression at query time so that the policy applies to the input. You can’t set a masking or projection policy on a materialized virtual column, and you can’t use a materialized virtual column as a policy argument, such as a conditional masking or row access policy argument, an aggregation or privacy policy entity key, or a join policy allowed key.
- **Query rewriting**: Snowflake doesn’t automatically rewrite a query that contains an expression identical to a materialized virtual column’s definition. Reference the column by name to benefit from the stored values.

## Usage notes

### Allowed expressions

Virtual column expressions support literals, operators, and deterministic system-defined functions. A function is deterministic if it always returns the same result when given the same input. For example:

Valid:
:   `col1 * 2`

Valid:
:   `SUBSTR(col1, 1, 4)`

    ([SUBSTR](/sql-reference/functions/substr) is a deterministic function)

Non-materialized virtual columns can also reference other non-materialized virtual columns in the same table, provided those virtual columns are defined earlier in the table definition:

Valid:
:   `CREATE OR REPLACE TABLE t (c NUMBER, c1 NUMBER AS (c + 1), c2 NUMBER AS (c1 + 1));`

    (virtual columns are defined in the correct order)

Invalid:
:   `CREATE OR REPLACE TABLE t (c NUMBER, c1 NUMBER AS (c2 + 1), c2 NUMBER AS (c + 1));`

    (`c1` references `c2`, which hasn’t been defined yet)

Materialized virtual columns can reference only base (non-virtual) columns. A materialized virtual column can’t reference another virtual column, whether that column is materialized or not. A non-materialized virtual column also can’t reference a materialized virtual column:

Copy code

```
-- Valid: materialized virtual column references a base column
CREATE OR REPLACE TABLE t (
  val INT,
  doubled INT AS (val * 2) MATERIALIZED
);

-- Invalid: materialized virtual column references another virtual column
CREATE OR REPLACE TABLE t (
  val INT,
  doubled INT AS (val * 2) MATERIALIZED,
  quadrupled INT AS (doubled * 2) MATERIALIZED
);

-- Invalid: non-materialized virtual column references a materialized virtual column
CREATE OR REPLACE TABLE t (
  val INT,
  doubled INT AS (val * 2) MATERIALIZED,
  tripled INT AS (doubled + val)
);
```

### Prohibited expressions

The following expression types aren’t allowed in virtual column definitions:

- **Non-deterministic functions**: functions whose output can differ across calls with the same input, such as [RANDOM](/sql-reference/functions/random), [CURRENT\_TIMESTAMP](/sql-reference/functions/current_timestamp), [CURRENT\_DATE](/sql-reference/functions/current_date), and [UUID\_STRING](/sql-reference/functions/uuid_string).
- **Aggregate functions**: functions such as `SUM`, `AVG`, and `COUNT`. Virtual columns are evaluated per row and don’t support aggregation.
- **Window functions**: functions that use an `OVER` clause.
- **Subqueries**: nested `SELECT` statements.
- **User-defined functions (UDFs)**: including SQL, JavaScript, and external UDFs.
- **Bind variables**: positional (`?`), numeric (`:1`), or named (`:value`) bind parameters.
- **Session variables**: variables set with `SET`.
- **Positional column references**: references using `$1`, `$2`, and so on.

  Note

  The `$1` pseudo-column (`VALUE`) is permitted in external table virtual columns.
- **Default values**: a virtual column can’t be assigned a `DEFAULT` value. A materialized virtual column can reference a base column whose default is a sequence `NEXTVAL` or `AUTOINCREMENT`, because Snowflake evaluates the default once at INSERT and stores the result.

For materialized virtual columns, Snowflake also rejects expressions whose result can depend on session settings (for example, timezone or week-start parameters), unless you write the expression so the session setting isn’t needed. For example, prefer a timezone conversion with an explicit zone over a cast that reads the current session timezone.

For the SQL compilation errors returned when a prohibited expression is used, see [Error reference](#error-reference).

#### Additional restrictions for materialized virtual columns

Materialized virtual column expressions can use deterministic, session-independent built-in SQL functions. In addition to the prohibited expressions above, materialized virtual column expressions can’t use:

- `SYSTEM$` functions.
- AI SQL functions.
- `CAST( ... AS VECTOR)`.
- `REGEXP` functions with a pattern or parameters that aren’t constant.
- Results of the `GEOGRAPHY`, `GEOMETRY`, or `FILE` data types.
- A definition that is only `NULL`.
- Expressions that depend on session settings, such as `TO_DATE` or `TO_TIMESTAMP_NTZ` without an explicit literal format (or with a two-digit year format), `TIMESTAMP_LTZ` values, the two-argument form of `CONVERT_TIMEZONE` on `TIMESTAMP_NTZ` or `TIMESTAMP_LTZ` values, and week-based `EXTRACT` parts.

Converting a `VARIANT` value to a string depends on session settings, so these forms are rejected: `v:path::VARCHAR`, `TO_VARCHAR(v:path)`, `TO_JSON`, and `OBJECT` or `ARRAY` values cast to `VARCHAR`. To extract a string from a `VARIANT` value, use [AS\_VARCHAR](/sql-reference/functions/as_char-varchar). Typed numeric casts, such as `data:customer_id::NUMBER(10,0)`, work as shown in the earlier example:

Copy code

```
CREATE OR REPLACE TABLE customers (
  id   INT,
  data VARIANT,
  name VARCHAR AS (AS_VARCHAR(data:name)) MATERIALIZED
);
```

### Data type requirements

The data type declared for a virtual column must be compatible with the inferred type of the expression. Snowflake enforces the following rules:

- **Numeric types**: the declared scale must exactly match the expression scale. The declared precision must be greater than or equal to the expression precision.
- **String types**: the declared length must be greater than or equal to the inferred length. Collation must match exactly.
- **Timestamp and time types**: the declared fractional seconds precision must exactly match the expression precision.

For materialized virtual columns, the declared type must match the inferred expression type exactly for precision, scale, and length. Snowflake also blocks [ALTER TABLE … MODIFY COLUMN](/sql-reference/sql/alter-table) changes to a base column when the change would alter the result type of a dependent materialized virtual column.

Note

For virtual columns on external tables, Snowflake checks only that the declared base type matches the inferred expression type. Precision, scale and length aren’t enforced. External tables don’t support materialized virtual columns.

Additionally, [ALTER TABLE … MODIFY COLUMN](/sql-reference/sql/alter-table) on a base column is blocked if the change would make the base column’s type incompatible with any dependent virtual column. For a non-materialized virtual column, the declared type of `j` must use the inferred scale and at least the inferred precision of `i * 2` (`NUMBER(11,2)`):

Copy code

```
CREATE OR REPLACE TABLE t (i NUMBER(10,2), j NUMBER(11,2) AS (i * 2));

ALTER TABLE t MODIFY COLUMN i NUMBER(10,4);
```

For a materialized virtual column, Snowflake also blocks changing the base column when that change would alter the materialized column’s stored type, and it blocks changing the materialized column’s own declared type:

Copy code

```
CREATE OR REPLACE TABLE t (
  v VARCHAR(30),
  u VARCHAR(90) AS (UPPER(v)) MATERIALIZED
);

ALTER TABLE t MODIFY COLUMN v VARCHAR(60);
```

For the SQL compilation errors returned for type mismatches, see [Error reference](#error-reference).

### Constraints

`NOT NULL` and `CHECK` constraints can’t be set on non-materialized virtual columns. This applies to inline column definitions (`CREATE TABLE`, `ALTER TABLE ADD COLUMN`) and post-creation modifications (`ALTER TABLE MODIFY`, `ALTER TABLE ADD CONSTRAINT`). Virtual columns, whether or not they’re materialized, also can’t be assigned a `DEFAULT` value. A materialized virtual column can still reference a base column whose default is a sequence `NEXTVAL` or `AUTOINCREMENT` (see [Prohibited expressions](#prohibited-expressions)).

Note

`NOT NULL` is permitted on external table virtual columns.

Attempting to set either constraint returns an error:

Copy code

```
CREATE OR REPLACE TABLE t (i INT, j INT AS (i * 2) NOT NULL);
```

Copy code

```
CREATE OR REPLACE TABLE t (i INT, j INT AS (i * 2) CHECK (j > 0));
```

For the SQL compilation errors returned, see [Error reference](#error-reference).

Materialized virtual columns have different rules for constraints:

- You can declare `NOT NULL` on a materialized virtual column only when it matches the nullability that Snowflake infers from the expression. `ALTER TABLE ... DROP NOT NULL` is rejected if the expression can’t return `NULL`.
- `PRIMARY KEY`, `UNIQUE`, `DEFAULT`, `AUTOINCREMENT` or `IDENTITY`, and `CHECK` constraints are rejected.

### Column dependencies and DROP COLUMN

[ALTER TABLE … DROP COLUMN](/sql-reference/sql/alter-table) is blocked if any virtual column in the table depends on the column being dropped. This includes:

- Dropping a base column that a virtual column references.
- Dropping a virtual column that another virtual column references.

Chained dependencies are fully protected. For example, if virtual column `b` depends on virtual column `a`, dropping either `a` or any base column that `a` references is blocked.

To drop a column together with the virtual columns that depend on it, either drop all of them in the same ALTER TABLE statement, or specify `CASCADE` (`ALTER TABLE <table> DROP COLUMN <col_name> CASCADE`).

This behavior also applies to external tables.

Attempting to drop a column that a virtual column depends on returns an error:

Copy code

```
CREATE OR REPLACE TABLE t (i INT, j INT AS (i * 2));

ALTER TABLE t DROP COLUMN i;
```

For the SQL compilation error returned, see [Error reference](#error-reference).

### Additional limitations

- Virtual columns, whether or not they’re materialized, can’t be used in a [clustering key](/user-guide/tables-micro-partitions). CREATE TABLE and ALTER TABLE reject a `CLUSTER BY` clause that references a materialized virtual column directly or inside an expression.
- Materialized virtual columns aren’t supported on external tables.
- Materialized virtual columns aren’t supported on Iceberg tables.
- Materialized virtual columns aren’t supported on hybrid tables or on auto-refresh interactive tables. Snowflake rejects the DDL statement. Non-materialized virtual columns remain available on hybrid tables.
- Materialized virtual column expressions can’t reference metadata columns (such as `METADATA$FILENAME` or `METADATA$ROW_NUMBER`) or view columns.
- Materialized virtual column expressions are restricted to deterministic, session-independent functions. See .
- Snowflake doesn’t backfill stored values for existing rows. See .
- Dropping a column that a materialized virtual column depends on is blocked unless you specify `CASCADE` or drop the columns together (see ).
- Virtual columns aren’t supported in all table types. For more information, see the documentation for the specific table type.

### Known issues

The following known issues apply to virtual columns, whether or not they’re materialized:

- **Interactive tables**: compaction of an interactive table that has any virtual column fails.
- **COPY INTO with ENFORCE\_LENGTH or TRUNCATECOLUMNS**: when virtual columns appear before regular columns in a table (for example, after schema evolution with Snowpipe), [COPY INTO <table>](/sql-reference/sql/copy-into-table) can validate values against the wrong column. This can cause false length errors or silent truncation. A fix is available but isn’t enabled by default yet.
- **Dynamic table reinitialization**: adding or replacing a virtual column on a base table doesn’t currently trigger automatic reinitialization of dependent dynamic tables.

**Outer joins:** When a non-materialized virtual column expression turns a `NULL` value into a non-`NULL` value, and you use that virtual column in an outer join, unmatched rows on the preserved side of the join can return a non-`NULL` value for the virtual column instead of `NULL`. This known issue occurs when the expression substitutes a default for `NULL` inputs, such as with [COALESCE](/sql-reference/functions/coalesce).

For example, if a virtual column is defined as `COALESCE(<column>, 'none')`, selecting it after a `LEFT JOIN` can return `'none'` on preserved rows that have no match on the other table, even though other columns from the unmatched table are `NULL`.

As a workaround, remove the `COALESCE` (or similar) logic from the virtual column definition and apply it where needed (in the column list or `SELECT` statement, or in a `WHERE` predicate, for example).

Copy code

```
-- t1: virtual column replaces NULL color with the string 'none'.
CREATE OR REPLACE TEMPORARY TABLE t1 (
  id            INT,
  color         STRING,
  color_dark    STRING AS (COALESCE('dark ' || color, 'none'))
);
INSERT INTO t1 (id, color) VALUES (0, null), (1, 'red'), (2, 'blue'), (3, 'green');

-- t2: preserved side of the join. Rows 1 and 3 match t1; row 5 has no match in t1.
CREATE OR REPLACE TEMPORARY TABLE t2 (
  id INT
);
INSERT INTO t2 (id) VALUES (1), (3), (5);

-- Row 5 can incorrectly return 'none' for color_dark instead of using the SELECT default.
SELECT t2.id, t1.color, COALESCE(t1.color_dark, 'dark none')
FROM t2
LEFT JOIN t1 ON t1.id = t2.id;

-- Workaround: virtual column only concatenates; NULL color stays NULL on t1.
CREATE OR REPLACE TEMPORARY TABLE t1 (
  id            INT,
  color         STRING,
  color_dark    STRING AS ('dark ' || color)
);
INSERT INTO t1 (id, color) VALUES (0, null), (1, 'red'), (2, 'blue'), (3, 'green');

-- Row 5: color_dark is NULL after the join, so COALESCE applies the 'dark none' default in SELECT.
SELECT t2.id, t1.color, COALESCE(t1.color_dark, 'dark none')
FROM t2
LEFT JOIN t1 ON t1.id = t2.id;
```

### Error reference

The following table lists the SQL compilation errors that can be returned for operations on virtual columns:

| Error code | Cause | Example | Error message |
| --- | --- | --- | --- |
| 001482 | Declared virtual column type is incompatible with the inferred expression type | `CREATE OR REPLACE TABLE t (i NUMBER(10,2), j NUMBER(5,0) AS (i));` | `Data type of virtual column does not match the data type of its expression for column 'J'. Expected data type 'NUMBER(5,0)', found 'NUMBER(10,2)'.` |
| 011201 | Non-deterministic, aggregate, or window function in a virtual column expression | `CREATE OR REPLACE TABLE t (i INT, j INT AS (RANDOM()));` | `Invalid usage of non-deterministic RANDOM function in J virtual column definition.` |
| 011202 | Subquery in a virtual column expression | `CREATE OR REPLACE TABLE t (i INT, j INT AS ((SELECT 1)));` | `Invalid usage of subquery in J virtual column definition.` |
| 011203 | Bind variable in a virtual column expression | `CREATE OR REPLACE TABLE t (i INT, j INT AS (?));` | `Invalid usage of bind variable in J virtual column definition.` |
| 011204 | Session variable in a virtual column expression | `CREATE OR REPLACE TABLE t (i INT, j INT AS ($myvar));` | `Invalid usage of session variable in J virtual column definition.` |
| 011205 | Positional column reference in a virtual column expression | `CREATE OR REPLACE TABLE t (i INT, j INT AS ($1));` | `Invalid usage of column positional reference in J virtual column definition.` |
| 011206 | ALTER TABLE MODIFY COLUMN on a base column would make it incompatible with a dependent virtual column | `ALTER TABLE t MODIFY COLUMN i NUMBER(10,4);` (when `j` depends on `i`) | `Cannot change column I datatype. The dependent J virtual column has datatype NUMBER(11,2), which is incompatible with the new expression datatype NUMBER(10,4).` |
| 011207 | NOT NULL or CHECK constraint set on a virtual column | `CREATE OR REPLACE TABLE t (i INT, j INT AS (i * 2) NOT NULL);` | `Cannot set NOT NULL constraint on virtual column J.` |
| 011208 | DROP COLUMN on a column that a virtual column depends on | `ALTER TABLE t DROP COLUMN i;` (when `j` depends on `i`) | `Cannot drop column 'I' because virtual column J depends on it.` |

Expand

Show lessSee more

For materialized virtual columns, a base-column type change that would alter the stored column’s type returns a message of this form:

`Cannot alter column 'V': materialized virtual column 'U' would change from VARCHAR(90) to VARCHAR(180); the type of a materialized virtual column cannot change.`

Altering the materialized virtual column’s own declared type fails with:

`Cannot alter type of materialized virtual column`.

## Identifying virtual columns

In the output of the [DESC TABLE](/sql-reference/sql/desc-table) command, the `KIND` column identifies whether a column is a standard column, a non-materialized virtual column (`VIRTUAL`), or a materialized virtual column (`VIRTUAL_MATERIALIZED`). The `EXPRESSION` column shows the virtual column definition:

Copy code

```
CREATE OR REPLACE TABLE x (
  i INT,
  j INT AS (i * i),
  k INT AS (i * 2) MATERIALIZED
);

DESC TABLE x;

+------+--------------+----------------------+-------+---------+-------------+------------+-------+------------+---------+
| name | type         | kind                 | null? | default | primary key | unique key | check | expression | comment |
|------+--------------+----------------------+-------+---------+-------------+------------+-------+------------+---------|
| I    | NUMBER(38,0) | COLUMN               | Y     | NULL    | N           | N          | NULL  | NULL       | NULL    |
| J    | NUMBER(38,0) | VIRTUAL              | Y     | NULL    | N           | N          | NULL  | I * I      | NULL    |
| K    | NUMBER(38,0) | VIRTUAL_MATERIALIZED | Y     | NULL    | N           | N          | NULL  | I * 2      | NULL    |
+------+--------------+----------------------+-------+---------+-------------+------------+-------+------------+---------+
```

You can also use the [SHOW COLUMNS](/sql-reference/sql/show-columns) command to retrieve column metadata for a table. The `kind` column shows `VIRTUAL_COLUMN` for non-materialized virtual columns and `VIRTUAL_COLUMN_MATERIALIZED` for materialized virtual columns. The `expression` column shows the virtual column definition:

Copy code

```
CREATE OR REPLACE TABLE x (
  i INT,
  j INT AS (i * i),
  k INT AS (i * 2) MATERIALIZED
);

SHOW COLUMNS IN TABLE x;

+------------+-------------+-------------+-----------------------------------------------+-----------------+-------+---------+-----------------------------+------------+---------+
| table_name | schema_name | column_name | data_type                                     | database_name   | null? | default | kind                        | expression | comment |
|------------+-------------+-------------+-----------------------------------------------+-----------------+-------+---------+-----------------------------+------------+---------|
| X          | PUBLIC      | I           | {"type":"FIXED","precision":38,"scale":0,...} | <your_database> | true  |         | COLUMN                      |            |         |
| X          | PUBLIC      | J           | {"type":"FIXED","precision":38,"scale":0,...} | <your_database> | true  |         | VIRTUAL_COLUMN              | I * I      |         |
| X          | PUBLIC      | K           | {"type":"FIXED","precision":38,"scale":0,...} | <your_database> | true  |         | VIRTUAL_COLUMN_MATERIALIZED | I * 2      |         |
+------------+-------------+-------------+-----------------------------------------------+-----------------+-------+---------+-----------------------------+------------+---------+
```

You can also query the [INFORMATION\_SCHEMA.COLUMNS](/sql-reference/info-schema/columns) view, which lets you filter for virtual columns by using the `KIND` column:

Copy code

```
SELECT TABLE_NAME, TABLE_SCHEMA, COLUMN_NAME, DATA_TYPE, EXPRESSION, KIND
  FROM INFORMATION_SCHEMA.COLUMNS
  WHERE TABLE_NAME = 'X'
    AND KIND IN ('VIRTUAL_COLUMN', 'VIRTUAL_COLUMN_MATERIALIZED');

+------------+--------------+-------------+-----------+------------+-----------------------------+
| TABLE_NAME | TABLE_SCHEMA | COLUMN_NAME | DATA_TYPE | EXPRESSION | KIND                        |
|------------+--------------+-------------+-----------+------------+-----------------------------|
| X          | PUBLIC       | J           | NUMBER    | I * I      | VIRTUAL_COLUMN              |
| X          | PUBLIC       | K           | NUMBER    | I * 2      | VIRTUAL_COLUMN_MATERIALIZED |
+------------+--------------+-------------+-----------+------------+-----------------------------+
```

## Examples

The following example creates a table with a virtual column `j` that squares the values in column `i`:

Copy code

```
CREATE OR REPLACE TABLE x (i INT, j INT AS (i * i));

INSERT INTO x VALUES (2);

SELECT * FROM x;

+---+---+
| I | J |
|---+---|
| 2 | 4 |
+---+---+
```

The following example creates a materialized virtual column that stores the product of two base columns:

Copy code

```
CREATE OR REPLACE TABLE product_metrics (
  product_id INT,
  quantity   INT,
  unit_price NUMBER(10,2),
  line_total NUMBER(38,2) AS (quantity * unit_price) MATERIALIZED
);

INSERT INTO product_metrics (product_id, quantity, unit_price)
VALUES (1, 3, 12.50), (2, 10, 4.00);

SELECT product_id, quantity, unit_price, line_total
  FROM product_metrics
  ORDER BY product_id;

+------------+----------+------------+------------+
| PRODUCT_ID | QUANTITY | UNIT_PRICE | LINE_TOTAL |
|------------+----------+------------+------------|
|          1 |        3 |      12.50 |      37.50 |
|          2 |       10 |       4.00 |      40.00 |
+------------+----------+------------+------------+
```

The following example creates a table with a virtual column `tax` defined inline in a CTAS statement. Because virtual columns are excluded from the column count, the SELECT clause only needs to provide values for the non-virtual columns (`vendor_name`, `vendor_city`, and `cost`):

Copy code

```
-- Create base tables
CREATE OR REPLACE TABLE vendors (
  id    INT,
  name  VARCHAR(255) DEFAULT NULL,
  phone VARCHAR(100) DEFAULT NULL,
  city  VARCHAR(255),
  zip   VARCHAR(10)  DEFAULT NULL
);

INSERT INTO vendors (id, name, phone, city, zip)
VALUES
  (1, 'Acme Corporation',    '1-619-437-8889', 'San Diego',     '22434'),
  (2, 'Soylent Corporation', '1-650-249-5198', 'San Francisco', '94115'),
  (3, 'Initech',             '1-323-859-3954', 'Los Angeles',   '90001');

CREATE OR REPLACE TABLE sales (
  vendor_id  INT,
  order_date DATE,
  cost       NUMBER
);

INSERT INTO sales (vendor_id, order_date, cost)
VALUES
  (3, CURRENT_DATE(),  45.50),
  (2, CURRENT_DATE() - INTERVAL '1 day', 132.00),
  (1, CURRENT_DATE() - INTERVAL '2 days', 115.75),
  (3, CURRENT_DATE(), 205.00);

-- Create table using CTAS
CREATE OR REPLACE TABLE today_sales (
  vendor_name VARCHAR(255),
  vendor_city VARCHAR(255),
  cost        NUMBER(16,3),
  tax         NUMBER(16,3) AS ((cost * 0.075)::NUMBER(16,3))
)
AS SELECT a.name, a.city, b.cost
   FROM vendors a LEFT JOIN sales b ON a.id = b.vendor_id
   WHERE order_date = CURRENT_DATE();

SELECT * FROM today_sales;

+--------------------+---------------+----------+--------+
| VENDOR_NAME        | VENDOR_CITY   |     COST |    TAX |
|--------------------+---------------+----------+--------|
| Initech            | Los Angeles   |   46.000 |  3.450 |
+--------------------+---------------+----------+--------+
| Initech            | Los Angeles   |  205.000 | 15.375 |
+--------------------+---------------+----------+--------+
```
