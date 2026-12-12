# Native availability of Snowflake Data Clean Rooms: Access control

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

With native availability, you control access to collaborations and offerings with standard Snowflake access control, in the same
way that you control access to other objects in your account. You grant privileges to account roles with `GRANT` statements, and you
can review and revoke them with `SHOW GRANTS` and `REVOKE`.

Access is controlled at three levels:

- **Account privileges** control which roles can create collaborations and which roles can join them.
- **Schema and offering privileges** control which roles can create offerings, add and drop versions, and use offerings in
  collaborations.
- **Ownership and application roles** control which roles can work inside each collaboration, for example to view datasets, approve
  requests, or run analyses.

These privileges are separate from collaboration roles, such as owner, data provider, and analysis runner, which the collaboration
specification assigns to each collaborator account. Snowflake privileges determine which users and roles in your account can act on
your account’s behalf. Collaboration roles determine what your account can do in the collaboration. For more information about
collaboration roles, see [Collaborator roles in Collaboration Data Clean Rooms](/user-guide/cleanrooms/roles).

For general information about Snowflake access control, see [Overview of access control](/user-guide/security-access-control-overview).

## Account privileges

To create or join a collaboration, a role needs one of the following account-level privileges:

| Privilege | Description |
| --- | --- |
| `CREATE COLLABORATION` | Enables creating a collaboration with `CREATE COLLABORATION ... AS`. The role owns the collaboration object, and your account becomes the collaboration owner. |
| `IMPORT COLLABORATION` | Enables joining a collaboration with `CREATE COLLABORATION ... FROM LISTING`. |

Expand

Show lessSee more

The `ACCOUNTADMIN` role, or another role with the `MANAGE GRANTS` privilege, can grant these privileges. For example:

Copy code

```
GRANT CREATE COLLABORATION ON ACCOUNT TO ROLE dcr_admin;
GRANT IMPORT COLLABORATION ON ACCOUNT TO ROLE dcr_admin;
```

## Offering privileges

Offerings are schema-level objects, so access to them works in the same way as access to other schema-level objects, such as tables
and views. Privileges on the schema control who can create offerings, and privileges on each offering control who can use it.

### Privileges for creating offerings

To create an offering, a role needs the `USAGE` privilege on the database and schema that contain the offering, and the privilege
for the offering type on the schema:

| Privilege | Description |
| --- | --- |
| `CREATE COLLABORATION DATA OFFERING` | Enables creating data offerings in the schema. |
| `CREATE COLLABORATION TEMPLATE OFFERING` | Enables creating template offerings in the schema. |
| `CREATE COLLABORATION CODE OFFERING` | Enables creating code offerings in the schema. |

Expand

Show lessSee more

For example, the following statements let the `dcr_admin` role create offerings of all three types in the `dcr_db.offerings`
schema:

Copy code

```
GRANT USAGE ON DATABASE dcr_db TO ROLE dcr_admin;
GRANT USAGE ON SCHEMA dcr_db.offerings TO ROLE dcr_admin;
GRANT CREATE COLLABORATION DATA OFFERING ON SCHEMA dcr_db.offerings TO ROLE dcr_admin;
GRANT CREATE COLLABORATION TEMPLATE OFFERING ON SCHEMA dcr_db.offerings TO ROLE dcr_admin;
GRANT CREATE COLLABORATION CODE OFFERING ON SCHEMA dcr_db.offerings TO ROLE dcr_admin;
```

Creating a data offering also requires that your role can access the data that the offering references. When you create a data
offering or add a version to one, your primary role must have the following privileges:

- `SELECT` on every table or view in the `data_object_fqn` fields of the specification.
- `APPLY` on every policy in the `freeform_sql_policies` field of the specification.

### Privileges for using offerings

The role that creates an offering owns it. To let other roles work with an offering, grant them the `USAGE` privilege on the
offering. The following table describes the privileges on an offering:

| Privilege | Description |
| --- | --- |
| `OWNERSHIP` | Held by the role that creates the offering. Grants full control over the offering, including adding and dropping versions with `ALTER COLLABORATION <type> OFFERING` and dropping the offering with `DROP COLLABORATION <type> OFFERING`. Includes `USAGE`. |
| `USAGE` | Enables using the offering in a collaboration, and viewing the offering’s versions and specifications with `SHOW VERSIONS IN COLLABORATION <type> OFFERING` and `DESCRIBE COLLABORATION <type> OFFERING`. This is the only privilege that you can grant or revoke on an offering. |

Expand

Show lessSee more

A role uses an offering in a collaboration when it does any of the following:

- Names the offering in the specification of a collaboration that it creates.
- Joins a collaboration with `ADD ALL OFFERINGS`, which shares every requested data offering.
- Adds the offering to a collaboration with the `ADD_DATA_OFFERING` or `ADD_TEMPLATE_REQUEST` procedure.

You can grant privileges on a single offering or on all existing offerings of a type in a schema or database. For example:

Copy code

```
-- A single offering
GRANT USAGE ON COLLABORATION DATA OFFERING dcr_db.offerings.customers TO ROLE dcr_operator;
GRANT USAGE ON COLLABORATION TEMPLATE OFFERING dcr_db.offerings.status_counts TO ROLE dcr_operator;

-- All existing data offerings in a schema
GRANT USAGE ON ALL COLLABORATION DATA OFFERINGS IN SCHEMA dcr_db.offerings TO ROLE dcr_operator;
```

When you grant privileges on all existing offerings, you specify the offering type: `DATA`, `TEMPLATE`, or `CODE`.

To see which roles have privileges on an offering, use `SHOW GRANTS`:

Copy code

```
SHOW GRANTS ON COLLABORATION DATA OFFERING dcr_db.offerings.customers;
```

## Collaboration access

The role that creates or joins a collaboration owns the collaboration object in your account. The owning role can do the following:

- Call every procedure in the collaboration.
- Leave or tear down the collaboration with
  [ALTER COLLABORATION](/user-guide/cleanrooms/native/reference#label-dcr-native-alter-collaboration). If your account joined
  the collaboration, `ALTER COLLABORATION ... LEAVE` removes your account from the collaboration. If your account is the
  collaboration owner, `ALTER COLLABORATION ... TEARDOWN` terminates the collaboration for all collaborators.
- Drop the collaboration object with `DROP COLLABORATION` after the collaboration is removed.
- Grant the collaboration’s application roles to other roles.

A role has access to a collaboration if it owns the collaboration object or has been granted at least one of the collaboration’s
[application roles](#label-dcr-native-application-roles). `SHOW COLLABORATIONS` lists only the collaborations that your current
role has access to.

## Application roles

Application roles let you give other roles in your account access to a collaboration without transferring ownership. For example,
you might let a team of analysts view a collaboration’s datasets and run analyses, while a separate administrator role approves
template requests.

Each collaboration has the following application roles. Each role lets its grantees call a specific set of the collaboration’s
procedures:

| Application role | Procedures that grantees can call |
| --- | --- |
| `COLLABORATION_VIEWER` | `GET_DETAILS`, `GET_COLLABORATORS`, `GET_CONFIGURATION`, `VIEW_DATASETS`, `VIEW_TEMPLATES`, `VIEW_CODE_SPECS`, `VIEW_IDENTITY_DATASETS`, `VIEW_UPDATE_REQUESTS`, and `VIEW_ACTIVITY_HISTORY` |
| `COLLABORATION_OPERATOR` | `SET_CONFIGURATION`, `ADD_DATA_OFFERING`, `REMOVE_DATA_OFFERING`, `ADD_TEMPLATE_REQUEST`, `REMOVE_TEMPLATE`, `APPROVE_UPDATE_REQUEST`, `REJECT_UPDATE_REQUEST`, `EDIT`, and `VIEW_UPDATE_REQUESTS` |
| `COLLABORATION_RUNNER` | `RUN` and `RUN_ML_JOB_ACTION` |

Expand

Show lessSee more

To grant an application role, use the `GRANT APPLICATION ROLE` command, and qualify the role name with the collaboration name. For
example, the following statements let the `analyst` role view the `my_collab` collaboration and run analyses in it:

Copy code

```
GRANT APPLICATION ROLE my_collab.COLLABORATION_VIEWER TO ROLE analyst;
GRANT APPLICATION ROLE my_collab.COLLABORATION_RUNNER TO ROLE analyst;
```

Keep the following points in mind when you grant application roles:

- The application roles don’t include each other. For example, `COLLABORATION_RUNNER` doesn’t include `COLLABORATION_VIEWER`.
  An analyst who runs analyses usually also needs `COLLABORATION_VIEWER`, so they can look up the datasets and templates to use.
- Application roles don’t change what your account can do in the collaboration. Your account’s collaboration role still applies,
  regardless of which application roles you hold. For example, only the collaboration owner can call `EDIT`, and only analysis
  runners can run analyses.
- `SHOW APPLICATION ROLES` lists additional application roles that Snowflake uses internally. Grant only the application roles in
  the preceding table.

## Additional requirements

Enabling external table analysis requires privileges beyond the ones described in the previous sections.

To let a collaboration analyze data in external tables or Apache Iceberg™ tables, you enable external table analysis with the
`SET_CONFIGURATION` procedure. The role that calls the procedure must have the `MANAGE FIREWALL_CONFIGURATION` privilege on the
account, and you must grant the collaboration permission to use that privilege:

Copy code

```
GRANT CALLER MANAGE FIREWALL_CONFIGURATION ON ACCOUNT TO APPLICATION my_collab;

CALL my_collab.COLLABORATION.SET_CONFIGURATION('EXTERNAL_TABLE_ANALYSIS', 'true');
```

## Example: Separate administration from analysis

In this example, two roles divide the work in a collaboration:

- `dcr_admin` creates offerings, creates and joins collaborations, and approves requests. Because it creates or joins the
  collaboration, it owns the collaboration object in your account and can call every procedure.
- `analyst` can view the collaboration’s datasets and templates and run analyses, but it can’t change the collaboration.

Copy code

```
USE ROLE ACCOUNTADMIN;
CREATE ROLE IF NOT EXISTS dcr_admin;
CREATE ROLE IF NOT EXISTS analyst;

GRANT CREATE COLLABORATION ON ACCOUNT TO ROLE dcr_admin;
GRANT IMPORT COLLABORATION ON ACCOUNT TO ROLE dcr_admin;
GRANT USAGE ON DATABASE dcr_db TO ROLE dcr_admin;
GRANT USAGE ON SCHEMA dcr_db.offerings TO ROLE dcr_admin;
GRANT CREATE COLLABORATION DATA OFFERING ON SCHEMA dcr_db.offerings TO ROLE dcr_admin;
GRANT CREATE COLLABORATION TEMPLATE OFFERING ON SCHEMA dcr_db.offerings TO ROLE dcr_admin;
```

After `dcr_admin` creates or joins the `my_collab` collaboration, it grants the viewer and runner application roles to `analyst`:

Copy code

```
USE ROLE dcr_admin;
GRANT APPLICATION ROLE my_collab.COLLABORATION_VIEWER TO ROLE analyst;
GRANT APPLICATION ROLE my_collab.COLLABORATION_RUNNER TO ROLE analyst;
```

To run analyses, `analyst` also needs the `USAGE` privilege on a warehouse.

## Next steps

For the syntax of the commands and procedures on this page, and the access requirements of each one, see
[API reference](/user-guide/cleanrooms/native/reference).
