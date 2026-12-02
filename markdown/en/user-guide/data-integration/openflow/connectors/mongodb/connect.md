# Connect to MongoDB

[Preview Feature](https://www.snowflake.com/en/legal/optional-offerings/offering-specific-terms/preview-terms-of-service/)

Snowflake connectors are supported in every region where Snowflake Openflow is available.

[Openflow Snowflake deployments](/user-guide/data-integration/openflow/about-spcs) are available to all accounts in AWS, Azure, and GCP Commercial Regions.

[Snowflake Openflow on BYOC deployments](/user-guide/data-integration/openflow/about-byoc) are available to all accounts in AWS Commercial Regions only ([Commercial regions](/user-guide/intro-regions#label-na-general-regions)).

This topic describes how to configure the source MongoDB database and the target
Snowflake account for the Openflow Connector for MongoDB.

## Set up the source MongoDB database

The connector requires a MongoDB deployment running as either a Replica Set or a
Sharded Cluster. This architecture ensures high availability and enables the use
of Change Streams, which the connector uses to track and sync data changes in
real time.

To configure the MongoDB environment, perform the following steps:

1. Configure a basic Replica Set.

   Ensure all nodes have the same `replSetName` in their `mongod.conf` as shown in the following example:

   Copy code

   ```
   replication:
     replSetName: "myReplicaSet"
   ```
2. Initialize the replica set.

   Run this command in the `mongosh` console. In this example, the replica set
   consists of two nodes:

   Copy code

   ```
   rs.initiate({
     _id: "myReplicaSet",
     members: [
       {
         _id: 0,
         host: "10.11.98.246:27017",
       },
       {
         _id: 1,
         host: "10.11.104.58:27017",
       },
     ],
   });
   ```
3. Create a dedicated database user.

   The connector opens a cluster-level Change Stream, which requires the
   `readAnyDatabase` role on the `admin` database. Create the user with the
   following role by running the following command in the `mongosh` console:

   Copy code

   ```
   use admin
   db.createUser(
     {
    user: "openflowUser",
    pwd: "yourSecurePassword",
    roles: [
      {
        role: "readAnyDatabase",
        db: "admin"
      }
    ]
     }
   );
   ```

   Note

   The `readAnyDatabase` role is required because the connector currently monitors
   change events at the cluster level. Database-scoped Change Stream support, which
   would allow a narrower `read` role on a specific database, is not currently supported.

   When configuring the connector, set **MongoDB Authentication Source** to `admin`.
   For more information, see [MongoDB source parameters](setup#label-mongodb-source-parameters).
4. [Set the oplog retention period](#label-mongodb-oplog-retention).

### Set the oplog retention period

Snowflake recommends retaining at least 72 hours of oplog at your peak change rate. Use
time-based retention so you can recover from an interruption, such as a paused connector or
a network outage, without a full reload. If MongoDB removes oplog entries before the
connector reads them, the affected collections require a full reload. A longer retention
period uses more storage.

For self-managed MongoDB, configure [storage.oplogMinRetentionHours](https://www.mongodb.com/docs/manual/reference/configuration-options/#mongodb-setting-storage.oplogMinRetentionHours)
on each data-bearing replica set member. For MongoDB Atlas, see
[Set Minimum Oplog Window](https://www.mongodb.com/docs/atlas/cluster-additional-settings/#set-minimum-oplog-window).

## Set up the target Snowflake account

As an Openflow administrator, perform the following tasks for this connector. With the
default `SNOWFLAKE_MANAGED` authentication strategy, the runtime’s execute-as role is the identity
the connector uses to access Snowflake, so you grant these privileges to that role.

Note

If you’re deploying the connector in Openflow - BYOC Deployments and using the `KEY_PAIR` authentication
strategy instead of the recommended `SNOWFLAKE_MANAGED`, you’ll also grant this same execute-as
role to a service user rather than relying on the runtime’s managed token. See
[Set up key-pair authentication for Openflow - BYOC Deployments](/user-guide/data-integration/openflow/setup-openflow-byoc-key-pair-auth)
to create the service user.

1. Create a new destination database for the replicated data, and grant the execute-as role
   [USAGE and CREATE SCHEMA](/user-guide/security-access-control-privileges#label-database-privileges) on it. Keep this database separate from
   the database that holds your Openflow infrastructure objects, such as the runtime, connector,
   and secrets.

   Using a dedicated destination database for each connector is safest because the connector
   creates destination schemas and tables based on the source schema and table names. Multiple
   connectors can use the same destination database, but you must prevent name collisions. To
   change how destination schemas are named, for example to replicate several source databases
   into one destination database, set the **Destination Schema Pattern** parameter (gen 1) or
   the **Destination Schema Strategy** parameter (gen 2) before the connector starts ingesting
   data. You can’t change it afterward.

   Copy code

   ```
   CREATE DATABASE IF NOT EXISTS <destination_database>;

   GRANT USAGE ON DATABASE <destination_database> TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
   GRANT CREATE SCHEMA ON DATABASE <destination_database> TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
   ```

   If your source has a schema named `public` and you use case-insensitive object identifier
   resolution, the connector maps it to the existing `PUBLIC` schema. Grant the execute-as role
   privileges on `PUBLIC`, and make sure there are no tables in it whose names match source tables:

   Copy code

   ```
   GRANT USAGE, CREATE TABLE, CREATE STREAM ON SCHEMA <destination_database>.PUBLIC
     TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
   ```
2. Designate a warehouse for the connector to use, and grant the execute-as role **USAGE** and
   **OPERATE** on it. Start with the `XSMALL` warehouse size, then experiment with size depending
   on the number of tables being replicated and the amount of data transferred. Large table
   numbers typically scale better with
   [multi-cluster warehouses](/user-guide/warehouses-multicluster) rather than the warehouse size.

   Copy code

   ```
   CREATE WAREHOUSE <ingest_warehouse>
     WITH
       WAREHOUSE_SIZE = 'XSMALL'
       AUTO_SUSPEND = 300
       AUTO_RESUME = TRUE;

   GRANT USAGE, OPERATE ON WAREHOUSE <ingest_warehouse> TO ROLE OPENFLOW_<RUNTIME_NAME>_EXECUTE_AS_RL;
   ```
3. **Snowflake deployments only:** Make sure this connector’s source host and port are permitted
   by a network rule that your runtime’s external access integration (EAI) allows.

   The EAI itself belongs to the runtime, not to this connector. You create it once, attach it to
   the runtime, and grant the execute-as role `USAGE` on it. For those steps, see
   [Creating network rules and external access integrations](/user-guide/data-integration/openflow/setup-openflow-spcs-create-rr#label-create-network-rules-and-external-access-integrations).
   What is specific to this connector is getting its source host into a rule that the EAI references.

   The rule takes the source’s host and port as a single value, such as `db.example.com:<port>`.
   That’s the host and port from the connector’s connection URL, without the `jdbc:` scheme, the
   driver name, or the database path.

   BYOC deployments handle outbound connectivity in the cloud environment and don’t use EAIs or
   network rules.

## Next steps

After setting up the source MongoDB database and the target Snowflake account,
[Set up the connector](/user-guide/data-integration/openflow/connectors/mongodb/setup).
