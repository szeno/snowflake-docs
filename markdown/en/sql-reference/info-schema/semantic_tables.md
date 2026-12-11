# SEMANTIC\_TABLES view

This Information Schema view displays a row for each logical table in a semantic view in the specified (or current) database.

See also:
:   [SEMANTIC\_TABLES view (Account Usage)](/sql-reference/account-usage/semantic_tables)

## Columns

| Column name | Data type | Description |
| --- | --- | --- |
| `semantic_view_catalog` | VARCHAR | Database to which the semantic view belongs. |
| `semantic_view_schema` | VARCHAR | Schema to which the semantic view belongs. |
| `semantic_view_name` | VARCHAR | Name of the semantic view. |
| `name` | VARCHAR | Name of the semantic table. |
| `base_table_catalog` | VARCHAR | Database to which the base table belongs. |
| `base_table_schema` | VARCHAR | Schema to which the base table belongs. |
| `base_table_name` | VARCHAR | Name of the base table. |
| `primary_keys` | ARRAY(VARCHAR) | List of the primary key columns of the table. |
| `synonyms` | ARRAY(VARCHAR) | List of the synonyms for the table. |
| `distinct_ranges` | ARRAY(OBJECT) | Array of OBJECT values, which describe the [constraints for the logical table containing the range](/user-guide/views-semantic/sql#label-semantic-views-custom-range-joins). Each object contains the following key-value pairs:   - `constraint_name`: The name of the constraint. - `end_column`: The name of the column that represents the end of the range. - `start_column`: The name of the column that represents the start of the range. |
| `comment` | VARCHAR | Description of the semantic table. |
| `definition` | VARCHAR | The SQL query that defines the logical table, if the table is defined as a [SQL query](/user-guide/views-semantic/inline-view) rather than a physical table. NULL if the table uses a physical base table. |
| `source_import` | VARCHAR | Name of the import that the semantic table comes from, if the semantic view imports the semantic table from another semantic view. NULL if the semantic view defines the semantic table. |
| `source_semantic_view_catalog` | VARCHAR | Database of the directly imported semantic view through which the semantic table comes. NULL if the semantic view defines the semantic table. |
| `source_semantic_view_schema` | VARCHAR | Schema of the directly imported semantic view through which the semantic table comes. NULL if the semantic view defines the semantic table. |
| `source_semantic_view_name` | VARCHAR | Name of the directly imported semantic view through which the semantic table comes. NULL if the semantic view defines the semantic table. |

Expand

Show lessSee more

If a semantic view [imports other semantic views](/user-guide/views-semantic/composable-semantic-views) (Public Preview), the view lists the semantic tables that the semantic view imports, as well as the ones that it defines.

The `source_import` column identifies the import in the semantic view that you query. To find the imported semantic view for an import, join
`source_import` to the `name` column of [SEMANTIC\_VIEW\_IMPORTS view](/sql-reference/info-schema/semantic_view_imports). For a transitive import, the `source_semantic_view_*` columns contain the semantic view that you import directly, not the semantic view that defines the table.

## Examples

List the logical tables in the semantic view `my_semantic_view` in the `mydatabase` database, along with the base table for each logical table:

Copy code

```
SELECT semantic_view_schema, semantic_view_name, name, base_table_catalog, base_table_schema, base_table_name
  FROM mydatabase.INFORMATION_SCHEMA.SEMANTIC_TABLES
  WHERE semantic_view_name = 'MY_SEMANTIC_VIEW';
```
