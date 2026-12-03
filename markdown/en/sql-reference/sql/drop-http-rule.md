# DROP HTTP RULE

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Removes the specified [HTTP rule](/user-guide/http-rules) from the system.

See also:
:   [CREATE HTTP RULE](/sql-reference/sql/create-http-rule), [ALTER HTTP RULE](/sql-reference/sql/alter-http-rule), [SHOW HTTP RULES](/sql-reference/sql/show-http-rules),
    [DESCRIBE HTTP RULE](/sql-reference/sql/desc-http-rule)

## Syntax

Copy code

```
DROP HTTP RULE [ IF EXISTS ] <name>
```

## Parameters

`name`
:   Specifies the identifier for the HTTP rule to drop.

    If the identifier contains spaces or special characters, the entire string must be enclosed in double quotes. Identifiers enclosed in
    double quotes are case-sensitive.

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| OWNERSHIP | HTTP Rule | OWNERSHIP is a special privilege on an object that is automatically granted to the role that created the object, but can also be transferred using the [GRANT OWNERSHIP](/sql-reference/sql/grant-ownership) command to a different role by the owning role (or any role with the MANAGE GRANTS privilege). |

Expand

Show lessSee more

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Usage notes

- Dropped HTTP rules can’t be recovered; they must be recreated. UNDROP HTTP RULE isn’t supported.
- You can drop an HTTP rule that an external access integration names. The integration keeps the name. A sandbox that uses the
  integration then fails to start, and the error names the dropped rule; a running sandbox loses only that rule’s access. To avoid this,
  remove the rule from the integration with [ALTER EXTERNAL ACCESS INTEGRATION](/sql-reference/sql/alter-external-access-integration) first.

- When the IF EXISTS clause is specified and the target object doesn’t exist, the command completes successfully
  without returning an error.

## Examples

Drop an HTTP rule named `items_api`:

> Copy code
>
> ```
> DROP HTTP RULE items_api;
> ```
