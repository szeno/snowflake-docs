# Dec 7, 2026: Caller grants for shared database roles and SNOWFLAKE application roles

You can now grant a caller grant for a shared database role, or for an application role in the
`SNOWFLAKE` database. An executable that runs with restricted caller’s rights can then use that
role, or a role in its hierarchy, on the caller’s behalf.

This is useful when a provider shares objects in an imported database: you can’t grant a
caller grant on those objects individually, and an inherited caller grant on the imported
database covers every object of that type. The same restriction applies to objects in the
`SNOWFLAKE` database. The caller still needs the database role or application role through
[GRANT DATABASE ROLE](/sql-reference/sql/grant-database-role),
[GRANT APPLICATION ROLE](/sql-reference/sql/grant-application-role), or role inheritance.
`GRANT CALLER DATABASE ROLE` supports only shared database roles, including database roles in
the `SNOWFLAKE` database. `GRANT CALLER APPLICATION ROLE` supports only application roles in
the `SNOWFLAKE` database.

For more information, see the following topics:

- [Caller grants for shared database roles](/developer-guide/restricted-callers-rights#label-restricted-callers-rights-shared-database-roles)
- [Application roles in the SNOWFLAKE database](/developer-guide/restricted-callers-rights#label-restricted-callers-rights-snowflake-application-roles)
- [GRANT CALLER](/sql-reference/sql/grant-caller)
