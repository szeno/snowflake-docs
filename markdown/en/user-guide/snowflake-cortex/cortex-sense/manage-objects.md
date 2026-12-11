# Manage Cortex Sense objects

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Use this guide to find and inspect a Cortex Sense object, understand where it’s stored, or delete it. The task table also links to the access guide for permissions and ownership transfers.

Choose the action that matches what you want to change:

| I want to… | Where to go |
| --- | --- |
| Find a Cortex Sense object and inspect its configuration | [Find and inspect a Cortex Sense object](#label-cortex-sense-find-context). |
| Give another role responsibility for maintaining it | [Transfer ownership](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-transfer-ownership). |
| Stop a role from using or creating Cortex Sense objects | [Revoke access](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-revoke-access). |
| Remove a Cortex Sense object and its retained knowledge | [Delete the Cortex Sense object](#label-cortex-sense-delete-objects). |

Expand

Show lessSee more

To change what a Cortex Sense object knows, [update its scope](/user-guide/snowflake-cortex/cortex-sense/scope-and-build#label-cortex-sense-change-scope) or [refresh it after source changes](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date). Those operations maintain the existing object and its connections to skills and agents.

## Find and inspect a Cortex Sense object

Identify the Cortex Sense object’s database, schema, and name before changing it. In CoCo, inspect its build state, evaluation score, pending items, access, and selected sources.

- **CLI or Desktop:** open `/sense` and choose the Cortex Sense object. **Overview** shows status and access, **Scope** shows inputs, and **Activate** provides agent and serving-skill options.
- **Snowsight:** open `/context-builder`, identify the Cortex Sense object, and ask for the details you want to inspect.

CLI shortcut

Use `/sense <name>` to open the Cortex Sense object directly.

For status history or charges, continue to [Monitor builds and usage](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage).

### Where a Cortex Sense object is stored

**Naming example:** A Cortex Sense object named `sales` is stored as `<database>.<schema>."sales"`. The name is illustrative; use your own Cortex Sense object’s fully qualified name and keep case-sensitive names in quotes in SQL.

CoCo asks for a database and schema during setup and creates the schema if needed. There is no default location, so choose it deliberately. The setup role owns the schema and the objects it builds. Schema grants and Cortex Sense object grants are separate.

Caution

Don’t drop or modify internal objects in the Cortex Sense schema by hand. Doing so can corrupt an active Cortex Sense object. Use the workflows on this page instead.

## Delete objects

Delete a Cortex Sense object when you no longer need it. Before doing so, review the skills and agents that use it and confirm the fully qualified name of the object you intend to remove.

Open `/context-builder` in CoCo and ask to delete that Cortex Sense object. The following is an **example request** for a Cortex Sense object named `sales`; replace `MY_DB.MY_SCHEMA."sales"` with the object you intend to delete.

```
Delete the Cortex Sense object MY_DB.MY_SCHEMA."sales".
```

Review the target before proceeding. Deletion is asynchronous, so check the operation’s reported status before treating it as complete.

Use this supported skill workflow instead of modifying the internal schema manually. If the Cortex Sense object should remain available to other consumers, [revoke access](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-revoke-access) instead of deleting it.

## Related guides

- [Manage access and ownership](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership)
- [Understand costs and spending controls](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls)
- [Monitor builds and usage](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage)
