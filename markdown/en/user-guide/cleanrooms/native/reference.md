# Native availability of Snowflake Data Clean Rooms: API reference

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

This page describes the SQL commands and procedures that you use to work with native availability of
Snowflake Data Clean Rooms:

- [Collaboration commands](#label-dcr-native-collaboration-commands) create, find, join, describe, leave, tear down, and drop
  collaborations.
- [Offering commands](#label-dcr-native-offering-commands) create offerings, add and drop versions, list and describe offerings,
  and drop them.
- [Collaboration procedures](#label-dcr-native-collaboration-procedures) let you work inside a collaboration, for example to
  view datasets, manage update requests, and run analyses.

The following conventions apply throughout this page:

- In command syntax, `<type>` is one of `DATA`, `TEMPLATE`, or `CODE`.
- Specifications are YAML documents. For the fields in each type of specification, see
  [Data Clean Rooms Schema Reference](/user-guide/cleanrooms/spec-reference).
- You can pass specifications as single-quoted strings or as dollar-quoted strings (`$$...$$`). Dollar-quoted strings are easier to
  use with multi-line YAML because you don’t need to escape single quotes.
- Collaboration, data offering, template, and code specifications must use API version `3.0.0`. Analysis specifications use API
  version `2.0.0`. For more information, see
  [Specification changes](/user-guide/cleanrooms/native/overview#label-dcr-native-spec-changes).

For information about the privileges and application roles mentioned on this page, see
[Access control](/user-guide/cleanrooms/native/access-control).

## Collaboration commands

Use these commands to create, find, join, describe, leave, tear down, and drop collaborations. Collaborations are account-level
objects, so you don’t qualify collaboration names with a database or schema.

### CREATE COLLABORATION

Creates a collaboration that your account owns, or joins a collaboration that your account has been invited to.

- Use `CREATE COLLABORATION <name> AS '<collaboration_spec>'` to create a collaboration from a collaboration specification. Your
  account becomes the collaboration owner.
- Use `CREATE COLLABORATION <name> FROM LISTING '<listing_global_name>'` to join a collaboration that another account created.

In both cases, Snowflake creates a collaboration object in your account with the name that you specify.

#### Syntax

Create a collaboration:

Copy code

```
CREATE COLLABORATION [ IF NOT EXISTS ] <name> AS '<collaboration_spec>'
```

Join a collaboration:

Copy code

```
CREATE COLLABORATION [ IF NOT EXISTS ] <name> FROM LISTING '<listing_global_name>'
  [ ADD ALL OFFERINGS ]
  [ WITH BACKGROUND_INSTALL = { TRUE | FALSE } ]
```

#### Parameters

`name`
:   Specifies the name of the collaboration in your account. The name must be unique among the collaborations in your account. You use
    this name to call the collaboration’s procedures.

    The name is local to your account. Other collaborators can use a different local name for the same collaboration in their
    account.

`AS 'collaboration_spec'`
:   Specifies the [collaboration specification](/user-guide/cleanrooms/spec-collaboration) for a new collaboration. For the changes to
    this specification in native availability, see
    [Specification changes](/user-guide/cleanrooms/native/overview#label-dcr-native-spec-changes).

`FROM LISTING 'listing_global_name'`
:   Specifies the collaboration to join. To get this value, run [SHOW AVAILABLE COLLABORATIONS](#label-dcr-native-show-available-collaborations)
    and use the value in the `listing_global_name` column. Your account must be a collaborator in the collaboration specification.

`ADD ALL OFFERINGS`
:   Shares every data offering that the collaboration specification requests from your account as part of joining. You don’t need to add or approve these data offerings separately.

    If you omit this clause, you can approve the data offerings requested from your account after you join by calling
    [APPROVE\_UPDATE\_REQUEST](#label-dcr-native-approve-update-request).

`WITH BACKGROUND_INSTALL = { TRUE | FALSE }`
:   Joins the collaboration in the background. If you specify `TRUE`, the command returns immediately, and the join continues in
    the background. To monitor the status of the join, use [DESCRIBE COLLABORATION](#label-dcr-native-describe-collaboration). The
    status is `IMPORTING` while the join runs, and changes to `IMPORTED` when it finishes or to `INSTALL_FAILED` if it fails.

    Default: `FALSE` (the command returns after the join is complete)

#### Usage notes

- When you create a collaboration, Snowflake processes the collaboration creation and provisioning to collaborators in the
  background. The `status` column of
  `SHOW COLLABORATIONS` is `CREATING` until creation finishes, and then changes to `CREATED` or `CREATION_FAILED`. You can call the
  collaboration’s procedures after the status is `CREATED`.
- As the owner, you’re part of the collaboration as soon as it’s created. You don’t need to join it.
- When you create a collaboration, any of your own offerings that the collaboration specification names are shared with the
  collaboration automatically.
- When you join a collaboration, the statement returns after the join is complete. If the join fails, Snowflake removes anything
  that it created during the attempt, and you can run the statement again.
- If you specify `BACKGROUND_INSTALL = TRUE` and the join fails, the status changes to `INSTALL_FAILED`. To try again, drop the
  collaboration with [DROP COLLABORATION](#label-dcr-native-drop-collaboration), and then run the statement again. If a requested
  data offering can’t be shared during a background join, the statement output lists it, and you can share it later with
  [ADD\_DATA\_OFFERING](#label-dcr-native-add-data-offering).
- You can’t join a collaboration in which an analysis runner activates results to Snowflake collaborators. The collaboration owner
  must remove those activation destinations from the collaboration specification before you can join.
- The collaboration specification can’t exceed 1 MiB.
- If your account is in a different region than the collaboration owner’s account, the collaboration must replicate to your region
  before you can join it. For more information, see [Cross-region collaborations](#label-dcr-native-cross-region-collaborations).
- You can create collaborations with accounts that use the Collaboration API, and you can join collaborations that those accounts
  created. For more information, see
  [Working with Collaboration API accounts](/user-guide/cleanrooms/native/overview#label-dcr-native-existing-users).

#### Access requirements

- To create a collaboration, your role needs the `CREATE COLLABORATION` privilege on the account, and the `USAGE` privilege on each
  of your offerings that the collaboration specification names.
- To join a collaboration, your role needs the `IMPORT COLLABORATION` privilege on the account. If you specify
  `ADD ALL OFFERINGS`, your role also needs the `USAGE` privilege on each data offering that’s shared.

#### Examples

Create a collaboration named `my_collab`, in which the `runner` collaborator can run the `status_counts_v1` template on the
`customers_v1` data offering from the `provider` collaborator:

Copy code

```
CREATE COLLABORATION my_collab AS $$
api_version: 3.0.0
spec_type: collaboration
title: my_first_collaboration
owner: runner
collaborators:
  runner: <org_name>.<account_a_name>
  provider: <org_name>.<account_b_name>
analysis_runners:
  runner:
    data_providers:
      provider:
        data_offerings:
          - id: customers_v1
    templates:
      - id: status_counts_v1
$$;
```

Join a collaboration and share all requested data offerings:

Copy code

```
CREATE COLLABORATION my_collab FROM LISTING '<listing_global_name>' ADD ALL OFFERINGS;
```

---

### SHOW COLLABORATIONS

Lists the collaborations that your account has created or joined.

#### Syntax

Copy code

```
SHOW COLLABORATIONS [ LIKE '<pattern>' ] [ STARTS WITH '<name_string>' ] [ LIMIT <rows> ]
```

#### Parameters

`LIKE 'pattern'`
:   Optionally filters the output by collaboration name. The pattern is case-insensitive and supports the SQL wildcard characters `%`
    and `_`.

`STARTS WITH 'name_string'`
:   Optionally filters the output to collaborations whose names start with the specified string. The string is case-sensitive.

`LIMIT rows`
:   Optionally limits the maximum number of rows returned.

#### Output

The command output provides collaboration properties and metadata in the following columns:

| Column | Description |
| --- | --- |
| `name` | The name of the collaboration in your account. |
| `title` | The `title` field from the collaboration specification. |
| `status` | The status of the collaboration in your account. For the possible values, see [Collaboration statuses](#label-dcr-native-collaboration-statuses). |
| `created_on` | The date and time when the collaboration was created in your account. |
| `owner_account` | The account that owns the collaboration. |
| `collaboration_description` | The `description` field from the collaboration specification. |
| `listing_global_name` | The listing global name of the collaboration. |

Expand

Show lessSee more

#### Usage notes

- The output includes only the collaborations that your current role owns or has been granted at least one
  [application role](/user-guide/cleanrooms/native/access-control#label-dcr-native-application-roles) in.
- To see the status of every collaborator, call the collaboration’s [GET\_COLLABORATORS](#label-dcr-native-get-collaborators)
  procedure.

#### Examples

Check the status of the `my_collab` collaboration:

Copy code

```
SHOW COLLABORATIONS LIKE 'my_collab';
```

---

### DESCRIBE COLLABORATION

Describes a collaboration that your account has created or joined.

#### Syntax

Copy code

```
DESC[RIBE] COLLABORATION <name>
```

#### Parameters

`name`
:   Specifies the name of the collaboration in your account.

#### Output

The command output provides collaboration properties and metadata in the following columns:

| Column | Description |
| --- | --- |
| `name` | The name of the collaboration in your account. |
| `title` | The `title` field from the collaboration specification. |
| `status` | The status of the collaboration in your account. For the possible values, see [Collaboration statuses](#label-dcr-native-collaboration-statuses). |
| `created_on` | The date and time when the collaboration was created in your account. |
| `owner_account` | The account that owns the collaboration. |
| `collaboration_description` | The `description` field from the collaboration specification. |
| `listing_global_name` | The listing global name of the collaboration. |
| `status_details` | An object with `error_code` and `error_message` fields. If the status is `CREATION_FAILED`, `INSTALL_FAILED`, `TEARDOWN_FAILED`, or `LEAVE_FAILED`, these fields describe the failure. Otherwise, they’re `NULL`. |

Expand

Show lessSee more

#### Examples

Copy code

```
DESCRIBE COLLABORATION my_collab;
```

---

### SHOW AVAILABLE COLLABORATIONS

Lists the collaborations that your account has been invited to or has joined. Use this command to find the listing global name of a
collaboration that you want to join.

#### Syntax

Copy code

```
SHOW AVAILABLE COLLABORATIONS [ LIMIT <rows> ]
```

#### Parameters

`LIMIT rows`
:   Optionally limits the maximum number of rows returned.

#### Output

The command output provides information about each collaboration in the following columns:

| Column | Description |
| --- | --- |
| `listing_global_name` | The identifier of the collaboration. Pass this value to `DESCRIBE AVAILABLE COLLABORATION` or `CREATE COLLABORATION ... FROM LISTING`. |
| `title` | The title of the collaboration, from the collaboration specification. |
| `owner` | The account that owns the collaboration. |
| `collaboration_description` | The `description` field from the collaboration specification. |
| `collaborators` | A JSON array with one object for each collaborator. Each object has an `alias` field, a `data_sharing_account_identifier` field, and a `roles` field that lists `ANALYSIS_RUNNER`, `DATA_PROVIDER`, or both. |
| `created_on` | The date and time when the collaboration was created. |
| `updated_on` | The date and time when the collaboration was last updated. |
| `is_ready_for_import` | `TRUE` if the collaboration is available in your account’s region and you can join it now. Shows `FALSE` until it’s available. |
| `is_imported` | `TRUE` if your account has joined the collaboration. |

Expand

Show lessSee more

#### Usage notes

- `SHOW AVAILABLE COLLABORATIONS` doesn’t support the `LIKE` clause. To filter the output, use the
  [pipe operator](/sql-reference/operators-flow) (`->>`), as shown in the example.
- A collaboration might take a few minutes to appear after the owner creates it.
- Collaboration titles are unique only within an owner account, not globally. Collaborations that different accounts own can have
  the same title. To find the latest invitation that you haven’t joined, filter on `is_imported` and sort by `created_on`, as shown
  in the example.
- After you leave a collaboration, it no longer appears in the output.
- If the collaboration owner’s account is in a different region than your account, `is_ready_for_import` stays `FALSE` until the
  collaboration replicates to your region. For more information, see
  [Cross-region collaborations](#label-dcr-native-cross-region-collaborations).

#### Examples

Find the listing global name of the latest invitation that you haven’t joined with the title `my_first_collaboration`:

Copy code

```
SHOW AVAILABLE COLLABORATIONS
  ->> SELECT "listing_global_name", "created_on", "is_ready_for_import"
      FROM $1
      WHERE "title" = 'my_first_collaboration' AND NOT "is_imported"
      ORDER BY "created_on" DESC;
```

---

### DESCRIBE AVAILABLE COLLABORATION

Describes a collaboration that your account has been invited to, including its full collaboration specification. Use this command
to review a collaboration before you join it.

#### Syntax

Copy code

```
DESC[RIBE] AVAILABLE COLLABORATION <listing_global_name>
```

#### Parameters

`listing_global_name`
:   Specifies the listing global name of the collaboration, from the output of
    [SHOW AVAILABLE COLLABORATIONS](#label-dcr-native-show-available-collaborations).

#### Output

The command output provides information about the collaboration in the following columns:

| Column | Description |
| --- | --- |
| `listing_global_name` | The identifier of the collaboration. Pass this value to `CREATE COLLABORATION ... FROM LISTING`. |
| `title` | The title of the collaboration, from the collaboration specification. |
| `owner` | The account that owns the collaboration. |
| `collaboration_description` | The `description` field from the collaboration specification. |
| `collaborators` | A JSON array with one object for each collaborator. Each object has an `alias` field, a `data_sharing_account_identifier` field, and a `roles` field that lists `ANALYSIS_RUNNER`, `DATA_PROVIDER`, or both. |
| `requested_collaboration_spec` | The collaboration specification, including the collaborators and the data offerings requested from each of them. |
| `created_on` | The date and time when the collaboration was created. |
| `updated_on` | The date and time when the collaboration was last updated. |
| `is_ready_for_import` | `TRUE` if the collaboration is available in your account’s region and you can join it now. Shows `FALSE` until it’s available. |
| `is_imported` | `TRUE` if your account has joined the collaboration. |

Expand

Show lessSee more

#### Examples

Copy code

```
DESCRIBE AVAILABLE COLLABORATION <listing_global_name>;
```

---

### ALTER COLLABORATION

Tears down a collaboration that your account owns, or leaves a collaboration that your account joined.

#### Syntax

Copy code

```
ALTER COLLABORATION <name> { TEARDOWN | LEAVE }
```

#### Parameters

`name`
:   Specifies the name of the collaboration in your account.

`TEARDOWN`
:   Tears down the collaboration, which terminates it for all collaborators. Only the collaboration owner can tear down a collaboration.

`LEAVE`
:   Removes your account from the collaboration. The collaboration continues for the other collaborators. The collaboration owner
    can’t leave a collaboration; use `TEARDOWN` instead.

#### Usage notes

- Tearing down and leaving run in the background. While the operation runs, the status is `TEARING_DOWN` or `LEAVING`.
  When it finishes, the status changes to `REMOVED`, and you can drop the collaboration object with
  [DROP COLLABORATION](#label-dcr-native-drop-collaboration). To check the status, run
  [DESCRIBE COLLABORATION](#label-dcr-native-describe-collaboration).
- After the collaboration owner tears down a collaboration, the status changes to `REMOVED` in every collaborator’s account.
  Collaborators can then drop the collaboration without leaving it first.
- If the status changes to `TEARDOWN_FAILED` or `LEAVE_FAILED`, the `status_details` column of `DESCRIBE COLLABORATION` describes
  the failure. Run the same `ALTER COLLABORATION` statement again to retry.
- After you start to tear down or leave a collaboration, you can’t share offerings with it, edit it, or add template requests to
  it.

#### Access requirements

Your role needs the `OWNERSHIP` privilege on the collaboration.

#### Examples

Tear down a collaboration that you own:

Copy code

```
ALTER COLLABORATION my_collab TEARDOWN;
```

Leave a collaboration that you joined:

Copy code

```
ALTER COLLABORATION my_collab LEAVE;
```

---

### DROP COLLABORATION

Removes a collaboration object from your account.

#### Syntax

Copy code

```
DROP COLLABORATION [ IF EXISTS ] <name>
```

#### Parameters

`name`
:   Specifies the name of the collaboration in your account.

#### Usage notes

- You can’t drop a collaboration until you tear it down or leave it. First run
  [ALTER COLLABORATION](#label-dcr-native-alter-collaboration) with `TEARDOWN` or `LEAVE`, and then drop the collaboration after
  its status changes to `REMOVED`.
- If the status is `CREATION_FAILED` or `INSTALL_FAILED`, you can drop the collaboration without tearing it down or leaving it
  first.
- You can’t drop a collaboration while its status is `CREATING`.

#### Access requirements

Your role needs the `OWNERSHIP` privilege on the collaboration.

#### Examples

Tear down a collaboration that you own, check its status, and then drop it after the status is `REMOVED`:

Copy code

```
ALTER COLLABORATION my_collab TEARDOWN;

DESCRIBE COLLABORATION my_collab;

DROP COLLABORATION my_collab;
```

---

### Collaboration statuses

The `status` column of [SHOW COLLABORATIONS](#label-dcr-native-show-collaborations) and
[DESCRIBE COLLABORATION](#label-dcr-native-describe-collaboration) shows one of the following values:

| Status | Description |
| --- | --- |
| `CREATING` | Your account is the collaboration owner, and Snowflake is creating the collaboration. |
| `CREATED` | Your account is the collaboration owner, and the collaboration is ready. |
| `CREATION_FAILED` | Your account is the collaboration owner, and creating the collaboration failed. |
| `IMPORTING` | Your account is joining the collaboration. |
| `IMPORTED` | Your account joined the collaboration, and the collaboration is ready. |
| `INSTALL_FAILED` | Joining the collaboration failed. |
| `TEARING_DOWN` | Your account is tearing down the collaboration as the collaboration owner. |
| `TEARDOWN_FAILED` | Tearing down the collaboration failed. |
| `LEAVING` | Your account is leaving the collaboration. |
| `LEAVE_FAILED` | Leaving the collaboration failed. |
| `REMOVED` | The collaboration was torn down, your account left it, or your account was removed from it. You can drop the collaboration object. |

Expand

Show lessSee more

If the status is `CREATION_FAILED`, `INSTALL_FAILED`, `TEARDOWN_FAILED`, or `LEAVE_FAILED`, the `status_details` column of
`DESCRIBE COLLABORATION` describes the failure.

You can call a collaboration’s procedures only when its status is `CREATED` or `IMPORTED`. In other states, calls fail with an error
such as `Unknown user-defined function`.

---

### Cross-region collaborations

When a collaborator’s account is in a different region than the collaboration owner’s account, the collaboration must replicate to
the collaborator’s region before the collaborator can join it. Snowflake replicates the collaboration automatically, and replication
can take a while.

To join a collaboration that an account in another region owns, follow these steps:

1. Find the listing global name of the collaboration in the `listing_global_name` column of
   [SHOW AVAILABLE COLLABORATIONS](#label-dcr-native-show-available-collaborations).
2. Check whether the collaboration is ready to join:

   Copy code

   ```
   SHOW AVAILABLE COLLABORATIONS
     ->> SELECT "listing_global_name", "is_ready_for_import"
         FROM $1
         WHERE "listing_global_name" = '<listing_global_name>';
   ```

   If `is_ready_for_import` is `FALSE`, wait a few minutes, and then run the command again.
3. After `is_ready_for_import` is `TRUE`, join the collaboration:

   Copy code

   ```
   CREATE COLLABORATION my_collab FROM LISTING '<listing_global_name>' ADD ALL OFFERINGS;
   ```

To learn how Snowflake Data Clean Rooms share data with collaborators in other regions, see
[Managing Cross-Cloud Auto-Fulfillment in Collaboration Data Clean Rooms](/user-guide/cleanrooms/laf).

## Offering commands

Use these commands to create offerings, add and drop versions, list and describe offerings, and drop them. Offerings are
schema-level objects, so you can qualify offering names with a database and schema, in the form `database.schema.name`.

### CREATE COLLABORATION OFFERING

Creates a data offering, template offering, or code offering, with its first version.

#### Syntax

Copy code

```
CREATE COLLABORATION <type> OFFERING [ IF NOT EXISTS ] <name> AS '<offering_spec>'
```

#### Parameters

`type`
:   Specifies the type of offering: `DATA`, `TEMPLATE`, or `CODE`.

`name`
:   Specifies the name of the offering object. The name must be unique in the schema. It can be different from the `title` in the
    offering’s specification.

`AS 'offering_spec'`
:   Specifies the specification for the first version of the offering. The specification must match the offering type:

    - For `DATA`, a [data offering specification](/user-guide/cleanrooms/spec-data-offering).
    - For `TEMPLATE`, a [template specification](/user-guide/cleanrooms/spec-template).
    - For `CODE`, a [code specification](/user-guide/cleanrooms/spec-code-spec).

    For the changes to these specifications in native availability, see
    [Specification changes](/user-guide/cleanrooms/native/overview#label-dcr-native-spec-changes).

#### Returns

The offering ID of the first version, in the form `<title>_<version>`. You use this ID to refer to the offering in collaboration
specifications and procedure calls.

#### Usage notes

- The offering specification can’t exceed 1 MiB.
- The `title` field in the specification must be unique among the offerings in your account, because it forms part of the offering
  ID.
- In a data offering specification, `data_object_fqn` and every policy name in `freeform_sql_policies` must be fully qualified.

#### Access requirements

- Your role needs the `USAGE` privilege on the database and schema, and the `CREATE COLLABORATION <type> OFFERING` privilege on the
  schema.
- For data offerings, your primary role also needs the `SELECT` privilege on each table or view in the specification, and the
  `APPLY` privilege on each policy in the specification.

#### Examples

Create a data offering that shares two columns of a customer table:

Copy code

```
CREATE COLLABORATION DATA OFFERING dcr_db.offerings.customers AS $$
api_version: 3.0.0
spec_type: data_offering
title: customers
version: v1
datasets:
  - alias: customers
    data_object_fqn: provider_db.public.customers
    allowed_analyses: template_only
    schema_and_template_policies:
      customer_id:
        category: join_custom
      status:
        category: passthrough
$$;
```

The command returns the offering ID `customers_v1`.

---

### ALTER COLLABORATION OFFERING … ADD VERSION

Adds a new version to an existing offering. Existing versions don’t change, so collaborations that use them aren’t affected.

#### Syntax

Copy code

```
ALTER COLLABORATION <type> OFFERING <name> ADD VERSION AS '<offering_spec>'
```

#### Parameters

`type`
:   Specifies the type of offering: `DATA`, `TEMPLATE`, or `CODE`.

`name`
:   Specifies the name of the offering.

`AS 'offering_spec'`
:   Specifies the specification for the new version. The `title` field must match the offering’s title, and the `version` field must be
    a version that the offering doesn’t already have. The offering ID of the new version is `<title>_<version>`.

#### Usage notes

- The offering specification can’t exceed 1 MiB.
- An offering can have up to 100 versions. To make room for new versions, drop versions that you no longer use with
  [ALTER COLLABORATION OFFERING … DROP VERSION](#label-dcr-native-alter-offering-drop-version).

#### Access requirements

- Your role needs the `OWNERSHIP` privilege on the offering.
- For data offerings, your primary role also needs the `SELECT` privilege on each table or view in the specification, and the
  `APPLY` privilege on each policy in the specification.

#### Examples

Add version `v2` to the `customers` data offering:

Copy code

```
ALTER COLLABORATION DATA OFFERING dcr_db.offerings.customers ADD VERSION AS $$
api_version: 3.0.0
spec_type: data_offering
title: customers
version: v2
datasets:
  - alias: customers
    data_object_fqn: provider_db.public.customers
    allowed_analyses: template_only
    schema_and_template_policies:
      customer_id:
        category: join_custom
      status:
        category: passthrough
$$;
```

The offering ID of the new version is `customers_v2`.

---

### ALTER COLLABORATION OFFERING … DROP VERSION

Removes a version from an offering.

#### Syntax

Copy code

```
ALTER COLLABORATION <type> OFFERING <name> DROP VERSION <version>
```

#### Parameters

`type`
:   Specifies the type of offering: `DATA`, `TEMPLATE`, or `CODE`.

`name`
:   Specifies the name of the offering.

`DROP VERSION version`
:   Specifies the version to drop, as it appears in the `version` field of the version’s specification.

#### Usage notes

- You can’t drop a version while it’s shared with a collaboration or while a view reads it. The error message lists the
  collaborations or views that use the version. To drop the version, first remove the offering from those collaborations with
  [REMOVE\_DATA\_OFFERING](#label-dcr-native-remove-data-offering) or [REMOVE\_TEMPLATE](#label-dcr-native-remove-template), and
  then drop the version.
- You can’t drop the only version of an offering. To remove the offering, use
  [DROP COLLABORATION OFFERING](#label-dcr-native-drop-offering).
- After you drop a version, you can add a new version with the same `version` value, and the dropped version no longer counts
  toward the limit of 100 versions.

#### Access requirements

Your role needs the `OWNERSHIP` privilege on the offering.

#### Examples

Drop version `v1` of the `customers` data offering:

Copy code

```
ALTER COLLABORATION DATA OFFERING dcr_db.offerings.customers DROP VERSION v1;
```

---

### SHOW COLLABORATION OFFERINGS

Lists the offerings of one type.

#### Syntax

Copy code

```
SHOW COLLABORATION <type> OFFERINGS [ LIKE '<pattern>' ] [ IN { ACCOUNT | DATABASE <db_name> | SCHEMA <db_name>.<schema_name> } ]
```

#### Parameters

`type`
:   Specifies the type of offering to list: `DATA`, `TEMPLATE`, or `CODE`.

`LIKE 'pattern'`
:   Optionally filters the output by offering name. The pattern is case-insensitive and supports the SQL wildcard characters `%` and `_`.

`IN ACCOUNT`, `IN DATABASE db_name`, or `IN SCHEMA db_name.schema_name`
:   Optionally specifies the scope of the command: the entire account, a database, or a schema.

#### Output

The command output provides offering properties and metadata in the following columns:

| Column | Description |
| --- | --- |
| `created_on` | The date and time when the offering was created. |
| `name` | The name of the offering object. |
| `database_name` | The database that contains the offering. |
| `schema_name` | The schema that contains the offering. |
| `owner` | The role that owns the offering. |
| `title` | The `title` field from the offering’s specification. |
| `type` | The type of offering. |
| `versions` | The offering’s versions. |
| `updated_on` | The date and time when the offering was last updated. |

Expand

Show lessSee more

#### Examples

List the data offerings in the `dcr_db.offerings` schema:

Copy code

```
SHOW COLLABORATION DATA OFFERINGS IN SCHEMA dcr_db.offerings;
```

---

### SHOW VERSIONS IN COLLABORATION OFFERING

Lists the versions of an offering.

#### Syntax

Copy code

```
SHOW VERSIONS IN COLLABORATION <type> OFFERING <name> [ LIMIT <rows> ]
```

#### Parameters

`type`
:   Specifies the type of offering: `DATA`, `TEMPLATE`, or `CODE`.

`name`
:   Specifies the name of the offering.

`LIMIT rows`
:   Optionally limits the maximum number of rows returned.

#### Output

The command output provides information about each version in the following columns:

| Column | Description |
| --- | --- |
| `offering_id` | The offering ID of the version, in the form `<title>_<version>`. |
| `title` | The `title` field from the offering’s specification. |
| `offering_name` | The name of the offering object. |
| `version` | The `version` field from the version’s specification. |
| `offering_spec_preview` | A summary of the version’s specification. To see the full specification, use `DESCRIBE COLLABORATION OFFERING`. |
| `comment` | A comment for the version. |
| `created_on` | The date and time when the version was created. |

Expand

Show lessSee more

#### Access requirements

Your role needs the `USAGE` privilege on the offering.

#### Examples

Copy code

```
SHOW VERSIONS IN COLLABORATION DATA OFFERING dcr_db.offerings.customers;
```

---

### DESCRIBE COLLABORATION OFFERING

Describes one version of an offering, including its full specification.

#### Syntax

Describe a version by offering name and version:

Copy code

```
DESC[RIBE] COLLABORATION <type> OFFERING <name> VERSION <version>
```

Describe a version by offering ID:

Copy code

```
DESC[RIBE] COLLABORATION <type> OFFERING '<offering_id>'
```

#### Parameters

`type`
:   Specifies the type of offering: `DATA`, `TEMPLATE`, or `CODE`.

`name VERSION version`
:   Specifies the name of the offering and the version to describe.

`'offering_id'`
:   Specifies the offering ID of the version to describe, in the form `<title>_<version>`.

#### Output

The command output provides information about the version in the following columns:

| Column | Description |
| --- | --- |
| `offering_id` | The offering ID of the version. |
| `title` | The `title` field from the offering’s specification. |
| `offering_name` | The name of the offering object. |
| `version` | The `version` field from the version’s specification. |
| `type` | The type of offering. |
| `owner_role` | The role that owns the offering. |
| `offering_spec` | The full specification of the version. |
| `created_on` | The date and time when the version was created. |
| `updated_on` | The date and time when the version was last updated. |

Expand

Show lessSee more

#### Access requirements

Your role needs the `USAGE` privilege on the offering.

#### Examples

Describe version `v1` of the `customers` data offering:

Copy code

```
DESCRIBE COLLABORATION DATA OFFERING dcr_db.offerings.customers VERSION v1;
```

Describe the same version by offering ID:

Copy code

```
DESCRIBE COLLABORATION DATA OFFERING 'customers_v1';
```

---

### DROP COLLABORATION OFFERING

Removes an offering and all of its versions.

#### Syntax

Copy code

```
DROP COLLABORATION <type> OFFERING [ IF EXISTS ] <name>
```

#### Parameters

`type`
:   Specifies the type of offering: `DATA`, `TEMPLATE`, or `CODE`.

`name`
:   Specifies the name of the offering.

#### Usage notes

- You can’t drop an offering while it’s shared with a collaboration. The error message lists the collaborations that use the
  offering.
- After you drop an offering, you can create a new offering with the same `title`.
- You can’t restore a dropped offering.

#### Access requirements

Your role needs the `OWNERSHIP` privilege on the offering.

#### Examples

Copy code

```
DROP COLLABORATION DATA OFFERING dcr_db.offerings.customers;
```

## Collaboration procedures

Each collaboration has its own set of procedures, which you use to work inside the collaboration. To call a procedure, qualify it
with the name of the collaboration in your account and the `COLLABORATION` schema:

Copy code

```
CALL <collaboration_name>.COLLABORATION.<procedure>( <arguments> );
```

Because each collaboration has its own procedures, they don’t take a collaboration name argument. Some procedures behave the same
way as their `SAMOOHA_BY_SNOWFLAKE_LOCAL_DB` equivalents. For those procedures, this page links to the Collaboration API reference for more
details. When you follow those links, ignore the `collaboration_name` argument described there.

The following rules control who can call each procedure:

- The role that owns the collaboration object in your account can call every procedure.
- Other roles need the [application role](/user-guide/cleanrooms/native/access-control#label-dcr-native-application-roles)
  listed in the procedure’s access requirements.
- Your account’s collaboration role also applies. For example, only analysis runners can run analyses, and only the collaboration
  owner can call `EDIT`.

## Collaboration details procedures

Use these procedures to view information about a collaboration and to manage its configuration settings.

### GET\_DETAILS

Returns information about the collaboration, including its current collaboration specification.

#### Syntax

Copy code

```
GET_DETAILS()
```

#### Returns

A table with the following columns:

- `NAME`: The name of the collaboration in your account.
- `TITLE`: The `title` field from the collaboration specification.
- `COLLABORATION_FRAMEWORK_VERSION`: The version of the clean rooms framework that the collaboration uses.
- `COLLABORATION_SPEC`: The current collaboration specification.
- `CREATED_ON`: The date and time when the collaboration was created.
- `UPDATED_ON`: The date and time when the collaboration was last updated.

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_VIEWER` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.GET_DETAILS();
```

---

### GET\_COLLABORATORS

Returns each collaborator in the collaboration and their current status. This procedure is the native equivalent of the
Collaboration API [GET\_STATUS](/user-guide/cleanrooms/collaboration-api-reference#label-dcr-collaboration-get-status-reference)
procedure.

#### Syntax

Copy code

```
GET_COLLABORATORS()
```

#### Returns

A table with one row for each collaborator and the following columns:

- `COLLABORATOR_ACCOUNT`: The collaborator’s account.
- `COLLABORATOR_ALIAS`: The collaborator’s alias, as declared in the collaboration specification.
- `COLLABORATOR_ROLES`: The collaborator’s roles in the collaboration, such as `owner`, `data_provider`, and `analysis_runner`.
- `COLLABORATOR_STATUS`: The collaborator’s status in the collaboration. For the possible values, see the following table.
- `DETAILS`: Additional details about the collaborator’s status, such as error information.
- `REGION`: The region of the collaborator’s account.
- `UPDATED_ON`: The date and time when the status was last updated.

The `COLLABORATOR_STATUS` column shows one of the following values:

| Status | Description |
| --- | --- |
| `INVITED` | The collaborator hasn’t joined the collaboration yet, or Snowflake hasn’t finished processing their join. |
| `JOINING` | Snowflake is processing the collaborator’s join. |
| `JOINED` | The collaborator joined the collaboration. |
| `JOIN_FAILED` | Joining the collaboration failed. The `DETAILS` column describes the failure. |
| `LEFT` | The collaborator left the collaboration or was removed from it. |
| `LEAVE_FAILED` | Leaving the collaboration failed. |
| `DROP_FAILED` | The collaborator started tearing down the collaboration, and the teardown failed. |

Expand

Show lessSee more

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_VIEWER` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.GET_COLLABORATORS();
```

---

### GET\_CONFIGURATION

Returns the collaboration’s configuration settings and their current values.

#### Syntax

Copy code

```
GET_CONFIGURATION()
```

#### Returns

A table with the following columns:

- `CONFIGURATION`: The name of the configuration setting.
- `VALUE`: The current value of the setting.
- `STATUS`: `ACTIVE` if the value is in effect, or `PENDING` if the change hasn’t taken effect yet.

For the available settings, see [SET\_CONFIGURATION](#label-dcr-native-set-configuration).

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_VIEWER` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.GET_CONFIGURATION();
```

---

### SET\_CONFIGURATION

Sets the value of a configuration setting for the collaboration in your account.

#### Syntax

Copy code

```
SET_CONFIGURATION( '<config_name>', '<value>' )
```

#### Arguments

`config_name`
:   The name of the setting. The following settings are supported:

    | Setting | Values | Description |
    | --- | --- | --- |
    | `TEMPLATE_AUTO_APPROVAL` | `'true'`, `'false'` | Specifies whether template requests from other collaborators are approved automatically. Default: `'false'`. |
    | `ALLOW_ML_JOBS_MONITORING` | `'true'`, `'false'` | Specifies whether collaborators can retrieve ML job container logs with the `get_logs` action of `RUN_ML_JOB_ACTION`. Default: `'true'`. Only the collaboration owner can change this setting. |
    | `EXTERNAL_TABLE_ANALYSIS` | `'true'` | Enables external tables and Apache Iceberg™ tables to be used in analyses. After you enable this setting, you can’t disable it. Requires [additional privileges](/user-guide/cleanrooms/native/access-control#label-dcr-native-additional-requirements). |

    Expand

    Show lessSee more

`value`
:   The new value for the setting, as a string.

#### Access requirements

- Your role must own the collaboration in your account, or have the `COLLABORATION_OPERATOR` application role.
- To enable `EXTERNAL_TABLE_ANALYSIS`, your role also needs the `MANAGE FIREWALL_CONFIGURATION` privilege, and the collaboration
  needs permission to use it. For more information, see
  [Additional requirements](/user-guide/cleanrooms/native/access-control#label-dcr-native-additional-requirements).

#### Examples

Turn on automatic approval of template requests:

Copy code

```
CALL my_collab.COLLABORATION.SET_CONFIGURATION('TEMPLATE_AUTO_APPROVAL', 'true');
```

---

### VIEW\_ACTIVITY\_HISTORY

Returns a record of activity in the collaboration, such as analysis runs.

#### Syntax

Copy code

```
VIEW_ACTIVITY_HISTORY()
```

#### Returns

A table with the columns `ACTIVITY_ID`, `ANALYSIS_RUNNER_ALIAS`, `START_TS`, `TOTAL_DURATION`, `STATUS`, `FAILURE_REASON`,
`ACTIVITY_TYPE`, and `ACTIVITY_INFO`. For a description of each column, see
[VIEW\_ACTIVITY\_HISTORY](/user-guide/cleanrooms/collaboration-api-reference#label-dcr-collaboration-view-activity-history-reference)
in the Collaboration API reference.

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_VIEWER` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.VIEW_ACTIVITY_HISTORY();
```

## Data offering procedures

Use these procedures to share your data offerings in a collaboration, stop sharing them, and view the datasets that are available.

### ADD\_DATA\_OFFERING

Shares one of your data offerings with analysis runners in the collaboration. This procedure is the native equivalent of the
Collaboration API [LINK\_DATA\_OFFERING](/user-guide/cleanrooms/collaboration-api-reference#label-dcr-collaboration-link-data-offering-reference)
procedure.

#### Syntax

Copy code

```
ADD_DATA_OFFERING( '<data_offering_id>', <share_with> )
```

#### Arguments

`data_offering_id`
:   The offering ID of your data offering version, in the form `<title>_<version>`.

`share_with`
:   An array of the aliases of the analysis runners to share the data offering with. These analysis runners are added to any analysis
    runners that already have access to the data offering.

#### Access requirements

- Your role must own the collaboration in your account, or have the `COLLABORATION_OPERATOR` application role.
- Your role must also have the `USAGE` privilege on the data offering.

#### Examples

Share version `v2` of the `customers` data offering with the `runner` collaborator:

Copy code

```
CALL my_collab.COLLABORATION.ADD_DATA_OFFERING('customers_v2', ['runner']);
```

---

### REMOVE\_DATA\_OFFERING

Removes access to one of your data offerings for the specified analysis runners. This procedure is the native equivalent of the
Collaboration API [UNLINK\_DATA\_OFFERING](/user-guide/cleanrooms/collaboration-api-reference#label-dcr-collaboration-unlink-data-offering-reference)
procedure.

#### Syntax

Copy code

```
REMOVE_DATA_OFFERING( '<data_offering_id>', <remove_for> )
```

#### Arguments

`data_offering_id`
:   The offering ID of your data offering version.

`remove_for`
:   An array of the aliases of the analysis runners that should no longer have access to the data offering. Each analysis runner must
    currently have access.

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_OPERATOR` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.REMOVE_DATA_OFFERING('customers_v2', ['runner']);
```

---

### VIEW\_DATASETS

Returns the datasets that are shared with you in the collaboration, and the datasets that you’ve shared. This procedure is the
native equivalent of the Collaboration API
[VIEW\_DATA\_OFFERINGS](/user-guide/cleanrooms/collaboration-api-reference#label-dcr-collaboration-view-data-offerings-reference)
procedure.

#### Syntax

Copy code

```
VIEW_DATASETS()
```

#### Returns

A table with one row for each dataset and the following columns:

- `TEMPLATE_VIEW_NAME`: The name that you use to pass the dataset to a template in the `source_tables` field of an analysis
  specification. The name has the form `<collaborator_alias>.<data_offering_id>.<dataset_alias>`.
- `TEMPLATE_JOIN_COLUMNS`: The columns that templates can use to join the dataset with other data.
- `ANALYSIS_ALLOWED_COLUMNS`: The columns that templates can return in analysis results.
- `ACTIVATION_ALLOWED_COLUMNS`: The columns that templates can use for activation.
- `FREEFORM_SQL_VIEW_NAME`: For datasets that allow freeform SQL queries, the name of the view to query.
- `FREEFORM_SQL_COLUMN_POLICIES`: For datasets that allow freeform SQL queries, the policies on each column.
- `SHARED_BY`: The alias of the collaborator who shared the dataset.
- `SHARED_WITH`: The aliases of the analysis runners that the dataset is shared with.
- `DATA_OFFERING_ID`: The offering ID of the data offering that contains the dataset.

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_VIEWER` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.VIEW_DATASETS();
```

---

### VIEW\_IDENTITY\_DATASETS

Returns the identity datasets that identity templates have created in the collaboration.

#### Syntax

Copy code

```
VIEW_IDENTITY_DATASETS()
```

#### Returns

A table with the following columns:

- `TEMPLATE_VIEW_NAME`: The name that you use to pass the identity dataset to a template.
- `COLUMNS`: The columns in the identity dataset.
- `UPDATED_ON`: The date and time when the identity dataset was last updated.

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_VIEWER` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.VIEW_IDENTITY_DATASETS();
```

## Template and code spec procedures

Use these procedures to add templates to a collaboration, remove them, and view the templates and code specs that are
available.

### ADD\_TEMPLATE\_REQUEST

Requests adding one of your template offerings to the collaboration for the specified analysis runners. Affected collaborators must
approve the request before the template is added, unless they’ve turned on automatic template approval. To track the request, call
[VIEW\_UPDATE\_REQUESTS](#label-dcr-native-view-update-requests).

#### Syntax

Copy code

```
ADD_TEMPLATE_REQUEST( '<template_offering_id>', <share_with> )
```

#### Arguments

`template_offering_id`
:   The offering ID of your template offering version, in the form `<title>_<version>`.

`share_with`
:   An array of the aliases of the analysis runners who can run the template.

For more information about how template requests are approved, see
[ADD\_TEMPLATE\_REQUEST](/user-guide/cleanrooms/collaboration-api-reference#label-dcr-collaboration-add-template-request-reference)
in the Collaboration API reference.

#### Access requirements

- Your role must own the collaboration in your account, or have the `COLLABORATION_OPERATOR` application role.
- Your role must also have the `USAGE` privilege on the template offering.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.ADD_TEMPLATE_REQUEST('status_counts_v2', ['runner']);
```

---

### REMOVE\_TEMPLATE

Removes a template that you added to the collaboration, for the specified analysis runners. Other collaborators don’t need to
approve the removal.

#### Syntax

Copy code

```
REMOVE_TEMPLATE( '<template_offering_id>', <remove_for> )
```

#### Arguments

`template_offering_id`
:   The offering ID of the template offering version to remove.

`remove_for`
:   An array of the aliases of the analysis runners who should no longer be able to run the template.

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_OPERATOR` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.REMOVE_TEMPLATE('status_counts_v2', ['runner']);
```

---

### VIEW\_TEMPLATES

Returns the templates that you can run in the collaboration, and the templates that you’ve added.

#### Syntax

Copy code

```
VIEW_TEMPLATES()
```

#### Returns

A table with the columns `TEMPLATE_ID`, `TEMPLATE_SPEC`, `PARAMETERS`, `SHARED_BY`, and `SHARED_WITH`. The `TEMPLATE_ID` column
contains the template offering ID, which you pass in the `template` field of an analysis specification. For a description of the
other columns, see
[VIEW\_TEMPLATES](/user-guide/cleanrooms/collaboration-api-reference#label-dcr-collaboration-view-templates-reference) in the
Collaboration API reference.

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_VIEWER` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.VIEW_TEMPLATES();
```

---

### VIEW\_CODE\_SPECS

Returns the code specs that are used by templates that you created or can run.

#### Syntax

Copy code

```
VIEW_CODE_SPECS()
```

#### Returns

A table with the following columns:

- `CODE_SPEC_ID`: The code offering ID of the code spec.
- `CODE_SPEC`: The code specification.
- `SHARED_BY`: The alias of the collaborator who shared the code spec.

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_VIEWER` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.VIEW_CODE_SPECS();
```

## Update request procedures

Some changes to a collaboration, such as adding a template or editing the collaboration specification, create an *update request*
that affected collaborators must approve. Use these procedures to view, approve, and reject update requests, and to request edits
to the collaboration.

### VIEW\_UPDATE\_REQUESTS

Returns the update requests that you created, and the update requests that you can approve or reject.

#### Syntax

Copy code

```
VIEW_UPDATE_REQUESTS()
```

#### Returns

A table with the columns `ID`, `TYPE`, `STATUS`, `APPROVAL_LOG`, `DETAILS`, `SPEC`, `CREATED_ON`, and `UPDATED_ON`. Use the value in
the `ID` column to approve or reject a request. For a description of each column, see
[VIEW\_UPDATE\_REQUESTS](/user-guide/cleanrooms/collaboration-api-reference#label-dcr-collaboration-view-update-requests-reference)
in the Collaboration API reference.

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_VIEWER` or `COLLABORATION_OPERATOR` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.VIEW_UPDATE_REQUESTS();
```

---

### APPROVE\_UPDATE\_REQUEST

Approves an update request.

#### Syntax

Copy code

```
APPROVE_UPDATE_REQUEST( '<request_id>' )
```

#### Arguments

`request_id`
:   The ID of the update request, from the `ID` column of [VIEW\_UPDATE\_REQUESTS](#label-dcr-native-view-update-requests).

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_OPERATOR` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.APPROVE_UPDATE_REQUEST('<request_id>');
```

---

### REJECT\_UPDATE\_REQUEST

Rejects an update request.

#### Syntax

Copy code

```
REJECT_UPDATE_REQUEST( '<request_id>', '<reason>' )
```

#### Arguments

`request_id`
:   The ID of the update request, from the `ID` column of [VIEW\_UPDATE\_REQUESTS](#label-dcr-native-view-update-requests).

`reason`
:   The reason for rejecting the request.

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_OPERATOR` application role.

#### Examples

Copy code

```
CALL my_collab.COLLABORATION.REJECT_UPDATE_REQUEST('<request_id>', 'Template output includes restricted columns.');
```

---

### EDIT

Requests changes to the collaboration by submitting a new version of the collaboration specification. Only the collaboration owner
can call this procedure. Collaborators who are affected by the changes must approve them before they take effect.

#### Syntax

Copy code

```
EDIT( '<target_collaboration_spec>' )
```

#### Arguments

`target_collaboration_spec`
:   The complete collaboration specification as it should be after the changes. To get the current specification, call
    [GET\_DETAILS](#label-dcr-native-get-details).

For more information about which changes you can make and who must approve them, see
[EDIT](/user-guide/cleanrooms/collaboration-api-reference#label-dcr-collaboration-edit-reference) in the Collaboration API
reference.

#### Usage notes

- The collaboration specification can’t exceed 1 MiB.

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_OPERATOR` application role. Your account must also be the collaboration owner.

## Analysis procedures

Use these procedures to run analyses and to manage ML jobs in the collaboration.

### RUN

Runs a template on one or more datasets and returns the results.

#### Syntax

Copy code

```
RUN( '<analysis_spec>' )
```

#### Arguments

`analysis_spec`
:   An [analysis specification](/user-guide/cleanrooms/spec-analysis) that names the template to run and the datasets to pass to it.
    Use a `TEMPLATE_ID` value from [VIEW\_TEMPLATES](#label-dcr-native-view-templates) for the template, and `TEMPLATE_VIEW_NAME`
    values from [VIEW\_DATASETS](#label-dcr-native-view-datasets) for the datasets.

#### Usage notes

- `RUN` accepts only an analysis specification. Unlike the Collaboration API, it doesn’t accept individual template, table, and
  argument parameters.
- You need an active warehouse to run an analysis.
- When you run a template that starts an ML job, `RUN` returns the job ID. For more information, see
  [ML jobs](#label-dcr-native-ml-jobs).

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_RUNNER` application role. Your account must also be an analysis runner in the collaboration.

#### Examples

Run the `status_counts_v1` template on the `customers` dataset from the `provider` collaborator:

Copy code

```
CALL my_collab.COLLABORATION.RUN($$
api_version: 2.0.0
spec_type: analysis
template: status_counts_v1
template_configuration:
  view_mappings:
    source_tables:
      - provider.customers_v1.customers
$$);
```

---

### RUN\_ML\_JOB\_ACTION

Gets the status, logs, or result of an ML job that was started in the collaboration.

#### Syntax

Copy code

```
RUN_ML_JOB_ACTION( '<ml_job_action_spec>' )
```

#### Arguments

`ml_job_action_spec`
:   A specification that identifies the ML job and the action to perform. For the format of this specification, see
    [RUN\_ML\_JOB\_ACTION](/user-guide/cleanrooms/collaboration-api-reference#label-dcr-collaboration-run-ml-job-action) in the
    Collaboration API reference.

#### Access requirements

Your role must own the collaboration in your account, or have the `COLLABORATION_RUNNER` application role.

#### Examples

Get the status of an ML job, using the job ID that [RUN](#label-dcr-native-run) returned when it started the job:

Copy code

```
CALL my_collab.COLLABORATION.RUN_ML_JOB_ACTION($$
api_version: 2.0.0
spec_type: ml_job_action
job_id: <job_id>
action: get_status
$$);
```

---

### ML jobs

An ML job runs a containerized ML workload on a compute pool instead of a warehouse. A template provider registers an ML job code
spec and a template that calls it. An analysis runner then runs that template with [RUN](#label-dcr-native-run). For more
information about ML jobs, including how to register ML job code specs and templates, see
[ML Jobs in Data Clean Rooms](/user-guide/cleanrooms/ml-jobs).

To run an ML job in a native collaboration, complete the following steps in the analysis runner’s account:

1. Create a compute pool for the collaboration, and grant the collaboration usage on the compute pool and on the warehouse that the
   template uses for queries. Where the
   [ML Jobs](/user-guide/cleanrooms/ml-jobs#label-dcr-ml-jobs-analysis-runner) instructions for installed clean rooms use the
   name of the installed clean room application, use the name of your collaboration object:

   Copy code

   ```
   CREATE COMPUTE POOL my_ml_pool
     FOR APPLICATION my_collab
     MIN_NODES = 1
     MAX_NODES = 1
     INSTANCE_FAMILY = CPU_X64_XS
     AUTO_RESUME = TRUE;

   GRANT USAGE ON COMPUTE POOL my_ml_pool TO APPLICATION my_collab;
   GRANT USAGE ON WAREHOUSE app_wh TO APPLICATION my_collab;
   ```
2. Run the template with [RUN](#label-dcr-native-run), and pass the name of the compute pool as a template argument. The template
   defines the name of this argument, which is usually `compute_pool`:

   Copy code

   ```
   CALL my_collab.COLLABORATION.RUN($$
   api_version: 2.0.0
   spec_type: analysis
   template: my_train_template_v1
   template_configuration:
     arguments:
       compute_pool: my_ml_pool
   $$);
   ```

   `RUN` returns the ID of the ML job.
3. To get the job’s status, logs, or result, pass the job ID to [RUN\_ML\_JOB\_ACTION](#label-dcr-native-run-ml-job-action).
