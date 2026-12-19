# SnowConvert AI CLI Command Reference

CLI tool for accelerated database migration to Snowflake.

---

## Global options

| Option | Description |
| --- | --- |
| `-h, --help` | Show help message |
| `-v, --version` | Display version information |
| `--log-debug` | Global flag to enable debug-level logging for any command. Can also be set via SCAI\_LOG\_LEVEL env var (accepts: verbose, debug, information, warning, error, fatal). |
| `--json` | Emit a JSON envelope to stdout (success, warnings, errors, and command-specific result) for automation, CI/CD, and agent-driven workflows that need structured machine context. Recognized anywhere on the command line. |

Expand

Show lessSee more

### JSON output

When –json is present, the CLI writes a single JSON document to stdout at the end of the command (envelope with success, warnings, errors, and an optional result object). Human-oriented tables and markup are suppressed for commands that implement JSON mode.

**Commands with structured result:**

- `scai code extract`
- `scai code convert`
- `scai code deploy`
- `scai code add`
- `scai code resync`
- `scai code find`
- `scai code sync`
- `scai code sync --continue`
- `scai query`
- `scai connection list`
- `scai connection test`
- `scai project info`
- `scai project status`
- `scai settings list`
- `scai settings get`
- `scai settings set`
- `scai settings unset`
- `scai data migrate create-workflow`
- `scai data migrate status`
- `scai data migrate list`
- `scai data migrate generate-config`
- `scai data migrate pause`
- `scai data migrate resume`
- `scai data migrate cancel`
- `scai data validate create-workflow`
- `scai data validate status`
- `scai data validate list`
- `scai data validate generate-config`
- `scai data validate pause`
- `scai data validate resume`
- `scai data validate cancel`
- `scai data validate revalidate`
- `scai data orchestrator setup`
- `scai data orchestrator update`
- `scai data orchestrator start`
- `scai data orchestrator stop`
- `scai data orchestrator status`
- `scai data worker setup`
- `scai data worker update`
- `scai data worker start`
- `scai data worker stop`
- `scai data worker status`
- `scai data worker generate-config`
- `scai versions`
- `scai versions remove`
- scai code find always sets the envelope result payload (items, total, truncated); when –json is not used, the no-op envelope writer discards it and the table is shown instead.
- Every command in commandsWithStructuredResult attaches a command-specific result when –json is active. Keep this list aligned with GlobalHelpJsonOverview.StructuredEnvelopeResultCommands in the CLI source.

## Quick start

Basic workflow to get started:

1. Create a project (use -c to set default Snowflake connection)

Copy code

```
scai init -n <name> -l <language> -c <connection>
```

2. Add source code (extract from source DB: SqlServer, Redshift, Teradata, Oracle, Postgresql, BigQuery, AzureSynapse)

Copy code

```
scai code extract
```

3. Add source code (other languages)

Copy code

```
scai code add -i <path>
```

4. Convert to Snowflake SQL

Copy code

```
scai code convert
```

5. Deploy to Snowflake

Copy code

```
scai code deploy --all
```

> Using -c `<connection>` saves the Snowflake connection in the project, avoiding the need to specify it for each command.

> For commands that only need Snowflake account/user metadata (for example code extract and code convert), the CLI reads your local Snowflake CLI config (TOML) first without opening a live session. If account and user cannot be read from that config while you are online, it falls back to testing the Snowflake connection. Missing or blank account or user in TOML also triggers a live connection test when online.

> Global –json prints one JSON envelope to stdout (success, warnings, errors, and an optional command-specific result) for automation, CI/CD, and agents. It can appear anywhere on the command line. See jsonOutput.commandsWithStructuredResult for the complete list of commands that attach a structured result payload.

> Run `scai <command> -h` for detailed help on any command.

---

## Commands

| Command | Description |
| --- | --- |
| `scai init` | Create a new migration project |
| `scai project` | View and manage project configuration |
| `scai connection` | Manage source database connections (SqlServer, Redshift, Teradata, Oracle, Postgresql, BigQuery, AzureSynapse) |
| `scai code` | Code operations: extract, convert, add, deploy, find, where |
| `scai data` | Data operations: migrate, validate, worker, orchestrator, doctor, migrate-schema |
| `scai assessment` | Generate migration planning insights from source code and SnowConvert reports |
| `scai license` | Install offline license for air-gapped environments |
| `scai terms` | View and accept terms and conditions |
| `scai settings` | View and manage user-level CLI settings |
| `scai versions` | List and remove locally installed CLI version directories (user-local installs) |
| `scai object-selector` | Create selector files for filtering objects |
| `scai query` | Execute SQL queries on source database systems |
| `scai test` | Generate test cases for migrated stored procedures |
| `scai logs` | Show log directory and recent log files |
| `scai update` | Force an immediate self-update on the current channel |

Expand

Show lessSee more

### scai init

Create a new migration project in the specified directory (or current directory if PATH is omitted).

Copy code

```
scai init [PATH] -l <LANGUAGE> [-n <NAME>] [-i <INPUT_PATH>] [--code-already-split] [-c <CONNECTION>]
```

**Prerequisites:**

- Target directory must not contain an existing project
- Valid source language must be specified

**Behavior:**

- Creates the project directory structure and configuration files
- When –input-code-path is provided: SqlServer, Redshift, and Teradata run the arrange and parse-and-assess pipeline, promote processed files to source/, and generate a code unit registry; other languages copy source directly to source/
- When –code-already-split is used with –input-code-path (SqlServer, Redshift, and Teradata), skips the arrange/split phase, promotes raw source directly to source/, runs assessment only for code unit registry generation, and marks the project as project type: Full (new folder structure)
- Redshift and Teradata SQL source files (.sql, .ddl, .dml) require paired SC tags (e.g. `-- <sc-table> table_name </sc-table>`) for the arrange step. Script files (.bteq, .btq, .fl, .fload, .ml, .mld, .mload, .tp, .tpump, .tpt) are exempt from SC-tag requirements. If validation (ADD0010) or arrange (ADD0011) fails, the project is still created but source code is not added. Recovery: fix source files and run `scai code add -i <path>`, or use `--code-already-split` if the code is already split

**Supported languages:**

- full migration: SqlServer, Redshift, Teradata, Postgresql, Oracle, BigQuery, AzureSynapse
- codeConversionOnly: Databricks, Greenplum, Sybase, Netezza, Spark, Vertica, Hive, Db2

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `[PATH]` | Optional directory to create the project in. If omitted, uses the current directory. | No |  |
| `-n, --name <NAME>` | Project name. If omitted, defaults to the target folder name. | No |  |
| `-l, --source-language <LANGUAGE>` | Source language for the project | Yes |  |
| `-i, --input-code-path <PATH>` | Path to source code files to add during initialization. SqlServer, Redshift, and Teradata: processed through the arrange and assess pipeline (same as ‘code add’); other languages: copied directly to source/. | No |  |
| `--code-already-split` | Skip the arrange/split phase when source code is already split (SqlServer, Redshift, and Teradata). Proceeds directly to code unit registry generation and marks the project as project type: Full (new folder structure). Requires –input-code-path. | No | False |
| `-c, --connection <NAME>` | Snowflake connection name to save as project default. Precedence: -c option > project connection > default TOML connection. | No |  |

Expand

Show lessSee more

**Project folder structure:**

| Path | Description |
| --- | --- |
| `.scai/` | Project configuration |
| `.scai/config/` | project.yml (shared), project.local.yml (workspace-local defaults), and related config |
| `artifacts/` | Intermediate processing artifacts (source\_raw, source\_raw\_Processed) |
| `source/` | Processed source code (populated by –input-code-path or ‘code add’) |
| `snowflake/` | Converted code, reports, and logs |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Create a project in a new folder (recommended)
scai init my-project -l Teradata

# Create a project in the current directory
scai init -l Teradata

# Create project with source code
scai init my-project -l Oracle -i /path/to/code

# Create project with pre-split source code (skip arrange phase)
scai init my-project -l SqlServer -i /path/to/code --code-already-split

# Create project with a specific connection
scai init my-project -l Oracle -c my-snowflake-conn
```

---

### scai project

View and manage project configuration

#### scai project info

Display project details including name, source language, and status.

Copy code

```
scai project info
```

**Prerequisites:**

- Must be run from within a migration project directory

**Behavior:**

- With global –json, prints only the JSON envelope; the result object includes project id, name, source language, project type (raw and display strings), explanations, created metadata, optional description and cloud project id, schema version, connectionDefaults (Snowflake and source defaults split into shared project.yml vs workspace-local project.local.yml), and a localYamlNote string.

**Output:** Project details displayed

- Project Name: Name of the migration project
- Project ID: Unique identifier (MIGRATION\_PROJECT\_ prefix)
- Source Language: Source database dialect (e.g., Teradata, Oracle)
- Snowflake Connection: Default connection name (if configured)
- Source Connection: Default source connection name (if configured)
- Project Root: Absolute path to project directory

**Examples:**

Copy code

```
# Show current project details
scai project info

# Machine-readable project details
scai project info --json
```

---

#### scai project status

Show project.yml context and Code Unit Registry snapshot (read-only).

Copy code

```
scai project status [OPTIONS]
```

**Prerequisites:**

- Must be run from within a migration project directory

**Behavior:**

- Shows project context from project.yml: absolute project root, project id, project type, source dialect, created metadata, optional description and cloud project id, default Snowflake connection
- When environments are defined in project.yml, shows a table with Snowflake database, schema, and description per environment (non-secret)
- When the registry is initialized, reads code units from the Code Unit Registry; when not, prints project context with registry metrics zeroed and an uninitialized-registry warning
- Registry overview: one table with registered, converted, deployable; with –full, inventory adds object types from Target.ObjectType and source locations from Source database/schema
- Deployable counts converted code units that pass registry deploy checks (required registry fields and no issues whose codes are in a small explicit deploy-blocking set; registry severity/level fields are not used). Missing references count reflects assessment failures (migration completeness)
- SQL drift from FindSqlFileChanges: modified tracked SQL vs non-modified file-change types and untracked paths; console warns when the drift query fails
- Registry overview includes a dim one-line EWI/FDM/PRF/OOS instance total (category totals)
- Aggregates conversion issues (EWIs, FDMs, PRFs, OOS) from registry issue entries
- Objects ranked by issue load and most common issue codes appear on the console only with –full (row caps 10 / 12 where documented)
- Ranks code units by total conversion issue instances (sum of Count for issues with non-empty codes); top rows shown with –full
- With global –json, prints only the JSON envelope; the result object has full (boolean, same as –full) and status (aggregated ProjectStatusData: registry snapshot, project context, and metrics) instead of formatted tables.

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `--full` | Show extended tables (inventory, issue rankings, most common codes). Default omits these. | No |

Expand

Show lessSee more

**Output:** Teal header. Bold subsection titles directly above tables (no blank line between title and table). Default: project context, environments, registry overview, code unit registry summary. –full adds inventory (object types / source locations, first 12 each), issue rankings (10 rows), most common codes (10 rows), plus extra SQL drift prose when unsynced. Dim footer notes metrics are from the code unit registry.

**Examples:**

Copy code

```
# Show project status
scai project status

# Extended tables (inventory and issues)
scai project status --full

# Machine-readable status snapshot
scai project status --json

# Machine-readable extended status
scai project status --full --json
```

---

### scai project defaults

##### scai project defaults set

Set project-level defaults (Snowflake connection, source connection, warehouse, database, schema). Values are tested before save; saved connection profiles are not modified. Always writes to project.local.yml to prevent credentials from being committed to version control.

Copy code

```
scai project defaults set [[-c <NAME>]] [[-s <NAME>]] [[--warehouse <NAME>]] [[--database <NAME>]] [[--schema <NAME>]] [[--role <NAME>]] [[--affinity <AFFINITY>]]
```

**Prerequisites:**

- A migration project initialized with ‘scai init’
- Connections must exist in connections.toml or config.toml

**Behavior:**

- Only provided flags are persisted for the project
- Always writes to project.local.yml (gitignored), never to the shared project.yml, except `--affinity`, which writes `default_affinity` to the shared project.yml
- Snowflake fields: loads saved connection profiles, merges existing project Snowflake defaults to your current connection without modifying it, then tests it
- Source (-s): tests the source connection for the project’s source language and defines it as the project’s default source connection (if valid)

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-c, --connection <NAME>` | Snowflake connection profile name to store as project default. | No |
| `-s, --source-connection <NAME>` | Source connection profile name to store as project default. | No |
| `--warehouse <NAME>` | Project default Snowflake warehouse. | No |
| `--database <NAME>` | Project default Snowflake database. | No |
| `--schema <NAME>` | Project default Snowflake schema. | No |
| `--role <NAME>` | Project default Snowflake role. | No |
| `--affinity <AFFINITY>` | Default affinity applied to data workflows and Workers when no explicit `--affinity` is given. Supports `*` wildcards (for example `team-*`). See [Project default affinity](/migrations/aim-for-datawarehouses/manual-migration/data-migration-configuration-reference#project-default-affinity). | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Set project Snowflake connection
scai project defaults set -c my-snowflake

# Set project source connection
scai project defaults set -s my-oracle

# Set warehouse default
scai project defaults set --warehouse COMPUTE_WH
```

---

##### scai project defaults unset

Clear project-level defaults for the current project. Always clears from project.local.yml.

Copy code

```
scai project defaults unset [[--connection]] [[--source-connection]] [[--warehouse]] [[--database]] [[--schema]] [[--role]] [[--affinity]]
```

**Behavior:**

- Only flags you pass clear the matching field; other fields are unchanged
- Always clears from project.local.yml (gitignored), never from the shared project.yml, except `--affinity`, which clears `default_affinity` from the shared project.yml

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `--connection` | Clear project default Snowflake connection name. | No |
| `--source-connection` | Clear project default source connection name. | No |
| `--warehouse` | Clear project default warehouse. | No |
| `--database` | Clear project default database. | No |
| `--schema` | Clear project default schema. | No |
| `--affinity` | Clear the stored default affinity. The project then uses the affinity derived from its name and ID. | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Clear project Snowflake connection
scai project defaults unset --connection

# Clear warehouse default
scai project defaults unset --warehouse
```

---

#### scai project doctor

Check project folders, code unit registry, and connection names without connecting to databases.

Copy code

```
scai project doctor [[OPTIONS]]
```

**Prerequisites:**

- Must be run from within a migration project directory

**Behavior:**

- Runs offline only (does not log in to Snowflake or the source database)
- Lists each expected folder and file (required vs optional) with OK, Warning, or Problem
- Checks the code unit registry can load when present
- Checks Snowflake and source connection names exist in local TOML (not a live connection test)

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `--json` | Write machine-readable JSON to stdout (no markup). | No |

Expand

Show lessSee more

**Output:** Table of findings or JSON with json\_schema\_version and findings[]

**Examples:**

Copy code

```
# Run health checks
scai project doctor

# JSON for automation
scai project doctor --json
```

---

### scai connection

Manage source database connections (SqlServer, Redshift, Teradata, Oracle, Postgresql, BigQuery, AzureSynapse)

#### scai connection add-redshift

Add a new Redshift source database connection.

Copy code

```
scai connection add-redshift [OPTIONS]
```

**Prerequisites:**

- Network access to the Redshift cluster/serverless endpoint
- For IAM auth: AWS credentials configured (AWS CLI or environment variables)
- For standard auth: Username and password

**Authentication methods:**

- IAM Serverless: AWS IAM with Redshift Serverless
- IAM Provisioned: AWS IAM with Provisioned Cluster
- Standard: Username/password authentication

**Operation modes:**

- Interactive: Prompts for all required information (recommended)
- Inline: Use command-line options for automation/CI

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name for this source connection profile | No |
| `--auth <AUTH>` | Authentication method (iam-serverless, iam-provisioned-cluster, standard) | No |
| `--user <USER>` | Username | No |
| `--database <DATABASE>` | Database name | No |
| `--connection-timeout <SECONDS>` | Connection timeout in seconds | No |
| `--workgroup <NAME>` | Redshift Serverless workgroup name | No |
| `--cluster-id <ID>` | Redshift Provisioned Cluster ID | No |
| `--region <REGION>` | AWS region | No |
| `--access-key-id <KEY>` | AWS Access Key ID | No |
| `--secret-access-key <KEY>` | AWS Secret Access Key | No |
| `--host <HOST>` | Redshift host | No |
| `--port <PORT>` | Port number | No |
| `--password <PASSWORD>` | Password | No |

Expand

Show lessSee more

**Output:** Connection saved to ~/.snowflake/connections.toml (or project-local)

**Examples:**

Copy code

```
# Add connection interactively (recommended)
scai connection add-redshift

# IAM Serverless (inline)
scai connection add-redshift --source-connection my-redshift --auth iam-serverless --workgroup my-workgroup --database mydb --region us-east-1
```

---

#### scai connection add-sql-server

Add a new SQL Server source database connection.

Copy code

```
scai connection add-sql-server [OPTIONS]
```

**Prerequisites:**

- Network access to the SQL Server instance
- For Windows auth: Valid domain credentials
- For standard auth: SQL Server username and password
- For service-principal auth: a Microsoft Entra ID application (client) ID and client secret

**Authentication methods:**

- Windows: Windows Authentication (Integrated Security). On Snowpark Container Services, also set `kerberos_principal` in `~/.snowflake/scai/connections/sqlserver.toml`. See [Windows authentication](/migrations/aim-for-datawarehouses/data-migration-validation/migrate-sql-server#windows-authentication).
- Standard: SQL Server Authentication (username/password)
- Service principal: Microsoft Entra ID service principal. Pass the client ID with `--user` and the client secret with `--password`. `--encrypt` defaults to true in this mode.

**Operation modes:**

- Interactive: Prompts for all required information (recommended)
- Inline: Use command-line options for automation/CI

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name for this source connection profile | No |
| `--auth <AUTH>` | Authentication method (windows, standard, service-principal) | No |
| `--user <USER>` | Username (or Client ID for service-principal) | No |
| `--database <DATABASE>` | Database name | No |
| `--connection-timeout <SECONDS>` | Connection timeout in seconds | No |
| `--server-url <URL>` | SQL Server URL | No |
| `--port <PORT>` | Port number | No |
| `--password <PASSWORD>` | Password (or Client Secret for service-principal) | No |
| `--trust-server-certificate` | Trust server certificate | No |
| `--encrypt` | Encrypt connection. Defaults to false for windows and standard, and to true for service-principal. | No |

Expand

Show lessSee more

**Output:** Connection saved to ~/.snowflake/connections.toml (or project-local)

**Examples:**

Copy code

```
# Add connection interactively (recommended)
scai connection add-sql-server

# Windows Authentication
scai connection add-sql-server --source-connection my-sqlserver --auth windows --server-url localhost --database mydb

# Windows Authentication for a Snowpark Container Services Worker.
# Then add kerberos_principal to ~/.snowflake/scai/connections/sqlserver.toml.
scai connection add-sql-server --source-connection my-sqlserver --auth windows --server-url sql01.corp.example.com --database SourceDb --port 1433

# Standard Authentication
scai connection add-sql-server --source-connection my-sqlserver --auth standard --server-url localhost --database mydb --user sa

# Microsoft Entra ID service principal (Azure SQL)
scai connection add-sql-server --source-connection my-azuresql --auth service-principal --server-url myserver.database.windows.net --database mydb --user <client-id> --password <client-secret>
```

---

#### scai connection add-teradata

Add a new Teradata source database connection.

Copy code

```
scai connection add-teradata [OPTIONS]
```

**Prerequisites:**

- Network access to the Teradata instance
- For standard auth: Teradata username and password
- For LDAP auth: LDAP-backed username and password

**Authentication methods:**

- Standard: Username/password authentication
- LDAP: LDAP-backed authentication

**Operation modes:**

- Interactive: Prompts for all required information (recommended)
- Inline: Use command-line options for automation/CI

**Output:** Connection saved to ~/.snowflake/connections.toml (or project-local)

| Option | Description | Required |
| --- | --- | --- |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name for this source connection profile | No |
| `--auth <AUTH>` | Authentication method (standard, ldap) | No |
| `--user <USER>` | Username | No |
| `--host <HOST>` | Teradata host | No |
| `--database <DATABASE>` | Database name | No |
| `--port <PORT>` | Port number | No |
| `--password <PASSWORD>` | Password | No |
| `--connection-timeout <SECONDS>` | Connection timeout in seconds | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Add connection interactively (recommended)
scai connection add-teradata

# Standard Authentication
scai connection add-teradata --source-connection my-teradata --auth standard --host myhost --database mydb --user dbc

# LDAP Authentication
scai connection add-teradata --source-connection my-teradata --auth ldap --host myhost --database mydb --user ldapuser
```

---

#### scai connection add-oracle

Add a new Oracle source database connection.

Copy code

```
scai connection add-oracle [OPTIONS]
```

**Prerequisites:**

- Network access to the Oracle instance
- Oracle username and password

**Authentication methods:**

- Standard: Username/password authentication

**Connection modes:**

- `--host` and `--service-name`: connects over TCP (default), or over TLS with `--protocol tcps`
- `--tns-alias`: connects to an alias from `tnsnames.ora`, read from the directory in `--tns-admin`
- `--connect-descriptor`: connects with a full `(DESCRIPTION=...)` connect descriptor
- For TLS, `--wallet-dir` names the Oracle wallet directory, for example an unzipped Autonomous Database wallet. Pass `--wallet-password` (or `--wallet-password-env`) only for a wallet that isn’t auto-login.

With `--tns-alias` or `--connect-descriptor`, `--protocol` doesn’t apply: set `PROTOCOL=TCPS` in the alias or descriptor instead. With `--host` and `--service-name`, a wallet is used only over TLS, so add `--protocol tcps` to connect with it.

**Operation modes:**

- Interactive: Prompts for all required information (recommended)
- Inline: Use command-line options for automation/CI

**Output:** Connection saved to ~/.snowflake/scai/connections/oracle.toml

| Option | Description | Required |
| --- | --- | --- |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name for this source connection profile | No |
| `--auth <AUTH>` | Authentication method (standard) | No |
| `--user <USER>` | Username | No |
| `--host <HOST>` | Oracle host | No |
| `--service-name <SERVICE_NAME>` | Oracle service name | No |
| `--port <PORT>` | Port number (default: 1521) | No |
| `--protocol <PROTOCOL>` | Transport for `--host`/`--service-name`: `tcp` or `tcps` (TLS) (default: `tcp`) | No |
| `--tns-alias <TNS_ALIAS>` | `tnsnames.ora` alias to connect to, instead of `--host`/`--service-name` | No |
| `--tns-admin <TNS_ADMIN>` | Directory holding `tnsnames.ora` (`TNS_ADMIN`) | No |
| `--connect-descriptor <CONNECT_DESCRIPTOR>` | Full connect descriptor, `(DESCRIPTION=...)`, instead of `--host`/`--service-name` | No |
| `--wallet-dir <WALLET_DIR>` | Oracle wallet directory, for TLS (for example, an unzipped Autonomous Database wallet) | No |
| `--wallet-password <WALLET_PASSWORD>` | Wallet password; not needed for an auto-login wallet (`cwallet.sso`). Requires `--wallet-dir`. | No |
| `--wallet-password-env <WALLET_PASSWORD_ENV>` | Read the wallet password from this environment variable | No |
| `--password <PASSWORD>` | Password | No |
| `--connection-timeout <SECONDS>` | Connection timeout in seconds | No |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |
| `--replace` | Update the connection profile in place when one with this name already exists | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Add connection interactively (recommended)
scai connection add-oracle

# Standard Authentication
scai connection add-oracle --source-connection my-oracle --auth standard --host myhost --service-name ORCL --user scott

# TLS (TCPS) with a wallet
scai connection add-oracle --source-connection my-adb --auth standard --host adb.us-ashburn-1.oraclecloud.com --port 1522 --service-name abc_high.adb.oraclecloud.com --protocol tcps --wallet-dir /path/to/wallet --user admin

# TNS alias from a wallet's tnsnames.ora
scai connection add-oracle --source-connection my-adb --auth standard --tns-alias abc_high --tns-admin /path/to/wallet --wallet-dir /path/to/wallet --user admin
```

---

#### scai connection add-postgresql

Add a new PostgreSQL source database connection.

Copy code

```
scai connection add-postgresql [OPTIONS]
```

**Prerequisites:**

- Network access to the PostgreSQL host (TCP, default port 5432)
- A PostgreSQL role with CONNECT + USAGE on the target database and SELECT on pg\_catalog
- Username and password for standard authentication

**Authentication methods:**

- Standard: Username/password authentication (MVP: only method supported)

**SSL modes:**

- Disable: No SSL (local / loopback only)
- Prefer: SSL if available, plaintext otherwise
- Require: SSL required, server certificate not verified (default)
- VerifyCA: SSL required, CA validated against trust store
- VerifyFull: SSL required, CA + hostname validated

**Operation modes:**

- Interactive: Prompts for all required information (recommended)
- Inline: Use command-line options for automation/CI

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name for this source connection profile | No |
| `--auth <AUTH>` | Authentication method (standard) | No |
| `--user <USER>` | Username | No |
| `--host <HOST>` | PostgreSQL host | No |
| `--database <DATABASE>` | Database name | No |
| `--port <PORT>` | Port number (default: 5432) | No |
| `--password <PASSWORD>` | Password | No |
| `--ssl-mode <SSL_MODE>` | SSL mode (default: Require). Values: Disable, Prefer, Require, VerifyCA, VerifyFull | No |
| `--connection-timeout <SECONDS>` | Connection timeout in seconds (default: 30) | No |

Expand

Show lessSee more

**Output:** Connection saved to ~/.snowflake/connections.toml (or project-local)

**Examples:**

Copy code

```
# Add connection interactively (recommended)
scai connection add-postgresql

# Standard authentication (inline)
scai connection add-postgresql --source-connection my-pg --auth standard --host db.example.com --database analytics --user postgres --password ****

# Local Docker (Disable SSL, custom port)
scai connection add-postgresql --source-connection local-pg --auth standard --host localhost --port 5432 --database scai_pg --user scai --password scai --ssl-mode Disable
```

---

#### scai connection add-azuresynapse

Add a new Azure Synapse Analytics source database connection.

Copy code

```
scai connection add-azuresynapse [OPTIONS]
```

**Prerequisites:**

- Network access to the Azure Synapse workspace endpoint
- Appropriate credentials (SQL auth, Service Principal, or Azure AD Interactive)

**Authentication methods:**

- Standard: SQL Authentication (username/password)
- Service Principal: Azure AD App Registration (client ID/secret)
- Interactive: Azure AD Interactive (browser-based login)

**Pool types:**

- Dedicated: Dedicated SQL pools (formerly SQL DW)
- Serverless: Serverless SQL pools (on-demand)

**Operation modes:**

- Interactive: Prompts for all required information (recommended)
- Inline: Use command-line options for automation/CI

**Output:** Connection saved to ~/.snowflake/connections.toml (or project-local)

| Option | Description | Required |
| --- | --- | --- |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name for this source connection profile | No |
| `--auth <AUTH>` | Authentication method (standard, service-principal, interactive) | No |
| `--server-url <SERVER_URL>` | Azure Synapse server URL | No |
| `--port <PORT>` | Port number | No |
| `--database <DATABASE>` | Database name | No |
| `--pool-type <POOL_TYPE>` | Pool type (dedicated, serverless) | No |
| `--user <USER>` | Username or Client ID | No |
| `--password <PASSWORD>` | Password or Client Secret | No |
| `--trust-server-certificate` | Trust server certificate | No |
| `--encrypt` | Encrypt connection | No |
| `--connection-timeout <SECONDS>` | Connection timeout in seconds | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Add connection interactively (recommended)
scai connection add-azuresynapse

# Standard Authentication
scai connection add-azuresynapse --source-connection my-synapse --auth standard --server-url myworkspace.sql.azuresynapse.net --database mydb --pool-type dedicated --user admin

# Service Principal
scai connection add-azuresynapse --source-connection my-synapse --auth service-principal --server-url myworkspace.sql.azuresynapse.net --database mydb --pool-type serverless --user my-client-id
```

---

#### scai connection add-bigquery

Add a new BigQuery source database connection.

Copy code

```
scai connection add-bigquery [OPTIONS]
```

**Prerequisites:**

- Network access to the Google Cloud BigQuery API
- GCP project with BigQuery enabled
- Service account JSON key file or Application Default Credentials

**Authentication methods:**

- service-account: Service account JSON key file
- adc: Application Default Credentials (gcloud auth application-default login)

**Operation modes:**

- Interactive: Prompts for all required information (recommended)
- Inline: Use command-line options for automation/CI

**Output:** Connection saved to ~/.snowflake/snowct/bigquery.toml

| Option | Description | Required |
| --- | --- | --- |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name for this source connection profile | No |
| `--auth <AUTH>` | Authentication method (service-account, adc) | No |
| `--project <PROJECT>` | GCP project ID | No |
| `--dataset <DATASET>` | Default BigQuery dataset | No |
| `--location <LOCATION>` | BigQuery location (e.g. US, EU, us-central1) | No |
| `--credentials-file <CREDENTIALS_FILE>` | Path to the service account JSON key file | No |
| `--connection-timeout <SECONDS>` | Connection timeout in seconds | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Add connection interactively (recommended)
scai connection add-bigquery

# Service account authentication
scai connection add-bigquery --source-connection my-bq --auth service-account --project my-gcp-project --dataset analytics --credentials-file ~/.gcp/bq-sa.json

# Application Default Credentials
scai connection add-bigquery --source-connection dev-bq --auth adc --project my-gcp-project-dev
```

---

#### scai connection add-informatica-pmcmd

Add an Informatica PowerCenter connection that holds the repository credentials `scai test etl-validate` passes to pmcmd when it launches workflows.

Copy code

```
scai connection add-informatica-pmcmd [OPTIONS]
```

**Prerequisites:**

- The pmcmd executable, installed on this machine or on a host you can reach over SSH (Informatica client or server tools)
- An Informatica repository user and password
- The Integration Service and domain names the workflows run under
- For `scai test etl-validate --deploy-units` only: the pmrep executable and the repository name (`--pmrep-path`, `--repository`, `--security-domain`). `scai connection test` then also checks that pmrep can connect to that repository.

**Authentication methods:**

- pmcmd: pmcmd runs on this machine with the Informatica repository user name and password.
- pmcmd-ssh: pmcmd runs on a remote host that you reach over SSH. Give an SSH user and a password or private key (`--ssh-host`, `--ssh-user`, and `--ssh-password` or `--ssh-key-path`), then the same pmcmd fields as paths on that host. The host key must already be in `known_hosts` or in the file you pass with `--ssh-known-hosts-file`. `--deploy-units` isn’t supported over SSH.

**Operation modes:**

- Interactive: Prompts for all required information (recommended; passwords are never echoed)
- Inline: Requires `--auth pmcmd` with all of `--pmcmd-path`, `--user`, `--password`, `--service`, and `--domain`; omitting any one fails with `MissingRequiredParameters`. With `--auth pmcmd-ssh`, `--ssh-host`, `--ssh-user`, and `--ssh-password` or `--ssh-key-path` are required too. `--password` and `--ssh-password` leave the secret in your shell history, so prefer interactive mode outside CI.

**Behavior:**

- With `--auth pmcmd`, any `--ssh-*` option is not saved, and scai prints a warning.
- With `--auth pmcmd-ssh`, `--pmrep-path`, `--repository`, and `--security-domain` are not saved, and scai prints a warning.

**Output:** Connection saved to `~/.snowflake/scai/connections/informatica.toml` (or project-local)

| Option | Description | Required |
| --- | --- | --- |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name for this source connection profile | No |
| `--auth <AUTH>` | Authentication method (`pmcmd` or `pmcmd-ssh`) | No |
| `--pmcmd-path <PMCMD_PATH>` | Full path to the pmcmd executable (PowerCenter server bin directory). With `--auth pmcmd-ssh`, the path on the SSH host. | No |
| `--user <USER>` | Informatica repository user name used by pmcmd. | No |
| `--password <PASSWORD>` | Password for the Informatica repository user. Stored in plain text in `informatica.toml`, like every other scai connection. | No |
| `--service <SERVICE>` | Integration Service name passed to pmcmd as `-sv`. | No |
| `--domain <DOMAIN>` | Informatica domain name passed to pmcmd as `-d`. | No |
| `--infa-domains-file <INFA_DOMAINS_FILE>` | Optional path to `domains.infa`. Exported to pmcmd as the `INFA_DOMAINS_FILE` environment variable when set. With `--auth pmcmd-ssh`, the path on the SSH host. | No |
| `--pmrep-path <PMREP_PATH>` | Optional path to the pmrep executable, used by `scai test etl-validate --deploy-units` to import workflow exports. When omitted, pmrep is looked up next to `--pmcmd-path`, then on `PATH`. | No |
| `--repository <REPOSITORY>` | Optional PowerCenter repository name passed to `pmrep connect` as `-r`. Required only for `scai test etl-validate --deploy-units`; when set, `scai connection test` also checks that pmrep can connect to it. | No |
| `--security-domain <SECURITY_DOMAIN>` | Optional security domain of the repository user, passed to `pmrep connect` as `-s`. Defaults to `Native`. | No |
| `--ssh-host <SSH_HOST>` | pmcmd-ssh only. The host pmcmd runs on. Its host key must already be in `known_hosts` (the system file or `--ssh-known-hosts-file`). | No |
| `--ssh-port <SSH_PORT>` | pmcmd-ssh only. The SSH port. Defaults to 22. | No |
| `--ssh-user <SSH_USER>` | pmcmd-ssh only. The account to log in to the SSH host as. | No |
| `--ssh-password <SSH_PASSWORD>` | pmcmd-ssh only. The SSH account’s password; give it or `--ssh-key-path`. Stored in plain text in `informatica.toml`, like `--password`. | No |
| `--ssh-key-path <SSH_KEY_PATH>` | pmcmd-ssh only. Path on this machine to the SSH private key; give it or `--ssh-password`. | No |
| `--ssh-key-passphrase <SSH_KEY_PASSPHRASE>` | pmcmd-ssh only. Passphrase of an encrypted private key. Stored in plain text in `informatica.toml`, like `--password`. | No |
| `--ssh-known-hosts-file <SSH_KNOWN_HOSTS_FILE>` | pmcmd-ssh only. A `known_hosts` file to trust besides the system one. A host in neither file is refused. | No |
| `--ssh-env-file <SSH_ENV_FILE>` | pmcmd-ssh only. A script on the SSH host that runs before pmcmd, for `INFA_HOME`, `PATH`, or library paths that a non-interactive SSH session doesn’t load. | No |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from `connections.toml`). Uses the default if not specified. | No |
| `--replace` | Update the connection profile in place when one with this name already exists. | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Add connection interactively (recommended)
scai connection add-informatica-pmcmd

# pmcmd on this machine
scai connection add-informatica-pmcmd --source-connection my-infa --auth pmcmd --pmcmd-path /opt/informatica/10.5/server/bin/pmcmd --user infa_admin --password <PASSWORD> --service IS_PC_01 --domain Domain_infa01

# With pmrep metadata for --deploy-units
scai connection add-informatica-pmcmd --source-connection my-infa --auth pmcmd --pmcmd-path /opt/informatica/10.5/server/bin/pmcmd --user infa_admin --password <PASSWORD> --service IS_PC_01 --domain Domain_infa01 --repository PC_REPO_01

# pmcmd on a remote host over SSH
scai connection add-informatica-pmcmd --source-connection my-infa-ssh --auth pmcmd-ssh --ssh-host infa01.example.com --ssh-user etl --ssh-key-path ~/.ssh/id_ed25519 --pmcmd-path /opt/informatica/10.5/server/bin/pmcmd --user infa_admin --password <PASSWORD> --service IS_PC_01 --domain Domain_infa01
```

---

#### scai connection set-default

Set the default source connection for a database type.

Copy code

```
scai connection set-default -l <LANGUAGE> -s <SOURCE_CONNECTION>
```

**Prerequisites:**

- Connection already added with ‘scai connection add-redshift’, ‘scai connection add-sql-server’, ‘scai connection add-teradata’, ‘scai connection add-oracle’, or ‘scai connection add-postgresql’

**Behavior:**

- Marks a configured connection as the default for extraction and validation
- Default source connection is used when no -s/–source-connection option is specified on commands that need a source database

**Supported database types:**

- SqlServer
- Redshift
- Teradata
- Oracle
- Postgresql
- BigQuery
- AzureSynapse

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-l, --source-language <LANGUAGE>` | Database type of the connection | Yes |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name of the source connection profile to set as default | Yes |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Set default Redshift connection
scai connection set-default -l redshift -s prod

# Set default SQL Server connection
scai connection set-default -l sqlserver -s dev
```

---

#### scai connection list

List connections for a given source database.

Copy code

```
scai connection list [-l <LANGUAGE>]
```

**Behavior:**

- Without –source-language: shows Snowflake connections (from Snowflake CLI config) and configured source connections per supported database type.
- With global –json and no –source-language: prints only the JSON envelope; result uses mode summary with hasAnyConnections, snowflake (default name, connection rows, distinct config paths), and sources (per dbType: configPath, defaultConnectionName, connection name rows).
- With –source-language and –json: result uses mode detailed with connections (masked credentials JSON per profile), config path, and default name.

**Supported languages:**

- SqlServer
- Redshift
- Teradata
- Oracle
- Postgresql
- BigQuery
- AzureSynapse

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-l, --source-language <LANGUAGE>` | Source language of the connection. If omitted, shows a summary of all connections. | No |

Expand

Show lessSee more

**Output:** Without –json: tables (summary) or detailed rows. With –json: see behavior for envelope result shapes.

- Name
- Default
- Host
- Database

**Examples:**

Copy code

```
# List all connections summary
scai connection list

# List Redshift connections
scai connection list -l redshift

# List SQL Server connections
scai connection list -l sqlserver

# JSON summary of all connections
scai connection list --json

# JSON detailed list for one source language
scai connection list -l sqlserver --json
```

---

#### scai connection test

Test a source database connection.

Copy code

```
scai connection test -l <LANGUAGE> [-s <SOURCE_CONNECTION>]
```

**Prerequisites:**

- Connection already configured
- Network access to the database

**Behavior:**

- Attempts to connect to the database
- Verifies credentials and network connectivity
- Reports connection success or failure details
- Exits with a non-zero code when the connection test fails so scripts and CI/CD can detect failures
- With global –json on success: prints only the JSON envelope; result includes connectionName, dbType, credentialsMaskedJson (JSON document as a string, secrets redacted), and success true. On failure, errors appear on the envelope and the result table is not used.
- With global –json, the ‘using default connection’ line is omitted to keep stdout as a single JSON document.

**Supported languages:**

- SqlServer
- Redshift
- Teradata
- Oracle
- Postgresql
- BigQuery
- AzureSynapse

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-l, --source-language <LANGUAGE>` | Source language of the connection. Supported languages: SqlServer, Redshift, Teradata, Oracle, Postgresql, BigQuery, and AzureSynapse. | Yes |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name of the source connection profile to test | No |

Expand

Show lessSee more

**Output:**

- Success: ‘Connection successful’ with connection details
- Failure: Error message with troubleshooting hints

**Examples:**

Copy code

```
# Test SQL Server connection
scai connection test -l sqlserver -s my-sqlserver

# Test Redshift connection
scai connection test -l redshift -s my-redshift

# JSON result on successful test
scai connection test -l sqlserver -s my-sqlserver --json
```

---

#### scai connection remove

Remove a source database connection profile.

Copy code

```
scai connection remove -l <LANGUAGE> -s <SOURCE_CONNECTION>
```

**Prerequisites:**

- Connection already added with ‘scai connection add-redshift’, ‘scai connection add-sql-server’, ‘scai connection add-teradata’, ‘scai connection add-oracle’, or ‘scai connection add-postgresql’

**Behavior:**

- Permanently removes the specified connection profile from the TOML configuration file
- Fails with an error if the connection name does not exist for the given database type
- Does not affect other connection profiles or the default connection setting of other profiles

**Supported database types:**

- SqlServer
- Redshift
- Teradata
- Oracle
- Postgresql
- BigQuery
- AzureSynapse

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-l, --source-language <LANGUAGE>` | Database type of the connection to remove | Yes |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name of the source connection profile to remove | Yes |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Remove a Redshift connection
scai connection remove -l redshift -s prod

# Remove a SQL Server connection
scai connection remove -l sqlserver -s dev

# Remove an Oracle connection
scai connection remove -l oracle -s staging
```

---

### scai code

Code operations: extract, convert, add, deploy, find, where

#### scai code extract

Extract code from the source database.

Copy code

```
scai code extract [OPTIONS]
```

**Prerequisites:**

- A migration project initialized with ‘scai init’
- Source database connection configured (use ‘scai connection add-redshift’, ‘scai connection add-sql-server’, ‘scai connection add-teradata’, ‘scai connection add-oracle’, ‘scai connection add-postgresql’, ‘scai connection add-bigquery’, or ‘scai connection add-synapse’)
- Network access to the source database

**Behavior:**

- Connects to the configured source database connection
- Extracts DDL and writes to source/ folder

**Supported languages:**

- SqlServer
- Redshift
- Teradata
- Oracle
- Postgresql
- BigQuery
- AzureSynapse

**Interactive mode:**

Requirement: Requires an interactive terminal. In non-interactive or CI environments use –schema, –object-type, and –name instead.

- Pre-fetch: prompt for schema (or leave empty for all) and multi-select object types to scope the catalog query.
- Post-fetch: multi-select schemas to include, optional name filter (wildcard \* supported), summary table, then confirm extraction.

> Options –schema, -t/–object-type, and -n/–name pre-fill the interactive prompts when used with -i.

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `-s, --source-connection <NAME>` | Name of the source connection to extract code from | No |  |
| `--schema <SCHEMA>` | Schema name to extract code from | No |  |
| `-t, --object-type <TYPES>` | Object types to extract (comma-separated). E.g., TABLE,VIEW,PROCEDURE | No |  |
| `-n, --name <PATTERN>` | Filter objects by name. Supports substring match or wildcard patterns with \* (e.g., ‘emp’ or ‘Get\*Data’) | No |  |
| `-i, --interactive` | Interactive mode: browse and select schemas, object types, and filter by name | No | False |
| `--source-id <SOURCE_ID>` | Identifier for the source system where the code is extracted from. Recorded in the code unit registry under codeStatus.registration.sourceId. Defaults to the server hostname resolved from the source connection if not provided. | No |  |

Expand

Show lessSee more

**Output:** Extracted SQL files organized by database

```
source/
  └── <database>/        One folder per source database
      └── <schema>/      One folder per database schema
          └── <type>/    One folder per object type
              └── *.sql  DDL files for each object
```

**Examples:**

Copy code

```
# Interactive extraction (browse and select schemas, object types, filter by name)
scai code extract -i

# Interactive with pre-filled schema
scai code extract -i --schema public

# Extract tables from a schema
scai code extract --schema public --object-type TABLE

# Extract tables and views
scai code extract --object-type TABLE,VIEW

# Extract from all schemas
scai code extract

# Extract code with a custom source identifier
scai code extract --source-id prod-redshift-cluster
```

---

#### scai code convert

Transform source database code to Snowflake SQL.

Copy code

```
scai code convert [OPTIONS]
```

> Additional dialect-specific options are dynamically loaded based on the project’s source language. Run ‘scai code convert –help’ within a project to see all available options for that dialect.

**Prerequisites:**

- A migration project initialized with ‘scai init’
- Source code in the ‘source/’ folder (from ‘scai code extract’, ‘scai code add’, or manual copy)

**Behavior:**

- Reads SQL files from source/ folder
- Transforms code to Snowflake-compatible SQL
- Writes converted code and reports to snowflake/ folder

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-h, --help` | Display all the conversion settings available for the specified source language | No |
| `-e, --etl-replatform-sources-path <PATH>` | Path to ETL replatform source files for cross-project code analysis. Must be provided for each conversion run. | No |
| `--simplify-ssis-dataflows` | If set, simple SSIS data flows will be converted to inline Snowflake SQL instead of dbt projects. The DataFlow needs to have a transformation count of less than or equal to 10 and can only have the following transformation types: Sources, Targets, Derived Column, Row Count, and Conditional Split. | No |
| `--consolidate-dbt-model-chains` | If set, consolidates dbt model chains when converting Informatica to dbt to reduce the number of generated dbt model files. | No |
| `--consolidate-dbt-projects` | If set, consolidates SSIS dbt projects into one dbt project per package instead of one per Data Flow, and Informatica PowerCenter dbt projects into one dbt project per folder instead of one per mapping. | No |
| `--consolidate-as-single-dbt-project` | If set, consolidates the generated dbt output into a single dbt project. Off by default. | No |
| `-p, --powerbi-repointing <PATH>` | Path to Power BI files for input repointing. Must be provided for each conversion run. | No |
| `-x, --show-ewis` | Show detailed EWI (Early Warning Issues) table instead of summary | No |
| `--context-path <PATH>` | Path to read migration context from. Defaults to .scai/conversion-context. Generated context is always written to .scai/conversion-context. | No |
| `--overwrite-working-directory` | Overwrite the output files in the snowflake/ directory and the Code Unit Registry Files. Off by default. | No |
| `--where <WHERE>` | SQL-like filter to select which code units to convert (e.g. “objectType = ‘procedure’”). Only matched units are transformed; dependencies are still parsed for symbol resolution. | No |

Expand

Show lessSee more

**Dialect-specific conversion settings:**

Each dialect has specific conversion options. Common options across dialects include:

- Supported dialects: BigQuery, Databricks, Db2, Druid, Greenplum, Hive, Netezza, Oracle, Postgresql, Redshift, Spark, SqlServer, Sybase, Teradata, Vertica
- Common options include: `-m, --comments`, `--encoding <ENCODING>`, `-s, --customschema <SCHEMA>`, `-d, --database <DATABASE>`, `--useexistingnamequalification`, `--renamingfile <PATH>`, `--arrange`, `-t, --pltargetlanguage <LANGUAGE>`, `-w, --warehouse <NAME>`, `--targetlag <VALUE>`, `--previewflags <FLAGS>`, `--createestimationreports`
- Teradata examples: `--splitperioddatatype`, `--generatestoredproceduretags`, `--disabletopologicallevelreorder`, `--disableCollateForCaseSpecification`, `--disable-use-database-generation`, `--sessionMode <Tera|Ansi>`, `--scripttargetlanguage <Python|SnowScript>`, `--displacedatabaseasschema`
- Oracle examples: `--disablesynonym`, `--disablepackagesasschemas`, `--disabledateastimestamp`, `--outerjoinstoonlyansisyntax`, `--dataTypeCustomizationFile <PATH>`
- SqlServer examples: `--disable-use-database-generation`, `--TargetLag <TargetLag|Downstream>`, `--targetlagnumber <NUMBER>`, `--targetlagtime <seconds|minutes|hours|days>`
- Sybase examples: `--disable-use-database-generation`
- Netezza examples: `--disable-use-database-generation`
- Druid examples: `--druidtimeepochmillis` (the Snowflake column for the Druid `__time` column holds epoch milliseconds, so native-query time references read it with `TO_TIMESTAMP(<column>, 3)`; off by default)
- Databricks examples: `--transformexternaltablestoregular`, `--addpartitionedcolumnstotabledefinition`
- Spark examples: `--transformexternaltablestoregular`, `--addpartitionedcolumnstotabledefinition`

**Output:** Converted Snowflake SQL files and reports

```
snowflake/
  ├── Output/                     Converted Snowflake SQL files
  │   └── <schema>/               Organized by schema
  │       └── *.sql               Converted DDL files
  ├── Reports/
  │   ├── TopLevelCodeUnits.csv   List of all converted objects
  │   ├── Issues.csv              Conversion issues/warnings
  │   └── Summary.html            HTML conversion summary
  └── Logs/                       Conversion log files
```

**Examples:**

Copy code

```
# Convert using project defaults
scai code convert

# Convert with custom context path
scai code convert --context-path /path/to/context

# Show all conversion settings for the project's dialect
scai code convert --help

# Convert with custom schema
scai code convert --customschema MY_SCHEMA

# Convert with comment on missing dependencies
scai code convert --comments

# Convert with object renaming file
scai code convert --renamingfile /path/to/renaming.json

# Convert only procedures
scai code convert --where "objectType = 'procedure'"
```

---

#### scai code add

Add source code from an input file or directory to the project’s Source folder.

Copy code

```
scai code add -i <INPUT_PATH> [--code-already-split] [--resolve-informatica-parameters-pm-root <DIR>] [OPTIONS]
```

**Prerequisites:**

- A migration project initialized with ‘scai init’
- Input must be a valid SQL source file or a directory containing SQL source files

**Behavior:**

- Copies the specified file, or all files and directories from the input path, to artifacts/source\_raw/
- SqlServer, Redshift, and Teradata: runs arrange-only, produces artifacts/source\_raw\_Processed/, merges into source/
- Other languages: copies source directly into source/
- When –code-already-split is used (SqlServer, Redshift, and Teradata), skips the arrange/split phase, promotes raw source directly to source/, runs assessment only for code unit registry generation, and marks the project as project type: Full (new folder structure)
- When –resolve-informatica-parameters-pm-root is set, that directory is substituted for `$PMRootDir` while Informatica PowerCenter XML is arranged. Parameter Filename references are resolved under the directory and those values are baked into the arranged XML. If the directory doesn’t exist, the command fails before anything is arranged
- Checks for conflicting files when destination folders are non-empty (unless –overwrite is set)
- Reports up to 10 conflicting file names if conflicts are detected
- When an object is defined in more than one file, fails with CVT0008, adds nothing, and names the file each object would keep; with –dedup keep-first, adds that file (one already in the project, else the first by path), leaves the others out of source/, and lists each one left out

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `-i, --input-path <PATH>` | Path to a source code file or directory to add to the project | Yes |  |
| `--overwrite` | Overwrite existing files in the project’s Source folder if they conflict with files being added | No | False |
| `--code-already-split` | Skip the arrange/split phase when source code is already split (SqlServer, Redshift, and Teradata). Proceeds directly to code unit registry generation and marks the project as project type: Full (new folder structure). | No | False |
| `--source-id <SOURCE_ID>` | Identifier for the source system where the code originates (e.g., server hostname or instance name). Recorded in the code unit registry under codeStatus.registration.sourceId. Defaults to the local machine name if not provided. | No |  |
| `--dedup <MODE>` | When an object is defined in more than one file: ‘keep-first’ adds one file of each object (one already in the project, else the first by path) and leaves the others out. Without it the add fails, nothing is added, and the error names the file each object would keep. | No |  |
| `--resolve-informatica-parameters-pm-root <DIR>` | Directory substituted for `$PMRootDir` while arranging Informatica PowerCenter XML. Parameter Filename references are resolved under this directory and those values are baked into the arranged XML. | No |  |

Expand

Show lessSee more

**Output:** Original input in artifacts/source\_raw/; source/ contains arranged output (SqlServer, Redshift, and Teradata) or copied source (other languages)

```
artifacts/source_raw/
source/
```

- SqlServer, Redshift, and Teradata: artifacts/source\_raw\_Processed/ is an internal arrange output folder used during processing, then removed after merge into source/
- Other languages: files are copied directly from artifacts/source\_raw/ to source/

**Examples:**

Copy code

```
# Add source code to project
scai code add -i /path/to/source/code

# Add pre-split source code (skip arrange phase)
scai code add -i /path/to/source/code --code-already-split

# Add code using full option name
scai code add --input-path ./my-sql-scripts

# Add a single file
scai code add -i /path/to/script.sql

# Add code overwriting existing files
scai code add -i /path/to/source/code --overwrite

# Add code with a source identifier for traceability
scai code add -i /path/to/source/code --source-id prod-sql-server-01

# Keep one file of each duplicated object
scai code add -i /path/to/source/code --dedup keep-first

# Arrange Informatica XML using parameter files under a $PMRootDir stand-in
scai code add -i /path/to/informatica --resolve-informatica-parameters-pm-root /path/to/pmroot
```

---

#### scai code accept

Accept the latest converted artifact versions into the snowflake output folder.

Copy code

```
scai code accept [OPTIONS]
```

**Prerequisites:**

- A migration project initialized with ‘scai init’
- Source code must be split and registry files must be generated (run ‘scai code add’)
- At least one code conversion run with ‘scai code convert’

**Behavior:**

- Scans the artifacts directory for timestamped conversion outputs
- For each code unit, selects the most recent version based on the timestamp folder name (yyyyMMdd.HHmmss)
- Copies the latest .sql files into the snowflake folder, preserving the directory structure
- Skips source\_raw and source\_raw\_Processed directories

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `--where <WHERE>` | Filter expression to select which objects to accept. Run ‘scai code where’ for syntax reference. | No |

Expand

Show lessSee more

**Output:** Updated snowflake folder with latest artifact versions

```
snowflake/<database>/<schema>/<type>/<name>.sql
```

**Examples:**

Copy code

```
# Accept all latest artifacts
scai code accept
```

---

#### scai code deploy

Deploy SQL code to a target database. Default target (-t snowflake) deploys converted DDL to Snowflake; -t source deploys captured Source DDL to a database of the project’s source dialect.

Copy code

```
scai code deploy [OPTIONS]
```

**Prerequisites:**

- Converted code in ‘snowflake/Output/’ (from ‘scai code convert’)
- Snowflake connection configured (set with ‘scai init -c’ or project settings)
- Appropriate Snowflake privileges (CREATE TABLE, CREATE VIEW, etc.)
- For -t source: a source-database connection (see ‘scai connection add’)

**Behavior:**

- Default target (-t snowflake) deploys converted code to Snowflake
- -t source deploys captured Source DDL to a database of the project’s source dialect
- –replace (-t source only) drops each object before recreating it
- Uses Snowflake connection from connections.toml, config.toml, or project default
- –warehouse, –schema, –role temporarily set missing connection fields (in-memory only, TOML is not modified)
- If the connection already has a value for an overridden field, an error is returned
- When an ETL package’s task graph waits for tasks of other packages (Execute Package), deploy creates placeholder tasks for the tasks of the other packages in the same deploy. With `--etl-cross-package-placeholders`, it also creates them for the tasks of the project’s other packages, so you can deploy each package on its own, in any order. A placeholder never replaces an existing task, and the other package’s own deploy replaces it. A package that still waits for a task the target doesn’t have isn’t deployed and fails with `DEP0041`
- `--database-bindings` and `-d/--database` can be used together: `-d` sets the database for `AIM_DB`, and each package is created in the database its own binding names
- `-d` is rejected when an `AIM_DB` binding names a different database; a `-d` value that is a bindings key is compared by the database it binds to
- With several databases bound, each ETL package is created, with its helpers, in its own database: its `target.database`; else the one database bound to the objects it writes to and names without a database in its SQL; else, when it writes nothing, the one database bound to the objects it reads that way; else the `AIM_DB` database. A package that reads from one database and loads into another is created with what it loads. When the objects it writes to (or, if it writes nothing, the objects it reads) are in several databases, the package fails with `DEP0037` and is not deployed

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `-c, --connection <NAME>` | The name of the Snowflake connection to use. Uses default if not specified. | No |  |
| `-s, --source-connection <NAME>` | Name of the source database connection to use with -t source. Uses the project default if not specified. | No |  |
| `-d, --database <NAME>` | Target database name for deployment. Also sets the connection database if not already configured. Uses converted database name if not specified. With `--database-bindings`, it only sets the database for `AIM_DB`; each package is created in the database its own binding names. | No |  |
| `-t, --target <TARGET>` | Deployment target: ‘snowflake’ (default) deploys the converted DDL to Snowflake; ‘source’ deploys the captured Source DDL to a database of the project’s source dialect. | No | snowflake |
| `--replace` | With -t source, drops each object in the target before recreating it. Useful for re-running an iterative fix loop against the same sandbox database. | No | False |
| `--warehouse <WAREHOUSE>` | Warehouse to use for the Snowflake connection. Only applied if the connection does not already have a warehouse configured. | No |  |
| `--schema <SCHEMA>` | Schema to use for the Snowflake connection. Only applied if the connection does not already have a schema configured. | No |  |
| `--role <ROLE>` | Role to use for the Snowflake connection. Only applied if the connection does not already have a role configured. | No |  |
| `--where <WHERE>` | SQL-like WHERE clause to filter objects to deploy. Run ‘scai code where’ for syntax reference. | No |  |
| `-a, --all` | Deploy all successfully converted objects without selection prompt. | No | False |
| `-r, --retry <N>` | Number of retry attempts for failed object deployments. | No | 1 |
| `--continue-on-error` | Continue deploying remaining objects even if some fail. | No | True |
| `--include-dependencies` | When used with –where, also deploy the dependencies of the filtered code units. Has no effect without –where, since all code units are already included. | No | False |
| `--etl-cross-package-placeholders` | Deploy an ETL package whose task graph is linked to other ETL packages (Execute Package) on its own, in any order. Before it deploys, the tasks of the project’s other packages that its graph waits for, and that the target doesn’t have, are created as placeholders. Without it, placeholders are created only for the packages in this deploy. | No | False |
| `--driver-path <DRIVER_PATH>` | Path to the source database driver (.dll or .nupkg). Required for Oracle and Teradata if not previously cached. | No |  |
| `--database-bindings <PATH_OR_NAME>` | A file path, or a name listed under `database_bindings` in `.scai/config/project.local.yml`. The file is a `database-bindings.yaml` file written by a bindable-format conversion. Replaces each canonical database name’s token in the deployed SQL with the real database for this run, reading the `snow:` section for `-t snowflake` or the `source:` section for `-t source`. Can be combined with `-d/--database`, which then only sets the database for `AIM_DB`. | No |  |

Expand

Show lessSee more

**Output:** Console output shows deployment progress and results for each object. Objects are created in the target Snowflake database/schema.

**Examples:**

Copy code

```
# Deploy using default connection
scai code deploy

# Deploy all objects
scai code deploy --all

# Deploy with specific connection
scai code deploy --connection my-snowflake

# Deploy with temporary warehouse override
scai code deploy --warehouse MY_WH

# Deploy filtered objects and their dependencies
scai code deploy --where "source.objectType = 'procedure'" --include-dependencies

# Deploy original-dialect DDL to the source engine
scai code deploy -t source

# Re-run a source deploy, dropping existing objects first
scai code deploy -t source --replace
```

---

#### scai code sync

Import a legacy migration project (.snowct) into the new SnowConvert AI Structure (Code Unit Registry).

Copy code

```
scai code sync <PROJECT_PATH> -l <LANGUAGE> -i <SOURCE_FOLDER> --snowflake <CONVERTED_FOLDER> [-c <CONNECTION>]
```

**Prerequisites:**

- Existing source code directory with SQL files
- Existing converted Snowflake code directory
- Target project directory must not exist or must be empty
- Source language must be SqlServer or Redshift

**Behavior:**

- Creates a new SnowConvert project at the specified path
- Copies source code to the project’s source/ folder
- Validates the code unit registry for duplicate source file paths
- Runs a code conversion to generate full registry information
- Copies converted code to the project’s snowflake/ folder
- If any step fails, the project directory is deleted (rolled back)

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `<PROJECT_PATH>` | Directory where the new project will be created | Yes |
| `-l, --language <SOURCE_LANGUAGE>` | Source dialect (sqlserver or redshift) | Yes |
| `-i, --input <SOURCE_FOLDER>` | Path to existing source code directory | Yes |
| `--snowflake <CONVERTED_FOLDER>` | Path to existing converted Snowflake code directory | Yes |
| `-c, --connection <CONNECTION>` | Snowflake connection name (uses default if not specified) | No |

Expand

Show lessSee more

**Output:** Project directory with source/, snowflake/, .scai/, artifacts/, reports/, and logs/ folders.

**Examples:**

Copy code

```
# Sync a legacy Oracle project
scai code sync my-project -l oracle -i /path/to/source --snowflake /path/to/converted

# Sync with a specific Snowflake connection
scai code sync my-project -l sqlserver -i ./source-code --snowflake ./converted-code -c my-snowflake

# Sync a Teradata project
scai code sync /output/project -l teradata -i /legacy/source --snowflake /legacy/snowflake
```

---

#### scai code where

Show WHERE clause query reference for code unit filtering.

Copy code

```
scai code where
```

**Behavior:**

- Displays all queryable fields, supported operators, and usage examples for WHERE clause filtering
- Does not require a project directory
- Works offline without network access
- When online, Snowflake is optional: account and user are read from local project configuration first when available, with a live connection test as a fallback when metadata is incomplete
- The reference is loaded dynamically from the CodeUnitRegistry native library (field list is auto-generated from the code-unit JSON schema)

**Output:** Printed reference guide including syntax, operators, queryable fields with types and allowed values, and example WHERE expressions. The content is generated at runtime from the CodeUnitRegistry; run the command to see the current field list.

**Examples:**

Copy code

```
# Show WHERE clause reference
scai code where
```

---

#### scai code find

Find code units from project’s Code Unit Registry.

Copy code

```
scai code find [OPTIONS]
```

**Prerequisites:**

- A migration project initialized with ‘scai init’
- An initialized Code Unit Registry (generated after ‘scai code convert’)

**Behavior:**

- Reads code unit information from the Code Unit Registry
- Displays code units in a table with Id, Fully Qualified Name, and Object Type
- Results are limited to 100 by default; use –no-limit to show all
- Can be filtered using a SQL-like WHERE clause

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--where <WHERE>` | SQL-like WHERE clause to filter objects to find. Run ‘scai code where’ for syntax reference. | No |  |
| `--no-limit` | Disables the limit on the number of objects to display. By default, the number of objects is limited to 100. | No | False |

Expand

Show lessSee more

**Output:** Console output shows code unit information in a table format.

**Examples:**

Copy code

```
# Find all code units
scai code find

# Find code units with a specific name
scai code find --where "source.name = 'my_table'"

# Find all code units without limit
scai code find --no-limit
```

---

#### scai code resync

Re-scan modified converted files and update issue metadata in the Code Unit Registry.

Copy code

```
scai code resync
```

**Prerequisites:**

- A migration project initialized with ‘scai init’
- Code converted with ‘scai code convert’

**Behavior:**

- Detects code units whose converted files have been modified
- Re-scans each modified file for SnowConvert issue codes (EWI, FDM, OOS, PRF)
- Updates the issue metadata in the registry

**Output:** Console output shows the number of modified files resynced

**Examples:**

Copy code

```
# Resync modified converted files
scai code resync
```

---

### scai data

Data operations: migrate, validate, worker, orchestrator, doctor, migrate-schema

#### scai data migrate

##### scai data migrate start

Migrate data from the source system into a Snowflake account.

Copy code

```
scai data migrate start [--config <DATA_MIGRATION_CONFIG_PATH>] [-c <CONNECTION>] [OPTIONS]
```

**Prerequisites:**

- Data migration configuration file (YAML); if –config is omitted, an ephemeral default config is auto-generated under the OS temp directory with a unique per-run affinity
- Snowflake connection with appropriate privileges

**Behavior:**

- Reads the migration configuration and runs the data migration workflow
- When –config is omitted, the generated workflow config is written to the OS temp directory and deleted when the run finishes
- Waits for the workflow to finish, and exits with a failure when the finished workflow has failed partitions or tables that were never preprocessed. See [Exit status for a finished workflow](#exit-status-for-a-finished-workflow).
- Fails with error DMG0083 when the local orchestrator exits, or when the workflow stays pending for 10 minutes. The error shows the last lines of the orchestrator’s output and the path of its log. To let a workflow stay pending longer, set the `SCAI_WORKFLOW_PENDING_TIMEOUT_MINUTES` environment variable to the limit in minutes (`0` turns the limit off), then run the command again.

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--config` | Path to the YAML configuration file. If omitted, an ephemeral default config is auto-generated under the OS temp directory with a unique per-run affinity and deleted when the run finishes. | No | .scai/config/data-migration-config.yaml |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |  |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |  |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |  |

Expand

Show lessSee more

**Output:** Returns a WORKFLOW\_ID for tracking progress

**Exit status for a finished workflow:**

| Workflow result | Exit status |
| --- | --- |
| Finished, every table preprocessed, no failed partition | Success |
| Finished with one or more failed partitions, or with tables that were never preprocessed | Failure. The error lists the counts, for example `2 partition(s) failed, 1 table(s) were not preprocessed`. With `--json`, the error details carry the workflow name so you can read each table’s outcome. |
| Finished without any table, because another active workflow already owns every configured table | Success, with the warning `WORKFLOW_FINISHED_WITH_NO_TABLES`. Run the command again after that workflow finishes. |

Expand

Show lessSee more

The same rule applies to `scai data migrate create-workflow --watch`. `scai data migrate status` reports failed partitions but doesn’t exit with a failure for them.

**Examples:**

Copy code

```
# Start migration with default config
scai data migrate start --connection my-snowflake

# Start migration with custom config
scai data migrate start --config my-data-migration-config.yaml --connection my-snowflake
```

---

##### scai data migrate create-workflow

Create a cloud data migration workflow in Snowflake.

Copy code

```
scai data migrate create-workflow [--config <DATA_MIGRATION_CONFIG_PATH>] [-c <CONNECTION>] [OPTIONS]
```

**Prerequisites:**

- Data migration configuration file (YAML); if –config is omitted, defaults to .scai/config/data-migration-config.yaml
- Orchestrator setup completed (run ‘scai data orchestrator setup’ first)
- Snowflake connection with appropriate privileges

**Behavior:**

- Validates the configuration and creates a Data Migration workflow in Snowflake
- By default, returns immediately after creating the workflow
- Use -w|–watch to wait for the workflow to complete

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--config` | Path to the YAML configuration file. If omitted, defaults to .scai/config/data-migration-config.yaml. | No | .scai/config/data-migration-config.yaml |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |  |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |  |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |  |
| `-w, --watch` | Wait for the workflow to complete. A finished workflow with failed partitions or tables that were never preprocessed exits with a failure. See [Exit status for a finished workflow](#exit-status-for-a-finished-workflow). | No | False |

Expand

Show lessSee more

**Output:** Returns a WORKFLOW\_ID for tracking progress

**Examples:**

Copy code

```
# Create a cloud workflow (default config)
scai data migrate create-workflow --connection my-snowflake

# Create a cloud workflow with custom config
scai data migrate create-workflow --config my-data-migration-config.yaml --connection my-snowflake

# Create workflow and wait for completion
scai data migrate create-workflow --connection my-snowflake --watch
```

---

##### scai data migrate status

Check the status of a Cloud Data Migration workflow.

Copy code

```
scai data migrate status [WORKFLOW_ID] [OPTIONS]
```

**Prerequisites:**

- A workflow started with ‘scai data migrate start’ or ‘scai data migrate create-workflow’
- Snowflake connection with access to the workflow

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `-c, --connection <CONNECTION>` | The Snowflake connection name to use. | No |  |
| `-w, --watch` | Display progress and poll for updates until workflow completes. | No | False |

Expand

Show lessSee more

**Output:** Progress bars for table preprocessing and partition processing. Error details if workflow failed.

The command reports failed partitions, but it doesn’t exit with a failure for them. To fail a script on failed partitions, run `scai data migrate start` or `scai data migrate create-workflow --watch`. See [Exit status for a finished workflow](#exit-status-for-a-finished-workflow).

**Examples:**

Copy code

```
# Check workflow status
scai data migrate status DATA_MIGRATION_WORKFLOW_xx_yy_zz

# Watch workflow progress
scai data migrate status DATA_MIGRATION_WORKFLOW_xx_yy_zz --watch
```

---

##### scai data migrate list

List all Cloud Data Migration workflows.

Copy code

```
scai data migrate list [OPTIONS]
```

**Prerequisites:**

- Snowflake connection with access to the SNOWCONVERT\_AI database

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `-c, --connection <CONNECTION>` | The Snowflake connection name to use. | No |  |
| `-s, --status <STATUS>` | Filter workflows by status (pending, initializing, running, finished, failed). | No |  |
| `--limit <LIMIT>` | Maximum number of workflows to display. | No | 20 |

Expand

Show lessSee more

**Output:** A table with workflow name, status, creation time, end time, and error message.

**Examples:**

Copy code

```
# List all migration workflows
scai data migrate list

# Filter by status
scai data migrate list --status running

# Use a specific connection
scai data migrate list --connection my-snowflake
```

---

##### scai data migrate generate-config

Generate a YAML configuration file for data migration.

Copy code

```
scai data migrate generate-config [--where <WHERE>] [-o <OUTPUT_PATH>] [--affinity <AFFINITY>] [--target-database <TARGET_DATABASE>] [--target-schema <TARGET_SCHEMA>] [--sync-strategy <STRATEGY>] [--extraction-strategy <STRATEGY>] [--object-store <STORE>] [--iceberg] [-y]
```

**Prerequisites:**

- A migration project initialized with ‘scai init’
- Code added and converted (‘scai code add’ and ‘scai code convert’)
- Outside a project: `--source-language` and a source connection, so the command can list the source tables

**Behavior:**

- Resolves source and target table names from the Code Unit Registry
- Outside a project, with `--source-language`, connects to the source database, lists its tables, and writes a prefilled config. Without a project and without `--source-language`, writes a template of `<PLACEHOLDER>` values. Inside a project, `--source-language` is an error.
- Generates a YAML config for ‘scai data migrate start’ (–config optional; defaults to .scai/config/data-migration-config.yaml)
- Sets synchronization strategy to ‘none’ and extraction strategy to ‘regular’ unless you pass `--sync-strategy` or `--extraction-strategy`
- With `--extraction-strategy`, writes `externalStage` as `<EXTERNAL_STAGE>`. Bucket, role, stage, prefix, and credential fields are placeholders to fill in before `create-workflow`.
- With `--iceberg`, writes an Apache Iceberg™ block for every table. `icebergSpec`, `storageMode`, `loadMode`, `externalVolume`, `baseLocationPrefix`, and `externalStage` are placeholders. See [Iceberg configuration](/migrations/aim-for-datawarehouses/manual-migration/data-migration-configuration-reference#iceberg-configuration-targeticebergconfig).

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `-l, --source-language <SOURCE_LANGUAGE>` | Source dialect, for example `sqlserver`, `redshift`, `teradata`, `oracle`, `postgresql`, or `bigquery`. Use it outside a project to read the table list from the source database. Inside a project it’s an error, because tables come from the Code Unit Registry. Requires `--source-connection` or a default source connection for the dialect. | No |  |
| `-s, --source-connection <SOURCE_CONNECTION>` | Source connection to read the table list from (managed with `scai connection`). Uses the default source connection for the dialect when omitted. Requires `--source-language`. | No |  |
| `--where <WHERE>` | SQL-like WHERE clause to filter tables from the Code Unit Registry. Run ‘scai code where’ for syntax reference. | No |  |
| `-o, --output` | Output file path for the generated YAML configuration. Defaults to .scai/config/data-migration-config.yaml. | No | .scai/config/data-migration-config.yaml |
| `--affinity` | Affinity tag written to the workflow YAML. Matching Workers pick up the workflow’s tasks. See [Affinity](/migrations/aim-for-datawarehouses/manual-migration/data-migration-configuration-reference#affinity). | No | [Project default affinity](/migrations/aim-for-datawarehouses/manual-migration/data-migration-configuration-reference#project-default-affinity) |
| `--sync-strategy <STRATEGY>` | Synchronization strategy for every table: `none` (one full load) or `full-replace` (deletes the target partition before loading, so a re-run overwrites instead of appending). | No | `none` |
| `--extraction-strategy <STRATEGY>` | Extraction strategy for every table. Omit it, or pass `regular`, to keep the default. Other values: `unload` (Redshift, S3), `export_data` (BigQuery, Google Cloud Storage), `cet_as` (SQL Server and Azure Synapse, Azure), `write_nos` (Teradata; requires `--object-store`), `dbms_cloud` (Oracle), `cloud_direct` (requires `--object-store`), and `prestaged` (any source, native target tables only), which loads Parquet files already behind the stage, with no extraction. | No | `regular` |
| `--object-store <STORE>` | Object store for `cloud_direct` or `write_nos`: `s3`, `gcs`, or `azure`. For `cloud_direct`, writes a `[connections.target.s3]`, `[connections.target.gcs]`, or `[connections.target.blob]` section with placeholders. For `write_nos`, sets `write_nos_location_scheme` to `/s3/`, `/gs/`, or `/az/`. `unload`, `export_data`, and `cet_as` imply their store and don’t take this option. | No |  |
| `--export-data-gcs-bucket <BUCKET>` | BigQuery only. Google Cloud Storage bucket, without `gs://`, that `EXPORT DATA` writes to. Written as `exportDataGcsBucket`, which `scai data migrate start` copies into the Worker config. `extraction.externalStage` must point at the same bucket. | No |  |
| `--export-data-gcs-prefix <PREFIX>` | BigQuery only. Path inside `--export-data-gcs-bucket` that `EXPORT DATA` writes under. Written as `exportDataGcsPrefix`. | No |  |
| `-d, --target-database <TARGET_DATABASE>` | Target database for every table, replacing the database names recorded in the Code Unit Registry. Use it when the deploy target database differs. | No |  |
| `--target-schema <TARGET_SCHEMA>` | Target schema for every table, replacing the schema names recorded in the Code Unit Registry. Use it when the deploy target schema differs, for example when SQL Server keeps the source `dbo` schema. | No |  |
| `--database-bindings <PATH_OR_NAME>` | A `database-bindings.yaml` file written by a bindable-format conversion, or a name listed under `database_bindings` in `.scai/config/project.local.yml`. Resolves each table’s target database from its `snow:` section and its source database from its `source:` section. `--target-database` overrides the target half. | No |  |
| `--iceberg` | Target Snowflake-managed Iceberg tables instead of native tables. SQL Server, Redshift, Teradata, Azure Synapse, BigQuery, and PostgreSQL sources only. PostgreSQL accepts only `cloud_direct`, `icebergSpec` v2 with `storageMode` `compatible`, and `loadMode` `ADD_FILES_COPY`. Requires a cloud `--extraction-strategy`; `regular` is rejected. | No | False |
| `-y, --yes` | Skip the confirmation prompt. | No | False |

Expand

Show lessSee more

**Output:** A YAML file (default: .scai/config/data-migration-config.yaml) with source/target table mappings.

**Examples:**

Copy code

```
# Generate config for all tables
scai data migrate generate-config

# Filter tables by schema
scai data migrate generate-config --where "source.schema = 'public'"

# Custom output path
scai data migrate generate-config -o my-config.yaml

# Set workflow affinity
scai data migrate generate-config --affinity my-team

# Override the target database and schema
scai data migrate generate-config --target-database MY_DATABASE --target-schema MY_SCHEMA

# Stream extracts straight to Google Cloud Storage with cloud_direct
scai data migrate generate-config --extraction-strategy cloud_direct --object-store gcs

# Generate an Iceberg config for Redshift
scai data migrate generate-config --iceberg --extraction-strategy unload

# Generate an Iceberg config for BigQuery
scai data migrate generate-config --iceberg --extraction-strategy export_data

# Generate a config outside a project from a SQL Server source connection
scai data migrate generate-config --source-language sqlserver --source-connection my-sqlserver
```

---

##### scai data migrate pause

Pause a running data migration workflow.

Copy code

```
scai data migrate pause <WORKFLOW_NAME> [-c <CONNECTION>]
```

**Prerequisites:**

- An active workflow in ‘executing’ or ‘pending’ state
- Snowflake connection with appropriate privileges

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `<WORKFLOW_NAME>` | The name of the workflow to pause. | Yes |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |

Expand

Show lessSee more

**Output:** Confirmation that the workflow was paused.

**Examples:**

Copy code

```
# Pause a workflow
scai data migrate pause MY_WORKFLOW
```

---

##### scai data migrate resume

Resume a paused data migration workflow.

Copy code

```
scai data migrate resume <WORKFLOW_NAME> [-c <CONNECTION>]
```

**Prerequisites:**

- A workflow in ‘paused’ state
- Snowflake connection with appropriate privileges

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `<WORKFLOW_NAME>` | The name of the workflow to resume. | Yes |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |

Expand

Show lessSee more

**Output:** Confirmation that the workflow was resumed.

**Examples:**

Copy code

```
# Resume a paused workflow
scai data migrate resume MY_WORKFLOW
```

---

##### scai data migrate cancel

Cancel a data migration workflow.

Copy code

```
scai data migrate cancel <WORKFLOW_NAME> [-y] [-c <CONNECTION>]
```

**Prerequisites:**

- A workflow that is not yet completed or already cancelled
- Snowflake connection with appropriate privileges

**Behavior:**

- Prompts for confirmation unless -y is passed

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `<WORKFLOW_NAME>` | The name of the workflow to cancel. | Yes |
| `-y, --yes` | Skip the confirmation prompt. | No |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |

Expand

Show lessSee more

**Output:** Confirmation that the workflow was cancelled.

**Examples:**

Copy code

```
# Cancel a workflow (with prompt)
scai data migrate cancel MY_WORKFLOW

# Cancel a workflow (skip prompt)
scai data migrate cancel MY_WORKFLOW -y
```

---

#### scai data validate

##### scai data validate start

Validate data between source and Snowflake.

Copy code

```
scai data validate start [--config <DATA_VALIDATION_CONFIG_PATH>] [-c <CONNECTION>] [OPTIONS]
```

**Prerequisites:**

- Data validation configuration file (YAML); if –config is omitted, an ephemeral default config is auto-generated under the OS temp directory with a unique per-run affinity
- Snowflake connection with appropriate privileges

**Behavior:**

- Reads the validation configuration and runs the data validation workflow
- When –config is omitted, the generated workflow config is written to the OS temp directory and deleted when the run finishes

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--config` | Path to the YAML configuration file. If omitted, an ephemeral default config is auto-generated under the OS temp directory with a unique per-run affinity and deleted when the run finishes. | No | .scai/config/data-validation-config.yaml |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |  |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |  |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |  |

Expand

Show lessSee more

**Output:** Returns a WORKFLOW\_ID for tracking progress

**Examples:**

Copy code

```
# Start validation with default config
scai data validate start --connection my-snowflake

# Start validation with custom config
scai data validate start --config my-data-validation-config.yaml --connection my-snowflake
```

---

##### scai data validate create-workflow

Create a cloud data validation workflow in Snowflake.

Copy code

```
scai data validate create-workflow [--config <DATA_VALIDATION_CONFIG_PATH>] [-c <CONNECTION>] [OPTIONS]
```

**Prerequisites:**

- Data validation configuration file (YAML); if –config is omitted, defaults to .scai/config/data-validation-config.yaml
- Snowflake connection with appropriate privileges

**Behavior:**

- Validates the configuration and creates a Data Validation workflow in Snowflake
- By default, returns immediately after creating the workflow
- Use -w|–watch to wait for the workflow to complete

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--config` | Path to the YAML configuration file. If omitted, defaults to .scai/config/data-validation-config.yaml. | No | .scai/config/data-validation-config.yaml |
| `--custom-image` | Custom container image path to use instead of auto-resolving the latest. Format: /db/schema/repo/image\_name:tag | No |  |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |  |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |  |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |  |
| `-w, --watch` | Wait for the workflow to complete. | No | False |

Expand

Show lessSee more

**Output:** Returns a WORKFLOW\_ID for tracking progress

**Examples:**

Copy code

```
# Create a cloud validation workflow (default config)
scai data validate create-workflow --connection my-snowflake

# Create a cloud validation workflow with custom config
scai data validate create-workflow --config my-data-validation-config.yaml --connection my-snowflake

# Create workflow and wait for completion
scai data validate create-workflow --watch --connection my-snowflake
```

---

##### scai data validate status

Check the status of a Cloud Data Validation workflow.

Copy code

```
scai data validate status [WORKFLOW_NAME] [OPTIONS]
```

**Prerequisites:**

- A workflow started with ‘scai data validate start’ or ‘scai data validate create-workflow’
- Snowflake connection with access to the workflow

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `-c, --connection <CONNECTION>` | The Snowflake connection name to use. | No |  |
| `-w, --watch` | Display progress and poll for updates until workflow completes. | No | False |

Expand

Show lessSee more

**Output:** Per-table validation status showing schema, metrics, and row validation results.

**Examples:**

Copy code

```
# Check workflow status
scai data validate status DATA_VALIDATION_WORKFLOW_xx_yy_zz

# Watch workflow progress
scai data validate status DATA_VALIDATION_WORKFLOW_xx_yy_zz --watch
```

---

##### scai data validate list

List all Cloud Data Validation workflows.

Copy code

```
scai data validate list [OPTIONS]
```

**Prerequisites:**

- Snowflake connection with access to the SNOWCONVERT\_AI database

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `-c, --connection <CONNECTION>` | The Snowflake connection name to use. | No |  |
| `-s, --status <STATUS>` | Filter workflows by status (pending, initializing, running, finished, failed). | No |  |
| `--limit <LIMIT>` | Maximum number of workflows to display. | No | 20 |

Expand

Show lessSee more

**Output:** A table with workflow name, status, creation time, end time, and error message.

**Examples:**

Copy code

```
# List all validation workflows
scai data validate list

# Filter by status
scai data validate list --status failed

# Use a specific connection
scai data validate list --connection my-snowflake
```

---

##### scai data validate generate-config

Generate a YAML configuration file for data validation.

Copy code

```
scai data validate generate-config [--where <WHERE>] [-o <OUTPUT_PATH>] [--affinity <AFFINITY>]
```

**Prerequisites:**

- A migration project initialized with ‘scai init’
- Code added and converted (‘scai code add’ and ‘scai code convert’)

**Behavior:**

- Resolves source and target table names from the Code Unit Registry
- Generates a YAML config for ‘scai data validate start’ (–config optional; defaults to .scai/config/data-validation-config.yaml)

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--where <WHERE>` | SQL-like WHERE clause to filter tables from the Code Unit Registry. Run ‘scai code where’ for syntax reference. | No |  |
| `-o, --output` | Output file path for the generated YAML configuration. Defaults to .scai/config/data-validation-config.yaml. | No | .scai/config/data-validation-config.yaml |
| `--affinity` | Affinity tag written to the workflow YAML. Matching Workers pick up the workflow’s tasks. See [Affinity](/migrations/aim-for-datawarehouses/manual-migration/data-migration-configuration-reference#affinity). | No | [Project default affinity](/migrations/aim-for-datawarehouses/manual-migration/data-migration-configuration-reference#project-default-affinity) |

Expand

Show lessSee more

**Output:** A YAML file (default: .scai/config/data-validation-config.yaml) with source/target table mappings.

**Examples:**

Copy code

```
# Generate config for all tables
scai data validate generate-config

# Filter tables by schema
scai data validate generate-config --where "source.schema = 'public'"

# Custom output path
scai data validate generate-config -o my-config.yaml
```

---

##### scai data validate pause

Pause a running data validation workflow.

Copy code

```
scai data validate pause <WORKFLOW_NAME> [-c <CONNECTION>]
```

**Prerequisites:**

- An active workflow in ‘executing’ or ‘pending’ state
- Snowflake connection with appropriate privileges

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `<WORKFLOW_NAME>` | The name of the workflow to pause. | Yes |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |

Expand

Show lessSee more

**Output:** Confirmation that the workflow was paused.

**Examples:**

Copy code

```
# Pause a validation workflow
scai data validate pause MY_WORKFLOW
```

---

##### scai data validate resume

Resume a paused data validation workflow.

Copy code

```
scai data validate resume <WORKFLOW_NAME> [-c <CONNECTION>]
```

**Prerequisites:**

- A workflow in ‘paused’ state
- Snowflake connection with appropriate privileges

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `<WORKFLOW_NAME>` | The name of the workflow to resume. | Yes |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |

Expand

Show lessSee more

**Output:** Confirmation that the workflow was resumed.

**Examples:**

Copy code

```
# Resume a paused validation workflow
scai data validate resume MY_WORKFLOW
```

---

##### scai data validate cancel

Cancel a data validation workflow.

Copy code

```
scai data validate cancel <WORKFLOW_NAME> [-y] [-c <CONNECTION>]
```

**Prerequisites:**

- A workflow that is not yet completed or already cancelled
- Snowflake connection with appropriate privileges

**Behavior:**

- Prompts for confirmation unless -y is passed

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `<WORKFLOW_NAME>` | The name of the workflow to cancel. | Yes |
| `-y, --yes` | Skip the confirmation prompt. | No |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |

Expand

Show lessSee more

**Output:** Confirmation that the workflow was cancelled.

**Examples:**

Copy code

```
# Cancel a workflow (with prompt)
scai data validate cancel MY_WORKFLOW

# Cancel a workflow (skip prompt)
scai data validate cancel MY_WORKFLOW -y
```

---

##### scai data validate revalidate

Create a child workflow that retries failed validation work from a finished or failed parent workflow.

Copy code

```
scai data validate revalidate <WORKFLOW_NAME> [--recheck-schema] [-c <CONNECTION>]
```

**Prerequisites:**

- A finished or failed data validation workflow
- Snowflake connection with appropriate privileges
- A running Orchestrator
- A running Worker for external-source validation

**Behavior:**

- Reuses existing `PARTITION_METADATA` by default and re-runs only failing L2 or L3 partitions
- Skips schema re-checks by default
- Runs the full pipeline for schema-failed tables when `--recheck-schema` is set

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `<WORKFLOW_NAME>` | Name of the finished or failed parent workflow. | Yes |
| `--recheck-schema` | Re-check schema and run the full pipeline for schema-failed tables. Required to retry a schema-only failure when all data partitions passed. | No |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use from `connections.toml`. Uses the default connection when omitted. | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Reuse partition metadata and retry failing L2/L3 work
scai data validate revalidate MY_WORKFLOW

# Re-check schema and run the full pipeline for schema-failed tables
scai data validate revalidate MY_WORKFLOW --recheck-schema
```

---

#### scai data worker

##### scai data worker setup

Create the Data Exchange Worker SPCS service on the specified compute pool.

Copy code

```
scai data worker setup --compute-pool <COMPUTE_POOL> [--connection <SNOWFLAKE_CONNECTION>] [--role <ROLE>] [--warehouse <WAREHOUSE>] [--source-connection <SOURCE_CONNECTION>] [--service-name <SERVICE_NAME>] [--affinity <AFFINITY>] [--skip-egress [--external-access-integration <NAME>] [--source-secret <SECRET_FQN>] | --dcp <PROXY_NAME>] [--resume-compute-pool] [--custom-image <IMAGE>] [-y]
```

**Prerequisites:**

- Snowflake compute pool created and accessible
- Snowflake connection with appropriate privileges

**Behavior:**

- Creates the DEW SPCS service if it does not exist (idempotent)
- Provisions source access for SQL Server, Azure Synapse, Teradata, Amazon Redshift, Oracle, and PostgreSQL source connections. A source connection for any other platform, such as BigQuery or IBM DB2, fails with `WorkerSetupUnsupportedSource`. A supported platform whose authentication can’t run on SPCS fails with `WorkerSourceConnectionUnsupportedAuth`.
- Waits for the service to reach a running state
- Fails fast when the compute pool is suspended. Pass `--resume-compute-pool` to resume the pool first.
- Creates the source secret, the egress network rule, and the external access integration. With `--skip-egress`, setup creates none of them and uses objects that already exist under the derived names. See [Network access objects](/migrations/aim-for-datawarehouses/manual-migration/manual-spcs-worker-setup#network-access-objects).
- For a SQL Server Windows connection that sets `kerberos_principal`, mounts the existing `DEW_KERBEROS_KEYTAB` and `DEW_KERBEROS_KRB5_CONF` secrets and doesn’t create a SQL password secret. Create those secrets before setup. See [Windows authentication](/migrations/aim-for-datawarehouses/data-migration-validation/migrate-sql-server#windows-authentication).
- With `--dcp <PROXY_NAME>`, reaches the source through that Data Connectivity Proxy, creating or reusing the proxy. The source host isn’t placed on the direct egress rule. Mutually exclusive with `--skip-egress`: passing both fails before any object is created.
- `<PROXY_NAME>` is an unquoted Snowflake identifier. The CLI stores it in uppercase. A quoted or invalid name fails before any object is created. The source host must be a DNS name. An IP address fails before any object is created.
- `--dcp` applies only when the Worker service is created. If the service already exists and `--yes` is omitted, setup doesn’t attach the tunnel. It warns that `--dcp` applies only when the Worker is created, and tells you to run the command again with `--yes`. `--yes` drops and recreates the service from the CLI specification, including the tunnel integrations. Integrations and the network rule that already match are left in place.
- Privileges, the agent command that setup prints, and the route check are on [Reach a private source with Data Connectivity Proxy](/migrations/aim-for-datawarehouses/data-migration-validation/deploy-workers#reach-a-private-source-with-data-connectivity-proxy).
- To run a Worker whose network rule doesn’t allow the driver download hosts, deploy a custom image with the driver installed, with `--custom-image` and `--skip-egress`. See [Running a Worker without driver downloads](/migrations/aim-for-datawarehouses/data-migration-validation/deploy-workers-custom-image).

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-p, --compute-pool` | Name of the compute pool on which the Data Exchange Worker service will run. | Yes |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |
| `--custom-image` | Custom container image path to use instead of auto-resolving the latest. Format: /db/schema/repo/image\_name:tag | No |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name of the source database connection the Worker reads from (managed with `scai connection`). Uses the default source connection if not specified. | No |
| `--skip-egress` | Don’t create the source secret, network rule, or external access integration. Setup assumes they already exist, with the derived names unless you pass `--external-access-integration` and `--source-secret`. The derived names are `SNOWCONVERT_AI.PUBLIC.<SOURCE>_SECRET`, `SNOWCONVERT_AI.PUBLIC.<SOURCE>_EGRESS_RULE`, and `SCAI_EAI_<SOURCE>_SNOWCONVERT_AI`. A custom `--service-name` prefixes `<SOURCE>` with `<SERVICE>_`. Mutually exclusive with `--dcp`. | No |
| `--external-access-integration <NAME>` | With `--skip-egress`, an existing external access integration to attach to the Worker instead of the derived name. It must allow egress to the source host and port and any driver download hosts the Worker uses, and list the source secret in `ALLOWED_AUTHENTICATION_SECRETS`. Unquoted identifier. | No |
| `--source-secret <SECRET_FQN>` | With `--skip-egress`, an existing source secret to mount instead of the derived name, as `DATABASE.SCHEMA.NAME`. It must be `TYPE = PASSWORD` with the source login’s user name and password, readable by the setup role. Unquoted identifiers. | No |
| `--dcp <PROXY_NAME>` | Reach the source through the named Data Connectivity Proxy tunnel, creating or reusing that proxy. Mutually exclusive with `--skip-egress`. | No |
| `--affinity <AFFINITY>` | Affinity written to the service’s `AGENT_AFFINITY`. Only workflows with a matching affinity are picked up. Supports `*` wildcards (for example `team-*`). Defaults to the [project default affinity](/migrations/aim-for-datawarehouses/manual-migration/data-migration-configuration-reference#project-default-affinity). | No |
| `--service-name <SERVICE_NAME>` | Name of the Worker SPCS service, so multiple Workers can coexist in one account. Sanitized to a safe SQL identifier and uppercased. Defaults to `DATA_EXCHANGE_WORKER_SERVICE`. A name other than the default prefixes the derived secret, network rule, and integration names with that name and an underscore. Because those names don’t collide, a distinct `--service-name` is what lets several Workers for the same source dialect run side by side, for example one per source server, each with its own `--source-connection` and `--affinity`. See [Affinity](/migrations/aim-for-datawarehouses/manual-migration/data-migration-configuration-reference#affinity). | No |
| `--resume-compute-pool` | Resume the compute pool before setting up the service if it’s suspended. Without it, a suspended pool fails setup. | No |
| `-y, --yes` | Skip the confirmation prompt. On an existing service, drops and re-creates it. Without it, a re-run doesn’t change the deployed service’s affinity, source, or Data Connectivity Proxy attachment. | No |

Expand

Show lessSee more

**Output:** Status messages indicating progress of each setup step.

**Examples:**

Copy code

```
# Set up DEW service with default connection
scai data worker setup --compute-pool MY_COMPUTE_POOL

# Set up with a specific role
scai data worker setup --compute-pool MY_COMPUTE_POOL --role MY_ROLE

# Set up, resuming the pool if suspended
scai data worker setup --compute-pool MY_COMPUTE_POOL --resume-compute-pool

# Two Workers for two SQL Server sources, each routed by affinity
scai data worker setup --compute-pool MY_COMPUTE_POOL --source-connection sql-east --service-name SQL_EAST_WORKER --affinity sql-east
scai data worker setup --compute-pool MY_COMPUTE_POOL --source-connection sql-west --service-name SQL_WEST_WORKER --affinity sql-west

# Reach a private source through a Data Connectivity Proxy
scai data worker setup --compute-pool MY_COMPUTE_POOL --source-connection my-source --dcp MY_PROXY

# Run a custom image with the driver installed, on network objects you created
scai data worker setup --compute-pool MY_COMPUTE_POOL --source-connection my-teradata --custom-image /my_db/my_schema/my_repo/teradata-worker:v1 --skip-egress --external-access-integration MY_TD_EAI --source-secret MY_DB.MY_SCHEMA.MY_TD_SECRET
```

---

##### scai data worker start

Resume the Data Exchange Worker SPCS service, or run the local worker process when –local is passed.

Copy code

```
scai data worker start [--local <CONFIG_FILE> [--detach]] [-c <CONNECTION>] [--role <ROLE>] [--warehouse <WAREHOUSE>] [--service-name <SERVICE_NAME>] [--resume-compute-pool]
```

**Prerequisites:**

- DEW service previously bootstrapped with ‘scai data worker setup’ (cloud mode)
- Python 3.11 or higher installed (local mode)
- A valid data exchange agent configuration file (local mode). Generate one with `scai data worker generate-config`.

**Behavior:**

- Default (cloud): issues ALTER SERVICE … RESUME on the DEW SPCS service named by `--service-name`
- –local: starts the data exchange agent as a foreground process using the provided CONFIG\_FILE
- –local –detach: starts it in the background and returns once every worker thread is polling for tasks. Exits with a failure and the end of its log if the process exits, or if `--ready-timeout` runs out first.
- Fails fast if the service’s compute pool is suspended. Pass `--resume-compute-pool` to resume it first.

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--local` | Run the data exchange worker as a local process (requires a DEW config file) instead of resuming the SPCS service. | No | False |
| `--detach` | With `--local`: start the Worker in the background and return once it reports ready. Stop it with `scai data worker stop --local`. | No | False |
| `--ready-timeout <SECONDS>` | With `--detach`: how long to wait for the process to report ready before stopping it and failing. | No | 120 |
| `--skip-doctor` | With `--local`: skip the doctor checks that run first. Use it only right after a `scai data doctor` run that passed. | No | False |
| `--local-results-directory <PATH>` | With `--local`: directory where the local Worker writes result data. | No | ~/.data\_exchange\_agent/result\_data |
| `--service-name <SERVICE_NAME>` | Name of the Worker SPCS service to resume, as passed to `scai data worker setup --service-name`. Sanitized to a safe SQL identifier and uppercased. | No | `DATA_EXCHANGE_WORKER_SERVICE` |
| `--resume-compute-pool` | Resume the compute pool before resuming the service if it’s suspended. Without it, a suspended pool fails the resume. | No | False |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |  |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |  |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |  |

Expand

Show lessSee more

**Output:** Status message (cloud) or real-time agent output (local mode).

**Examples:**

Copy code

```
# Resume cloud DEW service
scai data worker start

# Resume a named Worker service
scai data worker start --service-name SQL_EAST_WORKER

# Resume with a specific role
scai data worker start --role MY_ROLE

# Resume, resuming the pool if suspended
scai data worker start --resume-compute-pool

# Run local worker with config
scai data worker start --local my-agent-config.toml

# Start a local worker in the background, returning once it's ready
scai data worker start --local my-agent-config.toml --detach
```

---

##### scai data worker generate-config

Generate a TOML configuration template for the local Data Exchange Worker.

Copy code

```
scai data worker generate-config [PATH] [-c <CONNECTION>] [--role <ROLE>] [--warehouse <WAREHOUSE>] [--affinity <AFFINITY>] [--local-results-directory <PATH>]
```

**Prerequisites:**

- Optionally, a configured Snowflake connection to pre-fill connection fields

**Behavior:**

- Writes a TOML template to the specified path (or ~/.snowflake/scai/dew\_configuration.toml by default)
- Pre-fills the Snowflake connection name when a connection is resolved; otherwise emits `<PLACEHOLDER>` tokens
- Fails if the output file already exists

**Output:** TOML configuration file ready to edit and pass to ‘scai data worker start –local’

| Option | Description | Required |
| --- | --- | --- |
| `[PATH]` | Output path for the generated configuration file (file or directory). Defaults to ~/.snowflake/scai/dew\_configuration.toml. | No |
| `-y, --yes` | Skip the confirmation prompt. | No |
| `--affinity` | Affinity tag written to the Worker TOML (`[application].affinity`). Can include `*` wildcards (for example `team-*`). Defaults to the [project default affinity](/migrations/aim-for-datawarehouses/manual-migration/data-migration-configuration-reference#project-default-affinity). See [Affinity](/migrations/aim-for-datawarehouses/manual-migration/data-migration-configuration-reference#affinity). | No |
| `--local-results-directory <PATH>` | Directory where the local Worker writes result data, written to the Worker TOML as `[application].local_results_directory`. Defaults to ~/.data\_exchange\_agent/result\_data. See [Local results directory](/migrations/aim-for-datawarehouses/manual-migration/data-migration-configuration-reference#local-results-directory). | No |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Generate config at the default path
scai data worker generate-config

# Generate config at a custom path
scai data worker generate-config /tmp/my-dew.toml

# Generate config with a specific connection
scai data worker generate-config -c my-snowflake
```

---

##### scai data worker stop

Suspend or drop the Data Exchange Worker SPCS service, or stop a local Worker.

Copy code

```
scai data worker stop [--local [CONFIG_FILE] [--exit-timeout <SECONDS>]] [--connection <SNOWFLAKE_CONNECTION>] [--role <ROLE>] [--warehouse <WAREHOUSE>] [--service-name <SERVICE_NAME>] [--drop]
```

**Prerequisites:**

- Snowflake connection with appropriate privileges (cloud path only)

**Behavior:**

- By default, suspends the DEW service named by `--service-name` (can be resumed later)
- Use –drop to permanently remove the service
- With `--local`, sends a graceful stop signal (SIGTERM on macOS and Linux) to the local Worker started with the same CONFIG\_FILE, or with the project default when you omit it. Waits up to `--exit-timeout` seconds for it to exit and removes its PID file. A Worker still running after the wait fails with `DMG0075` and its PID, and its PID file is kept so another stop can find it.

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--local` | Stop the local Worker process instead of the SPCS service. Pass the same `[CONFIG_FILE]` used to start it, or omit it to use the project default. | No | False |
| `--exit-timeout <SECONDS>` | With `--local`: how long to wait for the process to exit after the stop signal before failing. | No | 30 |
| `--drop` | Drop the service instead of suspending it. Suspending is the default behavior. | No | False |
| `--service-name <SERVICE_NAME>` | Name of the Worker SPCS service to suspend or drop, as passed to `scai data worker setup --service-name`. Sanitized to a safe SQL identifier and uppercased. | No | `DATA_EXCHANGE_WORKER_SERVICE` |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |  |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |  |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |  |

Expand

Show lessSee more

**Output:** Status message indicating whether the service was suspended, dropped, or the local Worker stopped.

**Examples:**

Copy code

```
# Suspend the DEW service
scai data worker stop

# Suspend a named Worker service
scai data worker stop --service-name SQL_EAST_WORKER

# Suspend with a specific role
scai data worker stop --role MY_ROLE

# Drop the DEW service permanently
scai data worker stop --drop

# Stop a local worker (project default config)
scai data worker stop --local
```

---

##### scai data worker update

Drop and re-create the deployed Data Exchange Worker so it picks up the image version pinned by this `scai` release. Keeps the existing source specification, affinity, and external access integrations.

Copy code

```
scai data worker update [--connection <SNOWFLAKE_CONNECTION>] [--role <ROLE>] [--warehouse <WAREHOUSE>] [--service-name <SERVICE_NAME>] [--custom-image <IMAGE>] [--force] [--yes]
```

**Prerequisites:**

- Service previously bootstrapped with ‘scai data worker setup’
- Snowflake connection with appropriate privileges

**Behavior:**

- Reads the deployed service’s compute pool, so `--compute-pool` isn’t needed
- Succeeds without changes when the service already runs the pinned version
- When an update is available, drops and re-creates the service from the deployed specification, which briefly interrupts it
- Prompts before interrupting a running service, and before a downgrade, a release-channel switch, or an image replacement whose version order can’t be determined, even when the service is suspended. Pass `--yes` for automation.
- Upgrades a suspended service on the same channel without a prompt
- Keeps the source configuration, affinity, external access integrations, and the deployed query warehouse, unless you pass `--warehouse`
- Runs when requested, even when global auto-update is turned off
- Resumes the deployed compute pool if it’s suspended
- If the Worker was set up with `--custom-image`:
  - An image built `FROM` a pinned Worker image is moved onto the new pinned image: `update` pushes it to your image repository as `<tag>-on-<version>` and deploys it. Your own layers are reused as they were built, not rebuilt, so `update` warns that anything they install against the base image’s system libraries, such as a driver, can break. If it does, rebuild your image `FROM` the new pinned image and deploy it with `--custom-image`.
  - An image that’s already on the new pinned image is reported as up to date.
  - Any other custom image is kept, and the update is skipped with a warning.
  - Pass `--custom-image <IMAGE>` to deploy a different image, or `--force` to replace the custom image with the pinned one.

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--custom-image <IMAGE>` | Custom container image to deploy instead of the pinned one. Without it, a service set up with `--custom-image` keeps that image. Format: /db/schema/repo/image\_name:tag | No |  |
| `--force` | Replace a custom image the service was set up with by the pinned image. Ignored with `--custom-image`, which deploys that image instead. | No | False |
| `--service-name <SERVICE_NAME>` | Name of the Worker SPCS service to update, as passed to `scai data worker setup --service-name`. Sanitized to a safe SQL identifier and uppercased. | No | `DATA_EXCHANGE_WORKER_SERVICE` |
| `-y, --yes` | Skip the confirmation prompt. | No | False |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |  |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |  |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |  |

Expand

Show lessSee more

**Output:** Status message indicating whether the service was upgraded or already current.

**Examples:**

Copy code

```
# Upgrade to the pinned image
scai data worker update

# Upgrade non-interactively
scai data worker update --yes

# Upgrade a named Worker
scai data worker update --service-name SQL_EAST_WORKER

# Deploy a different custom image
scai data worker update --custom-image /my_db/my_schema/my_repo/my_worker:v2

# Replace a custom image with the pinned image
scai data worker update --force
```

---

##### scai data worker list

List the Data Exchange Workers for the metadata database: the live local Workers and the deployed SPCS Workers.

Copy code

```
scai data worker list [-c <CONNECTION>] [--role <ROLE>] [--warehouse <WAREHOUSE>]
```

**Behavior:**

- Shows each Worker’s Location (`Local` or `SPCS`), Name, State, Affinity, and Version
- Reads local Workers from their on-disk markers. Reads SPCS Workers from the account when a Snowflake connection resolves; without one, lists local Workers only.
- With `--json`, also reports each local Worker’s source connection, config path, and metadata database

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |

Expand

Show lessSee more

**Output:** A table of local and SPCS Workers, or a message when none are found.

**Examples:**

Copy code

```
# List all workers
scai data worker list

# List workers for a specific connection
scai data worker list -c my-snowflake

# Machine-readable output
scai data worker list --json
```

---

##### scai data worker status

Report the current SPCS status of the Data Exchange Worker service, including recent container logs.

Copy code

```
scai data worker status [--log-lines [LINES]] [--watch [--poll-interval <SECONDS>]] [--connection <CONNECTION>] [--role <ROLE>] [--warehouse <WAREHOUSE>]
```

**Prerequisites:**

- DEW service previously bootstrapped with ‘scai data worker setup’
- Snowflake connection with read access to the service

**Behavior:**

- Prints the current service status (e.g. RUNNING, SUSPENDED, FAILED) and the last 20 log lines
- –log-lines controls how many log lines are shown (default 20)
- –watch tails the service forever, refreshing status and logs every –poll-interval seconds (default 5). Press Ctrl+C to stop.
- `--poll-interval <SECONDS>` overrides the watch polling cadence (minimum 1). Only valid together with –watch.

**Output:** Service status followed by recent container logs

| Option | Description | Required |
| --- | --- | --- |
| `-w, --watch` | Continuously poll service status and stream container logs. | No |
| `--log-lines [LINES]` | Number of log lines to fetch from the service container (default 20). Logs are always included in the status output. | No |
| `--poll-interval <SECONDS>` | Seconds between polls in –watch mode (default 5; minimum 1). Requires –watch. | No |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Show DEW service status and logs
scai data worker status

# Show last 200 log lines
scai data worker status --log-lines 200

# Watch status and stream logs (Ctrl+C to stop)
scai data worker status --watch

# Watch with a 2-second poll interval
scai data worker status --watch --poll-interval 2
```

---

#### scai data orchestrator

##### scai data orchestrator setup

Start the Data Migration Service on a compute pool and wait for infrastructure to be ready.

Copy code

```
scai data orchestrator setup --compute-pool <COMPUTE_POOL> [--connection <SNOWFLAKE_CONNECTION>] [--worker-service-name <SERVICE_NAME>] [--resume-compute-pool] [-y]
```

**Prerequisites:**

- Snowflake compute pool created and accessible
- Snowflake connection with appropriate privileges

**Behavior:**

- Creates the SNOWCONVERT\_AI.DATA\_MIGRATION schema if needed
- Starts the Data Migration Service on the specified compute pool
- Waits for the Data Migration Service to set up the objects in the SNOWCONVERT\_AI.DATA\_MIGRATION schema
- Fails fast if the compute pool is suspended. Pass `--resume-compute-pool` to resume it first.

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-p, --compute-pool` | Name of the compute pool that the Data Migration Service will run on. | Yes |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |
| `--custom-image` | Custom container image path to use instead of auto-resolving the latest. Format: /db/schema/repo/image\_name:tag | No |
| `--worker-service-name <SERVICE_NAME>` | Name of the Worker SPCS service that the Orchestrator suspends on idle shutdown. Takes one name, which must match the `--service-name` given to `scai data worker setup`. Sanitized to a safe SQL identifier and uppercased. Defaults to `DATA_EXCHANGE_WORKER_SERVICE`. Pass it again with `--yes` when you re-create an existing Orchestrator service. | No |
| `--resume-compute-pool` | Resume the compute pool before setting up the service if it’s suspended. Without it, a suspended pool fails setup. | No |
| `-y, --yes` | Skip the confirmation prompt. | No |

Expand

Show lessSee more

The command doesn’t set an Orchestrator affinity, so the Orchestrator claims workflows of every affinity. See [Orchestrator affinity](/migrations/aim-for-datawarehouses/manual-migration/data-migration-configuration-reference#orchestrator-affinity).

**Output:** Status messages indicating progress of each setup step.

**Examples:**

Copy code

```
# Set up with default connection
scai data orchestrator setup --compute-pool MY_COMPUTE_POOL

# Set up with specific connection
scai data orchestrator setup --compute-pool MY_COMPUTE_POOL --connection my-snowflake

# Set up with a specific warehouse
scai data orchestrator setup --compute-pool MY_COMPUTE_POOL --warehouse MY_WAREHOUSE
```

---

##### scai data orchestrator start

Resume the cloud Data Migration Service (SPCS), or run the orchestrator locally when –local is passed.

Copy code

```
scai data orchestrator start [--local] [--connection <SNOWFLAKE_CONNECTION>] [--role <ROLE>] [--warehouse <WAREHOUSE>]
```

**Prerequisites:**

- Service previously bootstrapped with ‘scai data orchestrator setup’
- Snowflake connection with appropriate privileges

**Behavior:**

- Default (cloud): issues ALTER SERVICE … RESUME on the Data Migration SPCS service
- –local: starts the orchestrator as a foreground process using the resolved Snowflake connection

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--local` | Run the orchestrator as a local process instead of resuming the SPCS service. | No | False |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |  |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |  |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |  |

Expand

Show lessSee more

**Output:** Status message indicating whether the service was resumed.

**Examples:**

Copy code

```
# Resume the cloud orchestrator
scai data orchestrator start

# Resume with a specific role
scai data orchestrator start --role MY_ROLE

# Run the orchestrator locally
scai data orchestrator start --local
```

---

##### scai data orchestrator stop

Suspend or drop the Data Migration Service.

Copy code

```
scai data orchestrator stop [--connection <SNOWFLAKE_CONNECTION>] [--role <ROLE>] [--warehouse <WAREHOUSE>] [--drop]
```

**Prerequisites:**

- Snowflake connection with appropriate privileges
- Orchestrator previously started with ‘scai data orchestrator setup’ or ‘scai data migrate start –start-service’

**Behavior:**

- By default, suspends the Data Migration Service (can be resumed later)
- Use –drop to permanently remove the service instead of suspending it

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--drop` | Drop the service instead of suspending it. Suspending is the default behavior. | No | False |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |  |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |  |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |  |

Expand

Show lessSee more

**Output:** Status message indicating whether the service was suspended or dropped.

**Examples:**

Copy code

```
# Suspend the orchestrator (default)
scai data orchestrator stop

# Suspend with a specific role
scai data orchestrator stop --role MY_ROLE

# Drop the orchestrator permanently
scai data orchestrator stop --drop
```

---

##### scai data orchestrator status

Report the current SPCS status of the Data Migration Orchestrator service, including recent container logs.

Copy code

```
scai data orchestrator status [--log-lines [LINES]] [--watch [--poll-interval <SECONDS>]] [--connection <CONNECTION>] [--role <ROLE>] [--warehouse <WAREHOUSE>]
```

**Prerequisites:**

- Orchestrator previously bootstrapped with ‘scai data orchestrator setup’
- Snowflake connection with read access to the service

**Behavior:**

- Prints the current service status (e.g. RUNNING, SUSPENDED, FAILED) and the last 20 log lines
- –log-lines controls how many log lines are shown (default 20)
- –watch tails the service forever, refreshing status and logs every –poll-interval seconds (default 5). Press Ctrl+C to stop.
- `--poll-interval <SECONDS>` overrides the watch polling cadence (minimum 1). Only valid together with –watch.

**Output:** Service status followed by recent container logs

| Option | Description | Required |
| --- | --- | --- |
| `-w, --watch` | Continuously poll service status and stream container logs. | No |
| `--log-lines [LINES]` | Number of log lines to fetch from the service container (default 20). Logs are always included in the status output. | No |
| `--poll-interval <SECONDS>` | Seconds between polls in –watch mode (default 5; minimum 1). Requires –watch. | No |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Show orchestrator status and logs
scai data orchestrator status

# Show last 200 log lines
scai data orchestrator status --log-lines 200

# Watch status and stream logs (Ctrl+C to stop)
scai data orchestrator status --watch

# Watch with a 2-second poll interval
scai data orchestrator status --watch --poll-interval 2
```

---

##### scai data orchestrator update

Drop and re-create the deployed Data Migration Service so it picks up the image version pinned by this `scai` release.

Copy code

```
scai data orchestrator update [--connection <SNOWFLAKE_CONNECTION>] [--role <ROLE>] [--warehouse <WAREHOUSE>] [--custom-image <IMAGE>] [--force] [--yes]
```

**Prerequisites:**

- Service previously bootstrapped with ‘scai data orchestrator setup’
- Snowflake connection with appropriate privileges

**Behavior:**

- Reads the deployed service’s compute pool, so `--compute-pool` isn’t needed
- Succeeds without changes when the service already runs the pinned version
- When an update is available, drops and re-creates the service, which briefly interrupts it
- Prompts before interrupting a running service, and before a downgrade, a release-channel switch, or an image replacement whose version order can’t be determined, even when the service is suspended. Pass `--yes` for automation.
- Upgrades a suspended service on the same channel without a prompt
- Keeps the deployed query warehouse unless you pass `--warehouse`
- Runs when requested, even when global auto-update is turned off
- Resumes the deployed compute pool if it’s suspended
- If the service was set up with `--custom-image`, it keeps that image: the update is skipped with a warning. Pass `--custom-image <IMAGE>` to deploy a different image, or `--force` to replace the custom image with the pinned one.

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--custom-image <IMAGE>` | Custom container image to deploy instead of the pinned one. Without it, a service set up with `--custom-image` keeps that image. Format: /db/schema/repo/image\_name:tag | No |  |
| `--force` | Replace a custom image the service was set up with by the pinned image. Ignored with `--custom-image`, which deploys that image instead. | No | False |
| `-y, --yes` | Skip the confirmation prompt. | No | False |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |  |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |  |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |  |

Expand

Show lessSee more

**Output:** Status message indicating whether the service was upgraded or already current.

**Examples:**

Copy code

```
# Upgrade to the pinned image
scai data orchestrator update

# Upgrade non-interactively
scai data orchestrator update --yes

# Upgrade with a specific connection
scai data orchestrator update --connection my-snowflake

# Replace a custom image with the pinned image
scai data orchestrator update --force
```

---

#### scai data doctor

Run health checks for a data migration or validation setup: Snowflake grants, DEW config, orchestrator connectivity, workflow config schema, and partition key feasibility.

Copy code

```
scai data doctor [OPTIONS]
```

**Behavior:**

- Snowflake grants check (CLI-side): verifies the resolved role has the privileges required for cloud data operations. Reports PASS/FAIL/WARN/SKIP.
- DEW health check: spawns the local DEW Python process and validates its configuration file (`--worker-config`, by default `.scai/config/dew_configuration.toml` under the project root, or the current directory outside a project).
- With `--spcs-mode`, runs the privilege checks for that deployment mode. `full-spcs` also skips the local Worker checks (RAM, CPU, disk, and Worker config), because the Worker doesn’t run on this machine. Run `scai data worker status` to inspect the deployed service instead.
- `full-local` and `hybrid` report a local Worker Python environment that didn’t build, or a Worker source connection that can’t be resolved, as a failure instead of a warning. `full-local` does the same for the Orchestrator’s Python environment. `--local-processes` sets which processes run on this machine and overrides what `--spcs-mode` implies.
- Orchestrator health check: spawns the local orchestrator Python process to verify Snowflake connectivity and (when –config is provided) the workflow YAML schema.
- Partition key feasibility (Phase 2.5): when a migration config is resolved, runs NULL-ratio and cardinality queries against the source database for every table that has columnNamesToPartitionBy configured.
- With –analyze-partition-keys: for tables with no configured partition column, suggests a candidate from the table’s primary key (via the Code Unit Registry) and probes it as well.
- Reports PASS, FAIL, WARN, or SKIP for each check across all sections.
- Does not create or modify any objects.
- Snowflake connection is optional; when omitted, Snowflake-side checks are skipped.
- Source connection is optional; when omitted, partition key feasibility probes emit Skipped rows.

**Sections:**

- Snowflake: target-side grants and privilege checks
- DEW: DEW config file validation and system resource checks
- Orchestrator: Snowflake connectivity and workflow config schema validation
- Partition key: NULL-ratio and cardinality feasibility for configured (and suggested) partition columns

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-c, --connection <CONNECTION>` | Snowflake connection name to use for target-side grant checks. Uses the project default when omitted. | No |
| `-s, --source-connection <SOURCE_CONNECTION>` | Source database connection name to use for partition key feasibility probes. Falls back to the project default source connection when omitted. | No |
| `--config <PATH>` | Path to the migration or validation workflow YAML file. Enables workflow config schema validation and (for migration configs) partition key feasibility checks. When –analyze-partition-keys is used without –config, defaults to the project’s standard migration config path. | No |
| `--analyze-partition-keys` | For tables in the migration config that have no columnNamesToPartitionBy configured, suggest a candidate column from the table’s primary key (via the Code Unit Registry) and run partition feasibility analysis (NULL ratio, cardinality) against the source database. Requires `-s, --source-connection` or a project default source connection. When `--config` is omitted, uses the project’s default migration config. | No |
| `--worker-config <PATH>` | Path to the Worker config (`dew_configuration.toml`) to check. Defaults to `.scai/config/dew_configuration.toml` under the project root, or the current directory outside a project. | No |
| `--spcs-mode <MODE>` | Run privilege checks for a deployment mode: `full-spcs` (Orchestrator and Worker both on SPCS), `hybrid` (Orchestrator on SPCS, Worker local), or `full-local` (both local; no SPCS required). When omitted, deployment-mode checks are skipped and the local Worker checks run. | No |
| `--local-processes <PROCESSES>` | Comma-separated list of the processes that run on this machine: `orchestrator`, `worker`, or both, or `none` when neither does. A listed process’s Python environment that didn’t build, or the Worker’s source connection that can’t be resolved, is reported as a failure instead of a warning. Runs no deployment-mode checks of its own. Overrides the placement that `--spcs-mode` implies: naming `worker` runs the local Worker checks even under `full-spcs`, and leaving it out skips them. | No |
| `--driver-path <DRIVER_PATH>` | Path to the source database driver (`.dll` or `.nupkg`). Required for Oracle and Teradata if not previously cached. | No |

Expand

Show lessSee more

**Output:** Per-check PASS/FAIL/WARN/SKIP results grouped by section, followed by system recommendations (e.g. suggested max\_threads based on available RAM and CPU cores).

**Examples:**

Copy code

```
# Run all health checks with default connections
scai data doctor

# Run with explicit Snowflake and source connections
scai data doctor --connection my-snowflake --source-connection my-sqlserver

# Include workflow config schema validation
scai data doctor --config data-migration-config.yaml

# Probe partition key feasibility for configured columns
scai data doctor --config data-migration-config.yaml --source-connection my-sqlserver

# Suggest and probe partition columns for tables with none configured (uses default config path)
scai data doctor --analyze-partition-keys --source-connection my-sqlserver

# Full check: explicit config, source connection, and partition key suggestion
scai data doctor --config data-migration-config.yaml --source-connection my-sqlserver --analyze-partition-keys

# Check privileges for an Orchestrator on SPCS with a local Worker
scai data doctor --spcs-mode hybrid --worker-config .scai/config/dew_configuration.toml

# Orchestrator on SPCS; only the Worker runs on this machine
scai data doctor --spcs-mode full-spcs --local-processes worker
```

---

#### scai data migrate-schema

Apply pending `DATA_MIGRATION` schema migrations without starting the Orchestrator, then exit.

Copy code

```
scai data migrate-schema [--connection <SNOWFLAKE_CONNECTION>] [--role <ROLE>] [--warehouse <WAREHOUSE>]
```

**Prerequisites:**

- Snowflake connection with privileges to create schemas and tables in the metadata database

**Behavior:**

- Runs the same tracker-gated schema migrations that the Orchestrator applies when it starts
- Creates `DATA_MIGRATION.WORKFLOW` and the related metadata objects when they’re missing
- Idempotent when the schema is already current
- Doesn’t start the Orchestrator process

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (from connections.toml). Uses default if not specified. | No |
| `--warehouse <WAREHOUSE>` | Warehouse to use. Overrides the value specified for the Snowflake connection. | No |
| `--role <ROLE>` | Role to use. Overrides the value specified for the Snowflake connection. | No |

Expand

Show lessSee more

**Output:** Success when the schema is ready. Exits with a failure if a migration fails.

**Examples:**

Copy code

```
# Apply schema with the default connection
scai data migrate-schema

# Apply schema with a named connection
scai data migrate-schema --connection my-snowflake
```

---

### scai assessment

Generate migration planning insights from source code and SnowConvert reports

#### scai assessment object-exclusion

Identify database objects that can be excluded from migration based on naming patterns.

Copy code

```
scai assessment object-exclusion --project-dir <PATH> [OPTIONS]
```

**Prerequisites:**

- SnowConvert output (registry JSON files or CSV reports)

**Categories analyzed:**

- Temporary/Staging - Work tables and intermediate data
- Deprecated/Legacy - Old/backup versions
- Testing - Test/demo objects
- Duplicates - Same object in multiple files
- Version conflicts - Multiple versions detected

**Output:** JSON file with detailed analysis results; console summary with statistics and recommendations; breakdown by schema and category

| Option | Description | Required |
| --- | --- | --- |
| `--project-dir <PATH>` | Path to SnowConvert project directory | No |
| `--csv-dir <PATH>` | Path to SnowConvert reports directory (CSV files) | No |
| `-o, --output-dir <PATH>` | Output directory for analysis results (default: current directory) | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Analyze project output
scai assessment object-exclusion --project-dir ./my-project

# Specify CSV reports directory explicitly
scai assessment object-exclusion --csv-dir ./output/converted/Reports

# Custom output directory
scai assessment object-exclusion --project-dir ./my-project -o ./analysis-results
```

---

#### scai assessment waves

Analyze code units and generate a wave deployment plan that groups them into ordered migration waves, ensuring each wave can be deployed before the next.

Copy code

```
scai assessment waves [OPTIONS]
```

**Prerequisites:**

- Must run inside a SCAI project

**Modes:**

- Default: leads with type-ordered waves (databases -> schemas -> tables -> views -> functions), then groups the rest by dependency.
- –no-category-waves: builds waves purely by dependency order; each wave may mix object types.

**Behavior:**

- Ordered list of waves, each containing objects safe to deploy together
- Summary of object counts, categories, and dependencies per wave
- Highlights of circular dependencies and top-connected objects
- List of missing code units (referenced but not found in the registry)
- Registry updated so each code unit records its assigned wave

**Output:** `<projectRoot>/assessment/waves_analysis_YYYYMMDD_HHMMSS.json`

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--min-size <N>` | Minimum target wave size (default: 40) | No | 40 |
| `--max-size <N>` | Maximum wave size (default: 80) | No | 80 |
| `--prioritize <PATTERN>` | Glob patterns for user-prioritized objects (repeatable) | No |  |
| `--no-category-waves` | Disable category-based waves (use pure dependency order) | No |  |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Generate waves with defaults
scai assessment waves

# Customise wave sizes
scai assessment waves --min-size 50 --max-size 100

# Prioritise matching objects
scai assessment waves --prioritize "*invoice*"

# Disable category waves
scai assessment waves --no-category-waves
```

---

### scai license

Install offline license for air-gapped environments

#### scai license install

Install an offline license for running conversions without online activation.

Copy code

```
scai license install -p <LICENSE_PATH>
```

**Prerequisites:**

- A valid offline license file (.lic) from Snowflake

**Behavior:**

- Validates the license file
- Installs it for use by conversion commands

**Use cases:**

- Running in air-gapped environments without internet
- CI/CD pipelines that can’t use online activation
- Environments with restricted network access

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-p, --path <LICENSE_PATH>` | Path to the license file to install | Yes |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Install license
scai license install --path /path/to/license.lic
```

---

### scai terms

Display the terms and conditions text. You must accept the terms before using most CLI commands.

Copy code

```
scai terms
```

**Behavior:**

- Displays the full terms and conditions text in a styled panel
- Does not prompt for acceptance; use ‘scai terms accept’ to accept

**Examples:**

Copy code

```
# View terms and conditions
scai terms
```

#### scai terms accept

Display terms and conditions and prompt for acceptance.

Copy code

```
scai terms accept
```

**Behavior:**

- Displays the full terms and conditions text
- Prompts: Do you accept the terms and conditions?
- Records acceptance to ~/.scai/license-agreement.json when accepted
- If already accepted, reports success without prompting

**Examples:**

Copy code

```
# Accept terms interactively
scai terms accept

# Accept via environment variable (CI/CD)
export SCAI_ACCEPT_TERMS=true
```

---

### scai settings

View and manage user-level CLI settings stored in ~/.snowflake/scai/settings.json.

Copy code

```
scai settings <list|get|set|unset> [...]
```

**Behavior:**

- Resolution order (precedence): SCAI\_\* environment variables, then ~/.snowflake/scai/settings.json, then built-in defaults from appsettings.json. When no layer supplies a value the source is reported as ‘unset’ (e.g. channel when no built-in is shipped).
- Writes are atomic: the file is replaced via a temp-file move so a partial write cannot leave invalid JSON on disk

#### scai settings list

List all settings, their resolved values, and sources.

Copy code

```
scai settings list [--json]
```

**Behavior:**

- Displays every known CLI setting with its currently resolved value and the source that produced it
- Surfaces active SCAI\_\* environment variable overrides explicitly
- Resolution order: SCAI\_\* env vars, then ~/.snowflake/scai/settings.json, then built-in defaults from appsettings.json. Source is reported as ‘unset’ when no layer supplies a value.

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `--json` | Emit the result as a structured JSON envelope (agent-friendly, stable schema). | No |

Expand

Show lessSee more

**Output:** Table with key, resolved value, and source for each setting. With –json, a structured envelope with a stable schema.

**Examples:**

Copy code

```
# List all settings
scai settings list

# Machine-readable output
scai settings list --json
```

---

#### scai settings get

Read a single setting’s resolved value and source.

Copy code

```
scai settings get <KEY> [--json]
```

**Behavior:**

- Reads the resolved value for KEY and reports the source that produced it
- Returns a non-zero exit code when KEY is unknown
- In –json mode emits a single-entry envelope with the same shape as ‘settings list’
- Resolution order: SCAI\_\* env vars, then ~/.snowflake/scai/settings.json, then built-in defaults from appsettings.json. Source is reported as ‘unset’ when no layer supplies a value.

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `<KEY>` | Setting key to read. | Yes |
| `--json` | Emit the result as a structured JSON envelope. | No |

Expand

Show lessSee more

**Output:** Bare resolved value (pipe-friendly), or a single-entry JSON envelope when –json is set.

**Examples:**

Copy code

```
# Read the update channel
scai settings get channel

# Read auto-update preference
scai settings get autoUpdate
```

---

#### scai settings set

Set one or more settings atomically (validate-then-write).

Copy code

```
scai settings set <KEY=VALUE> [<KEY=VALUE>...] [--json]
```

**Behavior:**

- All KEY=VALUE pairs are validated before any write
- If any pair is invalid, no changes are persisted (validate-then-mutate guarantee)
- Each KEY may appear at most once per invocation
- The file is written via a single atomic replace
- SCAI\_\* environment variables override the file, so a successful ‘set’ may not change the resolved value for the current process

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `<KEY=VALUE>` | One or more ‘key=value’ assignments to apply atomically. Each key may appear at most once. | Yes |
| `--json` | Emit the result as a structured JSON envelope. | No |

Expand

Show lessSee more

**Output:** Per-key change report (Updated, Already set). With –json, a structured envelope listing requested, applied, and no-op changes.

**Examples:**

Copy code

```
# Switch to the preview channel
scai settings set channel=preview

# Disable auto-update
scai settings set autoUpdate=false

# Set both atomically
scai settings set channel=stable autoUpdate=true
```

---

#### scai settings unset

Clear one or more settings from the file.

Copy code

```
scai settings unset <KEY> [<KEY>...] [--json]
```

**Behavior:**

- All keys are validated before any write
- Unknown keys fail the whole batch and the file is left untouched
- Already-absent keys are reported as no-ops and skip the write
- Each KEY may appear at most once per invocation
- Built-in defaults take effect once a value is cleared, unless an SCAI\_\* environment variable is also set
- Surfaces active SCAI\_\* overrides so the resolved value is never a surprise

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `<KEY>` | One or more setting keys to clear from the file atomically. Each key may appear at most once. | Yes |
| `--json` | Emit the result as a structured JSON envelope. | No |

Expand

Show lessSee more

**Output:** Per-key clear report (Cleared, was not set). With –json, a structured envelope listing requested, applied, and no-op clears.

**Examples:**

Copy code

```
# Clear the channel override
scai settings unset channel

# Clear both settings
scai settings unset channel autoUpdate
```

---

### scai update

Force an immediate self-update on the current channel.

Copy code

```
scai update [VERSION] [--channel <CHANNEL>] [--reinstall-python-env]
```

**Behavior:**

- Checks the configured channel for the latest published version
- Downloads, verifies, and installs the archive for user-local installs
- Prints the resolved channel before running
- With `--channel`, updates from that channel and, after a successful update, saves it as the `channel` setting so later auto-updates stay on it. Setting `SCAI_CHANNEL` for the command (for example, `SCAI_CHANNEL=preview scai update`) does the same. Nothing is saved when you have no saved channel and no `SCAI_CHANNEL` set and the requested channel is the one the installed build was released on
- Later auto-updates still follow `SCAI_CHANNEL` when it is set; scai prints a warning when it would override the channel you just saved
- With `--reinstall-python-env`, after a successful CLI update, rebuilds the local Python environments that the `scai data` commands use, even when they already match the pinned versions

**Channel resolution (precedence):**

- `--channel` option (this command only)
- SCAI\_CHANNEL environment variable
- Channel saved in the scai settings file
- Built-in channel from the installed binary

**Requirements:**

- User-local install (system-level installs must update via their package manager)
- Network access to the update channel

| Option | Description | Required |
| --- | --- | --- |
| `[VERSION]` | Specific version to install (e.g., 2.5.0 or 2.6.0-rc.3) | No |
| `--channel <CHANNEL>` | Channel to update from (stable, preview, or dev). Takes precedence over `SCAI_CHANNEL` for this update and is saved as the `channel` setting after a successful update. | No |
| `--reinstall-python-env` | Rebuild the local Python environments used by the `scai data` commands after a successful CLI update, even when they already match the pinned versions. | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Update to the latest version on the current channel
scai update

# Switch to a channel via environment variable and stay on it
SCAI_CHANNEL=preview scai update

# Request a specific published version
scai update 2.5.0

# Switch to the preview channel and stay on it
scai update --channel preview

# Rebuild the local Python environments after updating
scai update --reinstall-python-env
```

---

### scai versions

List locally installed CLI version directories for user-local installs and mark the version that matches the running binary; system-level installs print a short package-manager note instead.

Copy code

```
scai versions [--json]
```

**Behavior:**

- Resolves whether the install is user-local (side-by-side version folders under an install root) or system-level (single package-managed binary).
- User-local: scans the install root for SemVer-named directories (skips bin and invalid names), enriches each row with last-activated metadata, and marks the entry that matches the running AppVersion as current.
- User-local with no matching directories: prints guidance to run scai update.
- System-level: explains that updates are owned by the platform installer rather than side-by-side folders.

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `--json` | Emit the standard JSON envelope with the structured versions listing in result (global flag; may appear anywhere on the command line). | No |

Expand

Show lessSee more

**Output:** Human-readable table with install root and a (current) marker on the active row, or a short message for empty user-local layouts and system installs. With –json, the envelope result includes installRoot (null on system installs), installType (user-local | system), currentVersion, and a versions[] array with directory metadata plus isCurrent.

**Examples:**

Copy code

```
# Inspect installed copies next to channel configuration
scai versions

# Machine-readable inventory for scripts or agents
scai versions --json
```

#### scai versions remove

Delete an inactive SemVer install directory under the user-local install root and report how many bytes were freed.

Copy code

```
scai versions remove <VERSION> [[-f|--force]] [--json]
```

**Prerequisites:**

- User-local install only (system-level installs must use the OS package manager)

**Behavior:**

- Validates the version string as SemVer and ensures the directory exists before deletion.
- Refuses to remove the currently running version, non-SemVer strings, or paths that are not present on disk.
- Interactive TTY without –force prompts once for confirmation; non-interactive consoles skip the prompt; –force skips confirmation everywhere.
- Emits freed disk space after a successful delete (human mode) or a JSON result with version, installRoot, and freedBytes when –json is active.

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `<VERSION>` | SemVer directory name to remove (for example 2.5.0). | Yes |
| `-f, --force` | Skip the interactive delete confirmation. | No |
| `--json` | Emit the standard JSON envelope with removal metadata in result (global flag). | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Remove an older build after switching channels or updating
scai versions remove 2.4.0

# Non-interactive delete for automation
scai versions remove 2.4.0 --force

# Structured output for auditing reclaimed space
scai versions remove 2.4.0 --force --json
```

---

### scai object-selector

Create selector files for filtering objects

#### scai object-selector create

Create a selector file to filter objects for data migration.

Copy code

```
scai object-selector create [OPTIONS]
```

**Prerequisites:**

- Code converted with ‘scai code convert’ (generates TopLevelCodeUnits report)

**Behavior:**

- Reads the TopLevelCodeUnits report from conversion
- Creates a YAML selector file for filtering objects
- Allows filtering by database, schema, and object type

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-d, --database <NAME>` | Filter objects by source database name. | No |
| `-s, --schema <NAME>` | Filter objects by source schema name. | No |
| `-t, --type <TYPES>` | Filter objects by type (comma-separated, e.g., table,view,procedure). | No |
| `-n, --name <NAME>` | Label for the selector file (becomes `<name>.<timestamp>.yml`), if not provided, it will be called `object-selector.<timestamp>.yml`. | No |

Expand

Show lessSee more

**Output:** selector.yml file with object definitions

```
objects:
  - code_unit_id: <database>.<schema>.<name>
    type: TABLE | VIEW | PROCEDURE | ...
    source: { database, schema, name }
    target: { database, schema, name }
```

**Examples:**

Copy code

```
# Create selector file
scai object-selector create

# Create with custom output path
scai object-selector create -o custom-selector.yml
```

---

### scai query

Execute SQL queries on source database systems.

Copy code

```
scai query -q <QUERY> -s <CONNECTION> [-l <LANGUAGE>]
```

**Prerequisites:**

- Source database connection configured via ‘scai connection add-sql-server’, ‘scai connection add-redshift’, ‘scai connection add-teradata’, ‘scai connection add-oracle’, ‘scai connection add-postgresql’, ‘scai connection add-bigquery’, or ‘scai connection add-synapse’
- Network access to the source database

**Behavior:**

- Connects to the specified source database connection
- Executes the provided SQL query
- Displays query results in a formatted table
- Limits output to 1000 rows for readability

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-q, --query <QUERY>` | SQL query to execute on the source system. | Yes |
| `-s, --source-connection <CONNECTION>` | Name of the source connection to use for query execution. | Yes |
| `-l, --source-language <LANGUAGE>` | Source database type (SqlServer, Redshift). If omitted, auto-detected from the connection name. | No |

Expand

Show lessSee more

**Output:** Query results printed as a formatted table in the terminal

**Examples:**

Copy code

```
# Execute simple query
scai query -q "SELECT 1;" -s my-sqlserver

# Check table row count
scai query -q "SELECT COUNT(*) FROM customers" -s my-redshift

# Query with filter
scai query -q "SELECT * FROM orders WHERE status = 'pending'" -s my-connection

# Query with explicit source language
scai query -q "SELECT COUNT(*) FROM users" -s my-sqlserver -l SqlServer
```

---

### scai logs

Display the location of CLI log files and list recent entries.

Copy code

```
scai logs [--last <COUNT>] [--open]
```

**Behavior:**

- Shows the log directory path
- Lists the N most recent log files with size and age
- Use –open to open the directory in your file explorer
- Works offline without network access
- When online, Snowflake is optional: account and user are read from local project configuration first when available, with a live connection test as a fallback when metadata is incomplete

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `--last <COUNT>` | Number of recent log files to display. | No | 5 |
| `--open` | Open the log directory in the system file explorer. | No | False |

Expand

Show lessSee more

**Output:** Table of recent log files with name, size, and age. Total log file count.

**Examples:**

Copy code

```
# Show recent log files
scai logs

# Show the last 10 log files
scai logs --last 10

# Open log directory in file explorer
scai logs --open
```

---

### scai test

Generate test cases for migrated stored procedures

#### scai test seed

Generate YAML test definitions for converted code units: test case files for stored procedures and UDFs, and ETL test definitions for converted SSIS packages and Informatica workflows.

Copy code

```
scai test seed [--execution-log <EXECUTION_LOG>] [--source-connection <SOURCE_CONNECTION>] [--connection <CONNECTION>] [OPTIONS]
```

**Prerequisites:**

- A migration project initialized with ‘scai init’
- Code converted with ‘scai code convert’
- Optional: an execution log file produced by running the original stored procedures

**Behavior — procedures and UDFs:**

- When –execution-log is provided: reads it, matches procedure calls to their converted counterparts, and generates one YAML per procedure with up to –max-cases test cases (default: 10)
- When –execution-log is omitted: generates a stub YAML with a commented test\_cases placeholder for every converted code unit
- Validates source connection (–source-connection or default source connection)
- Validates Snowflake connection (–connection, project connection, or default connection)
- Procedures whose only effect is a bulk load from an external data source (`OPENROWSET`, `BULK INSERT`, `EXTERNAL DATA SOURCE`, or a converted `COPY INTO` from a stage) return no result to compare, so they’re flagged `not_testable` and routed to manual validation instead of getting a test case stub. ‘scai test capture’ and ‘scai test validate’ skip them.
- By default, existing test files are overwritten (use –append to add instead)
- A procedure, function, macro, or BTEQ script with no artifacts path in the code unit registry is skipped and listed under Skipped Code Units (`skippedCodeUnits` with `--json`). An ETL unit with no artifacts path is skipped and counted under ETL Skipped (`etlSkipReasons` with `--json`). The other units are still generated

**Behavior — ETL units:**

- Writes one ETL test definition per converted ETL unit, declaring how to launch the source package or workflow, what to run on Snowflake, and which table pairs to compare
- SSIS units are written in the `execution:` / `comparison:` schema; Informatica units in the `kind: etl` / `pipeline:` / `validation:` schema
- For SSIS, queries the source SQL Server (both SSISDB.catalog and msdb) for the package’s deployment location when a source connection is available, and omits those fields rather than guessing when it is not
- For Informatica, derives the folder and workflow from the conversion report and writes `TODO_INFA_*` placeholders where it cannot — these must be filled in before validation
- Under –append, only the table pairs and their registry-derived key columns are regenerated; every other key you edited survives

**Options:**

| Option | Description | Required | Default |
| --- | --- | --- | --- |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name of the source connection to use (from configured source connections). Uses default if not specified. | No |  |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use. Uses project/default connection if not specified. | No |  |
| `-m, --max-cases <MAX_CASES>` | Maximum number of test cases to generate per procedure. | No | 10 |
| `-a, --append` | Append test cases to existing test files instead of replacing them. Comments inside the YAML body are not preserved on append. | No |  |
| `-e, --execution-log <EXECUTION_LOG>` | Path to the execution log file produced by running the original stored procedures. Optional : when omitted, every code unit gets a stub YAML with a commented test\_cases placeholder. | No |  |
| `--log-column <LOG_COLUMN>` | Name of the CSV column containing the SQL statement in the execution log. | No |  |
| `--where <WHERE>` | SQL-like WHERE clause to filter code units (same syntax as ‘scai test capture –where’). Only matching units are scaffolded; non-matching files on disk are left untouched, including under –append. | No |  |
| `--bindings-from <BINDINGS_SOURCE>` | Path to a bash/ksh wrapper that invokes bteq, or a directory of them. Static `KEY=VALUE` and `export KEY=VALUE` assignments pre-fill shared binding values in test\_config.yaml. Repeatable; a directory is scanned recursively for `*.sh`, `*.ksh`, and `*.bash`. | No |  |
| `--bindings-args <BINDINGS_ARG>` | Invocation argument for the –bindings-from wrapper, applied as the positional parameters `$1`, `$2`, and so on, in order. Inlined statically — no shell runs at seed time. Repeatable. | No |  |
| `--source-binding-wrapper <WRAPPER>` | Source-side binding wrapper template with a `{name}` slot, such as `@{name}@` or `<{name}>`. Lets the seed discover placeholders in each `.btq` file and read their values from the wrapper’s `sed` substitutions. Repeatable for scripts that mix grammars. | No |  |
| `--database-bindings <PATH>` | Path to a `database-bindings.yml` mapping canonical database names to physical databases. Validated here but not applied: seed emits one canonical test suite, and capture/validate resolve the physical database per run. | No |  |

Expand

Show lessSee more

**Output:** One YAML test case file per procedure, nested under the artifacts folder

```
artifacts/<target_db>/<target_schema>/<object_type>/.../<procedure_name>.yml
```

ETL units are written alongside, one file per unit:

```
artifacts/<unit>/etl-test/<unit>.yml
```

**Examples:**

Copy code

```
# Generate stub YAMLs (no execution log)
scai test seed

# Generate test cases from an execution log
scai test seed --execution-log artifacts/exec_log.csv

# Limit to 5 cases per procedure
scai test seed --execution-log artifacts/exec_log.csv --max-cases 5

# Append to existing test files
scai test seed --execution-log artifacts/new_exec_log.csv --append
```

---

#### scai test capture

Capture test baselines from the source database.

Copy code

```
scai test capture [--source-connection <SOURCE_CONNECTION>] [--connection <CONNECTION>] [OPTIONS]
```

**Prerequisites:**

- A migration project initialized with ‘scai init’
- Test YAML files in artifacts/\*\*/test/\*.yml (generated by ‘scai test seed’)
- A configured source database connection
- A Snowflake connection (unless –keep-baselines is set)

**Behavior:**

- Executes each test case on the source database
- By default, uploads baselines to the Snowflake stage `@<db>.VALIDATION.BASELINES` and keeps no copy on disk
- With –keep-baselines, also persists baselines locally under `artifacts/**/baselines/<YYYYMMDD>/`

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-s, --source-connection <SOURCE_CONNECTION>` | Name of the source connection to use (from configured source connections). Uses default if not specified. | No |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use (for baseline stage upload). Uses project/default connection if not specified. | No |
| `--keep-baselines` | Also persist baselines locally under `artifacts/**/baselines/<YYYYMMDD>/`. Default: baselines are uploaded to Snowflake only and not written to disk. When set without -c/–connection, capture runs fully offline. | No |

Expand

Show lessSee more

**Output:** By default, baseline JSON files are uploaded to `@<db>.VALIDATION.BASELINES` and removed from disk. With –keep-baselines, copies remain under `artifacts/**/baselines/<YYYYMMDD>/`.

**Examples:**

Copy code

```
# Capture baselines (uploaded to Snowflake only)
scai test capture

# With explicit connections
scai test capture --source-connection my-sqlserver --connection my-snowflake

# Also keep baselines on disk
scai test capture --keep-baselines
```

---

#### scai test validate

Validate Snowflake procedures against captured baselines.

Copy code

```
scai test validate [--connection <CONNECTION>] [OPTIONS]
```

**Prerequisites:**

- A migration project initialized with ‘scai init’
- Baselines captured with ‘scai test capture’
- A configured Snowflake connection

**Behavior:**

- Discovers test YAML files with target steps
- Loads baselines from the implicit Snowflake stage `@<db>.VALIDATION.BASELINES` (or –baseline-stage)
- Executes each test case on Snowflake and compares results
- Reports pass/fail/error status for each test case

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `-c, --connection <CONNECTION>` | Name of the Snowflake connection to use. Uses project/default connection if not specified. | No |
| `--baseline-stage <BASELINE_STAGE>` | Snowflake stage containing baselines. Uses implicit default stage if not specified. | No |
| `--create-schema` | Create the VALIDATION schema and objects before running. | No |

Expand

Show lessSee more

**Output:** Pass/fail/error status report for each test case

**Examples:**

Copy code

```
# Validate all procedures
scai test validate

# Create validation schema first
scai test validate --create-schema

# Use an explicit baseline stage
scai test validate --baseline-stage @MY_DB.VALIDATION.BASELINES
```

---

#### scai test doctor

Show testing-infrastructure setup guidance. Currently emits BTEQ bindings checklist and TTU install instructions; built to host more checks.

Copy code

```
scai test doctor [--json]
```

**Prerequisites:**

- None: runs anywhere; no project or network connection required

**Behavior:**

- Each registered ITestDoctorCheck contributes one or more findings; today the only check covers BTEQ
- BTEQ check: renders a setup checklist for the bindings model (project.yml dialect, scriptBindings on script CURs, bindings: blocks in test YAML, **REPLACE\_ME** handling, credential placement)
- BTEQ check: renders OS-aware TTU install instructions (macOS Homebrew, Windows Chocolatey, Linux RPM/DEB) with the host-OS block printed first, plus a Vantage Express alternative
- Pure informational; no diagnostics are run and no failures are reported. Always exits 0
- Future test-doctor checks (e.g. binary probes, scriptBindings validation) plug in as additional ITestDoctorCheck implementations and appear here automatically

**Options:**

| Option | Description | Required |
| --- | --- | --- |
| `--json` | Emit machine-readable JSON on stdout (no Spectre markup). | No |

Expand

Show lessSee more

**Output:** Spectre table grouped under area ‘Testing: BTEQ’ (one row per finding), or a JSON array with id, severity, message, detail entries when –json is set

**Examples:**

Copy code

```
# Show testing-infrastructure setup guidance
scai test doctor

# JSON for automation
scai test doctor --json
```

---

#### scai test etl-validate

Run a converted ETL pipeline on Snowflake, launch the original package or workflow on the source platform, and compare the tables both sides write.

Copy code

```
scai test etl-validate [--connection <CONNECTION>] [--source-connection <SOURCE_CONNECTION>] [OPTIONS]
```

**Supported ETL platforms:**

- SSIS
- Informatica PowerCenter
- Any other platform, once test\_config.yaml declares an `external_command:` section naming the side that command drives

**Prerequisites:**

- A migration project initialized with ‘scai init’ and converted with ‘scai code convert’
- ETL test definitions generated via ‘scai test seed’ (or hand-authored as `.yml` files under an `etl-test/` directory in the unit’s artifacts path)
- A configured Snowflake connection that hosts the converted task DAG or dbt project
- A configured source connection that hosts the source tables — and, for SSIS, the SSIS catalog (unless –skip-ssis-execution is used)
- For Informatica, a pmcmd connection registered with ‘scai connection add-informatica-pmcmd’ — it carries the pmcmd path, repository credentials, integration service, and domain

**Behavior:**

- Discovers ETL units from the CodeUnitRegistry (filtered by –platform / –where / –pipeline)
- Launches the source side: an SSIS package via a SQL Agent job or SSISDB.catalog (skippable), or an Informatica workflow via pmcmd
- Runs the converted side: EXECUTE TASK on a task DAG and verifies every task reaches SUCCEEDED, or a local dbt run
- Both sides run in the same pass — there is no separate capture step, and the table comparison is the verdict
- Runs cross-platform DVF comparisons on every declared source/target table pair
- Persists per-step status to `{validation_database}.VALIDATION.ETL_EXECUTION_LOG`
- Fails when nothing was validated — either no units matched the selection, or every matched unit lacks an ETL test definition

| Option | Description | Required |
| --- | --- | --- |
| `--platform <PLATFORM>` | ETL source platform to validate against (for example, informatica or ssis). Optional inside a project: when omitted it is inferred from the converted ETL code units. Platforms other than informatica and ssis have no built-in executor and are accepted only when test\_config.yaml declares an `external_command:` section. | No |
| `--where <WHERE>` | SQL-like WHERE clause to filter ETL code units (same syntax as ‘scai code deploy –where’). | No |
| `--pipeline <PIPELINE>` | SQL LIKE pattern matched against ETL pipeline names (code\_unit\_id); use `%` as the wildcard, as in `'%Load%'`. Only matching pipelines run; all others are skipped. Omit to run every discovered pipeline. | No |
| `--check-env` | Run environment qualification checks (connectivity + platform access) instead of the full validate pipeline. Recommended before long runs to surface misconfigured connections early. | No |
| `--skip-ssis-execution` | Skip the source-platform execution step and only run Snowflake-side validation tracks. | No |
| `--with-lineage` | Order validations by ETL lineage, generating the lineage report first when it does not exist. Only workflows in the lineage run, level by level; an existing report is reused as-is. | No |
| `--informatica-connection <NAME>` | Named Informatica pmcmd connection to use for launching workflows. Overrides the connection selected by project configuration. | No |
| `--database-bindings <PATH>` | A file path, or a name listed under `database_bindings` in `.scai/config/project.local.yml`. The file maps canonical database names to physical databases, so parallel workers can run the same seeded ETL tests against their own database, or a whole run can be pointed at one ephemeral database. Routes execution only: results and skip reasons are unaffected. The project’s `.scai/bindings/database-bindings.yaml`, if present, binds any name this file doesn’t map, or the whole run when you omit the option. | No |
| `-c, --connection <CONNECTION>` | Named Snowflake connection to use (from connections.toml). Overrides the value in test\_config.yaml when supplied. | No |
| `-s, --source-connection <SOURCE_CONNECTION>` | Named source-database connection to use. Overrides the value in test\_config.yaml when supplied. | No |

Expand

Show lessSee more

**Examples:**

Copy code

```
# Validate every discovered ETL unit
scai test etl-validate

# Check connectivity and platform access before a long run
scai test etl-validate --check-env

# With explicit connections
scai test etl-validate --source-connection my-sqlserver --connection my-snowflake

# Skip the SSIS launch branch
scai test etl-validate --skip-ssis-execution

# Filter to a single unit
scai test etl-validate --where "id = 'pkg:LoadCustomers'"

# Run only the pipelines whose name contains "Load"
scai test etl-validate --pipeline '%Load%'

# Validate Informatica workflows in lineage order
scai test etl-validate --platform informatica --with-lineage
```

For the full ETL testing model, see [Testing SSIS pipelines](/migrations/aim-for-datawarehouses/testing/etl-pipelines/ssis) and [Testing Informatica PowerCenter pipelines](/migrations/aim-for-datawarehouses/testing/etl-pipelines/informatica).

---

## Snowflake connections

SnowConvert AI uses the Snowflake CLI for Snowflake connections. This is separate from the scai CLI.

**Configuration commands:**

Copy code

```
# Add a Snowflake connection
snow connection add

# Set default Snowflake connection
snow connection set-default <connection-name>
```

**Use connections in scai:**

Copy code

```
# Deploy with specific connection
scai code deploy -c my-snowflake
```

For more information, see [Configure Snowflake CLI connections](https://docs.snowflake.com/en/developer-guide/snowflake-cli/connecting/configure-connections).
