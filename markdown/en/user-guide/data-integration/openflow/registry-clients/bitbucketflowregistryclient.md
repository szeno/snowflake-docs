# BitbucketFlowRegistryClient

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

## Description

Flow Registry Client that uses the Bitbucket REST API to version control flows in a Bitbucket Repository.

## Tags

atlassian, bitbucket, flow, registry

## Properties

In the list below required Properties are shown with an asterisk (\*).
Other properties are considered optional. The table also indicates any default values.

| Display Name | API Name | Default Value | Allowable Values | Description |
| --- | --- | --- | --- | --- |
| Web Client Service \* | Web Client Service |  |  | The Web Client Service to use for communicating with Bitbucket |
| Form Factor \* | Form Factor | CLOUD | - Cloud - Data Center | The Bitbucket deployment form factor |
| Bitbucket API Instance \* | Bitbucket API Instance | api.bitbucket.org |  | The Bitbucket API host or base URL (for example, api.bitbucket.org for Cloud or <https://bitbucket.example.com> for Data Center) |
| Workspace Name \* | Workspace Name |  |  | The name of the workspace that contains the repository to connect to. This property applies only when Form Factor is Cloud. |
| Project Key \* | Project Key |  |  | The key of the Bitbucket project that contains the repository (required for Data Center). This property applies only when Form Factor is Data Center. |
| Repository Name \* | Repository Name |  |  | The name of the repository |
| Authentication Type \* | Authentication Type | ACCESS\_TOKEN | - Basic Auth - Access Token - OAuth 2.0 | The type of authentication to use for accessing Bitbucket (Data Center supports only Access Token authentication) |
| Access Token \* | Access Token |  |  | The access token to use for authentication. This property applies only when Authentication Type is Access Token. This is a sensitive property. |
| Username \* | Username |  |  | The username to use for authentication. This property applies only when Authentication Type is Basic Auth. |
| App Password | App Password |  |  | The App Password to use for authentication when providing a Bitbucket username. This property applies only when Authentication Type is Basic Auth. Set exactly one of App Password or API Token. This is a sensitive property. |
| API Token | API Token |  |  | The API Token to use for authentication when providing a Bitbucket email address. This property applies only when Authentication Type is Basic Auth. Set exactly one of App Password or API Token. This is a sensitive property. |
| OAuth2 Access Token Provider \* | OAuth2 Access Token Provider |  |  | Service providing OAuth2 Access Tokens for authentication. This property applies only when Authentication Type is OAuth 2.0. |
| Default Branch \* | Default Branch | main |  | The default branch to use for this client |
| Repository Path | Repository Path |  |  | The path in the repository that this client will use to store all data. If left blank, then the root of the repository will be used. |
| Directory Filter Exclusion \* | Directory Filter Exclusion | `[.].*` |  | Directories whose names match the given regular expression will be ignored when listing buckets. |
| Parameter Context Values \* | Parameter Context Values | RETAIN | - Retain - Remove - Ignore Changes | Specifies what to do with parameter values when storing the versioned flow. |
| Commit Author Source \* | Commit Author Source | SERVICE\_USER | - Service User - Application User | Specifies how the commit author is determined for Git commits. When set to Service User, the authenticated service account is used as the commit author. When set to Application User, the identity of the NiFi user performing the action is used as both the author name and author email, while the service account remains the committer. |
| SSL Context Service | SSL Context Service |  |  | SSL Context Service provides trusted certificates and client certificates for TLS communication. |
| Synchronization Interval | Synchronization Interval |  |  | How often NiFi checks this Flow Registry Client for newer versions of the flows that are under version control against it. When left blank, the application uses the nifi.flowcontroller.registry.sync.interval property |

Expand

Show lessSee more
