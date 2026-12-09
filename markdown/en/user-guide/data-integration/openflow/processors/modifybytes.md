# ModifyBytes 2025.10.9.21

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

## Bundle

org.apache.nifi | nifi-standard-nar

## Description

Discard byte range at the start and end or all content of a binary file.

## Tags

binary, discard, keep

## Input Requirement

REQUIRED

## Supports Sensitive Dynamic Properties

false

## Properties

| Property | Description |
| --- | --- |
| End Offset | Number of bytes removed at the end of the file. |
| Remove All Content | Remove all content from the FlowFile superseding Start Offset and End Offset properties. |
| Start Offset | Number of bytes removed at the beginning of the file. |

Expand

Show lessSee more

## Relationships

| Name | Description |
| --- | --- |
| success | Processed flowfiles. |

Expand

Show lessSee more
