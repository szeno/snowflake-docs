# About Openflow Connector for Microsoft Dataverse

Feature — Generally Available

Snowflake connectors are supported in every region where Snowflake Openflow is available.

[Openflow Snowflake deployments](/user-guide/data-integration/openflow/about-spcs) are available to all accounts in AWS, Azure, and GCP Commercial Regions.

[Snowflake Openflow on BYOC deployments](/user-guide/data-integration/openflow/about-byoc) are available to all accounts in AWS Commercial Regions only ([Commercial regions](/user-guide/intro-regions#label-na-general-regions)).

The Openflow Connector for Microsoft Dataverse connects a Microsoft
Dataverse storage and Snowflake to ingest Microsoft Dataverse tables and
keeps them up to date on Snowflake side. The outcome of the connector
are selected tables replicated on Snowflake Account in a database and
schema specified by the user.

Use this connector if you’re looking to do the following:

- Integrate data from Microsoft Power Platform and Dynamics 365 applications with Snowflake for holistic business insights

## Connector-managed columns

In addition to the columns replicated from the Dataverse table, every destination table has
the following connector-managed columns:

| Column | Type | Purpose |
| --- | --- | --- |
| `_SNOWFLAKE_ID` | `VARCHAR` | The identifier of the record in Dataverse, taken from the primary key of the source table. |
| `_SNOWFLAKE_UPDATED_AT` | `VARCHAR` | The time at which the connector last replicated the row, in ISO 8601 format, for example `2026-08-11T15:04:05.123Z`. |
| `_SNOWFLAKE_DELETED` | `BOOLEAN` | Whether the record was deleted at the source. |

Expand

Show lessSee more

Deletes are replicated as soft deletes: when a record is deleted in Dataverse, the connector
keeps the row in the destination table and sets `_SNOWFLAKE_DELETED` to `TRUE`. To query only
the records that currently exist in Dataverse, filter on `_SNOWFLAKE_DELETED = FALSE`.

If you enable the `Include Formatted Values` parameter, each destination table also has a
`_DATAVERSE_FORMATTED_VALUES` column of type `OBJECT`. For more information, see
[Include formatted values](/user-guide/data-integration/openflow/connectors/dataverse/setup#label-include-formatted-values).

## Rate limiting restrictions

[Microsoft Dataverse API limits](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/api-limits?tabs=sdk#how-service-protection-api-limits-are-enforced) govern how many requests can be made within a given time frame. If your flow exceeds the allowed quota, syncs may slow down or fail with an error. This mostly occurs when your access token makes higher number of requests than the source typically allows. In such cases, we recommend applying for higher access quota (wherever applicable) or reducing the sync frequency.

### Limitations

- Only tables with enabled change tracking can be replicated
- Elastic tables are supported, with the same change tracking requirement as standard tables. For more
  information about elastic tables, partitions, and time to live, see
  [Elastic tables](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/elastic-tables)
  in the Microsoft documentation. The following limitations apply to elastic tables:

  - The primary key must be unique across all partitions. If rows in different partitions
    (`partitionid` values) share a primary key, the connector replicates only one of them.
  - Rows that Dataverse removes when their time to live (`ttlinseconds`) expires aren’t replicated as
    deletes. They remain in the destination table with `_SNOWFLAKE_DELETED` set to `FALSE`.
  - String columns that use the JSON format are replicated as `VARCHAR` columns that contain the JSON text.
    To query the JSON values, use [PARSE\_JSON](/sql-reference/functions/parse_json).
- Schema of destination tables is discovered from the database metadata
  through REST APIs. Whenever new columns are added to the table, they
  appear in the destination table. Changes and removals of columns are
  not reflected in the destination table.
- All [limitations of Microsoft Dataverse Web API](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/api-limits-overview)
  apply.
- Supported set of column types is limited by set of types supported by
  [Snowpipe Streaming](/user-guide/snowpipe-streaming/snowpipe-streaming-table-support#label-snowpipe-streaming-supported-java-data-types).
- Integer columns are replicated as `NUMBER`, decimal and currency columns as `FLOAT`, which can lose
  precision, and date and time columns as `VARCHAR` in ISO 8601 format.
- Each instance of the connector supports a single schedule. If you need
  multiple schedules, then you need to install multiple instances of the
  connector.
- Empty tables are not replicated.
- Removal of a table is not replicated. If a table was replicated previously and is removed, it will remain in destination schema.
- Delta tokens used for change tracking expire after 7 days of inactivity by default. If the connector
  is not run for more than 7 days, the delta token expires and the connector must perform a full
  resync of the affected tables. This duration is controlled by the `ExpireChangeTrackingInDays`
  setting in the Microsoft Dataverse organization configuration.

### Next steps

[Set up the Openflow Connector for Microsoft Dataverse](/user-guide/data-integration/openflow/connectors/dataverse/setup)
