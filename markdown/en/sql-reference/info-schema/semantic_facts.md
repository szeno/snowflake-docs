# SEMANTIC\_FACTS view

This Information Schema view displays a row for each fact in a semantic view in the specified (or current) database.

See also:
:   [SEMANTIC\_FACTS view (Account Usage)](/sql-reference/account-usage/semantic_facts)

## Columns

| Column name | Data type | Description |
| --- | --- | --- |
| `semantic_view_catalog` | VARCHAR | Database to which the semantic view belongs. |
| `semantic_view_schema` | VARCHAR | Schema to which the semantic view belongs. |
| `semantic_view_name` | VARCHAR | Name of the semantic view. |
| `table_name` | VARCHAR | Name of the semantic table the fact belongs to. |
| `name` | VARCHAR | Name of the fact. |
| `data_type` | VARCHAR | Data type of the fact expression. |
| `expression` | VARCHAR | The SQL expression used to calculate the fact. |
| `synonyms` | ARRAY(VARCHAR) | List of the synonyms for the fact. |
| `comment` | VARCHAR | Description of the fact. |
| `source_import` | VARCHAR | Name of the import that the fact comes from, if the semantic view imports the fact from another semantic view. NULL if the semantic view defines the fact. |

Expand

Show lessSee more

If a semantic view [imports other semantic views](/user-guide/views-semantic/composable-semantic-views) (Public Preview), the view lists the facts that the semantic view imports, as well as the ones that it defines. The `semantic_view_name` column contains the name of the semantic view that you query, for both kinds of facts.

The `source_import` column identifies the import in the semantic view that you query. To find the imported semantic view for an import, join
`source_import` to the `name` column of [SEMANTIC\_VIEW\_IMPORTS view](/sql-reference/info-schema/semantic_view_imports). For a transitive import, `source_import` still identifies the import in the semantic view that you query.

## Access control requirements

[Private facts](/user-guide/views-semantic/sql#label-semantic-views-private) are included only if you are using a role that has been
[granted the REFERENCES or OWNERSHIP privilege on the semantic view](/user-guide/views-semantic/sql#label-semantic-views-privileges).

Otherwise, the view lists only the public facts.
