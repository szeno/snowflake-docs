# SEMANTIC\_RELATIONSHIPS view

This Information Schema view displays a row for each relationship in a semantic view in the specified (or current) database.

See also:
:   [SEMANTIC\_RELATIONSHIPS view (Account Usage)](/sql-reference/account-usage/semantic_relationships)

## Columns

| Column name | Data type | Description |
| --- | --- | --- |
| `semantic_view_catalog` | VARCHAR | Database to which the semantic view belongs. |
| `semantic_view_schema` | VARCHAR | Schema to which the semantic view belongs. |
| `semantic_view_name` | VARCHAR | Name of the semantic view. |
| `name` | VARCHAR | Name of the semantic relationship. |
| `table_name` | VARCHAR | Name of the semantic table referencing the other table. |
| `foreign_keys` | ARRAY(VARCHAR) | List of the names of the columns referring to the columns of the other table. |
| `ref_table_name` | VARCHAR | Name of the semantic table being referenced. |
| `ref_keys` | ARRAY(VARCHAR) | One of the following values:  - For relationships that represent [range joins](/user-guide/views-semantic/sql#label-semantic-views-custom-range-joins), an array that contains   JSON-formatted strings for objects with the following keys:    - The `start_column` key specifies the name of the column that represents the start of the range.   - The `end_column` key specifies the name of the column that represents the end of the range.   - The `type` key is `RANGE`. - For relationships that represent [ASOF joins](/user-guide/views-semantic/sql#label-semantic-views-create-relationships-asof), an array that contains the   following elements:    - The name of the column in the first table.   - A JSON object with the following fields:     - `column`: Name of the column in the second table.     - `type`: `ASOF`.   - For other types of relationships, an array containing the name of the column in the other logical table in the relationship. |
| `source_import` | VARCHAR | Name of the import that the relationship comes from, if the semantic view imports the relationship from another semantic view. NULL if the semantic view defines the relationship. |

Expand

Show lessSee more

If a semantic view [imports other semantic views](/user-guide/views-semantic/composable-semantic-views) (Public Preview), the view lists the relationships that the semantic view imports, as well as the ones that it defines.

The `source_import` column identifies the import in the semantic view that you query. To find the imported semantic view for an import, join
`source_import` to the `name` column of [SEMANTIC\_VIEW\_IMPORTS view](/sql-reference/info-schema/semantic_view_imports). For a transitive import, `source_import` still identifies the import in the semantic view that you query.
