# Composable semantic views

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

## What are composable semantic views?

Composable semantic views introduce an `IMPORTS` clause that lets one semantic view pull in the full
set of tables, dimensions, facts, metrics, and relationships from another semantic view. This creates a
reusable, shared semantic layer where common business definitions are authored once and referenced by
many downstream views.

Without composability, teams that need the same customer, account, or calendar definitions must duplicate
them in every semantic view. When definitions drift apart, queries return inconsistent results and
maintenance costs increase. Composable semantic views solve this by establishing a single source of truth.

## Use cases

- **Shared dimensions**: Define customer, account, product, geography, or calendar entities in one base
  semantic view. Domain teams (sales, marketing, finance) import the base view and add their own local
  facts and metrics.
- **Centralized governance**: Business-critical definitions (revenue, churn, active users) are owned by a
  central analytics team. Downstream consumers import these definitions and can’t accidentally alter them.
- **Modular semantic layers**: Large organizations can decompose a monolithic semantic view into focused
  modules (one per domain) that compose together, reducing complexity and improving change isolation.
- **Cross-domain queries**: A composed view that imports both a customer dimension and an orders domain
  lets users query revenue by customer segment without writing joins or understanding the physical schema.
- **Controlled AI metadata inheritance**: When composing views, you can choose which AI instructions,
  question categorization, and verified queries are inherited from upstream views. For example, a
  finance-facing view can ignore the sales team’s verified queries while still inheriting SQL generation
  instructions, or a data team view can replace all upstream instructions with its own.
- **Top-down decomposition**: Start with a large, consolidated semantic view and extract focused
  domain-specific views by selectively importing only the calculations each team needs. This avoids
  creating separate views from scratch while keeping each domain’s surface area small.

## SQL syntax

### CREATE SEMANTIC VIEW with IMPORTS

Copy code

```
CREATE [ OR REPLACE ] SEMANTIC VIEW <name>
  IMPORTS (
    <semantic_view_name> [
      [ FACTS ( <calculation_selector> [ , ... ] ) ]
      [ DIMENSIONS ( <calculation_selector> [ , ... ] ) ]
      [ METRICS ( <calculation_selector> [ , ... ] ) ]
      [ AI_SQL_GENERATION { INCLUDE | IGNORE } ]
      [ AI_QUESTION_CATEGORIZATION { INCLUDE | IGNORE } ]
      [ AI_VERIFIED_QUERIES { INCLUDE | IGNORE } ]
    ]
    [ , ... ]
  )
  [ TABLES ( ... ) ]
  [ RELATIONSHIPS ( ... ) ]
  [ FACTS ( ... ) ]
  [ DIMENSIONS ( ... ) ]
  [ METRICS ( ... ) ]
  ...

calculation_selector ::=
  [ <table_alias>. ]{ <calculation_name> | * }
```

The `IMPORTS` clause appears before the `TABLES` clause. You can import one or more semantic views.
A composed view can also omit `TABLES` entirely if it only combines imported entities.

Key rules:

- By default, all public calculations from an imported semantic view are brought in,
  including their associated entities, relationships, primary keys, unique keys, constraints, synonyms,
  comments, `ai_sql_generation`, and `ai_question_categorization`. Verified queries are **not** included
  by default and must be explicitly opted in. To import only specific calculations, list them by name
  using `FACTS`, `DIMENSIONS`, or `METRICS` sub-clauses inside the `IMPORTS` clause (see
  [Selective imports](#label-composable-semantic-views-selective-imports)). To control which AI metadata
  is inherited, use the `AI_SQL_GENERATION`, `AI_QUESTION_CATEGORIZATION`, and `AI_VERIFIED_QUERIES`
  sub-clauses (see [Selective AI metadata imports](#label-composable-semantic-views-selective-ai-imports)).
- Imported entity definitions and relationship keys are immutable in the composing view. You can’t
  rename imported entities or update the join keys of imported relationships.
- Imported entities are referenced by their logical table name and calculation name (for example,
  `customers.d_region` or `orders.m_total`), the same way you reference local objects.
- Relationships between imported entities use logical dimension or fact names, not physical column names.
- A composed view can define local tables alongside imports.
- A composed view can define new metrics on imported entities.
- Any semantic view can be imported as long as the executing role has REFERENCES privilege on it,
  including cross-schema, cross-database, and shared semantic views. An owner’s-rights semantic view can’t
  import a [caller’s-rights semantic view](/user-guide/views-semantic/callers-rights).

### Selective imports (calculations)

To import only specific calculations from a semantic view, list them by name inside the `IMPORTS`
clause using `FACTS`, `DIMENSIONS`, and `METRICS` sub-clauses:

Copy code

```
CREATE SEMANTIC VIEW sv_subset
IMPORTS (
  sv_large
    DIMENSIONS (nation.d_nation_name)
    METRICS (orders.m_order_count)
);
```

Qualify the name of each calculation that belongs to a logical table with the name of the logical table. To import a metric
that doesn’t belong to a logical table, such as a derived metric or a level of detail (LOD) metric defined without a table
alias, use its name without a qualifier.

You can also use `*` to import all of the public calculations of a type, or `table_alias.*`
to import all of the public calculations of a type that belong to one logical table. For example, `METRICS (*)` imports
all of the public metrics, including derived metrics, and `DIMENSIONS (customers.*)` imports all of the public dimensions of
the `customers` logical table. The `table_alias.*` form doesn’t import derived metrics. Snowflake evaluates `*` each time that you query the composed view, so calculations that you later add to the
source view are included.

If any of `FACTS`, `DIMENSIONS`, or `METRICS` are specified, Snowflake imports only the named calculations
and the calculations that they depend on. Any sub-clause that is omitted imports nothing for that calculation type,
other than those dependencies. For example, specifying only `FACTS(...)` means no other dimensions or metrics
are imported from that source view.

The AI metadata options don’t affect which calculations Snowflake imports. If you specify only AI metadata options, Snowflake imports all of the calculations.

Entities (tables) and relationships are not listed explicitly. Snowflake automatically imports the
minimal subgraph of entities and relationships required to support the imported calculations:

- Each entity that has an imported calculation is included.
- If a path exists between any two included entities in the source view, all entities and
  relationships along that path are also included.

This means you can query across entities in the composed view without manually redefining
the join paths.

Note

Snowflake also imports the calculations that the listed calculations depend on, such as a metric
that another metric references, or a fact that a metric uses. You can query these calculations
in the composed view even if you don’t list them in the `IMPORTS` clause.

### Selective AI metadata imports

Each `IMPORTS` entry can independently control whether the upstream semantic view’s AI metadata
(SQL generation instructions, question categorization, and verified queries) is inherited by
the composing view. Use the `AI_SQL_GENERATION`, `AI_QUESTION_CATEGORIZATION`, and
`AI_VERIFIED_QUERIES` sub-clauses with either `include` or `ignore`.

**Default behavior** (when no sub-clause is specified):

| Metadata type | Default | Notes |
| --- | --- | --- |
| `AI_SQL_GENERATION` | `include` | Inherited from the upstream view unless explicitly ignored |
| `AI_QUESTION_CATEGORIZATION` | `include` | Inherited from the upstream view unless explicitly ignored |
| `AI_VERIFIED_QUERIES` | `ignore` | Not inherited unless explicitly set to `include` |

Expand

Show lessSee more

Only deviations from the default are stored in the DDL. For example, setting
`AI_VERIFIED_QUERIES INCLUDE` appears in `GET_DDL` output because it overrides the default, while
`AI_SQL_GENERATION INCLUDE` is omitted because it matches the default.

**Include all AI metadata** (opt in to verified queries, which default to `ignore`):

Copy code

```
CREATE SEMANTIC VIEW analyst_ready_sv
  IMPORTS (
    sales_sv
      AI_SQL_GENERATION INCLUDE
      AI_QUESTION_CATEGORIZATION INCLUDE
      AI_VERIFIED_QUERIES INCLUDE
  );
```

**Ignore all upstream AI metadata** (define your own instructions on the composing view):

Copy code

```
CREATE SEMANTIC VIEW data_team_sv
  IMPORTS (
    sales_sv
      AI_SQL_GENERATION IGNORE
      AI_QUESTION_CATEGORIZATION IGNORE
      AI_VERIFIED_QUERIES IGNORE
  )
  AI_SQL_GENERATION 'This view is for internal use only. All amounts are in thousands.';
```

**Cherry-pick AI metadata across multiple sources** (include verified queries from one source, ignore them from another):

Copy code

```
CREATE SEMANTIC VIEW mixed_sv
  IMPORTS (
    account_dimension
      AI_SQL_GENERATION INCLUDE
      AI_QUESTION_CATEGORIZATION IGNORE
      AI_VERIFIED_QUERIES INCLUDE,   -- account region queries are broadly reusable
    sales_sv
      DIMENSIONS (sales.sale_date)
      METRICS (sales.total_revenue)
      AI_SQL_GENERATION INCLUDE
      AI_QUESTION_CATEGORIZATION IGNORE
      AI_VERIFIED_QUERIES IGNORE     -- sales verified queries are too specific for this view
  )
  AI_QUESTION_CATEGORIZATION 'Categories: Executive Summary, Revenue Trends, Account Health.';
```

AI metadata sub-clauses can be combined with `FACTS`, `DIMENSIONS`, and `METRICS` sub-clauses
on the same import entry. You can also define `AI_VERIFIED_QUERIES` locally on the composing
view alongside inherited ones. Local verified queries are additive.

### Transitive imports

Import chains are resolved transitively. If view A imports view B, and view B imports view C, then
view A has access to all entities from both B and C:

Copy code

```
CREATE OR REPLACE SEMANTIC VIEW sv_mid IMPORTS (sv_orders);
CREATE OR REPLACE SEMANTIC VIEW sv_top IMPORTS (sv_mid);

-- Queries entities originally defined in sv_orders:
SELECT * FROM SEMANTIC_VIEW(sv_top METRICS orders.m_total);
```

Transitive imports bring in all public calculations from each view in the chain. The
import graph must be acyclic: circular imports cause a creation error.

### Runtime behavior

A composed view resolves imported objects at query time (late binding). It doesn’t freeze a snapshot of
the source view’s definitions. If the source is altered to remove an object that the composed view
references, the query fails with error `000904` (invalid identifier).

To fix this, restore the missing object in the source view or update the query.

### Privilege resolution

To create a composed view, the role must have REFERENCES privilege on each directly imported semantic
view, plus SELECT privilege on any new base tables referenced in the composing view’s own `TABLES` clause.

At query time, imported base tables resolve under the source semantic view’s owner role, not the caller’s
role. A user can query a composed view without direct access to the underlying base tables, as long as
they have the appropriate privileges on the composed view itself.

If a source semantic view is a [caller’s-rights semantic view](/user-guide/views-semantic/callers-rights)
(`EXECUTE AS CALLER`), its base tables resolve under the querying role instead. A caller’s-rights semantic view can
import caller’s-rights or owner’s-rights sources, but an owner’s-rights semantic view can’t import a caller’s-rights
source.

## YAML format

Composable semantic views are supported in YAML. Use the `imports` top-level block to specify
which semantic views to import:

Copy code

```
imports:
  - database_name: <DB>
    schema_name: <SCHEMA>
    name: <SEMANTIC_VIEW_NAME>
    facts_selection:
      - table: <TABLE_ALIAS>
        calculation: <CALCULATION_NAME> | '*'
    dimensions_selection:
      - table: <TABLE_ALIAS>
        calculation: <CALCULATION_NAME> | '*'
    metrics_selection:
      - table: <TABLE_ALIAS>
        calculation: <CALCULATION_NAME> | '*'
    ai_sql_generation_selection: include | ignore
    ai_question_categorization_selection: include | ignore
    ai_verified_queries_selection: include | ignore
```

All of the `*_selection` fields are optional. Omitting a field uses the default behavior
(`include` for instructions and categorization, `ignore` for verified queries).

The `facts_selection`, `dimensions_selection`, and `metrics_selection` fields are the YAML equivalent of the
`FACTS`, `DIMENSIONS`, and `METRICS` sub-clauses of the `IMPORTS` clause. They follow the same rules as the SQL selectors:

- Omit `table` for a metric that doesn’t belong to a logical table, such as a derived metric.
- Use `calculation: '*'` with a `table` to select all of the calculations of a type for that logical table (`table_alias.*` in SQL).
  Omit `table` to select all of the calculations of that type (`*` in SQL).
- If you specify any of the three fields, Snowflake imports only the calculations that you list. If you omit all three, Snowflake
  imports all of the calculations.

For example, the following YAML imports all of the dimensions of the `customers` logical table and one metric
of the `orders` logical table, and includes the verified queries of the imported semantic view:

Copy code

```
imports:
  - database_name: my_db
    schema_name: my_schema
    name: sv_sales
    dimensions_selection:
      - table: customers
        calculation: '*'
    metrics_selection:
      - table: orders
        calculation: total_revenue
    ai_verified_queries_selection: include
```

When a composed view defines a local calculation on an imported entity, the exported table entry includes
`is_imported: true` to mark it as a shadow of the imported entity:

Copy code

```
tables:
  - name: ORDERS
    is_imported: true
    metrics:
      - name: M_DOUBLE_TOTAL
        expr: orders.m_total * 2
        access_modifier: public_access
```

The export also includes an `imported_semantic_models` block containing the full YAML body of every
semantic view in the transitive import closure.

## Diamond imports

Diamond import graphs (the same upstream semantic view reachable through multiple paths) are
supported. When two imported semantic views both import from the same upstream view, that
upstream view’s entities, calculations, and relationships appear exactly once in the composed
surface. Snowflake detects the shared source by owning-view identity, not by comparing field values.

Copy code

```
-- sv_base is imported by both sv_sales and sv_marketing
CREATE SEMANTIC VIEW sv_sales    IMPORTS (sv_base) TABLES (...);
CREATE SEMANTIC VIEW sv_marketing IMPORTS (sv_base) TABLES (...);

-- Diamond: sv_combined imports both, but sv_base appears only once
CREATE SEMANTIC VIEW sv_combined IMPORTS (sv_sales, sv_marketing);
```

Name collisions between two different imported views (not the same upstream source) still
cause a creation error. All identifiers across your import graph must be unique.

## Metadata and introspection

The following commands, functions, and views describe the imports of a semantic view.

### DESCRIBE SEMANTIC VIEW

Use the `MODE` option of [DESCRIBE SEMANTIC VIEW](/sql-reference/sql/desc-semantic-view) to control how the command represents imported objects:

Copy code

```
DESC SEMANTIC VIEW <name> MODE = { EXPANDED | COMPACT };
```

- `EXPANDED` (default): Returns the fully flattened semantic view metadata across all imports, including all entities and
  calculations from transitively imported views.
- `COMPACT`: Returns only the definitions local to this semantic view, along with the `IMPORT` rows. If an import selects
  specific calculations, the output also includes those calculations and their logical tables.

The output includes the following rows:

- **IMPORT rows**: Three rows for each directly imported semantic view, with the properties
  `IMPORTED_SEMANTIC_VIEW_DATABASE_NAME`, `IMPORTED_SEMANTIC_VIEW_SCHEMA_NAME`, and `IMPORTED_SEMANTIC_VIEW_NAME`.
- **Imported objects**: In `EXPANDED` mode, rows for the imported logical tables, relationships, and calculations carry the
  `SOURCE_IMPORT` property, which names the `IMPORT` object that they come from. Rows for logical tables and view-level
  calculations also carry the `SOURCE_SEMANTIC_VIEW_*` properties, which identify the semantic view that you import directly.
- **Extended logical tables**: When the composed view defines its own calculation on an imported logical table, the
  `COMPACT` output shows the logical table with the `SOURCE_IMPORT` and `SOURCE_SEMANTIC_VIEW_*` properties, followed by the
  local calculations. It doesn’t repeat the `BASE_TABLE_*` properties of the imported table.

### SHOW SEMANTIC VIEWS

The [SHOW SEMANTIC VIEWS](/sql-reference/sql/show-semantic-views) command includes an `imports` column that lists the direct imports as an array
of fully qualified names. Non-composed views show an empty array (`[]`).

Copy code

```
SHOW SEMANTIC VIEWS LIKE 'SV_COMPOSED';
-- imports column: ["MY_DB.PUBLIC.SV_CUSTOMERS","MY_DB.PUBLIC.SV_ORDERS"]

SHOW SEMANTIC VIEWS LIKE 'SV_CUSTOMERS';
-- imports column: []
```

### SHOW SEMANTIC DIMENSIONS, METRICS, and FACTS

When you run [SHOW SEMANTIC DIMENSIONS](/sql-reference/sql/show-semantic-dimensions), [SHOW SEMANTIC METRICS](/sql-reference/sql/show-semantic-metrics), or
[SHOW SEMANTIC FACTS](/sql-reference/sql/show-semantic-facts) with the name of a composed semantic view in the IN clause, the output includes the
public calculations that the view imports, in addition to the ones that it defines. When you specify a schema, database, or
account, the output lists only the calculations that each semantic view defines.

### GET\_DDL

[GET\_DDL](/sql-reference/functions/get_ddl) returns the `IMPORTS` clause with the fully qualified names of the directly imported
semantic views. The TABLES clause lists only the logical tables that the view defines:

Copy code

```
SELECT GET_DDL('SEMANTIC_VIEW', 'sv_composed');
```

### Information Schema, Account Usage, and Organization Usage views

The following views list the imports of semantic views:

- [SEMANTIC\_VIEW\_IMPORTS view](/sql-reference/info-schema/semantic_view_imports) (Information Schema)
- [SEMANTIC\_VIEW\_IMPORTS view](/sql-reference/account-usage/semantic_view_imports) (Account Usage)
- [SEMANTIC\_VIEW\_IMPORTS view](/sql-reference/organization-usage/semantic_view_imports) (Organization Usage)

The Information Schema [SEMANTIC\_TABLES](/sql-reference/info-schema/semantic_tables),
[SEMANTIC\_RELATIONSHIPS](/sql-reference/info-schema/semantic_relationships),
[SEMANTIC\_FACTS](/sql-reference/info-schema/semantic_facts),
[SEMANTIC\_DIMENSIONS](/sql-reference/info-schema/semantic_dimensions), and
[SEMANTIC\_METRICS](/sql-reference/info-schema/semantic_metrics) views also list the objects that a semantic view imports,
and identify their source in the `source_import` column. The Account Usage and Organization Usage versions of these views
list only the objects that each semantic view defines.

### SYSTEM$READ\_YAML\_FROM\_SEMANTIC\_VIEW

See [YAML format](#label-composable-semantic-views-yaml-format) for the full output structure.

Copy code

```
SELECT SYSTEM$READ_YAML_FROM_SEMANTIC_VIEW('sv_composed');
```

## Limitations

- **Snowsight**: Snowsight doesn’t support semantic views with imports. Attempting to view or manage a
  composed semantic view in Snowsight generates an error.
- **Tableau and OSI exports**: [SYSTEM$EXPORT\_TDS\_FROM\_SEMANTIC\_VIEW](/sql-reference/functions/system_export_tds_from_semantic_view) and
  [SYSTEM$READ\_OSI\_YAML\_FROM\_SEMANTIC\_VIEW](/sql-reference/functions/system_read_osi_yaml_from_semantic_view) don’t include the logical tables, relationships,
  or calculations that a semantic view imports. The output contains only the objects that the semantic view defines.
- **Variables**: Semantic view variables are not supported in composability. Importing a semantic view
  that defines variables has no effect: the variables are not available in the composing view.
- **Caller’s-rights semantic views**: An owner’s-rights semantic view can’t import a caller’s-rights semantic
  view. A caller’s-rights semantic view can import either caller’s-rights or owner’s-rights semantic views. See
  [Caller’s-rights semantic views](/user-guide/views-semantic/callers-rights).
- Composition fails if two imported views define the same logical table alias pointing to different
  physical tables, or the same calculation name with a different SQL expression.

## Example: selective import for top-down decomposition

This example starts with a single large semantic view covering three entities and extracts a smaller
view by importing only the calculations that a specific team needs.

Copy code

```
-- === Large consolidated semantic view ===

CREATE OR REPLACE SEMANTIC VIEW sv_nation_customer_orders
TABLES (
  nation   AS tpch.tpch.nation   PRIMARY KEY (n_nationkey),
  customer AS tpch.tpch.customer PRIMARY KEY (c_custkey),
  orders   AS tpch.tpch.orders   PRIMARY KEY (o_orderkey)
)
RELATIONSHIPS (
  cust_to_nation  AS customer (c_nationkey) REFERENCES nation (n_nationkey),
  orders_to_cust  AS orders   (o_custkey)   REFERENCES customer (c_custkey)
)
FACTS (
  orders.d_orderkey AS o_orderkey
)
DIMENSIONS (
  nation.d_nation_name               AS n_name,
  customer.d_customer_market_segment AS c_mktsegment
)
METRICS (
  customer.m_customer_count AS COUNT(c_custkey),
  orders.m_order_count      AS COUNT(o_orderkey)
);

-- === Smaller view for the analytics team: nation name + order count only ===

CREATE OR REPLACE SEMANTIC VIEW sv_orders_by_nation
IMPORTS (
  sv_nation_customer_orders
    DIMENSIONS (nation.d_nation_name)
    METRICS (orders.m_order_count)
);

-- The composing view contains:
--   Calculations: nation.d_nation_name, orders.m_order_count
--   Entities:     nation, customer, orders  (full path imported)
--   Relationships: cust_to_nation, orders_to_cust
--
-- NOT imported: orders.d_orderkey, customer.d_customer_market_segment, customer.m_customer_count

SELECT * FROM SEMANTIC_VIEW(
  sv_orders_by_nation
  DIMENSIONS nation.d_nation_name
  METRICS    orders.m_order_count
);
```

## Example: shared account dimension across domains

This end-to-end example creates a shared account dimension and imports it into two domain-specific
semantic views (sales and marketing), then runs queries that combine imported and local objects.

Copy code

```
-- === Physical tables ===

CREATE OR REPLACE TABLE accounts (
  account_id INT,
  account_name VARCHAR,
  industry VARCHAR,
  region VARCHAR
);
CREATE OR REPLACE TABLE sales (
  sale_id INT,
  account_id INT,
  amount NUMBER,
  sale_date DATE
);
CREATE OR REPLACE TABLE campaigns (
  campaign_id INT,
  account_id INT,
  spend NUMBER,
  impressions INT
);

INSERT INTO accounts VALUES
  (1, 'Acme Corp', 'Technology', 'US'),
  (2, 'Globex Inc', 'Finance', 'EU'),
  (3, 'Initech', 'Technology', 'US');
INSERT INTO sales VALUES
  (101, 1, 50000, '2025-01-15'),
  (102, 2, 75000, '2025-02-20'),
  (103, 1, 30000, '2025-03-10'),
  (104, 3, 45000, '2025-03-22');
INSERT INTO campaigns VALUES
  (201, 1, 5000, 10000),
  (202, 2, 8000, 25000),
  (203, 3, 3000, 7000);

-- === Base semantic view: shared account dimension ===

CREATE OR REPLACE SEMANTIC VIEW sv_account_dimension
TABLES (
  accounts AS accounts PRIMARY KEY (d_account_id)
)
DIMENSIONS (
  accounts.d_account_id AS account_id,
  accounts.d_account_name AS account_name
    WITH SYNONYMS = ('company', 'client'),
  accounts.d_industry AS industry,
  accounts.d_region AS region
)
METRICS (
  accounts.m_account_count AS COUNT(account_id)
);

-- === Sales domain: imports the shared account dimension ===

CREATE OR REPLACE SEMANTIC VIEW sv_sales
IMPORTS (sv_account_dimension)
TABLES (
  sales AS sales PRIMARY KEY (sale_id)
)
DIMENSIONS (
  sales.d_sale_date AS sale_date,
  sales.d_account_id AS account_id
)
METRICS (
  sales.m_total_revenue AS SUM(amount),
  sales.m_deal_count AS COUNT(sale_id)
)
RELATIONSHIPS (
  sales_to_accounts AS sales(d_account_id) REFERENCES accounts
);

-- === Marketing domain: imports the same shared account dimension ===

CREATE OR REPLACE SEMANTIC VIEW sv_marketing
IMPORTS (sv_account_dimension)
TABLES (
  campaigns AS campaigns PRIMARY KEY (campaign_id)
)
DIMENSIONS (
  campaigns.d_campaign_id AS campaign_id,
  campaigns.d_account_id AS account_id
)
METRICS (
  campaigns.m_total_spend AS SUM(spend),
  campaigns.m_total_impressions AS SUM(impressions)
)
RELATIONSHIPS (
  campaigns_to_accounts AS campaigns(d_account_id) REFERENCES accounts
);

-- === Queries ===

-- Revenue by industry (imported dimension + local metric)
SELECT * FROM SEMANTIC_VIEW(
  sv_sales
  DIMENSIONS accounts.d_industry
  METRICS sales.m_total_revenue
);
-- Expected: Technology = 125000, Finance = 75000

-- Spend by region (imported dimension + local metric)
SELECT * FROM SEMANTIC_VIEW(
  sv_marketing
  DIMENSIONS accounts.d_region
  METRICS campaigns.m_total_spend
);
-- Expected: US = 8000, EU = 8000

-- Account count from imported metric
SELECT * FROM SEMANTIC_VIEW(
  sv_sales
  METRICS accounts.m_account_count
);
-- Expected: 3

-- Mix imported dimension with local dimension
SELECT * FROM SEMANTIC_VIEW(
  sv_sales
  DIMENSIONS accounts.d_account_name, sales.d_sale_date
  METRICS sales.m_total_revenue
);
```
