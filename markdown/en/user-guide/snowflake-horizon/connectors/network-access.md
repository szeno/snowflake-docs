# Network access for Horizon Catalog connectors

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Horizon Catalog connects to your data sources and BI tools over the public internet, from
Snowflake’s stable egress IP ranges. Instead of allowing inbound connections from `0.0.0.0/0` on
the data source port, you can allow only those ranges through the data source’s firewall or
security group.

The ranges are shared by the Snowflake accounts in your region and by other Snowflake features, so
an allowlist admits Snowflake’s egress traffic, not only Horizon Catalog. Keep authentication and
TLS on for the data source.

## Get the egress IP ranges

Call [SYSTEM$GET\_SNOWFLAKE\_EGRESS\_IP\_RANGES](/sql-reference/functions/system_get_snowflake_egress_ip_ranges) in the Snowflake account
where you create the connector.

For a Snowflake account on AWS, allowlist every range that the function returns:

Copy code

```
SELECT
  value:"ipv4_prefix"::VARCHAR AS ip_cidr_range,
  value:"effective"::TIMESTAMP AS ip_cidr_range_effective,
  value:"expires"::TIMESTAMP AS ip_cidr_range_expiration
FROM TABLE(FLATTEN(INPUT => PARSE_JSON(SYSTEM$GET_SNOWFLAKE_EGRESS_IP_RANGES())));
```

For a Snowflake account on Azure, pass `TRUE` so that the output has no inline comments, and
allowlist only the ranges whose `usage` includes `Stable Egress IP`. Don’t use ranges that are
marked only as `Network Identifier`: those are for Azure Storage and Azure Key Vault, not for
endpoints that Horizon Catalog connects to. The `usage` values are descriptive strings, such as
`Stable Egress IP - use for endpoints hosted outside of Azure`, so the following query keeps the
ranges whose `usage` contains `Stable Egress IP`:

Copy code

```
SELECT
  value:"ipv4_prefix"::VARCHAR AS ip_cidr_range,
  value:"effective"::TIMESTAMP AS ip_cidr_range_effective,
  value:"expires"::TIMESTAMP AS ip_cidr_range_expiration
FROM TABLE(FLATTEN(INPUT => PARSE_JSON(SYSTEM$GET_SNOWFLAKE_EGRESS_IP_RANGES(TRUE))))
WHERE ARRAY_TO_STRING(value:"usage"::ARRAY, ',') ILIKE '%Stable Egress IP%';
```

For more information, see
[Choose which IP ranges to allowlist](/user-guide/egress-ip/network-egress#label-network-egress-choose-ranges).

Allowlist the ranges on the port that the connector uses (for example, 5432 for PostgreSQL). Note
the following:

- The ranges belong to the region of your Snowflake account’s deployment. They’re shared by the
  Snowflake accounts in that region, so they aren’t unique to your account.
- The ranges are the same ones that other Snowflake features use for egress, such as external
  access from UDFs and procedures. If you already allowlist them for another feature, Horizon
  Catalog uses the same ranges.
- Allowlist the ranges on every system that Horizon Catalog connects to directly: the database
  itself, or the internet-facing load balancer or proxy in front of it. For a BI tool or SaaS
  service that restricts access by IP address, such as Tableau Server or a Tableau Cloud site,
  add the ranges to that service’s IP allowlist.
- If you previously allowlisted IP addresses that Snowflake Support gave you, add the ranges that
  the function returns to your allowlist. Those addresses can change without notice.

## Keep the allowlist current

Each range has an `effective` date and an `expires` date:

- A new range appears in the function output at least 60 days before its `effective` date. Add it
  to your allowlist before that date.
- A range stops carrying traffic on its `expires` date. You can remove it from your allowlist after
  that date.

Automate the refresh, for example with a daily or weekly job that calls the function, compares the
result with your current allowlist, and updates the firewall only when the ranges differ. For
examples, see [Automate IP address range refreshes](/user-guide/egress-ip/network-egress#label-network-egress-refreshing).

## When the allowlist blocks Horizon Catalog

If the data source’s firewall doesn’t allow the current ranges, Horizon Catalog can’t reach the
data source. **Test connection** fails in the connector wizard, and Horizon Catalog shows a
connection error for the data source. To fix it, call
[SYSTEM$GET\_SNOWFLAKE\_EGRESS\_IP\_RANGES](/sql-reference/functions/system_get_snowflake_egress_ip_ranges) again, add any missing ranges to
the allowlist, and then test the connection again.

## Limitations

- Horizon Catalog connects only over the public internet. Data sources on a private network that
  can’t accept inbound connections from the internet, even from an allowlist, aren’t supported.
- Horizon Catalog connectors don’t support private connectivity, such as AWS PrivateLink.
- The SQL Server connector doesn’t support Azure SQL Database or Azure Synapse from the stable
  egress IP ranges yet, so new connectors to those hosts fail, and there’s no workaround. Existing
  connectors to those hosts keep connecting as before. See
  [SQL Server](/user-guide/snowflake-horizon/connectors/sqlserver#2-ensure-network-connectivity).

For the rest of the shared-responsibility model, see
[Security and data protection](/user-guide/snowflake-horizon/connectors/security).
