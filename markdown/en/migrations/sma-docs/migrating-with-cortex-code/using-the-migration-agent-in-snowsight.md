description:
:   Run the spark-migration skill in the Snowflake CoCo panel in Snowsight for single-file Snowpark Connect conversion.

# Using the migration agent in Snowsight

The spark-migration agent can accelerate migrations from a Spark source into Snowflake. For small workloads, you can run the skill in the CoCo panel in Snowsight by following this short set of instructions.

For the full end-to-end flow in CoCo Desktop or the CoCo CLI, see [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration). For how to open CoCo and invoke the skill more generally, see [Getting started](/migrations/sma-docs/migrating-with-cortex-code/getting-started).

Some folder names and paths in the output still include the string `SCOS` (for example, `<file>_scos` and `Conversion-SCOS-*`). Those are literal outputs from the migration tooling. In prose, this page uses **Snowpark Connect**.

## How to invoke it

1. Put a `.py` script or `.ipynb` notebook in your workspace.
2. In the CoCo panel, type `/spark-migration` (or pick it from the `/` menu) and name the file. Either a workspace path or a `snow://` URI works. For example:

```
/spark-migration migrate source_test/test_file.ipynb to snowpark connect
```

That’s all you need to provide. These recommendations apply when you run the skill in Snowsight:

- **One file per run.** If you point it at a folder, it lists the convertible files and asks you to pick one. For a whole project, use the CoCo CLI or CoCo Desktop.
- **Snowpark Connect only.** This Snowsight flow migrates to [Snowpark Connect](/developer-guide/snowpark-connect/snowpark-connect-getting-started). Other migration paths aren’t available here.

## What happens while it runs

The skill prints that it is in Snowsight conversion-only mode, then works through the conversion on its own. With the per-step updates, a run can take a few minutes. While it runs, the skill typically:

- Copies the file into a new `<file>_scos/Conversion-SCOS-<timestamp>/` folder next to the source. The original file is never modified.
- Applies automatic rewrites that prepare the code for Snowpark Connect (for example, session initialization, no-op Spark context calls, caching before temp views, and flags for file I/O).
- Analyzes the file for possible incompatibilities and reports candidate issues.
- Reviews those findings and dismisses false positives where it can.
- Applies fixes for confirmed issues, or leaves `#: TODO` comments when a fix isn’t clear.
- Checks that the file still compiles and that required content wasn’t dropped.
- Adds the Snowpark Connect import and a migration header that summarizes the changes.
- Writes CSV reports and working state files, and confirms that the required conversion steps completed.

Some parts of the full spark-migration skill are skipped on purpose in Snowsight, including the readiness report (HTML), git checkpoints, the progress dashboard, sub-agents, validation, and notebook-conversion offers. A skipped step is recorded with a reason, so the run still finishes cleanly.

## What you get when it’s done

You get a directory of output files in your workspace:

```
<file>_scos/Conversion-SCOS-<timestamp>/
  Output/<file>            ← converted code (open and review this)
  Reports/Issues.csv       ← each change and TODO, with SPRKCNTPY* codes and cell:line locations
  Reports/InputFilesInventory.csv
  Reports/ArtifactDependencyInventory.csv
  Feedback/migrate_gaps.md
  analysis.json, migration_state.json   ← working files (state, findings)
```

The converted file starts with a header that lists the changes, and each edit has an inline `#: [CODE-Status]` comment.

## What to check yourself

Before you treat the output as final:

- Search for `# TODO:` comments, including ones with `-IO`. The header’s “Known Limitations: None” line can be wrong.
- Look for dependencies the skill didn’t convert. Other scripts or notebooks the file calls (for example via `subprocess` or `%run`) need their own runs.
- Expect harmless leftovers. Settings that do nothing on Snowflake, such as `spark.sql.shuffle.partitions`, are left in on purpose.
- Run the converted file yourself. The skill checks that the file compiles and is structurally complete, but it hasn’t been executed against Snowflake.
- To replace the original, copy the reviewed file out of `Output/` over the source.
