# Nov 18, 2026: Writes to the AWS Glue Data Catalog with a native catalog integration (*General availability*)

With this release, a catalog integration for the AWS Glue Data Catalog (`CATALOG_SOURCE = GLUE`) is generally available
for catalog-linked databases and for writes to Apache Iceberg™ tables. Snowflake commits each write to AWS Glue, so engines
that read the same catalog, such as Apache Spark™, Amazon Athena, and Amazon EMR, see the changes.

You can use this catalog integration to do the following:

- Create a catalog-linked database and write to the Iceberg tables in it, including tables that Snowflake discovers in AWS Glue.
- In a catalog-linked database, create schemas and Iceberg tables that Snowflake registers in AWS Glue.
- In a standard Snowflake database, run INSERT, UPDATE, DELETE, MERGE, and COPY INTO on Iceberg tables that are
  linked to existing tables in AWS Glue. To create a new table in AWS Glue from Snowflake, use a catalog-linked database.

Writes require additional AWS Glue permissions on the IAM role for the catalog integration. If you already have a
catalog integration for AWS Glue, add at least `glue:GetCatalog` and `glue:UpdateTable` to its IAM role to make its
tables writable. You don’t need to re-create the catalog integration.

`ALLOWED_WRITE_OPERATIONS` controls writes for a catalog-linked database. The default is `ALL`, so an existing
catalog-linked database that uses this catalog integration and doesn’t set a write mode is writable.
To keep a database read-only, set `ALLOWED_WRITE_OPERATIONS` to `NONE`.

This feature is available on Amazon Web Services (AWS) for Iceberg v2 and v3 tables. You can authorize storage access
with an external volume or with AWS Lake Formation vended credentials.

For more information, see [Configure a catalog integration for AWS Glue](/user-guide/tables-iceberg-configure-catalog-integration-glue).
