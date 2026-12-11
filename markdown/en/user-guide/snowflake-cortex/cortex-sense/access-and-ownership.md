# Manage access and ownership

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Use Snowflake role-based access control (RBAC) to decide who can build a Cortex Sense object, use its knowledge, and maintain it. The role that builds the Cortex Sense object becomes its owner. Other roles receive access through grants on the Cortex Sense object.

![Animated illustration of separate roles building a Cortex Sense object and receiving access to use it.](/static/images/user-guide/cortex-sense/builder-and-usage-roles.webp)

The builder owns the Cortex Sense object and grants other roles access to use it. These roles are examples; assign privileges according to the work each role needs to do.

Cortex Sense object access and data access serve different purposes. A Cortex Sense object can help someone understand a table or business definition, but the user’s data permissions still determine whether an agent can query that table.

Go directly to [builder grants](#label-cortex-sense-grant-builder-access), [Cortex Sense object grants](#label-cortex-sense-grant-context-access), [connector access changes](#label-cortex-sense-connector-access-changes), [ownership transfers](#label-cortex-sense-transfer-ownership), or [revoking access](#label-cortex-sense-revoke-access).

## Understand the access boundaries

Choose grants based on the work a role needs to do. Someone who only asks questions doesn’t need permission to build Cortex Sense objects.

| Action | Required access |
| --- | --- |
| Build a new Cortex Sense object | `SNOWFLAKE.CORTEX_SENSE_BUILDER`, plus access to the source metadata. |
| Read a Cortex Sense object | `USAGE` on that `CORTEX SENSE` object. The builder database role isn’t needed for querying. |
| Discover and select a connector | Database and schema `USAGE`, plus `USAGE` or `READ EXTERNAL METADATA` on the connector. |
| Submit feedback through `/context-builder` | Anyone who can use Cortex Sense through a Snowflake CoCo skill. Submitted feedback requires approval, even if the submitter has `MODIFY`. See [feedback actions](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-feedback-actions). |
| Record feedback or approve submitted feedback | `MODIFY` on Cortex Sense. The owner has this permission. Recorded feedback takes effect automatically after it passes duplicate and conflict checks. |
| Resolve conflicting definitions | Only the Cortex Sense object owner. |
| Manage an evaluation gate | `SNOWFLAKE.CORTEX_SENSE_BUILDER` and `MODIFY` on the Cortex Sense object. Evaluations run as the Cortex Sense object owner role, which needs access to the evaluation resources. |
| Open an agent | Access to the agent, separate from access to its Cortex Sense object. |
| Track Cortex Sense object spending with a budget | Budget administration and tagging privileges, separate from builder or Cortex Sense object `USAGE` access. See [budget prerequisites](/user-guide/snowflake-cortex/cortex-sense/resource-budgets#label-cortex-sense-budget-prerequisites). |
| Query data | The user’s normal table-level permissions, checked when SQL runs. |

Expand

Show lessSee more

Cortex Sense holds metadata and usage patterns, never data rows. A user might therefore learn that a table exists and understand its structure through the Cortex Sense object while lacking permission to read its rows. A generated query still fails if the user’s role lacks the required data access.

![Animated example of a Cortex Agent consulting Cortex Sense before a separate SQL permission check allows access to Customers and denies access to Payroll.](/static/images/user-guide/cortex-sense/data-permissions.webp)

In this example, the agent can use the Cortex Sense object, but the user’s data permissions allow a query of Customers and block a query of Payroll.

## Grant builder access

As `ACCOUNTADMIN`, grant the builder database role to the role that will create Cortex Sense objects. Only `ACCOUNTADMIN` can manage this grant; Snowflake enforces that restriction at the service level.

Copy code

```
GRANT DATABASE ROLE SNOWFLAKE.CORTEX_SENSE_BUILDER TO ROLE <role>;
```

The role that builds a Cortex Sense object becomes its owner. If you want building to be restricted to one application, grant the database role to that application’s service account role.

For builds, Snowflake recommends granting access to all scoped sources to the builder’s primary role.

Before discovering external sources, also grant [access to connector metadata](/user-guide/snowflake-cortex/cortex-sense/connect-knowledge-sources#label-cortex-sense-connector-metadata-access). These grants expose collected metadata without revealing connector credentials or granting access to the external tool. A connector the builder can’t access won’t appear in initial discovery; the Cortex Sense object can still be built from the other sources that were discovered and selected.

## Grant access to a Cortex Sense object

A new Cortex Sense object has only an `OWNERSHIP` grant for its builder role. Grant `USAGE` separately to every other role that needs to use it, including users who access the Cortex Sense object through CoCo or a Cortex Agent. Granting access to the schema doesn’t grant access to the Cortex Sense objects inside it.

**SQL example:** The following commands use a Cortex Sense object named `sales` to illustrate the grants. Replace the database, schema, Cortex Sense object name, and role with the values for your own Cortex Sense object; these grants apply to Cortex Sense objects for any business domain.

Copy code

```
GRANT USAGE ON CORTEX SENSE <database>.<schema>."sales" TO ROLE <role>;
```

Only the owning role, or a role with `ACCOUNTADMIN` or `SECURITYADMIN`, can issue this grant. One Cortex Sense object grant applies wherever that Cortex Sense object is used.

Keep case-sensitive Cortex Sense object names in quotes. Names retain the case used at creation, so an unquoted `sales` resolves to `SALES` and can fail to resolve an object created as `"sales"`.

Inspect the grants to check which roles have access:

Copy code

```
SHOW GRANTS ON CORTEX SENSE <database>.<schema>."sales";
```

The output reports `granted_on` as `CORTEX_CONTEXT`. This is the same object type: `CORTEX SENSE` is the SQL keyword, and `CORTEX_CONTEXT` is the reported name.

## Use a Cortex Sense object through an agent or skill

Everyone who installs a serving skill also needs `USAGE` on its Cortex Sense object. Agent access is a separate check: a user might be allowed to open an agent but receive a Cortex Sense object resolution error because their role lacks `USAGE` on the Cortex Sense object that agent uses.

When an agent generates SQL, it runs under the user’s own role. When testing access, check that the role can open the agent, use the selected Cortex Sense object, and query the required data.

## Use multiple Cortex Sense objects

A role can have grants on multiple Cortex Sense objects, and a skill or agent uses its selected Cortex Sense object. Multiple Cortex Sense objects per agent are also supported. Use one Cortex Sense object per agent when possible to reduce the chance of conflicting definitions, and check the selected Cortex Sense objects if an answer uses an unexpected definition.

## Run and manage evaluation gates

A role with `SNOWFLAKE.CORTEX_SENSE_BUILDER` and `MODIFY` on the Cortex Sense object can manage its evaluation gate. Cortex Sense object `USAGE` alone doesn’t grant permission to manage the gate.

Grant `MODIFY` on the Cortex Sense object to a role that already has [builder access](#label-cortex-sense-grant-builder-access):

Copy code

```
GRANT MODIFY ON CORTEX SENSE <database>.<schema>."sales" TO ROLE <role>;
```

The Cortex Sense service starts evaluations as the Cortex Sense object owner role, with secondary roles off. The role of the person who sets up or reruns the gate doesn’t change the evaluation’s execution role.

The Cortex Sense object owner role needs the following privileges:

- `EXECUTE TASK` on the account.
- `CREATE TASK` and `USAGE` on the evaluation schema.
- `READ` on the `CORTEX_SENSE_EVAL` stage that setup creates in that schema.
- `USAGE` on the evaluation warehouse.

Also grant the remaining [Cortex Agent evaluation access requirements](/user-guide/snowflake-cortex/cortex-agents-evaluations#label-agent-evaluation-access-control) for the agent, dataset, models, tools, database, and schema used in the run. Setup doesn’t validate these grants or dataset existence. Missing access or a missing dataset causes an evaluation failure; without `EXECUTE TASK`, the evaluation fails at `START`.

After transferring Cortex Sense object ownership or recreating the agent, [run gate setup again](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh#label-cortex-sense-gate-setup) to restart evaluations. Verify the new owner’s source and evaluation access before restarting.

## When connector access changes

Once a Cortex Sense object has been built from a connector, access to that knowledge is checked against the Cortex Sense object. A role with `USAGE` on the Cortex Sense object can use its indexed connector metadata without a separate connector grant. The role still needs its own permissions to query the underlying data.

Revoking the builder’s connector access, or transferring the Cortex Sense object to an owner without that access, doesn’t remove knowledge already contributed by the connector. This access change alone doesn’t cause rebuilds of the existing Cortex Sense object to fail.

New objects from an already-scoped connector continue to be included when they match a wildcard in `scope.yaml`, such as a rule to include all objects in that connector. This automatic discovery doesn’t repeat the initial builder-permission check. A scope that names individual dashboards doesn’t automatically include other dashboards added later.

Use [Cortex Sense object access revocation](#label-cortex-sense-stop-role-querying) to stop a role from querying this retained knowledge. Revoking connector access alone doesn’t restrict access to knowledge in the Cortex Sense object.

## Transfer ownership and manage the schema

Transfer ownership with `GRANT OWNERSHIP ON CORTEX SENSE` when the role that created a Cortex Sense object shouldn’t remain its owner. Later builds run as the new owner. Gate evaluations pause until you run setup again, so check the new owner’s source and evaluation access before restarting evaluations.

1. Identify the sources in scope and the agents and skills using the Cortex Sense object.
2. Ensure the new owner has [builder access](#label-cortex-sense-grant-builder-access) and the required Snowflake source and [evaluation permissions](#label-cortex-sense-gate-access). Grant connector access if the new owner needs to discover and select additional connectors.
3. Transfer ownership. The following example transfers the `sales` Cortex Sense object to a new owner role and keeps the existing grants on the Cortex Sense object, such as `USAGE` for consumers. Replace the database, schema, Cortex Sense object name, and role with your own values:

   Copy code

   ```
   GRANT OWNERSHIP ON CORTEX SENSE <database>.<schema>."sales" TO ROLE <new_owner_role> COPY CURRENT GRANTS;
   ```
4. If a gate is configured, [run gate setup again](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh#label-cortex-sense-gate-setup) to restart evaluations as the new owner.
5. Check that consumers can still use the Cortex Sense object and that the new owner has the required evaluation access.

Connector knowledge already in the Cortex Sense object stays available after the handoff. For the connector rules, see [When connector access changes](#label-cortex-sense-connector-access-changes).

The setup role owns the Cortex Sense object’s schema and the objects it builds. Schema grants and Cortex Sense object grants are separate. For how the schema is chosen and what not to change in it, see [Where a Cortex Sense object is stored](/user-guide/snowflake-cortex/cortex-sense/manage-objects#label-cortex-sense-context-location).

## Revoke access

Revoke the grant that matches the access you want to stop. Removing permission to build new Cortex Sense objects doesn’t remove permission to query existing ones, and removing one role’s access doesn’t require deleting a Cortex Sense object used by other roles.

### Stop one role from querying

Revoke `USAGE` on the Cortex Sense object. This example uses the same illustrative `sales` Cortex Sense object as the grant examples; substitute your own Cortex Sense object and role.

Copy code

```
REVOKE USAGE ON CORTEX SENSE <database>.<schema>."sales" FROM ROLE <role>;
```

The Cortex Sense object remains available to other roles with access. Other Cortex Sense objects granted to the affected role also remain available.

### Stop new builds

Revoke the builder database role from the relevant role:

Copy code

```
REVOKE DATABASE ROLE SNOWFLAKE.CORTEX_SENSE_BUILDER FROM ROLE <role>;
```

To remove builder access from all roles, repeat the revocation for every role that has the grant. If you’re restricting one role, revoke only that role’s grant. Existing query access remains until you revoke the corresponding Cortex Sense object grants. To remove the Cortex Sense object and its retained knowledge, use the [deletion workflow](/user-guide/snowflake-cortex/cortex-sense/manage-objects#label-cortex-sense-delete-objects).

## Related guides

- [Manage Cortex Sense objects](/user-guide/snowflake-cortex/cortex-sense/manage-objects)
- [Understand costs and spending controls](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls)
- [Monitor builds and usage](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage)
