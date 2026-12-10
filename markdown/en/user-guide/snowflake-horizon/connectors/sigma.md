# Sigma

## Before you start

To connect Sigma to Horizon Catalog, you will need…

- Admin access to your Sigma account.
- If your Sigma organization restricts API access by IP address, Snowflake’s stable egress IP
  ranges on Sigma’s IP allowlist, kept current. The allowlist also applies to the API requests that
  Horizon Catalog makes, so without the ranges **Test connection** fails. The ranges are shared by
  Snowflake accounts in the region, so they don’t replace the API client credentials. For which
  ranges to use on AWS and Azure, see
  [Network access for Horizon Catalog connectors](/user-guide/snowflake-horizon/connectors/network-access).

Complete the following steps to enable metadata, lineage, and popularity of your Sigma workbooks in
Horizon Catalog.

1. [Identify your Sigma API request URL](#1-identify-your-sigma-api-request-url)
2. [Generate an API client ID and secret](#2-generate-an-api-client-id-and-secret)
3. [Create the Sigma connection](#3-create-the-sigma-connection)
4. [Set up metadata access](#4-set-up-metadata-access)

## 1. Identify your Sigma API request URL

The URL Horizon Catalog uses to send API requests depends on the
[cloud your Sigma organization is hosted on](https://help.sigmacomputing.com/docs/region-warehouse-and-feature-support).

View your **Base URL** in the **Administration** section of Sigma. Go to **Administration** >
**Developer Access** > **API base URL**. Keep this information for the next steps.

![Sigma Developer Access page showing the API base URL](/static/images/user-guide/snowflake-horizon/connectors/sigma-api-base-url.png)

## 2. Generate an API client ID and secret

To generate API client credentials, you must be assigned the **Admin** account type.

1. From **Sigma Home**, open **Administration**, or select your user avatar to open the user menu and
   select **Administration**.
2. In the side panel, select **Developer Access**.
3. Select **Create new** to set up new credentials. The **Create client credentials** modal opens.
4. For **Select scopes**, select the **REST API** checkbox to enable the use of these credentials for
   the API.
5. For **Name**, enter a unique name to identify the credentials. For example, `Horizon Catalog`.
6. (Optional) For **Description**, enter a description of the purpose of the credentials. For example,
   `Token used to connect the Horizon Catalog integration`.
7. For **Owner**, set yourself as the owner, or search for and select a member of your organization
   with whom to associate the credentials. The API secret uses the account type permissions assigned
   to this user.

   Note

   Select an Admin as the Owner so that Horizon Catalog can fetch all workbooks available in your
   Sigma instance.
8. Select **Create** to generate the credentials.

![Sigma Create client credentials modal](/static/images/user-guide/snowflake-horizon/connectors/sigma-create-credentials.png)

9. Copy the client ID and secret, and securely store them for the next steps.

![Sigma client ID and secret](/static/images/user-guide/snowflake-horizon/connectors/sigma-client-id-secret.png)

## 3. Create the Sigma connection

1. In Snowflake, open **Catalog > Connections** and select **Sigma** from the Metadata connections
   section.
   [![Sigma connection form](/static/images/user-guide/snowflake-horizon/connectors/sigma-connection-form.png)](/static/images/user-guide/snowflake-horizon/connectors/sigma-connection-form.png)
2. Fill out the setup form with the information as outlined below.

   - **Display Name:** The default is `Sigma`, but you can override it if desired.
   - **Client ID:** The API client ID from [Step 2](#2-generate-an-api-client-id-and-secret).
   - **Client API Token:** The API secret token from [Step 2](#2-generate-an-api-client-id-and-secret).
   - **API Server:** The API request URL from [Step 1](#1-identify-your-sigma-api-request-url), based
     on your Sigma cloud configuration.
   - **Snowflake Database** and **Snowflake Schema:** The database and schema in your Snowflake
     account where Horizon Catalog stores the connector metadata. The defaults are `CONNECTORS` and
     `METADATA`.

## 4. Set up metadata access

Other roles can’t see the metadata and lineage that this connector collects until you grant them
access. Grant `USAGE` on the connector, and on the database and schema that contain it, to each role
that needs to view the connector’s metadata and lineage:

Copy code

```
GRANT USAGE ON DATABASE CONNECTORS TO ROLE <role_name>;
GRANT USAGE ON SCHEMA CONNECTORS.METADATA TO ROLE <role_name>;
GRANT USAGE ON METADATA CONNECTOR CONNECTORS.METADATA.<connector_name> TO ROLE <role_name>;
```

If you stored the connector in a different database or schema, replace `CONNECTORS` and `METADATA`
with the actual database and schema names.

For more information about metadata access, see
[Metadata access control](/user-guide/snowflake-horizon/connectors/access-control).

## Connection security

All communication between Horizon Catalog and Sigma uses HTTPS (TLS 1.2 or higher). Authentication
uses an API client ID and secret, which are stored as encrypted secrets. No additional encryption
configuration is required.

For more details, see [Security and data protection](/user-guide/snowflake-horizon/connectors/security).
