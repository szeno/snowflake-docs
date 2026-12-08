# REVOKE CALLER

Revokes privileges that were previously granted to an executable owner using a
[caller grant](/developer-guide/restricted-callers-rights#label-restricted-callers-rights-about-grants).

Variations of the REVOKE CALLER command are as follows:

- REVOKE CALLER: Revoke specific privileges on a specific object.
- REVOKE ALL CALLER PRIVILEGES: Revoke all privileges on a specific object. The executable will not be
  able to run with any privileges from the caller when it tries to access the object.
- REVOKE INHERITED CALLER: Revoke caller grants on all current and future objects of the same type when they share a common schema, database,
  or account. Only privileges in a specified list are revoked.
- REVOKE ALL INHERITED CALLER PRIVILEGES: Revoke caller grants on all current and future objects of the same type when they share a common
  schema, database, or account. All privileges are revoked; the executable will not be able to run with any privileges from the caller.
- REVOKE CALLER DATABASE ROLE: Revoke a caller grant for a shared database role. The executable can no longer use that
  database role, or a role in its hierarchy, on the caller’s behalf.
- REVOKE CALLER APPLICATION ROLE: Revoke a caller grant for an application role in the `SNOWFLAKE` database. The executable
  can no longer use that application role, or a role in its hierarchy, on the caller’s behalf.

## Syntax

Copy code

```
REVOKE CALLER <object_privilege> [ , <object_privilege> ... ]
  ON <object_type> <object_name>
  FROM { ROLE | DATABASE ROLE } <grantee_name>

REVOKE ALL CALLER PRIVILEGES
  ON <object_type> <object_name>
  FROM { ROLE | DATABASE ROLE } <grantee_name>

REVOKE INHERITED CALLER <object_privilege> [ , <object_privilege> ... ]
  ON ALL <object_type_plural>
  IN { ACCOUNT | DATABASE <db_name> | SCHEMA <schema_name> | APPLICATION <app_name> | APPLICATION PACKAGE <app_pkg_name> }
  FROM { ROLE | DATABASE ROLE } <grantee_name>

REVOKE ALL INHERITED CALLER PRIVILEGES
  ON ALL <object_type_plural>
  IN { ACCOUNT | DATABASE <db_name> | SCHEMA <schema_name> | APPLICATION <app_name> | APPLICATION PACKAGE <app_pkg_name> }
  FROM { ROLE | DATABASE ROLE } <grantee_name>

REVOKE CALLER DATABASE ROLE <name>
  FROM { ROLE | DATABASE ROLE } <grantee_name>

REVOKE CALLER APPLICATION ROLE <name>
  FROM { ROLE | DATABASE ROLE } <grantee_name>
```

## Parameters

`object_privilege [ , object_privilege ... ]`
:   The object privileges that you want to revoke. Executables owned by the specified role can no longer
    run with these privileges. For a list of privileges for a specific object type, see [Access control privileges](/user-guide/security-access-control-privileges).

    Use a comma-delimited list to specify more than one object privilege.

`ON object_type object_name`
:   The object, including its type, that you want to revoke privileges for. Use the singular form of `object_type`, for example, `TABLE` or `WAREHOUSE`.

`ON ALL object_type_plural IN ACCOUNT` or `ON ALL object_type_plural IN DATABASE db_name` or `ON ALL object_type_plural IN SCHEMA schema_name` or `ON ALL object_type_plural IN APPLICATION app_name` or `ON ALL object_type_plural IN APPLICATION PACKAGE app_pkg_name`
:   Revokes privileges on all objects of a certain type. Use the plural form of the object type, for example, `TABLES` or `WAREHOUSES`.

    You can use the REVOKE statement to revoke access to all objects in the current account or just to objects in the specified database,
    schema, application, or application package.

`REVOKE CALLER DATABASE ROLE name`
:   Revokes a caller grant for a [shared database role](/developer-guide/restricted-callers-rights#label-restricted-callers-rights-shared-database-roles).
    Executables owned by the grantee can no longer use that database role, or a role in its hierarchy, on the caller’s
    behalf.

    If the identifier isn’t fully qualified in the form of `db_name.database_role_name`,
    the command looks for the database role in the current database for the session.

`REVOKE CALLER APPLICATION ROLE name`
:   Revokes a caller grant for an
    [application role in the `SNOWFLAKE` database](/developer-guide/restricted-callers-rights#label-restricted-callers-rights-snowflake-application-roles).
    Executables owned by the grantee can no longer use that application role, or a role in its hierarchy, on the caller’s
    behalf.

    If the identifier isn’t fully qualified in the form of
    `SNOWFLAKE.application_role_name`, the command looks for the application role in the current
    application for the session.

`FROM ROLE grantee_name` or `FROM DATABASE ROLE grantee_name`
:   Executable owner who was previously granted a caller grant.

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| MANAGE CALLER GRANTS | Account | The account-level MANAGE CALLER GRANTS privilege pertains to caller grants only. It does not allow you to revoke privileges from roles. |
| Any privilege | All specified objects | You need at least one privilege on the objects specified in the REVOKE command. For example, revoking a caller grant on a table requires that you have at least one privilege on that table. For `REVOKE CALLER DATABASE ROLE`, you need at least one privilege on the imported database that contains the shared database role. For `REVOKE CALLER APPLICATION ROLE`, you need at least one privilege on the `SNOWFLAKE` database. |

Expand

Show lessSee more

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Usage notes

- `REVOKE CALLER DATABASE ROLE` revokes only the caller grant for that shared database role. The caller keeps the database
  role itself, which they can still use outside the executable. To take that away, use
  [REVOKE DATABASE ROLE](/sql-reference/sql/revoke-database-role).
- `REVOKE CALLER APPLICATION ROLE` revokes only the caller grant for that `SNOWFLAKE` application role. The caller keeps
  the application role itself, which they can still use outside the executable. To take that away, use
  [REVOKE APPLICATION ROLE](/sql-reference/sql/revoke-application-role).

## Examples

Executables owned by `owner_role` can no longer run with the caller’s privileges when they access views in the current account.

> Copy code
>
> ```
> REVOKE ALL INHERITED CALLER PRIVILEGES ON ALL VIEWS IN ACCOUNT FROM ROLE owner_role;
> ```

Executables owned by `owner_role` can no longer run with the USAGE privilege when they access the `db.sch1` schema.

> Copy code
>
> ```
> REVOKE CALLER USAGE ON SCHEMA db.sch1 FROM ROLE owner_role;
> ```

Executables owned by `owner_role` can no longer use the shared database role `imported_db.shared_dbr`, or a role in
its hierarchy, on the caller’s behalf.

> Copy code
>
> ```
> REVOKE CALLER DATABASE ROLE imported_db.shared_dbr FROM ROLE owner_role;
> ```

Executables owned by `owner_role` can no longer use the `SNOWFLAKE.PROFILER_USER` application role, or a role in its
hierarchy, on the caller’s behalf.

> Copy code
>
> ```
> REVOKE CALLER APPLICATION ROLE SNOWFLAKE.PROFILER_USER FROM ROLE owner_role;
> ```
