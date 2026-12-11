# Use multiple external volumes with a catalog-linked database

A [catalog-linked database](/user-guide/tables-iceberg-catalog-linked-database) can use multiple
external volumes to access Apache Iceberg™ tables stored in different buckets or storage prefixes.
The database connects to one external catalog, discovers its tables, and selects the attached
external volume whose storage prefix contains each table’s storage location.

Each table uses one external volume. Attaching another volume expands the storage locations the
database can access. It doesn’t move existing table data or distribute a table across volumes.

## Prerequisites

Before you begin, make sure you have the following:

- A Snowflake account with support for catalog-linked databases and multiple external volumes.
  Contact your Snowflake account team to confirm availability and enablement.
- An enabled catalog integration configured to use external-volume credentials. Catalog-vended
  credentials use a separate configuration and can’t be combined with `EXTERNAL_VOLUMES`.
  For setup instructions, see
  [Configure a catalog integration for Apache Iceberg™ REST catalogs](/user-guide/tables-iceberg-configure-catalog-integration-rest) or
  [Configure a catalog integration for AWS Glue](/user-guide/tables-iceberg-configure-catalog-integration-glue).
- External storage and credentials for every prefix you want to access. The examples in this
  topic use Amazon S3. Replace the bucket names, paths, and AWS role ARN with your configuration.
- A primary role with `CREATE DATABASE` on the account and `USAGE` on the catalog integration
  and every attached external volume. Creating new volumes also requires `CREATE EXTERNAL VOLUME`
  on the account. Changing the attached volumes requires `OWNERSHIP` on the database.
- For table creation and writes, an external catalog that supports writes, Snowflake write support
  for externally managed Iceberg tables, write access to every attached volume, and
  `ALLOWED_WRITE_OPERATIONS = 'ALL'` on the catalog-linked database. For more information, see
  [Write support for externally managed Apache Iceberg™ tables](/user-guide/tables-iceberg-externally-managed-writes).

## Choose the storage layout

Configure each attached volume with a storage prefix that doesn’t overlap the prefixes used by
the other attached volumes. For example:

| External volume | Storage base URL | Example table location |
| --- | --- | --- |
| `ev_a` | `s3://example-lake/analytics/a/` | `s3://example-lake/analytics/a/orders/` |
| `ev_b` | `s3://example-lake/analytics/b/` | `s3://example-lake/analytics/b/events/` |

Expand

Show lessSee more

Tables under the first prefix use `ev_a`, and tables under the second prefix use `ev_b`.
The order of volumes in `EXTERNAL_VOLUMES` doesn’t choose a default volume.

Identical prefixes and parent and child prefixes are rejected because either volume could supply
credentials for the same table. Sibling prefixes in the same bucket are allowed. Path boundaries
matter: `/a/` and `/ab/` are separate prefixes. Object paths are case-sensitive.

An external volume can contain multiple `STORAGE_LOCATIONS`. A volume with one configured location
can be used before that location is marked active. A volume with several configured locations must
have an active location before you attach it to a database with multiple volumes. Snowflake uses
that active location to select a volume for each table. Inactive locations don’t participate in
volume selection or the overlap check.

## Prepare the external volumes

Use existing volumes that satisfy the storage layout rules, or create a volume for each prefix.
The following examples create volumes suitable for writes:

Copy code

```
CREATE EXTERNAL VOLUME ev_a
  ALLOW_WRITES = TRUE
  STORAGE_LOCATIONS = (
    (
      NAME = 'a_location'
      STORAGE_PROVIDER = 'S3'
      STORAGE_BASE_URL = 's3://example-lake/analytics/a/'
      STORAGE_AWS_ROLE_ARN = '<aws-role-arn>'
    )
  );

CREATE EXTERNAL VOLUME ev_b
  ALLOW_WRITES = TRUE
  STORAGE_LOCATIONS = (
    (
      NAME = 'b_location'
      STORAGE_PROVIDER = 'S3'
      STORAGE_BASE_URL = 's3://example-lake/analytics/b/'
      STORAGE_AWS_ROLE_ARN = '<aws-role-arn>'
    )
  );
```

Complete the cloud-provider trust and permission configuration for each volume. For the Amazon S3
setup instructions, see [Configure an external volume for Amazon S3](/user-guide/tables-iceberg-configure-external-volume-s3).

Verify both volumes before attaching them:

Copy code

```
SELECT SYSTEM$VERIFY_EXTERNAL_VOLUME('EV_A');
SELECT SYSTEM$VERIFY_EXTERNAL_VOLUME('EV_B');
```

Both volumes must pass the access checks needed for your workload. For a read-only database,
use `ALLOWED_WRITE_OPERATIONS = 'NONE'` in the database statement in the next section. Read-only
volumes with `ALLOW_WRITES = FALSE` require that setting.

## Create the catalog-linked database

Use the plural `EXTERNAL_VOLUMES` property alongside `LINKED_CATALOG`:

Copy code

```
CREATE DATABASE lake_db
  LINKED_CATALOG = (
    CATALOG = 'lake_catalog_integration'
    ALLOWED_WRITE_OPERATIONS = 'ALL'
  )
  EXTERNAL_VOLUMES = ('EV_A', 'EV_B');
```

Replace `lake_catalog_integration` with your existing catalog integration.

`EXTERNAL_VOLUMES` is a top-level database property. Don’t put it inside `LINKED_CATALOG` or combine
it with `EXTERNAL_VOLUME` in the same `CREATE DATABASE` statement. The list must contain at least one
volume. The default limit is 10 attached volumes. Contact your Snowflake account team to discuss
a higher limit.

After creation, Snowflake discovers eligible namespaces and tables from the external catalog.
Each discovered table uses the attached volume whose storage prefix contains the table location
reported by the catalog. If a table is outside all attached prefixes, it can’t finish
initialization. Attach a volume that covers the table location so subsequent synchronization
can initialize the table.

The attached volumes determine storage access. The catalog integration, allowed namespaces, and
table-format settings determine which tables the database discovers. The table-creation examples
in this topic use Iceberg tables managed by an external catalog.

## Create tables in a chosen volume

For a database with several attached volumes, choose a volume explicitly or supply a full storage
URL that identifies one. A relative path alone can’t identify a volume. Snowflake selects the
volume as follows:

| CREATE ICEBERG TABLE options | Result |
| --- | --- |
| Attached `EXTERNAL_VOLUME` | Uses the named volume. |
| Full `BASE_LOCATION` URL without `EXTERNAL_VOLUME` | Uses the attached volume whose prefix contains the URL. |
| `EXTERNAL_VOLUME` and `BASE_LOCATION` | Uses the named volume and checks that the location belongs to that volume. |
| Relative `BASE_LOCATION` without `EXTERNAL_VOLUME` | Rejected when the database has several attached volumes. |
| Neither option | Rejected when several volumes are attached. Uses the sole volume when only one is attached. |

Expand

Show lessSee more

Use an existing writable schema, or create one when the catalog and your privileges allow it:

Copy code

```
CREATE SCHEMA lake_db.analytics;
```

Choose a volume explicitly:

Copy code

```
CREATE ICEBERG TABLE lake_db.analytics.orders (
  id INT,
  amount NUMBER(12, 2)
)
  EXTERNAL_VOLUME = 'EV_A'
  BASE_LOCATION = 'orders/';
```

The relative path is interpreted within `ev_a`. For a newly created table, Snowflake can add a
suffix to the requested base path. Inspect the resulting table location when you need its
exact value.

Alternatively, let a full URL select the volume:

Copy code

```
CREATE ICEBERG TABLE lake_db.analytics.events (
  id INT,
  event_type STRING
)
  BASE_LOCATION = 's3://example-lake/analytics/b/events/';
```

This table uses `ev_b`. The remote catalog must also permit the requested location. If you name
`ev_a` but give a location under `ev_b`, creation fails. Naming an external volume that isn’t
attached to the database is also rejected.

Read and write through the resulting table with SQL, subject to the database’s write policy and
catalog capabilities:

Copy code

```
INSERT INTO lake_db.analytics.orders VALUES (1, 19.99);
SELECT * FROM lake_db.analytics.orders;
```

## Manage attached volumes

Use `ALTER DATABASE` to change the list of attached external volumes.

### Add or remove volumes

Attach an existing volume with a separate, accessible prefix:

Copy code

```
ALTER DATABASE lake_db ADD ('EV_C') TO EXTERNAL_VOLUMES;
```

You can name several volumes in one `ADD` statement. The resulting set must satisfy the
volume-count, storage-location, privilege, and write-policy checks. Adding a volume preserves
existing table bindings.

Detach a volume after no table in the database uses it:

Copy code

```
ALTER DATABASE lake_db REMOVE ('EV_C') FROM EXTERNAL_VOLUMES;
```

Removal is rejected if a table in the database still depends on the volume, or if removal would
leave the database with no external volumes. `REMOVE` changes the database association. It doesn’t
drop the external volume object.

### Extend an existing single-volume database

A database created with `EXTERNAL_VOLUME` requires separate enablement before you can add another
volume. Extending these databases is disabled by default. Contact your Snowflake account team
to confirm enablement before running the following statement:

Copy code

```
ALTER DATABASE existing_lake_db ADD ('EV_B') TO EXTERNAL_VOLUMES;
```

A database created with `EXTERNAL_VOLUMES = ('EV_A')` already uses a volume list and can be extended
without converting from the `EXTERNAL_VOLUME` configuration. While only one volume is attached,
table creation can inherit that volume.

## Check the configuration and table bindings

Inspect the database configuration, generated DDL, and table bindings:

Copy code

```
SELECT SYSTEM$GET_CATALOG_LINKED_DATABASE_CONFIG('LAKE_DB');
SELECT GET_DDL('DATABASE', 'LAKE_DB');
SHOW ICEBERG TABLES IN DATABASE lake_db;
```

For a database configured with `EXTERNAL_VOLUMES`, the system function returns `external_volumes`
as an array of volume names. A database configured with `EXTERNAL_VOLUME` returns the singular
`external_volume` field. `GET_DDL` preserves the configured form, including a one-element list.

In the `SHOW ICEBERG TABLES` output, check `external_volume_name` for each table. Tables under the
`a/` prefix should show `EV_A`, and tables under `b/` should show `EV_B`. A newly discovered table
can temporarily show `<invalid>` while initialization is in progress. If that value persists,
check the table location in the external catalog, attached prefixes, active storage location,
and storage access.

The [SYSTEM$GET\_CATALOG\_LINKED\_DATABASE\_CONFIG](/sql-reference/functions/system_get_catalog_linked_database_config) function requires
`MONITOR` or `OWNERSHIP` on the database. If the function is unavailable, use `GET_DDL`.
Querying a newly discovered table can trigger its initialization. Background synchronization
can also initialize the table.

## Known limitations

The following limitations apply to catalog-linked databases that use multiple external volumes:

- Catalog federation through Horizon Iceberg REST Catalog (IRC) is currently unsupported and
  blocked for catalog-linked databases with multiple external volumes. Use Snowflake SQL to
  query the tables in these databases.
- `CREATE DATABASE` with `EXTERNAL_VOLUMES` and `ALTER DATABASE` with `ADD` or `REMOVE` require
  account enablement. Extending a database created with `EXTERNAL_VOLUME` requires separate
  enablement.
- Catalog-vended credentials can’t be combined with `EXTERNAL_VOLUMES`. Use the catalog’s
  vended-credentials configuration without attached external volumes, or use an integration
  configured for external-volume credentials.
- Attached volumes must have separate storage prefixes. Identical or overlapping prefixes are
  rejected on database creation or volume addition.
- A volume with several storage locations must have an active location for volume selection.
  Adding a second location to a volume with no active location is rejected while that volume
  belongs to a database with several attached volumes. Establish an active location first.
  Inactive locations added afterward don’t change volume selection.
- Creating a table requires enough information to select a volume when several volumes are
  attached. Specify an attached `EXTERNAL_VOLUME` or a matching full `BASE_LOCATION` URL.
- Removing a volume that a table uses, or removing the final volume, is rejected.
- The default limit is 10 attached volumes. Contact your Snowflake account team to discuss
  a higher limit.
- `CREATE OR ALTER DATABASE` with `EXTERNAL_VOLUMES` is unsupported. Use `CREATE DATABASE` and
  the explicit `ALTER DATABASE` forms to add or remove volumes.

The [limitations for catalog-linked databases](/user-guide/tables-iceberg-catalog-linked-database#label-catalog-linked-db-considerations)
also apply, including the restrictions on database cloning and standard database replication.

## Troubleshoot common errors

Read the full error message as well as the error number. The following table describes common
errors and their resolutions:

| Error or symptom | Likely cause | Resolution |
| --- | --- | --- |
| `004192` mentioning `EXTERNAL_VOLUMES`, or `001003` with unexpected `ADD` or `REMOVE` | Multiple external volumes are unavailable for the account. | Contact your Snowflake account team to confirm enablement. For `004192`, also check the full message for an invalid option. |
| `000002` mentioning conversion from a single external volume | Extending the existing single-volume database isn’t enabled. | Contact your Snowflake account team before adding another volume. |
| `094143` | Two attached volumes have overlapping storage prefixes. | Use separate prefixes instead of identical or nested prefixes. |
| `094145` | An attached volume with several storage locations has no active location. | Establish an active location, or use a volume with one storage location. |
| `094146` | Table creation can’t choose among several attached volumes. | Specify a volume or a matching full storage URL. |
| `094147` | A second storage location is being added to a volume with no active location while a database with multiple volumes uses it. | Establish the volume’s active location before adding another location. |
| `094148` | The attached-volume count exceeds the account limit. | Reduce the resulting set of volumes. |
| `094149` | A full `BASE_LOCATION` URL matches no attached volume. | Correct the URL or attach a volume that covers the URL. |
| `004548` | `BASE_LOCATION` is outside the explicitly chosen volume. | Choose a location within the selected volume. |
| Persistent `<invalid>` table volume | The table has been discovered, but initialization is incomplete. | Check the table location against the attached prefixes, and verify catalog and storage access. |

Expand

Show lessSee more
