# Privileges

Snowflake App Runtime adds the Application Service object for running deployed
apps. The [deploy pipeline](/developer-guide/snowflake-app-runtime/deploy)
packages your application during the build phase and creates the service in the
deploy phase. You don’t provision build or packaging infrastructure yourself.

Have an account administrator set up
[account or role defaults](/developer-guide/snowflake-app-runtime/account-admin-setup)
so `snow app setup` writes a shared database into each project’s `app.yml`.
`snow app deploy` then deploys to whatever `app.yml` says. Until an administrator
sets defaults, `snow app setup` uses your
[personal database](/user-guide/personal-databases), which you can’t share with
other roles.

This topic covers Application Service privileges and what deploy roles need.

## Application Service privileges

Use these privileges to share, operate, and monitor deployed apps. For grant
examples, see [Share a Snowflake App Runtime app](/developer-guide/snowflake-app-runtime/access-control).

| Privilege | Effect |
| --- | --- |
| USAGE | Appear in `SHOW APPLICATION SERVICES` results and access public endpoints exposed by the service. |
| MONITOR | View runtime status and read container logs with [SYSTEM$GET\_APPLICATION\_SERVICE\_LOGS](/sql-reference/functions/system_get_application_service_logs). |
| OPERATE | `ALTER APPLICATION SERVICE` (`SUSPEND`, `RESUME`, `UPGRADE`, `SET`, `UNSET`). For apps on serverless compute (Public Preview), `DISABLE` and `ENABLE` replace `SUSPEND` and `RESUME`. |
| OWNERSHIP | `DROP` the service. The owning role also implicitly has every other privilege on the service. |

Expand

Show lessSee more

Starting with the 10.44 release, to open an app or call its public endpoints, a
role must have `USAGE` on the Application Service or own the service. `MONITOR`
and `OPERATE` don’t grant this access. For more information, see
[Snowflake App Runtime: Opening an app requires USAGE on the Application Service](/release-notes/bcr-bundles/un-bundled/bcr-2491).

You can grant `USAGE`, `MONITOR`, and `OPERATE` on one Application Service, on
all of them in a schema, or on those created later. See
[Grant access to many apps](/developer-guide/snowflake-app-runtime/access-control#label-snowflake-app-runtime-access-control-bulk-grants).

## Deploy with the CLI

For the recommended team path (`snow app setup` writes a shared database from the
account or role defaults into `app.yml`, then `snow app deploy` deploys there), you need:

- Account or role defaults set in
  [Account administrator setup for Snowflake App Runtime](/developer-guide/snowflake-app-runtime/account-admin-setup)
  (or equivalent grants on the database, schema, and warehouse in `app.yml`).
- A deploy role that has role defaults, or that gets the account defaults’
  grants through `PUBLIC` (or equivalent privileges).
- A project with an `app.yml` file.

Personal-database deploys don’t require administrator setup, but you can’t share
apps deployed there. See
[Getting started with Snowflake App Runtime](/developer-guide/snowflake-app-runtime/getting-started).

Saving defaults in Snowsight grants the deploy privileges: role defaults grant them
to the role, and account defaults grant them to `PUBLIC`. When you run
`snow app deploy`, Snowflake provisions the artifact repository and runs the
remote build for you.

### The deploy role is the owner role

The role that first deploys an app owns it for the app’s lifetime, and the
app’s owner’s rights queries run as that role. Ownership can’t be transferred,
and later deploys require `OWNERSHIP`.

Choose one deploy role per app or team before the first deploy, and grant it
to every user and CI service user who deploys. Deploy with it as the primary
role, because a new app is owned by the primary role.

## Create an Application Service with SQL

If you run [CREATE APPLICATION SERVICE](/sql-reference/sql/create-application-service) directly (without
`snow app deploy`), the creating role needs the privileges listed on that
command page. Schema-level `CREATE` privileges for deploy roles are normally
granted when an administrator saves
[account or role defaults](/developer-guide/snowflake-app-runtime/account-admin-setup).

## Artifact repository privileges for SQL workflows

The `snow app deploy` workflow provisions one artifact repository per
application and runs the remote build for you. You only need artifact
repository privileges if you publish packages or manage repositories with SQL.
In that case, `CREATE APPLICATION SERVICE` may require `READ` on a repository that already contains the package.
See [CREATE ARTIFACT REPOSITORY](/sql-reference/sql/create-artifact-repository) and
[Artifact repository commands](/sql-reference/commands-snowflake-apps#label-snowflake-apps-sql-commands-artifact-repository).

## Preview in Snowsight Workspaces

[![Snowflake logo in black (no text)](/static/images/logo-snowflake-black.png)](/static/images/logo-snowflake-black.png) [Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Preview works in your own workspaces with no extra grants. Your role needs
more only in these cases:

- In a shared workspace: `WRITE` on the workspace.
- For each external access integration listed in `app.yml`: `USAGE` on it.
- For each secret listed in `app.yml`: `READ` on it.

To deploy from the workspace, your role also needs the privileges in
[Deploy with the CLI](#label-snowflake-app-runtime-privileges-cli-deploy).
See [Develop Snowflake App Runtime apps in Snowsight Workspaces](/developer-guide/snowflake-app-runtime/workspaces).

## Next steps

- Grant other roles access to an app: [Share an app](/developer-guide/snowflake-app-runtime/access-control).
