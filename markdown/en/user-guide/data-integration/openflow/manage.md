# Manage Openflow

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

This topic covers the following management tasks. For tasks that apply only to BYOC deployments, see
[Manage Openflow BYOC deployments](/user-guide/data-integration/openflow/manage-byoc).

- [Back up flow definitions and protect runtime state](#back-up-flow-definitions-and-protect-runtime-state)
- [Effect of Snowflake account suspension on Openflow Snowflake Deployments](#effect-of-snowflake-account-suspension-on-openflow-snowflake-deployments)
- [Runtime availability and autoscaling behavior](#runtime-availability-and-autoscaling-behavior)
- [Delete a deployment](#delete-a-deployment)
- [Upgrade a deployment](#upgrade-a-deployment)
- [Upgrade a runtime](#upgrade-a-runtime)
- [Upgrade a connector](#upgrade-a-connector)

## Back up flow definitions and protect runtime state

Warning

Flow definitions and runtime-local state (including processor configuration and Apache NiFi flow state held on the runtime) live on **Openflow runtime storage**, not in Snowflake tables. If you remove, replace, or manually tear down that infrastructure **without** exporting your flows first, that data can be **lost permanently**. Snowflake does not provide Time Travel or Fail-safe for this storage.

Before you delete a deployment, delete or recreate a runtime, or manually remove underlying Snowpark Container Services resources or compute tied to Openflow, **export** your flows from the canvas. Right-click the **process group** » **Version** » **Export** (or use the equivalent command your canvas shows).

**Routine upgrades** through the supported Openflow UI ([Upgrade a deployment](#label-update-a-deployment) and [Upgrade a runtime](#label-openflow-upgrading-a-runtime)) are different from destructive removal. You should still export flows regularly as a best practice.

Warning

Never run [DROP ROLE](/sql-reference/sql/drop-role) for a role that provisions or owns Openflow objects until you transfer ownership to a role you intend to keep. Dropping the provisioning role removes the compute cluster’s authorization context. The Snowpark Container Services (SPCS) control plane then marks the cluster as orphaned, and orphan cleanup later removes it permanently along with its container volumes. Those volumes hold your flow definitions, processor state (such as CDC offsets), and FlowFile content. This state isn’t stored in Snowflake tables or stages, and you can’t recover it.

Before you drop or recreate the role, transfer ownership of the objects it owns by using [GRANT OWNERSHIP](/sql-reference/sql/grant-ownership) with the `COPY CURRENT GRANTS` clause. For example: `GRANT OWNERSHIP ON ALL SERVICES IN SCHEMA <db>.<schema> TO ROLE <new_role> COPY CURRENT GRANTS;`

## Effect of Snowflake account suspension on Openflow Snowflake Deployments

Snowflake organizations and accounts can be suspended for a variety of reasons including non-payment, billing issues, and trial expiration. When an account is suspended, the Openflow - Snowflake Deployment is decommissioned and cannot be recovered.

Check the **Deployments** tab in the Openflow UI. If a deployment shows **Not Reporting** after the account is reactivated, the deployment, its runtimes, and their connectors can’t be recovered.

To continue using Openflow, [create a new deployment](/user-guide/data-integration/openflow/setup-openflow-spcs-deployment).

## Runtime availability and autoscaling behavior

Openflow runtime nodes are not strictly always-on, single-host processes.
Each runtime is a Kubernetes workload that the cluster can reschedule onto
a different compute host. When that happens, the runtime briefly restarts
while a new pod becomes ready. Plan your flows to tolerate short
interruptions rather than assuming the runtime stays on the same host
indefinitely.

Restarts you observe outside of an upgrade window are typically caused
by cluster rebalancing or by host-level events on the underlying compute.
For restart behavior specific to BYOC deployments, see
[BYOC runtime restarts](/user-guide/data-integration/openflow/manage-byoc#label-openflow-byoc-runtime-restarts).

For Openflow Snowflake deployments running on
[Snowpark Container Services](/developer-guide/snowpark-container-services/overview)
(SPCS), runtimes can also be affected briefly by the scheduled SPCS
[maintenance window](/developer-guide/snowpark-container-services/working-with-compute-pool#label-spcs-working-with-compute-pool-maintenance-window).

### Causes of runtime restarts

Runtime or deployment upgrades
:   When the owner of a deployment runs an upgrade, the affected runtime
    restarts to pick up the new version. See
    [Upgrade a runtime](#label-openflow-upgrading-a-runtime) and
    [Upgrade a deployment](#label-update-a-deployment).

Cluster rebalancing and autoscaling
:   Openflow scales the underlying compute up and down based on demand.
    During scale-in,
    node-drain, or rebalancing events, the cluster can reschedule a runtime
    pod from one node to another so that the cluster continues to run
    efficiently.

### What to expect during a restart

- Openflow runtimes and connectors maintain data integrity across
  restarts. In-flight data held in the runtime’s persistent storage is
  preserved, and the flow resumes after the new pod is ready.
- Expect a short service interruption while the new pod starts and
  reattaches its storage.
- Diagnostic output may report
  `LAST_REQUESTED_RESTART_REASON: "nifi.properties changed"` after a
  reschedule, even when no NiFi configuration was modified. The runtime
  operator reconciles the underlying StatefulSet whenever the pod
  identity or node assignment changes, so this message can reflect a
  reschedule rather than an actual configuration change.

### Design flows for resilience

Because brief runtime interruptions are expected, design your flows to
recover automatically:

- Configure source and destination connectors to checkpoint progress so
  that processing resumes from the last committed position after a
  restart.
- For streaming sources such as
  [Kafka](/user-guide/data-integration/openflow/connectors/kafka/about)
  or [Kinesis](/user-guide/data-integration/openflow/connectors/kinesis/about),
  rely on consumer-group offsets or sequence numbers rather than
  in-memory state on the runtime.
- [Monitor your runtimes](/user-guide/data-integration/openflow/monitor)
  so that you’re notified if a restart doesn’t recover on its own within
  the expected window.
- Choose your caching strategy with restarts in mind. A local, in-memory
  cache is cleared when a runtime node restarts, and Openflow’s locally
  persisted caches are managed per runtime node rather than shared across
  the cluster. If your flow depends on cache state surviving restarts or
  being shared across nodes, use an external cache service such as Redis.

## Delete a deployment

Deleting a deployment removes its deployment-level configuration. For Snowflake deployments,
deletion also removes the management compute pool. You must delete all runtimes first for a gen 1
deployment. For a gen 2 deployment, **Delete** in the UI terminates the deployment together with its
runtimes and connectors, as `TERMINATE CASCADE` does in
[SQL](/sql-reference/sql/alter-openflow-deployment). If the deployment, or any of its runtimes or
connectors, is in a status that doesn’t allow termination, **Delete** fails. Any data or objects
already integrated into Snowflake aren’t affected.

For BYOC deployments, first complete
[Remove BYOC infrastructure in AWS](/user-guide/data-integration/openflow/manage-byoc#label-openflow-byoc-remove-infrastructure),
then return here to remove the deployment from Openflow.

Warning

Deleting a deployment can’t be undone. Before deleting runtimes, or before deleting a gen 2
deployment that cascades to its runtimes, follow the guidance in
[Back up flow definitions and protect runtime state](#back-up-flow-definitions-and-protect-runtime-state).
Before deleting the deployment, make sure you no longer need the deployment configuration, and that
all runtimes have been deleted and dropped or, for a gen 2 deployment, that you’re ready to
terminate them with a cascade.

### Remove the deployment from Openflow

Gen 1 deployments must use the UI. Gen 2 deployments can use either the UI or SQL.

#### From the UI

For either generation, start from Snowsight:

1. In the navigation menu, select **Ingestion** » **Openflow**.
2. Select **Launch Openflow**.
3. Select the **Deployments** tab.
4. In the row of the deployment you want to delete, select the More options icon.
5. Select **Delete**. For a gen 2 deployment, this terminates the deployment together with its
   runtimes and connectors.
6. In the confirmation dialog, type `delete` to confirm deletion.
7. Click **Delete deployment**.
8. For a gen 2 deployment, **Delete** only terminates the deployment. When its status is
   `TERMINATED`, select the More options icon in its row again, and then select **Drop**. This removes
   the deployment record, together with the records for its runtimes and connectors if they remain.

#### Using SQL (gen 2 only)

For a gen 2 deployment, you can use SQL instead of the UI steps above.

1. Terminate the deployment:

   Copy code

   ```
   ALTER OPENFLOW DEPLOYMENT my_deployment TERMINATE;
   ```

   If the deployment still contains runtimes, `TERMINATE` fails. To terminate the deployment
   together with all of its runtimes and connectors in one statement, use `TERMINATE CASCADE`
   instead. This works for both Snowflake and BYOC deployments:

   Copy code

   ```
   ALTER OPENFLOW DEPLOYMENT my_deployment TERMINATE CASCADE;
   ```
2. Use [DESCRIBE OPENFLOW DEPLOYMENT](/sql-reference/sql/desc-openflow-deployment) to check the
   deployment’s status. Wait until the status is `TERMINATED` before continuing.
3. Remove the terminated deployment record. If you used `TERMINATE CASCADE`, run `DROP ... CASCADE`.
   Otherwise, run `DROP`.

   Copy code

   ```
   DROP OPENFLOW DEPLOYMENT my_deployment;
   ```

   `DROP` without `CASCADE` removes only the deployment record. `DROP ... CASCADE` also removes the
   records for the deployment’s runtimes and connectors. It works whenever every runtime and
   connector is already `TERMINATED`, however they were terminated:

   Copy code

   ```
   DROP OPENFLOW DEPLOYMENT my_deployment CASCADE;
   ```

## Upgrade a deployment

A deployment includes several components: the agent, deployment service, deployment UI,
runtime gateway, and runtime operator. For details on what’s included in each release, see
[Openflow version history](/user-guide/data-integration/openflow/version-history).

**Snowflake deployments** are upgraded automatically by Snowflake on a rolling basis. If your
deployment is on an older version, it’s upgraded to the latest version automatically;
you don’t need to initiate the upgrade yourself. Once a deployment has been upgraded to a
recent version, it continues to receive automatic upgrades going forward.

**BYOC deployments** aren’t upgraded automatically. You determine upgrade timing and
frequency. For the steps, see
[Upgrade a BYOC deployment](/user-guide/data-integration/openflow/manage-byoc#label-openflow-byoc-upgrade-deployment).

## Upgrade a runtime

Snowflake periodically releases runtime updates that introduce new Openflow processors, newer versions of
existing processors, or new runtime functionality. When updates are available, an indicator
appears next to the runtime name in the UI. For details on what’s included in each release, see
[Openflow version history](/user-guide/data-integration/openflow/version-history).

Note

Only the owner of a deployment can perform an upgrade.

1. Sign in to [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in).
2. In the navigation menu, select **Ingestion** » **Openflow**.
3. Select **Launch Openflow**.
4. Select the **Runtimes** tab.
5. Look for the upgrade arrow to the left of the runtime name. This indicates an upgrade is available.
   [![Runtimes tab showing the upgrade arrow indicator next to a runtime name](/static/images/openflow/upgrade-available-runtime.png)](/static/images/openflow/upgrade-available-runtime.png)
6. Select [![Three vertical dots indicating more options](/static/images/icons/vertical-more-icon.png)](/static/images/icons/vertical-more-icon.png) next to the runtime » **Upgrade**.

## Upgrade a connector

Connector updates are made available by Snowflake when functionality is added,
processing logic is improved, or new processor versions are used, for example, to add support for a new source API version.

Note

This section describes upgrading **gen 1** connectors on the runtime canvas. For gen 2 connectors,
see [Manage the gen 2 Openflow connector lifecycle](/user-guide/data-integration/openflow/gen2/manage-connector-lifecycle).

When connector updates are available, you will see an **Upgrade** icon in your process group on the canvas.

Note

You can only upgrade connectors after you have [upgraded their runtime](#label-openflow-upgrading-a-runtime).

If the connector process group has local changes, Openflow analyzes whether it can retain those changes while applying
the connector update. Review the rebase analysis before you apply the update. If the analysis identifies a conflicting
or unsupported local change, the update is blocked. Resolve or revert the change, then retry the connector update.

To upgrade a connector, do the following:

1. In the navigation menu, select **Ingestion** » **Openflow**.
2. Select **Launch Openflow**.
3. Select the **Runtimes** tab.
4. Select the runtime name, or select **View Canvas** in the **More Options** menu to navigate to the canvas.
5. Find the processor groups with a red upgrade arrow next to their names. For each of these groups, change the version:
   1. Recommended: Check to see whether the parameter uses a custom value for the Parameter context. If so, make a note of the custom value. You will need to reapply it after the upgrade.

      1. Right-click the process group and select **Parameters**.
      2. Select **Parameters** in the Parameter Contexts list.
      3. Select the **Inheritance** tab, and check if it uses custom values. If so, make a note of the custom values.
   2. Right-click the group and select **Version** » **Change Version**.
   3. Select the latest available version and select **Change**.
   4. Confirm that the connector was upgraded to the latest version. The upgraded version should show a green check mark.
   5. Confirm that all processors in the connector’s process group are running. If not, start them.

      You can also validate the version by hovering over the speech bubble at the bottom right of the process group.
   6. If you noted a custom parameter value in step 4, reapply the custom value. For more information, see [Openflow connectors](/user-guide/data-integration/openflow/connectors/about-openflow-connectors).

### Configure Snowflake Connector Flow Registry

Important

Early preview releases of Openflow did not configure a runtime for connector upgrades.
If you don’t see the Version option when right clicking on a process group, you
have to configure the Snowflake Connector Flow Registry and manually enable version control for existing connectors.

To configure the Snowflake Connector Flow Registry, do the following:

1. Navigate to the canvas.
2. Click on the menu in the top right corner and select **Controller Settings**.
3. Switch to the **Registry Clients** tab.
4. Click the **+** icon to add a new Registry Client.
5. Select the [ConnectorFlowRegistryClient](/user-guide/data-integration/openflow/registry-clients/connectorflowregistryclient) and select **Add**.
6. Click **More Options** for the **ConnectorFlowRegistryClient** row and select **Edit**.
7. Enter `/nifi/configuration_resources/connector_flow_registry` as the value
   for **Storage Location** and select **Apply**.

After configuring the Snowflake Connector Flow Registry you can now enable version control for your existing connectors.

To enable version control for existing connectors, do the following:

1. Navigate to the canvas and locate the process group where you want to add version control.
2. Right click on the process group and select **Version** » **Set Version**.
3. In the **Set Version** dialog, choose the flow that matches your process group.

   For example, choose **sqlserver** if you are using the SQL Server connector.

   Note that flow names do not exactly match the connector name.
4. Select the latest version and then select **Set version** to enable version control.
5. From the canvas, right click on the process group again and select **Version** » **Revert Local Changes**
   to apply the latest connector version.
6. Review the list of changes and select **Revert**.
7. Confirm that your connector was upgraded to the latest version which should now show a green check mark.
   You can also validate the version by hovering over the speech bubble at the bottom right of the process group.
