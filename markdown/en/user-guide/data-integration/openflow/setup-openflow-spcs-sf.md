# Set up Openflow - Snowflake Deployment: Core Snowflake

Feature — Generally Available

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), with some exceptions. They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

## Set up the Openflow admin role and database

Before you create a Openflow - Snowflake Deployment deployment, complete the setup in [Set up and access Openflow](/user-guide/data-integration/openflow/setup-openflow-roles-login). It covers the following tasks:

- Create the `OPENFLOW_ADMIN` role and grant it the account-level privileges it needs. For Openflow - Snowflake Deployment, this includes `CREATE COMPUTE POOL` on the account.
- Grant the role to Openflow users, set a default role other than ACCOUNTADMIN, and set default secondary roles.
- Create the Openflow [infrastructure database and schema](/user-guide/data-integration/openflow/setup-openflow-roles-login#label-openflow-infrastructure-db-schema), and grant the privileges to create runtimes and connectors in it.

For the full gen 2 setup workflow in one place, see
[Quickstart: gen 2 Openflow](/user-guide/data-integration/openflow/gen2/quickstart).

## Next steps

Optionally, [Set up PrivateLink UI access](/user-guide/data-integration/openflow/setup-openflow-spcs-configure-pr-ui) to access the Snowflake Openflow Runtime UI using private connectivity.

[Create deployment](/user-guide/data-integration/openflow/setup-openflow-spcs-deployment)
