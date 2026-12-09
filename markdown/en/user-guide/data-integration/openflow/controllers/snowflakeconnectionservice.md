# SnowflakeConnectionService

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

## Description

Provides pooled database connections to Snowflake services

## Choosing an authentication strategy

Set **Authentication Strategy** to **Snowflake Managed Token** in both Openflow Snowflake Deployments and BYOC
deployments. With this strategy, the runtime obtains and refreshes the token that the service uses to connect to the
Snowflake account that hosts the runtime, so you don’t manage credentials yourself. Set **Role** and **Warehouse** to
the role and warehouse that the flow needs. For more information, see
[Snowflake Managed Token authentication](/user-guide/data-integration/openflow/about#label-openflow-snowflake-managed-token).

Use **Key Pair** only when the runtime must send data to a different Snowflake account than the one that hosts it.

Note

The properties marked as required in the following table apply to the **Password** and **Key Pair** authentication
strategies. When **Authentication Strategy** is **Snowflake Managed Token**, the **Account**, **User**, **Password**,
and **Private Key Service** properties aren’t used, and you can leave them blank.

## Tags

connection, database, jdbc, openflow, snowflake

## Properties

In the list below required Properties are shown with an asterisk (\*).
Other properties are considered optional. The table also indicates any default values, and whether a property supports the NiFi Expression Language.

| Display Name | API Name | Default Value | Allowable Values | Description |
| --- | --- | --- | --- | --- |
| Account \* | Account |  |  | Snowflake Account Identifier with Organization Name and Account Name formatted as [organization-name]-[account-name] |
| Authentication Strategy \* | Authentication Strategy | PASSWORD | - Password - Key Pair - Snowflake Session Token | Strategy for authenticating Snowflake connections |
| Connection Strategy \* | Connection Strategy | STANDARD | - Standard - Private Connectivity | Strategy for connecting to Snowflake services |
| Connection Timeout \* | Connection Timeout | 30 seconds |  | Maximum amount of time to wait for a connection from a reusable pool |
| Database Name | Database Name |  |  | Default Snowflake Database for connections |
| Idle Timeout \* | Idle Timeout | 10 minutes |  | Maximum amount of time for a connection to remain idle in a reusable pool |
| Maximum Connections \* | Maximum Connections | 10 |  | Maximum number of connections created and managed in a reusable pool |
| Maximum Lifetime \* | Maximum Lifetime | 30 minutes |  | Maximum lifetime for each connection in a reusable pool |
| Password \* | Password |  |  | Snowflake Password for authenticating connections |
| Private Key Service \* | Private Key Service |  |  | RSA Private Key Service for authenticating connections |
| Role | Role |  |  | Default Snowflake Role for connections |
| Schema | Schema |  |  | Default Snowflake Schema for connections |
| User \* | User |  |  | Snowflake User for authenticating connections |
| Warehouse | Warehouse |  |  | Default Snowflake Warehouse for connections |

Expand

Show lessSee more

## State management

This component does not store state.

## Restricted

This component is not restricted.

## System Resource Considerations

This component does not specify system resource considerations.
