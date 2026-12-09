# ALTER APPLICATION PACKAGE … DROP PATCH

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Drops a patch from a version of an application package in the Snowflake Native App Framework.

See also:
:   [ALTER APPLICATION PACKAGE … VERSION](/sql-reference/sql/alter-application-package-version) , [SHOW VERSIONS IN APPLICATION PACKAGE](/sql-reference/sql/show-versions)

## Syntax

Copy code

```
ALTER APPLICATION PACKAGE <package_name> DROP PATCH <patch_id> FOR VERSION <version_name>
```

## Required parameters

`package_name`
:   Specifies the name of the application package.

`DROP PATCH patch_id`
:   Specifies the patch ID. You can’t drop patch 0 because it is a special patch that represents the version itself.

`FOR VERSION version_name`
:   Specifies the version name.

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| OWNERSHIP | Application package | Required to drop a patch from the application package. |
| MANAGE VERSIONS | Account | Global privilege that allows dropping patches from any application package. |

Expand

Show lessSee more

A role with either of these privileges can run this command.

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Usage notes

- This command can be used to delete old patches to avoid reaching the limit of 130 patches per version.
- Before you drop a patch, query the [APPLICATION\_STATE view](/sql-reference/data-sharing-usage/application-state-view) view to confirm that no apps are using the patch.
- This command is asynchronous. If no applications are using the patch, it’s typically dropped within a few minutes.
  If applications are still running jobs on the patch, the drop completes only after those jobs finish, which can take up to several days.
- Use the [SHOW VERSIONS IN APPLICATION PACKAGE](/sql-reference/sql/show-versions) command to monitor the status of the dropped patch. The `dropped_on` column shows when the patch was dropped.
- You can’t drop a patch that is referenced by a release directive. Update every release
  directive that references the patch before attempting to drop the patch. For more information, see
  [ALTER APPLICATION PACKAGE … RELEASE DIRECTIVE (Legacy)](/sql-reference/sql/alter-application-package-release-directive).

## Examples

Copy code

```
ALTER APPLICATION PACKAGE app_package DROP PATCH 2 FOR VERSION v1;
```
