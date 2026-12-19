# Monitoring Usage with Declarative Sharing in the Native Application Framework

Deprecated

Declarative Sharing is deprecated. Don’t use it for new listings. This documentation
remains available for providers and consumers of existing Declarative Sharing
applications.

- To share data, semantic views, Cortex Agents, or secure UDFs, use a
  [Secure Share listing](/collaboration/provider-listings-choose-product-type).
- To share data together with code, such as stored procedures, a custom UI, or
  containerized services, use a
  [Native App](/developer-guide/native-apps/native-apps-about).

As a provider, you can monitor the usage of your Declarative Share to gain insights into how consumers are interacting with your data product.
This topic describes the views available in Snowflake to track application usage, access history, and the current state of installed applications.

## Monitor app usage

To monitor the usage of your Declarative Shares, you can use the following views:

- [APPLICATION\_DAILY\_USAGE\_HISTORY view](/sql-reference/account-usage/application_daily_usage_history).
- [LISTING\_ACCESS\_HISTORY view](/sql-reference/data-sharing-usage/listing-access-history).
- [APPLICATION\_STATE view](/sql-reference/data-sharing-usage/application-state-view).

For more information, see [Data Sharing Usage](/sql-reference/data-sharing-usage).
