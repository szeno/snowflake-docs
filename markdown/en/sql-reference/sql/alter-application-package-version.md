# ALTER APPLICATION PACKAGE … VERSION

Feature — Generally Available

The Snowflake Native App Framework is generally available on supported cloud platforms. For additional information, see
[Support for private connectivity, VPS, and government regions](/developer-guide/native-apps/limitations#label-native-apps-supported-clouds).

Modifies the versioning of an existing application package in the Snowflake Native App Framework.

See also:
:   [ALTER APPLICATION PACKAGE](/sql-reference/sql/alter-application-package) , [ALTER APPLICATION PACKAGE … RELEASE DIRECTIVE (Legacy)](/sql-reference/sql/alter-application-package-release-directive)

## Syntax

Copy code

```
ALTER APPLICATION PACKAGE <name> ADD VERSION [ <version_identifier> ]
  USING <path_to_version_directory> [ LABEL = '<display_label>' ]

ALTER APPLICATION PACKAGE <name> DROP VERSION <version_identifier> [ ASYNC ]

ALTER APPLICATION PACKAGE <name> ADD PATCH [<patch_number>] FOR VERSION [<version_identifier>]
  USING <path_to_version_directory> [ LABEL = '<display_label>' ]
```

## Parameters

`name`
:   Specifies the identifier for the application package to alter. If the identifier contains
    spaces, special characters, or mixed-case characters, the entire string must be enclosed
    in double quotes. Identifiers enclosed in double quotes are also case-sensitive.

`ADD VERSION [ version_identifier ] USING path_to_version_directory`
:   Adds a version or patch using the application files located in the path to a stage location specified by
    `path_to_version_directory`.

    You can specify an identifier for this version using `version_identifier`. If you do
    not specify a `version_identifier` in the manifest file, you must specify a
    `version_identifier` as part of this command. If you specify `version_identifier`
    as part of this command, it takes precedence over `version_identifier` specified
    in the manifest file.

`[ LABEL = 'display_label' ]`
:   You can use the LABEL clause to specify a label for this new version. This label is displayed
    to the consumer. If you omit the LABEL clause, the label specified in the `manifest.yml`
    file is used.

`DROP VERSION version_identifier [ ASYNC ]`
:   Drops a version with the specified version identifier. A version may only be dropped when there are no release directives referring to it and no application is using that version.

    An application is considered to be using a version if it is the application’s current version, or if it was the application’s previous version and the upgrade has not yet finalized (jobs are still running on the previous version). Disabled applications do not block a version drop.

    DROP VERSION is a synchronous command. The command waits until Snowflake removes the version, and then returns. If
    Snowflake does not remove the version within 2 hours, the command returns and Snowflake continues to remove the
    version in the background.

    Use the [APPLICATION\_STATE view](/sql-reference/data-sharing-usage/application-state-view) view to monitor
    the state of the application instances. Use the [SHOW VERSIONS IN APPLICATION PACKAGE](/sql-reference/sql/show-versions) command to monitor the
    status of the dropped version.

    The optional `ASYNC` keyword requests an asynchronous drop. The command returns immediately, and the version is
    removed in the background after the conditions above are met. Specify `ASYNC` in scripts and tools that depend on
    The optional `ASYNC` keyword requests an asynchronous drop. The command returns immediately, and Snowflake removes the version in the background after no release directive refers to it and no application uses it. Specify `ASYNC` in scripts and tools that depend on non-blocking behavior. `ASYNC` applies only to application packages that don’t use release channels.

    To drop a single patch instead of a whole version, use [ALTER APPLICATION PACKAGE … DROP PATCH](/sql-reference/sql/alter-application-package-drop-patch). Unlike DROP VERSION, which is synchronous by default, DROP PATCH is asynchronous.

`ADD PATCH patch_number` `FOR VERSION version_identifier` `USING path_to_version_directory [ LABEL = 'display_label' ]`
:   Adds a patch for the specified version (`version_identifier`) using the application files located in the specified path to a
    stage location (`path_to_version_directory`).

    You can use the LABEL clause to specify a label for this new patch. This label is displayed to the consumer. If you omit the LABEL
    clause, the label specified in the `manifest.yml` file is used.

## Usage notes

- Version identifiers have a maximum limit of 30 characters.
- A single version can have up to 130 patches. Patches can be dropped from a version using [ALTER APPLICATION PACKAGE … DROP PATCH](/sql-reference/sql/alter-application-package-drop-patch).
- Modifying a version requires a role with `MANAGE VERSIONS` or `OWNERSHIP` on the application package.
- If you do not specify the values for the optional properties, the command uses the values specified in the
  application manifest file.

  If you specify values for the properties in the command and in the application manifest file, the values
  specified in the command take precedence.
- If two versions are active, for example, if the current version has not finished rolling out, adding
  a new version results in an error.

## Examples

Copy code

```
ALTER APPLICATION PACKAGE hello_snowflake_package
  ADD VERSION v1_1
  USING '@hello_snowflake_code.core.hello_snowflake_stage';
```

```
+---------------------------------------------------------------------------------------+---------+-------+
| status                                                                                | version | patch |
|---------------------------------------------------------------------------------------+---------+-------|
| Version 'v1_1' of application package 'hello_snowflake_package' created successfully. | v1_1    |     0 |
+---------------------------------------------------------------------------------------+---------+-------+
```
