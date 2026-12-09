# Dec 8, 2026: ALTER APPLICATION PACKAGE … DROP PATCH for Snowflake Native Apps (*Preview*)

The [ALTER APPLICATION PACKAGE … DROP PATCH](/sql-reference/sql/alter-application-package-drop-patch) command is now available in public preview. Providers can use this command to drop an old or unused patch from a version of an application package.

The drop is asynchronous. If no applications use the patch, the drop completes within a few minutes. If applications are still running jobs on the patch, the drop completes only after those jobs finish, which can take up to several days.

For more information, see [ALTER APPLICATION PACKAGE … DROP PATCH](/sql-reference/sql/alter-application-package-drop-patch).
