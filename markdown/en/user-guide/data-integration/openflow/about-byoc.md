# About Openflow: BYOC deployments

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow BYOC *is* Openflow and contains all the benefits of Openflow, but within your existing cloud.

## Typical BYOC workflow

| User persona | Task |
| --- | --- |
| AWS cloud engineer/administrator | Creates a set of deployments in their AWS cloud account.  The Openflow UI is used to manage deployments and runtime creation and maintenance. The Openflow UI allows users to create, upgrade, and delete runtimes in all deployments.  Snowflake sign-ins are used to authenticate to Openflow, and roles and privileges are used to control access to Openflow deployments and runtimes. |
| Data engineer (pipeline author, responsible for data ingestion) | Uses the runtime canvas to build completely new flows or to configure deployed connectors.  Creates a completely new flow or uses an existing connector as-is or as a starting point to customize. Populates data in the bronze layer within your Snowflake account (or other target system).  Connectors are a simple way to solve for a specific integration use case, and less technical users can deploy them without necessarily needing a data engineer. |
| Data engineer (pipeline operator) | Configures the flow parameters and runs the flow. |
| Data engineer (responsible for transformation to silver and gold layers) | Responsible for transforming data from the bronze layer that was populated by the pipeline to silver and gold layers for analytics. |
| Business user | Makes use of gold layer objects for analytics. |

Expand

Show lessSee more

## How BYOC is managed

An Openflow BYOC deployment runs in your AWS account. Openflow creates and manages most of the infrastructure after the initial setup.
The following table shows what Openflow manages and what remains your responsibility:

| Area | How it works |
| --- | --- |
| Initial setup | You apply the CloudFormation template once. It creates the deployment agent EC2 instance, networking (if Openflow manages the VPC), IAM roles, and a storage bucket. Don’t modify the template or update the stack afterward. See [Set up Openflow - BYOC](/user-guide/data-integration/openflow/setup-openflow-byoc). |
| EKS cluster and nodes | The deployment agent creates and manages the EKS cluster, node groups, and the Openflow components that run in the cluster. It reconciles them to their expected state. |
| Upgrades | You decide when to upgrade. On agent version 1.61.0 and newer, upgrade from the Openflow UI. For older agents, use the deployment agent script. See [Upgrade a BYOC deployment](/user-guide/data-integration/openflow/manage-byoc#label-openflow-byoc-upgrade-deployment). |
| IAM roles and security groups that Openflow creates | Managed by Openflow. Don’t modify them. See [Configured AWS permissions](/user-guide/data-integration/openflow/setup-openflow-byoc#label-openflow-byoc-configured-aws-permissions). |
| Third-party software in your cluster or on the agent host | Your responsibility. See [Installing third-party software on Openflow BYOC deployments](/user-guide/data-integration/openflow/byoc-third-party-software). |
| Operating system and vulnerability management of AWS resources | Shared between you and Snowflake. See the [Snowflake Openflow BYOC terms](https://www.snowflake.com/en/legal/optional-offerings/offering-specific-terms/openflow-terms/). |

Expand

Show lessSee more

## Limitations

- As described in the [Snowflake Openflow BYOC terms](https://www.snowflake.com/en/legal/optional-offerings/offering-specific-terms/openflow-terms/),
  securing Openflow BYOC is a shared responsibility model.
- Openflow authorization uses roles and their associated privileges that are directly granted to the user.
  Currently, Openflow does not support authorization when the role is attached to another role within the user’s role hierarchy.
- Openflow BYOC deployments obtain all container images from the Snowflake System Image Registry.
  Sourcing Openflow images from a customer-owned AWS ECR repository is not supported.
- The EKS cluster name is derived from the generated Openflow deployment key and is not configurable.
- AWS CloudFormation stack tags are applied to the AWS-level resources created for the deployment, but
  not to Kubernetes-level objects inside the EKS cluster. For details, see
  [BYOC deployment customization and tagging behavior](/user-guide/data-integration/openflow/setup-openflow-byoc#label-openflow-byoc-customization-tagging).

## Next steps

- [Set up Openflow - BYOC](/user-guide/data-integration/openflow/setup-openflow-byoc)
- [Installing third-party software on Openflow BYOC deployments](/user-guide/data-integration/openflow/byoc-third-party-software)
- [What an upgrade changes](/user-guide/data-integration/openflow/manage-byoc#label-openflow-byoc-what-upgrade-changes)
