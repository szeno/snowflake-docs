# SEMANTIC\_VIEW\_IMPORTS view

[![Snowflake logo in black (no text)](/static/images/logo-snowflake-black.png)](/static/images/logo-snowflake-black.png) [Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

This Information Schema view displays a row for each semantic view that a [semantic view](/user-guide/views-semantic/overview)
imports by using the `IMPORTS` clause, in the specified (or current) database.

See also:
:   [SEMANTIC\_VIEW\_IMPORTS view (Account Usage)](/sql-reference/account-usage/semantic_view_imports)

## Columns

| Column name | Data type | Description |
| --- | --- | --- |
| `semantic_view_catalog` | VARCHAR | Database to which the semantic view that contains the import belongs. |
| `semantic_view_schema` | VARCHAR | Schema to which the semantic view that contains the import belongs. |
| `semantic_view_name` | VARCHAR | Name of the semantic view that contains the import. |
| `name` | VARCHAR | Name of the import (system-generated, format: `SYS_IMPORT_<uuid>`). |
| `imported_semantic_view_catalog` | VARCHAR | Database to which the imported semantic view belongs. |
| `imported_semantic_view_schema` | VARCHAR | Schema to which the imported semantic view belongs. |
| `imported_semantic_view_name` | VARCHAR | Name of the imported semantic view. |
| `facts_selection` | ARRAY(OBJECT) | Facts that the import selects. Each object has the `table` and `name` fields. NULL when the import doesn’t specify the FACTS clause. |
| `dimensions_selection` | ARRAY(OBJECT) | Dimensions that the import selects. Each object has the `table` and `name` fields. NULL when the import doesn’t specify the DIMENSIONS clause. |
| `metrics_selection` | ARRAY(OBJECT) | Metrics that the import selects. Each object has the `table` and `name` fields. NULL when the import doesn’t specify the METRICS clause. |
| `ai_metadata_selection` | ARRAY(VARCHAR) | Types of AI metadata that the semantic view inherits from the imported semantic view. Possible values are `AI_SQL_GENERATION`, `AI_QUESTION_CATEGORIZATION`, and `AI_VERIFIED_QUERIES`. By default, the array contains `AI_QUESTION_CATEGORIZATION` and `AI_SQL_GENERATION`. |

Expand

Show lessSee more

In the `facts_selection`, `dimensions_selection`, and `metrics_selection` columns, a selector that uses `*` appears with the
`name` field set to `*`. The `table` field contains the logical table name for the `<table_alias>.*` form and is NULL for a bare `*`.
