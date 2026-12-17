# ALTER OPENFLOW RUNTIME

See also:
:   [CREATE OPENFLOW RUNTIME](/sql-reference/sql/create-openflow-runtime), [DROP OPENFLOW RUNTIME](/sql-reference/sql/drop-openflow-runtime), [SHOW OPENFLOW RUNTIMES](/sql-reference/sql/show-openflow-runtimes), [DESCRIBE OPENFLOW RUNTIME](/sql-reference/sql/desc-openflow-runtime)

Modifies properties or changes the state of a gen 2 runtime.

## Syntax

Copy code

```
ALTER OPENFLOW RUNTIME [ IF EXISTS ] <name> SET
  [ DISPLAY_NAME = <string> ]
  [ MIN_NODES = <integer> ]
  [ MAX_NODES = <integer> ]
  [ NODE_TYPE_TIER = { 'S1' | 'S2' | 'S3' | 'M4' | 'M6' | 'L8' } ]
  [ EXTERNAL_ACCESS_INTEGRATIONS = ( <eai> [ , <eai> ... ] ) ]
  [ EXECUTE_AS_ROLE = <role> ]
  [ COMMENT = <string> ]

ALTER OPENFLOW RUNTIME [ IF EXISTS ] <name> UNSET
  { DISPLAY_NAME | EXTERNAL_ACCESS_INTEGRATIONS | COMMENT } [ , ... ]

ALTER OPENFLOW RUNTIME [ IF EXISTS ] <name> ADD EXTERNAL_ACCESS_INTEGRATIONS = ( <eai> [ , ... ] )

ALTER OPENFLOW RUNTIME [ IF EXISTS ] <name> REMOVE EXTERNAL_ACCESS_INTEGRATIONS = ( <eai> [ , ... ] )

ALTER OPENFLOW RUNTIME [ IF EXISTS ] <name> RENAME TO <new_name>

ALTER OPENFLOW RUNTIME [ IF EXISTS ] <name> UPGRADE [ RECOVERY | FORCE ]

ALTER OPENFLOW RUNTIME [ IF EXISTS ] <name> SUSPEND

ALTER OPENFLOW RUNTIME [ IF EXISTS ] <name> RESUME [ RECOVERY ]

ALTER OPENFLOW RUNTIME [ IF EXISTS ] <name> RESTART [ RECOVERY ]

ALTER OPENFLOW RUNTIME [ IF EXISTS ] <name> TERMINATE [ CASCADE ]
```

## Parameters

`name`
:   Specifies the identifier for the runtime to alter.

`IF EXISTS`
:   Alters the runtime only if it exists. If the runtime does not exist, the statement does nothing and
    returns a success message.

`SET ...`
:   Updates runtime properties. `NODE_TYPE` (SMALL, MEDIUM, or LARGE) cannot
    be changed. Use `NODE_TYPE_TIER` to resize within the same node type. Requires `OWNERSHIP`.

`SET NODE_TYPE_TIER = { S1 | S2 | S3 | M4 | M6 | L8 }`
:   Resizes the runtime to a different tier within its current node type. `S1`,
    `S2`, and `S3` are all SMALL node type; `M4` and `M6` are both MEDIUM node type; `L8`
    is the only LARGE tier. Resizing is bidirectional within the node type. You cannot
    change the node type (SMALL, MEDIUM, or LARGE) with `ALTER`; to change the node type,
    migrate the connector to a new runtime of the target node type. Requires `OWNERSHIP`.

    Changing the tier restarts every node in the runtime, one node at a time. A multi-node runtime
    continues to process data during the resize. A single-node runtime is unavailable while its node
    restarts, typically for a few minutes, so plan the resize for a maintenance window.

    Example:

    Copy code

    ```
    ALTER OPENFLOW RUNTIME my_runtime SET NODE_TYPE_TIER = 'S2';
    ```

`UNSET ...`
:   Removes runtime properties. Requires `OWNERSHIP`.

`ADD EXTERNAL_ACCESS_INTEGRATIONS = ( eai [ , ... ] )`
:   Adds external access integrations to the runtime. Requires `OWNERSHIP`.

`REMOVE EXTERNAL_ACCESS_INTEGRATIONS = ( eai [ , ... ] )`
:   Removes external access integrations from the runtime. Requires `OWNERSHIP`.

`RENAME TO new_name`
:   Renames the runtime. Requires `OWNERSHIP` and `CREATE OPENFLOW RUNTIME`.

`UPGRADE [ RECOVERY | FORCE ]`
:   Upgrades to the latest runtime version. Do not upgrade a runtime while its parent deployment is
    upgrading. Requires `OPERATE`.

    `RECOVERY` upgrades the runtime in recovery mode. Use this when a runtime is in a failed state and a
    standard upgrade can’t proceed.

    `FORCE` upgrades the runtime even when preflight checks would otherwise block the operation. Use
    this only when a standard upgrade fails and you’ve confirmed the runtime can safely be upgraded.

`SUSPEND`
:   Suspends the runtime. Requires `OPERATE`.

`{ RESUME | RESTART } [ RECOVERY ]`
:   Changes runtime power state. Requires `OPERATE`.

    `RECOVERY` resumes or restarts the runtime in recovery mode, which starts the runtime without
    starting its flows. Use recovery mode to regain access to a runtime whose flows prevent it from
    starting normally.

`TERMINATE [ CASCADE ]`
:   Irreversibly destroys the runtime. Requires `OWNERSHIP`.

    If the runtime contains connectors, plain `TERMINATE` fails, whatever the status of the connectors.
    Use `TERMINATE CASCADE` to terminate the runtime together with all of its connectors in one
    statement. You don’t need to stop the connectors first.

    `TERMINATE CASCADE` is available in most runtime statuses, including `ACTIVE`, `SUSPENDED`, and
    `CREATE_FAILED`, so you don’t need to suspend the runtime first. To check the status, run
    [DESCRIBE OPENFLOW RUNTIME](/sql-reference/sql/desc-openflow-runtime) and check the `status` column.
    `TERMINATE CASCADE` isn’t available in the following cases:

    - The runtime or any of its connectors is in a transitional status, such as `CREATING`,
      `UPGRADING`, or `TERMINATING`.
    - The runtime is already `TERMINATED`.
    - The parent deployment is `INACTIVE`, is `DEACTIVATION_REQUIRED`, or is in a transitional status.

    The parent deployment doesn’t need to be `ACTIVE`.

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| OWNERSHIP | Runtime | To set or unset properties, add or remove external access integrations, rename, or terminate. |
| OPERATE | Runtime | To upgrade, suspend, resume, or restart the runtime. |
| CREATE OPENFLOW RUNTIME | Schema | To rename the runtime, in addition to `OWNERSHIP`. |
| USAGE | External access integration | To set, add, or remove external access integrations. The runtime’s owner role and its execute-as role (`EXECUTE_AS_ROLE`) must have `USAGE` on every integration the runtime uses. |

Expand

Show lessSee more

## Usage notes

- Setting or unsetting tags on a runtime (`ALTER OPENFLOW RUNTIME ... SET TAG` or `UNSET TAG`)
  isn’t supported. Tag the parent deployment instead. See
  [ALTER OPENFLOW DEPLOYMENT](/sql-reference/sql/alter-openflow-deployment).
- To delete a gen 2 runtime, terminate and drop it (UI or SQL). To terminate the connectors and the
  runtime in one step from SQL, use `ALTER OPENFLOW RUNTIME ... TERMINATE CASCADE`, and then
  `DROP OPENFLOW RUNTIME ... CASCADE`. From SQL, you don’t need to suspend the runtime first. See
  [Runtime deletion workflow](/user-guide/data-integration/openflow/gen2/openflow-generations#label-openflow-generations-runtime-deletion) in [Openflow gen 1 and gen 2](/user-guide/data-integration/openflow/gen2/openflow-generations). In the UI,
  **Delete** corresponds to `ALTER ... TERMINATE CASCADE`; **Drop** corresponds to
  `DROP OPENFLOW RUNTIME ... CASCADE`.
- Besides `TERMINATE`, other actions also depend on the runtime status. To check the status, run
  [DESCRIBE OPENFLOW RUNTIME](/sql-reference/sql/desc-openflow-runtime) and check the `status`
  column. If the status doesn’t allow the action, the statement fails with an error that names the
  status:

  - `RENAME` isn’t available when the runtime is `TERMINATED`.
  - `SET EXECUTE_AS_ROLE` isn’t available when the runtime is `TERMINATING` or `TERMINATED`.
  - Changing `MIN_NODES`, `MAX_NODES`, or `NODE_TYPE_TIER` is available only when the runtime is
    `ACTIVE`, `UPDATE_FAILED`, `UPGRADE_FAILED`, or `RESTART_FAILED`.
  - Setting, adding, or removing external access integrations is available only when the runtime is
    `ACTIVE`.
  - `UPGRADE`, `SUSPEND`, `RESUME`, and `RESTART` are each available only in certain statuses.

  Many of these actions also aren’t available while the parent deployment is in a transitional
  status.
- To set `EXECUTE_AS_ROLE`, you must be able to use the role, and the runtime’s owner role must be
  granted that role (directly or through the role hierarchy). `PUBLIC` doesn’t need to be granted.
- Users need `USAGE`, `OPERATE`, or `MONITOR` on the runtime, and `USAGE` on its database
  and schema, to access it.

## Examples

Suspend a runtime:

Copy code

```
ALTER OPENFLOW RUNTIME my_runtime SUSPEND;
```

Resume a suspended runtime:

Copy code

```
ALTER OPENFLOW RUNTIME my_runtime RESUME;
```

Rename a runtime:

Copy code

```
ALTER OPENFLOW RUNTIME my_runtime RENAME TO my_new_runtime;
```

Terminate a runtime together with all of its connectors:

Copy code

```
ALTER OPENFLOW RUNTIME my_runtime TERMINATE CASCADE;
```
