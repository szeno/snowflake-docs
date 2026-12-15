# DROP OPENFLOW RUNTIME

See also:
:   [CREATE OPENFLOW RUNTIME](/sql-reference/sql/create-openflow-runtime), [ALTER OPENFLOW RUNTIME](/sql-reference/sql/alter-openflow-runtime), [SHOW OPENFLOW RUNTIMES](/sql-reference/sql/show-openflow-runtimes), [DESCRIBE OPENFLOW RUNTIME](/sql-reference/sql/desc-openflow-runtime)

Removes the record for a terminated runtime. With `CASCADE`, also removes the records for its
connectors.

## Syntax

Copy code

```
DROP OPENFLOW RUNTIME [ IF EXISTS ] <name> [ CASCADE ]
```

## Parameters

`name`
:   Specifies the identifier for the runtime to drop.

`IF EXISTS`
:   Drops the runtime only if it exists. If the runtime does not exist, the statement does nothing and
    returns a success message.

`CASCADE`
:   Drops the records for any connectors in the runtime along with the runtime record. Without
    `CASCADE`, the statement fails if connector records remain.

    `CASCADE` doesn’t terminate anything. Every connector in the runtime must already be `TERMINATED`.
    If any connector is in another status, including `TERMINATE_FAILED` or a transitional status such as
    `STARTING`, the statement fails and doesn’t drop anything. To terminate the runtime and its
    connectors first, use
    [`ALTER OPENFLOW RUNTIME ... TERMINATE CASCADE`](/sql-reference/sql/alter-openflow-runtime).

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| OWNERSHIP | Runtime | To drop the runtime. |

Expand

Show lessSee more

## Usage notes

- The runtime must be in `TERMINATED` status (after `ALTER ... TERMINATE [ CASCADE ]` completes).

## Examples

Drop a terminated runtime:

Copy code

```
DROP OPENFLOW RUNTIME my_runtime;
```

Drop a terminated runtime together with the records for its connectors:

Copy code

```
DROP OPENFLOW RUNTIME my_runtime CASCADE;
```
