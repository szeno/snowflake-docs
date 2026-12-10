# Business Ontology access control

[Preview Feature — Open](/release-notes/preview-features)

Business Ontology public preview is rolling out in phases, so it might not be available in your account or region yet.

Business Ontology public preview is rolling out in phases. After
[Business Ontology](/user-guide/snowflake-horizon/business-ontology) is enabled for your account, grant `CREATE ONTOLOGY DOMAIN` on the account to the roles that create top-level domains, and
grant privileges to roles on individual ontology domains. A domain is the smallest grantable unit inside the ontology:
you can’t grant privileges on an individual node, relationship, or representation.

This topic describes the access model for the preview. For general role-based access control concepts, see
[Overview of Access Control](/user-guide/security-access-control-overview).

## Domain privileges

The following privileges control access to an ontology domain:

| Privilege | Usage |
| --- | --- |
| `READ` | Allows a role to read approved and deprecated nodes, their visible relationships, and their representations. Doesn’t allow reading drafts or changing content. |
| `SUGGEST` | Allows a role to read approved and deprecated nodes, their visible relationships, and their representations, and to propose changes for review: draft new nodes, draft edits to existing nodes, and draft relationships and representations. The role can read, edit, and discard the drafts it creates, but can’t approve any draft, including its own, and can’t change published content. |
| `MODIFY` | Allows a role to read published content, create and read drafts, approve changes, edit and delete nodes, manage relationships and representations, and change the domain’s comment. |
| `OWNERSHIP` | Includes `READ`, `SUGGEST`, and `MODIFY` and allows a role to drop the domain. |
| `ALL [ PRIVILEGES ]` | Grants all domain privileges except `OWNERSHIP`. This includes `USAGE`, which currently has no effect on a domain. Doesn’t allow a role to drop the domain. |

Expand

Show lessSee more

Important

To separate proposing a change from approving it, grant `SUGGEST` to the roles that propose changes and `MODIFY`
only to the roles that review them. A role with `SUGGEST` can’t approve its own drafts, and after one of its
drafts is approved, the role can no longer edit or delete that node directly.

`MODIFY` by itself doesn’t separate the two: a role with `MODIFY` can approve its own drafts. If your organization
requires a different reviewer for those roles, enforce that requirement through your review process.

A Cortex Agent that runs SQL does so as the caller’s role, so an agent called by a role with `SUGGEST` can create
drafts in that domain. Give roles that only call agents `READ`. See
[What the SQL tool can run](/user-guide/snowflake-horizon/business-ontology-search-agents#label-business-ontology-agents-readonly).

## Account privilege for creating top-level domains

The following privilege on the account controls which roles can create a top-level domain, which is a domain that
isn’t inside another domain:

| Privilege | Usage |
| --- | --- |
| `CREATE ONTOLOGY DOMAIN` | Allows a role to create a top-level domain. The role that creates the domain owns it. Doesn’t apply to subdomains, which require `OWNERSHIP` of the parent domain. |

Expand

Show lessSee more

- `ACCOUNTADMIN` has this privilege by default. In an organization account, `GLOBALORGADMIN` also has it.
- The privilege must be held by the primary role. Secondary roles aren’t considered, because the role that creates a
  domain becomes its owner. Run [USE ROLE](/sql-reference/sql/use-role) to switch to a role that has the privilege
  before you create the domain.
- The privilege applies however you create the domain: with the `CREATE ONTOLOGY DOMAIN` command, in
  Snowsight, or with [Snowflake CoCo](/user-guide/snowflake-horizon/business-ontology#label-business-ontology-coco).
- Granting or revoking the privilege doesn’t change existing domains, which keep their owners and grants.

## Privileges required for operations

The following table lists the required privileges for each operation:

| Operation | Required privilege |
| --- | --- |
| Create a top-level domain. | `CREATE ONTOLOGY DOMAIN` on the account, held by the primary role. |
| Create a subdomain. | `OWNERSHIP` of the parent domain, held by the primary role or a role it inherits. `MODIFY` isn’t sufficient. |
| Change a domain’s comment. | `MODIFY` on the domain. |
| Apply a tag to a domain. | `MODIFY` on the domain and `APPLY` on the tag. |
| Drop a domain. | `OWNERSHIP` on the domain. `MODIFY` and `ALL PRIVILEGES` aren’t sufficient. |
| Create a draft node. | `SUGGEST` or `MODIFY` on the containing domain. |
| Propose an edit to an approved node. | `SUGGEST` or `MODIFY` on the containing domain, or ownership of the node. |
| Read, edit, or discard a draft node. | `MODIFY` on the containing domain, or ownership of the node. A role with `SUGGEST` owns the drafts it creates, and can read, edit, and discard those drafts. |
| Approve a draft node, or change its status from draft. | `MODIFY` on the containing domain. Ownership of the node isn’t sufficient. |
| Edit, delete, or tag an approved or deprecated node, or apply or reject a proposed edit. | `MODIFY` on the containing domain. Ownership of the node isn’t sufficient. |
| Read an approved or deprecated node. | `READ`, `SUGGEST`, or `MODIFY` on the containing domain. |
| Draft a relationship for review. | For each endpoint node: `SUGGEST` or `MODIFY` on its domain, or ownership of the node. |
| Create or approve a relationship. | For each endpoint node: `MODIFY` on its domain, or ownership of that node while it is a draft. |
| Delete a relationship. | For each endpoint node: `MODIFY` on its domain, or ownership of that node while it is a draft. |
| Draft a representation for review. The representation links a node to a table, view, column, or Semantic View. | `SUGGEST` or `MODIFY` on the node’s domain, or ownership of the node. |
| Create or approve a representation that links a node to a table, view, column, or Semantic View. | `MODIFY` on the node’s domain, or ownership of the node while it is a draft. |
| Read the ontology graph. | `READ`, `SUGGEST`, or `MODIFY` on each domain whose published nodes the role needs to see. A relationship is visible only when both endpoint nodes are visible. |

Expand

Show lessSee more

The role that creates a node owns it. Node ownership isn’t a separately grantable node-level privilege: it lets the
author work on its draft. After the node is approved, directly editing, deleting, or tagging it requires `MODIFY`
on the domain. The owner can still propose an edit. Use domain grants to delegate access to other roles.

There isn’t a separate privilege for choosing a relationship type. Creating a relationship requires permission on
both endpoint nodes, regardless of the type. For supported types and custom labels, see
[Business Ontology relationships](/user-guide/snowflake-horizon/business-ontology-relationships).

## Grant the privilege to create top-level domains

To let a curator role create top-level domains, grant `CREATE ONTOLOGY DOMAIN` on the account. Run the grant using a
role authorized to grant account privileges, such as `ACCOUNTADMIN`:

Copy code

```
GRANT CREATE ONTOLOGY DOMAIN ON ACCOUNT TO ROLE ontology_admin;
```

To stop a role from creating top-level domains:

Copy code

```
REVOKE CREATE ONTOLOGY DOMAIN ON ACCOUNT FROM ROLE ontology_admin;
```

## Transfer ownership of a domain

You need to transfer ownership only if you want to restrict who can see or change a domain. For example, if a broadly
granted role like `PUBLIC` created it, move it to a dedicated curator role, and then grant `READ`, `SUGGEST`, or
`MODIFY` only to the roles that need them.

If the domain has other grants, the transfer fails unless you include `COPY CURRENT GRANTS`, which keeps them, or
`REVOKE CURRENT GRANTS`, which removes them. To keep the grants, run the transfer with a role that has the
`MANAGE GRANTS` privilege, such as `SECURITYADMIN` or `ACCOUNTADMIN`. Owning the domain isn’t enough unless the role
that receives ownership is also active in your session:

Copy code

```
GRANT OWNERSHIP ON ONTOLOGY DOMAIN finance TO ROLE ontology_admin COPY CURRENT GRANTS;
```

Then grant domain privileges to any other roles that need them.

Transferring a domain doesn’t change who owns its nodes. The previous owner keeps ownership of the drafts it created,
so it can still read, edit, and discard them. A role with `MODIFY` on the domain can approve or discard them.

## Grant access to a domain

The following examples assume that the `finance` domain and the named roles already exist. Run the grants using a
role authorized to grant privileges on that domain.

Domain names in these commands aren’t case-sensitive: `finance`, `Finance` and `"FINANCE"` name the same domain.
Double-quote a name that contains spaces or other special characters, for example
`GRANT READ ON ONTOLOGY DOMAIN "Customer Success" TO ROLE ontology_reader;`. If two domains have names that differ
only in case, the name that matches exactly is used.

To let a reader role read published content without changing it:

Copy code

```
GRANT READ ON ONTOLOGY DOMAIN finance TO ROLE ontology_reader;
```

To let a contributor role read published content and propose changes for a steward to review:

Copy code

```
GRANT SUGGEST ON ONTOLOGY DOMAIN finance TO ROLE finance_contributor;
```

To let a steward role read published content, create drafts, and approve and manage changes:

Copy code

```
GRANT MODIFY ON ONTOLOGY DOMAIN finance TO ROLE finance_steward;
```

To limit a steward role to proposing changes, grant `SUGGEST` and then remove the domain-level `MODIFY` grant:

Copy code

```
GRANT SUGGEST ON ONTOLOGY DOMAIN finance TO ROLE finance_steward;
REVOKE MODIFY ON ONTOLOGY DOMAIN finance FROM ROLE finance_steward;
```

Removing this grant doesn’t remove other authorization, such as ownership or privileges inherited from another
role. Review those sources of access before treating the role as limited to proposing changes.

## View grants on a domain

To list the roles that hold privileges on a domain, including its owner, run
[SHOW GRANTS](/sql-reference/sql/show-grants) on the domain. Your role must hold a privilege on the domain:

Copy code

```
SHOW GRANTS ON ONTOLOGY DOMAIN finance;
```

To list the domain privileges granted to a role, run SHOW GRANTS for the role. Each domain grant appears with the
domain in the `name` column:

Copy code

```
SHOW GRANTS TO ROLE finance_steward;
```

In both outputs, the `granted_on` column shows `GLOSSARY_DOMAIN` for an ontology domain.

`SHOW GRANTS TO ROLE` also lists the `CREATE ONTOLOGY DOMAIN` account privilege when the role holds it.

`SHOW GRANTS TO ROLE` lists only the grants made directly to the role. It doesn’t list privileges the role inherits
from roles granted to it. To confirm what a role can do in a domain, use that role to inspect the domain or node.

## Preview limitations

The following limitations apply to access control in this preview:

- **Dropping a domain:** Dropping a domain requires `OWNERSHIP`, and there’s no `UNDROP` operation, so a dropped
  domain can’t be restored.
- **Denied lookups:** Looking up a domain by name without the required privilege returns a not-found result. Check
  domain grants before concluding that the domain doesn’t exist.
- **Search results:** A role can find a node in Business Ontology search when it has `READ`, `SUGGEST`, `MODIFY`, or
  `OWNERSHIP` on the node’s domain. A grant or revoke shows up in search results at the next index refresh. See
  [Use Business Ontology search in a Cortex Agent](/user-guide/snowflake-horizon/business-ontology-search-agents).
- **Access through Cortex Sense:** Serving checks `USAGE` on the Cortex Sense context, not `READ` on the domain, so
  users with `USAGE` on a linked context can see governed definitions from domains they can’t read. See
  [Context access](/user-guide/snowflake-horizon/business-ontology-agents#label-business-ontology-agents-context-access).
