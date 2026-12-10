# Dec 09, 2026: Stable egress IP addresses for Horizon Catalog connectors (*Preview*)

Horizon Catalog connectors connect from Snowflake’s stable egress IP ranges, which
[SYSTEM$GET\_SNOWFLAKE\_EGRESS\_IP\_RANGES](/sql-reference/functions/system_get_snowflake_egress_ip_ranges)
returns. You can allowlist those ranges instead of asking Snowflake Support for the IP addresses in
use.

New connectors use the stable egress IP ranges from the start. An existing connector switches after
a test connection from the new ranges succeeds.

You need to act only if a data source restricts inbound connections with an IP allowlist, a
firewall, or a security group:

- Add the ranges that `SYSTEM$GET_SNOWFLAKE_EGRESS_IP_RANGES()` returns in your account, and keep
  them current.
- If a connector can’t reach the data source from the new ranges, it keeps connecting as before
  and ingestion keeps working. The connection shows the warning **Allow Snowflake’s egress IP
  addresses**, with the error from the test. Add the ranges to the data source’s firewall, security
  group, or IP allowlist, and make sure the data source is reachable from the internet under its
  public name. The connector switches on a later connection check, and the warning clears.

The SQL Server connector doesn’t support Azure SQL Database or Azure Synapse from the stable egress
IP ranges yet. **Test connection** fails for a new connector to one of those hosts, and there’s no
workaround. Existing connectors to those hosts keep connecting as before.

The egress IP addresses that Snowflake Support provided for Horizon Catalog connectors can change
without notice. If your allowlist uses them, add the stable egress IP ranges, and remove the old
addresses after your connectors have switched.

For more information, see [Network access for Horizon Catalog connectors](/user-guide/snowflake-horizon/connectors/network-access).
