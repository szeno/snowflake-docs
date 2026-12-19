description:
:   Convert spark-migration Snowpark output into a dbt project, validate parity, and deploy to Snowflake.

# Migrate to dbt

Use this pattern when you explicitly want a **dbt** project generated from converted Snowpark / Snowpark Connect Python output. The skill assesses fit, scaffolds models, runs parity checks, then hands off deploy to Snowflake dbt tooling.

For the other publish targets, see [Deployment patterns](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns).

## When to use it

Example prompts:

- “migrate to dbt”
- “convert to dbt models”
- “spark to dbt” / “snowpark to dbt”

Do not use this path when your target is a Notebook or Code Bundle.

## Prerequisites

- Converted Snowpark / Snowpark Connect Python project directory
- Target database, schema, warehouse, and Snow CLI connection
- `uv` (the skill uses `uvx --from dbt-snowflake dbt`; first run may download dbt)
- Python 3.11 runtime for any Python models that use the Snowpark Connect wrapper
- For local dbt in non-interactive environments: key-pair auth in `profiles.yml` (`externalbrowser` can hang)
- Deploying role grants: `CREATE DBT PROJECT` and `CREATE TABLE` on the schema, plus `USAGE` on database, schema, and warehouse
- Original pipeline runnable once if you need reference snapshot tables for parity

## What the skill does

### Assess fit

1. **Fix gate (blocking).** Stops if actionable TODO/WARN markers, placeholders, or a non-empty `Issues.csv` still need work.
2. **Ensure namespace** exists.
3. **Scan and fit check** (no Snowflake connection required). Verdict is PASS, PARTIAL, or FAIL. FAIL stops. PARTIAL asks you to confirm. You review node types (reader / transformer / writer), SQL vs Python candidates, and divergence risks, then approve the mapping.
4. **Capture reference snapshots (blocking).** Creates reference tables from a final run of the original pipeline (per-transformer or combined-pipeline mode).

### Convert

1. **Scaffold the dbt project** locally: `dbt_project.yml`, `profiles.yml` placeholders, `packages.yml` (for example audit-helper and expectations), sources YAML, and model stubs. Optional combined-pipeline mode creates one pipeline model.
2. **Generate models** with your approval per model:
   - Combined pipeline (often best for output parity)
   - Per-transformer SQL, Python (Snowpark Connect wrapper), or Python-Snowpark rewrite
3. **Generate parity tests** (`tests/parity_*.sql`) and divergence analysis scaffolds.

### Validate

1. `dbt deps` and compile (must pass).
2. `dbt build` with parity tests. Differences must match an accepted delta or they are treated as failures.
3. End-to-end parity SQL check (missing-in-dbt and extra-in-dbt counts must be zero).

### Accepted deltas

Documented acceptable differences can include mid-point rounding (`F.round`), some `from_json` null behavior, timestamp LTZ vs NTZ casting, `F.size == -1` rewritten to null-aware array size checks, and certain UDF precision differences. Anything else is a parity failure.

### Deploy handoff

1. **Grants (blocking).** Shows exact `GRANT` statements and waits for explicit approval (you may run them yourself).
2. Hands off to the separately installed Snowflake dbt deploy skill (`snow dbt deploy …`) and verifies the project list.

## What you get

- Local dbt project (often under a sibling `*_dbt` directory)
- Scan report JSON
- Models, sources/models YAML, parity tests, divergence scaffolds
- Reference snapshot tables used for parity
- After deploy: a `DBT PROJECT` object in Snowflake

## Limitations

- SQL translation covers a defined operation set; Spark-only filter shapes may need manual placement.
- Per-transformer mode is reliable only when types survive each Snowflake boundary.
- Filters on secondary DataFrames or inside control-flow blocks may need hand placement.

## Related

- [Deployment patterns](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns)
- [Deploy as a Notebook](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/notebook)
- [Deploy as a Code Bundle](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/code-bundle)
