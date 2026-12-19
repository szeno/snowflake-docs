description:
:   Deploy spark-migration notebook output to a Snowflake Notebook object.

# Deploy as a Notebook

Use this pattern when the primary deliverable is a Snowflake Notebook: a migrated `.ipynb` plus supporting project files. The skill uploads the project to a stage and creates a `NOTEBOOK` object.

For the other publish targets, see [Deployment patterns](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns).

## When to use it

Example prompts:

- “deploy notebook”
- “deploy the migrated notebook”
- “create notebook from migration output”

A plain deploy does not re-run conversion and does not run parity checks unless you explicitly ask for validation.

## Prerequisites

- Snowflake connection (`snow` CLI or connector). Git is not required for deploy.
- You provide (or confirm):
  - Project directory
  - Main `.ipynb`
  - Database and schema
  - Stage
  - Warehouse (`QUERY_WAREHOUSE`)
  - Notebook name
  - Connection name
- For optional validation only: `snow` CLI available (the skill can offer install help if missing)

## What the skill does

### Remind to fix (blocking)

Before publish, the skill scans for remaining work, for example:

- Snowpark Connect TODO / WARN markers
- Rows in `Issues.csv`
- Unresolved `<DATABASE>` / `<SCHEMA>` / `<WAREHOUSE>` placeholders
- Packages that may need staging

It asks whether to deploy anyway or fix first, and does not continue if you choose to fix.

### Verify the namespace

If the database or schema is missing, you can point to an existing namespace or let the skill create one. Without a working connection, this step is skipped and deploy stops.

### Upload to a stage (blocking)

After confirmation, the skill:

1. Creates a directory-enabled stage if needed.
2. Uploads every project file under `@<database>.<schema>.<stage>/<project>/…`.
3. Lists the stage to confirm the upload.

It stops if the upload is incomplete.

### Create the notebook (blocking)

After confirmation, the skill runs `CREATE OR REPLACE NOTEBOOK … FROM '@<stage>/<project>/'` with the main file and query warehouse, adds a live version, verifies with `SHOW NOTEBOOKS`, and returns a Snowsight deeplink.

### Optional validation

Only if you explicitly ask:

1. Write `environment.yml` and `snowflake.yml` (Snowpark Connect and related packages; optional extras).
2. Deploy with `snow notebook deploy --replace` so environment packages apply. SQL `CREATE NOTEBOOK` alone does not install those packages.
3. Run headless with `EXECUTE NOTEBOOK` and report pass or fail.

Compatibility failures in converted code are routed back to the migration path, not fixed inside deploy.

## What you get

- Stage content at `@<database>.<schema>.<stage>/<project>/…`
- Notebook object `<database>.<schema>.<notebook_name>`
- Snowsight deeplink
- Optional validation files: `environment.yml`, `snowflake.yml`

## Limitations

- Validation expects a Python 3.10-compatible Snowpark Connect runtime.
- This skill does not repair conversion gaps. Resolve those with [Spark to Snowpark Connect](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect) or [Spark to Snowpark API](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api) first.

## Related

- [Deployment patterns](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns)
- [Deploy as a Code Bundle](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/code-bundle)
- [Migrate to dbt](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/dbt)
