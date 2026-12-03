# ALTER HTTP RULE

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Replaces the specification of an existing [HTTP rule](/user-guide/http-rules).

See also:
:   [CREATE HTTP RULE](/sql-reference/sql/create-http-rule), [DROP HTTP RULE](/sql-reference/sql/drop-http-rule), [DESCRIBE HTTP RULE](/sql-reference/sql/desc-http-rule),
    [SHOW HTTP RULES](/sql-reference/sql/show-http-rules)

## Syntax

Copy code

```
ALTER HTTP RULE [ IF EXISTS ] <name> SET SPECIFICATION = { '<yaml>' | $$<yaml>$$ }
```

## Parameters

`name`
:   Specifies the identifier of the HTTP rule.

    If the identifier contains spaces or special characters, the entire string must be enclosed in double quotes. Identifiers enclosed in
    double quotes are case-sensitive.

`SET SPECIFICATION = { 'yaml' | $$yaml$$ }`
:   Replaces the specification of the HTTP rule. The new specification isn’t merged with the current one; requests that only the current
    specification allows are no longer allowed.

    For the format, see [Specification format](/sql-reference/sql/create-http-rule#label-create-http-rule-specification).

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

- Every external access integration that names the HTTP rule uses the new specification. As with network rules, sandboxes that are
  already running pick up the change within a few minutes.
- You can’t rename an HTTP rule, unset its specification, or set a comment or tags on it.
- Regarding metadata:

  Attention

  Customers should ensure that no personal data (other than for a User object), sensitive data, export-controlled data, or other regulated data is entered as metadata when using the Snowflake service. For more information, see [Metadata fields in Snowflake](/sql-reference/metadata).

## Example

Replace the specification of the HTTP rule `items_api` so that it allows only reading items:

Copy code

```
ALTER HTTP RULE items_api SET SPECIFICATION = $$
matches:
  - destination: {type: HOST_PORT, value: example.com}
    tls:
      http:
        - {method: GET, path: '/v2/items/[0-9]+'}
$$;
```
