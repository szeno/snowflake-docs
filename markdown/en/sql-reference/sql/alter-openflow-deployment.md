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

ALTER OPENFLOW DEPLOYMENT [ IF EXISTS ] <name> SET TAG <tag_name> = '<tag_value>' [ , <tag_name> = '<tag_value>' ... ]

ALTER OPENFLOW DEPLOYMENT [ IF EXISTS ] <name> UNSET
  { DISPLAY_NAME | COMMENT | EVENT_TABLE } [ , ... ]

ALTER OPENFLOW DEPLOYMENT [ IF EXISTS ] <name> UNSET TAG <tag_name> [ , <tag_name> ... ]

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

`SET TAG tag_name = 'tag_value' [ , tag_name = 'tag_value' ... ]`
:   Sets a tag on the deployment. Requires one of the following:

    - The global `APPLY TAG` privilege on the account.
    - The `APPLY` privilege on the tag and the `OWNERSHIP` privilege on the deployment.

    If you use the `APPLY` privilege on the tag, you also need `USAGE` on the database and schema that
    contain the tag. For more information, see
    [tag privileges](/user-guide/object-tagging/work#label-object-tags-ddl-privilege-summary).

    You don’t need any privileges on the runtimes or compute pools that Openflow tags on your behalf.

    The tag value is always a string, and the maximum number of characters for the tag value is 256.
    [Multi-value tags](/user-guide/object-tagging/multi-value-tags) aren’t supported on Openflow
    deployments.

`UNSET ...`
:   Removes metadata properties. Requires `OWNERSHIP`.

`UNSET TAG tag_name [ , tag_name ... ]`
:   Removes a tag from the deployment. Requires the same privileges as `SET TAG`: the global APPLY TAG
    privilege on the account, or the `APPLY` privilege on the tag and the `OWNERSHIP` privilege on the
    deployment. Removing the tag also removes it from the runtimes and compute pools that Openflow
    tagged.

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
| OWNERSHIP | Deployment | To set or unset properties, rename, or terminate (`TERMINATE` or `TERMINATE CASCADE`). To set or unset a tag, you also need either the `APPLY` privilege on the tag or the global `APPLY TAG` privilege. |
| APPLY TAG | Account | To set or unset a tag. Alternatively, use the `APPLY` privilege on the tag. |
| APPLY | Tag | To set or unset the tag, in addition to `OWNERSHIP` on the deployment and `USAGE` on the database and schema that contain the tag. |
| OPERATE | Deployment | To upgrade the deployment. |
| CREATE OPENFLOW DEPLOYMENT | Account | To rename the deployment, in addition to `OWNERSHIP`. |

Expand

Show lessSee more

## Usage notes

- Setting or unsetting tags is supported on gen 2 Openflow deployments. It isn’t supported on
  Openflow runtimes or connectors. [Multi-value tags](/user-guide/object-tagging/multi-value-tags)
  aren’t supported on Openflow deployments.
- Openflow applies a tag that you set on a deployment to the deployment’s runtimes. For Snowflake
  deployments, Openflow also applies the tag to the deployment’s compute pools. Runtimes and
  compute pools created later also receive the tag. These associations have the `OPENFLOW` apply
  method in the [TAG\_REFERENCES](/sql-reference/account-usage/tag_references) view.
- After you tag a deployment, you can add that tag to a [custom budget](/user-guide/budgets) so the
  budget monitors Openflow compute usage for the deployment.
- `TERMINATE CASCADE` can’t be undone. It terminates every runtime and connector in the deployment.
  Back up your flow definitions before you run it. See
  [Back up flow definitions and protect runtime state](/user-guide/data-integration/openflow/manage#label-openflow-backup-flow-definitions).
- After the deployment status is `TERMINATED`, remove the deployment record with
  [DROP OPENFLOW DEPLOYMENT](/sql-reference/sql/drop-openflow-deployment). `DROP OPENFLOW DEPLOYMENT` removes only the
  deployment record, even if records for terminated runtimes and connectors remain. If you used
  `TERMINATE CASCADE`, use `DROP OPENFLOW DEPLOYMENT ... CASCADE` to remove those records too.

## Examples

Set a tag on a deployment:

Copy code

```
ALTER OPENFLOW DEPLOYMENT my_deployment SET TAG cost_center = 'finance';
```

Remove the tag:

Copy code

```
ALTER OPENFLOW DEPLOYMENT my_deployment UNSET TAG cost_center;
```

Terminate a deployment and all of its runtimes and connectors:

Copy code

```
ALTER OPENFLOW DEPLOYMENT my_deployment TERMINATE CASCADE;
```
