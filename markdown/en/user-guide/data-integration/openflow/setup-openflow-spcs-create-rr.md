# Set up Openflow - Snowflake Deployment: Create the execute-as role and external access integrations

Feature — Generally Available

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), with some exceptions. They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

Openflow - Snowflake Deployment runtimes need a few supporting resources before they can access your data:

- An execute-as role that flows use to access Snowflake objects
- Network rules and external access integrations (EAI) that let the runtime reach external data sources

This topic describes the creation of these resources.

1. Create an execute-as role and grant it the privileges needed to write data to Snowflake.
2. Associate the execute-as role with the runtime.
3. Create external access integrations and associate them with the runtime.
   See [Creating network rules and external access integrations](#label-create-network-rules-and-external-access-integrations).
4. Configure outbound private connectivity if required to connect to a private system using SPCS egress.
   See [Private connectivity for outbound network traffic](/user-guide/private-connectivity-outbound) and, for Azure, [Azure Private Link Service](#label-azure-pls).

## Create the execute-as role

When creating an Openflow runtime, you associate a role with it. Flows that run within the runtime
execute as this role, so it’s called the execute-as role. You can reuse the same execute-as role
across multiple runtimes. For more information, see
[What is an execute-as role?](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-what-is-runtime-role).

Creating the role is a prerequisite for creating a runtime. In these examples, `<RUNTIME_NAME>` is the name of
the associated runtime.

1. Create the role.

   Copy code

   ```
   USE ROLE ACCOUNTADMIN;

   CREATE ROLE IF NOT EXISTS OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;

   GRANT ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL TO ROLE OPENFLOW_ADMIN;
   ```
2. Allow the execute-as role to use an existing warehouse that you plan to use for data ingestion.
   Use this warehouse later when configuring your connectors for runtimes where you use this execute-as role.

   Copy code

   ```
   GRANT USAGE, OPERATE ON WAREHOUSE <OPENFLOW_INGEST_WAREHOUSE> TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
   ```
3. Allow the execute-as role to use, create, or otherwise access Snowflake objects. The objects it needs depend on
   the connector, so the following example is only an illustration.

   Copy code

   ```
   GRANT USAGE ON DATABASE <openflow_db> TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
   GRANT USAGE ON SCHEMA <openflow_schema> TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
   ```

## Creating network rules and external access integrations

The following steps apply to both gen 1 and gen 2 Snowflake deployments. Both generations
require network rules and EAIs so the runtime can reach external data sources.

Snowflake’s security model provides secure access to specific endpoints and systems
external to Snowflake using [network policies](/user-guide/network-policies).

Two key aspects of network policies are [Network rules](/user-guide/network-rules) and
[External Access Integrations (EAI)](/developer-guide/external-network-access/external-network-access-overview),
each of which is used to provide secure access to external resources required by the runtime.

There are three steps that are required to create network rules and external access integrations:

1. Create the network rule, grouping the network identifiers into logical areas.
2. Create the external access integration (EAI), specifying the list of network rules and ensuring the execute-as role has USAGE on the EAI.
3. Associate the EAI with the runtime, either when you create the runtime or afterward.

To create the network rule and EAI and associate them with the runtime, perform the following steps. The examples
use `<RUNTIME_NAME>` as a placeholder for the name of the runtime being created.

Do not use CREATE OR REPLACE on network rules or EAIs

Replacing a network rule or external access integration silently detaches it from every runtime
that references it. Use `CREATE ... IF NOT EXISTS` for new objects, and `ALTER` to modify existing
ones.

1. Create an appropriate network rule. See [CREATE NETWORK RULE](/sql-reference/sql/create-network-rule) for more information.

   Snowflake recommends creating the network rule in the infrastructure schema (`openflow_db.openflow_schema`)
   that holds your other Openflow objects. A network rule is a schema-level object, but an EAI is account-level
   and has no schema. You can keep the rule in another schema as long as the execute-as role has access to the EAI.

   Copy code

   ```
   USE DATABASE <openflow_db>;
   USE SCHEMA <openflow_schema>;

   CREATE NETWORK RULE IF NOT EXISTS OPENFLOW_<RUNTIME_NAME>_NETWORK_RULE
    MODE = EGRESS
    TYPE = HOST_PORT
    VALUE_LIST = ('comma separated list of host:port pairs');
   ```

   For a private connection, use `TYPE = PRIVATE_HOST_PORT` and include the port explicitly. The host name depends on the source and private connectivity configuration. For provisioning endpoints on each cloud, see [Private connectivity for outbound network traffic](/user-guide/private-connectivity-outbound). For Azure, see also [Azure Private Link Service](#label-azure-pls).

   If the source is behind an AWS Network Load Balancer that spans multiple Availability Zones and connections to some or all ports time out, verify that every listener’s target group has healthy targets in each enabled Availability Zone, or consider enabling [cross-zone load balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/network-load-balancers.html#cross-zone-load-balancing). Cross-zone load balancing is disabled by default at the load balancer level and can incur inter-Availability Zone data transfer charges.
2. Create an external access integration, or add the network rule to an existing one.
   See [CREATE EXTERNAL ACCESS INTEGRATION](/sql-reference/sql/create-external-access-integration) for more information.

   To create a new EAI:

   Copy code

   ```
   USE ROLE ACCOUNTADMIN;

   CREATE EXTERNAL ACCESS INTEGRATION IF NOT EXISTS OPENFLOW_<RUNTIME_NAME>_EAI
   ALLOWED_NETWORK_RULES = (OPENFLOW_<RUNTIME_NAME>_NETWORK_RULE)
   ENABLED = TRUE;
   ```

   To add the network rule to an existing EAI, first check which rules are already
   associated with it, then update the EAI to include both the existing and new rules:

   Copy code

   ```
   USE ROLE ACCOUNTADMIN;

   -- Check the current rules on the EAI
   DESCRIBE EXTERNAL ACCESS INTEGRATION OPENFLOW_<RUNTIME_NAME>_EAI;
   ```

   In the output, find the `ALLOWED_NETWORK_RULES` property and note the existing rules.
   Then update the EAI, listing all existing rules along with the new one:

   Copy code

   ```
   ALTER EXTERNAL ACCESS INTEGRATION OPENFLOW_<RUNTIME_NAME>_EAI
   SET ALLOWED_NETWORK_RULES = (
      <EXISTING_RULE_1>,
      <EXISTING_RULE_2>,
      OPENFLOW_<RUNTIME_NAME>_NETWORK_RULE
   );
   ```

   Then grant the execute-as role `USAGE` on the EAI:

   Copy code

   ```
   GRANT USAGE ON INTEGRATION OPENFLOW_<RUNTIME_NAME>_EAI TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
   ```
3. Associate the EAI with the runtime.

   - **New runtime:** select the EAI under **External Access Integrations** when you
     [create the runtime](/user-guide/data-integration/openflow/setup-openflow-spcs-create-runtime) in the
     Openflow UI, or list it in `EXTERNAL_ACCESS_INTEGRATIONS` in `CREATE OPENFLOW RUNTIME` (gen 2).
   - **Existing runtime:** in the Openflow UI, on the **Runtimes** tab, open the runtime’s more menu and select
     **External access integrations**. The change applies immediately; you don’t need to restart the runtime.
     For the full steps, see [Set up Openflow - Snowflake Deployment: Configure allowed domains for Openflow connectors](/user-guide/data-integration/openflow/setup-openflow-spcs-sf-allow-list).
     For gen 2, you can also run the following command as a role with `OWNERSHIP` on the runtime:

     Copy code

     ```
     ALTER OPENFLOW RUNTIME <RUNTIME_NAME> ADD EXTERNAL_ACCESS_INTEGRATIONS = (OPENFLOW_<RUNTIME_NAME>_EAI);
     ```

### Azure Private Link Service

This guidance applies to Snowflake on Azure when a connector reaches its source through an outbound private connectivity endpoint, for example a customer-managed Azure Private Link Service (PLS) in front of the source database.

1. Provision the outbound private connectivity endpoint with `SYSTEM$PROVISION_PRIVATELINK_ENDPOINT`, then approve the connection in Azure. For these steps, see [External network access and private connectivity on Microsoft Azure](/developer-guide/external-network-access/creating-using-private-azure) and [Private connectivity for outbound network traffic](/user-guide/private-connectivity-outbound).
2. Find the host name that Snowflake registered for the endpoint. Call `SYSTEM$GET_PRIVATELINK_ENDPOINTS_INFO()` and use the `host` value. This is the logical host name supplied when the endpoint was provisioned. The PLS alias or resource ID identifies the Azure service during provisioning, but it isn’t a host name.
3. Use that host name and the source’s port in the connector’s connection URL.

   If the connection verifies the server’s TLS host name, for example `sslMode=verify-full` for MySQL or `SSL_SERVER_DN_MATCH` for Oracle, the host name in the connection URL must match the server certificate. Before you turn on verification, confirm that the certificate includes the registered `host` value.
4. Create the network rule with `TYPE = PRIVATE_HOST_PORT` and `MODE = EGRESS`, and include the port explicitly, for example `VALUE_LIST = ('<host>:<port>')`. If you don’t specify a port, it defaults to 443.
5. For a customer-managed PLS, configure the PLS and its Standard Load Balancer or Direct Connect destination so that the backend route, health probe, database listener, and port forwarding deliver traffic for the same port.

For a SQL Server example, see [Azure Private Link Service for SQL Server](/user-guide/data-integration/openflow/connectors/sql-server/setup#label-sql-server-azure-privatelink).

#### Several host names through one Private Link Service

You can provision only one outbound private endpoint per PLS. To reach more than one host name through the same PLS:

1. Register each additional host name on the existing endpoint by calling [SYSTEM$ADD\_PRIVATELINK\_ENDPOINT\_HOSTNAME](/sql-reference/functions/system_add_privatelink_endpoint_hostname). `SYSTEM$GET_PRIVATELINK_ENDPOINTS_INFO()` returns these host names in the `additional_hostnames` field, not in `host`. For more information, see [Manage private connectivity endpoints: Azure](/user-guide/private-manage-endpoints-azure).
2. Create a separate `PRIVATE_HOST_PORT` network rule for each host name, with the port included explicitly.
3. Add every network rule to the runtime’s external access integration.

This applies only to a customer-managed PLS or another resource that supports several host names on one endpoint. You can’t add a host name to an endpoint for a resource that supports only a single, fixed host name, such as Azure Database for PostgreSQL flexible server.

## Next steps

[Create runtime](/user-guide/data-integration/openflow/setup-openflow-spcs-create-runtime)
