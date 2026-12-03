# Troubleshoot the Workday Data Cloud Zero-Copy connector

This topic describes the most common problems with the Workday Data Cloud Zero-Copy connector and the catalog-linked
databases created from it. If the connector is in the `CONNECT_ERROR` state, start by reading the `connection_error` column
of [DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector).

## The connector doesn’t reach CONNECTED

Check that all six connection values are present and correct, and that `DOMAIN` and `CATALOG_ENDPOINT` are the Workday
host names of your tenant. Correct the values and run
[ALTER ZEROCOPY CONNECTOR … CONNECT](/sql-reference/sql/alter-zerocopy-connector) again. See
[Connection values from Workday](/user-guide/data-integration/zero-copy/workday-data-cloud/setup#label-workday-connection-values).

## Queries fail after working before

The client secret or refresh token probably expired or was revoked. The connector still shows `CONNECTED`. Replace the
credentials as described in
[Replace expired or revoked credentials](/user-guide/data-integration/zero-copy/workday-data-cloud/security#label-workday-replace-credentials).
If the credentials are valid, ask your Workday administrator to confirm that the API client can access the Workday Data
Cloud catalog.

## A new Workday table doesn’t appear

New tables appear after the next discovery run, every 24 hours by default. To pick them up now, call
[SYSTEM$SYNC\_ZEROCOPY\_OBJECTS](/sql-reference/functions/system_sync_zerocopy_objects). See
[Discovery of schemas and tables](/user-guide/data-integration/zero-copy/workday-data-cloud/explore-data#label-workday-sync-interval).

## Data looks out of date

Snowflake doesn’t copy Workday data. Each query checks the Workday catalog for the table’s current metadata and reads
what Workday has committed. If results still look out of date, confirm in Workday that the change was committed. For
how the refresh settings work, see
[Data freshness and refresh](/user-guide/data-integration/zero-copy/workday-data-cloud/explore-data#label-workday-refresh-intervals).

## Discovery stops after an ownership change

The owner role of the catalog-linked database needs the `USAGE` privilege on the connector. Grant it, including to any
new owner before you transfer ownership with [GRANT OWNERSHIP](/sql-reference/sql/grant-ownership).

## Creating views or other objects in the database fails

Catalog-linked databases are read-only. Create views and other objects in another database.
