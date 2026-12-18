# Snowflake CLI release notes for 2026

This article contains the release notes for the Snowflake CLI, including the following when applicable:

- Behavior changes
- New features
- Customer-facing bug fixes

See [Snowflake CLI](/developer-guide/snowflake-cli/index) for documentation.

## Version 3.36.0 (Dec 10, 2026)

### Deprecations

- Configuring a Snowflake App Runtime project with `snowflake.yml`, alone or with an `app.yml` that does not set `version: 2`, is deprecated and will stop being supported in an upcoming version. `snow app` commands on such a project now print a warning to stderr that links to the migration guide. Move the deployment settings to an `app.yml` with `version: 2`. Native App projects are not affected.

### New additions

- Added `snow postgres test-connection`, which tests network connectivity from this machine to a Snowflake Postgres instance. It checks DNS, TCP, TLS, and, when a user name and password are given and `psql` is installed, login. Give a URL, `--pg-*` options, or `--instance-name` to look the host up over a Snowflake connection.
- `snow auth login` and `snow auth list` are now available in preview. Enable them with `SNOWFLAKE_CLI_FEATURES_ENABLE_AUTH_COMMANDS=true`, or `enable_auth_commands = true` under `[cli.features]` in `config.toml`. `snow auth login` is not supported on Windows.

### Fixes and improvements

- Snowflake App Runtime projects accept a qualified `name` (`DB.SCHEMA.NAME` or `SCHEMA.NAME`) in the mapping form of `code_stage` and `code_workspace`, as the string form already did. Versions 3.32.1 and earlier created a stage or workspace literally named `DB.SCHEMA.NAME` from such a value, and builds could not read from that stage. Versions 3.33.0 to 3.35.0 rejected the value. A stage created under the dotted name is not removed, so drop it manually. A `database` or `schema` that conflicts with the qualified `name` is an error.
- `snow dbt deploy --install-local-deps` sets `EXTERNAL_ACCESS_INTEGRATIONS = ()` when it updates an existing dbt project object that has no external access integration. The flag used to be skipped on that redeploy, so `dbt deps` did not run and deployment failed for a project with `local:` packages.

## Version 3.35.0 (Dec 03, 2026)

### New additions

- Added `--overrides` option to `snow bundle execute`. It takes a path to a YAML file that replaces the code bundle configuration file.
- `snow app deploy --format JSON` for a Snowflake App Runtime project reports the package version a build published and the version the service is serving. `--promote-only --version` promotes an existing version, such as `VERSION$1`. A serverless health-check failure leaves the app offline until a later deploy passes, and names the version that did not take effect. With `--format JSON` that failure is also one JSON object on stdout, with `status` `failed`.
- `snow sql` accepts `-o timing=<true|false>` and `-o timing_in_output_file=<true|false>`, with the same values and error messages as the matching `!set` options. They apply before any SQL runs. Only the interactive REPL prints the `Time Elapsed` line, so with `-q`, `-f`, or `-i` a false value changes nothing and a true value prints a warning. An invalid value fails before any SQL runs. When an option is given more than once, the last value wins.
- `snow spcs service logs --follow` is now generally available. It prints new lines from a service container until the command is stopped. `--follow-interval` sets the refresh interval in seconds (default 2, minimum 1).
- Added `--exclude` and `--exclude-gitignore` options to `snow dbt deploy`, which leave project paths or files matched by the root `.gitignore` out of the upload.
- `snow dbt execute` accepts `--external-access-integration`, which adds an `EXTERNAL_ACCESS_INTEGRATIONS` clause to the run. Repeat the option to pass more than one integration. Use it when a dbt command needs network access during execution, for example `snow dbt execute --external-access-integration my_eai --writeback my_project deps` on a project deployed with `--no-auto-compile`. Integration names are validated before any SQL runs.

### Fixes and improvements

- `snow sql` runs an inline `EXECUTE DCM PLAN` or `EXECUTE DCM DEPLOY` script (`BEGIN` … `END`) as one statement, so the semicolons inside the block are sent to Snowflake with the script.
- The Windows direct installer installs the x64 package on ARM64 Windows when the channel has no ARM package. Windows runs that package under emulation.
- On Windows, permission checks decode `icacls` and `whoami` output with the OEM code page and allow the local names of SYSTEM and Administrators. `snow dcm plan --save-output` no longer crashes on a French locale when that output contains `É`, and those accounts are not reported as unauthorized.
- `snow dcm` commands no longer crash on Windows when stdout is redirected to a file whose encoding cannot represent progress and plan glyphs. ASCII stand-ins are used instead. Set `cli.encoding.stdout` to `utf-8` to keep the original symbols in captured logs.
- Entity deploys that sync files to a named stage (`snow notebook deploy`, and legacy `snow streamlit deploy`) check whether the stage already exists before issuing `CREATE STAGE IF NOT EXISTS`. A role with only `USAGE`, `READ`, and `WRITE` on that stage can deploy without `CREATE STAGE` on the schema.
- `snow app deploy` for a Snowflake App Runtime project prints the role it deploys as, and stops before creating anything when that is not the role requested by `--role`, the connection, or `meta.role`, such as when a connection reuses a session through a session token. It also warns when an application service or artifact repository it updates is owned by another role.
- `snow app validate` checks a schema in a database whose name needs quoting, such as `my-db`, instead of failing with an unhandled `invalid identifier` error. If Snowflake rejects the database or schema lookup, the command reports an error that names the database and schema. `snow app deploy` creates a schema named after the app in such a database instead of failing with `invalid identifier`.
- Upgraded setuptools from 84.0.0 to 84.2.1.
- Improved validation of user-supplied values in `snow dbt deploy`.
- `snow spcs service build-image` runs the image build job on `sf-image-build` 0.0.7, which ships `runc` and `buildctl` on Go versions that include the CVE-2026-111943 fix and updated zlib and libcrypto3 packages.

## Version 3.34.0 (Nov 16, 2026)

### New additions

- `snow sql` accepts `-o quiet=<true|false>`, with the same values and error messages as `!set quiet`. It applies before any SQL runs: `-o quiet=true` hides query results on the terminal, and an open spool file still receives them. An invalid value fails before any SQL runs. When `-o quiet=` is given more than once, the last value wins.
- `snow sql` accepts `-o output_format=<format>`, with the same format names and error messages as `!set output_format`. It sets the starting format before any SQL runs and overrides the `output_format` config key and `SNOWFLAKE_CLI_OUTPUT_FORMAT`. Combining it with `--format` is an error, even when the values match, and no SQL runs. `!set output_format` can still change the format later. When `-o output_format=` is given more than once, the last value wins.
- The snowflake-managed installers (`install.sh` and `install.ps1`) accept `--version <version>` (PowerShell: `-Version`) or `SNOWFLAKE_CLI_VERSION` to install a specific release instead of the latest. They also accept `--no-auto-upgrade` (PowerShell: `-NoAutoUpgrade`), which sets `auto_upgrade = false` under `[cli]` in `config.toml`, so auto-upgrade does not replace the pinned version.

### Fixes and improvements

- Upgrading the Snowflake CLI RPM with `rpm -U` or `dnf` keeps `/usr/local/bin/snow` on PATH. The replaced package’s uninstall script used to remove that symlink after the new package created it.
- `snow dcm plan --save-output`, and `snow dcm test --save-output` return sooner after the query when the saved output has many files. `snow stage copy --recursive` and `snow git copy` download a directory of files faster.
- `snow stage copy --recursive` no longer fails with “There is no active click context” when the connection uses MFA, browser, or OAuth authorization-code authentication. The same applies to `snow spcs service build-image` and `remote-build` when `--stage` is already set.
- `snow dcm plan` and `snow dcm deploy` now list the grants, tag attachments, data metric functions and policies under a CREATE entry when they are defined in the same deployment as the new object. Previously only the CREATE line was printed and these changes were missing from the output, although they were applied.
- Improved handling of expired workload identity tokens.

## Version 3.33.0 (Nov 09, 2026)

### Backward incompatibility

- Unquoted `snowflake.yml` values for role, warehouse, schema, database, and v1 package name must be a single identifier. A name that contains a dot, space, or hyphen must be quoted. Application package `stage` and v1 `source_stage` must be `schema.name`. A scratch stage may be a single name or `schema.name`.

### New additions

- `snow streamlit status` reports the SPCS service behind a Streamlit app. `service_status` is the service (`NOT_APPLICABLE`, `NOT_STARTED`, `RUNNING`, `SUSPENDED`). `container_status` is one status for the containers inside that service: `READY` means every container is ready, and a mix such as `READY` and `PENDING` rolls up to the non-ready status. The command does not start the app.
- `snow sql` accepts `!set timing=<true|false>` and `!set timing_in_output_file=<true|false>`. With `timing_in_output_file=true`, the `Time Elapsed` line is also written to an open `!spool` file, even when `quiet=true`. `timing=false` hides it everywhere. By default `timing` is on and `timing_in_output_file` is off. Empty values are rejected and leave the setting unchanged. JSON, JSON\_EXT and CSV output never include the line.
- `app.yml` (version 2) accepts two new top-level keys, `runtime` (`python` or `node`, case-insensitive, default `node`) and `streamlit` (`true` or `false`, default `false`). `streamlit: true` requires `runtime: python`. Both keys apply to the whole file; a `runtime` or `streamlit` key inside a target is ignored. Earlier CLI versions ignore these keys.
- `snow --structure` prints a JSON catalog of every command, argument, and option (including help text), so agents and scripts can discover the CLI without scraping `--help`. Hidden commands and flags are omitted, matching `--help`.
- `snow sql` REPL accepts `!set echo=true` and `!set echo=false`. The default is false. With echo on, each SQL statement is printed before its result. An open `!spool` receives that statement too. JSON, JSON\_EXT, and CSV omit the statement so the result stays parseable. `!set echo=` is rejected and leaves the previous value in place.

### Fixes and improvements

- `snow app events` for Snowflake App Runtime projects now prints historical logs (`--since` or `--until`) oldest first, and `--last` keeps the newest lines. Previously the lines came out newest first and `--last` kept the oldest ones.
- The CLI recognizes more AI coding agents, including Kimi, Grok Build, Cline, Antigravity, Augment, Goose, Junie, Pi, Claude Cowork, Replit, Kiro, OpenClaw, and Devin, and more Codex, Copilot CLI, Claude Code, and OpenCode sessions. Any other tool that sets the `AI_AGENT` environment variable is also recognized. When `snow feedback` runs under one of these agents, `--message` is required, as it already was for the agents detected before.
- The help text for `snow spcs service set` and `snow spcs service unset` now says the current role needs the OWNERSHIP privilege on the service. It previously said OPERATE, which isn’t enough to set or unset service properties.
- The CLI log file (`snowflake-cli.log`) is now always written as UTF-8, regardless of the system locale or code page. On systems where the default encoding isn’t UTF-8, such as Windows with cp932, tools that read the log with the system default encoding need to read it as UTF-8 to show non-ASCII characters correctly. Log files written by earlier versions keep their previous encoding.
- `snow upgrade` unpacks the new direct-install binary before it returns. The next `snow` command is that version and does not show `Unpacking distribution`.
- Improved path handling in `snow stage execute` and `snow git execute`.
- Improved validation of identifier fields in `snowflake.yml`.
- Improved validation of object names.
- Improved sanitization of user-supplied values in Native App setup-script validation.
- Improved handling of template prompts in `snow init`.
- Improved handling of project templates in `snow init`.
- Improved handling of object names in `snow logs`.
- Improved sanitization of `--format CSV` output. Numeric values are unchanged.
- Improved sanitization of string values in JSON output.
- Improved handling of `!source` and `!load` in `snow sql`.
- Improved handling of input values in `snow app events`.
- Improved handling of paths in stage and git copy operations.
- Improved validation of fields in `snow spcs service create` and `snow spcs service deploy`.
- Improved validation of the API integration name in `snow git setup`.
- Improved handling of SQL string literals.

## Version 3.32.1 (Nov 02, 2026)

### New additions

- `snow dbt execute` now accepts the `check` and `clone` commands. These previously failed with a CLI “No such command” error.
- `snow sql` accepts `!set quiet=true` and `!set quiet=false`. `quiet=true` hides query results on the terminal, including the elapsed-time footer, and still appends them to an open `!spool` file. Errors still print. Leaving `quiet` unset shows results. An empty `!set quiet=` is rejected and does not change the current setting. `--silent` is unchanged.
- [`snow feedback`](/developer-guide/snowflake-cli/command-reference/feedback-commands/feedback) is now generally available.

### Fixes and improvements

- Upgraded the Python interpreter embedded in Linux binaries from 3.12.15 to 3.12.16.
- Upgraded GitPython from 3.2.0 to 3.2.1.
- Upgraded snowflake-connector-python from 4.7.5 to 4.8.1.
- `snow streamlit deploy` revokes `WITH GRANT OPTION` when `with_grant_option` is removed from a Streamlit grant in `snowflake.yml`. The privilege itself stays in place.
- `snow streamlit deploy --legacy` now always runs on the warehouse runtime and rejects any other `runtime_name`. A versioned deploy that omits `runtime_name` leaves the runtime unset, and applies container-only settings for a `compute_pool` only when creating a new app.
- `snow app version drop` works with both sync and async drops and says the drop might take a few minutes.
- `snow app setup` warns when an application service with the same name already exists in the resolved database and schema, because deploying the project would replace that app. `--dry-run` shows the warning too, and `--format json` reports it as `app_exists`. Setup still completes, so you can deploy over the existing app on purpose.
- Auto-upgrade follows the opt-in in `cli.auto_upgrade` or `SNOWFLAKE_CLI_AUTO_UPGRADE`. It no longer also requires the `ENABLE_SNOW_AUTO_UPGRADE` feature flag. `--no-auto-upgrade` is listed in `snow --help`.

## Version 3.31.0 (Oct 23, 2026)

### Backward incompatibility

- Dropped support for Python 3.10. Snowflake CLI requires Python 3.11, 3.12, or 3.13.

### New additions

- Streamlit entities support `include_project_definition: true` to opt in to uploading the project-root `snowflake.yml` with `snow streamlit deploy`. When that file is uploaded, deploy emits a warning because stage readers can retrieve it.
- `snow upgrade` is now generally available. It upgrades a direct install of Snowflake CLI and is listed in `snow --help` without a feature flag. Other install channels refuse and print the direct-install command.
- `snow sql` accepts `!spool <file>` and `!spool off`. Subsequent query results are appended to the file and still printed on the terminal. Until `!spool off`, TABLE is a static pipe table on both the terminal and the file: no Live refresh and no wrapping to the window. Format follows `--format` / `!set output_format`.
- `snow sql` accepts `!set output_format=<format>` (`plain`, `table`, `json`, `json_ext`, `csv`). `plain` prints query results without box drawing. `--format PLAIN` selects the same layout.
- A Streamlit entity in `snowflake.yml` accepts five settings that Snowsight Workspaces writes, and `snow streamlit deploy` applies them. `execute_as` (`OWNER` or `RESTRICTED CALLER`) and `app_warehouse` apply to `SYSTEM$WAREHOUSE_RUNTIME`. A container runtime always uses `OWNER` and ignores `app_warehouse` with a warning. `artifact_repositories` and `schedules` apply to container runtimes. `idle_auto_shutdown_time_seconds` applies to each runtime. `schedules` (`cron_exprs`, maximum 5, and `timezone`, default UTC) makes one warm-up task for each expression, named `<app>__STREAMLIT_LIFECYCLE[_n]`. A deploy changes only the tasks that are different. An empty `cron_exprs` drops the tasks. An empty `artifact_repositories` removes the repositories. The tasks need CREATE TASK, EXECUTE TASK, and EXECUTE MANAGED TASK, and DROP STREAMLIT does not drop them. If `snowflake.yml` does not set a value, the live value does not change. A setting on the incorrect runtime, or on a `--legacy` deploy, stops the deploy before the first SQL. Earlier CLI versions do not accept these keys.

### Fixes and improvements

- `snow streamlit deploy --replace` now applies `main_file` changes to existing versioned apps in place, preserving the app, grants and version history. Files are uploaded before the entrypoint changes; `--prune` runs only after the change succeeds. Accounts that reject the update receive an actionable error.
- Streamlit deploy now refuses to recreate an existing app with no live stage unless a legacy `ROOT_LOCATION` is known, and rejects `--prune` with an unset `main_file` when the active entrypoint is absent from the bundle.
- Upgraded the Python interpreter embedded in Linux binaries from 3.10.22 to 3.12.15. macOS and Windows binaries now embed Python 3.12 as well.
- Bumped lower bound of certifi to 2026.10.19.
- The direct install script restricts `connections.toml` and `config.toml` to the current user when that user owns the file. `snow upgrade` does the same before it checks permissions, and again before it points at the new version, so a file left readable by other accounts no longer stops `snow upgrade` or the new `snow` from starting. Symlinks and files owned by someone else are left unchanged.
- Upgraded pip from 26.2.1 to 26.2.2.

## Version 3.30.0 (Oct 20, 2026)

### Backward incompatibility

- Re-running `snow helpers import-snowsql-connections` can save a different connection than an earlier import. Custom `--snowsql-config-file` paths are merged after the default SnowSQL files instead of replacing that list, and `/usr/lib64/snowflake/snowsql/config` is read last when it exists. Named connections are saved from `connections.<name>` alone and do not receive keys from the unnamed `[connections]` section. `login_timeout`, `client_session_keep_alive`, `ocsp_fail_open`, `insecure_mode`, and `client_store_temporary_credential` are copied from `[options]` when a connection omits them; a key set on the connection wins. Passwords and other text stay strings, including values that look like numbers. `login_timeout` and `client_prefetch_threads` are saved as integers, and `client_session_keep_alive`, `client_store_temporary_credential`, `ocsp_fail_open`, `insecure_mode`, `oauth_disable_pkce`, `oauth_enable_refresh_tokens`, `oauth_enable_single_use_refresh_tokens`, and `disable_request_pooling` are saved as booleans. `default_connection_name` is set only from the unnamed `[connections]` section, under the name it was actually saved with. When `WORKSPACE` is set, `.snowsql.cnf` and `.snowsql/config` are read from that directory instead of the home directory.
- `snow streamlit deploy` no longer defaults `query_warehouse` to the identifier `streamlit` when the field is omitted from `snowflake.yml`. A new app uses the connection warehouse instead, and deploy fails if that is also unset. An existing app keeps its warehouse unless `snowflake.yml` sets `query_warehouse`.
- `snow streamlit deploy --replace` now UNSETs Streamlit properties (title, comment, external access integrations, secrets, imports, compute\_pool) that were cleared from `snowflake.yml`, and REVOKEs object grants that disappeared from `grants:` (OWNERSHIP is left alone). Omitting `grants:` still leaves live grants untouched. If the app’s current grants cannot be listed, deploy fails rather than skip the revoke.

### New additions

- `snow feature` is now generally available. This command group manages declarative feature-store objects in Snowflake (`init`, `sync`, `plan`, `apply`, `list`, `describe`, `online-service` (`status`/`create`/`drop`), `ingest`, `query`). It is now visible by default and no longer requires the `ENABLE_FEATURE_STORE` feature flag. It requires the `snowflake-ml-python[feature_store]` library.
- Air-gapped mode configures the CLI for isolated environments that cannot reach the public internet. Enable it with `cli.air_gapped` in `config.toml` or `SNOWFLAKE_CLI_AIR_GAPPED`. The environment variable is read at runtime and is not copied into a newly created `config.toml`. Commands that talk to external services may change or refuse to run, including PyPI and Homebrew version checks, `snow upgrade`, auto-upgrade, `snow init` against the public GitHub template default, and pip-backed flows such as `snow snowpark build`. Pip in those flows uses `--isolated` and only `--index-url` or `PIP_INDEX_URL`. When air-gapped mode is set, Snowsight no longer falls back to `app.snowflake.com`. Override remaining defaults with `cli.per_account_app_domain` in `config.toml` or `SNOWFLAKE_CLI_PER_ACCOUNT_APP_DOMAIN`, and with `SNOWFLAKE_AUDIENCE` for GitHub OIDC.
- Override the default `snow init` template repository with `cli.init_template_source` in `config.toml` or `SNOWFLAKE_CLI_INIT_TEMPLATE_SOURCE`. Air-gapped mode requires this override, a local `--template-source`, or an in-region git URL.
- `snow dcm plan` and `snow dcm deploy` now accept `--deployment` to plan or deploy from an existing deployment, by name or alias, instead of uploading local files. The deployment is used as stored: the manifest target’s configuration and environment variables are not applied again. `--variable` and `--env-file` cannot be combined with `--deployment`.

### Fixes and improvements

- Connection diagnostics and the per-account cert probe now require TLS 1.3. `snow init --template-source`, SQL `!source`/`!load`, and pip index URLs reject plaintext `http://`.
- `snow app version drop` now reports that the drop is in progress and may take a few minutes, instead of saying it is already complete.
- Upgraded setuptools from 80.8.0 to 84.0.0.
- Comparing an `FQN` against a value that is not an `FQN` instance now returns `False` instead of raising `AttributeError`.
- Upgraded keyring from 25.6.0 to 25.7.0.
- Upgraded jaraco.context from 6.0.1 to 6.1.2.
- `snow streamlit deploy` includes `environment.yml` and the pages directory (`pages_dir`, or `pages/` by default) when they exist on disk, even if a native v2 project lists only `main_file` in `artifacts`. Overlapping `pages/` and `pages/*.py` artifacts no longer fail the bundle.
- `snow streamlit deploy` treats only Snowflake error 2003 from `DESCRIBE STREAMLIT` as “object does not exist”. Other programming errors are no longer swallowed into a misleading `CREATE STREAMLIT IF NOT EXISTS`. Because 2003 also means “not authorized”, `--replace` no longer turns it into `CREATE OR REPLACE`.
- Improved sanitization of external access integration and secret values in generated Streamlit and Snowpark SQL, and of import and stage location values in generated Streamlit SQL. `imports`, `external_access_integrations`, `secrets`, `runtime_name`, and `compute_pool` in `snowflake.yml` no longer accept a backslash.
- `snow streamlit get-url` and the URL printed after deploy now fail when the connection has no account or region, instead of opening `https://app.snowflake.com` with no app path.
- `snow streamlit logs` accepts any `SYSTEM$ST_CONTAINER_RUNTIME*` runtime, matching deploy/restart. A newer container runtime such as `..._PY3_12` is also accepted in `snowflake.yml`.
- Replacing a legacy `ROOT_LOCATION` Streamlit app with a versioned deploy copies files from the old stage onto the new versioned stage when possible.
- `ALTER STREAMLIT ... ADD LIVE VERSION` quotes each database, schema, and name part so hyphenated or reserved identifiers parse.
- `snow helpers import-snowsql-connections` reads SnowSQL files the way SnowSQL 1.5 does: quotes are removed, `#` starts a comment, and the file is decoded as UTF-8. A repeated collision while naming the unnamed `[connections]` section stops after three tries instead of prompting forever.
- `snow helpers import-snowsql-connections` keeps a private-key passphrase from the SnowSQL file, adds `authenticator = "SNOWFLAKE_JWT"` when a private key is imported and authenticator is still absent after the files are merged, and preserves `region` and proxy settings for the connector. The short SnowSQL key wins over a long alias across files. A blank or whitespace short key is skipped, so the next alias is used. `private_key_path` wins over `private_key_file` when both are present. A blank value is omitted, so a later blank clears an earlier value. When the authenticator that survives the merge is present and is not `SNOWFLAKE_JWT`, the private key and passphrase are omitted. A SnowSQL file that exists but cannot be opened, cannot be decoded, or is not valid INI fails the import before anything is written. The message names the path and does not repeat the file contents. A section with no remaining values is not saved.
- `snow helpers check-snowsql-env-vars` reports the SnowSQL variable that is actually set. `SNOWSQL_REGION` suggests putting the account identifier in `SNOWFLAKE_ACCOUNT`, not the region name. The deprecated proxy variables are suggested as the host, port, username, or password inside `HTTPS_PROXY` or `HTTP_PROXY`.
- The direct install script updates the bash startup file the shell reads. It edits the first existing login profile (`~/.bash_profile`, `~/.bash_login`, or `~/.profile`) and an existing `~/.bashrc`, and does not create a bash login profile.
- A configuration file with permissions that are too open now prints the `chmod` or `icacls` command on its own line. Copying that command no longer includes a line break or the error box border.
- Upgraded GitPython from 3.1.62 to 3.2.0.

## Version 3.29.0 (Oct 08, 2026)

### New additions

- Added `snow ai claude` and `snow ai opencode` to launch coding agents through the active connection’s Snowflake AI Gateway, with PAT and OAuth authentication. Supported authorization-code OAuth connections renew credentials while the agent runs; pass native agent arguments after `--agent-args`.
- `snow bundle` manages Snowflake code bundles, with `create`, `list`, `alter`, `delete`, `execute`, `status`, `cancel`, and `history` subcommands. A bundle is created from a stage path, a workspace path, or a local directory, and runs at a given entrypoint either synchronously or asynchronously.
- `snow sql` custom REPL prompts now support hexadecimal foreground (`[#rrggbb]`) and background (`[bg:#rrggbb]`) colours. Each directive styles the prompt text that follows it.
- Interactive `snow sql` completes SQL keywords, functions, and data types when you press Tab. Completions appear only on Tab, not while typing. Set `[cli] auto_completion = false` in `config.toml` to turn this off.
- Per-command `--help` now includes **Usage notes**, **Examples**, and **Related topics** when those sections are defined for the command. Disable them with `enable_command_docs_in_help = false` under `[cli.features]` in `config.toml` or `SNOWFLAKE_CLI_FEATURES_ENABLE_COMMAND_DOCS_IN_HELP=false`.
- Per-command `--help` now lists global and connection flags by name instead of full option panels. Use `--help-all` on a command for the previous full option list, or `snow --help` for descriptions. Disable condensed help with `enable_condensed_command_help = false` or `SNOWFLAKE_CLI_FEATURES_ENABLE_CONDENSED_COMMAND_HELP=false`.
- Tab in `snow sql` also completes databases, schemas, tables, views, and columns visible to the current session. An empty prefix does not run an unbounded SHOW. `!rehash` clears the in-session object cache.

### Fixes and improvements

- `snow sql` no longer aborts a statement whose text contains Rich-markup-like tokens (for example `[/x]`). The statement is echoed and executed as written. The same applies to streamed SPCS image-build and remote-build log lines.
- `snow --info` now reports `snowflake_connector_python_version`, the installed `snowflake-connector-python` version, so support and debugging can see which connector the CLI is running against.
- Upgraded the Python interpreter embedded in Linux binaries from 3.10.21 to 3.10.22.
- Files the CLI creates and files downloaded from a stage (`snow stage get`, `snow git copy`, `snow dcm --save-output`) are now restricted to the current user, including on Windows. Existing files in the download directory are left unchanged.
- The `installation_source` value on `snow --info` for a curl|sh / irm|iex install is now `direct-install` (was `snowflake-managed`). `snow --version` is unchanged.

## Version 3.28.0 (Sep 28, 2026)

### New additions

- `snow feature` is now available in preview. This command group manages declarative feature-store objects in Snowflake (`init`, `sync`, `plan`, `apply`, `list`, `describe`, `online-service` (`status`/`create`/`drop`), `ingest`, `query`). It is hidden by default; enable it with the `ENABLE_FEATURE_STORE` feature flag (`SNOWFLAKE_CLI_FEATURES_ENABLE_FEATURE_STORE=true` or `[cli.features] enable_feature_store = true` in `config.toml`). It requires the `snowflake-ml-python[feature_store]` library.
- Environment variable support for dbt projects is now generally available. `snow dbt deploy` accepts `--env-file-dir`, which injects an `env.yml` from outside the project source into the deployed project root, and `--default-env` / `--unset-default-env`, which set or clear the environment block from `env.yml` that the project compiles and executes with by default. `snow dbt execute` accepts `--env` to select an environment at execution time (`NO_ENV` skips `env.yml` entirely), `--env-vars` to override individual variables with a YAML/JSON object of uppercase `DBT_*` keys and string values, and `--use-shell-env-vars` to forward exported `DBT_*` shell variables, which `--env-vars` overrides on collision. Variables passed either way appear in the query text and query history, so keep credentials in the `secrets:` block of `env.yml` instead.
- Writeback and auto-compile settings for dbt projects are now generally available. `snow dbt deploy` accepts `--default-writeback` / `--no-default-writeback` and `--auto-compile` / `--no-auto-compile`, which set and persist on the project whether results are written back and whether it is compiled on deploy; omit them to leave the existing setting unchanged. `snow dbt execute` accepts `--writeback` / `--no-writeback` to override writeback for a single run (place it before the dbt command).
- Stage imports for `snow dbt execute` are now generally available. The repeatable `--import` option adds an `IMPORTS` clause to the run; each value is a stage path (`@stage/s1`), a `snow://dbt` project URL, or one of the `SYSTEM$DBT_GET_LAST_RUN_TARGET`, `SYSTEM$DBT_GET_LAST_SUCCESSFUL_RUN_TARGET`, `SYSTEM$DBT_GET_LAST_FAILED_RUN_TARGET`, or `SYSTEM$LOCATE_DBT_ARTIFACTS` functions, optionally aliased to a target folder with `as <folder>`.
- The default output format is configurable via `cli.output_format` in `config.toml` or the `SNOWFLAKE_CLI_OUTPUT_FORMAT` environment variable (`TABLE`, `JSON`, `JSON_EXT`, or `CSV`). `--format` on the command still overrides it.
- `snow spcs service remote-build`, `remote-build-status`, and `remote-build-history` are now generally available.
- `snow dbt deploy` now also accepts `--git-url`, recording the repository URL in the project’s `last_deployed_from` metadata alongside `--git-commit`/`--git-branch`. Like those flags, it is auto-detected from the GitHub Actions environment (`GITHUB_SERVER_URL`/`GITHUB_REPOSITORY`) when not explicitly specified.
- `snow dbt execute` now accepts the `source`, `docs`, `clean`, `debug`, `ls`, and `deps_compile` commands (for example `snow dbt execute <project> source freshness` and `snow dbt execute <project> docs generate`), matching the set of commands the Snowflake backend already supports. These previously failed with a CLI “No such command” error even though the server accepted them.
- `snow helpers clean-installer-path` cleans up the PATH entries that older macOS installers left behind in shell startup files, which can keep an outdated `snow` ahead of the current one. It reports what it would remove by default; `--apply` removes the entries and backs up every file it changes.
- A `grants:` entry in `snowflake.yml` now accepts `user:` in place of `role:`, so `snow streamlit deploy` can grant an app to an individual user (UBAC) as well as to a role. Each entry needs exactly one of the two.
- `snow sql` now reports `Time Elapsed: <seconds>s` after each synchronous SQL submission in the interactive REPL, including the time needed to display results.
- For the `dcm` plugin, assets defined in the manifest file are uploaded. `assets:` is a mapping of names to either `path` (one file, directory, or glob) or `paths` (a list of them), all relative to the project root.
- A Streamlit entity in `snowflake.yml` accepts a `sharing:` list, each entry naming a `role:` or a `user:` and optionally `with_grant_option: true`. `snow streamlit deploy` grants USAGE on the app to every entry. This is the key Snowsight Workspaces already writes when an app is shared there, which the CLI previously rejected as an unsupported field.
- `grants:` is the canonical spelling and `sharing:` the older one; a `sharing:` entry means the same as a `grants:` entry whose privilege is USAGE. Writing the same grant under both keys deploys it once rather than failing, comparing names the way Snowflake resolves them.
- `snow streamlit share` accepts `--to-user`, sharing the app with an individual user (UBAC) rather than a role. Repeat the option to share with several users. The share is also recorded under the matching entity’s `grants:` in `snowflake.yml`, so the next `snow streamlit deploy` keeps it. The role argument stays positional, so existing invocations are unaffected.
- `snow streamlit share` accepts `--with-grant-option`, so the grantee can share the app onward.
- `snow streamlit share` accepts `--grant-location-usage`, which also grants the grantee USAGE on the database and schema holding the app. A refusal is reported as a warning and the app grant stands, since it does not depend on those.
- A `grants:` entry in `snowflake.yml` accepts `with_grant_option: true`, so a project file can record a share the grantee may pass on, and `snow streamlit deploy` issues it as `GRANT ... WITH GRANT OPTION`.

### Fixes and improvements

- A failed Snowflake login is reported as a connection error, not as invalid connection configuration. Server-side messages such as a Duo lockout keep their original wording instead of being wrapped as a config problem.
- Telemetry no longer opens a Snowflake connection on its own. Under `externalbrowser` or OAuth authorization-code authentication, commands that never touch Snowflake — such as `snow connection list`, `snow app bundle`, and `snow sql --help` — no longer open a browser tab, and no longer hang in headless or CI runs waiting for one that cannot appear.
- Upgraded GitPython from 3.1.59 to 3.1.62.
- The default upload-concurrency budget for recursive stage uploads (`cli.stage_upload_workers`) is now 32, up from 16. This speeds up every command that uploads a directory tree to a stage — `snow stage copy --recursive`, `snow dcm deploy`, `snow dcm plan`, `snow dbt deploy`, `snow spcs service build-image` — by roughly 16-28% on trees with many nested folders. Set `cli.stage_upload_workers` (or `SNOWFLAKE_CLI_STAGE_UPLOAD_WORKERS`) to restore the previous value.
- Grantee names in `grants:` are quoted only where SQL requires it, so a role or user whose name is not a bare identifier — an email address, for instance — no longer produces a syntax error.
- A `privilege:` in `grants:` is now validated: it must be a privilege name — one or more unquoted-identifier words, such as `USAGE` or `IMPORTED PRIVILEGES`. Anything else is rejected before the project file is used.
- A whitespace-only `role:` or `user:` in `grants:` is now treated as absent and reported, rather than emitted as a quoted blank name.
- Upgraded snowflake-connector-python from 4.7.3 to 4.7.5.
- `snow --info` now reports `installation_source` (`pypi`, `binary`, or `snowflake-managed`) so support and agents can see how the CLI was installed. `snow --version` is unchanged.
- The macOS `.pkg` installer no longer appends `export PATH=` to every user startup file on each upgrade. A machine-wide install (including Homebrew Cask) writes `/etc/paths.d/snowflake-cli` and an install under `/Users/<name>/` adds one marked PATH block to `.zprofile` for zsh or updates the first existing login profile (`.bash_profile`, `.bash_login`, or `.profile`) for bash. Duplicate lines from older installers stay until you remove them yourself.
- OAuth connection failures now explain when silent refresh or credential caching is disabled, or when a raw token must be renewed by the application that supplied it. Authentication defaults and retry behavior are unchanged.
- Leaving the `snow sql` REPL (and one-shot `snow sql` that only scheduled async queries) now completes as a successful command, so the upgrade banner may appear on exit, matching other `snow` commands.

## Version 3.27.0 (Sep 09, 2026)

### Backward incompatibility

- `snow streamlit deploy` now rejects a `runtime_name` in `snowflake.yml` that the CLI does not recognize, rather than dropping it from the DDL and deploying onto whichever runtime the account defaults to. Supported values are `SYSTEM$ST_CONTAINER_RUNTIME_PY3_11` and `SYSTEM$WAREHOUSE_RUNTIME`, matched ignoring case and surrounding whitespace.
- An empty or whitespace-only `runtime_name` or `compute_pool` is now an error, where both were previously treated as unset and deployed. Omit the key entirely instead.
- Because the accepted runtime values are a fixed list, a runtime released after your CLI version is rejected until you upgrade.
- A `runtime_name` that was previously accepted and ignored now takes effect, including on apps that already exist. If a deployed app runs on a different runtime than `snowflake.yml` specifies, the next `snow streamlit deploy` issues `ALTER STREAMLIT ... SET RUNTIME_NAME` and moves it, so review `runtime_name` in existing project files before upgrading.
- An app moved onto `SYSTEM$WAREHOUSE_RUNTIME` keeps whatever compute pool it had, since there is no way to detach one, but Snowflake ignores the property for that runtime so the leftover has no effect.

### New additions

- `snow sql` REPL accepts an opt-in custom prompt via `--prompt-format` or a quoted `cli.prompt_format` string in `config.toml`. The default remains unchanged at `" > "`. Supported placeholders are `[user]`, `[host]`, `[account]`, `[role]`, `[warehouse]`, `[database]`, `[schema]`, and `[connection]`; they match ignoring case (`[USER]` is the same as `[user]`). `\n` is a newline; `\[`, `\]`, and `\\` are literal `[`, `]`, and `\`. Unrecognised `[...]` tokens are dropped from the prompt and reported with a warning when the REPL starts, rather than rendered as literal text; this reserves the `[...]` namespace for later extensions. Colour directives such as `[#rrggbb]` and `[bg:#rrggbb]` are part of that namespace and are dropped in this version.
- `snow snowpark build` now collects a project’s dependencies from `pyproject.toml` when the project has no `requirements.txt`, so `snow snowpark deploy` picks them up as before. The `dependencies` key of the PEP 621 `[project]` table is read; optional dependencies (extras) are not. A project that has a `requirements.txt` still builds from it, and `pyproject.toml` is then ignored; the build says so when `pyproject.toml` also declares `[project]` dependencies. Dependencies declared as dynamic metadata (`dynamic = ["dependencies"]`) cannot be resolved and are reported as such.

### Fixes and improvements

- Upgraded tomlkit from 0.13.3 to 0.15.1, which fixes ~O(n^2) parsing of `config.toml`/`connections.toml`. Large config files were parsed in seconds and re-parsed several times per command, adding noticeable startup latency to every `snow` invocation; parsing is now effectively instant regardless of file size.
- `snow streamlit deploy` now includes `runtime_name` from `snowflake.yml` in the generated `CREATE STREAMLIT` DDL; previously only `SYSTEM$ST_CONTAINER_RUNTIME_PY3_11` reached it and every other value was dropped without a warning. This matters now that BCR-2342 makes the container runtime the default, since an app requesting the warehouse runtime was created on the container runtime instead.
- `snow streamlit deploy` matches a recognized `runtime_name` ignoring case and surrounding whitespace, then emits it in canonical form, so project-file formatting no longer reaches the DDL. `compute_pool` is trimmed the same way.
- `snow streamlit deploy` now accepts `SYSTEM$ST_CONTAINER_RUNTIME_PY3_11` without a `compute_pool`, since Snowflake supplies a default pool, and accepts `compute_pool` without a `runtime_name` by inferring the container runtime. Both were previously rejected.
- `snow streamlit deploy` omits `COMPUTE_POOL` when `runtime_name` is `SYSTEM$WAREHOUSE_RUNTIME`, which does not run on a pool, and warns that the pool is ignored.
- `snow streamlit deploy` now warns rather than staying silent when `--legacy` or a `ROOT_LOCATION` deployment cannot carry the requested `runtime_name`, and when a redeploy moves a running app onto a different runtime.
- Upgraded GitPython from 3.1.58 to 3.1.59.
- Upgraded snowflake-connector-python from 4.7.1 to 4.7.3.
- `snow streamlit deploy --replace` of an existing versioned SPCS v2 app now restarts the running Streamlit service after uploading files, so content-only updates show up without a Snowsight restart. First-time deploys, `CREATE OR REPLACE` conversions, and `--legacy` deploys are unchanged. Warehouse runtimes and no-op uploads (no file changes) are also unchanged.
- Security improvements

## Version 3.26.0 (Aug 31, 2026)

### New additions

- `snow connection test --enable-diag` now appends [SnowCD](https://docs.snowflake.com/en/user-guide/snowcd)-style per-endpoint connectivity checks (health, latency, certificate info, and an effective network policy summary) to the existing `SnowflakeConnectionTestReport.txt`. Stdout is unchanged. Pass `--print-diag` with `--enable-diag` to print that same report to stdout. Replaces the end-of-life SnowCD tool.
- `app.yml` (version 2) for Snowflake App Runtime projects is now generally available, and no longer needs a feature flag. `snow app setup` creates an `app.yml` for new projects. Existing `snowflake.yml` projects keep working as before.
- Git metadata support for `snow dbt deploy` is now available. `--git-commit` and `--git-branch` record the source commit and branch in the project’s `last_deployed_from` metadata. These values will also be auto-detected from GitHub Actions environments if no explicit flags are specified.

### Fixes and improvements

- `snow app deploy` for Snowflake App Runtime projects now explains a failure while preparing code storage in terms of the statement that actually failed. A missing database or schema is reported as such instead of as a missing privilege, a privilege error names only the grant that statement needs, and a rejected stage encryption type is named explicitly.
- `snow app deploy` for Snowflake App Runtime projects no longer surfaces a raw connector traceback when uploading code fails. The error now names the stage or workspace being written to, how many files had already uploaded, and what to do next. Failed file transfers, which were previously not caught at all, are reported the same way.
- `snow helpers detect-encoding` now detects when the Windows console isn’t configured for UTF-8 output (independent of the CLI’s own encoding settings) and points the user at the fix — `chcp.com 65001` for cmd.exe/Git Bash, or the docs for PowerShell 5.x. The CLI’s startup encoding warning surfaces the same note, but only when it isn’t already warning about a Python encoding mismatch — run `snow helpers detect-encoding` for the full picture.
- `snow app deploy` for Snowflake App Runtime projects no longer needs OWNERSHIP on the code stage and CREATE STAGE on the schema to redeploy. The upload used to start by dropping the stage and creating it again, so a role holding only WRITE could deploy once and then never again — and a role allowed to drop the stage but not create one lost the stage entirely. The stage is now only dropped when the deploying role can also recreate it; otherwise its contents are cleared, with a warning that files deleted from the project since the last deploy may survive on the stage.
- Snowflake App Runtime projects now use temporary code storage by default. `snow app setup` leaves `code_stage`/`code_workspace` out of `app.yml`, and `snow app deploy` provisions a temporary `<app>_CODE` stage (or a `<app>_CODE` workspace for personal databases, which don’t support stages) just for the build and drops it once the build finishes. Because the name is derived from the app, `--build-only` can still find and drop what `--upload-only` created. Set `code_stage` or `code_workspace` in `app.yml` to keep a persisted stage/workspace instead.
- Fixed `snow helpers check-version` failing with “Could not determine the latest Snowflake CLI version” when the local version cache file was corrupted. A corrupted or unreadable cache now falls back to a live network fetch instead of silently returning nothing.
- The passive new-version banner no longer blocks CLI startup. The version cache is refreshed in a background thread while the command runs, and the banner is shown after the command completes (including on `--help`, `--version`, and `--info`).

## Version 3.25.0 (Aug 24, 2026)

### New additions

- `snow connection add` now supports `--client-store-temporary-credential`, which writes `client_store_temporary_credential = true` to the new connection in `config.toml`.
- `snow sql --local-only` default can now be set via the `SNOWFLAKE_CLI_SQL_LOCAL_ONLY` environment variable. When unset, the default remains `false`.
- `snow app events` now accepts `--instance <N>` (Snowflake App Runtime only) to retrieve live container logs from a specific service instance. Useful when horizontal scaling is active and more than one instance is running. Defaults to instance 0 when the flag is omitted.
- The `snow app` commands now support an `app.yml` (version 2) for Snowflake App Runtime projects; when present it drives the flow instead of `snowflake.yml` (the Native App flow is unchanged). Its `targets` block declares named per-environment deployments, and a new `--target` flag on `deploy`, `open`, `events`, `teardown`, and `validate` selects which one to use. `snow app deploy` runs an upload, build, and deploy pipeline, in that order, that can be limited to a single phase with `--upload-only`, `--build-only`, or `--promote-only`.
- `dbt_projects_profiles.yml` support in `snow dbt deploy` is now generally available. When the profiles directory contains a `dbt_projects_profiles.yml`, it takes precedence over `profiles.yml` and is staged into the deployed project under its own name. The profiles directory is the one given by `--profiles-dir`, or the project root when that option is omitted, so projects that already contain a `dbt_projects_profiles.yml` alongside `profiles.yml` will now deploy with the former and emit a warning.

### Fixes and improvements

- A `snow app` command no longer fails because it could not clean up after itself. If a leftover file cannot be deleted (common on Windows, where an editor or antivirus can be holding it), the command still succeeds and warns which directory was left behind. When the bundle directory cannot be cleared before bundling, the command now stops with an explanation of what to do instead of a permissions error.
- `snow app` commands no longer delete anything in a Snowflake App Runtime project’s `output` directory apart from the bundle they created there. A project that keeps its own build results, exports or notebook output under `output` lost them to a command that only meant to bundle.
- `snow app events` for Snowflake App Runtime projects can now return more events by requesting a higher `--last` value.
- `snow app deploy` with workspace-backed storage now builds from `versions/live/` (the current working state) instead of the last committed version. In the Workspaces editor, files auto-save to the live version continuously; reading `versions/last` during the build phase caused stale content to be deployed when running from a live workspace session.
- DCM projects: the `snow dcm preview`, `snow dcm refresh`, and `snow dcm test` commands are not yet generally available. They are now hidden from `--help` unless the `enable_dcm_preview_features` CLI feature flag is enabled, so they no longer appear in `snow dcm --help` without an explicit opt-in.
- `snow dcm plan` now tracks the server’s own progress, like `snow dcm deploy` already does: its `RENDER`, `COMPILE` and `PLAN` steps advance as the backend reports each phase. Previously `RENDER` and `COMPILE` completed instantly and the rest of the run showed as a single `PLAN` spinner.
- `snow dcm deploy`, `snow dcm plan` and `snow dcm purge` no longer require an active warehouse. Progress tracking read the result with `RESULT_SCAN`, which requires a warehouse.
- `snow dcm deploy`, `snow dcm plan` and `snow dcm purge` now wrap a change line too wide for the terminal, with its continuation aligned under the change instead of breaking back to the left margin. The file list shown while uploading uses the same tree guides as the changeset.
- `snow streamlit deploy --replace`: fixed a crash when replacing a legacy `ROOT_LOCATION` Streamlit app with a versioned deployment.
- Upgraded `GitPython` from 3.1.57 to 3.1.58.
- Upgraded the Python interpreter embedded in Linux binaries from 3.10.16 to 3.10.21.
- Upgraded pip from 26.1.2 to 26.2.1.

## Version 3.24.1 (Aug 06, 2026)

### Bug fixes

- The `--env-file` (`-e`) option for `snow dcm deploy`, `snow dcm plan`, and `snow dcm preview` is not yet generally available. It is now hidden from `--help` output unless the `enable_dcm_project_env_vars` feature flag is enabled. This corrects a bug introduced in version 3.24.0 where the option was visible without requiring any opt-in.

## Version 3.24.0 (Aug 04, 2026)

### Breaking changes

- `snow app` commands for Snowflake App Runtime projects now always operate on `APPLICATION SERVICE` objects and no longer fall back to SPCS `SERVICE` objects. Apps still deployed as legacy SPCS services are no longer supported by these commands.

### New features and updates

- `snow dcm` commands are now generally available. The `snow dcm preview` and `snow dcm test` commands remain in public preview.
- Added `--delta` to `snow dcm plan` to process only statements changed since the last deployment, plus statements potentially impacted by those changes.
- `snow dcm deploy`, `snow dcm plan`, and `snow dcm preview` now support environment variables and secrets declared in a project manifest’s `templating.env_vars` and `templating.env_secrets` sections. Declared values are collected from the shell environment, or from a `.env` file passed with `--env-file` (`-e`). When a name is declared in both, the shell value wins. Values are forwarded to the server. This capability isn’t generally available yet; enable the `enable_dcm_project_env_vars` feature flag to use it. For more information, see version 3.24.1.
- `snow dcm deploy`, `snow dcm purge`, `snow dcm plan`, `snow dcm preview`, and `snow dcm test` now show live, per-step progress as an interactive checklist instead of a single generic spinner.
- `snow dcm` commands now summarize uploaded files as a tree beneath the upload step, instead of listing every file on its own line.
- `snow dcm plan`, `snow dcm deploy`, and `snow dcm purge` now render each altered object’s changes as an indented tree, showing added, modified, and removed columns, constraints, grants, and other properties with previous and new values, instead of only the object name. Long or multi-line values are collapsed to a single line.
- `snow dcm` commands run with `--save-output` now write artifacts directly into the `out/` directory, with each command’s response in `out/<command>_result.json`, instead of nesting them under a per-command subdirectory. The `out/` directory is recreated empty at the start of every such run.
- Recursive stage uploads now upload directories concurrently instead of one at a time. This applies to every command that uploads a directory tree to a stage (for example, `snow stage copy --recursive`, `snow dcm deploy`, `snow dcm plan`, `snow dbt deploy`, and `snow spcs service build-image`). Total upload concurrency is bounded by the `SNOWFLAKE_CLI_STAGE_UPLOAD_WORKERS` setting (config key `cli.stage_upload_workers`, default 16; set to 1 to restore the previous serial behavior). For `snow stage copy`, this budget is shared with `--parallel` rather than multiplied by it, so existing invocations don’t spawn more threads than before.
- Added the `snow spcs service remote-build`, `remote-build-status`, and `remote-build-history` commands to submit and track SPCS image and app builds through the remote build REST API. These commands are hidden by default and gated by the `enable_spcs_remote_build` CLI feature flag.
- Added optional `--validation-profile` to `snow spcs service remote-build` (for example, `ML_JOB`, `NOTEBOOK`). The value is forwarded as `validation_profile` on `POST /api/v2/remote-build/execute` so the image builder can select a pre-baked validation ruleset. When omitted, no image validation is requested. Ignored for `--build-type app`.
- Added the `snow helpers check-version` command to report the installed Snowflake CLI version alongside the latest published version and whether an upgrade is available. Use `--refresh` to bypass the local cache and query PyPI/Homebrew directly.
- Added the `snow dbt copy` command to copy files between a local directory and a stage, or between stages, for a dbt project. It’s an alias of `snow stage copy` and supports the same options (`--recursive`, `--overwrite`, `--parallel`, `--auto-compress`, `--refresh`).
- `snow app events` now surfaces app health telemetry for Snowflake App Runtime projects. Use `--type log|metric|lifecycle` to select the telemetry stream (default `log`). The `--since` and `--until` options for Snowflake App Runtime projects now accept relative shorthand (for example, `30m`, `6h`, `2d`) or absolute UTC timestamps, and switch logs to the historical event table. Use `--metric cpu|memory|network` to narrow metric output and `--raw` to emit unconverted values.
- Upgraded `GitPython` from 3.1.50 to 3.1.57.
- `snow app` commands (`validate`, `open`, `events`, `deploy`, `teardown`) now resolve their database and schema from the active connection like other CLI commands, so a bare `USER$` database configured in `snowflake.yml` is expanded to the caller’s personal database.

### Bug fixes

- A `USER$` database resolved from the active connection is now expanded to the caller’s personal database (`USER$<username>`) when the connection specifies a username.
- `snow app setup` and `snow app deploy` now default to a workspace for code storage on all databases, falling back to a stage if a workspace can’t be used.

## Version 3.23.0 (Jul 16, 2026)

### New features and updates

- `snow spcs service events` is now generally available. The command now returns service-level and service-instance-level platform events in addition to container-level events. The `--container-name` and `--instance-id` filters are now optional; omit them to retrieve all events for the service.
- Added a `--watch` flag to `snow app open` for Snowflake App Runtime projects. With `--watch`, the command no longer fails when the app service doesn’t exist yet; it polls until the service is created and its endpoint is ready before opening (or printing) the URL.
- `snow app --help` is now context-aware: when the current project’s `snowflake.yml` unambiguously targets one app family (Native Apps or Snowflake App Runtime), the help listing hides the other family’s commands. Hidden commands remain fully runnable, and shell completion reflects the same filtering.
- Upgraded `snowflake-connector-python` from 4.6.0 to 4.7.1.
- Upgraded `snowflake-snowpark-python` from 1.41.0 to 1.53.0.

### Bug fixes

- `snow app deploy` now drops the code stage before recreating it only when the stage already exists. A first deploy no longer issues `DROP STAGE` unnecessarily, which allows a role with only `CREATE STAGE` (and not `OWNERSHIP`) to deploy successfully.

## Version 3.22.1 (Jul 14, 2026)

### Bug fixes

- Fixed `snow streamlit deploy` incorrectly attempting to UNSET schema-inherited governance tags that the deploying role has no APPLY privilege on when re-deploying an app. Omitting the `tags` property from `snowflake.yml` now leaves directly-set tags untouched; use `tags: []` to explicitly clear all directly-set tags.

## Version 3.22.0 (Jul 07, 2026)

### New features and updates

- Added a `tags` field to the Streamlit entity so that you can set object tags with `snow streamlit deploy`.
- `config.toml` and `connections.toml` files with `0644` permissions (readable by group or others) now emit a warning instead of a hard error when `SF_SKIP_TOKEN_FILE_PERMISSIONS_VERIFICATION=true` or `SKIP_TOKEN_FILE_PERMISSIONS_VERIFICATION=true` is set, aligning with the behavior of `snowflake-connector-python`. Files that are writable by group or others remain a hard error regardless of the environment variable.

### Bug fixes

- `snow app setup` now correctly preserves case-sensitive (double-quoted) identifiers in the generated `snowflake.yml`. Previously, values such as `"lower_db"` were silently stripped of their surrounding quotes, which caused Snowflake to uppercase the identifier and fail to locate the object.
- `snow app setup` no longer writes `build_compute_pool` or `service_compute_pool` to the generated `snowflake.yml`, and no longer reads the `DEFAULT_SNOWFLAKE_APPS_BUILD_COMPUTE_POOL` or `DEFAULT_SNOWFLAKE_APPS_SERVICE_COMPUTE_POOL` account parameters. Snowflake App Runtime services now always run on server-managed compute pools. Existing projects that set these fields in `snowflake.yml` continue to be honored by `snow app deploy`.
- `snow app setup --dry-run` now exits with code 0 while still printing the same setup validation errors that a non-dry-run invocation surfaces.
- `snow app deploy` now supports a separate `service_eai` field on `snowflake-app` entities for newly created application services. When `service_eai` isn’t set, deploy continues to fall back to `build_eai` for backward compatibility.
- `snow dbt deploy` now preserves the original key order in `profiles.yml` instead of reordering keys alphabetically.
- `snow app setup` and `snow app deploy` now resolve their Snowflake App Runtime defaults through the `SYSTEM$GET_APPLICATION_SERVICE_DEFAULTS()` system function, and automatically fall back to the previous `SHOW PARAMETERS`-based resolution on accounts where that function isn’t yet available.
- Fixed `snow app events` and `snow app setup --dry-run` crashing on Windows with an uncaught `UnicodeEncodeError` when their output contained non-ASCII characters (for example, emoji, box-drawing characters, or accented text). The `snow app` commands now render output as UTF-8 instead of the platform default code page.

## Version 3.21.0 (Jun 24, 2026)

### New features and updates

- Added a `cli.encoding` configuration section (and matching `SNOWFLAKE_CLI_ENCODING_*` environment variables) to control text encoding in three areas: `file_io` for reading and writing project files (such as SQL files and `snowflake.yml`), `subprocess` for decoding the output of external processes (such as Docker and pip), and `stdout` for encoding CLI output written to standard output. Setting all three to `utf-8` ensures correct Unicode handling on Windows systems where the platform default encoding isn’t UTF-8. For more information, see [Configuring Snowflake CLI](/developer-guide/snowflake-cli/connecting/configure-cli).
- Added the `snow helpers detect-encoding` command, which shows the encoding configuration for the current environment and flags any discrepancies that could corrupt files when sharing projects across platforms. Run it after an encoding warning to see the full details and recommended remediation steps.
- Added the `--no-prompt-exit-repl` option (and matching configuration setting) to skip the exit confirmation prompt in the SQL REPL.
- Added the `--server-session-keep-alive` global connection option (with the matching `SNOWFLAKE_SERVER_SESSION_KEEP_ALIVE` environment variable and `server_session_keep_alive` configuration key) that prevents Snowflake from closing idle sessions. This is useful for long-running operations or connections held open between multiple operations.

### Bug fixes

- Fixed REST API object operations (for example, `snow object create`) crashing with `ModuleNotFoundError: No module named 'snowflake.connector.vendored'` when running against the Snowflake Universal Driver (connector-python v5). HTTP error handling now works on both connector v4.x and the Universal Driver v5.
- Renamed the `--deploy-only` option of `snow app deploy` to `--promote-only`. The previous `--deploy-only` name continues to work as a hidden alias for now, but this backward compatibility is temporary and will be removed soon.
- The `snow app setup --compute-pool` option and the `build_compute_pool` and `service_compute_pool` fields of a `snowflake-app` entity are now hidden and undocumented (omitted from `--help` and from the generated project-definition JSON Schema). They remain fully functional: `snow app setup` and `snow app deploy` still honor the `DEFAULT_SNOWFLAKE_APPS_BUILD_COMPUTE_POOL` and `DEFAULT_SNOWFLAKE_APPS_SERVICE_COMPUTE_POOL` account parameters and any compute pools configured in `snowflake.yml`.
- `snow streamlit deploy --replace` now uses `ALTER STREAMLIT ... SET` instead of `CREATE OR REPLACE STREAMLIT` when the app already exists, preserving existing grants and permissions on the object.
- `snow app setup` and `snow app deploy` now default to a workspace (instead of a stage) for app code whenever the resolved destination is a personal database (`USER$<user>`), which doesn’t support stages. An explicitly configured `code_stage` is still honored, with a warning when the destination is a personal database.
- `snow app setup` now honors the `--warehouse`, `--database`, and `--schema` connection options as explicit overrides for the generated `snowflake.yml`, taking precedence over account parameters and connection defaults. When you specify `--database`, you must also specify `--schema`.
- The `build_eai` field of a `snowflake-app` entity can now be specified as a bare string (for example, `build_eai: MY_EAI`) in addition to the existing object form.
- Fixed `snow app` commands (for example, `snow app deploy` and `snow app validate`) failing on Windows with a `UnicodeDecodeError` when `snowflake.yml` contained non-ASCII characters. The `snow app` command group now defaults to reading and writing `snowflake.yml` as UTF-8. An explicit `cli.encoding.file_io` setting still takes precedence.
- Fixed `snow app deploy` failing on Windows, and failing when directory names contain glob metacharacters (for example, Next.js dynamic-route directories such as `[id]` or `[...slug]`), by escaping local file paths before they’re passed to `PUT`.
- `snow app deploy` now drops and recreates the code stage before uploading (instead of clearing it with `REMOVE`), uploads app code one file at a time while preserving the directory structure, and uploads files in parallel (up to five at a time).
- `snow dcm` commands now use the system temporary folder to bundle project files before uploading, rather than creating and then dropping an `output` project directory.
- `snow dbt` no longer rejects valid `--dbt-version` values (for example, `2.0.0-preview.175`) that don’t match a hard-coded client-side pattern. Versions are now validated against the server’s supported list.
- Fixed `snow app setup` incorrectly treating system-default parameter values as admin-configured values after running `ALTER ACCOUNT UNSET` on the compute-pool account parameters.
- Upgraded `pip` from 26.1.1 to 26.1.2.

## Version 3.20.0 (Jun 08, 2026)

### New features and updates

- Added the `--protocol` option (with the matching `SNOWFLAKE_PROTOCOL` environment variable and `protocol` configuration key) to `snow connection add` and the global connection overrides. This option selects `http` or `https` as the connection protocol without editing `config.toml`, which is primarily useful for local development against `http` deployments.
- Added the `snow helpers generate-project-schema` command to emit a JSON Schema for the `snowflake.yml` project definition file. The output follows [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12/schema) and can be used by editors (for example, VS Code with the YAML extension) or CI pipelines to get completion and to catch structural mistakes such as unknown keys, wrong types, and missing required fields before a deploy. Use the `--definition-version` option to select the project definition version (`1`, `1.1`, or `2`; the default is `2`) and the `--output-file` (`-o`) option to write the schema to a file.

### Bug fixes

- Fixed `TooManyFilesError` during `snow streamlit deploy` when `main_file` is a descendant of a directory listed in `artifacts`.
- Fixed `snow sql` table output rendering as a series of `|` characters when selecting many columns into a non-terminal destination, for example piped or redirected output.
- Fixed `get_account_identifier()` and `snow spcs service build-image` to raise a clear, user-visible error when `CURRENT_ORGANIZATION_NAME()` or `CURRENT_ACCOUNT_NAME()` returns no row or a NULL value, instead of a cryptic `TypeError` or `AttributeError`.
- `snow dcm list-deployments` and `snow dcm drop-deployment` now wrap the project name in `IDENTIFIER(...)`, matching the other DCM subcommands. Fully qualified and quoted project names are now handled consistently.
- `snow app setup` and `snow app deploy` now verify that the current role can deploy to the account-configured destination (the `DEFAULT_SNOWFLAKE_APPS_DESTINATION_DATABASE` and `DEFAULT_SNOWFLAKE_APPS_DESTINATION_SCHEMA` account defaults) before using it. When the role is missing the required privileges, the commands fall back to your personal database and print a warning that lists the missing grants.
- Updated `snowflake-connector-python` to version 4.6.0.

## Version 3.19.0 (May 26, 2026)

### New features and updates

- Added a `--local-only` option to `snow sql` (and the interactive REPL it launches) that restricts the `!source` and `!load` directives to local SQL files. When set, `!source`/`!load` directives that reference `http://` or `https://` URLs are rejected instead of being fetched. Local file paths are unaffected, and the restriction also applies transitively to nested `!source` directives reached from sourced files. Use this option in environments where SQL inputs should not trigger outbound network requests, or when running SQL files whose content should be reviewed locally before execution.

## Version 3.18.0 (May 20, 2026)

### New features and updates

- Added the `snow streamlit logs` command to stream live logs from a Streamlit-in-Snowflake app running on the SPCSv2 container runtime. Supports `--tail` for historical lines, `--name` to target apps without a project definition, and honors the global `--format` option (plain, JSON, or CSV) for downstream piping.
- Updated `snowflake-connector-python` to version 4.5.0.
- Updated `gitpython` to version 3.1.50.
- Upgraded `pip` to version 26.1.1.

### Bug fixes

- Fixed the macOS arm64 installer incorrectly requiring Rosetta 2. The `Distribution.xml` package metadata now declares `hostArchitectures="arm64,x86_64"`, so the installer is recognized as native on Apple Silicon.
- Fixed `snow spcs service build-image` on Azure accounts to work with stages that use the `SNOWFLAKE_FULL` encryption type.
- Fixed Snowsight URL generation (used by `snow streamlit deploy`, `snow streamlit get-url`, `snow app run`, `snow notebook`, and similar commands) for accounts whose host is 4-part (for example, `<account>.us-east-1.snowflakecomputing.com`) or 5-part with a cloud suffix (for example, `<account>.<region>.aws.snowflakecomputing.com`). These hosts now resolve to the correct regioned Snowsight URL instead of raising a “host was missing or not in the expected format” error.
- Fixed `snow connection list` crashing with `AttributeError` when `config.toml` contains a scalar value directly under `[connections]`. Such entries are now skipped with a warning so valid connections are still listed.
- Fixed boolean connection parameters (`client_store_temporary_credential`, `oauth_disable_pkce`, `oauth_enable_refresh_tokens`, `oauth_enable_single_use_refresh_tokens`) being passed to the connector as raw strings when supplied via `SNOWFLAKE_*` or `SNOWFLAKE_CONNECTIONS_<name>_*` environment variables. Values like `false` and `0` are now correctly interpreted as `False` rather than truthy strings.
- Closed several SQL injection paths and improved input handling across the CLI:
  - Fixed SQL injection in `snow spcs service create`, `execute-job`, and `upgrade` where a `$$` sequence in a YAML spec file could break out of the dollar-quoted SQL literal.
  - Fixed SQL string literal escaping in `SHOW ... LIKE` patterns to use Snowflake’s standard single-quote doubling (`''`) instead of backslash escaping, which is not interpreted under the default `STANDARD_ESCAPE_SEQUENCES=FALSE` session setting.
  - Fixed SQL injection through `FQN.sql_identifier` (single quotes are now escaped).
  - Improved input handling in `snow cortex complete` and `snow cortex translate`.
  - Improved input handling in `snow git setup`, `snow connection` secret creation, and API integration creation.
  - Improved argument handling in SPCS service status and log commands.
  - Improved string handling in `CREATE STREAMLIT` SQL emitted by `snow streamlit deploy` and related commands.
  - Improved pattern handling for `--like` arguments to `snow object show`, `snow git show`, and `snow spcs image-repository list-images`.
- Improved file and path handling across the CLI:
  - Improved file handling in the `read_file_content` and `procedure_from_js_file` Jinja filters used during SQL template rendering.
  - Improved path handling in the Snowpark annotation processor (`nativeapp codegen snowpark`).
  - Improved path handling for post-deploy `sql_script` hooks.
  - Improved file handling in artifact bundling for `snow app` and `snow snowpark`.
- Improved the output of `repr(ConnectionContext)` and related debug logs to redact credentials.

## Version 3.17.1 (May 12, 2026)

### Bug fixes

- Encrypted private key files no longer require `PRIVATE_KEY_PASSPHRASE` to be set in the environment. The passphrase can now be read from `private_key_file_pwd` (the name used by `snowflake-connector-python`) or `private_key_passphrase` in `connections.toml` or `config.toml`. The `PRIVATE_KEY_PASSPHRASE` environment variable continues to take precedence when set. This also fixes a regression in 3.17.0 where commands using key-pair authentication with `private_key_passphrase` in `connections.toml` failed with `argument 'password': Cannot convert "<class 'str'>" instance to a buffer`.

## Version 3.17.0 (May 11, 2026)

### New features and updates

- The `snow app` command group now supports both Snowflake Native Apps (`application` and `application package` entities) and Snowflake Apps Deploy (`snowflake-app` entities). The entity type in `snowflake.yml` determines which flow is used, so shared subcommands such as `bundle`, `deploy`, `validate`, `open`, `events`, and `teardown` automatically select the correct behavior. The experimental hidden `snow __app` command group and the `ENABLE_SNOWFLAKE_APPS` feature flag have been removed.
- Added the `snow app setup` command for initializing a `snowflake.yml` file for a Snowflake Apps Deploy project.
- Added the `snow connection generate-workload-identity-token` command to generate a workload identity token for the current environment. Supports AWS, GCP, Azure, and OIDC providers via the `--workload-identity-provider` option or connection configuration.
- Added the `snow custom-image validate` command to validate custom Docker images against configured rules (entrypoint, environment variables, Python packages, and dependency health). Supports an optional `--scan-vulnerabilities` flag to run Grype vulnerability scanning.
- Added the `snow dcm purge` command to drop all the objects managed by the specified DCM Project. The project object itself is not dropped.
- DCM manifest targets now validate the `account_identifier` and `project_owner` fields. The CLI checks these against the current session and prints a warning on mismatch: `account_identifier` is checked for all manifest-based commands, and `project_owner` is checked for `snow dcm create`.
- Added the `--secondary-roles` option (and matching `SNOWFLAKE_SECONDARY_ROLES` environment variable and `secondary_roles` configuration key) to `snow connection add` and the global connection overrides. The value is forwarded to `snowflake-connector-python` and accepts `ALL` or `NONE`, so sessions can be pinned to the primary role without running `USE SECONDARY ROLES`.
- Added the `--force` option to `snow spcs service drop` to allow dropping services that contain block storage volumes.
- Significantly improved DCM file upload performance.
- Updated `snowflake-connector-python` to version 4.4.0. The 4.x series introduced stricter permission checks. In future versions of Snowflake CLI, strict configuration file permissions will become mandatory. To test whether your files have the correct permissions, set `SNOWFLAKE_CLI_FEATURES_ENFORCE_STRICT_CONFIG_PERMISSIONS=1` before running CLI commands.

### Bug fixes

- Fixed `snow streamlit deploy` failing with a collision error when a `pages/*.py` glob in `additional_source_files` overlaps with the automatically-included `pages/` directory. Overlapping glob patterns are now deduplicated during v1-to-v2 definition conversion.
- Fixed the error message when the `PRIVATE_KEY_PASSPHRASE` environment variable is set to an empty string.
- Fixed `SELECT *` output being corrupted when joined tables share column names. Duplicate column names are now disambiguated by appending a numeric suffix (for example, `NAME`, `NAME_2`).
- Fixed `snow connection generate-jwt` and `snow connection generate-workload-identity-token` failing with `Connection None is not configured` when used with `--temporary-connection`.
- Fixed duplicate `LOGIN_HISTORY` events (and `OVERFLOW_FAILURE_EVENTS_ELIDED` entries) previously emitted when a `snow` invocation was rejected by an authentication policy. The internal connection cache now remembers failed connect attempts and re-raises the original exception on subsequent accesses within the same process, instead of re-dialing Snowflake every time a command accesses the shared connection.
- Fixed session/master token connections created from environment variables or named connection configuration not enabling token keep-alive settings. This could cause follow-up commands to fail with `251007: Session and master tokens invalid`.

## Version 3.16.0 (Mar 19, 2026)

### New features and updates

- Added support for DCM commands in preview.
- Added the `--in-account` option to list commands (for example, `snow object list`, `snow stage list`). This option lists all objects of a given type in the account. Cannot be used together with the `--in` option.
- Added the **experimental** command `snow spcs service build-image` to build container images using an SPCS service. The command uploads the local build context to a stage, executes a build job, and streams logs in real time until completion. This command is experimental and subject to change.
- Added the `--async` option to the `snow spcs service execute-job` command to execute job services asynchronously without waiting for completion.
- Added the `--replicas` option to the `snow spcs service execute-job` command to specify the number of job replicas to run.
- Added the `--dbt-version` option to the `snow dbt deploy` and `snow dbt execute` commands. This option sets the dbt Core version on a dbt project object (`snow dbt deploy` command) or executes a dbt command on a specific dbt Core version without altering the dbt object (`snow dbt execute` commands).
- All authenticators (including `snowflake-jwt`, `username_password_mfa`, and `workload_identity`) are now case-insensitive.
- Changed how the fully qualified names for temporary stages are established for `snow dbt deploy`. The database and schema from the dbt project object’s fully qualified name now take precedence over those from the session.

### Bug fixes

- Fixed `snow stage copy --recursive` dropping database and schema qualifiers from fully qualified stage names, which caused the command to resolve stages against the connection’s default database instead of the one specified in the FQN.
- Fixed `snow streamlit deploy --prune` failing with an incorrect stage path format for Streamlit entities using versioned deployment. The `snow://` prefix is now correctly preserved through all stage path operations.
- Fixed a bug with `snow dbt deploy` where the dbt project uploaded files first and updated project properties afterward. This could cause deploys to fail if, for example, the project lacked external access integrations and dependencies were specified.
- Fixed the `snow stage copy` and `snow stage put` commands failing when a local directory path contains glob special characters (such as, square brackets in [id] or [slug]). The path is now escaped before glob expansion, so literal directory names are matched correctly.

## Version 3.15.0 (Feb 03, 2026)

### New features and updates

- Added the `--if-exists` option to the `snow object drop` command and object-specific drop commands (for example, `snow stage drop`) to drop objects only if they exist, preventing errors when dropping non-existent objects.
- Updated the project definition with supported Python versions aligned with `snowflake-connector-python`.

### Bug fixes

- Fixed git repository path parsing to allow quotes around both repository and branch names (such as `@"example-repo"/branches/"feature/branch"/*`).
- Fixed external browser authentication (`EXTERNALBROWSER`) for headless systems.
