# Set up PrivateLink UI access in Openflow - Snowflake Deployments

Feature — Generally Available

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), with some exceptions. They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

This topic explains how to configure access to the Snowflake Openflow Runtime UI using private connectivity.

Important

This is an optional task. If you will be accessing the Openflow Runtime UI using public connectivity,
you can skip this task.

To configure access to the Snowflake Openflow Runtime UI using private connectivity, complete the following tasks:

1. [Retrieve PrivateLink values](#label-openflow-spcs-configure-pr-ui-retrieve-values)
2. Configure private connectivity for your cloud platform, including the Openflow UI DNS record:
   - [Configure AWS PrivateLink](#label-openflow-spcs-configure-pr-ui-aws)
   - [Configure Azure Private Link](#label-openflow-spcs-configure-pr-ui-azure)
3. [Create the deployment](#label-openflow-spcs-configure-pr-ui-create-deployment) with the **PrivateLink** option enabled.
4. [Add the Runtime UI DNS record](#label-openflow-spcs-configure-pr-ui-runtime-dns)

## Prerequisites

Before configuring private link for the Openflow Runtime UI, enable private connectivity for your account:

- On AWS, enable AWS PrivateLink as described in [AWS PrivateLink and Snowflake](/user-guide/admin-security-privatelink).
- On Azure, enable Azure Private Link as described in [Azure Private Link and Snowflake](/user-guide/privatelink-azure).

This topic covers AWS PrivateLink and Azure Private Link.

## Configure PrivateLink for Openflow Runtime UI access

Retrieve the PrivateLink values for your account, and then complete the steps for your cloud platform.

### Retrieve PrivateLink values

1. As a user with the ACCOUNTADMIN role, execute:

   Copy code

   ```
   SELECT SYSTEM$GET_PRIVATELINK_CONFIG();
   ```
2. From the output, identify and save the values for the following keys:

   - `openflow-privatelink-url`: The URL for accessing the Openflow UI over private connectivity, in the form
     `<org>-<account>.openflow.<shard-id>.privatelink.snowflakecomputing.com`.
   - On AWS: `privatelink-vpce-id`
   - On Azure: `privatelink-pls-id`

### Configure AWS PrivateLink

1. Create a VPC endpoint with parameters:

   Note

   If the Snowflake account where you plan to create your Openflow deployment
   had previously configured PrivateLink for Snowsight,
   use the existing AWS VPC endpoint and add the additional Openflow DNS records to your Route 53.

   - Type: `PrivateLink Ready partner services`
   - Service name: `privatelink-vpce-id` value obtained in [Retrieve PrivateLink values](#label-openflow-spcs-configure-pr-ui-retrieve-values).
   - VPC: The VPC where your Openflow deployment will be running. Select this VPC by its VPC ID (`vpc-<id>`).
   - Subnets: Select two availability zones and private subnets where your Openflow deployment will run.

   Note

   `privatelink-vpce-id` is the service name of Snowflake’s VPC endpoint service.
   The value has the form `com.amazonaws.vpce.<region>.vpce-svc-<id>`.
   Enter this value in the service name field when you create the VPC endpoint.
   Your VPC ID (`vpc-<id>`) identifies the VPC where the deployment runs.
   AWS assigns a separate VPC endpoint ID (`vpce-<id>`) to the endpoint after you create it.
2. Set up a Route 53 private hosted zone for Openflow UI with the following parameters:

   - Domain: `privatelink.snowflakecomputing.com`
   - Type: `Private hosted zone`
   - Select the region and VPC where your Openflow deployment will run.
3. Set up a Route 53 private hosted zone for Runtime UI with the following parameters:

   - Domain: `privatelink.snowflake.app`
   - Type: `Private hosted zone`
   - Select the region and VPC where your Openflow deployment will run.
4. Add a CNAME record for the Openflow UI:

   - Record name: `openflow-privatelink-url` value obtained in [Retrieve PrivateLink values](#label-openflow-spcs-configure-pr-ui-retrieve-values)
   - Record type: `CNAME`
   - Value: DNS name of your VPC endpoint
5. Confirm that your DNS settings resolve the Openflow UI URL, and that you can connect to the Openflow UI
   using this URL from your browser.
6. Create the deployment, and then add the Runtime UI record as described in
   [Add the Runtime UI DNS record](#label-openflow-spcs-configure-pr-ui-runtime-dns).

### Configure Azure Private Link

1. Create a private endpoint in the virtual network (VNet) where your Openflow deployment will run.
   For **Connection method**, select **Connect to an Azure resource by resource ID or alias**, and enter the
   `privatelink-pls-id` value obtained in [Retrieve PrivateLink values](#label-openflow-spcs-configure-pr-ui-retrieve-values).
   The endpoint shows a **Connection state** of **Pending** until you authorize it by calling
   [SYSTEM$AUTHORIZE\_PRIVATELINK](/sql-reference/functions/system_authorize_privatelink) in your Snowflake account.
   For the full procedure, see [Procedure](/user-guide/privatelink-azure#label-azure-pl-config-procedure).
2. After you authorize the endpoint by calling SYSTEM$AUTHORIZE\_PRIVATELINK and the private endpoint displays a
   **Connection state** value of **Approved**, copy the **Private IP address** from the endpoint’s network interface.
3. Create Azure Private DNS zones for the Openflow UI and Runtime UI hostnames:

   - Openflow UI: `privatelink.snowflakecomputing.com`
   - Runtime UI: `privatelink.snowflake.app`

   If a zone with the same name already exists, reuse it. For example, if you configured Azure Private Link for your
   Snowflake account, you likely already have a `privatelink.snowflakecomputing.com` zone.
4. In the `privatelink.snowflakecomputing.com` zone, add an A record that points to the private IP address of your
   private endpoint. Use the `openflow-privatelink-url` value obtained in
   [Retrieve PrivateLink values](#label-openflow-spcs-configure-pr-ui-retrieve-values), without the `.privatelink.snowflakecomputing.com` suffix,
   as the record name. For example, `<org>-<account>.openflow.<shard-id>`.
5. Link both Private DNS zones to the VNet where your Openflow deployment will run. A Private DNS zone only resolves
   names for VNets that are linked to it. If you use on-premises DNS forwarding, also forward both zones.
6. Confirm that you can connect to the Openflow UI using this URL from your browser.
7. Create the deployment, and then add the Runtime UI record as described in
   [Add the Runtime UI DNS record](#label-openflow-spcs-configure-pr-ui-runtime-dns).

### Create the deployment

Create the deployment as described in [Set up Openflow - Snowflake Deployment: Create deployment](/user-guide/data-integration/openflow/setup-openflow-spcs-deployment).
When you create the deployment, ensure the **PrivateLink** option is enabled. You can’t enable this option after the
deployment is created.

### Add the Runtime UI DNS record

Each Openflow - Snowflake Deployment has its own Runtime UI hostname. The hostname includes an ingress index that Snowflake assigns when you
create the deployment, so you can add the Runtime UI DNS record only after the deployment exists.

1. In the Openflow UI, open a runtime in the deployment. The runtime URL begins with
   `ofN--org-account`, where *N* is the ingress index
   (a number from 1 to 999). For example, `of2--<org>-<account>`.

   Deployments created before Snowflake began assigning ingress indexes use `of--<org>-<account>` with no number.
   The same steps apply to these deployments: use the hostname exactly as it appears in the runtime URL.

   If the deployment doesn’t have a runtime yet, create one first. The runtime URL is available even before you add
   the Runtime UI DNS record, although the page won’t load over private connectivity until the record exists.
2. Construct the private Runtime UI hostname:
   `ofN--org-account.spcs.shard_id.privatelink.snowflake.app`.
   Use the same shard ID that appears in your `openflow-privatelink-url` value.
3. Add the DNS record for this hostname:

   - On AWS, in the `privatelink.snowflake.app` Route 53 private hosted zone, add a `CNAME` record. Use the Runtime UI
     hostname as the record name and the DNS name of your VPC endpoint as the value.
   - On Azure, in the `privatelink.snowflake.app` Private DNS zone, add an A record that points to the private IP address
     of your private endpoint. Use the hostname without the `.privatelink.snowflake.app` suffix as the record name.
     For example, `ofN--org-account.spcs.shard_id`.

   You don’t need a wildcard record. All runtimes in a deployment share the deployment’s Runtime UI hostname and are
   distinguished by URL path.

   If you create another deployment in the same account, it has a different ingress index and hostname. Repeat this
   task for each deployment.
4. Confirm that you can connect to the Runtime UI using this hostname from your browser.
