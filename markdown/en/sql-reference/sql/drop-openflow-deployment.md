# DROP OPENFLOW DEPLOYMENT

See also:
:   [CREATE OPENFLOW DEPLOYMENT](/sql-reference/sql/create-openflow-deployment), [ALTER OPENFLOW DEPLOYMENT](/sql-reference/sql/alter-openflow-deployment), [SHOW OPENFLOW DEPLOYMENTS](/sql-reference/sql/show-openflow-deployments), [DESCRIBE OPENFLOW DEPLOYMENT](/sql-reference/sql/desc-openflow-deployment)

Removes the record for a terminated deployment (or, for BYOC, a deployment whose termination
failed). With `CASCADE`, also removes the records for its runtimes and connectors.

## Syntax

Copy code

```
DROP OPENFLOW DEPLOYMENT [ IF EXISTS ] <name> [ CASCADE ]
```

## Parameters

`name`
:   Specifies the identifier for the deployment to drop.

`IF EXISTS`
:   Drops the deployment only if it exists. If the deployment doesn’t exist, the statement does nothing
    and returns a success message. This also applies when you specify `CASCADE`.

`CASCADE`
:   Drops the records for all runtimes in the deployment, and for the connectors in those runtimes,
    along with the deployment record.

    `CASCADE` doesn’t terminate anything. Every runtime and connector in the deployment must already be
    `TERMINATED`. If any runtime or connector is in another status, including `TERMINATE_FAILED` or a
    transitional status such as `STARTING`, the statement fails and doesn’t drop anything. To terminate
    the deployment and its runtimes and connectors first, use
    [`ALTER OPENFLOW DEPLOYMENT ... TERMINATE CASCADE`](/sql-reference/sql/alter-openflow-deployment).

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| OWNERSHIP | Deployment | To drop the deployment. |

Expand

Show lessSee more

## Usage notes

- The deployment must be in `TERMINATED` status (after `ALTER ... TERMINATE [ CASCADE ]`
  completes), whether or not you specify `CASCADE`.
- Exception: you can also drop a BYOC deployment that’s in `TERMINATE_FAILED` status. For a
  Snowflake deployment in `TERMINATE_FAILED` status, run `ALTER OPENFLOW DEPLOYMENT ... TERMINATE`
  again, and drop it after it reaches `TERMINATED`.
- Without `CASCADE`, the statement removes only the deployment record. It doesn’t remove the
  records for runtimes and connectors that remain from an earlier `TERMINATE CASCADE`. Use
  `CASCADE` to remove them too.

## Examples

Drop a terminated deployment:

Copy code

```
DROP OPENFLOW DEPLOYMENT my_deployment;
```

Drop a terminated deployment together with the records for its runtimes and connectors:

Copy code

```
DROP OPENFLOW DEPLOYMENT my_deployment CASCADE;
```
