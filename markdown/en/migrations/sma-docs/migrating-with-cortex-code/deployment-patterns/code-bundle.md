description:
:   Deploy spark-migration output or a raw Spark project as a Snowflake Code Bundle job.

# Deploy as a Code Bundle

Use this pattern when you want to run converted (or raw Spark) code as a Code Bundle job in Snowflake. The skill auto-detects the project type and chooses a route.

For the other publish targets, see [Deployment patterns](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns).

## When to use it

Example prompts:

- “deploy code bundle”
- “run as code bundle”
- “create code bundle from migration output”
- “deploy spark job” / “run spark on snowflake”

Two routes:

| Route | Input | Result |
| --- | --- | --- |
| Migrated project | Snowpark / Snowpark Connect Python project | Durable `CODE BUNDLE` with a generated launcher when needed |
| Raw Spark project | PySpark `.py` or Scala/Java `.jar` | Spark-type inline specification and submission SQL (no notebook) |

Expand

Show lessSee more

## Prerequisites

- Code Bundles enabled on the account. Preflight with `SHOW CODE BUNDLES;`. An unknown-syntax error usually means the feature is not enabled. For enablement and `code_bundle.yml` details, see [Code Bundles](/developer-guide/code-bundles/code-bundles).
- Snowflake connection. Compute for these flows is a warehouse.
- Raw Spark route may require additional account runtime enablement for Spark-on-Snowflake jobs. Some failures are account-side and not customer-settable; contact Snowflake support if the job fails with a runtime error at submit even though the enablement checks pass.

## What the skill does

### Detect the route

Signals such as `snowpark_connect` imports or `migration_state.json` select the migrated route. Raw PySpark or JVM JAR layouts select the raw Spark route. Low confidence prompts you to choose.

### Migrated project route

1. **Remind to fix (blocking).** Scans for Snowpark Connect TODO / WARN markers, rows in `Issues.csv`, and unresolved `<DATABASE>` / `<SCHEMA>` / `<WAREHOUSE>` placeholders, then asks whether to deploy anyway or fix first. See [Remind to fix](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/notebook#label-coco-deploy-notebook-remind).
2. **Verify namespace.**
3. **Compose entrypoint when needed.** Detect argparse/config/session needs, ask only for what cannot be inferred, and show a thin `run_bundle.py` launcher for approval before overwrite.
4. **Write `code_bundle.yml`.** Warehouse compute and a required runtime version (commonly 3.10). Optional curated requirements drop `pyspark` and add `snowpark-connect` when appropriate.
5. **Dependency preflight.** Packages missing from the Anaconda channel fail at runtime. Remediation paths include a PyPI artifact repository grant, or vendoring pure-Python packages. Native (compiled) packages cannot be vendored.
6. **Upload (blocking).** Includes `code_bundle.yml` and project files.
7. **Create the bundle (blocking).** `CREATE OR REPLACE CODE BUNDLE … FROM '@…/'`, then `DESCRIBE CODE BUNDLE`.
8. **Optional validation.** `EXECUTE CODE BUNDLE` with the entrypoint. The session needs a current database, schema, and warehouse.

### Raw Spark route

1. Best-effort scan for hardcoded cloud or local paths.
2. Verify namespace.
3. Determine entry (main `.py` relative path, or JAR plus main class).
4. Build a `type: spark` specification (Python packages/files/conf, or JVM jars and language version).
5. Upload (blocking).
6. Print ready-to-run `EXECUTE CODE BUNDLE FROM '@…' … WITH SPECIFICATION $$…$$`. A plain deploy can stop here.
7. Optional submit plus parity check against a baseline you provide. A successful run with mismatched output is reported as a parity failure.

### External triggering (optional)

On request, the skill can describe REST patterns for asynchronous execute/poll/cancel, and Snowflake Task scheduling around `EXECUTE CODE BUNDLE`. Execute and trigger calls use billable compute and run only when you ask.

## What you get

**Migrated route**

- Stage `@<database>.<schema>.<stage>/<project>/` with `code_bundle.yml`, entrypoint, and optional requirements/vendor tree
- `CODE BUNDLE` object `<database>.<schema>.<bundle>`

**Raw Spark route**

- Staged app and dependencies
- Submission SQL / specification
- Optional execution identifier when you submit

## Limitations

- Feature enablement and account build lag can block PyPI repository or Spark runtime paths.
- Native dependencies cannot be vendored.
- This skill does not repair conversion gaps in migrated projects.

## Related

- [Deployment patterns](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns)
- [Deploy as a Notebook](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/notebook)
- [Migrate to dbt](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/dbt)
