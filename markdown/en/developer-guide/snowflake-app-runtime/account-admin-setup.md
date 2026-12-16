# Account administrator setup

We recommend that an account administrator set up deployment defaults for Snowflake
App Runtime in Snowsight. Defaults tell `snow app setup` which database, schema, and
query warehouse to write into a project’s `app.yml`, so your team’s apps start in a
shared database. You can set an account default that applies to all roles, defaults
for a specific role, or both.

`snow app deploy` doesn’t read the defaults. It deploys to whatever `app.yml` says, and
a developer can set any database, schema, or warehouse there. Changing a default
doesn’t move existing apps: a developer reruns `snow app setup` or edits `app.yml` to
pick up the change.

Defaults configure the **deploy destination**. They don’t change where the build job
runs, how artifact repositories are provisioned, or default build egress. See
[Deploy an app](/developer-guide/snowflake-app-runtime/deploy).

Until an administrator sets up defaults,
[`snow app setup`](/developer-guide/snowflake-cli/command-reference/snowflake-app-runtime-commands/setup)
uses each developer’s [personal database](/user-guide/personal-databases). You
can build and test apps there, but you can’t share them.

[Preview Feature](/release-notes/preview-features) — Open

The App Runtime admin page is in preview. Features and workflows might change before general availability.

## Prerequisites

- A paid Snowflake account (not a
  [trial account](/user-guide/admin-trial-account)).
- A role that can change account settings, usually `ACCOUNTADMIN`.

## Open the Defaults tab

In Snowsight, select **Apps** in the navigation menu, then select **App Runtime admin**.
On the App Runtime admin page, select the **Defaults** tab.

If no defaults exist yet, the **Role defaults** section shows **Set up where apps deploy**.
The message explains that app development isn’t set up in the account, so apps deploy
to each developer’s personal database by default. It offers two choices:

- **Set up account defaults**: Set the database, schema, and warehouse for all roles.
- **Set up role defaults**: Set the database, schema, and warehouse for a specific role.

![App Runtime admin page with the Defaults tab selected, showing the Set up where apps deploy message with the Set up account defaults and Set up role defaults buttons](/static/images/screens/snowflake-apps-admin-setup-roles-empty-state.png)

## Set up account defaults

Account defaults are the database, schema, and warehouse that `snow app setup` uses
when the developer’s role has no defaults of its own. By default, Snowsight proposes
the database `SNOWFLAKE_APPS`, the schema `PUBLIC`, and a Small warehouse named
`SNOWFLAKE_APPS_QUERY_WH`.

Saving account defaults grants the `PUBLIC` role the privileges to deploy into these
objects, so every user in the account can deploy apps there. To limit who can deploy
to a shared database, use [role defaults](#label-snowflake-app-runtime-account-admin-setup-role-defaults)
instead.

1. On the **Defaults** tab, select **Set up account defaults**. After you set up
   role defaults, select **Set account default** on the `PUBLIC` card instead.

   The **Account defaults** dialog lists the objects under **Apps deploy to**. An
   asterisk marks an object that doesn’t exist yet. Snowsight creates it along with
   the defaults. The dialog also notes that the `PUBLIC` role is granted the
   necessary privileges on these objects.
2. To use different objects, select **Edit details**.
3. Optional: Select **Preview SQL** to review the statements before you apply them.
4. Select **Save**.

![Account defaults dialog showing SNOWFLAKE_APPS, PUBLIC, and SNOWFLAKE_APPS_QUERY_WH (Small) marked as not yet created, a note that PUBLIC is granted privileges on these objects, and Preview SQL, Cancel, and Save buttons](/static/images/screens/snowflake-apps-admin-setup-account-defaults.png)

To change the account defaults later, select **Edit** on the `PUBLIC` card. To remove
them, select **More actions** on the `PUBLIC` card, then select **Remove defaults**.
Removing them clears the account defaults and revokes the grants to `PUBLIC` that set
them up. It doesn’t drop the database, schema, or warehouse.

## Set up role defaults

Role defaults apply when a developer runs `snow app setup` with that account role as
the current primary role. Secondary roles aren’t used. A role that has defaults of its
own doesn’t use the account defaults. For the privileges a deploy role needs, see
[Snowflake App Runtime privileges](/developer-guide/snowflake-app-runtime/privileges).

Saving role defaults also creates a developer role named `<ROLE>_APP_DEV`, such as
`ENGINEER_APP_DEV`. If a role with that name already exists, Snowsight appends `_2`,
`_3`, and so on. Snowsight grants this role `USAGE` on the database, schema, and
warehouse, and `CREATE APPLICATION SERVICE`, `CREATE ARTIFACT REPOSITORY`, and
`CREATE STAGE` on the schema, and then grants it to the account role you selected.

1. On the **Defaults** tab, select **Set up role defaults**. After you set up
   defaults, select **Create role defaults** in the tab header instead.
2. In the **Create role defaults** dialog, select an **Account role**. The list
   includes only roles that don’t have defaults yet.

   An asterisk marks an object that doesn’t exist yet. Snowsight creates it along
   with the defaults.
3. To use different objects, select **Edit details**.
4. Optional: Select **Preview SQL** to review the statements before you apply them.
5. Select **Create**.

![Create role defaults dialog with the ENGINEER account role selected and ENGINEER_APPS, PUBLIC, and ENGINEER_APPS_WH (Small) marked as not yet created, with Preview SQL, Cancel, and Create buttons](/static/images/screens/snowflake-apps-admin-setup-create-role-defaults.png)

## Review defaults on the Defaults tab

After you set up defaults, the **Role defaults** section of the **Defaults** tab shows
one card for each role that has defaults. The section header has **Search roles** to
find a role and **Create role defaults** to add another.

- The `PUBLIC` card is first. It’s tagged **Account default** and shows the account
  default database, schema, and query warehouse. If no account default is set, the card
  shows **Not set** and a **Set account default** button.
- Each role card, such as `ENGINEER`, shows the database, schema, and query warehouse
  for that role.

To change the objects for a card, select **Edit**.

![Role defaults section of the Defaults tab after setup with a PUBLIC card tagged Account default showing SNOWFLAKE_APPS, PUBLIC, and SNOWFLAKE_APPS_QUERY_WH, and an ENGINEER card showing ENGINEER_APPS, PUBLIC, and ENGINEER_APPS_WH, each with an Edit button](/static/images/screens/snowflake-apps-admin-setup-roles-after-setup.png)

When setup finishes, send developers to
[Getting started with Snowflake App Runtime](/developer-guide/snowflake-app-runtime/getting-started).

## Remove role defaults

To remove a role’s defaults, select **More actions** on the role’s card, then select
**Remove defaults**. Snowsight asks you to confirm in a dialog such as
**Remove ENGINEER’s defaults?**. The dialog explains that the defaults will be
cleared and the grants that set them up will be revoked, and it shows the SQL that
runs. For the `ENGINEER` role, the SQL does the following:

- Unsets the application service configuration for `ENGINEER` and for
  `ENGINEER_APP_DEV`, the developer role that holds the grants.
- Revokes the deployment grants from `ENGINEER_APP_DEV`: `USAGE` on the database,
  schema, and warehouse, and `CREATE APPLICATION SERVICE`, `CREATE ARTIFACT REPOSITORY`,
  and `CREATE STAGE` on the schema.
- Revokes `ENGINEER_APP_DEV` from `ENGINEER`.

The SQL doesn’t drop the role, database, schema, or warehouse. Select **Remove defaults**
to apply it, or **Cancel** to keep the defaults.

![Remove ENGINEER's defaults dialog showing the SQL that unsets the ENGINEER and ENGINEER_APP_DEV configuration and revokes the deployment grants, with Cancel and Remove defaults buttons](/static/images/screens/snowflake-apps-admin-setup-remove-role-defaults.png)

## Restrict app creation in personal databases

Account and role defaults affect only what `snow app setup` writes into `app.yml`.
They don’t stop a developer from deploying to a personal database in `app.yml`.
If your account policy doesn’t permit users to create apps in personal databases,
use a [feature policy](/sql-reference/sql/create-feature-policy) to block the
underlying object types.

The following example creates a feature policy that blocks App Runtime object
types and attaches it to every personal database in the account:

Copy code

```
CREATE FEATURE POLICY block_apps_in_pdb
  BLOCKED_OBJECT_TYPES_FOR_CREATION = (APPLICATION_SERVICES, ARTIFACT_REPOSITORIES);

ALTER ACCOUNT SET FEATURE POLICY block_apps_in_pdb FOR ALL PERSONAL DATABASES;
```

After you set the policy, attempts to create an Application Service or Artifact
Repository in a personal database fail. `snow app setup` still writes an `app.yml`
that points at the shared database you configure with account or role defaults, and
deploys to that database still work.

To remove the restriction, unset the policy:

Copy code

```
ALTER ACCOUNT UNSET FEATURE POLICY FOR ALL PERSONAL DATABASES;
```

For details about feature policy syntax and lifecycle, see
[CREATE FEATURE POLICY](/sql-reference/sql/create-feature-policy),
[ALTER FEATURE POLICY](/sql-reference/sql/alter-feature-policy), and
[ALTER ACCOUNT](/sql-reference/sql/alter-account).

## Next steps

- Share deployed apps with other roles: [Share an app](/developer-guide/snowflake-app-runtime/access-control).
- Review caller grant restrictions, feature policies, and external access controls: [Securing Snowflake App Runtime applications](/developer-guide/snowflake-app-runtime/security).
