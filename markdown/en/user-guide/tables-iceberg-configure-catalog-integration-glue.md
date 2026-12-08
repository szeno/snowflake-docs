# Configure a catalog integration for AWS Glue

Important

You can use a catalog integration for the AWS Glue Data Catalog to query Iceberg tables and to write to those tables from Snowflake.
Writes include tables in a catalog-linked database and tables in a standard Snowflake database.

You can also configure a catalog integration for the AWS Glue Iceberg REST endpoint.
For instructions, see [Configure a catalog integration for AWS Glue Iceberg REST](/user-guide/tables-iceberg-configure-catalog-integration-rest-glue).

Create a catalog integration for AWS Glue and grant Snowflake restricted access
to the AWS Glue Data Catalog. This catalog integration uses `CATALOG_SOURCE = GLUE`.

Note

- To complete the instructions in this section, you must have permissions in Amazon Web Services (AWS)
  to create and manage IAM policies and roles.
  If you are not an AWS administrator, ask your AWS administrator to perform these tasks.
- To migrate an Iceberg table in a standard Snowflake database from an AWS Glue catalog integration to an AWS Glue Iceberg REST catalog integration,
  see [SYSTEM$SET\_CATALOG\_INTEGRATION](/sql-reference/functions/system_set_catalog_integration).

## Step 1: Configure access permissions for the AWS Glue Data Catalog

As a best practice, create a new IAM policy for Snowflake to access the AWS Glue Data Catalog.
You can then attach the policy to an IAM role and use the security credentials that AWS generates
for that role to access files in the catalog. For instructions, see
[Creating IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create-console.html) and
[Modifying a role permissions policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/roles-managingrole-editing-console.html#roles-modify_permissions-policy)
in the AWS Identity and Access Management User Guide.

At a minimum, Snowflake requires the following permissions on the AWS Glue Data Catalog to access information about tables.

- `glue:GetTable`
- `glue:GetTables`

The following example policy (in JSON format) provides the required permissions
to access all of the tables in a specified database.

Copy code

```
{
   "Version": "2012-10-17",
   "Statement": [
      {
         "Sid": "AllowGlueCatalogTableAccess",
         "Effect": "Allow",
         "Action": [
            "glue:GetTable",
            "glue:GetTables"
         ],
         "Resource": [
            "arn:aws:glue:*:<accountid>:table/*/*",
            "arn:aws:glue:*:<accountid>:catalog",
            "arn:aws:glue:*:<accountid>:database/<database-name>"
         ]
      }
   ]
}
```

Note

- You can modify the `Resource` element of this policy to further restrict the allowed resources
  (for example, catalog, databases, or tables). For more information, see
  [Resource types defined by AWS Glue](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsglue.html#awsglue-resources-for-iam-policies).
- If you use encryption for AWS Glue, you must modify the policy to add AWS Key Management Service (AWS KMS) permissions.
  For more information, see [Setting up encryption in AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/set-up-encryption.html).

### Permissions for catalog-linked databases and writes

Discovering namespaces in a catalog-linked database, and writing to AWS Glue, requires the read actions in
[Step 1: Configure access permissions for the AWS Glue Data Catalog](#label-tables-iceberg-configure-catalog-integration-glue-configure-iam) plus
create, update, and delete actions. Grant these actions to the IAM role that you name in the catalog integration.

Important

If you already have a catalog integration for AWS Glue, its IAM role might have only the read actions from
[Step 1: Configure access permissions for the AWS Glue Data Catalog](#label-tables-iceberg-configure-catalog-integration-glue-configure-iam). To write to the tables that use the catalog integration, add at least `glue:GetCatalog`
and `glue:UpdateTable` to the role. You don’t need to re-create the catalog integration.
To create or drop schemas and tables in a catalog-linked database, also add the create and delete actions in the following table.

| Snowflake operation | AWS Glue action |
| --- | --- |
| Discovery, SELECT, and metadata refresh | `glue:GetCatalog`, `glue:GetCatalogs`, `glue:GetDatabase`, `glue:GetDatabases`, `glue:GetTable`, `glue:GetTables` |
| CREATE SCHEMA and DROP SCHEMA | `glue:CreateDatabase`, `glue:DeleteDatabase` |
| CREATE ICEBERG TABLE and DROP ICEBERG TABLE | `glue:CreateTable`, `glue:DeleteTable` |
| Each commit, including DML and ALTER ICEBERG TABLE | `glue:UpdateTable` |

Expand

Show lessSee more

The following example policy grants read and write access to the catalogs, databases, and tables in an AWS account:

Copy code

```
{
   "Version": "2012-10-17",
   "Statement": [
      {
         "Sid": "AllowGlueCatalogReadWrite",
         "Effect": "Allow",
         "Action": [
            "glue:GetCatalog",
            "glue:GetCatalogs",
            "glue:GetDatabase",
            "glue:GetDatabases",
            "glue:GetTable",
            "glue:GetTables",
            "glue:CreateDatabase",
            "glue:DeleteDatabase",
            "glue:CreateTable",
            "glue:UpdateTable",
            "glue:DeleteTable"
         ],
         "Resource": [
            "arn:aws:glue:*:<accountid>:catalog",
            "arn:aws:glue:*:<accountid>:catalog/*",
            "arn:aws:glue:*:<accountid>:database/*",
            "arn:aws:glue:*:<accountid>:table/*/*"
         ]
      }
   ]
}
```

Grant these additional permissions for the access mode that you use:

- **External volume:** On the IAM role for the external volume, grant `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`,
  `s3:ListBucket`, and `s3:GetBucketLocation` on the storage location. Set `ALLOW_WRITES = TRUE` on the external volume.
  `ALLOW_WRITES = TRUE` is the default.
- **AWS Lake Formation vended credentials:** Grant `lakeformation:GetDataAccess` to the catalog integration role.
  Also grant Lake Formation permissions to select, insert, and alter the databases and tables, and register the
  Amazon S3 location with Lake Formation.
- **Customer-managed keys:** If the AWS Glue catalog or the bucket uses a customer-managed key, grant `kms:Decrypt`
  and `kms:GenerateDataKey` on that key.

Note

Include both the catalog ARN and the `catalog/*` ARN. If `glue:GetCatalog` is missing from either resource,
a catalog-linked database can discover no schemas, and [SHOW SCHEMAS](/sql-reference/sql/show-schemas) returns only `INFORMATION_SCHEMA`.

## Step 2: Create a catalog integration in Snowflake

Create a catalog integration for the AWS Glue Data Catalog using the [CREATE CATALOG INTEGRATION (AWS Glue)](/sql-reference/sql/create-catalog-integration-glue) command.

The following example creates a catalog integration that uses an AWS Glue Data Catalog source.
The example specifies a value for the optional `SIGV4_SIGNING_REGION` parameter.

Copy code

```
CREATE CATALOG INTEGRATION glueCatalogInt
  CATALOG_SOURCE = GLUE
  TABLE_FORMAT = ICEBERG
  CATALOG_NAMESPACE = 'my.catalogdb'
  REST_CONFIG = (
    CATALOG_API_TYPE = AWS_GLUE
    CATALOG_NAME = '123456789012'
  )
  REST_AUTHENTICATION = (
    TYPE = SIGV4
    SIGV4_IAM_ROLE = 'arn:aws:iam::123456789012:role/myGlueRole'
    SIGV4_SIGNING_REGION = 'us-east-2'
  )
  ENABLED = TRUE;
```

To use AWS Lake Formation vended credentials instead of an external volume, add `ACCESS_DELEGATION_MODE = VENDED_CREDENTIALS` to `REST_CONFIG`.
You can’t combine `ACCESS_DELEGATION_MODE = VENDED_CREDENTIALS` with `CATALOG_API_TYPE = AWS_PRIVATE_GLUE`.
Grant the IAM role the Glue and Lake Formation permissions in
[Permissions for catalog-linked databases and writes](#label-tables-iceberg-configure-catalog-integration-glue-write-permissions).
For more information, see [CREATE CATALOG INTEGRATION (AWS Glue)](/sql-reference/sql/create-catalog-integration-glue) and
[Use catalog-vended credentials for Apache Iceberg™ tables](/user-guide/tables-iceberg-configure-catalog-integration-vended-credentials).

You don’t specify a `CATALOG_URI` for `CATALOG_SOURCE = GLUE`. As an alternative, you can create an Iceberg REST catalog
integration (`CATALOG_SOURCE = ICEBERG_REST`) for the AWS Glue Iceberg REST endpoint, which requires a `CATALOG_URI`.
For those instructions, see [Configure a catalog integration for AWS Glue Iceberg REST](/user-guide/tables-iceberg-configure-catalog-integration-rest-glue).

## Step 3: Retrieve the AWS IAM user and external ID for your Snowflake account

To retrieve information about the AWS IAM user and the external ID
that were created for your Snowflake account when you created the catalog integration, execute the [DESCRIBE CATALOG INTEGRATION](/sql-reference/sql/desc-catalog-integration) command.
You provide this information to AWS in the next section to establish a trust relationship.

The following example command describes the catalog integration created in the previous step:

Copy code

```
DESCRIBE CATALOG INTEGRATION glueCatalogInt;
```

Record the following values:

> | Value | Description |
> | --- | --- |
> | `GLUE_AWS_IAM_USER_ARN` | The AWS IAM user created for your Snowflake account, for example, `arn:aws:iam::123456789001:user/abc1-b-self1234`. Snowflake provisions a single IAM user for your entire Snowflake account. All Glue catalog integrations in your account use that IAM user. |
> | `SIGV4_EXTERNAL_ID` | The external ID that is needed to establish a trust relationship. This value appears in the `REST_AUTHENTICATION` property map, not as a top-level field. |
>
> Expand
>
> Show lessSee more

You will provide these values in the next section.

## Step 4: Grant the IAM user permissions to access the AWS Glue Data Catalog

Update the trust policy for the same IAM role that you specified with the ARN when you created the
catalog integration (`SIGV4_IAM_ROLE`). Add the values that you recorded in
[Step 3: Retrieve the AWS IAM user and external ID for your Snowflake account](#label-tables-iceberg-configure-catalog-integration-glue-retrieve-user) to the trust policy.

For instructions, see [Modifying a trust policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/roles-managingrole-editing-console.html#roles-managingrole_edit-trust-policy).

The following example trust policy demonstrates where to specify the `GLUE_AWS_IAM_USER_ARN` and `SIGV4_EXTERNAL_ID` values:

Copy code

```
{
   "Version": "2012-10-17",
   "Statement": [
      {
      "Sid": "",
      "Effect": "Allow",
      "Principal": {
         "AWS": "<glue_iam_user_arn>"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
         "StringEquals": {
            "sts:ExternalId": "<glue_aws_external_id>"
         }
      }
      }
   ]
}
```

Where:

> - `glue_iam_user_arn` is the `GLUE_AWS_IAM_USER_ARN` value that you recorded.
> - `glue_aws_external_id` is the `SIGV4_EXTERNAL_ID` value that you recorded from `REST_AUTHENTICATION`.

Note

- For security reasons, if you create a new catalog integration (or recreate an existing catalog integration using the CREATE OR
  REPLACE CATALOG INTEGRATION syntax), the new catalog integration has a different external ID and cannot resolve the trust
  relationship unless you modify the trust policy with the new external ID.
- If the same IAM role backs both the catalog integration and the external volume, list both external IDs in the trust policy.
  A missing external ID often shows up as a catalog-linked database that discovers no schemas.
- To verify that your permissions are configured correctly, [create an Iceberg table](/user-guide/tables-iceberg-create)
  using this catalog integration. Snowflake doesn’t verify that your permissions are set correctly until you create
  an Iceberg table that references this catalog integration.
  You can also call [SYSTEM$VERIFY\_CATALOG\_INTEGRATION](/sql-reference/functions/system_verify_catalog_integration).

## Next steps

After you configure a catalog integration for AWS Glue, you can do the following:

- In a standard Snowflake database, create an Iceberg table that links to a table that already exists in AWS Glue.
  See [CREATE ICEBERG TABLE (AWS Glue as the Iceberg catalog)](/sql-reference/sql/create-iceberg-table-aws-glue).
- Create a catalog-linked database that uses this catalog integration, or turn on writes for an existing one.
  Use a catalog-linked database to create new schemas and tables in AWS Glue from Snowflake.
  See [Write to an AWS Glue catalog-linked database](/user-guide/tables-iceberg-catalog-linked-database#label-catalog-linked-db-glue-writes).
- Write to the tables with INSERT, UPDATE, DELETE, MERGE, and COPY INTO.
  See [Write support for externally managed Apache Iceberg™ tables](/user-guide/tables-iceberg-externally-managed-writes).

To update a table that you don’t write from Snowflake, and keep it in sync with changes in AWS Glue, use an
[ALTER ICEBERG TABLE … REFRESH](/sql-reference/sql/alter-iceberg-table-refresh) statement. For more information, see
[Refresh the metadata for a table](/user-guide/tables-iceberg-manage#label-tables-iceberg-refresh-metadata-general).

## Verify and troubleshoot

Use the following statements to verify the catalog integration, list the namespaces and tables that Snowflake can reach
in AWS Glue, and check what a catalog-linked database has discovered:

Copy code

```
SELECT SYSTEM$VERIFY_CATALOG_INTEGRATION('glueCatalogInt');

SELECT SYSTEM$LIST_NAMESPACES_FROM_CATALOG('glueCatalogInt');

SELECT SYSTEM$LIST_ICEBERG_TABLES_FROM_CATALOG('glueCatalogInt', 'sales');

SHOW SCHEMAS IN DATABASE my_glue_db;

SHOW ICEBERG TABLES IN DATABASE my_glue_db;
```

| Symptom | Likely cause |
| --- | --- |
| Writes are rejected as read-only | `ALLOWED_WRITE_OPERATIONS` is `NONE`, or the external volume has `ALLOW_WRITES = FALSE`. |
| SHOW SCHEMAS returns only `INFORMATION_SCHEMA` | The role is missing `glue:GetCatalog` on both the catalog ARN and the `catalog/*` ARN, the trust policy is missing an external ID, or the AWS Glue database is empty. |
| Reads succeed and writes fail with access denied | The role has the `glue:Get*` actions and is missing `glue:CreateTable`, `glue:UpdateTable`, or `glue:DeleteTable`. |
| Snowflake can’t retrieve credentials from the catalog | Lake Formation isn’t granting `lakeformation:GetDataAccess` to this role, another integration on the same endpoint uses a different role, or `kms:Decrypt` is denied. |
| A table or column that exists in AWS Glue isn’t found | The identifier case doesn’t match the lowercase name in AWS Glue. See [Requirements for identifier resolution in a catalog-linked database](/user-guide/tables-iceberg-catalog-linked-database#label-catalog-linked-identifier-requirements). |

Expand

Show lessSee more
