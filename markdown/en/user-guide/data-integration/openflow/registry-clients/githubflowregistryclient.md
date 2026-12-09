# GitHubFlowRegistryClient

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

## Description

Flow Registry Client that uses the GitHub REST API to version control flows in a GitHub repository. Note that for a given flow, the registry client will retrieve at most the last 10 commits to limit API calls.

## Tags

flow, git, github, registry

## Properties

In the list below required Properties are shown with an asterisk (\*).
Other properties are considered optional. The table also indicates any default values.

| Display Name | API Name | Default Value | Allowable Values | Description |
| --- | --- | --- | --- | --- |
| GitHub API URL \* | GitHub API URL | <https://api.github.com/> |  | The URL of the GitHub API |
| Repository Owner \* | Repository Owner |  |  | The owner of the repository |
| Repository Name \* | Repository Name |  |  | The name of the repository |
| Authentication Type \* | Authentication Type | NONE | - None - Personal Access Token - App Installation | The type of authentication to use for accessing GitHub. Choose None only for read-only access to a public repository. To commit flows, choose Personal Access Token (fine-grained, with Contents read/write and Metadata read permissions) or App Installation. Don’t use the GitHub Actions `GITHUB_TOKEN` as a personal access token, because the client calls the `/user` endpoint. |
| Personal Access Token \* | Personal Access Token |  |  | The personal access token to use for authentication. This property applies only when Authentication Type is Personal Access Token. This is a sensitive property. |
| App ID \* | App ID |  |  | Identifier of GitHub App to use for authentication. This property applies only when Authentication Type is App Installation. |
| App Private Key \* | App Private Key |  |  | RSA private key associated with GitHub App to use for authentication. This property applies only when Authentication Type is App Installation. This is a sensitive property. |
| Default Branch \* | Default Branch | main |  | The default branch to use for this client |
| Repository Path | Repository Path |  |  | The path in the repository that this client will use to store all data. If left blank, then the root of the repository will be used. |
| Directory Filter Exclusion \* | Directory Filter Exclusion | `[.].*` |  | Directories whose names match the given regular expression will be ignored when listing buckets. |
| Parameter Context Values \* | Parameter Context Values | RETAIN | - Retain - Remove - Ignore Changes | Specifies what to do with parameter values when storing the versioned flow. |
| Commit Author Source \* | Commit Author Source | SERVICE\_USER | - Service User - Application User | Specifies how the commit author is determined for Git commits. When set to Service User, the authenticated service account is used as the commit author. When set to Application User, the identity of the NiFi user performing the action is used as both the author name and author email, while the service account remains the committer. |
| SSL Context Service | SSL Context Service |  |  | SSL Context Service provides trusted certificates and client certificates for TLS communication. |
| Synchronization Interval | Synchronization Interval |  |  | How often NiFi checks this Flow Registry Client for newer versions of the flows that are under version control against it. When left blank, the application uses the nifi.flowcontroller.registry.sync.interval property |

Expand

Show lessSee more
