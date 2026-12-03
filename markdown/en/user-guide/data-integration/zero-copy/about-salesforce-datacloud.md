# About Salesforce Data Cloud and Snowflake

Feature — Generally Available

This integration is generally available to accounts in all AWS, Azure, and GCP commercial regions. It is not available in VPS deployments, government regions, or the People’s Republic of China.

For details, see [Supported regions](#supported-regions).

Snowflake and Salesforce have partnered to offer customers a seamless zero-copy integration between Salesforce Data Cloud and Snowflake. The integration enables customers to access semantically rich Salesforce data products directly from their existing Snowflake accounts, without ETL pipelines, data replication, or moving data out of Salesforce.

Leveraging zero-copy data access, data and AI teams can work with real-time Salesforce customer, engagement, and business data in Snowflake, building analytics, machine learning models, and AI applications grounded in the full context of their mission-critical Salesforce data.

## How it works

Salesforce Data Cloud shares data products with your Snowflake account through a Zero-Copy connector. The connector establishes a secure, authenticated channel between Salesforce Data Cloud and your Snowflake account. Once connected, Salesforce data products appear in Snowflake as catalog-linked databases, which are native Snowflake database objects that expose the shared data for querying without copying it.

Each data share becomes a schema in the catalog-linked database, and each shared Salesforce object becomes a view in that schema. Snowflake creates and maintains the views; you query the views. The catalog-linked database is read-only.

Data stays in Salesforce. Snowflake queries it on demand. There is no ETL and no duplication. Snowflake picks up new shares and objects every 5 minutes by default, and refreshes the table metadata of objects it already knows every 30 seconds by default, so queries see the data that Salesforce has committed. For details, see [Explore data products from Salesforce Data Cloud](/user-guide/data-integration/zero-copy/salesforce/explore-data-products).

## Integration for existing Snowflake customers

The Salesforce Data Cloud Zero-Copy integration is designed for existing Snowflake customers who want to bring Salesforce data products into their Snowflake account. You use your existing Snowflake account to set up the integration.

As a Snowflake account administrator, you create a Zero-Copy connector in your account and retrieve an Enrollment ID (the `enrollment_code` value returned by [SYSTEM$GET\_ZEROCOPY\_CONNECTOR\_CONFIG](/sql-reference/functions/system_get_zerocopy_connector_config)). You then provide that Enrollment ID to your Salesforce administrator, who creates a Data Share Target in Salesforce Data Cloud to authorize the connection. Salesforce then starts the connection; you don’t run a connect statement in Snowflake. Once connected, Salesforce administrators can share data products from the Salesforce Data Cloud catalog with your connector, and you can query them in Snowflake.

## Supported regions

On the Snowflake side, the integration is available to accounts in all AWS, Azure, and GCP commercial regions. For the full list, see [Supported cloud regions](/user-guide/intro-regions).

The integration is not available in the following Snowflake deployments:

- [Virtual Private Snowflake (VPS)](/user-guide/intro-editions)
- [Government regions](/user-guide/intro-regions#label-us-gov-regions)
- The People’s Republic of China

On the Salesforce side, Salesforce Data Cloud runs on AWS only. Your Snowflake account doesn’t have to be on AWS or in the same region. The integration supports cross-cloud and cross-region connections.

## Prerequisites

Before starting, ensure:

- You have an existing Snowflake account (Standard, Enterprise, or Business Critical edition).
- Your Snowflake account is in a supported region and deployment. For details, see [Supported regions](#label-salesforce-supported-regions).
- Your Salesforce administrator has access to Salesforce Data Cloud and can provision a connector and share data products.

## Set up the integration

Perform the following tasks in order to set up, configure, and run the Salesforce Data Cloud Zero-Copy integration.

| Order | Task | Description | Persona |
| --- | --- | --- | --- |
| 1 | [Set up the Salesforce Data Cloud Zero-Copy connector](/user-guide/data-integration/zero-copy/salesforce/setup) | Create the Zero-Copy connector in Snowflake and retrieve the Enrollment ID to provide to your Salesforce administrator. | Snowflake account administrator |
| 2 | [Set up Salesforce Data Cloud for Zero-Copy](/user-guide/data-integration/zero-copy/salesforce/setup-salesforce) | Create a Data Share Target in Salesforce Data Cloud using the Enrollment ID to authorize the connection, then link existing or new Data Shares to the Data Share Target. | Salesforce administrator |
| 3 | [Salesforce Data Cloud Zero-Copy connector: Security and privileges](/user-guide/data-integration/zero-copy/salesforce/security) | Review security requirements and privileges required for Snowflake management of the Zero-Copy connector. | Snowflake account administrator |
| 4 | [Explore data products from Salesforce Data Cloud](/user-guide/data-integration/zero-copy/salesforce/explore-data-products) | Explore data products shared from Salesforce Data Cloud to Snowflake, create catalog-linked databases, and query the data. | Snowflake account administrator and data engineer |
| 5 | [Troubleshoot the Salesforce Data Cloud Zero-Copy connector](/user-guide/data-integration/zero-copy/salesforce/troubleshooting) | Resolve connection, data share, view, freshness, and privilege problems. | Snowflake account administrator |

Expand

Show lessSee more
