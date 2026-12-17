# Caller’s-rights semantic views

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Semantic views can run with owner’s rights or caller’s rights, the same model as
[stored procedures](/developer-guide/stored-procedure/stored-procedures-rights). Use the `EXECUTE AS` clause of
[CREATE SEMANTIC VIEW](/sql-reference/sql/create-semantic-view), or the
`execute_as` key in the [YAML specification](/user-guide/views-semantic/semantic-view-yaml-spec),
to set the mode.

The rights mode controls *object-level* authorization: which role must have privileges on the tables and functions
that a query on the semantic view uses. It doesn’t change *data-level* security. Masking policies and row access policies on
the underlying tables are enforced in both modes. For details, see
[Masking policies and row access policies](#label-semantic-views-callers-rights-policies).

By default, a semantic view runs with **owner’s rights**: anyone granted `SELECT` on the view
can query it, and Snowflake authorizes the underlying tables and functions as the view owner.
This is the same model as a [standard view](/user-guide/views-introduction#label-views-privileges). It’s convenient for
sharing a curated metric layer, because the querying role doesn’t need its own privileges on the underlying tables.

**Caller’s rights** keeps the semantic model (dimensions, metrics, and relationships) while
authorizing every underlying object as the querying role. Granting `SELECT` on the view is no
longer enough. The caller must also be able to read the tables and use the functions that the
query actually uses. Query results and join and aggregation behavior don’t change. Only whose
privileges are checked changes.

Note

Caller’s rights applies only to direct SQL queries against the semantic view, using either the
[SEMANTIC\_VIEW clause](/user-guide/views-semantic/querying#label-semantic-views-querying-semantic-view-clause)
or the [semantic view name in the FROM clause](/user-guide/views-semantic/querying#label-semantic-views-querying-standard-sql).
Cortex Analyst and Cortex Agents always require the end user to have `SELECT` on both the
semantic view and the underlying tables, regardless of the `EXECUTE AS` setting.

## Setting the rights mode

To create a caller’s-rights semantic view with SQL, specify `EXECUTE AS CALLER` after the `COMMENT` clause and before the
`AI_SQL_GENERATION` clause:

Copy code

```
CREATE [ OR REPLACE ] SEMANTIC VIEW [ IF NOT EXISTS ] <name>
  TABLES ( ... )
  [ RELATIONSHIPS ( ... ) ]
  [ FACTS ( ... ) ]
  [ DIMENSIONS ( ... ) ]
  [ METRICS ( ... ) ]
  [ COMMENT = '<comment_about_semantic_view>' ]
  [ EXECUTE AS { CALLER | OWNER } ]
  [ AI_SQL_GENERATION '<instructions_for_sql_generation>' ]
  ...
```

For the full syntax, see [CREATE SEMANTIC VIEW](/sql-reference/sql/create-semantic-view).

The `EXECUTE AS` clause accepts the following values:

| Clause | Meaning |
| --- | --- |
| `EXECUTE AS CALLER` | Caller’s rights. Base tables and UDFs authorize as the querying role. |
| `EXECUTE AS OWNER` | Owner’s rights. Base tables and UDFs authorize as the view owner. |
| (omit the clause) | Same as `EXECUTE AS OWNER`. |

Expand

Show lessSee more

### YAML equivalent

In the [YAML specification](/user-guide/views-semantic/semantic-view-yaml-spec#label-semantic-views-yaml-execute-as),
set the top-level `execute_as` key:

Copy code

```
name: my_semantic_view
execute_as: CALLER   # or OWNER
tables:
  ...
```

[SYSTEM$READ\_YAML\_FROM\_SEMANTIC\_VIEW](/sql-reference/functions/system_read_yaml_from_semantic_view) includes
`execute_as` in the YAML that it returns.

### Changing the rights mode

You can’t change the rights mode of an existing semantic view with
[ALTER SEMANTIC VIEW](/sql-reference/sql/alter-semantic-view) or `CREATE OR ALTER SEMANTIC VIEW`:

- To change the mode, use `CREATE OR REPLACE SEMANTIC VIEW` to recreate the semantic view with the new mode. To keep
  existing grants on the semantic view, specify `COPY GRANTS`.
- A `CREATE OR ALTER SEMANTIC VIEW` statement that specifies a different mode fails with an error. If you omit the
  `EXECUTE AS` clause, or restate the existing mode, the semantic view keeps its current mode.

## Comparing owner’s rights and caller’s rights

The following table compares the privileges that each mode checks:

| Requirement | `EXECUTE AS OWNER` (default) | `EXECUTE AS CALLER` |
| --- | --- | --- |
| Who must hold `SELECT` on the semantic view | The querying role | The querying role |
| Who must hold `SELECT` on base tables used by the query | The view owner | The querying role |
| Who must hold `USAGE` on UDFs used in calculations | The view owner | The querying role |
| Masking and row access policies on base tables | Enforced | Enforced |
| Typical use | Let roles query the semantic view without needing their own access to the base tables | Keep table-level access control; the view doesn’t widen data access |

Expand

Show lessSee more

## Required privileges

To query a caller’s-rights semantic view, the querying role must hold:

1. `USAGE` or any other privilege on the database and schema that contain the semantic view
2. `SELECT` on the semantic view itself
3. `USAGE` or any other privilege on the database and schema that contain each base table the query touches
4. `SELECT` on each base table the query touches

Authorization is checked per table. In a multi-table semantic view, a query that only
touches tables the caller can access succeeds. A query that needs an unauthorized table fails
and names the missing table in the error message.

## Masking policies and row access policies

The rights mode doesn’t bypass data-level security. In both owner’s-rights and caller’s-rights mode, Snowflake enforces
[masking policies](/user-guide/security-column-intro) and [row access policies](/user-guide/security-row-intro) that are
set on the underlying tables and columns, just as it does when you query a standard view.

- With owner’s rights, a role that can query the semantic view without having privileges on the base tables still sees
  only the rows and unmasked values that the policies allow.
- With caller’s rights, the querying role must also have privileges on the base tables, and the same policies apply.

`CURRENT_ROLE()` in a masking policy or row access policy always returns the role that issued
the query, in both modes. Policies that check `CURRENT_ROLE()` or
[IS\_ROLE\_IN\_SESSION](/sql-reference/functions/is_role_in_session) therefore evaluate the querying user’s role, not the
owner of the semantic view.

Policies that use `INVOKER_ROLE()` behave differently through a semantic view than through a standard view. See
[Limitations](#label-semantic-views-callers-rights-limitations).

## Example

Copy code

```
-- Create a caller's-rights semantic view
CREATE OR REPLACE SEMANTIC VIEW sales_sv
  TABLES (
    orders    AS mydb.myschema.orders    PRIMARY KEY (order_id),
    customers AS mydb.myschema.customers PRIMARY KEY (customer_id)
  )
  RELATIONSHIPS (
    orders_to_customers AS orders(customer_id) REFERENCES customers(customer_id)
  )
  DIMENSIONS (
    orders.order_date  AS order_date,
    orders.region      AS region,
    customers.segment  AS segment
  )
  METRICS (
    orders.total_revenue AS SUM(amount),
    orders.order_count   AS COUNT(order_id)
  )
  EXECUTE AS CALLER;

-- Grant SELECT on the semantic view to both roles
GRANT SELECT ON SEMANTIC VIEW sales_sv TO ROLE analyst;
GRANT SELECT ON SEMANTIC VIEW sales_sv TO ROLE restricted_analyst;

-- Only analyst gets SELECT on the base tables
GRANT SELECT ON TABLE mydb.myschema.orders    TO ROLE analyst;
GRANT SELECT ON TABLE mydb.myschema.customers TO ROLE analyst;
-- restricted_analyst gets no table grants, so queries fail
```

Query the semantic view with either the `SEMANTIC_VIEW` clause or the semantic view name in the FROM clause:

Copy code

```
SELECT * FROM SEMANTIC_VIEW(sales_sv DIMENSIONS region METRICS total_revenue);

SELECT region, AGG(total_revenue) FROM sales_sv GROUP BY region;
```

A role that has `SELECT` on `sales_sv` but not on `orders` or `customers` gets an error
that names the missing table.

## Nested in views, procedures, and functions

For a caller’s-rights semantic view, whose privileges are checked depends on the calling context:

- **Queried directly, or from an `EXECUTE AS CALLER` stored procedure**: Snowflake checks the
  privileges of the user running the query.
- **Used from a regular view, an `EXECUTE AS OWNER` stored procedure, or a SQL UDTF**:
  Snowflake checks the privileges of that object’s owner.

Wrapping a caller’s-rights semantic view doesn’t give callers extra access. They only see data
if the wrapping object’s owner can already read the base tables.

## Inspect the rights mode

[DESCRIBE SEMANTIC VIEW](/sql-reference/sql/desc-semantic-view) returns a row with `property` set to `EXECUTE_AS` and
`property_value` set to `CALLER` or `OWNER`:

Copy code

```
DESC SEMANTIC VIEW sales_sv;
```

[GET\_DDL](/sql-reference/functions/get_ddl) includes the `EXECUTE AS` clause in the output:

Copy code

```
SELECT GET_DDL('SEMANTIC_VIEW', 'sales_sv');
```

The rights mode isn’t included in the output of [SHOW SEMANTIC VIEWS](/sql-reference/sql/show-semantic-views) or in the `SEMANTIC_VIEWS`
views in [Information Schema](/sql-reference/info-schema/semantic_views) and
[Account Usage](/sql-reference/account-usage/semantic_views).

## Limitations

- **No `ALTER SEMANTIC VIEW ... SET EXECUTE AS`**: Use `CREATE OR REPLACE` to change the mode.
- **Cortex Analyst and Cortex Agents**: The `EXECUTE AS` setting doesn’t affect Cortex Analyst
  or Cortex Agents. Both always require the end user to hold `SELECT` on the semantic view and
  `SELECT` on the underlying tables.
- **Importing semantic views**: An owner’s-rights semantic view can’t import a caller’s-rights semantic view. A
  caller’s-rights semantic view can import either caller’s-rights or owner’s-rights semantic views. See
  [Composable semantic views](/user-guide/views-semantic/composable-semantic-views).
- **`INVOKER_ROLE()` in policies**: Currently, when a masking policy or row access policy on an underlying table is
  evaluated through a semantic view, [INVOKER\_ROLE](/sql-reference/functions/invoker_role) returns the querying role,
  even for an owner’s-rights semantic view. This differs from a standard view, where `INVOKER_ROLE()` returns the view
  owner. Policies that use `INVOKER_ROLE()` or
  [IS\_GRANTED\_TO\_INVOKER\_ROLE](/sql-reference/functions/is_granted_to_invoker_role) to grant access based on the view
  owner don’t grant that access through a semantic view.
- **Secondary roles**: If a querying user has secondary roles active (`USE SECONDARY ROLES ALL`)
  that include base table access, the query might succeed unexpectedly. Use `USE SECONDARY ROLES NONE` when testing access boundaries.
