# ALTER OPENFLOW DEPLOYMENT

See also:
:   [CREATE OPENFLOW DEPLOYMENT](/sql-reference/sql/create-openflow-deployment), [DROP OPENFLOW DEPLOYMENT](/sql-reference/sql/drop-openflow-deployment), [SHOW OPENFLOW DEPLOYMENTS](/sql-reference/sql/show-openflow-deployments), [DESCRIBE OPENFLOW DEPLOYMENT](/sql-reference/sql/desc-openflow-deployment)

Modifies or changes the state of a gen 2 deployment.

## Syntax

Copy code

```
ALTER OPENFLOW DEPLOYMENT [ IF EXISTS ] <name> SET
  [ DISPLAY_NAME = <string> ]
  [ COMMENT = <string> ]
  [ EVENT_TABLE = { '<database>.<schema>.<tablename>' | NONE } ]

ALTER OPENFLOW DEPLOYMENT [ IF EXISTS ] <name> UNSET
  { DISPLAY_NAME | COMMENT | EVENT_TABLE } [ , ... ]

ALTER OPENFLOW DEPLOYMENT [ IF EXISTS ] <name> RENAME TO <new_name>

ALTER OPENFLOW DEPLOYMENT [ IF EXISTS ] <name> UPGRADE

ALTER OPENFLOW DEPLOYMENT [ IF EXISTS ] <name> TERMINATE [ CASCADE ]
```

## Parameters

`name`
:   Specifies the identifier for the deployment to alter.

`IF EXISTS`
:   Alters the deployment only if it exists. If the deployment does not exist, the statement does
    nothing and returns a success message.

`SET ...`
:   Updates metadata properties. Requires `OWNERSHIP`.

`UNSET ...`
:   Removes metadata properties. Requires `OWNERSHIP`.

`RENAME TO new_name`
:   Renames the deployment. Requires `OWNERSHIP` and `CREATE OPENFLOW DEPLOYMENT`.

`UPGRADE`
:   Upgrades the deployment to the latest version. Requires `OPERATE`.

`TERMINATE [ CASCADE ]`
:   Irreversibly terminates the deployment. The deployment must be terminated before it can be dropped.
    Requires `OWNERSHIP`.

    For BYOC deployments, first run `destroy.sh` on the data plane agent, wait for
    `NOT_REPORTING` status, remove the CloudFormation stack, then run `TERMINATE` or
    `TERMINATE CASCADE`. `CASCADE` doesn’t remove the AWS infrastructure, so these steps still apply.

    If the deployment contains any runtimes or connectors, plain `TERMINATE` fails, even if they’re
    already terminated. Use `TERMINATE CASCADE` to terminate the deployment together with all of its
    runtimes and connectors in one statement. `CASCADE` works for both Snowflake and BYOC deployments.

    To check the status before you run either statement, run
    [DESCRIBE OPENFLOW DEPLOYMENT](/sql-reference/sql/desc-openflow-deployment) and check the `status` column.
    `TERMINATE` and `TERMINATE CASCADE` aren’t available in the following cases:

    - The deployment is already `TERMINATED`, or it’s in a transitional status such as `CREATING`,
      `UPGRADING`, or `TERMINATING`.
    - The deployment is a BYOC deployment and its status isn’t `NOT_REPORTING`, `INACTIVE`, or a failed
      termination (`TERMINATE_FAILED` or `DELETE_FAILED`). For example, you can’t terminate a BYOC
      deployment while its status is `ACTIVE`, `NOT_HEALTHY`, or `UPGRADE_FAILED`.
    - For `TERMINATE CASCADE` only, any runtime or connector in the deployment is in a transitional
      status, such as `CREATING`, `UPGRADING`, or `TERMINATING`.

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| OWNERSHIP | Deployment | To set or unset properties, rename, or terminate (`TERMINATE` or `TERMINATE CASCADE`). |
| OPERATE | Deployment | To upgrade the deployment. |
| CREATE OPENFLOW DEPLOYMENT | Account | To rename the deployment, in addition to `OWNERSHIP`. |

Expand

Show lessSee more

## Usage notes

- `TERMINATE CASCADE` can’t be undone. It terminates every runtime and connector in the deployment.
  Back up your flow definitions before you run it. See
  [Back up flow definitions and protect runtime state](/user-guide/data-integration/openflow/manage#label-openflow-backup-flow-definitions).
- After the deployment status is `TERMINATED`, remove the deployment record with
  [DROP OPENFLOW DEPLOYMENT](/sql-reference/sql/drop-openflow-deployment). `DROP OPENFLOW DEPLOYMENT` removes only the
  deployment record, even if records for terminated runtimes and connectors remain. If you used
  `TERMINATE CASCADE`, use `DROP OPENFLOW DEPLOYMENT ... CASCADE` to remove those records too.

## Examples

Terminate a deployment and all of its runtimes and connectors:

Copy code

```
ALTER OPENFLOW DEPLOYMENT my_deployment TERMINATE CASCADE;
```
