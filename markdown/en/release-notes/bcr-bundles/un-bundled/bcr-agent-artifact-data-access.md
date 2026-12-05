# Snowflake CoWork: Dashboard data access capability renamed to artifact data access (Pending)

The per-agent capability that controls whether a Snowflake CoWork agent may use the data behind an
artifact when answering questions about it will be renamed to `artifact_data_access`.
It replaces `dashboard_data_access`, which will be deprecated. The capability now covers every artifact
type, not dashboards alone: an agent with it turned off is also withheld the data behind an HTML
report. The previous name no longer describes that.

Note

This change will be rolled out starting **December 7, 2026**. Dates are subject to change.

Important

Use `artifact_data_access` in agent specifications you write or update from now on.

## Behavior change

Before the change:
:   The capability is named `dashboard_data_access`. In Snowsight, the control is labeled **Dashboard
    data**, and saving an agent writes `dashboard_data_access`.

After the change:
:   The capability is named `artifact_data_access`. `dashboard_data_access` is deprecated.

    In Snowsight, the control is labeled **Artifact data**, and saving an agent writes
    `artifact_data_access`.

## What doesn’t change

- If you previously changed `dashboard_data_access`, you do not need to set `artifact_data_access`
  again. Your previous `dashboard_data_access` setting still takes effect. To change the setting
  from now on, set `artifact_data_access`.
- `artifact_data_access` is on by default, the same as `dashboard_data_access`.
- An agent runs each query with the caller’s rights, so a user still sees only the data their own
  role is authorized to read.

## Impact and preparation

No action is required for existing agents; their specifications keep working as they are.

To stop an agent from using artifact data, turn the capability off in either of two ways.

In Snowsight, open the agent and go to the **Build** tab. In the **Artifact data** section, turn off
**Let this agent answer using artifact data**.

In SQL, set the capability to `FALSE` in the agent’s specification:

Copy code

```
ALTER AGENT my_support_agent
  MODIFY LIVE VERSION SET SPECIFICATION =
  $$
  <existing agent specification>
  orchestration:
    capabilities:
      artifact_data_access: false
  $$;
```

Include the rest of the agent’s specification in the statement. A new specification completely
replaces the existing one, and fields that are not included are removed. See
[ALTER AGENT](/sql-reference/sql/alter-agent).

## See also

- [Overview of Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork)
- [Snowflake CoWork: Dashboard data access enabled by default for agents](/release-notes/bcr-bundles/un-bundled/bcr-agent-dashboard-data-access)
- [ALTER AGENT](/sql-reference/sql/alter-agent)
- [DESCRIBE AGENT](/sql-reference/sql/desc-agent)
- [Behavior change policy](/release-notes/behavior-change-policy)
- [Unbundled behavior changes](/release-notes/bcr-bundles/un-bundled/unbundled-behavior-changes)

Ref: 2478
