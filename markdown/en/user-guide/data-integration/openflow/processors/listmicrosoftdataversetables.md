# ListMicrosoftDataverseTables 2025.10.9.21

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

## Bundle

com.snowflake.openflow.runtime | runtime-dataverse-processors-nar

## Description

List Tables from Microsoft Dataverse environments

## Tags

dataverse

## Input Requirement

## Supports Sensitive Dynamic Properties

false

## Properties

| Property | Description |
| --- | --- |
| Environment URL | URL to Microsoft Dataverse Environment |
| OAuth2 Access Token Provider | Enables managed retrieval of OAuth2 Bearer Token. |
| Tables Filter Strategy | List of table names. Output will be limited to those names if defined. |
| Tables Filter Value | Value of Table Names filter. It is regexp or separated list, depending on selected filtering strategy. |
| Web Client Service Provider | Creates instance of web client. |

Expand

Show lessSee more

## Relationships

| Name | Description |
| --- | --- |
| failure | FlowFile with errors occurred while fetching from Dataverse. |
| success | FlowFile with listed tables from Dataverse. |

Expand

Show lessSee more
