# Troubleshoot the SAP® BDC Connect for Snowflake Zero-Copy connector

This topic describes the most common problems with a Zero-Copy connector for SAP® BDC Connect for Snowflake and the catalog-linked databases
created from it.

## The connector doesn’t reach CONNECTED state

`CONNECT` runs in the background. If the connector goes to the `CONNECT_ERROR` state, the `connection_error` column of
[DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector) shows the reason. The most common cause is an invitation link that was
already used, has expired, or was copied only in part. Get a new invitation link from SAP® BDC and run
[ALTER ZEROCOPY CONNECTOR … CONNECT](/sql-reference/sql/alter-zerocopy-connector) again; you don’t need to drop and
re-create the connector. If the tenant requires private connectivity, see
[SAP® BDC Connect for Snowflake Zero-Copy connector: Private connectivity](/user-guide/data-integration/zero-copy/sap-sql/private-connectivity).

## A data product doesn’t appear in the list

[SYSTEM$ZEROCOPY\_CONNECTOR\_LIST\_SHARES](/sql-reference/functions/system_zerocopy_connector_list_shares) returns the data products that SAP® BDC currently
shares with the connector. If a data product is missing, check in SAP® BDC that it’s shared with the Snowflake account
and the connector that you’re using. Descriptions in the list are the ones that SAP® BDC returns.

## A new table doesn’t appear

New tables appear when discovery next runs, which for SAP® BDC is every 24 hours by default. To run discovery now, call
[SYSTEM$SYNC\_ZEROCOPY\_OBJECTS](/sql-reference/functions/system_sync_zerocopy_objects), or lower `SYNC_INTERVAL_SECONDS` with
[ALTER DATABASE … UPDATE LINKED\_ZEROCOPY\_CONNECTOR](/sql-reference/sql/alter-database-zerocopy-linked). For details, see
[Data freshness and refresh](/user-guide/data-integration/zero-copy/sap-sql/explore-data-products#label-sap-bdc-data-freshness).

## Data looks stale or incomplete

Snowflake doesn’t copy or filter the data of a data product; a query returns what SAP® BDC has committed. Check the
table metadata refresh interval of the connector with
[SYSTEM$GET\_ZEROCOPY\_METADATA\_AUTO\_REFRESH\_INTERVAL](/sql-reference/functions/system_get_zerocopy_metadata_auto_refresh_interval) and lower it if you need fresher data.
If SAP® BDC shows the same data, the data product itself is empty or incomplete. Dropping and re-creating the
catalog-linked database doesn’t change the data, and it removes the grants on the database and its objects.

## The semantic view is missing or out of date

The semantic view is built in the background shortly after the catalog-linked database is created, so it can appear a
few minutes after the database. It is built from the CSN of the data product, and it isn’t rebuilt automatically when
the CSN changes. A column that is in a table but not in the CSN doesn’t appear in the view. Correct the CSN in SAP®
Business Data Cloud if needed, and then call [SYSTEM$ZEROCOPY\_REFRESH\_SEMANTIC\_VIEW](/sql-reference/functions/system_zerocopy_refresh_semantic_view).

## Granting objects to a share for publishing fails

Tables, schemas, and the database that you grant to a share associated with the connector must meet the share back
requirements, such as copy-on-write and the `COMPATIBLE` storage serialization policy on the database, schema, and
table. The error message names the object and the setting. See
[Publish Data from Snowflake to SAP® BDC Connect for Snowflake](/user-guide/data-integration/zero-copy/sap-sql/publish-data).

## Access fails after an ownership change

The role that owns a catalog-linked database must have the `USAGE` privilege on the connector, and must also own the
objects in the database. If you transferred ownership of the database, grant `USAGE` on the connector to the new owner
and transfer ownership of the objects in the database as well. See
[Transfer ownership of a catalog-linked database](/user-guide/data-integration/zero-copy/sap-sql/security#label-sap-bdc-cld-ownership).
