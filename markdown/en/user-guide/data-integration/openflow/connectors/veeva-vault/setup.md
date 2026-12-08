# Setting up the Openflow Connector for Veeva Vault

[Preview Feature](https://www.snowflake.com/en/legal/optional-offerings/offering-specific-terms/preview-terms-of-service/)

Snowflake connectors are supported in every region where Snowflake Openflow is available.

[Openflow Snowflake deployments](/user-guide/data-integration/openflow/about-spcs) are available to all accounts in AWS, Azure, and GCP Commercial Regions.

[Snowflake Openflow on BYOC deployments](/user-guide/data-integration/openflow/about-byoc) are available to all accounts in AWS Commercial Regions only ([Commercial regions](/user-guide/intro-regions#label-na-general-regions)).

This topic describes the steps to set up the Openflow Connector for Veeva Vault.

## Prerequisites

1. Review [About the Openflow Connector for Veeva Vault](/user-guide/data-integration/openflow/connectors/veeva-vault/about).
2. Set up your runtime deployment.

   - [Set up Openflow - Snowflake Deployments](/user-guide/data-integration/openflow/setup-openflow-spcs)
   - [Set up Openflow - BYOC](/user-guide/data-integration/openflow/setup-openflow-byoc)
3. If you are using Openflow - Snowflake Deployments, ensure that you have reviewed [configuring required domains](/user-guide/data-integration/openflow/setup-openflow-spcs-sf-allow-list) and have granted access to the required domains for the [Veeva Vault](/user-guide/data-integration/openflow/setup-openflow-spcs-sf-allow-list#label-openflow-domains-used-by-openflow-connectors-veeva-vault) connector.
   If you are using Openflow - BYOC Deployments, configure your cloud network egress to allow TLS 443 access to
   your Vault hostname (for example, `myvault.veevavault.com:443`).
4. You have access to the Openflow admin role or a similar role you use to manage Openflow.
5. If you’re deploying in Openflow - BYOC Deployments and using the `KEY_PAIR` authentication strategy, you have created key pair authentication. For more information, see [key pair authentication](/user-guide/key-pair-auth).

## Set up Veeva Vault

The connector uses Direct Data API to retrieve data. Before you can use the
connector, your Vault administrator must enable Direct Data.

### Enable Direct Data

Direct Data must be enabled on your Vault. This is a Vault-level feature that
allows external systems to retrieve data exports via the Direct Data API.

To verify that Direct Data is enabled, your Vault administrator can check
**Admin** » **Settings** » **General Settings** » **Direct Data**
in the Veeva Vault UI.

For more information, see the [Direct Data API documentation](https://general.veevavault.dev/direct-data-api).

## Set up Veeva Vault authentication

The connector supports two authentication strategies, selected with the **Veeva Vault Authentication Strategy**
parameter. Complete only the section for the strategy you choose:

- [`VAULT_SESSION` (default)](#label-veeva-vault-auth-vault-session): The connector signs in with the username and
  password of a Vault service account.
- [`SNOWFLAKE_WORKLOAD_IDENTITY_ENTRA`](#label-veeva-vault-auth-wif-entra): The connector uses Workload Identity
  Federation through Microsoft Entra ID. This is a passwordless authentication mechanism. This strategy requires
  administrative access to Snowflake, to your Microsoft Entra ID tenant, and to your Vault.

For an overview of both strategies, see [About the Openflow Connector for Veeva Vault](/user-guide/data-integration/openflow/connectors/veeva-vault/about).

### Username and password

Create a dedicated Veeva Vault user account for the connector. Refer to the
[Direct Data API permissions documentation](https://general.veevavault.dev/direct-data-api/references/direct-data-permissions) for configuring
this account.

Record the username and password for this service account. You need these values for the **Veeva Vault Username**
and **Veeva Vault Password** parameters when you configure the connector.

Note

Snowflake recommends using a dedicated service account rather than a personal user account.
This ensures that the connector continues to function if a personal account is disabled or
its password is changed.

### Workload Identity Federation with Microsoft Entra ID

With this strategy, the connector obtains a short-lived token from Snowflake, exchanges it for a Microsoft Entra ID
access token, and exchanges the Entra token for a Vault session. To set it up, complete the following tasks in order:

1. [Create the Snowflake secret](#label-veeva-vault-wif-snowflake-secret).
2. [Configure the Microsoft Entra ID application](#label-veeva-vault-wif-entra-app).
3. [Configure Veeva Vault](#label-veeva-vault-wif-vault).
4. [Allow the authentication endpoints](#label-veeva-vault-wif-network).

For background on Workload Identity Federation in Openflow, see
[Use Workload Identity Federation with Openflow](/user-guide/data-integration/openflow/security/workload-identity-federation).

#### Create the Snowflake secret

Snowflake recommends creating the secret in a dedicated schema of the destination database, which is the database set in
the **Snowflake Database** parameter. Create a secret of type `WORKLOAD_IDENTITY_FEDERATION` in that schema. Then grant
`USAGE` on the schema and on the secret to the role set in the **Snowflake Role** parameter. With the
`SNOWFLAKE_MANAGED` strategy, this is the runtime’s execute-as role. With the `KEY_PAIR` strategy, it’s the role
assigned to the Snowflake user in the **Snowflake Username** parameter. This role already has `USAGE` on the
destination database. In the following example, the destination database is `VEEVA_DB`:

Copy code

```
CREATE SCHEMA IF NOT EXISTS VEEVA_DB.SECRETS;

CREATE SECRET VEEVA_DB.SECRETS.VEEVA_ENTRA_WIF
    TYPE = WORKLOAD_IDENTITY_FEDERATION;

GRANT USAGE ON SCHEMA VEEVA_DB.SECRETS TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
GRANT USAGE ON SECRET VEEVA_DB.SECRETS.VEEVA_ENTRA_WIF TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;

DESC SECRET VEEVA_DB.SECRETS.VEEVA_ENTRA_WIF;
```

Record the following values:

- The fully qualified name of the secret, for example `VEEVA_DB.SECRETS.VEEVA_ENTRA_WIF`. You need it for
  the **Veeva Vault Snowflake WIF Secret** parameter.
- The `workload_identity_federation_issuer` and `workload_identity_federation_subject` values from the `DESC SECRET`
  output. You need them to configure the Entra application.

For more information, see [Create the Snowflake secret](/user-guide/data-integration/openflow/security/workload-identity-federation#label-openflow-wif-snowflake-setup).

#### Configure the Microsoft Entra ID application

In the Microsoft Entra admin center, perform the following steps:

1. Register a new application, for example `veeva-vault-openflow`. You don’t need a redirect URI, a client secret, or
   API permissions.
2. On the application overview page, record the **Directory (tenant) ID** and the **Application (client) ID**. You
   need them for the **Veeva Vault Entra Tenant ID** and **Veeva Vault Entra Client ID** parameters, and for the Vault
   configuration.
3. Go to **Certificates & secrets** » **Federated credentials** and select **Add credential**. Configure the
   credential:
   - For the scenario, select **Other issuer**.
   - For **Issuer**, enter the `workload_identity_federation_issuer` value of the Snowflake secret.
   - For **Subject identifier**, enter the `workload_identity_federation_subject` value of the Snowflake secret.
   - For **Audience**, keep `api://AzureADTokenExchange`. The connector requests the Snowflake token for this audience.
   - Give the credential a name, and then select **Add**.

The connector requests an Entra access token for the application itself (scope `<CLIENT_ID>/.default`). In that
token, the `aud` and `appid` claims are both the application (client) ID. Veeva Vault uses these claims to validate the
token and to identify the Vault user.

#### Configure Veeva Vault

Your Vault administrator performs the following steps in the Vault UI. For details about each setting, see the Veeva
Vault documentation on [setting up OAuth 2.0 / OpenID Connect](https://general.veevavault.dev/library/guides/setting-up-oath)
and on [configuring OAuth for Microsoft Entra ID API user accounts](https://platform.veevavault.help/en/gr/43329#configure-oauth-entra-api-user-accounts).

1. **Create an OAuth 2.0 / OpenID Connect profile** that trusts your Entra tenant (**Admin** » **Settings** »
   **OAuth 2.0 / OpenID Connect Profiles**):

   - **Authorization Server Provider**: **Azure AD**.
   - **AS Metadata URL**: `https://login.microsoftonline.com/<TENANT_ID>/.well-known/openid-configuration`. For Azure
     Government, use the `https://login.microsoftonline.us` host.
   - **Identity claim**: **Identity is in another claim**.
   - **Claim**: `appid`, which contains the application (client) ID of the Entra application.
   - **User ID type**: `Federated ID`.
   - **Audience validation**: Enable audience validation. In the **Client Applications** mapping of the profile, add
     an entry with the Entra application (client) ID as both the client ID and the audience.

   After you save the profile, record its **Vault Session ID URL**, for example
   `https://login.veevavault.com/auth/oauth/session/_00000000-0000-0000-0000-000000000000`. You need it for the
   **Veeva Vault Session ID URL** parameter.
2. **Create a security policy** of type Single Sign-on that uses the OAuth 2.0 / OpenID Connect profile you created
   (**Admin** » **Settings** » **Security Policies**). Vault also requires a SAML profile on a Single Sign-on
   security policy. The connector doesn’t use the SAML profile.
3. **Create the integration user** for the connector (**Admin** » **Users & Groups** » **Vault Users**):

   - **Security Policy**: the Single Sign-on security policy you created.
   - **Federated ID**: the Entra application (client) ID.
   - **Security Profile**: a profile that grants the Direct Data API permissions. See the
     [Direct Data API permissions documentation](https://general.veevavault.dev/direct-data-api/references/direct-data-permissions).

Note

The Vault session belongs to the integration user whose Federated ID matches the `appid` claim of the Entra token.
Use a dedicated user for the connector rather than a personal user account.

#### Allow the authentication endpoints

In addition to your Vault hostname, the connector calls the following endpoints during authentication:

- The Microsoft Entra ID token endpoint host set in the **Veeva Vault Entra Authority Host** parameter, for example
  `login.microsoftonline.com`, or `login.microsoftonline.us` for Azure Government.
- The host of the **Veeva Vault Session ID URL** parameter, typically `login.veevavault.com`. The session exchange is
  only available on this host, not on your Vault hostname.

If you’re using Openflow - Snowflake Deployments, add these hosts to the network rule of the external access integration of the
runtime. See [Veeva Vault](/user-guide/data-integration/openflow/setup-openflow-spcs-sf-allow-list#label-openflow-domains-used-by-openflow-connectors-veeva-vault). If you’re using Openflow - BYOC Deployments,
allow TLS 443 egress to these hosts.

## Set up your Snowflake account

As an Openflow administrator, perform the following tasks to set up your Snowflake account. With the
default `SNOWFLAKE_MANAGED` authentication strategy, the runtime’s execute-as role is the identity
the connector uses to access Snowflake, so you grant it the following privileges.

Note

If you’re deploying the connector in Openflow - BYOC Deployments and using the `KEY_PAIR` authentication
strategy instead of the recommended `SNOWFLAKE_MANAGED`, you’ll also grant this same execute-as
role to a service user rather than relying on the runtime’s managed token. See
[Set up key-pair authentication for Openflow - BYOC Deployments](/user-guide/data-integration/openflow/setup-openflow-byoc-key-pair-auth)
to create the service user.

### Create database, schema, and warehouse

1. Create the destination database:

   Copy code

   ```
   USE ROLE OPENFLOW_ADMIN;
   CREATE DATABASE IF NOT EXISTS <destination_database>;
   ```
2. Create the destination schema:

   Copy code

   ```
   CREATE SCHEMA IF NOT EXISTS <destination_database>.<destination_schema>;
   ```
3. Grant the required privileges to the runtime’s execute-as role:

   Copy code

   ```
   GRANT USAGE ON DATABASE <destination_database> TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
   GRANT USAGE ON SCHEMA <destination_database>.<destination_schema> TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
   GRANT CREATE TABLE ON SCHEMA <destination_database>.<destination_schema> TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
   ```
4. Create a warehouse (or use an existing one) and grant usage privileges:

   Copy code

   ```
   CREATE WAREHOUSE IF NOT EXISTS <openflow_warehouse>
     WITH
     WAREHOUSE_SIZE = 'XSMALL'
     AUTO_SUSPEND = 300
     AUTO_RESUME = TRUE;

   GRANT USAGE, OPERATE ON WAREHOUSE <openflow_warehouse> TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
   ```
5. If any other Snowflake users require access to the tables ingested by the
   connector (for example, for custom processing in Snowflake), grant those users the execute-as
   role.

### Grant the privileges to create pipes and streams

The connector uses Snowpipe Streaming with high-performance architecture, which requires a `PIPE`
object. The connector also creates a stream on each staging table that it loads. Grant the additional
privileges needed to create these objects:

Copy code

```
GRANT CREATE PIPE ON SCHEMA <destination_database>.<destination_schema> TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
GRANT CREATE STREAM ON SCHEMA <destination_database>.<destination_schema> TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
```

## Install the connector

To install the connector, do the following as a data engineer:

1. Navigate to the **Connector library** tab in Openflow.
2. On the Openflow connectors page, find the connector and select **Install**.
3. In the **Select runtime** dialog, select your runtime from the **Available runtimes** drop-down list and click **Install**.

   Note

   Before you install the connector, ensure that you have created a database and schema in Snowflake for the connector to store ingested data.
4. Authenticate to the deployment with your Snowflake account credentials and select **Allow** when prompted to allow the runtime application to access your Snowflake account. The connector installation process takes a few minutes to complete.
5. Authenticate to the runtime with your Snowflake account credentials.

The Openflow canvas appears with the connector process group added to it.

## Configure the connector

To configure the connector, perform the following steps:

1. Right-click on the added connector process group and select **Parameters**.
2. Populate the required parameter values as described in the sections below.

### Veeva Vault parameters

| Parameter | Description |
| --- | --- |
| Veeva Vault Base URL | Base URL for the Veeva Vault environment. Must be an `https` URL.  **Example:** `https://myvault.veevavault.com` |
| Veeva Vault Authentication Strategy | Strategy the connector uses to authenticate to Veeva Vault. Allowed values:   - `VAULT_SESSION` (default): Authenticate with the **Veeva Vault Username** and **Veeva Vault Password** parameters. - `SNOWFLAKE_WORKLOAD_IDENTITY_ENTRA`: Authenticate with Workload Identity Federation through Microsoft Entra ID. Requires the **Veeva Vault Entra Tenant ID**, **Veeva Vault Entra Client ID**, **Veeva Vault Session ID URL**, and **Veeva Vault Snowflake WIF Secret** parameters. Also uses the **Veeva Vault Entra Authority Host** parameter, which has a default value.   For setup instructions, see [Set up Veeva Vault authentication](#label-veeva-vault-authentication-setup). |
| Veeva Vault Username | Service account username for Veeva Vault authentication. Only used when the authentication strategy is `VAULT_SESSION`. |
| Veeva Vault Password | Service account password for Veeva Vault authentication. Stored securely as a sensitive parameter. Only used when the authentication strategy is `VAULT_SESSION`. |
| Veeva Vault Entra Tenant ID | Directory (tenant) ID of the Microsoft Entra ID application trusted by the Vault OAuth 2.0 / OpenID Connect profile. Only used when the authentication strategy is `SNOWFLAKE_WORKLOAD_IDENTITY_ENTRA`. |
| Veeva Vault Entra Client ID | Application (client) ID of the Microsoft Entra ID application that holds the federated credential for the Snowflake secret. This is also the Federated ID of the Vault integration user. Only used when the authentication strategy is `SNOWFLAKE_WORKLOAD_IDENTITY_ENTRA`. |
| Veeva Vault Entra Authority Host | Microsoft Entra ID host that serves the token endpoint, as an `https` URL without a tenant or path. The tenant comes from the **Veeva Vault Entra Tenant ID** parameter. Only used when the authentication strategy is `SNOWFLAKE_WORKLOAD_IDENTITY_ENTRA`.  **Default:** `https://login.microsoftonline.com`. For Azure Government, use `https://login.microsoftonline.us`. |
| Veeva Vault Session ID URL | Vault Session ID URL displayed on the Vault OAuth 2.0 / OpenID Connect profile. Must be an `https` URL. Only used when the authentication strategy is `SNOWFLAKE_WORKLOAD_IDENTITY_ENTRA`.  **Example:** `https://login.veevavault.com/auth/oauth/session/_00000000-0000-0000-0000-000000000000` |
| Veeva Vault Snowflake WIF Secret | Fully qualified name of the Snowflake secret of type `WORKLOAD_IDENTITY_FEDERATION` that the Entra application trusts. The role that the connector uses in Snowflake must have `USAGE` on the secret. Only used when the authentication strategy is `SNOWFLAKE_WORKLOAD_IDENTITY_ENTRA`.  **Example:** `VEEVA_DB.SECRETS.VEEVA_ENTRA_WIF` |
| Veeva Vault Ingestion Mode | Determines how Direct Data files are consumed. Allowed values:   - `SNAPSHOT_AND_INCREMENTAL` (default): Load the latest full archive first, then continue with incremental archives. - `SNAPSHOT`: Poll for the latest full archive only. - `INCREMENTAL`: Poll for incremental archives only. |
| Veeva Vault Incremental Start Time | Optional starting timestamp for incremental polling. Only applicable when the ingestion mode is `INCREMENTAL`. If not set, incremental polling starts from the current time. Expected format: `yyyy-MM-dd'T'HH:mmZ`.  **Example:** `2025-01-15T08:30Z` |
| Veeva Vault Include Audit Logs | Whether to also ingest Direct Data audit log files.  **Default:** `true` |

Expand

Show lessSee more

### Snowflake destination parameters

| Parameter | Description |
| --- | --- |
| Snowflake Authentication Strategy | Authentication strategy for the connector to connect to Snowflake.   - `SNOWFLAKE_MANAGED` (default): Uses the Snowflake-managed token associated with the runtime’s execute-as role. This is the recommended strategy for both Openflow - Snowflake Deployments and Openflow - BYOC Deployments. - `KEY_PAIR`: Uses a user-provided RSA key pair. Available only on Openflow - BYOC Deployments, for cross-account scenarios where the connector writes to a Snowflake account different from the one hosting the Openflow runtime. |
| Snowflake Account | Snowflake account identifier, formatted as `<organization>-<account>`. Required when the authentication strategy is `KEY_PAIR`.  **Example:** `MYORG-MYACCOUNT` |
| Snowflake Username | The Snowflake user for authentication. Required when the authentication strategy is `KEY_PAIR`. |
| Snowflake Private Key | PEM-encoded private key content for Snowflake key pair authentication. Required when the authentication strategy is `KEY_PAIR`. This value is stored securely as a sensitive parameter.  You can also upload the private key file by selecting the **Reference asset** checkbox, uploading the file as an asset, and selecting the asset as the value for the parameter. |
| Snowflake Private Key Password | Password to decrypt the Snowflake private key, if the key is encrypted. Only applicable when the authentication strategy is `KEY_PAIR`. |
| Snowflake Role | The execute-as role used for table creation, data ingestion, and access verification. When using `SNOWFLAKE_MANAGED`, this is the execute-as role for Openflow runtimes. When using `KEY_PAIR`, this is the role assigned to the specified Snowflake user. |
| Snowflake Database | Name of the destination database in Snowflake. The database must already exist before starting the connector. |
| Snowflake Schema | Name of the destination schema in Snowflake. The schema must already exist before starting the connector. |
| Snowflake Warehouse | The Snowflake warehouse used for table management operations such as `CREATE TABLE` and `MERGE`. |
| Snowflake Table Prefix | Optional prefix applied to all destination table names in Snowflake. Use this to namespace tables when multiple connectors write to the same schema. |
| Snowflake Delete Strategy | How to apply Veeva delete extracts in Snowflake.   - `Hard Delete` (default): Permanently remove rows from the table. - `Soft Delete`: Set `__SNOWFLAKE_DELETED` to `TRUE` and `__SNOWFLAKE_DELETED_AT` to the current timestamp. The columns are added automatically if they don’t exist. |

Expand

Show lessSee more

### Schema evolution parameters

| Parameter | Description |
| --- | --- |
| Column Removal Strategy | Defines the strategy when a column should be removed from the destination table based on the latest received schema.   - `Drop Column` (default): Drop the column from the Snowflake table. - `Rename Column`: Rename the column in the Snowflake table by appending the suffix defined in the **Removed Column Name Suffix** parameter. - `Ignore Column`: Leave the column as-is in the Snowflake table. |
| Removed Column Name Suffix | Suffix appended to the column name when the **Column Removal Strategy** is set to `Rename Column`.  **Default:** `__deleted` |

Expand

Show lessSee more

## Run the flow

1. Right-click on an empty area of the canvas and select **Enable all Controller Services**.

   With the `VAULT_SESSION` strategy, the **Snowflake Workload Identity Token Provider** controller service stays
   invalid and disabled, because the **Veeva Vault Snowflake WIF Secret** parameter isn’t set. This is expected. The
   connector only uses that controller service with the `SNOWFLAKE_WORKLOAD_IDENTITY_ENTRA` strategy.
2. Optional: In the configuration of the **Veeva Vault Client Service** controller service, select **Verify** to
   confirm that the connector can reach your Vault and authenticate with the configured strategy.
3. Right-click on the connector process group and select **Start**.

The connector starts polling Veeva Vault for Direct Data files and loading data into
Snowflake.

## Next steps

- For information on tasks you can perform after installing the connector, see
  [Use the connector](/user-guide/data-integration/openflow/connectors/veeva-vault/use).
- For information on monitoring the flow, see
  [Monitor the flow](/user-guide/data-integration/openflow/monitor).
