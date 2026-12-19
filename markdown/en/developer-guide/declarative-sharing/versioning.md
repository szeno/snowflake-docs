# Package Versions in Declarative Sharing in the Native Application Framework

Deprecated

Declarative Sharing is deprecated. Don’t use it for new listings. This documentation
remains available for providers and consumers of existing Declarative Sharing
applications.

- To share data, semantic views, Cortex Agents, or secure UDFs, use a
  [Secure Share listing](/collaboration/provider-listings-choose-product-type).
- To share data together with code, such as stored procedures, a custom UI, or
  containerized services, use a
  [Native App](/developer-guide/native-apps/native-apps-about).

## Versioning Application Packages in Declarative Sharing

With Declarative Sharing, versioning of your Declarative Share is handled automatically, so providers and consumers don’t need to manually track version numbers. This simplifies the development and release process.

As a provider, you can iterate on your application in a live development environment and release new versions.

This topic describes how versioning works in the Snowflake Native App Framework for Declarative Shares and how new versions are made available to consumers.

### Make new versions of the application package

With Declarative Shares, versioning is handled automatically.

Providers can make changes to the new live version of the app, update the contents, and re-release the application package.

Shortly after releasing a new version, it appears both for existing consumers and for new consumers in the Snowflake Marketplace.

Neither providers nor consumers can revert to a previous version of the app.

Workspaces and notebooks are embedded in the application package and versioned along with the manifest.

Notebook versioning commands, such as `ALTER NOTEBOOK CREATE LIVE VERSION FROM LAST`, aren’t supported for these notebooks.
