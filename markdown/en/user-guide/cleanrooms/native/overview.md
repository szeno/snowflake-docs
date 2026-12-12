# Native availability of Snowflake Data Clean Rooms

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Native availability of Snowflake Data Clean Rooms makes it easier to create and manage multi-party collaboration data clean rooms.
With the introduction of native availability, clean room capabilities are part of your Snowflake account by default, with
collaborations and offerings available as Snowflake objects. These objects are managed the same way as other objects such as
databases and warehouses, and access is controlled with standard Snowflake privileges and roles.

This is an improvement over the current distribution model for Snowflake Data Clean Rooms, where each collaborator installs the
clean room native app from the Snowflake Marketplace. With native availability, you use native SQL syntax for account-level
operations, such as creating and joining collaborations, with lower latency.

If you already use the [Collaboration API](/user-guide/cleanrooms/collaboration-api-reference), your existing collaborations keep
working, and a path to upgrade them will be available in the future. A single collaboration can include both accounts that use the
Collaboration API and accounts that use native SQL commands. For more information, see
[Working with Collaboration API accounts](#label-dcr-native-existing-users).

## Native availability documentation

This page is the starting point for the native availability documentation, which also includes the following pages:

- [Get started](/user-guide/cleanrooms/native/getting-started): Walk through creating a collaboration between two accounts,
  from setting up roles to running an analysis and cleaning up.
- [Access control](/user-guide/cleanrooms/native/access-control): Learn how to use privileges and application roles to
  control who can create, join, and work in collaborations.
- [API reference](/user-guide/cleanrooms/native/reference): View the syntax, parameters, and
  access requirements of the SQL commands and collaboration procedures.

## How it works

The collaboration model that you know from the Collaboration API doesn’t change. Collaborations still have an owner, data
providers, and analysis runners, and you still describe collaborations, data offerings, templates, and code specs with YAML
specifications. What changes is how these objects are represented in your account. For more information about collaboration roles,
see [Collaborator roles in Collaboration Data Clean Rooms](/user-guide/cleanrooms/roles).

With native availability of Snowflake Data Clean Rooms, the main building blocks of a collaboration are now available as
Snowflake objects that you create and manage with SQL:

- **Collaborations are account-level objects.** When you create or join a collaboration, Snowflake creates a collaboration object
  in your account with the name that you choose. You use standard commands such as `SHOW COLLABORATIONS`,
  `DESCRIBE COLLABORATION`, `ALTER COLLABORATION`, and `DROP COLLABORATION` to manage it.
- **Each collaboration has its own set of procedures.** Each collaboration appears in your account as an application with the same
  name as the collaboration. You call procedures on that application to work inside the collaboration, such as viewing
  templates, approving requests, or running analyses. For example, to view the templates in the `my_collab` collaboration:

  Copy code

  ```
  CALL my_collab.COLLABORATION.VIEW_TEMPLATES();
  ```
- **Offerings are versioned, schema-level objects.** Data offerings, template offerings, and code offerings live in a database and
  schema that you choose, in the same way as tables and views. Each offering can have multiple versions. Schemas serve the same
  purpose as the [registries](/user-guide/cleanrooms/registries) that the Collaboration API uses to organize resources.
- **Access is controlled with standard Snowflake privileges.** You grant privileges on your account, schemas, and offerings to
  account roles with `GRANT` statements. For more information, see
  [Access control](/user-guide/cleanrooms/native/access-control).
- **Updates are automatic.** New features and fixes reach your account without any action needed from you.

## Key concepts

The following terms are used throughout the native availability documentation:

Collaboration
:   A data clean room in which Snowflake accounts work with shared data without exposing the underlying data to each other.
    A collaboration specification defines who’s in the collaboration, the collaboration role of each collaborator, and which data
    offerings and templates each analysis runner can use. Each collaborator has a collaboration object in their own account, which
    they use to work in the collaboration.

Offering
:   A versioned, reusable resource that you share in collaborations. There are three types of offerings:

    - A *data offering* shares one or more of your tables or views, called *datasets*, with analysis runners.
    - A *template offering* contains a JinjaSQL template that analysis runners can run.
    - A *code offering* contains a code spec that defines custom code, such as Python functions or procedures, for templates to use.

Specification
:   A YAML document that defines a collaboration, an offering, or an analysis. You pass a specification when you create a
    collaboration, create an offering or add a version to it, and run an analysis. For the fields in each type of specification, see
    [Data Clean Rooms Schema Reference](/user-guide/cleanrooms/spec-reference). For the differences in native availability, see
    [Specification changes](#label-dcr-native-spec-changes).

Listing global name
:   The identifier that collaborators use to find and join a collaboration that they’ve been invited to. `SHOW AVAILABLE COLLABORATIONS`
    returns this identifier in the `listing_global_name` column.

## Typical workflow

Here’s what a typical collaboration workflow looks like:

1. **Set up access.** In each account, an administrator grants the privileges needed to create or join collaborations and to create
   offerings.
2. **Create offerings.** Data providers create data offerings for the data that they want to share. Template authors create template
   offerings, and code offerings if their templates use custom code. Each collaborator shares the IDs of their offerings with the
   collaboration owner.
3. **Create the collaboration.** The owner creates the collaboration with a collaboration specification that lists the collaborators,
   their collaboration roles, and the offerings that each analysis runner can use.
4. **Join the collaboration.** Invited collaborators review the collaboration specification and join the collaboration. Data
   providers can share the data offerings requested from them as part of joining, or later, after
   they join the collaboration.
5. **Run analyses.** Analysis runners view the datasets and templates available to them, and then run analyses on those datasets
   with templates or freeform SQL.
6. **Update the collaboration.** Collaborators can add or remove data offerings and templates after the collaboration is created,
   and the owner can edit the collaboration. Changes that affect other collaborators require their approval.
7. **Leave or tear down the collaboration.** Collaborators can leave the collaboration at any time. The owner can tear down the
   collaboration, which terminates it for all collaborators.

To try this workflow with two accounts, see [Get started](/user-guide/cleanrooms/native/getting-started).

## Specification changes

Native availability uses version `3.0.0` of the collaboration, data offering, template, and code specifications. These
specifications use the same fields as the existing [collaboration](/user-guide/cleanrooms/spec-collaboration),
[data offering](/user-guide/cleanrooms/spec-data-offering), [template](/user-guide/cleanrooms/spec-template), and
[code](/user-guide/cleanrooms/spec-code-spec) specifications, with the following changes:

- `api_version` must be `3.0.0`.
- `title` replaces `name`. For offerings, the `title` and `version` fields together form the offering ID.
- In the collaboration specification, `collaborators` replaces `collaborator_identifier_aliases`.

The [analysis specification](/user-guide/cleanrooms/spec-analysis) that you pass to the `RUN` procedure still uses version `2.0.0`. In
its `template` field, you specify a template offering ID.

For all specification schemas, see [Data Clean Rooms Schema Reference](/user-guide/cleanrooms/spec-reference).

## Features in this preview

This preview includes the following features:

- Creating, joining, describing, leaving, and tearing down collaborations.
- Creating data, template, and code offerings; adding and dropping versions; listing and describing offerings; and dropping
  offerings.
- Calling collaboration procedures to view datasets, templates, and code specs; add and remove data offerings and templates; manage
  update requests; edit the collaboration; run analyses and ML jobs; manage configuration settings; and view activity history and
  identity datasets.
- Granting privileges on offerings and application roles on collaborations.
- Collaborating with accounts that use the Collaboration API. For more information, see
  [Working with Collaboration API accounts](#label-dcr-native-existing-users).
- Using the clean rooms UI in Snowsight.

Note

If your account has the Snowflake Data Clean Rooms app installed, the clean rooms UI in Snowsight continues to show only the
collaborations and offerings created with the Collaboration API.

The following features that are available in the Collaboration API aren’t available in this preview:

- Using local data offerings, which let you use your own data in a collaboration without sharing it.
- Activating results to Snowflake accounts.

Native availability isn’t supported in government regions or in Virtual Private Snowflake (VPS) deployments.

## Working with Collaboration API accounts

Accounts that use native availability and accounts that use the Collaboration API can work together in the same collaboration:

- Collaborations created with native SQL commands can include accounts that use the Collaboration API.
- Collaborations created with the Collaboration API can be joined with native SQL commands. To join one, use
  [CREATE COLLABORATION … FROM LISTING](/user-guide/cleanrooms/native/reference#label-dcr-native-create-collaboration) in the
  same way as for any other collaboration.

Within your own account, native SQL commands and collaboration procedures work side by side with Collaboration API procedures,
but they don’t interact:

- Your existing collaborations, registries, and registered resources keep working through the Snowflake Data Clean Rooms app. You
  can’t manage them with native SQL commands, and you can’t use them in collaborations that you create or join with these
  commands.
- You can’t use offerings that you create with native SQL commands in Collaboration API procedures, and you can’t use resources
  that you registered with the Collaboration API in collaborations that you create or join with native SQL commands.

A path to upgrade existing collaborations will be available in the future. Until then, to use native availability, create
new collaborations and offerings with native SQL commands.

## Native equivalents of existing procedures

If you’re familiar with the Collaboration API, you can use the following tables to find the native equivalents of the procedures in the
`SAMOOHA_BY_SNOWFLAKE_LOCAL_DB` database. Account-level operations have native SQL command equivalents, and per-collaboration
operations have collaboration procedure equivalents.

### Native SQL command equivalents

You run native SQL commands in the same way as any other SQL command. The following table shows the native SQL commands that are
equivalent to `SAMOOHA_BY_SNOWFLAKE_LOCAL_DB` procedures:

| `SAMOOHA_BY_SNOWFLAKE_LOCAL_DB` procedure | Native SQL command |
| --- | --- |
| `COLLABORATION.VIEW_COLLABORATIONS` | `SHOW COLLABORATIONS` for collaborations that you created or joined, and `SHOW AVAILABLE COLLABORATIONS` for invitations |
| `COLLABORATION.INITIALIZE` | `CREATE COLLABORATION ... AS`. The owner joins automatically. |
| `COLLABORATION.REVIEW` | `DESCRIBE AVAILABLE COLLABORATION` |
| `COLLABORATION.JOIN` | `CREATE COLLABORATION ... FROM LISTING` |
| `COLLABORATION.LEAVE` | `ALTER COLLABORATION ... LEAVE`, and then `DROP COLLABORATION` after the status is `REMOVED` |
| `COLLABORATION.TEARDOWN` | `ALTER COLLABORATION ... TEARDOWN`, and then `DROP COLLABORATION` after the status is `REMOVED` |
| `COLLABORATION.GET_STATUS` | `DESCRIBE COLLABORATION` for your own status. For the status of all collaborators, call the `GET_COLLABORATORS` procedure. |
| `REGISTRY.REGISTER_DATA_OFFERING` | `CREATE COLLABORATION DATA OFFERING` for the first version, and `ALTER COLLABORATION DATA OFFERING ... ADD VERSION` for later versions |
| `REGISTRY.REGISTER_TEMPLATE` | `CREATE COLLABORATION TEMPLATE OFFERING` for the first version, and `ALTER COLLABORATION TEMPLATE OFFERING ... ADD VERSION` for later versions |
| `REGISTRY.REGISTER_CODE_SPEC` | `CREATE COLLABORATION CODE OFFERING` for the first version, and `ALTER COLLABORATION CODE OFFERING ... ADD VERSION` for later versions |
| `REGISTRY.VIEW_REGISTERED_DATA_OFFERINGS`, `VIEW_REGISTERED_TEMPLATES`, `VIEW_REGISTERED_CODE_SPECS` | `SHOW COLLABORATION ... OFFERINGS`, `SHOW VERSIONS IN COLLABORATION ... OFFERING`, and `DESCRIBE COLLABORATION ... OFFERING` |
| `REGISTRY.CREATE_REGISTRY`, `VIEW_REGISTRIES` | `CREATE SCHEMA` and `SHOW SCHEMAS`. Schemas organize offerings in the same way that registries organize resources. |
| `ADMIN.GRANT_PRIVILEGE_ON_OBJECT_TO_ROLE`, `GRANT_PRIVILEGE_ON_ACCOUNT_TO_ROLE` | `GRANT` statements for privileges and application roles |

Expand

Show lessSee more

### Collaboration procedure equivalents

For operations inside a collaboration, instead of calling
`SAMOOHA_BY_SNOWFLAKE_LOCAL_DB.COLLABORATION.<procedure>('<collaboration_name>', ...)` with the collaboration name as an
argument, you call the procedure directly in the collaboration’s application, in the form
`<collaboration_name>.COLLABORATION.<procedure>(...)`. For example, to list the templates in a collaboration named `my_collab`:

Copy code

```
-- SAMOOHA_BY_SNOWFLAKE_LOCAL_DB procedure
CALL SAMOOHA_BY_SNOWFLAKE_LOCAL_DB.COLLABORATION.VIEW_TEMPLATES('my_collab');

-- Collaboration procedure
CALL my_collab.COLLABORATION.VIEW_TEMPLATES();
```

The following table shows the collaboration procedures that are equivalent to
`SAMOOHA_BY_SNOWFLAKE_LOCAL_DB` procedures but have updated names:

| `SAMOOHA_BY_SNOWFLAKE_LOCAL_DB` procedure | Collaboration procedure |
| --- | --- |
| `COLLABORATION.LINK_DATA_OFFERING` | `ADD_DATA_OFFERING` |
| `COLLABORATION.UNLINK_DATA_OFFERING` | `REMOVE_DATA_OFFERING` |
| `COLLABORATION.VIEW_DATA_OFFERINGS` | `VIEW_DATASETS` |
| `ADMIN.ENABLE_EXTERNAL_TABLE_ANALYSIS_FOR_COLLABORATION` | `SET_CONFIGURATION('EXTERNAL_TABLE_ANALYSIS', 'true')` |

Expand

Show lessSee more

The following collaboration procedures have the same names as their `SAMOOHA_BY_SNOWFLAKE_LOCAL_DB` equivalents: `ADD_TEMPLATE_REQUEST`, `REMOVE_TEMPLATE`, `VIEW_TEMPLATES`, `VIEW_CODE_SPECS`,
`VIEW_UPDATE_REQUESTS`, `APPROVE_UPDATE_REQUEST`, `REJECT_UPDATE_REQUEST`, `EDIT`, `RUN`, `RUN_ML_JOB_ACTION`, `GET_CONFIGURATION`,
`SET_CONFIGURATION`, `VIEW_ACTIVITY_HISTORY`, and `VIEW_IDENTITY_DATASETS`.

In native availability, `RUN` accepts only an analysis specification. It doesn’t accept individual template, table, and argument
parameters.

## Next steps

- To try native availability with two accounts, see [Get started](/user-guide/cleanrooms/native/getting-started).
- To plan which roles in your account can create, join, and work in collaborations, see
  [Access control](/user-guide/cleanrooms/native/access-control).
