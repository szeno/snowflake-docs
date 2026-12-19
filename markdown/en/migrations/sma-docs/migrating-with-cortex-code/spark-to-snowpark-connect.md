description:
:   Detailed end-to-end Snowpark Connect path: assessment, conversion, validation, and deployment handoff, with Python versus Scala and Java notes.

# Spark to Snowpark Connect with the Snowflake CoCo migration skill

This page is the end-to-end walkthrough for the **Snowpark Connect** path (the bundled `snowpark-connect` sub-skill inside **spark-migration**). It is the default path for most Spark migrations with Snowflake CoCo. The skill preserves the Spark API surface so transformation logic can run on Snowflake with connection-layer and compatibility changes.

For orchestrator-level routing, see [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration). To open CoCo, see [Getting started](/migrations/sma-docs/migrating-with-cortex-code/getting-started). For a worked sample, see [Migrating to Snowpark Connect walkthrough](/migrations/sma-docs/use-cases/migrating-to-snowpark-connect-walkthrough).

Some folder names still include `SCOS` (for example, `Conversion-SCOS-*`). Those are tooling literals. In prose, this page uses **Snowpark Connect**.

## Language support at a glance

| Capability | Python (PySpark) | Scala | Java |
| --- | --- | --- | --- |
| Standalone assessment (stop after readiness report) | Yes | No (readiness report runs inside migration) | No (same as Scala) |
| Full conversion | Yes | Yes | Yes |
| Validation | Yes | Yes | Yes |
| Notebooks (`.ipynb`, Databricks exports, `.dbc`) | Yes | Yes (Scala-dominant) | No |
| Issue code prefix | `SPRKCNTPY*` | `SPRKCNTSCL*` | `SPRKCNTSCL*` (shared JVM family) |
| Optional AI data enrichment after assessment | Yes | No | No |
| Progress dashboard (Desktop / CLI) | Yes | Yes | Yes |

Expand

Show lessSee more

If language is ambiguous, the skill asks whether the workload is Python, Scala, or Java.

## When this path runs

Unqualified prompts such as “convert spark”, “migrate pyspark”, or “migrate to snowpark” route here. Use another path only when you explicitly ask for the [Snowpark API](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api).

### Example prompts

```
/spark-migration migrate this directory to snowpark-connect: "path/to/your/pyspark_project"
```

```
Assess my spark workload at /path/to/source for Snowflake readiness. Focus on the assessment only.
```

```
Show me how compatible this file is with snowpark connect: path/to/your/pyspark_file.py
```

## Prerequisites

| Requirement | Python | Scala | Java |
| --- | --- | --- | --- |
| `uv` package manager | Yes (skill can offer install) | Yes | Yes |
| Git (non-sandbox) | Yes | Yes | Yes |
| Snowflake connection name | Yes for validation; also used by dashboard chat | Yes | Yes |
| Extra toolchain for deterministic rewrites (conversion stops if missing) | Bundled | JVM + sbt, scalafix-cli, or Coursier | JDK 11 or 17 + Maven (or wrapper) |
| Compile / syntax check tool | Built-in `py_compile` | `scalac` (often parse-only unless full classpath is available) | `javac` when available; tokenizer fallback otherwise |

Expand

Show lessSee more

Snowsight sandbox runs skip Git checks, the progress UI, resume, validation offers, and the HTML readiness report. See [Using the migration agent in Snowsight](/migrations/sma-docs/migrating-with-cortex-code/using-the-migration-agent-in-snowsight).

## Assessment

Assessment measures readiness without committing you to a full rewrite. On Snowpark Connect, **stop after assessment defaults to yes** in the orchestrator, so many runs pause here until you continue.

### Standalone assessment (Python)

1. Provide a source path and project name (project name can default from the path). Output defaults to `<source>_scos`.
2. Confirm settings. If there are more than about 100 Python files, confirm scale.
3. The skill creates a timestamped workspace, copies source (originals unchanged), launches the progress dashboard when available, runs automated pre-processing and SQL rewrite, analyzes compatibility, reviews uncertain findings, and renders the readiness report.
4. It prints a short narrative (typically 3–5 bullets): category counts, top issues, size metrics, and next steps. It does **not** quote a numeric readiness percentage.
5. It offers to continue into conversion from the existing workspace, or to stop and resume later by re-invoking on the same source.

### Assessment inside migration (Scala and Java)

There is no separate assess-only skill for Scala or Java. Migration still produces the readiness report **before code fixes**, then continues unless you stop. Treat that report as the assessment checkpoint for those languages.

### Readiness report artifacts (all languages)

```
{output_root}/Conversion-SCOS-{timestamp}/
  Reports/
    MigrationReadinessReport_{timestamp}.html
    AssessmentIR.json
  migration_state.json
  analysis.json
```

Open the HTML file in a browser. It is produced **after analysis and before code fixes**, so you can scope effort without committing to a rewrite. The companion `AssessmentIR.json` is the machine-readable form of the same assessment.

#### What you see in the HTML report

The report is a four-tab view. Exact charts and row counts vary by workload size; the structure is consistent.

**Overview**

- Header with project name, generation timestamp, and analysis mode.
- Size metrics: files scanned, lines of code, file dependencies, library imports.
- A short narrative summary: workload style (for example Lightweight Orchestration), overall effort path, and how many files fall into each compatibility category.
- File categories (not a single readiness percentage):
  - **Ready:** highly compatible; mostly mechanical session and import updates.
  - **Light Refactor:** limited pattern fixes; still largely automated.
  - **Active Refactor:** high-impact patterns that need redesign or careful AI-assisted work (for example RDD or streaming).
- Source/target distribution charts for detected data readers and writers.
- Code library dependency summary (third-party vs built-in vs internal), with a callout when third-party packages need a Snowflake availability review.
- A staged **Approach** outline (foundation and quick wins → core transformation → complex refactoring → validation and cutover).

**Additional discovery**

- Tables of data sources and targets: connection type, format (Parquet, CSV, Delta, Kafka, and similar), sample location, and read/write counts.
- **Complex patterns** with impact (High / Medium), occurrence counts, and files affected (examples seen across assessments: RDD Operations, Streaming, Delta Lake, Custom UDFs, Broadcast / Accumulator, MapType / Complex JSON, Hive / Catalog, JDBC).
- Advisories that interpret those patterns (what usually needs redesign vs a like-for-like API swap).
- High-risk format detection notes, including limits of static detection when wrappers hide `.format("…")` strings.
- A common-refactors checklist auto-populated from detected patterns.
- Workload classification and **conversion strategy** language such as Standard Conversion, AI-Assisted Refactoring, or Specialized Architecture, plus a rough code-churn forecast when present.

**Detailed compatibility**

- Per-file compatibility breakdown and Spark API / third-party library summaries.
- File detail panels with tabs such as **Readiness**, **Pre-processing**, and **Additional information**.
- Issue rows with location (line or notebook cell), language, analyzer confidence, root cause, explanation, and suggested fix or planned resolution.
- An **Auto-resolved by tool** panel for mechanical fixes already applied in pre-processing (those items are intentionally kept out of the main issue table).
- Issue summary tiles such as conversion issues, parsing issues, and warnings.

**Migration plan**

- Where assessment sits in the end-to-end skill flow (assessment → code conversion → test and fixes → deployment), with “You are here” on assessment.
- **File dependencies:** import graph and conversion prerequisites (highly depended-on modules to convert first).
- **Data dependencies:** writer→reader lineage graphs when static analysis can resolve them; unresolved dynamic imports are called out when present.
- Component analysis to help sequence waves of work.

Treat the report as a scoping and planning artifact. After you continue into conversion, use the later `Reports/Issues.csv` inventories and validation feedback for remaining work, not this HTML alone.

### Optional AI data enrichment (Python only)

If static analysis leaves unresolved read/write edges or dynamic imports, the skill may ask whether to run AI data enrichment. That pass can take several minutes, needs no Snowflake connection, and improves the dependency graph. If you skip it, the report ships with a static-only graph, clearly labeled.

For a shorter assessment-only session guide, see [Using Snowflake CoCo for assessment](/migrations/sma-docs/use-cases/spark-migration-assessment-walkthrough).

## Conversion

When you continue past assessment (or start with stop-after-assessment set to no), conversion rewrites the workspace copy for Snowpark Connect.

### Setup

1. Collect or confirm source, output, email, company, and project name. Output often defaults to `<source>_scos`.
2. Create `{output}/Conversion-SCOS-{timestamp}/` with `Output/`, `Reports/`, and `Logs/`.
3. Copy source into `Output/`. Tag or snapshot the pristine source so the readiness report can describe your original code.
4. Build a file manifest of convertible units.

| Manifest includes | Python | Scala | Java |
| --- | --- | --- | --- |
| Source files | `.py` | `.scala` | `.java` |
| Notebooks / `.dbc` unpack | Yes | Yes | No |
| Build files (`build.sbt`, `pom.xml`, Gradle) | No | Yes | Yes |

Expand

Show lessSee more

5. Write `migration_state.json` (resume source of truth) and launch the progress dashboard on Desktop/CLI.

### Automated pre-processing

A deterministic first pass applies mechanical rewrites so later AI fixes focus on judgment calls.

|  | Python | Scala | Java |
| --- | --- | --- | --- |
| Session init rewrite | Toward `snowpark_connect.init_spark_session()` | Toward `SnowparkConnectSession` builders | Same pattern for Java |
| Config handling | Preserve meaningful configs; annotate no-ops | Preserve via markers where needed | Same |

Expand

Show lessSee more

Examples of mechanical work: `dbutils` adaptations, common RDD-to-DataFrame patterns, map subscript rewrites, Glue helpers, and no-op Spark config annotations.

### Standalone SQL rewrite

Standalone `.sql` files are rewritten in place with an audit block. Mechanical SQL gaps are fixed where possible; judgment-heavy gaps get TODO annotations. Embedded `spark.sql("…")` strings are handled in language-specific rewrite steps as well.

|  | Python | Scala | Java |
| --- | --- | --- | --- |
| Standalone `.sql` rewrite | Required (passes with zero files if none) | Required | Conditional (`not_applicable` when no `.sql` files) |

Expand

Show lessSee more

### Compatibility analysis

The analyzer scans the workspace with a curated offline knowledge base (no Cortex LLM call for the scan itself). Findings are decidable, safe, deferred, or unknown.

- **Python:** may run an extra blind-spot scan for patterns such as UDFs, streaming, and RDD gateways.
- **Scala / Java:** use language AST facts when the toolchain is available; otherwise fall back to more limited detection.
- Output: `analysis.json` with issue codes, risk, and status class.
- Issue prefixes: `SPRKCNTPY*` (Python) or `SPRKCNTSCL*` (Scala and Java).

### Review of deferred findings

Each deferred finding is either **confirmed** (and queued for a fix) or **dismissed** with a reason. Dismissed items are left unchanged. No finding is dropped silently.

### Readiness report gate during conversion

Before code fixes, the HTML readiness report must exist and be valid (no unsubstituted template placeholders). Retries are limited; the skill does not advance to fixes with a broken report.

### Code fixes

The skill fixes confirmed issues in parallel batches. For each issue, it:

- Applies a known fix pattern, or leaves a structured TODO / performance tip.
- Does not delete or weaken your tests.
- Adds inline markers such as `# SCOS: [CODE-Fixed] …` or `# SCOS: TODO - [CODE-Error] …` (Scala/Java use `//`).

Risk guidance: higher-risk findings must be fixed or TODO’d; low-risk items may be fixed only when trivial. No-op Spark settings are often left unmarked on purpose.

### Quality gates

After fixes, the skill checks that every file was processed, that converted code compiles, and which files are only partially migrated.

| Gate | Python | Scala | Java |
| --- | --- | --- | --- |
| Coverage (every manifest file present) | Yes | Yes (with deterministic fallbacks) | Yes |
| Compile / syntax | `py_compile`; failing files can be reverted | Often `scalac` parse-only unless full classpath is provided | `javac` or tokenizer fallback |
| Evidence / partial migration | Marks partial files (for example `SPRKCNTPY0099`) | Equivalent `SPRKCNTSCL0099` | Same JVM family |

Expand

Show lessSee more

Some cases are unconvergeable without your input (for example stage names for cloud I/O). Those stay as honest TODOs rather than invented paths.

### Snowflake wiring

A final deterministic pass runs on every manifest file:

- Replace session construction with Snowpark Connect session helpers.
- Comment out or remove unsupported imports (for example certain Databricks/Delta imports on Python; catalyst/Hadoop/Hive-style imports on JVM where applicable).
- Transform Scala/Java build files to declare the Snowpark Connect client and compatible Scala/Spark (or Java) versions.
- Prepend a migration header summarizing changes and known limitations.

### Reports and success check

The skill writes:

- `Reports/Issues.csv`
- `Reports/InputFilesInventory.csv`
- `Reports/ArtifactDependencyInventory.csv`
- Optional `Feedback/migrate_gaps.md` (human-action items; safe to share with Snowflake)

A final state check confirms required conversion steps recorded evidence (or an explicit skip reason). Do not treat the run as successful if that check fails.

### Resume

Re-invoking on the same source can detect a completed assessment (Python) or incomplete `migration_state.json` and continue instead of restarting. Progress dashboard URLs stay stable across resumes when the UI is enabled.

## Progress dashboard (Desktop / CLI)

On CoCo Desktop and the CoCo CLI, Snowpark Connect assessment and conversion can launch a local **progress dashboard** so you can watch file-level status without reading log spam. Snowsight sandbox runs do not use this UI.

### Mid-run intents

You can ask about the dashboard at any time during or after a Connect run. The skill does **not** restart migration for these phrases:

| Goal | Example phrases |
| --- | --- |
| Open or check status | “show me progress”, “open dashboard”, “migration status”, “how’s the migration going”, “how many files done” |
| Opt out | “stop the dashboard”, “disable the progress UI”, “no dashboard” |
| Opt back in | “enable the progress UI”, “turn the dashboard back on” |

Expand

Show lessSee more

If no conversion folder is in scope, the skill looks for a recent run (and asks which one when several exist). If nothing is found, it says so and can offer to start a migration. You can also set progress UI preferences in the project settings review before a run starts.

## Validation

After conversion, the skill can ask whether to validate by running the workload end to end with synthetic data.

### What happens

1. Survey and weight entrypoints (or use a fully specified entrypoint list from the orchestrator).
2. Optionally ask whether to validate all entrypoints or a subset.
3. Pack work into batches and run:
   - **Source side:** original Spark (local Spark + Delta, or Databricks Connect for some Python cases).
   - **Snowflake side:** real Snowpark Connect session.
4. Compare end-state results, merge reports, and ask before cleaning golden schemas or worktrees.
5. Surface verdicts such as passed, passed without baseline, or hard stuck.

|  | Python | Scala | Java |
| --- | --- | --- | --- |
| Optional Databricks credentials for source runs | Yes | No | No |
| Notebooks as validation entrypoints | Limited (batch constraints) | Scala notebooks can be flattened | Not supported |
| Feedback file after validation | `Feedback/validate_feedback.md` when completed | Not the same Python feedback file | Not the same Python feedback file |

Expand

Show lessSee more

Treat validation as a smoke or parity check. Afterward, run converted code against real data yourself.

### Artifacts

Validation results typically land under the conversion folder in `Validation/` (for example `results/REPORT.md` and `run_index.json`).

## Deployment

Deployment is not automatic. When the project is ready to publish:

- Optionally run notebook migration so Databricks-format notebooks become Snowflake Workspace `.ipynb` files (more common for Python/Scala notebook workloads). See [Notes on notebook migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration#label-coco-e2e-notebook-migration).
- Then use a deploy intent:

| Target | Page |
| --- | --- |
| Notebook | [Deploy as a Notebook](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/notebook) |
| Code Bundle | [Deploy as a Code Bundle](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/code-bundle) |
| dbt | [Migrate to dbt](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/dbt) |

Expand

Show lessSee more

## Output layout

```
{output_root}/Conversion-SCOS-{timestamp}/
  Output/                      Converted files (and build files for Scala/Java)
  Reports/
    Issues.csv
    InputFilesInventory.csv
    ArtifactDependencyInventory.csv
    MigrationReadinessReport_{timestamp}.html
    AssessmentIR.json
  Logs/
  Feedback/migrate_gaps.md
  Feedback/validate_feedback.md   (if validation completed)
  Validation/                     (if validation ran)
  migration_state.json
  analysis.json
```

## Limitations

- RDD and SparkContext heavy code often needs manual follow-up (especially on Scala).
- Streaming, GraphX, and some ML/MLlib surfaces are unsupported or only partially converted.
- Cloud and DBFS paths usually need stage or table repointing.
- Scala compile evidence may be syntax-only unless you provide a full classpath.
- Snowsight mode is single-file conversion without the HTML readiness report or validation offer.

## Related

- [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration)
- [Spark to Snowpark API](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api)
- [Notes on notebook migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration#label-coco-e2e-notebook-migration)
- [Deployment patterns](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns)
- [Migrating to Snowpark Connect walkthrough](/migrations/sma-docs/use-cases/migrating-to-snowpark-connect-walkthrough)
