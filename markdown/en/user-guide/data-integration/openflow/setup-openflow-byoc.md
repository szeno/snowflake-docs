# Set up Openflow - BYOC

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

This topic describes how to set up Openflow BYOC. Most steps happen in Snowflake, with one handoff to AWS to apply the CloudFormation template:

1. [Complete the prerequisites](#prerequisites) — prepare your AWS account, then your Snowflake account.
2. [Create an Openflow deployment](#create-an-openflow-deployment) — create the deployment in Snowflake, apply the CloudFormation template in AWS, then finish configuration in Snowflake.
3. [Create an Openflow runtime](#create-an-openflow-runtime) — in Snowflake.
4. [Install a connector](#install-a-connector) — in Snowflake.

Which prerequisites and options apply depends on how your deployment connects to the network:

| Network setup | Requirements | More information |
| --- | --- | --- |
| Snowflake managed ingress (default) | Public subnets with egress to the internet, and egress for TLS certificate provisioning | [Prerequisites for BYO-VPC (existing VPC)](#prerequisites-for-byo-vpc-existing-vpc) |
| Custom ingress | Your own ingress configuration; no public subnets | [Openflow BYOC - Set up custom ingress](/user-guide/data-integration/openflow/setup-openflow-byoc-custom-ingress) |
| Private deployment | PrivateLink and custom ingress; no public internet ingress or egress | [Configuring private deployments](#configuring-private-deployments) |

Expand

Show lessSee more

## Prerequisites

Prepare your AWS account first, then your Snowflake account so you can move directly into creating the deployment in Snowflake.

### AWS account

Ensure the following on your AWS account:

- You have an AWS account with permissions required to create a CloudFormation stack.
- An AWS administrator in your organization can execute a CloudFormation script to set up Amazon Elastic Kubernetes Service (EKS) inside a new VPC (created by
  CloudFormation) or an existing VPC. See [Prerequisites for BYO-VPC (existing VPC)](#prerequisites-for-byo-vpc-existing-vpc).
- If your deployment uses PrivateLink or runs as a private deployment without internet egress, complete the AWS PrivateLink and VPC endpoint setup before creating the deployment. See [Appendix: Optional networking configurations](#appendix-optional-networking-configurations).

Note

To review what the CloudFormation template creates, the IAM permissions it configures, and AWS tagging or naming constraints before you deploy, see [BYOC deployment customization and tagging behavior](#label-openflow-byoc-customization-tagging) and [What the BYOC installer creates](#installation-process).

#### Prerequisites for BYO-VPC (existing VPC)

If you want to use an existing VPC and your own subnets, ensure that you have the following:

- For Snowflake managed ingress, two public subnets with:

  > - Different availability zones
  > - At least /27 CIDR ranges with 32 available IPs.
  > - Routes for destination 0.0.0.0/0 and target internet gateway or some other egress routing to the internet.
  > - A tag that allows Openflow to create a load balancer:
  >
  >   - Key: `kubernetes.io/role/elb`
  >   - Value: `1`
  > - If your public subnets are used by other EKS clusters, a tag that allows Openflow to create a load balancer alongside other load balancers:
  >
  >   - Key: `kubernetes.io/cluster/{deployment-key}`
  >   - Value: `1`
  >
  > Note
  >
  > Managing your own ingress eliminates the need for public subnets, but requires additional configuration in your AWS account.
  > For more information, see [Openflow BYOC - Set up custom ingress](/user-guide/data-integration/openflow/setup-openflow-byoc-custom-ingress).
- Two private subnets with:

  - Different availability zones
  - At least /24 CIDR ranges with 255 available IPs. This limits the number and
    scale of runtimes you can create, so it may be more appropriate to use a larger range for the deployment.
  - Connectivity to Snowflake and AWS services from Private Subnet 1 where the Openflow deployment runs.

    - Among many options, you can connect using route tables with a NAT Gateway, a Transit Gateway, or PrivateLink VPC Endpoints.
    - Without this connectivity, the Openflow deployment will not initialize or set up properly and no infrastructure will be provisioned.
  - For Snowflake managed ingress, ensure that your private subnets have egress connectivity for TLS certificate provisioning. Cert-manager uses DNS-01 validation, which requires:

    - HTTPS (port 443) to the Let’s Encrypt ACME API at `acme-v02.api.letsencrypt.org`
    - DNS resolution of `snowflake-customer.app` and its subdomains. Your network must be able to resolve these names, either through a NAT Gateway with public DNS access or a private DNS resolver configured to cover the `snowflake-customer.app` domain.
    - A NAT Gateway or similar egress path from the private subnets. If your security groups or network ACLs restrict outbound traffic, ensure they allow these destinations.

    Important

    If your VPC has no public internet egress, use [custom ingress](/user-guide/data-integration/openflow/setup-openflow-byoc-custom-ingress) instead of Snowflake managed ingress. Custom ingress eliminates the Let’s Encrypt dependency. See [Configuring private deployments](#configuring-private-deployments).

### Snowflake account

Complete these steps in your Snowflake account:

#### Accept the Openflow BYOC Terms

Accept the Openflow BYOC Terms before you set up a BYOC deployment. You only need to accept them
once for your organization.

1. Sign in to Snowflake as an [organization administrator](/user-guide/organization-administrators).
2. In the navigation menu, select **Admin** » **Terms**.
3. In the **Openflow** section, locate **Openflow BYOC Terms**.
4. Review the agreement and select **Accept**.

   If the terms are already marked **Accepted**, someone in your organization accepted them
   earlier and you can skip this step. If you can’t reach the **Terms** page at all, your role
   doesn’t have permissions to accept terms.

#### Set up Openflow roles, database, and schema

Before you start, set up the Openflow admin role, and the database and schema that hold your gen 2 Openflow objects, as described in [Set up and access Openflow](/user-guide/data-integration/openflow/setup-openflow-roles-login). That topic also shows how to delegate access to deployments and runtimes to other roles. For the privileges that deployments and runtimes support, see [Authorization differences](/user-guide/data-integration/openflow/gen2/openflow-generations#label-openflow-generations-authorization) and [Openflow privileges](/user-guide/data-integration/openflow/privileges).

Each runtime also needs an [execute-as role](/user-guide/data-integration/openflow/privileges#label-openflow-execute-as-role).

## Create an Openflow deployment

Creating a deployment requires one handoff between Snowflake and AWS:

1. **In Snowflake:** Create the deployment object and download the generated CloudFormation template.
2. **In AWS:** Apply the CloudFormation template to provision the deployment infrastructure.
3. **In Snowflake:** Allowlist the deployment’s NAT gateway IP (if you use network policies), optionally configure an event table, and verify the deployment is **Active**.

### Configure the deployment in your Snowflake account

Important

To create the deployment in Snowsight, use a role with the `CREATE OPENFLOW DEPLOYMENT` privilege on the account, such as `OPENFLOW_ADMIN`. Runtime sign-in fails when the user’s default role is `ACCOUNTADMIN`, `ORGADMIN`, `GLOBALORGADMIN`, or `SECURITYADMIN`. If the runtime UI shows `The role requested has been explicitly blocked for use with this application by an administrator`, a blank screen, `Invalid consent request`, or `Unable to log in`, set `DEFAULT_ROLE` to an Openflow role. See [Openflow privileges](/user-guide/data-integration/openflow/privileges).

You can create the deployment with SQL (gen 2) or with the Openflow UI. Either way, you download the
CloudFormation template from the Openflow UI to finish the installation in your AWS account.

#### Using SQL (gen 2)

Copy code

```
USE ROLE OPENFLOW_ADMIN;

CREATE OPENFLOW DEPLOYMENT <deployment_name>
  DEPLOYMENT_TYPE = BYOC
  VPC_TYPE = 'MANAGED'            -- Use 'PROVIDED' for your own VPC; required for private deployments
  -- USE_PRIVATE_LINK = TRUE
  -- USE_USER_AUTH_OVER_PRIVATE_LINK = FALSE
  DISPLAY_NAME = '<display_name>';
```

PrivateLink options can’t be changed after the deployment is created. For all parameters, see
[CREATE OPENFLOW DEPLOYMENT](/sql-reference/sql/create-openflow-deployment). After you create the deployment, open it in the
Openflow UI to download the CloudFormation template, and then continue with
[Apply the CloudFormation template in your AWS account](#apply-the-cloudformation-template-in-your-aws-account).

#### Using the Openflow UI

1. In the navigation menu, select **Ingestion** » **Openflow**.
2. Select **Launch Openflow**.
3. In the Openflow UI, select **Create a deployment**.
4. On the **Deployments** tab, select **Create a deployment**.
   The **Creating a deployment** wizard opens.
5. In the **Prerequisites** step, ensure that you meet all the requirements, and then select **Next**.
6. In the **Deployment location** step, select **Amazon Web Services** as the deployment location, enter a name for your deployment, and then select **Next**.
7. In the **Configuration** step, select one of the following options:
   - **Managed VPC**: Choose this option if you want your VPC to be managed by Snowflake.
   - **Bring your own VPC**: Choose this option if you want to use an existing VPC.

8. In the **PrivateLink** step, you can select if you want to establish communication with Snowflake over the private link.
   Enabling this option requires additional setup in your AWS account. For more information, see [AWS PrivateLink and Snowflake](/user-guide/admin-security-privatelink).

   - If the **PrivateLink** option is enabled, the **End user authentication over PrivateLink** step displays.

     - If enabled, browser-based authentication redirects use PrivateLink endpoints.
     - If disabled, end-user authentication uses public Snowflake URLs.

     Regardless of this setting, deployment communications to Snowflake will use PrivateLink.

     If you access Snowsight through a PrivateLink URL, ensure it is enabled.
     If you access Snowsight through a non-PrivateLink URL, leave it disabled.
9. In the **Custom Ingress** step, you can choose to manage your own ingress configuration for the Openflow deployment, such as specifying custom security groups, load balancer settings, or other network controls.

   Enabling this option requires additional setup in your AWS account. For more information, see [Openflow BYOC - Set up custom ingress](/user-guide/data-integration/openflow/setup-openflow-byoc-custom-ingress).
10. Select **Create Deployment**.
11. Once your deployment is configured, a dialog box appears that lets you download the CloudFormation template to complete the setup process in your AWS account. Download this template. Note that Openflow doesn’t support modifying the CloudFormation template. Don’t modify any values after downloading the template, other than choosing drop-down options.
12. (Optional) To encrypt EBS volumes for your Openflow BYOC deployment, see [Openflow BYOC - Set up encrypted EBS volumes](/user-guide/data-integration/openflow/setup-openflow-byoc-encrypted-volumes).

### Apply the CloudFormation template in your AWS account

1. In your AWS account, create a new CloudFormation Stack using the template. After the Openflow deployment agent’s Amazon Elastic Compute Cloud (EC2) instance is created, it completes the rest of the setup automatically (see [What the BYOC installer creates](#installation-process)).
   You can track the installation progress as described in [Track the installation progress](#track-the-installation-progress).

   If you’re using an existing VPC, upon uploading the CloudFormation template, select the respective values in the drop-down lists for the two private subnets and your VPC.

### Create a network rule for Openflow in your Snowflake account

This step is required only if you’re using network policies to control access to Snowflake. A network policy is a set of rules that control which IP addresses can access your Snowflake account.

Note

The following steps allow traffic from the NAT gateway public IP address. If your deployment uses PrivateLink, including private deployments, deployment communications to Snowflake use PrivateLink rather than the NAT gateway. In that case, create the network rule with `TYPE = AWSVPCEID`, and set `VALUE_LIST` to the ID (`vpce-...`) of the VPC endpoint that your deployment uses to connect to Snowflake over PrivateLink. For more information, see [Supported network identifiers](/user-guide/network-rules#label-network-rule-identifiers).

1. Navigate to your Snowflake account.
2. Identify the NAT gateway public IP address that was created as part of the CloudFormation stack. You can find this either by searching for NAT Gateway on AWS console or checking the output of the CloudFormation stack.

   The NAT gateway is responsible for Openflow egress for both the Data Plane Agent (DPA) and EKS. Both DPA and EKS run in the Private Subnet 1 of the installation.
3. Create a network rule for Openflow and add it to your existing network policy. Replace `<NAT_GATEWAY_PUBLIC_IP>` in the following code snippet with the NAT gateway public IP address that was created as part of the CloudFormation stack.

   Copy code

   ```
   USE ROLE OPENFLOW_ADMIN;
   USE DATABASE <openflow_db>;
   USE SCHEMA <openflow_schema>;

   CREATE NETWORK RULE allow_openflow_deployment
   MODE = INGRESS
   TYPE = IPV4
   VALUE_LIST = ('<NAT_GATEWAY_PUBLIC_IP>/32');
   ```
4. Find your currently active network policy.

   Copy code

   ```
   USE ROLE ACCOUNTADMIN;
   SHOW PARAMETERS LIKE 'NETWORK_POLICY' IN ACCOUNT;
   ```
5. Copy the value column from the output, and use it to add the network rule:

   Copy code

   ```
   ALTER NETWORK POLICY <network_policy_name> ADD ALLOWED_NETWORK_RULE_LIST = (allow_openflow_deployment);
   ```

### [Optional] Configure an Openflow-specific event table

Openflow generates logs and metrics and sends them to the Snowflake Event Table.
For helpful queries to analyze this telemetry data, see [Monitor Openflow](/user-guide/data-integration/openflow/monitor).

By default, Openflow uses the [account event table](/developer-guide/logging-tracing/event-table-setting-up#label-logging-event-table-default) (SNOWFLAKE.TELEMETRY.EVENTS), but you can configure an Openflow-specific event table per deployment. A dedicated event table is recommended to optimize query performance, enable granular access control, and simplify Openflow monitoring and maintenance.

Use one of the following options:

- Create an Openflow-specific event table:

  Copy code

  ```
  USE ROLE OPENFLOW_ADMIN;
  USE DATABASE <openflow_db>;
  USE SCHEMA <openflow_schema>;

  CREATE EVENT TABLE IF NOT EXISTS <openflow_db>.<openflow_schema>.openflow_events;

  -- Find the deployment
  SHOW OPENFLOW DEPLOYMENTS;

  -- Set the event table
  ALTER OPENFLOW DEPLOYMENT
    <deployment_name>
    SET EVENT_TABLE = '<openflow_db>.<openflow_schema>.openflow_events';
  ```

  For an existing gen 1 deployment, use `SHOW OPENFLOW DATA PLANE INTEGRATIONS` and
  `ALTER OPENFLOW DATA PLANE INTEGRATION <integration_name> SET EVENT_TABLE = ...` instead.
- Use an existing account-specific event table:

  Copy code

  ```
  USE ROLE ACCOUNTADMIN;
  ALTER ACCOUNT SET EVENT_TABLE = 'existing_database.existing_schema.existing_event_table';
  ```

### Verify the deployment

1. In the navigation menu, select **Ingestion** » **Openflow**. Creating a deployment takes about 45 minutes on AWS. Once it’s created, you can view your deployment in the Deployments tab of the Openflow UI with its state marked as **Active**.

## Create an Openflow runtime

Before you create a runtime, create the runtime’s
[execute-as role](/user-guide/data-integration/openflow/privileges#label-openflow-execute-as-role).

**Gen 1 (existing deployments only):** New gen 1 deployments can’t be created. To add a runtime to
an existing gen 1 deployment, the Openflow admin role also needs the `CREATE OPENFLOW RUNTIME INTEGRATION`
privilege on the account. See [Set up the Openflow admin roles](/user-guide/data-integration/openflow/setup-openflow-roles-login#label-openflow-admin-role).

### Using SQL (gen 2)

Gen 2 runtimes are schema-level objects. You need `USAGE` on the deployment, `USAGE` on the
database and schema, and `CREATE OPENFLOW RUNTIME` on the target schema.

Copy code

```
CREATE OPENFLOW RUNTIME <openflow_db>.<openflow_schema>.<runtime_name>
  IN DEPLOYMENT <deployment_name>
  NODE_TYPE = SMALL
  MIN_NODES = 1
  MAX_NODES = 2
  EXECUTE_AS_ROLE = OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
```

The command returns immediately and the runtime is provisioned in the background. For all
parameters and how to wait for the runtime to become active, see
[CREATE OPENFLOW RUNTIME](/sql-reference/sql/create-openflow-runtime).

### Using the Openflow UI

1. In the Openflow UI, select **Create a runtime**. The **Create Runtime** dialog box appears.
2. From the **Deployment** drop-down list, choose the deployment in which you want to create a runtime.
3. Enter a name for your runtime.
4. Choose a node type from the **Node type** drop-down list. This specifies the size of your nodes. For guidance on choosing a size and node count, see [Runtime sizing and packing for CDC connectors](/user-guide/data-integration/openflow/connectors/cdc-runtime-sizing).
5. In the **Min/Max node** range selector, select a range. The minimum value specifies the
   number of nodes that the runtime starts with when idle and the maximum value specifies the
   number of nodes that the runtime can scale up to, in the event of high data volume or CPU load.
6. Select **Create**. The runtime takes a couple of minutes to get created.

After the runtime is created, it appears on the **Runtimes** tab of the Openflow UI. You select this runtime when you install a connector.

## Install a connector

With a deployment and runtime in place, install a connector to start moving data into Snowflake. During connector installation, you choose the runtime that the connector runs in.

1. Choose a connector from [Openflow connectors](/user-guide/data-integration/openflow/connectors/about-openflow-connectors).
2. Follow the setup topic for that connector to install and configure it.

If your source system is in a different network from your deployment, make sure that the runtime can reach it first. See [Networking considerations: Openflow EKS to source systems](#networking-considerations-openflow-eks-to-source-systems).

You have now completed the standard Openflow BYOC setup. The remaining sections are optional networking configurations and reference details.

---

## Appendix: Optional networking configurations

Use these sections if your deployment uses AWS PrivateLink, runs without public internet egress (private deployment), or needs network connectivity from the Openflow EKS cluster to source systems such as Amazon RDS.

### Configuring PrivateLink in AWS

This section explains how to access and configure Openflow using private connectivity.

BYOC deployments run on AWS, so this section covers AWS PrivateLink only. To use Azure Private Link, use a Snowflake deployment and see [Set up PrivateLink UI access in Openflow - Snowflake Deployments](/user-guide/data-integration/openflow/setup-openflow-spcs-configure-pr-ui).

#### Access Openflow over PrivateLink

Before starting with the private link configuration, enable PrivateLink for your account as described in [AWS PrivateLink and Snowflake](/user-guide/admin-security-privatelink).

1. Using the `ACCOUNTADMIN` role, call the `SYSTEM$GET_PRIVATELINK_CONFIG` function in your Snowflake account and identify the value for `openflow-privatelink-url`. This is the URL for accessing Openflow over PrivateLink.
2. Create a `CNAME` record in your DNS to resolve the URL value to your VPC endpoint.
3. Confirm that your DNS settings can resolve the value.
4. Confirm that you can connect to Openflow UI using this URL from your browser.

#### Configure a new deployment using PrivateLink

Note

Snowflake recommends that you use the **Bring your own VPC** version of Openflow deployment and create a VPC endpoint in your VPC before applying the CloudFormation template.

Before starting with the PrivateLink configuration, make sure that PrivateLink is enabled for your account as described in [AWS PrivateLink and Snowflake](/user-guide/admin-security-privatelink).

Perform the following steps:

1. Retrieve Snowflake’s VPC endpoint service name and Openflow PrivateLink URLs:

   1. Run the following SQL command using the `ACCOUNTADMIN` role:

      Copy code

      ```
      SELECT SYSTEM$GET_PRIVATELINK_CONFIG()
      ```
   2. From the output, identify and save the values for the following keys:

      - `privatelink-vpce-id`
      - `regionless-privatelink-account-url`
      - `spcs-registry-privatelink-url` (the image registry URL)
      - `openflow-privatelink-url`
      - `external-telemetry-privatelink-url`
      - `privatelink_ocsp-url`

   Note

   `privatelink-vpce-id` is the service name of Snowflake’s VPC endpoint service.
   The value has the form `com.amazonaws.vpce.<region>.vpce-svc-<id>`.
   Enter this value in the service name field when you create the VPC endpoint.
   Your VPC ID (`vpc-<id>`) identifies the VPC where the deployment runs.
   AWS assigns a separate VPC endpoint ID (`vpce-<id>`) to the endpoint after you create it.
2. Create a VPC endpoint with parameters:

   - Type: **PrivateLink Ready partner services**
   - Service name: `privatelink-vpce-id` value obtained in the previous step.
   - VPC: The VPC where your Openflow deployment will be running. Select this VPC by its VPC ID (`vpc-<id>`).
   - Subnets: Select two availability zones and private subnets where your Openflow deployment will be running.
3. Set up Route 53 private hosted zone with the following parameters:

   1. Domain: `privatelink.snowflakecomputing.com`
   2. Type: **Private hosted zone**
   3. Select the region and VPC where your Openflow deployment will be running.
4. Add a `CNAME` record for each of the five URLs identified in the first step:

   1. For `regionless-privatelink-account-url`

      - Record name: `regionless-privatelink-account-url` value obtained in the first step
      - Record type: `CNAME`
      - Value: DNS name of your VPC endpoint
   2. For `spcs-registry-privatelink-url` (image registry URL)

      - Record name: `spcs-registry-privatelink-url` value obtained in the first step
      - Record type: `CNAME`
      - Value: DNS name of your VPC endpoint
   3. For `openflow-privatelink-url`

      - Record name: `openflow-privatelink-url` value obtained in the first step
      - Record type: `CNAME`
      - Value: DNS name of your VPC endpoint
   4. For `external-telemetry-privatelink-url`

      - Record name: `external-telemetry-privatelink-url` value obtained in the first step
      - Record type: `CNAME`
      - Value: DNS name of your VPC endpoint
   5. For `privatelink_ocsp-url`

      - Record name: `privatelink_ocsp-url` value obtained in the first step
      - Record type: `CNAME`
      - Value: DNS name of your VPC endpoint
5. Create a dedicated security group for the deployment and enable traffic from the security group to the VPC endpoint:

   1. Open the security group associated with your VPC endpoint.
   2. Add an inbound rule to the security group that allows **All traffic** from the security group created for your deployment.
6. Create a new deployment and apply the CloudFormation Stack following the instructions in the [Create an Openflow deployment](#create-an-openflow-deployment) section and ensure that:

   - The **PrivateLink** option is enabled. The **End user authentication over PrivateLink** option can be either enabled or disabled.
   - The security group created for the deployment is used when creating the CloudFormation stack.
7. Wait until the EKS cluster for your deployment is created. To confirm successful creation, navigate to AWS Console under **Elastic Kubernetes Service**. Verify that a cluster identified as `<deployment-key>` displays status **ACTIVE**.
8. Allow for traffic from your EKS to the VPC endpoint:

   1. Open the security group associated with your VPC endpoint.
   2. Add an inbound rule to the security group that allows **All traffic** from the security group assigned to your EKS cluster. The EKS cluster’s security group starts with `eks-cluster-sg-<deployment-key>-`.

#### Configuring VPC Gateway Endpoints for S3 in AWS

Configuring an AWS VPC Gateway Endpoint for S3 is the primary method to allow an Agent EC2 instance in a private subnet to access the Amazon Linux 2023 repository privately,
without requiring an Internet Gateway, a NAT Gateway, or a public IP address on the instance. The Agent EC2 instance uses this repository to install its dependencies, such as Docker.

To configure a VPC Gateway Endpoint for S3:

1. Open a browser to the AWS VPC dashboard.
2. In the navigation pane, select **Endpoints**.
3. Select **Create endpoint** and create a new VPC endpoint with parameters:
   - Type: **AWS services**
   - Service: `com.amazonaws.<your-region>.s3` of type `Gateway`
   - VPC: Select the VPC of your deployment
   - Route tables: Select the route tables associated with your private subnets
   - Policy: Choose **Full access**

### Configuring private deployments

Private deployments let you deploy Openflow in a VPC without public internet ingress or egress.

Important

Private deployments must use custom ingress. Snowflake managed ingress requires DNS resolution of `snowflake-customer.app` subdomains and HTTPS egress to the Let’s Encrypt ACME API, as described in [Prerequisites for BYO-VPC (existing VPC)](#prerequisites-for-byo-vpc-existing-vpc). Deployments that use Snowflake managed ingress without this connectivity can’t issue or renew TLS certificates, and upgrades can fail.

To configure private deployments, you need to choose the following options when creating a new deployment:

1. In the **Deployment location** step, select **Amazon Web Services** as the deployment location.
2. In the **VPC Configuration** step, select **Bring your own VPC** to use an existing VPC.
3. In the **PrivateLink** step, enable the PrivateLink feature. Enabling this option requires additional setup in your AWS account, see [Configuring PrivateLink in AWS](#configuring-privatelink-in-aws). The **End user authentication over PrivateLink** option can be either enabled or disabled.
4. In the **Custom ingress** step, enable the custom ingress feature. Enabling this option requires additional setup in your AWS account. For more information, see [Openflow BYOC - Set up custom ingress](/user-guide/data-integration/openflow/setup-openflow-byoc-custom-ingress).

Private deployments require that your existing VPC is able to access the following domains:

- `*.amazonaws.com`, a detailed list of services being accessed includes:

  - `com.amazonaws.iam`
  - `com.amazonaws.<your-region>.s3`
  - `com.amazonaws.<your-region>.ec2`
  - `com.amazonaws.<your-region>.ecr.api`
  - `com.amazonaws.<your-region>.ecr.dkr`
  - `com.amazonaws.<your-region>.secretsmanager`
  - `com.amazonaws.<your-region>.sts`
  - `com.amazonaws.<your-region>.eks`
  - `com.amazonaws.<your-region>.autoscaling`
- `*.privatelink.snowflakecomputing.com`
- `oidc-eks.<your-region>.api.aws`
- `shield.us-east-1.amazonaws.com`

### Networking considerations: Openflow EKS to source systems

For BYOC deployments, take note of the following considerations:

- Openflow CloudFormation stack creates one VPC with two public subnets and two private subnets.
- Public subnets host the AWS Network Load Balancer, which is created later. Private subnets host the EKS Cluster and all of the EC2 instances backing the node groups. Openflow runtimes run within Private subnet 1.
- NAT Gateway is currently the egress for both DPA and EKS. Both DPA and EKS run in the Private subnet 1 of the installation.

For BYO-VPC deployments, take note of the following considerations:

- Openflow requires you to enter the two private subnets that will run Openflow and two public subnets for the AWS Load Balancer.
- You have to provide your own egress routing to the internet from those private subnets, which can be the central NAT Gateway.
- No Internet Gateway is created by Openflow. You have to provide appropriate public internet egress routing.

The network connectivity generally is as follows:
**An Openflow EC2 Instance** (Agent or EKS) runs in a **private subnet** that requires **Route Table entries** to send egress traffic to a **Transit Gateway**, a **PrivateLink VPC Endpoint**, or a **NAT Gateway** connected to an **Internet Gateway**.

#### Example: Connect a BYOC deployment to RDS in the same AWS account

To enable communication between the Openflow EKS cluster and the RDS instance, you need to create a new
security group, with the EKS cluster security group as the source for the inbound rule for RDS connectivity, and attach the group in RDS.

1. Find the EKS cluster security group, navigate to EKS and find your deployment key.
   You can also find it on the Openflow UI by performing the following steps:

   1. Sign in to Openflow.
   2. Go to the **Deployments** tab.
   3. Select the More options icon next to your deployment.
   4. Select **View details**. The value in the field **Key** is your deployment key.
2. After finding the deployment key, you can use it to filter your AWS resources by the key value.
3. Create a new security group that allows access from the Openflow EKS cluster using the relevant database
   port. For PostgreSQL, the default port is 5432.
4. Attach it in RDS as a new security group.

If you need to troubleshoot, the [Reachability Analyzer](https://docs.aws.amazon.com/vpc/latest/reachability/getting-started.html) can be useful.
It will give you detailed information about what may be blocking connectivity by using tracing capabilities within the AWS platform.

If the RDS instance is in a different VPC, you must also connect the VPCs, for example with VPC peering,
and adjust your security group configuration to match. For details, see the following AWS docs:

- [Scenarios for accessing a DB instance in a VPC - Amazon Relational Database Service](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.Scenarios.html#USER_VPC.Scenario3)
- [Update your security groups to reference peer security groups - Amazon Virtual Private Cloud](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-security-groups.html)

## Reference: BYOC infrastructure and customization

The following reference sections describe what Openflow BYOC creates and manages in your AWS account, including naming, tagging, and IAM permissions.

### BYOC deployment customization and tagging behavior

Openflow BYOC creates and manages AWS infrastructure using the generated CloudFormation template and
the Openflow deployment agent. Some AWS resource names and configuration choices are controlled by
Openflow so that deployments can be installed, upgraded, and operated consistently.

#### Container image source

As part of the installation process, the Openflow deployment agent authenticates with the Snowflake
System Image Registry to obtain Openflow container images, and configures the cluster to pull all
workload images from Snowflake-managed repositories. Pulling Openflow images from a customer-owned AWS
ECR repository is not supported. You can optionally reach the Snowflake image registry over AWS
PrivateLink by using the `spcs-registry-privatelink-url` value, but the registry itself is always the Snowflake System Image Registry.

#### EKS cluster naming

Openflow uses the generated deployment key as the stable identifier for AWS resources created for a
BYOC deployment. The EKS cluster name and related AWS resource names, such as the VPC, IAM roles, the
Terraform state S3 bucket, and node groups, are derived from this deployment key. The EKS cluster name
is not configurable during deployment creation.

#### AWS resource tagging

You can apply AWS CloudFormation stack tags when you deploy Openflow BYOC. These tags can support cost
allocation, ownership tracking, inventory, governance, and compliance workflows.

Openflow propagates CloudFormation stack tags to the AWS-level resources created for the BYOC
deployment, including resources such as:

- The deployment S3 bucket
- Openflow agent EC2 instances
- EKS worker EC2 instances
- The EKS cluster
- EBS volumes
- Auto Scaling groups
- Load balancers
- Other AWS infrastructure resources created as part of the deployment

CloudFormation stack tags are not applied to Kubernetes-level objects inside the EKS cluster, such as
namespaces, pods, services, deployments, StatefulSets, ConfigMaps, secrets, service accounts, or
persistent volume claims.

If your organization requires Kubernetes-level labels or annotations for compliance, inventory, or
policy enforcement, validate whether AWS-level tagging satisfies your control requirements before you
deploy Openflow BYOC. Kubernetes-level tagging customization is not currently supported.

To use these tags in AWS cost reports, activate the tag keys as cost allocation tags in the AWS
Billing and Cost Management console. See
[Activating user-defined cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/activating-tags.html)
in the AWS documentation.

Runtimes run as pods on the shared EKS worker nodes, so a runtime doesn’t map to its own EC2
instance. Stack tags let you attribute infrastructure cost to a deployment, but not to an individual
runtime. To see the Snowflake credits that each runtime uses, see
[Openflow BYOC cost and scaling considerations](/user-guide/data-integration/openflow/cost-byoc).

#### Add or change tags on an existing deployment

To add tags to a deployment that already exists, apply the tags directly to the Openflow agent EC2 instance
(`openflow-agent-{deployment-key}`) in the AWS console or with the AWS CLI. Openflow propagates the tags
to the other AWS-level resources for the deployment, typically within 30 to 45 minutes, and keeps them across upgrades.

Important

Don’t add tags by updating the CloudFormation stack. A stack update might replace the agent EC2 instance. For more information, see
[What an upgrade changes](/user-guide/data-integration/openflow/manage-byoc#label-openflow-byoc-what-upgrade-changes).

Tags that you add directly to other individual resources, such as a single EBS volume, aren’t guaranteed to be kept, because Openflow
might overwrite them with the deployment’s baseline tags.

### What the BYOC installer creates

Between the CloudFormation stack and the Openflow Agent, there are
several coordinated steps that the BYOC deployment installation process
manages. The goal is to separate responsibilities between a cold-start
that gives organizations an easy way to provide inputs to their BYOC
deployment (solved via CloudFormation), and the configuration of the
deployment and its core software components that will need to change
over time (solved by the Openflow Agent).

The deployment Agent facilitates the creation of the Openflow deployment infrastructure and
installation of the deployment software components including the deployment service. The deployment agent authenticates
with the Snowflake System Image Registry to obtain Openflow container images.

The steps are as follows:

Note

When using BYO-VPC, you will choose a VPC ID and two private subnet IDs from the template, and
the CloudFormation stack will use the selected ones rather than creating the resources mentioned in steps 1a, 1b, and 1c.

1. The CloudFormation template creates the following and configures with the AWS permissions mentioned in [Configured AWS permissions](#configured-aws-permissions):

   1. One VPC with two public subnets and two private subnets. Public
      subnets host the AWS Network Load Balancer (created later).
      Private Subnets host the EKS cluster and all of the EC2 instances
      backing the NodeGroups. Openflow runtimes run within a private
      subnet.
   2. Internet Gateway for egress from the VPC
   3. NAT Gateway for egress from the private subnets
   4. AWS Secrets Manager entry for the OIDC configuration input by the user
   5. IAM role and instance profile for the Openflow Agent to use from its EC2 instance
   6. An EC2 instance for Openflow deployment agent, complete with a UserData
      script to automatically run the initialization process. This
      script sets environment variables for the Openflow deployment agent to use,
      derived from the input CloudFormation parameters.
   7. EC2 Instance Connect endpoint for the Openflow deployment agent to upgrade
      the deployment when needed.

      - When using BYO-VPC, by default the CloudFormation stack will create an EC2 Instance Connect endpoint. However, this default behavior can be modified. When using the managed VPC option, the CloudFormation stack will always create an EC2 Instance Connect endpoint.
      - The Instance Connect endpoint can be shared across many VPCs.
      - If a deployment is deleted, along with deleting the CloudFormation stack, it will also remove the endpoint. This would block access to other BYO-VPC agents if the endpoint is shared.
      - To add an EC2 Instance Connect endpoint, perform the following steps in your AWS account:
        1. In the left navigation, navigate to **VPC** » **Endpoints**.
        2. Select **Create Endpoint**.
        3. Choose the endpoint type as EC2 Instance Connect Endpoint.
        4. Select a VPC. Leave all the security groups clear (not selected) to use the default VPC security group.
        5. When selecting a subnet, use the same value as Private Subnet 1 in the CloudFormation parameters.
        6. Select **Create**. It takes approximately 5 minutes for the endpoint to be created.
   8. S3 Bucket that stores the Terraform state, logs, and outputs for
      the Openflow Agent
2. The Openflow deployment agent creates the following:

   1. An EKS cluster containing:
   - Node groups
   - Autoscaling groups
   - AWS VPC Container Network Interface (CNI) add-on
   - Amazon Elastic Block Store (EBS) CSI add-on
   1. Secrets manager records for PostgreSQL, OAuth credentials, and so on.
   2. IAM policies and roles for various K8s service accounts to
      retrieve their secrets from AWS Secrets Manager.
   3. K8s components
   - Namespaces
   - Cluster autoscaler
   - EBS CSI expandable storage
   - AWS Load Balancer Controller, which creates the publicly accessible Network Load Balancer
   - Let’s Encrypt certificate issuer
   - Nginx Ingress, configured for Let’s Encrypt
   - Metrics Server
   - Certificate manager from [Jetstack](http://jetstack.io/)
   - [External secrets operator](http://external-secrets.io/)
   - Service accounts for Temporal, deployment service, and OIDC
   - Secrets stores for Temporal, deployment service, and OIDC
   - External secrets for Temporal and deployment service. The external secret for OIDC is created and managed by the runtime operator.
   - PostgreSQL
   - Temporal
   - Self-signed certificate issuer and ingress configuration for communications between runtime nodes
   - Openflow runtime operator
   - Openflow deployment service

By default, all AWS accounts have a quota of five Elastic IP addresses
per region, because public (IPv4) internet addresses are a scarce public
resource. Snowflake strongly recommends that you use Elastic IP
addresses primarily for their ability to remap the address to another
instance in the case of instance failure, and to use DNS hostnames for
all other inter-node communication.

#### Track the installation progress

After the CloudFormation stack moves into the CREATE\_COMPLETE state, the Openflow agent automatically creates the rest of the infrastructure.

There are a few steps that can take 10-15 minutes each, such as:

1. Creating the EKS cluster
2. Installing the EBS CSI add-on to the EKS cluster
3. Creating the RDS PostgreSQL database

Status reporting for the Openflow agent is not available yet. In the meantime, you
can view logs on the Openflow agent to verify whether the BYOC deployment is ready for runtimes. To do this, perform the following steps:

1. In the EC2 instances list, locate the following two instances:

   - openflow-agent-{data-plane-key}: This is the Openflow agent that you will use to manage runtimes
   - {data-plane-key}-mgmt-group: This is a node in the BYOC deployment’s EKS cluster that runs an operator and other core software
2. Right-click on the openflow-agent-{data-plane-key} instance and select **Connect**.
3. Switch from **EC2 Instance Connect** to **Connect using EC2 Instance Connect Endpoint**. Leave the default EC2 Instance Connect Endpoint
   in place.
4. Click **Connect**. A new browser tab or window will appear with a
   command-line interface.
5. Run the following command to tail the installation logs of the Docker image that is configuring your deployment:

   Copy code

   ```
   journalctl -xe -f -n 100 -u docker
   ```
6. Once the installation is complete, you’ll see the following output:

   ```
   {timestamp} - app stack applied successfully
   {timestamp} - All resources applied successfully
   ```

#### Configured AWS permissions

Important

Don’t modify or restrict the IAM roles and policies that Openflow creates, for example by adding conditions to the
deployment agent’s policies or attaching a permissions boundary. Openflow reconciles these resources back to the documented state,
and changes might cause upgrades to fail. The deployment agent must keep running after the deployment is active, so don’t stop it or
remove its permissions between changes. If your organization requires stricter isolation, run Openflow in a dedicated AWS account.

This section lists the AWS permissions configured by Openflow BYOC stack based on the roles.

Note

{key} represents the deployment key that uniquely identifies cloud resources created and managed by Openflow for a particular deployment.

**Administrative user**

`cloudformation` and all of the following permissions.

**IAM Role: openflow-agent-role-{key}**

This role is assumed by the Openflow deployment agent EC2 instance through the instance profile `OpenflowAgentEC2InstanceProfile-{key}`. The following Openflow-managed policies are attached to the role.

Openflow-managed policy: `openflow-agent-ec2-policy-{key}`

Copy code

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:CreateSecurityGroup",
        "ec2:AuthorizeSecurityGroupIngress",
        "ec2:AuthorizeSecurityGroupEgress",
        "ec2:RevokeSecurityGroupIngress",
        "ec2:RevokeSecurityGroupEgress",
        "ec2:DeleteSecurityGroup"
      ],
      "Condition": {
        "StringLike": {
          "aws:ResourceTag/Name": [
            "{key}-*",
            "k8s-traffic-{key}-*",
            "eks-cluster-sg-{key}-*"
          ]
        }
      },
      "Resource": "arn:aws:ec2:{Region}:{Account_ID}:security-group/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:CreateLaunchTemplateVersion",
        "ec2:ModifyLaunchTemplate"
      ],
      "Condition": {
        "StringLike": {
          "aws:ResourceTag/Name": "{key}-*-group"
        }
      },
      "Resource": [
        "arn:aws:ec2:{Region}:{Account_ID}:launch-template/*"
      ]
    }
  ]
}
```

Openflow-managed policy: `openflow-agent-eks-policy-{key}`

Copy code

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "eks:ListTagsForResource",
        "eks:TagResource",
        "eks:UntagResource",
        "eks:UpdateClusterVersion",
        "eks:UpdateNodegroupVersion"
      ],
      "Resource": [
        "arn:aws:eks:{Region}:{Account_ID}:cluster/{key}",
        "arn:aws:eks:{Region}:{Account_ID}:nodegroup/{key}/*",
        "arn:aws:eks:{Region}:{Account_ID}:addon/{key}/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "eks:DescribeAddonVersions"
      ],
      "Resource": "*"
    }
  ]
}
```

Openflow-managed policy: `openflow-agent-iam-policy-{key}`

Copy code

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iam:TagRole",
        "iam:UntagRole"
      ],
      "Resource": [
        "arn:aws:iam::{Account_ID}:role/{key}-*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "iam:ListOpenIDConnectProviderTags",
        "iam:TagOpenIDConnectProvider",
        "iam:UntagOpenIDConnectProvider"
      ],
      "Resource": "arn:aws:iam::{Account_ID}:oidc-provider/oidc.eks.{Region}.amazonaws.com/id/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "iam:CreatePolicy",
        "iam:DeletePolicy",
        "iam:DeletePolicyVersion",
        "iam:GetPolicy",
        "iam:GetPolicyVersion",
        "iam:ListPolicyVersions",
        "iam:CreatePolicyVersion",
        "iam:TagPolicy",
        "iam:UntagPolicy"
      ],
      "Resource": [
        "arn:aws:iam::{Account_ID}:policy/*-role-policy-{key}"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "iam:AttachRolePolicy",
        "iam:CreateRole",
        "iam:UpdateRole",
        "iam:DeleteRole",
        "iam:DeleteRolePolicy",
        "iam:DetachRolePolicy",
        "iam:GetRolePolicy",
        "iam:ListAttachedRolePolicies",
        "iam:ListInstanceProfilesForRole",
        "iam:ListRolePolicies",
        "iam:PutRolePolicy",
        "iam:TagRole",
        "iam:UntagRole",
        "iam:UpdateAssumeRolePolicy"
      ],
      "Resource": [
        "arn:aws:iam::{Account_ID}:role/*-role-{key}",
        "arn:aws:iam::{Account_ID}:role/{key}-*"
      ]
    }
  ]
}
```

Openflow-managed policy: `openflow-agent-misc-policy-{key}`

Copy code

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:TagResource",
        "secretsmanager:UntagResource"
      ],
      "Resource": "arn:aws:secretsmanager:{Region}:{Account_ID}:secret:*-{key}*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter"
      ],
      "Resource": [
        "arn:aws:ssm:{Region}::parameter/aws/service/eks/optimized-ami/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "elasticloadbalancing:DeleteTargetGroup"
      ],
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/elbv2.k8s.aws/cluster": "{key}"
        }
      },
      "Resource": "arn:aws:elasticloadbalancing:{Region}:{Account_ID}:targetgroup/*/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "elasticloadbalancing:DescribeListeners",
        "elasticloadbalancing:DescribeLoadBalancers",
        "elasticloadbalancing:DescribeTags",
        "elasticloadbalancing:DescribeTargetGroups"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "elasticloadbalancing:DeleteLoadBalancer",
        "elasticloadbalancing:SetSecurityGroups"
      ],
      "Resource": "arn:aws:elasticloadbalancing:{Region}:{Account_ID}:loadbalancer/net/runtime-ingress-{key}*"
    }
  ]
}
```

The following inline policies are also attached to the role.

Inline policy: `managed-policy-creation-permission`

Copy code

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iam:CreatePolicy",
        "iam:DeletePolicy",
        "iam:DeletePolicyVersion",
        "iam:GetPolicy",
        "iam:GetPolicyVersion",
        "iam:ListPolicyVersions",
        "iam:CreatePolicyVersion",
        "iam:TagPolicy",
        "iam:UntagPolicy"
      ],
      "Resource": [
        "arn:aws:iam::{Account_ID}:policy/openflow-agent-ec2-policy-{key}",
        "arn:aws:iam::{Account_ID}:policy/openflow-agent-iam-policy-{key}",
        "arn:aws:iam::{Account_ID}:policy/openflow-agent-eks-policy-{key}",
        "arn:aws:iam::{Account_ID}:policy/openflow-agent-misc-policy-{key}"
      ]
    }
  ]
}
```

Inline policy: `OpenflowAgentPolicy`

Copy code

```
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "autoscaling:DescribeTags",
               "ec2:DescribeImages",
               "ec2:DescribeInstances",
               "ec2:DescribeLaunchTemplates",
               "ec2:DescribeLaunchTemplateVersions",
               "ec2:DescribeNetworkInterfaces",
               "ec2:DescribeSecurityGroups",
               "ec2:DescribeSubnets",
               "ec2:DescribeTags",
               "ec2:DescribeVolumes",
               "ec2:DescribeVpcs",
               "ec2:DescribeVpcAttribute",
               "iam:GetRole",
               "iam:GetOpenIDConnectProvider",
               "ec2:RunInstances",
               "ec2:CreateLaunchTemplate",
               "ec2:CreateSecurityGroup",
               "ec2:CreateTags",
               "ec2:DeleteTags"
            ],
            "Resource": "*",
            "Effect": "Allow"
      },
      {
            "Condition": {
               "StringLike": {
                  "aws:ResourceTag/Name": [
                        "{key}-oidc-provider"
                  ]
               }
            },
            "Action": [
               "iam:CreateOpenIDConnectProvider",
               "iam:DeleteOpenIDConnectProvider",
               "iam:TagOpenIDConnectProvider",
               "iam:UpdateOpenIDConnectProviderThumbprint"
            ],
            "Resource": "arn:aws:iam::{Account_ID}:oidc-provider/oidc.eks.{Region}.amazonaws.com/id/*",
            "Effect": "Allow"
      },
      {
            "Action": [
               "iam:CreatePolicy",
               "iam:DeletePolicy",
               "iam:DeletePolicyVersion",
               "iam:GetPolicy",
               "iam:GetPolicyVersion",
               "iam:ListPolicyVersions",
               "iam:CreatePolicyVersion",
               "iam:TagPolicy",
               "iam:UntagPolicy"
            ],
            "Resource": [
               "arn:aws:iam::{Account_ID}:policy/dp-service-role-policy-{key}",
               "arn:aws:iam::{Account_ID}:policy/oauth2-role-policy-{key}",
               "arn:aws:iam::{Account_ID}:policy/temporal-service-role-policy-{key}",
               "arn:aws:iam::{Account_ID}:policy/oidc-service-role-policy-{key}",
               "arn:aws:iam::{Account_ID}:policy/dps-temporal-role-policy-{key}",
               "arn:aws:iam::{Account_ID}:policy/dps-postgres-role-policy-{key}",
               "arn:aws:iam::{Account_ID}:policy/token-refresh-role-policy-{key}"
            ],
            "Effect": "Allow"
      },
      {
            "Action": [
               "iam:AttachRolePolicy",
               "iam:CreateRole",
               "iam:UpdateRole",
               "iam:DeleteRole",
               "iam:DeleteRolePolicy",
               "iam:DetachRolePolicy",
               "iam:GetRolePolicy",
               "iam:ListAttachedRolePolicies",
               "iam:ListInstanceProfilesForRole",
               "iam:ListRolePolicies",
               "iam:PutRolePolicy",
               "iam:TagRole",
               "iam:UntagRole",
               "iam:UpdateAssumeRolePolicy"
            ],
            "Resource": [
               "arn:aws:iam::{Account_ID}:role/openflow-agent-role-{key}",
               "arn:aws:iam::{Account_ID}:role/{key}-*",
               "arn:aws:iam::{Account_ID}:role/dps-temporal-role-{key}",
               "arn:aws:iam::{Account_ID}:role/dps-postgres-role-{key}",
               "arn:aws:iam::{Account_ID}:role/dp-service-role-{key}",
               "arn:aws:iam::{Account_ID}:role/oauth2-role-{key}",
               "arn:aws:iam::{Account_ID}:role/oidc-service-role-{key}",
               "arn:aws:iam::{Account_ID}:role/token-refresh-role-{key}"
            ],
            "Effect": "Allow"
      },
      {
            "Action": [
               "autoscaling:CreateOrUpdateTags",
               "autoscaling:DeleteTags"
            ],
            "Resource": "arn:aws:autoscaling:{Region}:{Account_ID}:autoScalingGroup:*:autoScalingGroupName/eks-{key}-*",
            "Effect": "Allow"
      },
      {
            "Condition": {
               "StringLike": {
                  "aws:ResourceTag/Name": [
                        "{key}-EC2SecurityGroup-*",
                        "k8s-traffic-{key}-*",
                        "eks-cluster-sg-{key}-*",
                        "{key}-cluster-sg",
                        "{key}-custom-ingress-default-sg"
                  ]
               }
            },
            "Action": [
               "ec2:AuthorizeSecurityGroupEgress",
               "ec2:AuthorizeSecurityGroupIngress",
               "ec2:RevokeSecurityGroupIngress",
               "ec2:RevokeSecurityGroupEgress",
               "ec2:DeleteSecurityGroup",
               "ec2:CreateTags",
               "ec2:DeleteTags",
               "ec2:CreateNetworkInterface",
               "ec2:DeleteNetworkInterface"
            ],
            "Resource": "arn:aws:ec2:{Region}:{Account_ID}:security-group/*",
            "Effect": "Allow"
      },
      {
            "Condition": {
               "StringLike": {
                  "aws:ResourceTag/elbv2.k8s.aws/cluster": "{key}"
               }
            },
            "Action": [
               "ec2:AuthorizeSecurityGroupEgress",
               "ec2:AuthorizeSecurityGroupIngress",
               "ec2:RevokeSecurityGroupEgress",
               "ec2:DeleteSecurityGroup",
               "ec2:CreateTags",
               "ec2:DeleteTags",
               "ec2:CreateNetworkInterface",
               "ec2:DeleteNetworkInterface"
            ],
            "Resource": "arn:aws:ec2:{Region}:{Account_ID}:security-group/*",
            "Effect": "Allow"
      },
      {
            "Action": [
               "ec2:CreateSecurityGroup"
            ],
            "Resource": "arn:aws:ec2:{Region}:{Account_ID}:vpc/{VPC_ID}",
            "Effect": "Allow"
      },
      {
            "Condition": {
               "StringLike": {
                  "ec2:ResourceTag/Name": "openflow-agent-{key}"
               }
            },
            "Action": [
               "ec2:AttachNetworkInterface"
            ],
            "Resource": "arn:aws:ec2:{Region}:{Account_ID}:instance/*",
            "Effect": "Allow"
      },
      {
            "Condition": {
               "StringLike": {
                  "aws:ResourceTag/Name": "{key}-*-group"
               }
            },
            "Action": [
               "ec2:DeleteLaunchTemplate"
            ],
            "Resource": "arn:aws:ec2:{Region}:{Account_ID}:launch-template/*",
            "Effect": "Allow"
      },
      {
            "Action": [
               "eks:CreateCluster",
               "eks:CreateAccessEntry",
               "eks:CreateAddon",
               "eks:CreateNodegroup",
               "eks:DeleteCluster",
               "eks:DescribeCluster",
               "eks:ListClusters",
               "eks:ListNodeGroups",
               "eks:DescribeUpdate",
               "eks:UpdateClusterConfig",
               "eks:TagResource"
            ],
            "Resource": "arn:aws:eks:{Region}:{Account_ID}:cluster/{key}",
            "Effect": "Allow"
      },
      {
            "Action": [
               "eks:DescribeAddon",
               "eks:DescribeAddonVersions",
               "eks:UpdateAddon",
               "eks:DeleteAddon",
               "eks:DescribeUpdate"
            ],
            "Resource": "arn:aws:eks:{Region}:{Account_ID}:addon/{key}/*",
            "Effect": "Allow"
      },
      {
            "Action": [
               "eks:DeleteNodegroup",
               "eks:DescribeNodegroup",
               "eks:ListNodegroups",
               "eks:UpdateNodegroupConfig",
               "eks:TagResource",
               "eks:DescribeUpdate"
            ],
            "Resource": "arn:aws:eks:{Region}:{Account_ID}:nodegroup/{key}/*",
            "Effect": "Allow"
      },
      {
            "Action": [
               "s3:CreateBucket",
               "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::byoc-tf-state-{key}-{Region}",
            "Effect": "Allow"
      },
      {
            "Action": [
               "s3:DeleteObject",
               "s3:GetObject",
               "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::byoc-tf-state-{key}-{Region}/*",
            "Effect": "Allow"
      },
      {
            "Action": [
               "s3:PutBucketPublicAccessBlock",
               "s3:GetBucketPublicAccessBlock",
               "s3:PutBucketPolicy",
               "s3:GetBucketPolicy",
               "s3:DeleteBucketPolicy",
               "s3:PutEncryptionConfiguration",
               "s3:GetEncryptionConfiguration"
            ],
            "Resource": "arn:aws:s3:::byoc-tf-state-{key}-{Region}",
            "Effect": "Allow"
      },
      {
            "Action": [
               "secretsmanager:CreateSecret",
               "secretsmanager:DeleteSecret",
               "secretsmanager:DescribeSecret",
               "secretsmanager:GetResourcePolicy",
               "secretsmanager:GetSecretValue",
               "secretsmanager:PutSecretValue",
               "secretsmanager:UpdateSecretVersionStage",
               "secretsmanager:TagResource",
               "secretsmanager:UntagResource"
            ],
            "Resource": "arn:aws:secretsmanager:{Region}:{Account_ID}:secret:*-{key}*",
            "Effect": "Allow"
      },
      {
            "Condition": {
               "StringLike": {
                  "iam:AWSServiceName": "eks.amazonaws.com"
               }
            },
            "Action": [
               "iam:CreateServiceLinkedRole"
            ],
            "Resource": "arn:aws:iam::*:role/aws-service-role/eks.amazonaws.com/AWSServiceRoleForAmazonEKS",
            "Effect": "Allow"
      },
      {
            "Condition": {
               "StringLike": {
                  "iam:AWSServiceName": "eks-nodegroup.amazonaws.com"
               }
            },
            "Action": [
               "iam:CreateServiceLinkedRole"
            ],
            "Resource": "arn:aws:iam::*:role/aws-service-role/eks-nodegroup.amazonaws.com/AWSServiceRoleForAmazonEKSNodegroup",
            "Effect": "Allow"
      },
      {
            "Action": [
               "eks:AssociateAccessPolicy",
               "eks:ListAssociatedAccessPolicies",
               "eks:DisassociateAccessPolicy"
            ],
            "Resource": "arn:aws:eks:{Region}:{Account_ID}:access-entry/{key}/*",
            "Effect": "Allow"
      },
      {
            "Action": "iam:PassRole",
            "Resource": "*",
            "Effect": "Allow"
      },
      {
            "Action": [
               "iam:TagRole",
               "iam:UntagRole"
            ],
            "Resource": "arn:aws:iam::{Account_ID}:role/{key}-*",
            "Effect": "Allow"
      },
      {
            "Action": [
               "iam:UntagOpenIDConnectProvider"
            ],
            "Resource": "arn:aws:iam::{Account_ID}:oidc-provider/oidc.eks.{Region}.amazonaws.com/id/*",
            "Effect": "Allow"
      },
      {
            "Action": [
               "eks:TagResource",
               "eks:UntagResource",
               "eks:UpdateNodegroupVersion"
            ],
            "Resource": [
               "arn:aws:eks:{Region}:{Account_ID}:cluster/{key}",
               "arn:aws:eks:{Region}:{Account_ID}:nodegroup/{key}/*",
               "arn:aws:eks:{Region}:{Account_ID}:addon/{key}/*"
            ],
            "Effect": "Allow"
      },
      {
            "Condition": {
               "StringLike": {
                  "aws:ResourceTag/Name": "{key}-*-group"
               }
            },
            "Action": [
               "ec2:CreateLaunchTemplateVersion",
               "ec2:ModifyLaunchTemplate"
            ],
            "Resource": "arn:aws:ec2:{Region}:{Account_ID}:launch-template/*",
            "Effect": "Allow"
      },
      {
            "Action": [
               "ssm:GetParameter"
            ],
            "Resource": "arn:aws:ssm:{Region}::parameter/aws/service/eks/optimized-ami/*",
            "Effect": "Allow"
      }
   ]
}
```

**IAM Role: {key}-cluster-ServiceRole**

AWS-managed policies:

- AmazonEKSClusterPolicy
- AmazonEKSVPCResourceController

Copy code

```
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "cloudwatch:PutMetricData"
            ],
            "Effect": "Allow",
            "Resource": "*"
      }
   ]
}
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "ec2:DescribeAccountAttributes",
               "ec2:DescribeAddresses",
               "ec2:DescribeInternetGateways"
            ],
            "Effect": "Allow",
            "Resource": "*"
      }
   ]
}
```

**IAM Role: {key}-addon-vpc-cni-Role**

AWS-managed policies:

- AmazonEKS\_CNI\_Policy

**IAM Role: {key}-eks-role**

AWS-managed policies:

- AmazonEBSCSIDriverPolicy
- AmazonEC2ContainerRegistryReadOnly
- AmazonEKS\_CNI\_Policy
- AmazonEKSWorkerNodePolicy
- AmazonSSMManagedInstanceCore
- AutoScalingFullAccess
- ElasticLoadBalancingFullAccess

Copy code

```
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "ec2:CreateSecurityGroup",
               "ec2:CreateTags"
            ],
            "Effect": "Allow",
            "Resource": [
               "arn:aws:ec2:{Region}:{Account_ID}:security-group/*",
               "arn:aws:ec2:{Region}:{Account_ID}:vpc/{VPC_ID}"
            ],
            "Sid": "CreateOpenflowEKSSecurityGroupAndTags"
      },
      {
            "Action": [
               "ec2:AuthorizeSecurityGroupIngress",
               "ec2:DeleteSecurityGroup"
            ],
            "Condition": {
               "StringLike": {
                  "aws:ResourceTag/Name": "eks-cluster-sg-{key}-*"
               }
            },
            "Effect": "Allow",
            "Resource": [
               "arn:aws:ec2:{Region}:{Account_ID}:security-group/*"
            ],
            "Sid": "OpenflowManageEKSSecurityGroup"
      }
   ]
}
```

Note

{VPC\_ID} represents the identifier of the VPC that was either created by BYOC or used by BYO-VPC.

The following roles are used by Kubernetes service accounts to read their secrets from AWS Secrets Manager. Each role has a single Openflow-managed policy attached whose name matches the role name with a `-policy` suffix (for example, the `oidc-service-role-{key}` role uses the `oidc-service-role-policy-{key}` policy).

**IAM Role: oidc-service-role-{key}**

Openflow-managed policy: `oidc-service-role-policy-{key}`

Copy code

```
{
   "Statement": [
      {
            "Action": [
               "secretsmanager:GetSecretValue",
               "secretsmanager:DescribeSecret",
               "secretsmanager:GetResourcePolicy",
               "secretsmanager:ListSecretVersionIds"
            ],
            "Effect": "Allow",
            "Resource": [
               "arn:aws:secretsmanager:{Region}:{Account_ID}:secret:oidc-{key}*"
            ]
      }
   ],
   "Version": "2012-10-17"
}
```

**IAM Role: dps-postgres-role-{key}**

Openflow-managed policy: `dps-postgres-role-policy-{key}`

Copy code

```
{
   "Statement": [
      {
            "Action": [
               "secretsmanager:GetSecretValue",
               "secretsmanager:DescribeSecret",
               "secretsmanager:GetResourcePolicy",
               "secretsmanager:ListSecretVersionIds"
            ],
            "Effect": "Allow",
            "Resource": [
               "arn:aws:secretsmanager:{Region}:{Account_ID}:secret:postgres_creds-{key}*"
            ]
      }
   ],
   "Version": "2012-10-17"
}
```

**IAM Role: dps-temporal-role-{key}**

Openflow-managed policy: `dps-temporal-role-policy-{key}`

Copy code

```
{
   "Statement": [
      {
            "Action": [
               "secretsmanager:GetSecretValue",
               "secretsmanager:DescribeSecret",
               "secretsmanager:GetResourcePolicy",
               "secretsmanager:ListSecretVersionIds"
            ],
            "Effect": "Allow",
            "Resource": [
               "arn:aws:secretsmanager:{Region}:{Account_ID}:secret:temporal_creds-{key}*"
            ]
      }
   ],
   "Version": "2012-10-17"
}
```

**IAM Role: dp-service-role-{key}**

Openflow-managed policy: `dp-service-role-policy-{key}`

Copy code

```
{
   "Statement": [
      {
            "Action": [
               "secretsmanager:GetSecretValue",
               "secretsmanager:DescribeSecret",
               "secretsmanager:GetResourcePolicy",
               "secretsmanager:ListSecretVersionIds"
            ],
            "Effect": "Allow",
            "Resource": [
               "arn:aws:secretsmanager:{Region}:{Account_ID}:secret:dps_creds-{key}*",
               "arn:aws:secretsmanager:{Region}:{Account_ID}:secret:snowflake-oauth2-{key}*"
            ]
      }
   ],
   "Version": "2012-10-17"
}
```

**IAM Role: oauth2-role-{key}**

Openflow-managed policy: `oauth2-role-policy-{key}`

Copy code

```
{
   "Statement": [
      {
            "Action": [
               "secretsmanager:GetSecretValue",
               "secretsmanager:DescribeSecret",
               "secretsmanager:GetResourcePolicy",
               "secretsmanager:ListSecretVersionIds"
            ],
            "Effect": "Allow",
            "Resource": [
               "arn:aws:secretsmanager:{Region}:{Account_ID}:secret:snowflake-oauth2-{key}*"
            ]
      }
   ],
   "Version": "2012-10-17"
}
```

**IAM Role: token-refresh-role-{key}**

Openflow-managed policy: `token-refresh-role-policy-{key}`

Copy code

```
{
   "Statement": [
      {
            "Action": [
               "secretsmanager:GetSecretValue",
               "secretsmanager:DescribeSecret",
               "secretsmanager:GetResourcePolicy",
               "secretsmanager:ListSecretVersionIds"
            ],
            "Effect": "Allow",
            "Resource": [
               "arn:aws:secretsmanager:{Region}:{Account_ID}:secret:snowflake-oauth2-{key}*"
            ]
      }
   ],
   "Version": "2012-10-17"
}
```

**IAM Role: {key}-nodegroup-NodeInstanceRole**

AWS-managed policies:

- AmazonEBSCSIDriverPolicy
- AmazonEC2ContainerRegistryReadOnly
- AmazonEKS\_CNI\_Policy
- AmazonEKSWorkerNodePolicy
- AmazonSSMManagedInstanceCore
- AutoScalingFullAccess
- ElasticLoadBalancingFullAccess

Copy code

```
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "servicediscovery:CreateService",
               "servicediscovery:DeleteService",
               "servicediscovery:GetService",
               "servicediscovery:GetInstance",
               "servicediscovery:RegisterInstance",
               "servicediscovery:DeregisterInstance",
               "servicediscovery:ListInstances",
               "servicediscovery:ListNamespaces",
               "servicediscovery:ListServices",
               "servicediscovery:GetInstancesHealthStatus",
               "servicediscovery:UpdateInstanceCustomHealthStatus",
               "servicediscovery:GetOperation",
               "route53:GetHealthCheck",
               "route53:CreateHealthCheck",
               "route53:UpdateHealthCheck",
               "route53:ChangeResourceRecordSets",
               "route53:DeleteHealthCheck",
               "appmesh:*"
            ],
            "Effect": "Allow",
            "Resource": "*"
      }
   ]
}
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "autoscaling:DescribeAutoScalingGroups",
               "autoscaling:DescribeAutoScalingInstances",
               "autoscaling:DescribeLaunchConfigurations",
               "autoscaling:DescribeScalingActivities",
               "autoscaling:DescribeTags",
               "ec2:DescribeInstanceTypes",
               "ec2:DescribeLaunchTemplateVersions"
            ],
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "autoscaling:SetDesiredCapacity",
               "autoscaling:TerminateInstanceInAutoScalingGroup",
               "ec2:DescribeImages",
               "ec2:GetInstanceTypesFromInstanceRequirements",
               "eks:DescribeNodegroup"
            ],
            "Effect": "Allow",
            "Resource": "*"
      }
   ]
}
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "iam:CreateServiceLinkedRole"
            ],
            "Condition": {
               "StringEquals": {
                  "iam:AWSServiceName": "elasticloadbalancing.amazonaws.com"
               }
            },
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "ec2:DescribeAccountAttributes",
               "ec2:DescribeAddresses",
               "ec2:DescribeAvailabilityZones",
               "ec2:DescribeInternetGateways",
               "ec2:DescribeVpcs",
               "ec2:DescribeVpcPeeringConnections",
               "ec2:DescribeSubnets",
               "ec2:DescribeSecurityGroups",
               "ec2:DescribeInstances",
               "ec2:DescribeNetworkInterfaces",
               "ec2:DescribeTags",
               "ec2:GetCoipPoolUsage",
               "ec2:DescribeCoipPools",
               "elasticloadbalancing:DescribeLoadBalancers",
               "elasticloadbalancing:DescribeLoadBalancerAttributes",
               "elasticloadbalancing:DescribeListeners",
               "elasticloadbalancing:DescribeListenerCertificates",
               "elasticloadbalancing:DescribeSSLPolicies",
               "elasticloadbalancing:DescribeRules",
               "elasticloadbalancing:DescribeTargetGroups",
               "elasticloadbalancing:DescribeTargetGroupAttributes",
               "elasticloadbalancing:DescribeTargetHealth",
               "elasticloadbalancing:DescribeTags"
            ],
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "cognito-idp:DescribeUserPoolClient",
               "acm:ListCertificates",
               "acm:DescribeCertificate",
               "iam:ListServerCertificates",
               "iam:GetServerCertificate",
               "waf-regional:GetWebACL",
               "waf-regional:GetWebACLForResource",
               "waf-regional:AssociateWebACL",
               "waf-regional:DisassociateWebACL",
               "wafv2:GetWebACL",
               "wafv2:GetWebACLForResource",
               "wafv2:AssociateWebACL",
               "wafv2:DisassociateWebACL",
               "shield:GetSubscriptionState",
               "shield:DescribeProtection",
               "shield:CreateProtection",
               "shield:DeleteProtection"
            ],
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "ec2:AuthorizeSecurityGroupIngress",
               "ec2:RevokeSecurityGroupIngress"
            ],
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "ec2:CreateSecurityGroup"
            ],
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "ec2:CreateTags"
            ],
            "Condition": {
               "Null": {
                  "aws:RequestTag/elbv2.k8s.aws/cluster": "false"
               },
               "StringEquals": {
                  "ec2:CreateAction": "CreateSecurityGroup"
               }
            },
            "Effect": "Allow",
            "Resource": "arn:aws:ec2:*:*:security-group/*"
      },
      {
            "Action": [
               "ec2:CreateTags",
               "ec2:DeleteTags"
            ],
            "Condition": {
               "Null": {
                  "aws:RequestTag/elbv2.k8s.aws/cluster": "true",
                  "aws:ResourceTag/elbv2.k8s.aws/cluster": "false"
               }
            },
            "Effect": "Allow",
            "Resource": "arn:aws:ec2:*:*:security-group/*"
      },
      {
            "Action": [
               "ec2:AuthorizeSecurityGroupIngress",
               "ec2:RevokeSecurityGroupIngress",
               "ec2:DeleteSecurityGroup"
            ],
            "Condition": {
               "Null": {
                  "aws:ResourceTag/elbv2.k8s.aws/cluster": "false"
               }
            },
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "elasticloadbalancing:CreateLoadBalancer",
               "elasticloadbalancing:CreateTargetGroup"
            ],
            "Condition": {
               "Null": {
                  "aws:RequestTag/elbv2.k8s.aws/cluster": "false"
               }
            },
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "elasticloadbalancing:CreateListener",
               "elasticloadbalancing:DeleteListener",
               "elasticloadbalancing:CreateRule",
               "elasticloadbalancing:DeleteRule"
            ],
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "elasticloadbalancing:AddTags",
               "elasticloadbalancing:RemoveTags"
            ],
            "Condition": {
               "Null": {
                  "aws:RequestTag/elbv2.k8s.aws/cluster": "true",
                  "aws:ResourceTag/elbv2.k8s.aws/cluster": "false"
               }
            },
            "Effect": "Allow",
            "Resource": [
               "arn:aws:elasticloadbalancing:*:*:targetgroup/*/*",
               "arn:aws:elasticloadbalancing:*:*:loadbalancer/net/*/*",
               "arn:aws:elasticloadbalancing:*:*:loadbalancer/app/*/*"
            ]
      },
      {
            "Action": [
               "elasticloadbalancing:AddTags",
               "elasticloadbalancing:RemoveTags"
            ],
            "Effect": "Allow",
            "Resource": [
               "arn:aws:elasticloadbalancing:*:*:listener/net/*/*/*",
               "arn:aws:elasticloadbalancing:*:*:listener/app/*/*/*",
               "arn:aws:elasticloadbalancing:*:*:listener-rule/net/*/*/*",
               "arn:aws:elasticloadbalancing:*:*:listener-rule/app/*/*/*"
            ]
      },
      {
            "Action": [
               "elasticloadbalancing:ModifyLoadBalancerAttributes",
               "elasticloadbalancing:SetIpAddressType",
               "elasticloadbalancing:SetSecurityGroups",
               "elasticloadbalancing:SetSubnets",
               "elasticloadbalancing:DeleteLoadBalancer",
               "elasticloadbalancing:ModifyTargetGroup",
               "elasticloadbalancing:ModifyTargetGroupAttributes",
               "elasticloadbalancing:DeleteTargetGroup"
            ],
            "Condition": {
               "Null": {
                  "aws:ResourceTag/elbv2.k8s.aws/cluster": "false"
               }
            },
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "elasticloadbalancing:AddTags"
            ],
            "Condition": {
               "Null": {
                  "aws:RequestTag/elbv2.k8s.aws/cluster": "false"
               },
               "StringEquals": {
                  "elasticloadbalancing:CreateAction": [
                        "CreateTargetGroup",
                        "CreateLoadBalancer"
                  ]
               }
            },
            "Effect": "Allow",
            "Resource": [
               "arn:aws:elasticloadbalancing:*:*:targetgroup/*/*",
               "arn:aws:elasticloadbalancing:*:*:loadbalancer/net/*/*",
               "arn:aws:elasticloadbalancing:*:*:loadbalancer/app/*/*"
            ]
      },
      {
            "Action": [
               "elasticloadbalancing:RegisterTargets",
               "elasticloadbalancing:DeregisterTargets"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:elasticloadbalancing:*:*:targetgroup/*/*"
      },
      {
            "Action": [
               "elasticloadbalancing:SetWebAcl",
               "elasticloadbalancing:ModifyListener",
               "elasticloadbalancing:AddListenerCertificates",
               "elasticloadbalancing:RemoveListenerCertificates",
               "elasticloadbalancing:ModifyRule"
            ],
            "Effect": "Allow",
            "Resource": "*"
      }
   ]
}
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "route53:ChangeResourceRecordSets"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:route53:::hostedzone/*"
      }
   ]
}
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "route53:GetChange"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:route53:::change/*"
      }
   ]
}
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "route53:ListResourceRecordSets",
               "route53:ListHostedZonesByName"
            ],
            "Effect": "Allow",
            "Resource": "*"
      }
   ]
}
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "ec2:CreateSnapshot",
               "ec2:AttachVolume",
               "ec2:DetachVolume",
               "ec2:ModifyVolume",
               "ec2:DescribeAvailabilityZones",
               "ec2:DescribeInstances",
               "ec2:DescribeSnapshots",
               "ec2:DescribeTags",
               "ec2:DescribeVolumes",
               "ec2:DescribeVolumesModifications"
            ],
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "ec2:CreateTags"
            ],
            "Condition": {
               "StringEquals": {
                  "ec2:CreateAction": [
                        "CreateVolume",
                        "CreateSnapshot"
                  ]
               }
            },
            "Effect": "Allow",
            "Resource": [
               "arn:aws:ec2:*:*:volume/*",
               "arn:aws:ec2:*:*:snapshot/*"
            ]
      },
      {
            "Action": [
               "ec2:DeleteTags"
            ],
            "Effect": "Allow",
            "Resource": [
               "arn:aws:ec2:*:*:volume/*",
               "arn:aws:ec2:*:*:snapshot/*"
            ]
      },
      {
            "Action": [
               "ec2:CreateVolume"
            ],
            "Condition": {
               "StringLike": {
                  "aws:RequestTag/ebs.csi.aws.com/cluster": "true"
               }
            },
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "ec2:CreateVolume"
            ],
            "Condition": {
               "StringLike": {
                  "aws:RequestTag/CSIVolumeName": "*"
               }
            },
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "ec2:DeleteVolume"
            ],
            "Condition": {
               "StringLike": {
                  "ec2:ResourceTag/ebs.csi.aws.com/cluster": "true"
               }
            },
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "ec2:DeleteVolume"
            ],
            "Condition": {
               "StringLike": {
                  "ec2:ResourceTag/CSIVolumeName": "*"
               }
            },
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "ec2:DeleteVolume"
            ],
            "Condition": {
               "StringLike": {
                  "ec2:ResourceTag/kubernetes.io/created-for/pvc/name": "*"
               }
            },
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "ec2:DeleteSnapshot"
            ],
            "Condition": {
               "StringLike": {
                  "ec2:ResourceTag/CSIVolumeSnapshotName": "*"
               }
            },
            "Effect": "Allow",
            "Resource": "*"
      },
      {
            "Action": [
               "ec2:DeleteSnapshot"
            ],
            "Condition": {
               "StringLike": {
                  "ec2:ResourceTag/ebs.csi.aws.com/cluster": "true"
               }
            },
            "Effect": "Allow",
            "Resource": "*"
      }
   ]
}
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "route53:ChangeResourceRecordSets"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:route53:::hostedzone/*"
      }
   ]
}
{
   "Version": "2012-10-17",
   "Statement": [
      {
            "Action": [
               "route53:ListHostedZones",
               "route53:ListResourceRecordSets",
               "route53:ListTagsForResource"
            ],
            "Effect": "Allow",
            "Resource": "*"
      }
   ]
}
```
