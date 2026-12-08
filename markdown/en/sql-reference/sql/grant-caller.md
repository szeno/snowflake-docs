# GRANT CALLER

Grants [caller grants](/developer-guide/restricted-callers-rights#label-restricted-callers-rights-about-grants) to a role. If an executable owned by the role runs with restricted caller’s rights, it can only run with the caller’s privileges specified by the caller grants.

Variations of the GRANT CALLER command are as follows:

- GRANT CALLER: Grant caller grants on a specific object. Each caller grant created by the statement allows the executable to
  run with a specified privilege.
- GRANT ALL CALLER PRIVILEGES: Grant caller grants on a specific object. The caller grants created by the statement allow the
  executable to run with all of the caller’s privileges.
- GRANT INHERITED CALLER: Grant caller grants on all current and future objects of the same type when they share a common schema, database,
  or account. Each caller grant created by the statement allows the executable to run with a specified privilege.
- GRANT ALL INHERITED CALLER PRIVILEGES: Grant caller grants on all current and future objects of the same type when they share a common
  schema, database, or account. The caller grants created by the statement allow the executable to run with all of the caller’s privileges.
- GRANT CALLER DATABASE ROLE: Grant a caller grant for a shared database role. The executable can use that database role, or a
  role in its hierarchy, on the caller’s behalf. For details, see [Caller grants for shared database roles](/developer-guide/restricted-callers-rights#label-restricted-callers-rights-shared-database-roles).
- GRANT CALLER APPLICATION ROLE: Grant a caller grant for an application role in the `SNOWFLAKE` database. The executable can
  use that application role, or a role in its hierarchy, on the caller’s behalf. For details, see
  [Application roles in the SNOWFLAKE database](/developer-guide/restricted-callers-rights#label-restricted-callers-rights-snowflake-application-roles).

## Syntax

Copy code

```
GRANT CALLER <object_privilege> [ , <object_privilege> ... ]
  ON <object_type> <object_name>
  TO { ROLE | DATABASE ROLE | APPLICATION } <grantee_name>

GRANT ALL CALLER PRIVILEGES
  ON <object_type> <object_name>
  TO { ROLE | DATABASE ROLE | APPLICATION } <grantee_name>

GRANT INHERITED CALLER <object_privilege> [ , <object_privilege> ... ]
  ON ALL <object_type_plural>
  IN { ACCOUNT | DATABASE <db_name> | SCHEMA <schema_name> | APPLICATION <app_name> | APPLICATION PACKAGE <app_pkg_name> }
  TO { ROLE | DATABASE ROLE | APPLICATION } <grantee_name>

GRANT ALL INHERITED CALLER PRIVILEGES
  ON ALL <object_type_plural>
  IN { ACCOUNT | DATABASE <db_name> | SCHEMA <schema_name> | APPLICATION <app_name> | APPLICATION PACKAGE <app_pkg_name> }
  TO { ROLE | DATABASE ROLE | APPLICATION } <grantee_name>

GRANT CALLER DATABASE ROLE <name>
  TO { ROLE | DATABASE ROLE | APPLICATION } <grantee_name>

GRANT CALLER APPLICATION ROLE <name>
  TO { ROLE | DATABASE ROLE | APPLICATION } <grantee_name>
```

## Parameters

`object_privilege [ , object_privilege ... ]`
:   The object privileges that executables can run with. For a list of privileges for a specific object type, see
    [Access control privileges](/user-guide/security-access-control-privileges).

    Use a comma-delimited list to specify more than one object privilege.

`ON object_type object_name`
:   Allows an executable to run with the specified `object_privilege` when accessing the specified object (`object_name`). Use
    the singular form of `object_type`, for example, `TABLE` or `WAREHOUSE`.

`ON ALL object_type_plural IN ACCOUNT` or `ON ALL object_type_plural IN DATABASE db_name` or `ON ALL object_type_plural IN SCHEMA schema_name` or `ON ALL object_type_plural IN APPLICATION app_name` or `ON ALL object_type_plural IN APPLICATION PACKAGE app_pkg_name`
:   Allows an executable to run with object-level privileges when accessing an object of the specified type. Use the plural form of
    the object type, for example, `TABLES` or `WAREHOUSES`.

    You can use the GRANT statement to control access to all objects in the current account, or just objects in the specified
    database, schema, application, or application package.

`GRANT CALLER DATABASE ROLE name`
:   Allows an executable to use the specified
    [shared database role](/developer-guide/restricted-callers-rights#label-restricted-callers-rights-shared-database-roles), or a role in its hierarchy, on the
    caller’s behalf. The executable can perform any operation that the caller can perform with that database role or a
    role in its hierarchy. Operations the caller can perform only with other roles aren’t included.

    The identifier must be a shared database role, including database roles in the `SNOWFLAKE` database.
    Database roles that aren’t shared aren’t supported.

    If the identifier isn’t fully qualified in the form of `db_name.database_role_name`,
    the command looks for the database role in the current database for the session.

    This statement doesn’t grant the database role to anyone. The caller still needs the database role through
    [GRANT DATABASE ROLE](/sql-reference/sql/grant-database-role) or role inheritance.

`GRANT CALLER APPLICATION ROLE name`
:   Allows an executable to use the specified
    [application role in the `SNOWFLAKE` database](/developer-guide/restricted-callers-rights#label-restricted-callers-rights-snowflake-application-roles), or a role
    in its hierarchy, on the caller’s behalf. The executable can perform any operation that the caller can perform with
    that application role or a role in its hierarchy. Operations the caller can perform only with other roles aren’t
    included.

    The identifier must be an application role in the `SNOWFLAKE` database. Application roles in other apps aren’t
    supported.

    If the identifier isn’t fully qualified in the form of
    `SNOWFLAKE.application_role_name`, the command looks for the application role in the current
    application for the session.

    This statement doesn’t grant the application role to anyone. The caller still needs the application role through
    [GRANT APPLICATION ROLE](/sql-reference/sql/grant-application-role) or role inheritance.

`TO ROLE grantee_name` or `TO DATABASE ROLE grantee_name`
:   Owner of the executables that you want to secure with caller grants.

    If you specify a database role, privileges are limited to objects in the same database as the database role.

`TO APPLICATION app_name`
:   Specifies a Snowflake Native App as the grantee.

    Note

    If you specify IN ACCOUNT, not all object types are supported when using TO APPLICATION.
    Only the following objects are supported:

    - DATABASE
    - APPLICATION PACKAGE
    - APPLICATION
    - Object types that are contained within a database or schema.

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| MANAGE CALLER GRANTS | Account | The account-level MANAGE CALLER GRANTS privilege pertains to caller grants only. It does not allow you to grant privileges to roles. |
| Any privilege | All specified objects | You need at least one privilege on the objects specified in the caller grant. For example, granting a caller grant on a table requires that you have at least one privilege on that table. For `GRANT CALLER DATABASE ROLE`, you need at least one privilege on the imported database that contains the shared database role. For `GRANT CALLER APPLICATION ROLE`, you need at least one privilege on the `SNOWFLAKE` database. |

Expand

Show lessSee more

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Usage notes

- You can’t grant caller grants directly on objects inside an imported database, including objects in the `SNOWFLAKE` database.
  Use [`GRANT CALLER DATABASE ROLE`](/developer-guide/restricted-callers-rights#label-restricted-callers-rights-shared-database-roles) to let an executable use a shared
  database role, [`GRANT CALLER APPLICATION ROLE`](/developer-guide/restricted-callers-rights#label-restricted-callers-rights-snowflake-application-roles) to let an
  executable use an application role in the `SNOWFLAKE` database, or use inherited caller grants on the imported database
  (`GRANT INHERITED CALLER ... IN DATABASE`).
- `GRANT CALLER DATABASE ROLE` is supported only for shared database roles, including database roles in the `SNOWFLAKE`
  database. Snowflake returns an error if you specify a database role that isn’t shared.
- `GRANT CALLER APPLICATION ROLE` is supported only for application roles in the `SNOWFLAKE` database. Snowflake returns
  an error if you specify an application role in another app.
- If you specify `TO DATABASE ROLE`, caller grants are limited to objects in the same database as that database role.
  To let an executable use a shared database role or a `SNOWFLAKE` application role from a different imported database,
  grant the caller role to an account role.
- An executable can use the shared database role or `SNOWFLAKE` application role, or a role in its hierarchy, only when
  the caller can also use that role. If the caller can’t use that role or a role in its hierarchy, this caller grant has
  no effect.

## Examples

Executables owned by `owner_role` that access a `v1` view can run with the SELECT privilege on the view:

> Copy code
>
> ```
> GRANT CALLER SELECT ON VIEW v1 TO owner_role;
> ```

Executables owned by `owner_role` that access any table in the `db.sch` schema can run with the caller’s SELECT and INSERT privileges.

> Copy code
>
> ```
> GRANT INHERITED CALLER SELECT, INSERT ON ALL TABLES IN SCHEMA db.sch TO ROLE owner_role;
> ```

Executables owned by `owner_role` that access schemas in the current account can run with all of the caller’s privileges on the schemas.

> Copy code
>
> ```
> GRANT ALL INHERITED CALLER PRIVILEGES ON ALL SCHEMAS IN ACCOUNT TO ROLE owner_role;
> ```

Executables owned by the `db.r` database role that access the `db.sch1.t1` table can run with the SELECT privilege on the table.

> Copy code
>
> ```
> GRANT CALLER SELECT ON TABLE db.sch1.t1 TO DATABASE ROLE db.r;
> ```

Executables owned by `owner_role` that access the `my_db` database can run with all of the caller’s privileges on the database.

> Copy code
>
> ```
> GRANT ALL CALLER PRIVILEGES ON DATABASE my_db TO ROLE owner_role;
> ```

Executables owned by `owner_role` can use the shared database role `imported_db.shared_dbr`, or a role in its
hierarchy, on the caller’s behalf. The caller must also have that database role.

> Copy code
>
> ```
> GRANT CALLER DATABASE ROLE imported_db.shared_dbr TO ROLE owner_role;
> ```

Executables owned by `owner_role` can use the `SNOWFLAKE.CORTEX_USER` database role on the caller’s behalf, which lets
them call Cortex AI functions.

> Copy code
>
> ```
> GRANT CALLER DATABASE ROLE SNOWFLAKE.CORTEX_USER TO ROLE owner_role;
> ```

Executables owned by `owner_role` can use the `SNOWFLAKE.PROFILER_USER` application role, or a role in its hierarchy, on the
caller’s behalf. The caller must also have that application role.

> Copy code
>
> ```
> GRANT CALLER APPLICATION ROLE SNOWFLAKE.PROFILER_USER TO ROLE owner_role;
> ```
