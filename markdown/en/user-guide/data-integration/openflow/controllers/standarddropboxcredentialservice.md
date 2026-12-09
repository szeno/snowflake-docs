# StandardDropboxCredentialService

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

## Description

Defines credentials for Dropbox processors.

## Tags

credentials, dropbox, provider

## Properties

In the list below required Properties are shown with an asterisk (\*).
Other properties are considered optional. The table also indicates any default values, and whether a property supports the NiFi Expression Language.

| Display Name | API Name | Default Value | Allowable Values | Description |
| --- | --- | --- | --- | --- |
| Access Token \* | Access Token |  |  | Access Token of the user’s Dropbox app. See Additional Details for more information about Access Token generation. |
| App Key \* | App Key |  |  | App Key of the user’s Dropbox app. See Additional Details for more information. |
| App Secret \* | App Secret |  |  | App Secret of the user’s Dropbox app. See Additional Details for more information. |
| Refresh Token \* | Refresh Token |  |  | Refresh Token of the user’s Dropbox app. See Additional Details for more information about Refresh Token generation. |

Expand

Show lessSee more

## State management

This component does not store state.

## Restricted

This component is not restricted.

## System Resource Considerations

This component does not specify system resource considerations.
