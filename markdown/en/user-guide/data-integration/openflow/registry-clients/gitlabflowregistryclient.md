# GitLabFlowRegistryClient

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

## Description

Flow Registry Client that uses the GitLab REST API to version control flows in a GitLab Project. Note that for a given flow, the registry client will retrieve at most the last 10 commits to limit API calls.

## Tags

flow, git, gitlab, registry

## Properties

In the list below required Properties are shown with an asterisk (\*).
Other properties are considered optional. The table also indicates any default values.

| Display Name | API Name | Default Value | Allowable Values | Description |
| --- | --- | --- | --- | --- |
| GitLab API URL \* | GitLab API URL | <https://gitlab.com/> |  | The URL of the GitLab API |
| GitLab API Version \* | GitLab API Version | V4 | - V4 | The version of the GitLab API |
| Repository Namespace \* | Repository Namespace |  |  | The namespace of the repository. Typically the name of a group that owns the repository. |
| Repository Name \* | Repository Name |  |  | The name of the repository |
| Authentication Type \* | Authentication Type | ACCESS\_TOKEN | - Access Token | The type of authentication to use for accessing GitLab |
| Access Token \* | Access Token |  |  | The access token to use for authentication. This property applies only when Authentication Type is Access Token. This is a sensitive property. The token needs the Developer role or higher, with the `api`, `read_repository` and `write_repository` scopes. The `api` scope is required because the client browses the repository through the REST API. |
| Connect Timeout \* | Connect Timeout | 10 seconds |  | The timeout for connecting to the API |
| Read Timeout \* | Read Timeout | 10 seconds |  | The timeout for reading from the API |
| Default Branch \* | Default Branch | main |  | The default branch to use for this client |
| Repository Path | Repository Path |  |  | The path in the repository that this client will use to store all data. If left blank, then the root of the repository will be used. |
| Directory Filter Exclusion \* | Directory Filter Exclusion | `[.].*` |  | Directories whose names match the given regular expression will be ignored when listing buckets. |
| Parameter Context Values \* | Parameter Context Values | RETAIN | - Retain - Remove - Ignore Changes | Specifies what to do with parameter values when storing the versioned flow. |
| Commit Author Source \* | Commit Author Source | SERVICE\_USER | - Service User - Application User | Specifies how the commit author is determined for Git commits. When set to Service User, the authenticated service account is used as the commit author. When set to Application User, the identity of the NiFi user performing the action is used as both the author name and author email, while the service account remains the committer. |
| SSL Context Service | SSL Context Service |  |  | SSL Context Service provides trusted certificates and client certificates for TLS communication. |
| Synchronization Interval | Synchronization Interval |  |  | How often NiFi checks this Flow Registry Client for newer versions of the flows that are under version control against it. When left blank, the application uses the nifi.flowcontroller.registry.sync.interval property |

Expand

Show lessSee more
