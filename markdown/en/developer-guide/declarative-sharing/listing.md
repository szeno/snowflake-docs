# Creating a Listing using Declarative Sharing

Deprecated

Declarative Sharing is deprecated. Don’t use it for new listings. This documentation
remains available for providers and consumers of existing Declarative Sharing
applications.

- To share data, semantic views, Cortex Agents, or secure UDFs, use a
  [Secure Share listing](/collaboration/provider-listings-choose-product-type).
- To share data together with code, such as stored procedures, a custom UI, or
  containerized services, use a
  [Native App](/developer-guide/native-apps/native-apps-about).

After you have created and tested your Declarative Share, you can make it available to consumers by creating a listing. A listing makes your app discoverable and accessible to other Snowflake accounts, either privately to specific accounts or publicly on the Snowflake Marketplace. This topic provides an overview of the requirements and steps to create a listing for your Declarative Share.

## Create a listing

To publish to consumers, a provider can share a Declarative Share with consumers by publishing a [listing](https://other-docs.snowflake.com/collaboration/collaboration-listings-about).

The process is the same as with Snowflake Native Apps. For more information, see [Native Apps workflow:publish](/developer-guide/native-apps/native-apps-workflow#label-native-apps-workflow-publishing).

Note

Organizational listings are currently only supported when the provider and consumer are in different Snowflake accounts.

For same-account testing, perform the installation directly from the package rather than through the organizational listing mechanism.

### Access control requirements

To create a listing, the provider requires additional privileges, including:

- **OWNERSHIP** on the application package
- Global **CREATE LISTING** privilege

For additional requirements to create a listing, see [Use listings as a provider](https://other-docs.snowflake.com/en/collaboration/provider-becoming).

## Consumers install and use the app

After you create a listing for your app, consumers can install the app from the Snowflake Marketplace. For more information, see [Install a Declarative Share](/developer-guide/declarative-sharing/consumer/install).
