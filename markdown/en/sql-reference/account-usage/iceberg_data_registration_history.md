Schema:
:   [ACCOUNT\_USAGE](/sql-reference/account-usage#label-account-usage-views)

# ICEBERG\_DATA\_REGISTRATION\_HISTORY view

Use this Account Usage view to query the data registration history for Parquet Direct tables in your account. Each row
represents one committed table creation, manual refresh, or auto-refresh, including the bytes and rows that the operation
registered or unregistered, and the data registration credits billed for it.

Note

Billing for data registration began on December 2, 2026. For more information, see
[Billing](/user-guide/tables-iceberg-parquet-direct#label-tables-iceberg-parquet-direct-billing).

## Columns

| Column name | Data type | Description |
| --- | --- | --- |
| START\_TIME | TIMESTAMP\_LTZ | Time when the operation committed. |
| TABLE\_ID | NUMBER | Internal, system-generated identifier for the table. |
| TABLE\_NAME | VARCHAR | Name of the table. |
| SCHEMA\_ID | NUMBER | Internal, system-generated identifier for the schema that the table is in. |
| SCHEMA\_NAME | VARCHAR | Name of the schema that the table is in. |
| DATABASE\_ID | NUMBER | Internal, system-generated identifier for the database that the table belongs to. |
| DATABASE\_NAME | VARCHAR | Name of the database that the table belongs to. |
| REFRESH\_TYPE | VARCHAR | Type of operation that registered the data. One of the following values:   - `CREATE`: Table creation. - `MANUAL_REFRESH`: An [ALTER ICEBERG TABLE … REFRESH](/sql-reference/sql/alter-iceberg-table-refresh) statement. - `AUTO_REFRESH`: An automated refresh. |
| QUERY\_ID | VARCHAR | ID of the query that triggered the operation. For auto-refresh, this column contains a nil UUID (`00000000-0000-0000-0000-000000000000`). |
| ORIGINAL\_TABLE\_FORMAT | VARCHAR | Format of the source table. Currently, the only value is `PARQUET_DIRECT`. |
| BYTES\_ADDED | NUMBER | Number of bytes, as stored on disk, in the files that the operation newly registered. |
| BYTES\_REMOVED | NUMBER | Number of bytes, as stored on disk, in the files that the operation unregistered. |
| ROWS\_ADDED | NUMBER | Number of rows in the files that the operation newly registered. |
| ROWS\_REMOVED | NUMBER | Number of rows in the files that the operation unregistered. |
| CREDITS | NUMBER(38,9) | Number of data registration credits billed for the operation. The value is `0` for operations that aren’t billed. |

Expand

Show lessSee more

## Usage notes

- Latency for the view is up to 3 hours.
- The view contains historical data for the last 1 year.
- Each committed operation produces one row, including operations that only unregister files (`BYTES_ADDED` is `0`).
  Refreshes that find no changes and don’t commit aren’t included.
- Data registration credits are based on `BYTES_ADDED` only. Unregistering files (`BYTES_REMOVED` and `ROWS_REMOVED`)
  doesn’t incur charges and doesn’t refund credits.
- This view shows data registration credits only. For auto-refresh compute credits, query the
  [PIPE\_USAGE\_HISTORY view](/sql-reference/account-usage/pipe_usage_history) view.
- The USAGE\_VIEWER and USAGE\_ADMIN database roles are granted the SELECT privilege on this view. For more information, see
  [SNOWFLAKE database roles](/sql-reference/snowflake-db-roles).

## Examples

The following example returns daily data registration credits and bytes added for each Parquet Direct table over the last
30 days:

Copy code

```
SELECT database_name,
       schema_name,
       table_name,
       DATE_TRUNC('day', start_time) AS usage_date,
       SUM(bytes_added) AS bytes_added,
       SUM(credits) AS credits
  FROM SNOWFLAKE.ACCOUNT_USAGE.ICEBERG_DATA_REGISTRATION_HISTORY
  WHERE start_time > DATEADD(day, -30, CURRENT_TIMESTAMP())
  GROUP BY ALL
  ORDER BY usage_date DESC, credits DESC;
```

The following example breaks down data registration credits by operation type for a single table:

Copy code

```
SELECT refresh_type,
       COUNT(*) AS operations,
       SUM(bytes_added) AS bytes_added,
       SUM(credits) AS credits
  FROM SNOWFLAKE.ACCOUNT_USAGE.ICEBERG_DATA_REGISTRATION_HISTORY
  WHERE database_name = 'MY_DB'
    AND schema_name = 'MY_SCHEMA'
    AND table_name = 'MY_PARQUET_TABLE'
  GROUP BY refresh_type
  ORDER BY credits DESC;
```
