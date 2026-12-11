# Dec 2, 2026: Data registration billing for Parquet Direct tables

Starting December 2, 2026, Snowflake bills for data registration on Parquet Direct tables. Data registration is charged
for the bytes of Parquet data that each table creation, manual refresh, and auto-refresh adds to a table. Deleted or
unchanged files aren’t charged. This charge is in addition to the serverless compute that auto-refresh uses.

Data registration appears as a separate line item with the `ICEBERG_DATA_REGISTRATION` service type in the
[METERING\_HISTORY](/sql-reference/account-usage/metering_history) and
[METERING\_DAILY\_HISTORY](/sql-reference/account-usage/metering_daily_history) views.

To see data registration credits, bytes, and rows for each operation on a Parquet Direct table, use the new
[ICEBERG\_DATA\_REGISTRATION\_HISTORY](/sql-reference/account-usage/iceberg_data_registration_history) view in the
ACCOUNT\_USAGE schema.

For more information, see [Billing](/user-guide/tables-iceberg-parquet-direct#label-tables-iceberg-parquet-direct-billing) and the
[Snowflake Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf).
