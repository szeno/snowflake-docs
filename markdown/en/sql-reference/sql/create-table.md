# CREATE TABLE

Creates a new table in the current/specified schema, replaces an existing table, or alters an existing table. A table can have multiple
columns, with each column definition consisting of a name, data type, and optionally whether the column:

- Requires a value (NOT NULL).
- Has a default value.
- Has any referential integrity constraints (primary key, foreign key, and so on).

In addition, this command supports the following variants:

- [CREATE OR ALTER TABLE](#label-create-or-alter-table-syntax) (creates a table if it doesn’t exist, or alters it according to the table definition)
- [DEFINE TABLE](#label-define-table-syntax) (declarative definition of a table’s target state inside a DCM project)
- [CREATE TABLE … AS SELECT](#label-ctas-syntax) (creates a populated table; also referred to as CTAS)
- [CREATE TABLE … USING TEMPLATE](#label-create-table-using-template-syntax) (creates a table with the column definitions derived from a set of staged files)
- [CREATE TABLE … LIKE](#label-create-table-like) (creates an empty copy of an existing table)
- [CREATE TABLE … CLONE](#label-create-table-clone-syntax) (creates a clone of an existing table)
- [CREATE TABLE … FROM ARCHIVE OF](#label-create-table-from-archive-of-syntax) (creates a table from archived data)
- [CREATE TABLE … FROM BACKUP SET](#label-create-table-from-snapshot-set-syntax) (restores a table from a backup under a new name)

See also:
:   [ALTER TABLE](/sql-reference/sql/alter-table) , [DROP TABLE](/sql-reference/sql/drop-table) , [SHOW TABLES](/sql-reference/sql/show-tables) , [DESCRIBE TABLE](/sql-reference/sql/desc-table)

## Syntax

Copy code

```
CREATE [ OR REPLACE ]
    [ { [ { LOCAL | GLOBAL } ] TEMP | TEMPORARY | VOLATILE | TRANSIENT } ]
  TABLE [ IF NOT EXISTS ] <table_name>

  (
    -- Column definition
    <col_name> <col_type> [ [ GENERATED ALWAYS ] AS ( <expr> ) [ VIRTUAL | MATERIALIZED ] ]
      [ inlineConstraint ]
      [ NOT NULL ]
      [ COLLATE '<collation_specification>' ]
      [
        {
          DEFAULT <expr>
          | { AUTOINCREMENT | IDENTITY }
            [
              {
                ( <start_num> , <step_num> )
                | START <num> INCREMENT <num>
              }
            ]
            [ { ORDER | NOORDER } ]
        }
      ]
      [ [ WITH ] MASKING POLICY <policy_name> [ USING ( <col_name> , <cond_col1> , ... ) ] ]
      [ [ WITH ] PROJECTION POLICY <policy_name> ]
      [ [ WITH ] TAG ( <tag_name> = '<tag_value>' [ , <tag_name> = '<tag_value>' , ... ] ) ]
      [ COMMENT '<string_literal>' ]

    -- Additional column definitions
    [ , <col_name> <col_type> [ [ GENERATED ALWAYS ] AS ( <expr> ) [ VIRTUAL | MATERIALIZED ] ] [ ... ] ]

    -- Out-of-line constraints
    [ , outoflineConstraint [ ... ] ]
  )

  [ CLUSTER BY { ( <expr> [ , <expr> , ... ] ) | AUTO } ]
  [ ENABLE_SCHEMA_EVOLUTION = { TRUE | FALSE } ]
  [ DATA_RETENTION_TIME_IN_DAYS = <integer> ]
  [ MAX_DATA_EXTENSION_TIME_IN_DAYS = <integer> ]
  [ CHANGE_TRACKING = { TRUE | FALSE } ]
  [ DEFAULT_DDL_COLLATION = '<collation_specification>' ]
  [ ICEBERG_DEFAULT_DDL_COLLATION = '<collation_specification>' ]
  [ COPY GRANTS ]
  [ ERROR_LOGGING = { TRUE | FALSE } ]
  [ COPY TAGS ]
  [ COPY = ( { COMMENTS | TAGS | GRANTS } [ , ... ] ) ]
  [ COMMENT = '<string_literal>' ]
  [ [ WITH ] ROW ACCESS POLICY <policy_name> ON ( <col_name> [ , <col_name> ... ] ) ]
  [ [ WITH ] AGGREGATION POLICY <policy_name> [ ENTITY KEY ( <col_name> [ , <col_name> ... ] ) ] ]
  [ [ WITH ] JOIN POLICY <policy_name> [ ALLOWED JOIN KEYS ( <col_name> [ , ... ] ) ] ]
  [ [ WITH ] STORAGE LIFECYCLE POLICY <policy_name> ON ( <col_name> [ , <col_name> ... ] ) ]
  [ [ WITH ] TAG ( <tag_name> = '<tag_value>' [ , <tag_name> = '<tag_value>' , ... ] ) ]
  [ WITH CONTACT ( <purpose> = <contact_name> [ , <purpose> = <contact_name> ... ] ) ]
  [ ROW_TIMESTAMP = { TRUE | FALSE } ]
```

Where:

> `col_name` is an [object identifier](/sql-reference/identifiers). It must follow the [requirements for Snowflake identifiers](/sql-reference/identifiers-syntax).
>
> `col_type` is one of the [Snowflake data types](/sql-reference-data-types), such as
> [NUMBER](/sql-reference/data-types-numeric#label-data-type-number) or [VARCHAR](/sql-reference/data-types-text#label-data-types-text-varchar).
>
> `AS ( expr )` defines the column as a virtual column. By default, or when you specify `VIRTUAL`, Snowflake computes the column’s values from the expression at query time. When you specify `MATERIALIZED`, Snowflake stores the computed values when rows are written. For ANSI SQL compatibility, you can also use the equivalent `[ GENERATED ALWAYS ] AS ( expr ) [ VIRTUAL | MATERIALIZED ]` form. When you specify `AS`, the `DEFAULT` clause and `CHECK` constraints can’t be applied to the same column. `NOT NULL` can’t be applied to a non-materialized virtual column, and it’s allowed on a materialized virtual column only when it matches the nullability of the expression. For the full list of allowed expressions, data type rules, and restrictions, see [Virtual Columns](/sql-reference/virtual-columns).
>
> Copy code
>
> ```
> inlineConstraint ::=
>   [ CONSTRAINT <constraint_name> ]
>   {   UNIQUE
>     | PRIMARY KEY
>     | [ FOREIGN KEY ] REFERENCES <ref_table_name> [ ( <ref_col_name> ) ]
>     | CHECK ( <expr> )
>   }
>   [ <constraint_properties> ]
> ```
>
> For additional inline constraint details, see [CREATE | ALTER TABLE … CONSTRAINT](/sql-reference/sql/create-table-constraint).
>
> Copy code
>
> ```
> outoflineConstraint ::=
>   [ CONSTRAINT <constraint_name> ]
>   {   UNIQUE [ ( <col_name> [ , <col_name> , ... ] ) ]
>     | PRIMARY KEY [ ( <col_name> [ , <col_name> , ... ] ) ]
>     | [ FOREIGN KEY ] [ ( <col_name> [ , <col_name> , ... ] ) ]
>       REFERENCES <ref_table_name> [ ( <ref_col_name> [ , <ref_col_name> , ... ] ) ]
>     | CHECK ( <expr> )
>   }
>   [ <constraint_properties> ]
>   [ COMMENT '<string_literal>' ]
> ```
>
> For additional out-of-line constraint details, see [CREATE | ALTER TABLE … CONSTRAINT](/sql-reference/sql/create-table-constraint).

Note

Do not specify copy options using the CREATE STAGE, ALTER STAGE, CREATE TABLE, or ALTER TABLE commands. We recommend that you use the [COPY INTO <table>](/sql-reference/sql/copy-into-table) command to specify copy options.

**Restored table (from a backup)**

Copy code

```
CREATE TABLE <name> FROM BACKUP SET <backup_set> IDENTIFIER '<backup_id>'
```

## Variant syntax

### CREATE OR ALTER TABLE

Creates a table if it doesn’t exist, or alters it according to the table definition. The CREATE OR ALTER TABLE syntax follows the
rules of a CREATE TABLE statement and has the same limitations as an ALTER TABLE statement. If the table is transformed, existing
data in the table is preserved when possible. If a column must be dropped, data loss might occur.

The following changes are supported when altering a table:

- Change table properties and parameters. For example, ENABLE\_SCHEMA\_EVOLUTION, DATA\_RETENTION\_TIME\_IN\_DAYS, or CLUSTER BY.
- Change column data type, default value, nullability, comment, or autoincrement.
- Add new columns to the end of the column list.
- Drop columns.
- Add, drop, or modify inline or out-of-line constraints.
- Add, drop, or modify clustering keys.

For more information, see [CREATE OR ALTER TABLE usage notes](#label-create-or-alter-table-usage-notes) and [CREATE OR ALTER <object>](/sql-reference/sql/create-or-alter).

Copy code

```
CREATE OR ALTER
    [ { [ { LOCAL | GLOBAL } ] TEMP | TEMPORARY | TRANSIENT } ]
  TABLE <table_name> (
    -- Column definition
    <col_name> <col_type>
      [ inlineConstraint ]
      [ NOT NULL ]
      [ COLLATE '<collation_specification>' ]
      [
        {
          DEFAULT <expr>
          | { AUTOINCREMENT | IDENTITY }
            [
              {
                ( <start_num> , <step_num> )
                | START <num> INCREMENT <num>
              }
            ]
            [ { ORDER | NOORDER } ]
        }
      ]
      [ COMMENT '<string_literal>' ]

    -- Additional column definitions
    [ , <col_name> <col_type> [ ... ] ]

    -- Out-of-line constraints
    [ , outoflineConstraint [ ... ] ]
  )
  [ CLUSTER BY ( <expr> [ , <expr> , ... ] ) ]
  [ ENABLE_SCHEMA_EVOLUTION = { TRUE | FALSE } ]
  [ DATA_RETENTION_TIME_IN_DAYS = <integer> ]
  [ MAX_DATA_EXTENSION_TIME_IN_DAYS = <integer> ]
  [ CHANGE_TRACKING = { TRUE | FALSE } ]
  [ DEFAULT_DDL_COLLATION = '<collation_specification>' ]
  [ ICEBERG_DEFAULT_DDL_COLLATION = '<collation_specification>' ]
  [ ERROR_LOGGING = { TRUE | FALSE } ]
  [ COMMENT = '<string_literal>' ]
  [ ROW_TIMESTAMP = { TRUE | FALSE } ]
```

### DEFINE TABLE

DCM Projects uses `DEFINE TABLE` statements to create and manage tables declaratively inside a DCM project. A `DEFINE TABLE`
statement uses the same syntax as [CREATE OR ALTER TABLE](#label-create-or-alter-table-syntax), with the keyword `DEFINE` in
place of `CREATE OR ALTER`.
You can use `DEFINE TABLE` only inside DCM project definition files, not as standalone SQL.
To learn more about DCM Projects, see [Snowflake DCM Projects](/user-guide/dcm-projects/dcm-projects-overview).

### CREATE TABLE … AS SELECT (also referred to as CTAS)

Creates a new table populated with the data returned by a query:

> Copy code
>
> ```
> CREATE [ OR REPLACE ] TABLE <table_name> [ ( <col_name> [ <col_type> ] , <col_name> [ <col_type> ] , ... ) ]
>   [ CLUSTER BY ( <expr> [ , <expr> , ... ] ) ]
>   [ COPY GRANTS ]
>   [ COPY TAGS ]
>   [ COPY = ( { COMMENTS | TAGS | GRANTS } [ , ... ] ) ]
>   [ ... ]
>   AS <query>
> ```

A masking policy can be applied to a column in a CTAS statement. Specify the masking policy after the column data type. Similarly, a
row access policy can be applied to the table. For example:

> Copy code
>
> ```
> CREATE TABLE <table_name> ( <col1> <data_type> [ WITH ] MASKING POLICY <policy_name> [ , ... ] )
>   ...
>   [ WITH ] ROW ACCESS POLICY <policy_name> ON ( <col1> [ , ... ] )
>   [ ... ]
>   AS <query>
> ```

Note

In a CTAS statement, the COPY GRANTS clause is valid only when combined with the OR REPLACE clause. COPY GRANTS copies
permissions from the table being replaced with CREATE OR REPLACE (if it already exists), not from the source
table(s) being queried in the SELECT statement. CTAS with COPY GRANTS allows you to overwrite a table with a new
set of data while keeping existing grants on that table.

For more details about COPY GRANTS, see [COPY GRANTS](/sql-reference/sql/create-table#label-create-table-copy-grants) in this document.

### CREATE TABLE … USING TEMPLATE

Creates a new table with the column definitions derived from a set of staged files using the [INFER\_SCHEMA](/sql-reference/functions/infer_schema) function.
This feature supports Apache Parquet, Apache Avro, ORC, JSON, and CSV files.

If the `INFER_SCHEMA` subquery specifies `INFER_NESTED_TYPES => TRUE`, columns that contain nested data are created as structured
`OBJECT`, `ARRAY`, or `MAP` columns. For more information, see
[Create a table with structured columns from your files](/user-guide/data-load-schema-evolution#label-schema-evolution-structured-types-create).

> Copy code
>
> ```
> CREATE [ OR REPLACE ] TABLE <table_name>
>   [ COPY GRANTS ]
>   USING TEMPLATE <query>
>   [ ... ]
> ```

Note

If the statement is replacing an existing table of the same name, then the grants are copied from the table
being replaced. If there is no existing table of that name, then the grants are copied from the source table
being cloned.

For more details about COPY GRANTS, see [COPY GRANTS](/sql-reference/sql/create-table#label-create-table-copy-grants) in this document.

### CREATE TABLE … LIKE

Creates a new table with the same column definitions as an existing table, but without copying data from the existing table. Column
names, types, defaults, and constraints are copied to the new table:

> Copy code
>
> ```
> CREATE [ OR REPLACE ] TABLE <table_name> LIKE <source_table>
>   [ CLUSTER BY ( <expr> [ , <expr> , ... ] ) ]
>   [ COPY GRANTS ]
>   [ COPY TAGS ]
>   [ COPY = ( { COMMENTS | TAGS | GRANTS } [ , ... ] ) ]
>   [ ... ]
> ```

For more details about COPY GRANTS, see [COPY GRANTS](/sql-reference/sql/create-table#label-create-table-copy-grants) in this document.

> Note
>
> CREATE TABLE … LIKE for a table with an auto-increment sequence accessed through a data share is currently not
> supported.

### CREATE TABLE … CLONE

Creates a new table with the same column definitions and containing all the existing data from the source table, without actually
copying the data. This variant can also be used to clone a table at a specific time/point in the past (using
[Time Travel](/user-guide/data-time-travel)):

> Copy code
>
> ```
> CREATE [ OR REPLACE ]
>     [ {
>           [ { LOCAL | GLOBAL } ] TEMP [ READ ONLY ] |
>           TEMPORARY [ READ ONLY ] |
>           VOLATILE |
>           TRANSIENT
>     } ]
>   TABLE <name> CLONE <source_table>
>     [ { AT | BEFORE } ( { TIMESTAMP => <timestamp> | OFFSET => <time_difference> | STATEMENT => <id> } ) ]
>     [ COPY GRANTS ]
>     [ COPY TAGS ]
>     [ COPY = ( { COMMENTS | TAGS | GRANTS } [ , ... ] ) ]
>     [ ... ]
> ```

Note

- If the statement is replacing an existing table of the same name,
  then the grants are copied from the table being replaced.
  If there is no existing table of that name, then the grants are
  copied from the source table being cloned.
- If you directly clone a table, any streams on that table are not cloned.
- If you clone a schema including tables with streams, then the streams are also cloned.

For more details about COPY GRANTS, see [COPY GRANTS](/sql-reference/sql/create-table#label-create-table-copy-grants) in this document.

For more details about cloning, see [CREATE <object> … CLONE](/sql-reference/sql/create-clone).

For details about cloning dynamic tables to tables, see [Clone a dynamic table to a regular table](/user-guide/dynamic-tables/cloning#label-clone-dt-to-table).

### CREATE TABLE … FROM ARCHIVE OF

Creates a new table containing rows that were archived by a
[storage lifecycle policy](/user-guide/storage-management/storage-lifecycle-policies).
You can specify filter conditions to retrieve specific archived data.

Copy code

```
CREATE [ TRANSIENT ] TABLE [ IF NOT EXISTS ] <name>
  FROM ARCHIVE OF <source_table> [ [ AS ] <alias_name> ]
  WHERE <expression>
```

For more information, see [FROM ARCHIVE OF parameters](#label-create-table-from-archive-params) and
the [Usage notes](/sql-reference/sql/create-table#label-create-table-archive-of-notes).

## Required parameters

`name`
:   Specifies the identifier (i.e. name) for the table; must be unique for the schema in which the table is created.

    In addition, the identifier must start with an alphabetic character and cannot contain spaces or special characters unless the
    entire identifier string is enclosed in double quotes (e.g. `"My object"`). Identifiers enclosed in double quotes are also
    case-sensitive.

    For more details, see [Identifier requirements](/sql-reference/identifiers-syntax).

`col_name`
:   Specifies the column identifier (i.e. name). All the requirements for table identifiers also apply to column identifiers.

    For more details, see [Identifier requirements](/sql-reference/identifiers-syntax) and [Reserved & limited keywords](/sql-reference/reserved-keywords).

    Note

    In addition to the standard reserved keywords, the following keywords cannot be used as column identifiers because they are
    reserved for ANSI-standard context functions:

    - `CURRENT_DATE`
    - `CURRENT_ROLE`
    - `CURRENT_TIME`
    - `CURRENT_TIMESTAMP`
    - `CURRENT_USER`

    For the list of reserved keywords, see [Reserved & limited keywords](/sql-reference/reserved-keywords).

`col_type`
:   Specifies the data type for the column.

    For details about the data types that can be specified for table columns, see [SQL data types reference](/sql-reference-data-types).

`query`
:   Required for CTAS and USING TEMPLATE.

    - For CTAS, specifies the [SELECT statement](/sql-reference/constructs) that populates the table. This query must be
      specified last in the CTAS statement, regardless of the other parameters that you include.
    - For CREATE TABLE … USING TEMPLATE, specifies the subquery that calls the [INFER\_SCHEMA](/sql-reference/functions/infer_schema) function and
      formats the output as an array. Alternatively, `USING TEMPLATE` accepts the INFER\_SCHEMA output as a string
      literal or variable.

`source_table`
:   Required for LIKE, CLONE, and FROM ARCHIVE OF.

    - For CREATE TABLE … LIKE, specifies the table from which properties and column definitions are copied.
    - For CREATE TABLE … CLONE, specifies the table to use as the source for the clone.
    - For CREATE TABLE … FROM ARCHIVE OF, see [FROM ARCHIVE OF parameters](#label-create-table-from-archive-of-syntax).

## Backup parameters

The FROM BACKUP SET clause restores a table from a backup. You don’t specify other table
properties because they’re all the same as in the backed-up table.

Note

The FROM SNAPSHOT SET clause is deprecated. Use FROM BACKUP SET instead.

This form doesn’t have a CREATE OR REPLACE clause. You typically either restore the
table under a new name and recover any data or other objects from this new table,
or rename the original table and then restore the table under the original name.

Note

The restored table is independent of the original table from the backup.
There isn’t any cloning relationship between the restored and original tables.
Therefore, all the micro-partitions in the restored table are owned by that table.

If you want to make backups of the newly restored table, create a new backup set for it.

For more information about backups, see [Backups for disaster recovery and immutable storage](/user-guide/backups).

`backup_set`
:   Specifies the name of a backup set created for a specific table.
    You can use the SHOW BACKUP SETS command to locate the right backup set.

`backup_id`
:   Specifies the identifier of a specific backup within that backup set.
    You can use the SHOW BACKUPS IN BACKUP SET command to locate the right identifier within the backup
    set, based on the creation date and time for the backup.

## FROM ARCHIVE OF parameters

`source_table`
:   Specifies the table whose rows have been archived by a
    [storage lifecycle policy](/user-guide/storage-management/storage-lifecycle-policies). This is the table from which
    archived data is retrieved.

`[ AS ] alias_name`
:   Specifies an optional alias name for the source table reference. Use this alias when referencing columns
    in the WHERE clause.

    Alias names must follow the rules for [Object identifiers](/sql-reference/identifiers).

`WHERE expression`
:   Specifies a required condition that filters the archived rows to retrieve. The expression can reference columns
    from the source table (using the alias if specified).

    For more information about WHERE expressions, see [WHERE](/sql-reference/constructs/where).

## Optional parameters

`{ [ { LOCAL | GLOBAL } ] TEMP [ READ ONLY] |` `TEMPORARY [ READ ONLY] |` `VOLATILE |` `TRANSIENT }`
:   Specifies that the table persists only for the duration of the [session](/user-guide/session-policies) that you created it in. A
    temporary table and all its contents are dropped at the end of the session.

    For a temporary table that exists only for a single [Snowflake Scripting](/developer-guide/snowflake-scripting/index) stored procedure
    execution, use `CREATE OR REPLACE PROCEDURE SCOPED TEMP TABLE` inside the procedure body instead of
    `CREATE TEMPORARY TABLE`. See [Procedure-scoped temporary tables (Snowflake Scripting)](/sql-reference/sql/create-procedure#label-create-procedure-scoped-temp-table).

    The synonyms and abbreviations for `TEMPORARY` (e.g. `GLOBAL TEMPORARY`) are provided for compatibility with other databases
    (e.g. to prevent errors when migrating CREATE TABLE statements). Tables created with any of these keywords appear and behave identically
    to a table created with the `TEMPORARY` keyword.

    Default: No value. If a table is not declared as `TEMPORARY` or `TRANSIENT`, the table is permanent.

    If you want to avoid unexpected conflicts, avoid naming temporary tables after tables that already exist in the schema.

    If you created a temporary table with the same name as another table in the schema, all queries and operations used on the table only
    affect the temporary table in the session, until you drop the temporary table. If you drop the table, you drop the temporary table, and
    not the table that already exists in the schema.

    For information about temporary or transient tables, and how they can affect storage and cost, refer to the following resources:

    - [Working with Temporary and Transient Tables](/user-guide/tables-temp-transient)
    - [Storage costs for Time Travel and Fail-safe](/user-guide/data-cdp-storage-costs)

    `READ ONLY`

    > Specifies that the table is read-only. READ ONLY is valid only for a temporary table that is being created with the
    > [CREATE TABLE … CLONE](#label-create-table-clone-syntax) variant of the CREATE TABLE command.
    >
    > A read-only table does not allow DML operations and only allows the following subset of DDL operations:
    >
    > - ALTER TABLE … { ALTER | MODIFY } COLUMN … { SET | UNSET } COMMENT
    > - ALTER TABLE … { ALTER | MODIFY } COLUMN … { SET | UNSET } MASKING POLICY
    > - ALTER TABLE … { ALTER | MODIFY } COLUMN … { SET | UNSET } TAG
    > - ALTER TABLE … RENAME COLUMN … TO
    > - ALTER TABLE … RENAME TO
    > - ALTER TABLE … { SET | UNSET } COMMENT
    > - ALTER TABLE … { SET | UNSET } TAG
    > - COMMENT
    > - DESCRIBE
    > - DROP
    > - SHOW
    > - UNDROP
    >
    > Read-only tables have a `METADATA$ROW_POSITION` column. This metadata column assigns a row number to each row in
    > the table that is continuous and starts from 0. The row number assigned to each row remains unchanged until the
    > read-only table is dropped.

`TRANSIENT`
:   Specifies that the table is transient.

    Like a permanent table, a transient table exists until explicitly dropped and is visible to any
    user with the appropriate privileges. However, transient tables have a lower level of data protection than permanent tables, meaning
    that data in a transient table might be lost in the event of a system failure. As such, transient tables should only be used for data
    that can be recreated externally to Snowflake.

    Default: No value. If a table is not declared as `TRANSIENT` or `TEMPORARY`, the table is permanent.

    Note

    Transient tables have some storage considerations.

    For more information about these and other considerations when deciding whether to create temporary or transient tables, see
    [Working with Temporary and Transient Tables](/user-guide/tables-temp-transient) and [Storage costs for Time Travel and Fail-safe](/user-guide/data-cdp-storage-costs).

`CONSTRAINT ...`
:   Defines an inline or out-of-line constraint for the specified column(s) in the table.

    For syntax details, see [CREATE | ALTER TABLE … CONSTRAINT](/sql-reference/sql/create-table-constraint). For more information about constraints, see [Constraints](/sql-reference/constraints).

`COLLATE 'collation_specification'`
:   Specifies the collation to use for column operations such as string comparisons. This parameter applies only to
    [text columns](/sql-reference/data-types-text#label-character-datatypes): VARCHAR, STRING, TEXT, and so on. For more information,
    see [Collation specifications](/sql-reference/collation#label-collation-specification).

`DEFAULT ...` or `AUTOINCREMENT ...`
:   Specifies whether a default value is automatically inserted in the column if a value is not explicitly specified via an INSERT
    or CREATE TABLE AS SELECT statement:

    > `DEFAULT expr`
    > :   Column default value is defined by the specified expression which can be any of the following:
    >
    >     - Constant value.
    >     - [Sequence reference](/user-guide/querying-sequences#label-sequence-default-column-values) (`seq_name.NEXTVAL`).
    >     - Simple expression that returns a scalar value.
    >
    >       The simple expression can include a SQL UDF (user-defined function) if the UDF is not a
    >       [secure UDF](/developer-guide/secure-udf-procedure).
    >
    >       Note
    >
    >       If a default expression refers to a SQL UDF, then the function is replaced by its
    >       definition at table creation time. If the user-defined function is redefined in the future, this does not
    >       update the column’s default expression.
    >
    >       The simple expression cannot contain references to:
    >
    >       - Subqueries.
    >       - Aggregates.
    >       - Window functions.
    >       - Secure UDFs.
    >       - UDFs written in languages other than SQL (e.g. Java, JavaScript).
    >       - External functions.
    >
    > `{ AUTOINCREMENT | IDENTITY }` `[ { ( start_num , step_num ) | START num INCREMENT num } ]` `[ { ORDER | NOORDER } ]`
    > :   When you specify AUTOINCREMENT or IDENTITY, the default value for the column starts with a specified number and each
    >     successive value automatically increments by the specified amount.
    >
    >     AUTOINCREMENT and IDENTITY are synonymous and can be used only for columns with numeric data types, such as NUMBER, INT,
    >     FLOAT.
    >
    >     Caution
    >
    >     Snowflake uses a sequence to generate the values for an auto-incremented column. Sequences have limitations;
    >     see [Sequence Semantics](/user-guide/querying-sequences#label-sequence-semantics).
    >
    >     The default value for both the start value and the step/increment value is `1`.
    >
    >     Note
    >
    >     Manually inserting values into an AUTOINCREMENT or IDENTITY column can result in duplicate values. If you manually insert the
    >     value `5` into an AUTOINCREMENT or IDENTITY column, a subsequently inserted row might use the same value `5` as the
    >     default value for the column.
    >
    >     Use ORDER or NOORDER to specify whether or not the values are generated for the auto-incremented column in
    >     [increasing or decreasing order](/user-guide/querying-sequences#label-querying-sequences-increasing-values).
    >
    >     - ORDER specifies that the values generated for a sequence or auto-incremented column are in increasing order (or, if the interval
    >       is a negative value, in decreasing order).
    >
    >       For example, if a sequence or auto-incremented column has `START 1 INCREMENT 2`, the generated values might be
    >       `1`, `3`, `5`, `7`, `9`, etc.
    >     - NOORDER specifies that the values are not guaranteed to be in increasing order.
    >
    >       For example, if a sequence has `START 1 INCREMENT 2`, the generated values might be `1`, `3`, `101`, `5`, `103`, etc.
    >
    >       NOORDER can improve performance when multiple INSERT operations are performed concurrently (for example, when multiple
    >       clients are executing multiple INSERT statements).
    >
    >     If you do not specify ORDER or NOORDER, the [NOORDER\_SEQUENCE\_AS\_DEFAULT](/sql-reference/parameters#label-noorder-sequence-as-default) parameter determines which property is
    >     set.

    Note

    DEFAULT and AUTOINCREMENT are mutually exclusive; only one can be specified for a column.

`MASKING POLICY = policy_name`
:   Specifies the [masking policy](/user-guide/security-column-intro) to set on a column.

    This parameter is not supported by the CREATE OR ALTER variant syntax.

`PROJECTION POLICY policy_name`
:   Specifies the [projection policy](/user-guide/projection-policies) to set on a column.

    This parameter is not supported by the CREATE OR ALTER variant syntax.

`COMMENT 'string_literal'`
:   Specifies a comment for the column.

    (Note that comments can be specified at the column level or the table level. The syntax for each is slightly different.)

`USING ( col_name , cond_col_1 ... )`
:   Specifies the arguments to pass into the conditional masking policy SQL expression.

    The first column in the list specifies the column for the policy conditions to mask or tokenize the data and must match the
    column to which the masking policy is set.

    The additional columns specify the columns to evaluate to determine whether to mask or tokenize the data in each row of the query result
    when a query is made on the first column.

    If the USING clause is omitted, Snowflake treats the conditional masking policy as a normal
    [masking policy](/user-guide/security-column-intro).

`CLUSTER BY ( expr [ , expr , ... ] )`
:   Specifies one or more columns or column expressions in the table as the clustering key. For more details, see
    [Clustering Keys & Clustered Tables](/user-guide/tables-clustering-keys).

    Default: No value (no clustering key is defined for the table)

    Important

    Clustering keys are not intended or recommended for all tables; they typically benefit very large (i.e. multi-terabyte)
    tables.

    Before you specify a clustering key for a table, you should understand micro-partitions. For more information, see [Understanding Snowflake Table Structures](/user-guide/tables-micro-partitions).

`CLUSTER BY AUTO`
:   Enables automatic clustering key selection for the table. Snowflake chooses and applies the clustering key for you, and it can
    adjust the key over time. The table uses Optima Clustering. For more information, see
    [Automatic clustering key selection](/user-guide/tables-auto-reclustering#label-auto-clustering-key-selection).

`ENABLE_SCHEMA_EVOLUTION = { TRUE | FALSE }`
:   Enables or disables automatic changes to the table schema from data loaded into the table from source files, including:

    > - Added columns.
    >
    >   By default, schema evolution is limited to a maximum of 100 added columns per load operation. To request more than 100 added columns per load operation, contact [Snowflake Support](/user-guide/contacting-support).
    > - The NOT NULL constraint can be dropped from any number of columns missing in new data files.

    Setting it to `TRUE` enables automatic table schema evolution. The default `FALSE` disables automatic table schema evolution.

    Note

    Loading data from files evolves the table columns when all of the following are true:

    - The [COPY INTO <table>](/sql-reference/sql/copy-into-table) statement includes the `MATCH_BY_COLUMN_NAME` option.
    - The role used to load the data has the `EVOLVE SCHEMA` or `OWNERSHIP` privilege on the table. For Snowpipe, the role that owns
      the pipe loads the data.

    Additionally, for schema evolution with CSV, when used with `MATCH_BY_COLUMN_NAME` and `PARSE_HEADER`, `ERROR_ON_COLUMN_COUNT_MISMATCH` must be set to false.

    To add nested columns as structured columns, also set the
    [INFER\_NESTED\_TYPES](/sql-reference/sql/copy-into-table#label-copy-option-infer-nested-types) copy option to `TRUE`. For more
    information, see [Detect and evolve structured columns](/user-guide/data-load-schema-evolution#label-schema-evolution-structured-types).

`DATA_RETENTION_TIME_IN_DAYS = integer`
:   Specifies the retention period for the table so that Time Travel actions (SELECT, CLONE, UNDROP) can be performed on historical
    data in the table. For more details, see [Understanding & using Time Travel](/user-guide/data-time-travel) and [Working with Temporary and Transient Tables](/user-guide/tables-temp-transient).

    For a detailed description of this object-level parameter, as well as more information about object parameters, see
    [Parameters](/sql-reference/parameters).

    Values:

    > - Standard Edition: `0` or `1`
    > - Enterprise Edition:
    >   - `0` to `90` for permanent tables
    >   - `0` or `1` for temporary and transient tables

    Default:

    > - Standard Edition: `1`
    > - Enterprise Edition (or higher): `1` (unless a different default value was specified at the schema, database, or account level)

    Note

    A value of `0` effectively disables Time Travel for the table.

`MAX_DATA_EXTENSION_TIME_IN_DAYS = integer`
:   Object parameter that specifies the maximum number of days for which Snowflake can extend the data retention period for the table to
    prevent streams on the table from becoming stale.

    For a detailed description of this parameter, see [MAX\_DATA\_EXTENSION\_TIME\_IN\_DAYS](/sql-reference/parameters#label-max-data-extension-time-in-days).

`CHANGE_TRACKING = { TRUE | FALSE }`
:   Specifies whether to enable change tracking on the table.

    - `TRUE` enables change tracking on the table. This setting adds a pair of hidden columns to the source table and begins
      storing change-tracking metadata in the columns. These columns consume a small amount of storage.

      The change-tracking metadata can be queried using the [CHANGES](/sql-reference/constructs/changes) clause for
      [SELECT](/sql-reference/sql/select) statements, or by creating and querying one or more streams on the table.
    - `FALSE` does not enable change tracking on the table.

    Default: FALSE

`DEFAULT_DDL_COLLATION = 'collation_specification'`
:   Specifies a default [collation specification](/sql-reference/collation#label-collation-specification) for the columns in the table, including columns
    added to the table in the future.

    For more details about the parameter, see [DEFAULT\_DDL\_COLLATION](/sql-reference/parameters#label-default-ddl-collation).

`ICEBERG_DEFAULT_DDL_COLLATION = 'collation_specification'`
:   Specifies a default [collation specification](/sql-reference/collation#label-collation-specification) for new string columns on
    Snowflake-managed Iceberg tables.

    For more information about the parameter, see [ICEBERG\_DEFAULT\_DDL\_COLLATION](/sql-reference/parameters#label-iceberg-default-ddl-collation).

`COPY GRANTS`
:   Specifies to retain the access privileges from the original table when a new table is created using any of the following
    CREATE TABLE variants:

    > - CREATE OR REPLACE TABLE
    > - CREATE TABLE … LIKE
    > - CREATE TABLE … CLONE

    The parameter copies all privileges, except OWNERSHIP, from the existing table to the new table. The new table does not
    inherit any future grants defined for the object type in the schema. By default, the role that executes the CREATE TABLE statement
    owns the new table.

    If the parameter is not included in the CREATE TABLE statement, then the new table does not inherit any explicit access
    privileges granted on the original table, but does inherit any future grants defined for the object type in the schema.

    Note:

    > - With [data sharing](/guides-overview-sharing):
    >
    >   - If the existing table was shared to another account, the replacement table is also shared.
    >   - If the existing table was shared with your account as a data consumer, and access was further granted to other roles in
    >     the account (using `GRANT IMPORTED PRIVILEGES` on the parent database), access is also granted to the replacement
    >     table.
    > - The [SHOW GRANTS](/sql-reference/sql/show-grants) output for the replacement table lists the grantee for the copied privileges as the
    >   role that executed the CREATE TABLE statement, with the current timestamp when the statement was executed.
    > - The operation to copy grants occurs atomically in the CREATE TABLE command (i.e. within the same transaction).
    > - This parameter is not supported by the CREATE OR ALTER variant syntax.

    You can also copy grants with the [`COPY = ( GRANTS )`](/sql-reference/sql/create-table#label-create-table-copy-property) parameter.

`ERROR_LOGGING = { TRUE | FALSE }`
:   Specifies whether to turn on error logging for the table. When error logging is turned on, DML statements and supported
    data loading methods record errors in the table’s error table.

    - `TRUE` turns on error logging for the table. An `INSERT`, `UPDATE`, or `MERGE` statement on the table that
      encounters a supported error no longer fails. Instead, it writes the other rows and records the error. For
      `COPY INTO` and Snowpipe, the `ON_ERROR` copy option still determines how a load handles errors and which errors are
      recorded. To set this property for an existing table, use a role that owns the table.
    - `FALSE` turns off error logging for the table. If the table has an error table, turning off error logging drops the
      error table and the errors in it.

    The error table stores the source data of each error. Before you turn on error logging for a table that stores
    sensitive data, review which roles can query the error table, as described in
    [Access control requirements for error tables](/user-guide/data-engineering/error-tables#label-dml-error-logging-access-control-error-tables).

    For more information, see [Introduction to error logging](/user-guide/data-engineering/error-logging). For DML statements, see
    [Error logging for DML statements](/user-guide/data-engineering/error-logging-dml). For the errors that error logging records when you load files
    with `COPY INTO` or Snowpipe, see [Error logging for COPY INTO and Snowpipe](/user-guide/data-load-error-tables).

    Note

    If the [OPT\_OUT\_ERROR\_LOGGING](/sql-reference/parameters#label-opt-out-error-logging) parameter is set to `TRUE` for a session, DML statements,
    `CREATE TABLE ... AS SELECT` statements, and `COPY INTO` statements in the session don’t record errors, regardless of
    whether error logging is turned on for specific tables. For Snowpipe, only the value that’s set for the account
    applies. For more information, see [Prevent or limit error logging](/user-guide/data-engineering/error-logging#label-error-logging-prevent).

`COPY TAGS`
:   Applies [tags](/user-guide/object-tagging/introduction) when you use any of these CREATE TABLE forms:

    > - CREATE OR REPLACE TABLE
    > - CREATE OR REPLACE TABLE … LIKE
    > - CREATE OR REPLACE TABLE … CLONE

    If the statement uses CREATE OR REPLACE TABLE … COPY TAGS without LIKE, CLONE, or a WITH TAG clause, tags from the replaced table
    and its columns are retained on the new table.

    If the statement uses LIKE, CLONE, or WITH TAG together with COPY TAGS, Snowflake combines tags from the applicable sources. If both
    sources set the same tag, the value from the replaced table (carried over by COPY TAGS) takes precedence.

    For more information, including the effect when you alter columns in the CREATE OR REPLACE statement, see
    [the usage notes for COPY TAGS](/sql-reference/sql/create-table#label-create-table-usage-notes-copy-tags).

    You can also retain tags with the [`COPY = ( TAGS )`](/sql-reference/sql/create-table#label-create-table-copy-property) parameter.

`COPY = ( { COMMENTS | TAGS | GRANTS } [ , ... ] )`
:   Names the kinds of metadata to carry over from the table being replaced onto the new table. Specify one or more kinds,
    separated by commas. The parentheses are required.

    | Kind | Carried over |
    | --- | --- |
    | `COMMENTS` | The table comment and the column comments of the replaced table. |
    | `TAGS` | The tags of the replaced table and its columns. Equivalent to [COPY TAGS](/sql-reference/sql/create-table#label-create-table-copy-tags). |
    | `GRANTS` | The access privileges on the replaced table, except `OWNERSHIP`. Equivalent to [COPY GRANTS](/sql-reference/sql/create-table#label-create-table-copy-grants). |

    Expand

    Show lessSee more

    `COMMENTS` and `TAGS` require `OR REPLACE`. `GRANTS` follows the same rules as `COPY GRANTS`: it requires `OR REPLACE`,
    `LIKE`, or `CLONE`. The parameter is accepted in the `CREATE OR REPLACE TABLE`, CTAS, `LIKE`, and `CLONE` forms.

    A column comment is carried over only when the new table defines a column with the same name and the same data type.
    Column order doesn’t matter. A column that is added, dropped, renamed, or retyped isn’t matched, so it doesn’t receive a
    comment. The table comment is carried over independently of whether any column matches.

    When the replaced table has a comment, that comment takes precedence over a comment the statement itself produces, whether
    the statement specifies an inline `COMMENT` or inherits one from a `CLONE` or `LIKE` source. An empty string counts as a
    comment. When the replaced table has no comment, or a matching column has none, the comment produced by the statement is
    kept.

    You can combine the `COPY = ( ... )` parameter with the `COPY GRANTS` and `COPY TAGS` parameters in the same statement.
    Specifying the same kind both ways has no additional effect.

    For more information, see [the usage notes for COPY = ( … )](/sql-reference/sql/create-table#label-create-table-usage-notes-copy-property).

`COMMENT = 'string_literal'`
:   Specifies a comment for the table.

    Default: No value

    (Note that comments can be specified at the column level, constraint level, or table level. The syntax for each is slightly different.)

`ROW ACCESS POLICY policy_name ON ( col_name [ , col_name ... ] )`
:   Specifies the [row access policy](/user-guide/security-row-intro) to set on a table.

    This parameter is not supported by the CREATE OR ALTER variant syntax.

`AGGREGATION POLICY policy_name [ ENTITY KEY ( col_name [ , col_name ... ] ) ]`
:   Specifies an [aggregation policy](/user-guide/aggregation-policies) to set on a table. You can apply one or more aggregation
    policies on a table.

    Use the optional ENTITY KEY parameter to define which columns uniquely identify an entity within the table. For more information, see
    [Implementing entity-level privacy with aggregation policies](/user-guide/aggregation-policies-entity-privacy). You can specify one or more entity keys for an aggregation policy.

    This parameter is not supported by the CREATE OR ALTER variant syntax.

`JOIN POLICY policy_name [ ALLOWED JOIN KEYS ( col_name [ , ... ] ) ]`
:   Specifies the [join policy](/user-guide/join-policies) to set on a table.

    Use the optional ALLOWED JOIN KEYS parameter to define which columns are allowed to be used as joining columns when
    this policy is in effect. For more information, see [Join policies](/user-guide/join-policies).

    This parameter is not supported by the CREATE OR ALTER variant syntax.

`STORAGE LIFECYCLE POLICY policy_name ON ( col_name [ , col_name ... ] )`
:   Specifies a [storage lifecycle policy](/user-guide/storage-management/storage-lifecycle-policies) to attach to the table.

    The columns specified in the ON clause must match the argument count and data types defined in the policy function signature.
    Snowflake uses these columns to evaluate the policy expression and determine which rows to archive or expire.

    Important

    If you attach an archival storage policy to a table, the table is permanently assigned to the specified archive tier for its lifetime. You can’t change the archive tier by applying a new policy. For example, you can’t specify a policy created with a COOL archive tier in ALTER TABLE…DROP STORAGE LIFECYCLE POLICY and then subsequently alter the table to add a policy created with a COLD archive tier. To alter the archive tier for a table, contact Snowflake Support to request deletion of the currently archived data. For additional considerations, see [Archival storage policies](/user-guide/storage-management/storage-lifecycle-policies#label-slp-archive-limitations).

    For more information about creating and managing storage lifecycle policies, see
    [Create and manage storage lifecycle policies](/user-guide/storage-management/storage-lifecycle-policies-create-manage).

    This parameter is not supported by the CREATE OR ALTER variant syntax.

`ROW_TIMESTAMP = { TRUE | FALSE }`
:   Specifies whether to enable row timestamps on the table. You must use a role with the OWNERSHIP privilege.

    For more information, see [Use row timestamps to measure latency in your pipelines](/user-guide/data-engineering/row-timestamps).

`TAG ( tag_name = 'tag_value' [ , tag_name = 'tag_value' , ... ] )`
:   Specifies the [tag](/user-guide/object-tagging/introduction) name and the tag string value.

    The tag value is always a string, and the maximum number of characters for the tag value is 256.

    For information about specifying tags in a statement, see [Tag quotas](/user-guide/object-tagging/introduction#label-object-tagging-quota).

    This parameter is not supported by the CREATE OR ALTER variant syntax.

`WITH CONTACT ( purpose = contact [ , purpose = contact ...] )`
:   Associate the new object with one or more [contacts](/user-guide/contacts-using).

    Specify the WITH CONTACT clause after all other clauses except the AS clause (if that clause is supported by this command).

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| CREATE TABLE | Schema | Note that creating a temporary table does not require the CREATE TABLE privilege. |
| SELECT | Table, external table, view | Required on queried tables and/or views only when cloning a table or executing CTAS statements. |
| APPLY | Masking policy, row access policy, tag, storage lifecycle policy | Required only when applying a masking policy, row access policy, object tags, storage lifecycle policy, or any combination of these [governance](/guides-overview-govern) features when creating tables. |
| USAGE (external stage) or READ (internal stage) | Stage | Required to derive table column definitions from staged files using CREATE TABLE … USING TEMPLATE statements. |
| OWNERSHIP | Table | - Required to execute a [CREATE OR ALTER TABLE](#label-create-or-alter-table-syntax) statement for an *existing* table.   OWNERSHIP is a special privilege on an object that is automatically granted to the role that created the object, but can also be transferred using the [GRANT OWNERSHIP](/sql-reference/sql/grant-ownership) command to a different role by the owning role (or any role with the MANAGE GRANTS privilege).  Note that in a [managed access schema](/user-guide/security-access-control-configure#label-managed-access-schemas), only the schema owner (i.e. the role with the OWNERSHIP privilege on the schema) or a role with the MANAGE GRANTS privilege can grant or revoke privileges on objects in the schema, including future grants. |

Expand

Show lessSee more

Operating on an object in a schema requires at least one privilege on the parent database and at least one privilege on the parent schema.

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Usage notes

- A schema cannot contain tables and/or views with the same name. When creating a table:

  > - If a view with the same name already exists in the schema, an error is returned and the table is not created.
  > - If a table with the same name already exists in the schema, an error is returned and the table is not created, unless the
  >   optional `OR REPLACE` keyword is included in the command.
  >
  >   Important
  >
  >   Using `OR REPLACE` is the equivalent of using [DROP TABLE](/sql-reference/sql/drop-table) on the existing table and then creating a new table
  >   with the same name; however, the dropped table is not permanently removed from the system. Instead, it is retained in
  >   Time Travel. This is important to note because dropped tables in Time Travel can be recovered, but they also contribute to data
  >   storage for your account. For more information, see [Storage costs for Time Travel and Fail-safe](/user-guide/data-cdp-storage-costs).
  >
  >   CREATE OR REPLACE *<object>* statements are atomic. That is, when an object is replaced, the old object is deleted and the new object is created in a single transaction.
  >
  >   This means that any queries concurrent with the CREATE OR REPLACE TABLE operation use either the old or new table version.
  >
  >   Recreating or swapping a table drops its change data. Any stream on the table becomes [stale](/user-guide/streams-intro#label-streams-staleness). In
  >   addition, any stream on a view that has this table as an underlying table, becomes stale. A stale stream is unreadable.
- The definition for a table is limited to 1 MB.
- The `OR REPLACE` and `IF NOT EXISTS` clauses are mutually exclusive. They can’t both be used in the same statement.
- Similar to [reserved keywords](/sql-reference/reserved-keywords), ANSI-reserved function names
  ([CURRENT\_DATE](/sql-reference/functions/current_date), [CURRENT\_TIMESTAMP](/sql-reference/functions/current_timestamp), etc.) cannot be used as column
  names.
- CREATE OR ALTER TABLE:

  For more information, see [CREATE OR ALTER TABLE usage notes](#label-create-or-alter-table-usage-notes).
- CREATE TABLE … CLONE:

  If the source table has clustering keys, then the new table has clustering keys. By default, Automatic Clustering is suspended
  for the new table – even if Automatic Clustering was not suspended for the source table.

- CREATE TABLE … FROM ARCHIVE OF:

  - Using this command requires the OWNERSHIP privilege on the source table.
  - Specifying column definitions, policies, tags, or other constraints isn’t supported. Snowflake automatically retrieves
    the table schema, policies, tags, and constraints from the source table. For details about how schema
    changes (column add or drop) on the source table affect restore, see
    [Schema evolution](/user-guide/storage-management/storage-lifecycle-policies-retrieving-archived-data#label-slp-schema-evolution).
  - The WHERE clause is required. Reading archived data is expensive and should be performed infrequently.
    Filtering results using the WHERE clause helps you minimize costs by ensuring that Snowflake reads only the data that you
    require from archival storage.
  - To estimate the number of files that Snowflake will retrieve from archive storage, run the [EXPLAIN](/sql-reference/sql/explain) command before
    this operation. The output includes a `createTableFromArchiveData` operation and displays `ARCHIVE OF table` in
    the `objects` column for the TableScan operation. For more information, see [Estimate retrieval costs with EXPLAIN](/user-guide/storage-management/storage-lifecycle-policies-retrieving-archived-data#label-slp-retrieve-explain).
  - To see a history of data retrieval from archive storage, use the [ARCHIVE\_STORAGE\_DATA\_RETRIEVAL\_USAGE\_HISTORY view](/sql-reference/account-usage/archive_storage_data_retrieval_usage_history).
  - When retrieving data from archive using CREATE TABLE … FROM ARCHIVE OF, if the source table inherits a
    tag-based masking policy from its parent schema or database, the target table must be created within the same
    schema or database from which the masking policy is inherited. Attempting to create the target table outside
    that boundary results in an error.
  - To retrieve data from the COLD tier of archive storage, Snowflake must first restore the files from external cloud storage. This process
    can take up to 48 hours.

    To support this process, set the following parameters appropriately:

    - [STATEMENT\_TIMEOUT\_IN\_SECONDS](/sql-reference/parameters#label-statement-timeout-in-seconds) must be at least 48 hours.
    - [ABORT\_DETACHED\_QUERY](/sql-reference/parameters#label-abort-detached-query) must be FALSE.

    Run long retrievals as an asynchronous query from a driver instead of from Snowsight. For examples, see
    [Performing an asynchronous query](/developer-guide/python-connector/python-connector-example#label-python-connector-querying-data-asynchronous) and [Performing an asynchronous query](/developer-guide/jdbc/jdbc-using#label-jdbc-asynchronous-query).

    COLD storage tier restore operations support a maximum of 1 million files per restore operation.
  - If you cancel a CREATE TABLE operation that retrieves data from archive storage, you might still incur retrieval costs.
- CREATE TABLE … CHANGE\_TRACKING = TRUE:

  When change tracking is enabled, the table is locked for the duration of the operation.
  Locks can cause latency with some associated DDL/DML operations.
  For more information, refer to [Resource locking](/sql-reference/transactions#label-txn-locking).
- CREATE TABLE … LIKE:

  If the source table has clustering keys, then the new table has clustering keys. By default, Automatic Clustering is not
  suspended for the new table – even if Automatic Clustering was suspended for the source table.
- CREATE TABLE … AS SELECT (CTAS):

  - If the aliases for the column names in the [SELECT](/sql-reference/sql/select) list are valid columns, then the column definitions
    are not required in the CTAS statement; if omitted, the column names and types are inferred from the underlying query:

    Copy code

    ```
    CREATE TABLE <table_name> AS SELECT ...
    ```

    Alternatively, the names can be explicitly specified using the following syntax:

    Copy code

    ```
    CREATE TABLE <table_name> ( <col1_name> , <col2_name> , ... ) AS SELECT ...
    ```

    The number of column names specified must match the number of [SELECT](/sql-reference/sql/select) list items in the query; the
    types of the columns are inferred from the types produced by the query.
  - When clustering keys are specified in a CTAS statement:

    - Column definitions are required and must be explicitly specified in the statement.
    - By default, [Automatic Clustering](/user-guide/tables-auto-reclustering) is enabled for the new table even if Automatic Clustering is
      suspended for the source table.
    - The data is clustered when the new table is created. A clustered table generates a query plan
      that includes a sort operation and takes longer to create than an equivalent table that is not clustered. For example, the
      second of these commands is likely to take longer than the first:

      Copy code

      ```
      CREATE TABLE ctas_large_table
        AS SELECT * FROM large_table;

      CREATE TABLE ctas_clustered_large_table CLUSTER BY (timestamp)
        AS SELECT * FROM large_table;
      ```

      Alternatively, you can create a table with rows in sorted order by using an ORDER BY clause in the CTAS query.
  - If the statement sets `ERROR_LOGGING = TRUE`, a supported error in a row, such as a conversion error or a CHECK
    constraint violation, doesn’t cause the statement to fail. Instead, the statement creates the table with the other
    rows and records the error in the new table’s error table. For more information, see
    [Error logging for DML statements](/user-guide/data-engineering/error-logging-dml).

- CREATE OR REPLACE … COPY TAGS
  - You don’t need privileges on the tags to use COPY TAGS.
  - You can use COPY TAGS with a CREATE OR REPLACE … CLONE statement, a CREATE OR REPLACE … LIKE statement,
    or a WITH TAG clause. Tags from both sources are combined. If both sources set the same tag, the value from
    the replaced table (carried over by COPY TAGS) takes precedence.
  - If you rename a tagged column in the statement, the column in the new table will not retain the tag.
  - If you change the data type of a tagged column — for example, changing `NUMBER(8)` to `NUMBER(16)` — the column in the new table
    will not retain the tag.
  - If you swap column names in the statement, the tag stays with the column based on its name. For example, suppose only column `a` has a
    tag and you run the following command to swap the names of columns `a` and `b`:

    Copy code

    ```
    CREATE OR REPLACE TABLE dst1 COPY TAGS AS SELECT b AS a, a AS b FROM src1
    ```

    Only column `a` is still tagged in the new table, although it contains the data from column `b` in the source table.

- CREATE OR REPLACE … COPY = ( … )

  - You don’t need any privileges beyond those required to run the `CREATE OR REPLACE` statement.
  - The statement is atomic. If the metadata can’t be carried over, the whole statement fails and the previous table is
    left unchanged.
  - Column matching follows the same name and data type rules as `COPY TAGS`: renaming or retyping a column means the
    column in the new table doesn’t receive the carried-over comment.
  - A statement that specifies `COMMENTS` or `TAGS` without `OR REPLACE` fails, as does a statement that specifies
    `GRANTS` without `OR REPLACE`, `LIKE`, or `CLONE`. `CREATE OR ALTER TABLE` doesn’t support the parameter.
- Inside a transaction, any DDL statement (including CREATE TEMPORARY/TRANSIENT TABLE) commits
  the transaction before executing the DDL statement itself. The DDL statement then runs in its own transaction. The
  next statement after the DDL statement starts a new transaction. Therefore, you can’t create, use, and drop a
  temporary or transient table within a single transaction. If you want to use a temporary or transient table inside a
  transaction, then create the table before the transaction, and drop the table after the transaction.
- Recreating a table (using the optional `OR REPLACE` keyword) drops its history, which makes any stream on the table stale.
  A stale stream is unreadable.
- A single masking policy that uses conditional columns can be applied to multiple tables provided that the column structure of the table
  matches the columns specified in the policy.
- When creating a table with a masking policy on one or more table columns, or a row access policy added to the table, use the
  [POLICY\_CONTEXT](/sql-reference/functions/policy_context) function to simulate a query on the column(s) protected by a masking policy and the table
  protected by a row access policy.

- For creating a table with the WITH STORAGE LIFECYCLE POLICY clause:

  - You must have the necessary privileges to apply the policy. For information about required privileges, see
    [Storage lifecycle policy privileges](/user-guide/security-access-control-privileges#label-security-access-control-slp-privileges).
  - A table can have only one attached storage lifecycle policy.
  - The number of columns must match the argument count in the policy function signature, and the column data must be compatible with the argument types.
  - Associated policies aren’t affected if you rename table columns. Snowflake associates policies to tables by using the column IDs.
  - In order to evaluate and apply storage lifecycle policy expressions, Snowflake internally and temporarily bypasses any governance policies on a table.
- Regarding metadata:

  Attention

  Customers should ensure that no personal data (other than for a User object), sensitive data, export-controlled data, or other regulated data is entered as metadata when using the Snowflake service. For more information, see [Metadata fields in Snowflake](/sql-reference/metadata).

## CREATE OR ALTER TABLE usage notes

- **Limitations**

  - Currently only supports permanent, temporary, transient, and dynamic tables. Read-only, external, Apache Iceberg™, and hybrid tables
    are *not* supported. For dynamic tables, see [CREATE OR ALTER DYNAMIC TABLE](/sql-reference/sql/create-dynamic-table#label-create-or-alter-dt-syntax).
  - All limitations of the [ALTER TABLE](/sql-reference/sql/alter-table) command apply.
  - Currently does *not* support the following:
    - CREATE TABLE … AS SELECT (CTAS) variant syntax.
    - CREATE TABLE … USING TEMPLATE variant syntax.
    - CREATE TABLE … LIKE variant syntax.
    - CREATE TABLE … CLONE variant syntax.
    - Virtual columns (`AS ( <expr> )` column definitions).
- **Table parameters and properties**

  - The absence of a property or parameter that was previously set in the modified table definition results in unsetting it.
  - Unsetting an explicit [parameter](/sql-reference/parameters) value results in setting it to the default parameter value.
    If the parameter is set on the schema or database that contain the table, the table inherits the parameter value set on
    the schema or database.
  - A CREATE OR ALTER TABLE statement doesn’t change the `ERROR_LOGGING` property of an existing table, whether or not
    the statement sets it. To turn error logging on or off for an existing table, use
    [ALTER TABLE](/sql-reference/sql/alter-table).
- **Data governance**

  - Setting or unsetting a tag or policy on a table or column using a CREATE OR ALTER TABLE statement is not supported.

    Existing policies or tags are *not* altered by a CREATE OR ALTER statement and remain unchanged.
- **Constraints**
  Setting or unsetting an inline primary key changes the nullability of the column accordingly. This aligns with the behavior of
  the CREATE TABLE command, but is different from the behavior of the ALTER TABLE command.
- **Columns**

  - New columns can only be added to the end of the column list.
  - Columns cannot be renamed. If you attempt to rename a column, the column is dropped and a new column is added.
  - The default value for a column can only be modified to use a sequence.
  - The default sequence for a column (for example, `SET DEFAULT seq_name.NEXTVAL`) can only be changed if the column
    already has a sequence.
  - For more information about modifying columns, see [ALTER TABLE … ALTER COLUMN](/sql-reference/sql/alter-table-column).
- **Collation**

  - Collation specifications cannot be altered.
  - Setting the [DEFAULT\_DDL\_COLLATION](/sql-reference/parameters#label-default-ddl-collation) parameter in the CREATE OR ALTER TABLE command
    sets the default collation specification for existing columns, which ensures the CREATE OR ALTER TABLE command
    yields the same results as the CREATE TABLE command. Therefore, you can’t use the CREATE OR ALTER TABLE command to set the
    DEFAULT\_DDL\_COLLATION parameter on a table that has existing text columns. You can, however, make collations explicit
    for existing columns when changing the DEFAULT\_DDL\_COLLATION parameter for a table.

    For example, create a new table `my_table` and set the default collation specification for the table to ‘fr’:

    Copy code

    ```
    CREATE OR ALTER TABLE my_table (
      a INT PRIMARY KEY,
      b VARCHAR(20)
    )
    DEFAULT_DDL_COLLATION = 'fr';
    ```

    The collation specification for column `b` is ‘fr’ and cannot be changed. To change the default collation specification for
    table `my_table`, you must explicitly set the collation for text column `b` in the CREATE OR ALTER statement:

    Copy code

    ```
    CREATE OR ALTER TABLE my_table (
      a INT PRIMARY KEY,
      b VARCHAR(200) COLLATE 'fr'
    )
    DEFAULT_DDL_COLLATION = 'de';
    ```

- **Atomicity**

  The CREATE OR ALTER TABLE command does not guarantee atomicity. In the very rare case that a CREATE OR ALTER TABLE statement
  for an extremely wide table fails during execution, it is possible that a subset of changes might have been applied to the table. If there is a possibility
  of partial changes, the error message, in most cases, includes the following text:

  ```
  CREATE OR ALTER execution failed. Partial updates may have been applied.
  ```

  For example, if the statement is attempting to drop column `A` and add a new column `B` to a table, and the
  statement is aborted, it is possible that column `A` was dropped but column `B` was not added.

  Note

  If changes are partially applied, the resulting table is still in a valid state, and you can use additional ALTER TABLE
  statements to complete the original set of changes.

  To recover from partial updates, Snowflake recommends the following recovery mechanisms:

  - Fix forward

    - Re-execute the CREATE OR ALTER TABLE statement. If the statement succeeds on the second attempt, the target
      state is achieved.
    - Investigate the error message. If possible, fix the error and re-execute the CREATE OR ALTER TABLE statement.
  - Roll back

    If it is not possible to fix forward, Snowflake recommends manually rolling back partial changes:

    - Investigate the state of the table using the [DESCRIBE TABLE](/sql-reference/sql/desc-table) and [SHOW TABLES](/sql-reference/sql/show-tables) commands. Determine which partial
      changes were applied, if any.
    - If any partial changes were applied, execute the appropriate ALTER TABLE statements to transform the table back to its
      original state.

      Note

      In some cases, you might not be able to undo partial changes. For more information, see the supported and unsupported
      actions for modifying column properties in the [ALTER TABLE … ALTER COLUMN](/sql-reference/sql/alter-table-column) topic.
  - If you need help recovering from a partial update, contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

## Examples

### Basic examples

Create a simple table in the current database and insert a row in the table:

> Copy code
>
> ```
> CREATE TABLE mytable (amount NUMBER);
>
> +-------------------------------------+
> | status                              |
> %-------------------------------------%
> | Table MYTABLE successfully created. |
> +-------------------------------------+
>
> INSERT INTO mytable VALUES(1);
>
> SHOW TABLES like 'mytable';
>
> +---------------------------------+---------+---------------+-------------+-------+---------+------------+------+-------+--------------+----------------+
> | created_on                      | name    | database_name | schema_name | kind  | comment | cluster_by | rows | bytes | owner        | retention_time |
> |---------------------------------+---------+---------------+-------------+-------+---------+------------+------+-------+--------------+----------------|
> | Mon, 11 Sep 2017 16:32:28 -0700 | MYTABLE | TESTDB        | PUBLIC      | TABLE |         |            |    1 |  1024 | ACCOUNTADMIN | 1              |
> +---------------------------------+---------+---------------+-------------+-------+---------+------------+------+-------+--------------+----------------+
>
> DESC TABLE mytable;
>
> +--------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+
> | name   | type         | kind   | null? | default | primary key | unique key | check | expression | comment |
> |--------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------|
> | AMOUNT | NUMBER(38,0) | COLUMN | Y     | NULL    | N           | N          | NULL  | NULL       | NULL    |
> +--------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+
> ```

Create a simple table and specify comments for both the table and the column in the table:

> Copy code
>
> ```
> CREATE TABLE example (col1 NUMBER COMMENT 'a column comment') COMMENT='a table comment';
>
> +-------------------------------------+
> | status                              |
> %-------------------------------------%
> | Table EXAMPLE successfully created. |
> +-------------------------------------+
>
> SHOW TABLES LIKE 'example';
>
> +---------------------------------+---------+---------------+-------------+-------+-----------------+------------+------+-------+--------------+----------------+
> | created_on                      | name    | database_name | schema_name | kind  | comment         | cluster_by | rows | bytes | owner        | retention_time |
> |---------------------------------+---------+---------------+-------------+-------+-----------------+------------+------+-------+--------------+----------------|
> | Mon, 11 Sep 2017 16:35:59 -0700 | EXAMPLE | TESTDB        | PUBLIC      | TABLE | a table comment |            |    0 |     0 | ACCOUNTADMIN | 1              |
> +---------------------------------+---------+---------------+-------------+-------+-----------------+------------+------+-------+--------------+----------------+
>
> DESC TABLE example;
>
> +------+--------------+--------+-------+---------+-------------+------------+-------+------------+------------------+
> | name | type         | kind   | null? | default | primary key | unique key | check | expression | comment          |
> |------+--------------+--------+-------+---------+-------------+------------+-------+------------+------------------|
> | COL1 | NUMBER(38,0) | COLUMN | Y     | NULL    | N           | N          | NULL  | NULL       | a column comment |
> +------+--------------+--------+-------+---------+-------------+------------+-------+------------+------------------+
> ```

### CTAS examples

Create a table by selecting from an existing table:

> Copy code
>
> ```
> CREATE TABLE mytable_copy (b) AS SELECT * FROM mytable;
>
> DESC TABLE mytable_copy;
>
> +------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+
> | name | type         | kind   | null? | default | primary key | unique key | check | expression | comment |
> |------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------|
> | B    | NUMBER(38,0) | COLUMN | Y     | NULL    | N           | N          | NULL  | NULL       | NULL    |
> +------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+
>
> CREATE TABLE mytable_copy2 AS SELECT b+1 AS c FROM mytable_copy;
>
> DESC TABLE mytable_copy2;
>
> +------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+
> | name | type         | kind   | null? | default | primary key | unique key | check | expression | comment |
> |------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------|
> | C    | NUMBER(39,0) | COLUMN | Y     | NULL    | N           | N          | NULL  | NULL       | NULL    |
> +------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+
>
> SELECT * FROM mytable_copy2;
>
> +---+
> | C |
> %---%
> | 2 |
> +---+
> ```

More advanced example of creating a table by selecting from an existing table; in this example, the values in the `summary_amount`
column in the new table are derived from two columns in the source table:

> Copy code
>
> ```
> CREATE TABLE testtable_summary (name, summary_amount) AS SELECT name, amount1 + amount2 FROM testtable;
> ```

Create a table by selecting columns from a staged Parquet data file:

> Copy code
>
> ```
> CREATE OR REPLACE TABLE parquet_col (
>   custKey NUMBER DEFAULT NULL,
>   orderDate DATE DEFAULT NULL,
>   orderStatus VARCHAR(100) DEFAULT NULL,
>   price VARCHAR(255)
> )
> AS SELECT
>   $1:o_custkey::number,
>   $1:o_orderdate::date,
>   $1:o_orderstatus::text,
>   $1:o_totalprice::text
> FROM @my_stage;
>
> +-----------------------------------------+
> | status                                  |
> %-----------------------------------------%
> | Table PARQUET_COL successfully created. |
> +-----------------------------------------+
>
> DESC TABLE parquet_col;
>
> +-------------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+
> | name        | type         | kind   | null? | default | primary key | unique key | check | expression | comment |
> |-------------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------|
> | CUSTKEY     | NUMBER(38,0) | COLUMN | Y     | NULL    | N           | N          | NULL  | NULL       | NULL    |
> | ORDERDATE   | DATE         | COLUMN | Y     | NULL    | N           | N          | NULL  | NULL       | NULL    |
> | ORDERSTATUS | VARCHAR(100) | COLUMN | Y     | NULL    | N           | N          | NULL  | NULL       | NULL    |
> | PRICE       | VARCHAR(255) | COLUMN | Y     | NULL    | N           | N          | NULL  | NULL       | NULL    |
> +-------------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+
> ```

### CREATE TABLE … LIKE examples

Create a table with the same column definitions as another table, but with no rows:

> Copy code
>
> ```
> CREATE TABLE mytable (amount NUMBER);
>
> INSERT INTO mytable VALUES(1);
>
> SELECT * FROM mytable;
>
> +--------+
> | AMOUNT |
> %--------%
> |      1 |
> +--------+
>
> CREATE TABLE mytable_2 LIKE mytable;
>
> DESC TABLE mytable_2;
>
> +--------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+
> | name   | type         | kind   | null? | default | primary key | unique key | check | expression | comment |
> |--------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------|
> | AMOUNT | NUMBER(38,0) | COLUMN | Y     | NULL    | N           | N          | NULL  | NULL       | NULL    |
> +--------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+
>
> SELECT * FROM mytable_2;
>
> +--------+
> | AMOUNT |
> %--------%
> +--------+
> ```

### CREATE TABLE examples that set parameters and properties

Create a table with automatic clustering key selection:

> Copy code
>
> ```
> CREATE TABLE auto_clustered_table (date TIMESTAMP_NTZ, id NUMBER, content VARIANT) CLUSTER BY AUTO;
> ```

Create a table with a multi-column clustering key:

> Copy code
>
> ```
> CREATE TABLE mytable (date TIMESTAMP_NTZ, id NUMBER, content VARIANT) CLUSTER BY (date, id);
>
> SHOW TABLES LIKE 'mytable';
>
> +---------------------------------+---------+---------------+-------------+-------+---------+------------------+------+-------+--------------+----------------+
> | created_on                      | name    | database_name | schema_name | kind  | comment | cluster_by       | rows | bytes | owner        | retention_time |
> |---------------------------------+---------+---------------+-------------+-------+---------+------------------+------+-------+--------------+----------------|
> | Mon, 11 Sep 2017 16:20:41 -0700 | MYTABLE | TESTDB        | PUBLIC      | TABLE |         | LINEAR(DATE, ID) |    0 |     0 | ACCOUNTADMIN | 1              |
> +---------------------------------+---------+---------------+-------------+-------+---------+------------------+------+-------+--------------+----------------+
> ```

Specify collation for columns in a table:

> Copy code
>
> ```
> CREATE OR REPLACE TABLE collation_demo (
>   uncollated_phrase VARCHAR, 
>   utf8_phrase VARCHAR COLLATE 'utf8',
>   english_phrase VARCHAR COLLATE 'en',
>   spanish_phrase VARCHAR COLLATE 'es');
>
> INSERT INTO collation_demo (
>       uncollated_phrase, 
>       utf8_phrase, 
>       english_phrase, 
>       spanish_phrase) 
>    VALUES (
>      'pinata', 
>      'pinata', 
>      'pinata', 
>      'piñata');
> ```

Recreate a table and carry over its comments, tags, and privileges without restating them:

> Copy code
>
> ```
> CREATE OR REPLACE TABLE orders (
>     order_id NUMBER COMMENT 'Primary key assigned by the order service',
>     order_total NUMBER(12,2) COMMENT 'Order total in USD')
>   COMMENT = 'One row per customer order';
>
> CREATE OR REPLACE TABLE orders (
>     order_id NUMBER,
>     order_total NUMBER(12,2),
>     order_channel VARCHAR COMMENT 'Sales channel the order arrived through')
>   COPY = (COMMENTS, TAGS, GRANTS);
> ```

The table comment and the comments on `order_id` and `order_total` are carried over from the replaced table, along with
any tags and privileges it carried. `order_channel` keeps the comment specified inline, because the replaced table had no
matching column.

When the replaced table already has a comment, that comment takes precedence over an inline `COMMENT` in the new
statement:

> Copy code
>
> ```
> CREATE OR REPLACE TABLE orders (
>     order_id NUMBER,
>     order_total NUMBER(12,2))
>   COMMENT = 'Customer orders'
>   COPY = (COMMENTS);
> ```

The table comment remains `One row per customer order`, which is carried over from the replaced table. To change a table
comment, omit `COMMENTS` from the `COPY = ( ... )` parameter, or use [ALTER TABLE](/sql-reference/sql/alter-table) or
[COMMENT](/sql-reference/sql/comment) after you recreate the table.

### CREATE TABLE … USING TEMPLATE examples

Create a table where the column definitions are derived from a set of staged files that contain Avro, Parquet, or ORC data.

Note that the `mystage` stage and `my_parquet_format` file format referenced in the statement must already exist. A set of files
must already be staged in the cloud storage location referenced in the stage definition.

The following example creates a table using the detected schema from staged files and sorts the columns by `order_id`.
It builds on an example in the [INFER\_SCHEMA](/sql-reference/functions/infer_schema) topic.

> Copy code
>
> ```
> CREATE TABLE mytable
>   USING TEMPLATE (
>     SELECT ARRAY_AGG(OBJECT_CONSTRUCT(*))
>     WITHIN GROUP (ORDER BY order_id)
>       FROM TABLE(
>         INFER_SCHEMA(
>           LOCATION=>'@mystage',
>           FILE_FORMAT=>'my_parquet_format'
>         )
>       ));
> ```

Note that sorting the columns by `order_id` only applies if all staged files share a single schema. If the set of staged data
files includes multiple schemas with shared column names, the order represented in the `order_id` column might not match any
single file.

Note

Using `*` for `ARRAY_AGG(OBJECT_CONSTRUCT())` might result in an error if the returned result is larger than 128 MB.
We recommend that you avoid using `*` for larger result sets, and only use the required columns, `COLUMN NAME`,
`TYPE`, and `NULLABLE`, for the query. Optional column `ORDER_ID` can be included when using
`WITHIN GROUP (ORDER BY order_id)`.

### Temporary table examples

Create a temporary table that is dropped automatically at the end of the session:

> Copy code
>
> ```
> CREATE TEMPORARY TABLE demo_temporary (i INTEGER);
> CREATE TEMP TABLE demo_temp (i INTEGER);
> ```

For compatibility with other vendors, Snowflake also supports using the keywords below as synonyms for TEMPORARY:

> Copy code
>
> ```
> CREATE LOCAL TEMPORARY TABLE demo_local_temporary (i INTEGER);
> CREATE LOCAL TEMP TABLE demo_local_temp (i INTEGER);
>
> CREATE GLOBAL TEMPORARY TABLE demo_global_temporary (i INTEGER);
> CREATE GLOBAL TEMP TABLE demo_global_temp (i INTEGER);
>
> CREATE VOLATILE TABLE demo_volatile (i INTEGER);
> ```

### CREATE OR ALTER TABLE examples

Create a table `my_table` using the CREATE OR ALTER TABLE command:

Copy code

```
CREATE OR ALTER TABLE my_table(a INT);
```

Note

CREATE OR ALTER TABLE statements for existing tables can only be executed by a role
with the OWNERSHIP privilege on table `my_table`.

Alter table `my_table` to add and modify columns and set the DATA\_RETENTION\_TIME\_IN\_DAYS and
DEFAULT\_DDL\_COLLATION parameters:

Copy code

```
CREATE OR ALTER TABLE my_table(
    a INT PRIMARY KEY,
    b VARCHAR(200)
  )
  DATA_RETENTION_TIME_IN_DAYS = 5
  DEFAULT_DDL_COLLATION = 'de';
```

Unset the DATA\_RETENTION\_TIME\_IN\_DAYS parameter. The absence of a parameter in the modified table definition results in unsetting it.
In this case, unsetting the DATA\_RETENTION\_TIME\_IN\_DAYS parameter for the table resets it to the default value of `1`:

Copy code

```
CREATE OR ALTER TABLE my_table(
    a INT PRIMARY KEY,
    c VARCHAR(200)
  )
  DEFAULT_DDL_COLLATION = 'de';
```

The CREATE OR ALTER TABLE command supports adding columns at the end of the column list. If you attempt to rename an existing column, the existing
column is dropped, and a new column with the new column name is added. This might result in data loss if data exists in the original column.

The following example illustrates this behavior.

1. Create a table:

   Copy code

   ```
   CREATE OR ALTER TABLE my_table(
    a INT PRIMARY KEY,
    b INT
     );
   ```
2. Insert data into table `my_table`:

   Copy code

   ```
   INSERT INTO my_table VALUES (1, 2), (2, 3);

   SELECT * FROM my_table;
   ```

   Returns:

   ```
   +---+---+
   | A | B |
   |---+---|
   | 1 | 2 |
   | 2 | 3 |
   +---+---+
   ```
3. Attempt to rename column `b`:

   Copy code

   ```
   CREATE OR ALTER TABLE my_table(
    a INT PRIMARY KEY,
    c INT
     );
   ```

   Column `b` is dropped and column `c` is added:

   Copy code

   ```
   SELECT * FROM my_table;
   ```

   Returns:

   ```
   +---+------+
   | A | C    |
   |---+------|
   | 1 | NULL |
   | 2 | NULL |
   +---+------+
   ```

   Note

   You can recover dropped columns using [Time Travel](/user-guide/data-time-travel).

Setting or unsetting an inline primary key changes the nullability of the column in a way that aligns with the behavior of the
CREATE TABLE command, but is different from the behavior of the ALTER TABLE command. For example, adding a PRIMARY KEY constraint
on a column using an ALTER TABLE statement does not change column nullability.

The following example illustrates this behavior.

1. Create a table:

   Copy code

   ```
   CREATE TABLE t(a INT);
   ```
2. Alter the table to add a PRIMARY KEY constraint:

   Copy code

   ```
   CREATE OR ALTER TABLE t(a INT PRIMARY KEY);
   ```

   Column `a` is now the primary key and is set to NOT NULL:

   Copy code

   ```
   DESC TABLE t;
   ```

   Returns:

   ```
   +------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+-------------+----------------+
   | name | type         | kind   | null? | default | primary key | unique key | check | expression | comment | policy name | privacy domain |
   |------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+-------------+----------------|
   | A    | NUMBER(38,0) | COLUMN | N     | NULL    | Y           | N          | NULL  | NULL       | NULL    | NULL        | NULL           |
   +------+--------------+--------+-------+---------+-------------+------------+-------+------------+---------+-------------+----------------+
   ```
3. Replace table `t`:

   Copy code

   ```
   CREATE OR REPLACE TABLE t(a INT);
   ```
4. Insert a NULL value:

   Copy code

   ```
   INSERT INTO t VALUES (null);
   ```
5. Add a PRIMARY KEY constraint to column `a`.

   The NULL value in column `a` causes the following statement to fail:

   Copy code

   ```
   CREATE OR ALTER TABLE t(a INT PRIMARY KEY);
   ```

   Returns:

   ```
   001471 (42601): SQL compilation error:
   Column 'A' contains null values. Not null constraint cannot be added.
   ```
