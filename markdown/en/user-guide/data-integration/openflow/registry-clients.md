# Registry clients

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

A registry client connects an Openflow runtime to a flow registry, which stores versioned flow
definitions. You add registry clients on the Openflow canvas in **Controller Settings**, on the
**Registry Clients** tab.

Openflow provides the following registry clients:

- The ConnectorFlowRegistryClient provides the Openflow connectors that Snowflake publishes.
- The Git-based registry clients (GitHub, GitLab, Bitbucket, and Azure DevOps) let you version control your own custom flows. For a walkthrough, see
  [Version control for custom flows](/user-guide/data-integration/openflow/version-control-custom-flows).

On Openflow SPCS deployments, the runtime needs an external access integration that allows the Git provider’s API host, for example `api.github.com`. For Azure DevOps, allow both `dev.azure.com` and `login.microsoftonline.com`. For setup steps, see [Creating network rules and external access integrations](/user-guide/data-integration/openflow/setup-openflow-spcs-create-rr#label-create-network-rules-and-external-access-integrations).

|  | Registry client | Description |
| --- | --- | --- |
|  | [AzureDevOpsFlowRegistryClient](/user-guide/data-integration/openflow/registry-clients/azuredevopsflowregistryclient) | Flow Registry Client that uses the Azure DevOps Git REST API to version control flows in a repository. |
|  | [BitbucketFlowRegistryClient](/user-guide/data-integration/openflow/registry-clients/bitbucketflowregistryclient) | Flow Registry Client that uses the Bitbucket REST API to version control flows in a Bitbucket Repository. |
| [Snowflake logo in blue (no text)](/static/images/logo-snowflake-sans-text.png) | [ConnectorFlowRegistryClient](/user-guide/data-integration/openflow/registry-clients/connectorflowregistryclient) | Flow Registry Client that provides Openflow Connectors. |
|  | [GitHubFlowRegistryClient](/user-guide/data-integration/openflow/registry-clients/githubflowregistryclient) | Flow Registry Client that uses the GitHub REST API to version control flows in a GitHub repository. Note that for a given flow, the registry client will retrieve at most the last 10 commits to limit API calls. |
|  | [GitLabFlowRegistryClient](/user-guide/data-integration/openflow/registry-clients/gitlabflowregistryclient) | Flow Registry Client that uses the GitLab REST API to version control flows in a GitLab Project. Note that for a given flow, the registry client will retrieve at most the last 10 commits to limit API calls. |

Expand

Show lessSee more
