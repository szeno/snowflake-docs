# DESCRIBE ARTIFACT

Describes a [Snowflake Artifact](/user-guide/snowflake-artifacts) without returning its content. `DESCRIBE` can be abbreviated to `DESC`.

## Syntax

Copy code

```
{ DESCRIBE | DESC } ARTIFACT <name>
```

## Parameters

`<name>`

: The artifact’s external UUID, not its display title. Find it in the `id` column of [`SHOW ARTIFACTS`](/sql-reference/sql/show-artifacts) or in an artifact link. Because a UUID contains hyphens, enclose it in double quotes. Don’t use a single-quoted string literal here.

## Access control requirements

An active role must own the artifact, have `READ` or `WRITE` on it, or have account-level `MONITOR`, `MANAGE GRANTS`, or `RESOLVE ALL`. An unknown or unauthorized identifier returns an error rather than revealing whether the artifact exists. A non-discoverable artifact that isn’t returned by `SHOW ARTIFACTS` can still be described by a role authorized to inspect it.

## Output

Returns one row of metadata with the same columns as `SHOW ARTIFACTS`, including `id`, `title`, `type`, creator, owner, timestamps, and publication and discoverability metadata. The command doesn’t return embedded data or source files.

## Example

Copy code

```
DESC ARTIFACT "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee";
```

See also [`SYSTEM$SHOW_ARTIFACT_GRANTS`](/sql-reference/functions/system_show_artifact_grants) to inspect recorded grants.
