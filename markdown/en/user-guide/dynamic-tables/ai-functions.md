# Use AI functions in dynamic tables

AI function calls may cost significantly more than most SQL operations. For more information, see
[Cost considerations for Cortex AI Functions](/user-guide/snowflake-cortex/aisql-cost). When a dynamic table calls
[AI functions](/user-guide/snowflake-cortex/aisql), use `REFRESH_MODE = CUSTOM_INCREMENTAL` and one of the
patterns on this page, so that Snowflake calls the function only for new rows and for rows whose AI input
changed. Avoid calling AI functions in the definition of a SELECT-based dynamic table.

## Choose a pattern

Both patterns use a [custom incremental dynamic table](/user-guide/dynamic-tables/custom-incrementalization)
that calls the AI function and stores the result. Choose the pattern that matches how rows in the
base table change:

| Rows in the base table | Pattern | Example |
| --- | --- | --- |
| Are only added, never updated, deleted, or rewritten | `INSERT INTO SELF` with `CHANGES(INFORMATION => APPEND_ONLY)` | [Example: insert-only](#label-dynamic-tables-ai-functions-insert-only) |
| Can be inserted, updated, or deleted, and have a stable unique key | `MERGE INTO SELF` that compares each change with the stored row | [Example: update and delete rows with a stable key](#label-dynamic-tables-ai-functions-merge) |

Expand

Show lessSee more

## Create the base table

The examples on this page use the following base table of support tickets:

Copy code

```
CREATE OR REPLACE TABLE raw_tickets (
  ticket_id INT,
  ticket_text STRING,
  status STRING,
  created_at TIMESTAMP_NTZ
) CHANGE_TRACKING = TRUE;
```

## Example: insert-only

If rows are only added to the base table, use `INSERT INTO SELF` with `CHANGES(INFORMATION => APPEND_ONLY)`.
Snowflake calls the AI function once for each new row and never revisits existing rows.

Copy code

```
CREATE OR ALTER DYNAMIC TABLE dt_ticket_categories_ai (
  ticket_id INT,
  ticket_text STRING,
  raw_category VARIANT,
  ai_fn STRING,
  ai_at TIMESTAMP_LTZ
)
  TARGET_LAG = '1 hour'
  WAREHOUSE = transform_wh
  REFRESH_MODE = CUSTOM_INCREMENTAL
  REFRESH USING (
    INSERT INTO SELF
    SELECT
      ticket_id,
      ticket_text,
      AI_CLASSIFY(COALESCE(ticket_text, ''), ['billing', 'technical', 'account', 'other']),
      'classify:v1',
      CURRENT_TIMESTAMP()
    FROM raw_tickets CHANGES(INFORMATION => APPEND_ONLY)
    ORDER BY ticket_id
  );
```

The `ai_fn` column labels the version of the AI function call that produced each row, and `ai_at` records when
the call ran. Because `APPEND_ONLY` returns inserts only, updates and deletes in `raw_tickets` are ignored.

If the base table is rewritten, for example with `INSERT OVERWRITE`, every row comes back as an insert, even when
its values didn’t change. This pattern then calls the AI function again for each row and stores a second copy of
each row. If the base table can be rewritten, use the [Example: update and delete rows with a stable key](#label-dynamic-tables-ai-functions-merge) pattern.

## Example: update and delete rows with a stable key

If rows in the base table can be updated or deleted, use `MERGE INTO SELF`. The following definition calls
the AI function only when a ticket is new or when `ticket_text` changes. When only `status` changes, Snowflake
updates the stored row without calling the function.

Copy code

```
CREATE OR ALTER DYNAMIC TABLE dt_tickets_ai (
  ticket_id INT,
  ticket_text STRING,
  status STRING,
  raw_category VARIANT,
  ai_fn STRING,
  ai_at TIMESTAMP_LTZ
)
  TARGET_LAG = '1 hour'
  WAREHOUSE = transform_wh
  REFRESH_MODE = CUSTOM_INCREMENTAL
  REFRESH USING (
    MERGE INTO SELF AS t
    USING (
      -- 1. Source and consolidation: one change row for each ticket_id. The INSERT row wins over the DELETE row.
      WITH changes AS (
        SELECT ticket_id, ticket_text, status, METADATA$ACTION AS action
        FROM raw_tickets CHANGES(INFORMATION => DEFAULT)
        QUALIFY ROW_NUMBER() OVER (PARTITION BY ticket_id ORDER BY IFF(METADATA$ACTION = 'INSERT', 0, 1)) = 1
      )
      -- 2. The AI call is made here, only for new keys and for changed AI inputs.
      SELECT c.ticket_id, c.ticket_text, c.status, c.action,
        c.action = 'INSERT'
          AND (cur.ticket_id IS NULL OR NOT EQUAL_NULL(cur.ticket_text, c.ticket_text)) AS needs_ai,
        IFF(needs_ai,
          AI_CLASSIFY(COALESCE(c.ticket_text, ''), ['billing', 'technical', 'account', 'other']), NULL) AS raw_category
      FROM changes AS c
      LEFT JOIN SELF AS cur ON cur.ticket_id = c.ticket_id
      WHERE c.action = 'DELETE'
        OR cur.ticket_id IS NULL
        OR NOT EQUAL_NULL(cur.ticket_text, c.ticket_text)
        OR NOT EQUAL_NULL(cur.status, c.status)
      ORDER BY c.ticket_id
    ) AS s
    ON t.ticket_id = s.ticket_id
    -- 3a. The key was deleted.
    WHEN MATCHED AND s.action = 'DELETE' THEN DELETE
    -- 3b. The key is new.
    WHEN NOT MATCHED AND s.action = 'INSERT' THEN INSERT
      (ticket_id, ticket_text, status, raw_category, ai_fn, ai_at)
      VALUES (s.ticket_id, s.ticket_text, s.status, s.raw_category, 'classify:v1', CURRENT_TIMESTAMP())
    -- 3c. The AI input changed: update every column, with the new AI result.
    WHEN MATCHED AND s.needs_ai THEN UPDATE SET
      ticket_text = s.ticket_text,
      status = s.status,
      raw_category = s.raw_category,
      ai_fn = 'classify:v1',
      ai_at = CURRENT_TIMESTAMP()
    -- 3d. Only a non-AI column changed: update it in place.
    WHEN MATCHED AND s.action = 'INSERT' THEN UPDATE SET
      status = s.status
  );
```

Create a SELECT-based dynamic table downstream to extract typed columns from the raw result. Changing this
definition later doesn’t call the AI function again.

Copy code

```
CREATE OR ALTER DYNAMIC TABLE dt_tickets
  TARGET_LAG = '1 hour'
  WAREHOUSE = transform_wh
  REFRESH_MODE = INCREMENTAL
  AS
    SELECT
      ticket_id,
      ticket_text,
      status,
      raw_category:labels[0]::STRING AS category
    FROM dt_tickets_ai;
```

## Parts of the MERGE definition

The numbers in the following list match the comments in the definition of `dt_tickets_ai`.

1. Source and consolidation. `CHANGES(INFORMATION => DEFAULT)` returns each change as an `INSERT` or `DELETE` row.
   An update appears as a `DELETE` and `INSERT` pair, and so does a base table that’s rewritten with identical data.
   The `QUALIFY` clause keeps one row for each key, the `INSERT` row when there is one. The `ORDER BY` clause
   lays out the table by key, which keeps later refreshes small.
2. AI function call. The `LEFT JOIN SELF` compares each change with the stored row, and the `WHERE` clause drops a
   key whose values match the stored row. The `needs_ai` flag is set for a key that isn’t stored yet and for a key
   whose `ticket_text` differs from the stored value. The `raw_category` column calls the AI function only when
   `needs_ai` is set. For every other row the `IFF` returns `NULL` and the function isn’t called. The MERGE clauses
   only write this column. They don’t call the function themselves.
3. Match and clauses. `ON` matches each row to the stored row with the same key. Snowflake evaluates the `WHEN`
   clauses in order and runs the first one that matches. The following table describes each clause:

| Clause | Runs when | Calls the AI function |
| --- | --- | --- |
| 3a | The key was deleted from the base table. | No |
| 3b | The key is new. | Yes, in step 2 |
| 3c | The key was updated and an AI input column changed. | Yes, in step 2 |
| 3d | The key was updated, the AI input is unchanged, and another column changed. | No |

Expand

Show lessSee more

If the base table is rewritten with identical data, or an update leaves every column unchanged, no clause
matches and the refresh doesn’t write any rows.

Don’t put an AI function call in a `WHEN` clause. Snowflake computes the expressions of a clause for each matched
row, even when the clause’s condition is false. A call written there runs for deletes and for non-AI updates, and
its result is discarded.

## Pipeline structure

The examples on this page use two kinds of dynamic tables:

- A custom incremental dynamic table calls the AI function. It’s the only dynamic table in the pipeline that
  calls AI functions. It stores the raw result in a `VARIANT` column, along with the other columns that
  downstream tables need.
- A SELECT-based dynamic table reads the custom incremental dynamic table and extracts the typed columns
  from the raw result. Joins, filters, and aggregations also belong in SELECT-based dynamic tables.

## Guidelines

- Store the raw result as `VARIANT` and extract typed columns in a downstream SELECT-based dynamic table.
  You can’t change the type of a column in a custom incremental dynamic table later.
- Use `CREATE OR ALTER` to change the definition. `CREATE OR REPLACE` discards the stored results, and the
  next refresh calls the AI function for every row.
- To change the model or prompt, update the function call with `CREATE OR ALTER` and change the `ai_fn` label.
  Existing rows keep their results. Only new rows and rows with a changed AI input use the new call.
- Don’t replace the base table with `CREATE OR REPLACE TABLE`. Its rows arrive as new inserts, so the AI function
  is called for every row.
- Make sure change tracking is enabled on the base table, and that its data retention period is longer than the
  longest gap between refreshes. For more information, see
  [Usage notes](/user-guide/dynamic-tables/custom-incrementalization#label-dynamic-tables-custom-incremental-usage-notes).
- To clean up stored AI results that you no longer need, use a storage lifecycle policy. For more information,
  see [Use storage lifecycle policies with dynamic tables](/user-guide/dynamic-tables/storage-lifecycle-policies).

For the `MERGE INTO SELF` pattern, also follow these guidelines:

- Use a key that’s unique across all rows that feed the table and that doesn’t change when a row is
  rewritten, such as an ID column. If two rows have the same key, the stored row is overwritten and the AI function
  is called again.
- Compare only the columns that you pass to the AI function to set the `needs_ai` flag, which decides whether
  the function is called. Compare every other column in the `WHERE` clause, so that unchanged rows are dropped,
  and write it in the non-AI clause (3d). Set every column in the `INSERT` clause (3b) and in the
  AI-input `UPDATE` clause (3c).
- Use `EQUAL_NULL` to compare values. A comparison with `<>` returns `NULL` when either value is `NULL`, so
  a change to or from `NULL` is missed.
- Write the AI function call only once, in the `USING` select (the `raw_category` column in the example). Don’t
  write it in a `WHEN` clause. Use `COALESCE` on prompt arguments that can be `NULL`.

## Verify AI function calls

Rows that the AI function processed in a refresh have a recent `ai_at` value. To see how many rows each
version of the call produced, and when the function last ran, query the custom incremental dynamic table:

Copy code

```
SELECT ai_fn, COUNT(*) AS row_count, MAX(ai_at) AS latest_ai_call
  FROM dt_tickets_ai
  GROUP BY ai_fn;
```

To see how many rows each refresh inserted and deleted, query the
[DYNAMIC\_TABLE\_REFRESH\_HISTORY](/sql-reference/functions/dynamic_table_refresh_history) function.

## Limitations

Custom incremental dynamic tables have the limitations described in
[Limitations](/user-guide/dynamic-tables/custom-incrementalization#label-dynamic-tables-custom-incremental-limitations).
For example, you can’t use dbt to manage them.

## What’s next

- [Custom incrementalization](/user-guide/dynamic-tables/custom-incrementalization): Syntax and behavior of `REFRESH USING`.
- [Decision guide for dynamic tables](/user-guide/dynamic-tables/decision-guide): Choose between dynamic tables, streams and tasks, and
  materialized views.
- [Understanding costs for dynamic tables](/user-guide/dynamic-tables/cost): Estimate and control the cost of dynamic tables.
