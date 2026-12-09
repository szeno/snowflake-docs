# AzureDevOpsFlowRegistryClient

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

## Description

Flow Registry Client that uses the Azure DevOps Git REST API to version control flows in a repository.

## Tags

azure, devops, flow, git, registry

## Properties

In the list below required Properties are shown with an asterisk (\*).
Other properties are considered optional. The table also indicates any default values.

| Display Name | API Name | Default Value | Allowable Values | Description |
| --- | --- | --- | --- | --- |
| Azure DevOps API URL \* | Azure DevOps API URL | <https://dev.azure.com> |  | The base URL of the Azure DevOps instance |
| Organization \* | Organization |  |  | The Azure DevOps organization |
| Project \* | Project |  |  | The Azure DevOps project |
| Repository Name \* | Repository Name |  |  | The name of the repository |
| Authentication Strategy \* | Authentication Strategy | SERVICE\_PRINCIPAL | - Service Principal | Strategy for authenticating with Azure DevOps. Service Principal authenticates with a Microsoft Entra service principal using client credentials, which needs Contribute permission on the repository. The Azure DevOps organization must be backed by Microsoft Entra ID. |
| OAuth2 Access Token Provider \* | OAuth2 Access Token Provider |  |  | Controller service providing OAuth2 access tokens. This property applies only when Authentication Strategy is Service Principal. Create this controller service, and the Web Client Service below, before the client validates. |
| Web Client Service \* | Web Client Service |  |  | The Web Client Service to use for communicating with Azure DevOps |
| Default Branch \* | Default Branch | main |  | The default branch to use for this client |
| Repository Path | Repository Path |  |  | The path in the repository that this client will use to store all data. If left blank, then the root of the repository will be used. |
| Directory Filter Exclusion \* | Directory Filter Exclusion | `[.].*` |  | Directories whose names match the given regular expression will be ignored when listing buckets. |
| Parameter Context Values \* | Parameter Context Values | RETAIN | - Retain - Remove - Ignore Changes | Specifies what to do with parameter values when storing the versioned flow. |
| Commit Author Source \* | Commit Author Source | SERVICE\_USER | - Service User - Application User | Specifies how the commit author is determined for Git commits. When set to Service User, the authenticated service account is used as the commit author. When set to Application User, the identity of the NiFi user performing the action is used as both the author name and author email, while the service account remains the committer. |
| SSL Context Service | SSL Context Service |  |  | SSL Context Service provides trusted certificates and client certificates for TLS communication. |
| Synchronization Interval | Synchronization Interval |  |  | How often NiFi checks this Flow Registry Client for newer versions of the flows that are under version control against it. When left blank, the application uses the nifi.flowcontroller.registry.sync.interval property |

Expand

Show lessSee more
