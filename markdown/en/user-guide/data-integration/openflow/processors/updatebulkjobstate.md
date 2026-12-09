# UpdateBulkJobState 2025.10.9.21

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

## Bundle

com.snowflake.openflow.runtime | runtime-salesforce-processors-nar

## Description

Updates the status of a Salesforce Bulk Job in the shared state service for a specific object type

## Tags

bulk, preview, salesforce, state

## Input Requirement

REQUIRED

## Supports Sensitive Dynamic Properties

false

## Properties

| Property | Description |
| --- | --- |
| Object Type | Salesforce object type whose state should be updated |
| Salesforce Bulk Job State Service | Controller Service managing Bulk Jobs state |
| Status | Status to set for the object type |

Expand

Show lessSee more

## Relationships

| Name | Description |
| --- | --- |
| failure | Incoming FlowFile is routed here if update fails |
| success | Incoming FlowFile is routed here after state update |

Expand

Show lessSee more
