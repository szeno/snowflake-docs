# Cortex Code changelog

This page documents notable changes to Cortex Code.

## 1.2.70 (Dec 11, 2026)

### Added

- Publish dashboards: `cortex artifact publish` now publishes `.dash` dashboards. A plain publish updates the dashboard the file is already bound to, or creates one. `--update` picks an existing dashboard to replace, and `--fork` creates a new one. After a publish, CoCo CLI writes the dashboard’s identity into the `.dash` file, so the file no longer looks unpublished in Workspaces and a later publish updates the same dashboard instead of creating a second one.
- Read artifact links: `cortex artifact read` now accepts a Snowsight artifact link, such as a `#/artifacts/<id>` or `#/coco/shared/<id>` URL on a `snowflake.com` host, as well as an artifact ID.

### Changed

- Faster startup with several MCP servers: CoCo CLI now connects MCP servers in parallel at startup, so startup waits only as long as the slowest server instead of the sum of all of them.
- MCP tools in headless runs: Headless runs, such as `--print` and stream-json, now wait up to 10 seconds for MCP servers to connect before sending the first prompt, so the first request includes their tools. `--mcp-wait` still waits up to 5 minutes, and that limit now also covers managed MCP server discovery. Set `COCO_MCP_WAIT_TIMEOUT_MS` to change either limit. Interactive sessions are unchanged.
- Narrower `find`, `awk`, and `tar` grants: An “Allow all `find` commands” approval, or the same for `awk` or `tar`, no longer approves forms that run code, write files, or delete files, such as `find -exec`, `find -delete`, `awk` with `system()` or a script file, and `tar --to-command`. CoCo CLI now asks about these and doesn’t offer a broad grant for them.
- Sensitive reads in auto mode: In auto mode, reading Snowflake credentials and connection files, conversation history, or common credential stores now goes through the auto mode classifier. If the classifier doesn’t allow the read, CoCo CLI asks you.
- `cortex dashboard render` requires the datasources format: `cortex dashboard render` no longer renders v1 `.dash` files, which put SQL inline in each tile. It exits with an error that tells you to convert the file to the datasources format. `cortex dashboard validate` still accepts v1 files.
- `--cloud` sessions describe the sandbox: In a `--cloud` session, the agent is now told about the cloud sandbox it works in, not your machine. Instruction files on your machine, such as `AGENTS.md` and `CLAUDE.md`, are no longer sent, and CoCo CLI says so at startup when it finds any.
- Local-only commands hidden in `--cloud` sessions: In a `--cloud` session, slash commands that act only on your machine, such as `/diff`, `/secrets`, `/sql-readonly`, and `/import-claude-config`, are now hidden, as `/mcp` and `/plugin` already were.
- Conversation search scope: Without `--origin`, `cortex conversations search` and `cortex conversations list` now return Cortex Code conversations only. Pass `--origin all` to include every origin.
- `python_repl` environment: The `python_repl` tool’s local kernel now gets the same environment variables as `bash` commands, so programs started from Python, such as `dbt`, see the same connection settings. Previously it got only a short list of variables.
- ACP agent profile per session: Setting the agent `profile` over ACP now changes only that session and is saved with it, so it’s restored when the session loads again. It no longer changes other sessions or `settings.json`. Subagents and `web_search` in the session now use the session’s profile.
- dbt verification: The agent no longer runs the dbt-verify subagent after every dbt task. It runs it after non-trivial dbt changes that it hasn’t already checked.
- Object discovery: When you ask CoCo CLI to find Snowflake objects, it now uses its bundled object discovery workflow by default.
- Faster startup with auto-apply profiles: Agent profile discovery now starts as soon as auto-apply profiles have signed in, instead of after they finish. Profiles that load skills from stages also check their stages in parallel.

### Fixed

- Managed MCP servers that refuse the session credential: When the gateway refuses the Snowflake session credential for one of your account’s managed MCP servers, CoCo CLI now signs in with the gateway’s OAuth on the same URL. Previously, the server failed with `Authentication required` (401) and stayed off.
- Secret references later in a command: A stored secret reference such as `VAR="<key>"` works only at the start of a bash command. When one appears later in the command, the bash tool now refuses to run it and tells you to move the reference to the front. Previously, the command ran with the placeholder text as the value. A leading reference with spaces before it or single quotes around the key is now also injected.
- `sql_execute` on another connection: `sql_execute` on a connection other than the active one no longer fails with `Cannot recover child session for unknown connection`.
- Hooks for subagent tool calls: `PreToolUse` hooks now run for tool calls that a subagent makes inside `direct_tool_calling` or `python_repl`. Previously these calls skipped hooks. A hook that stops one of these calls now ends the subagent’s turn.
- Images from MCP tools: Images returned by MCP tools now reach the model as images. Previously, images from a local MCP server were sent as base64 text, and images from SDK-hosted MCP servers were dropped.
- Images in queued messages: Images attached to a message you send while a turn is running, including `@path` image mentions, are no longer dropped.
- Long sessions with many images: Images and PDFs in tool results now count toward history pruning, and the total size of media in a request is capped, so long sessions with many images no longer fail at the model provider’s request size limit.
- Images and PDFs through `coco.tool()`: In `python_repl`, reading an image or PDF through `coco.tool()` now returns the image or document to the model instead of only its file name.
- `--session-id` in interactive sessions: An interactive session now uses the ID you pass with `--session-id`, so `--resume <id>` finds it later. Hooks in a file you pass with `--config` now load as user hooks.
- ACP turns that end in an error: When a model error ends a turn after some text has streamed, ACP clients now receive the error instead of a normal end of turn.
- Pasted text lost: Pasted text that’s collapsed to `[Pasted text ...]` is no longer lost when you cut its marker and paste it back, for example with `Ctrl+K` and `Ctrl+Y`, or undo after deleting it.
- Wrong command from the slash menu: Typing a command quickly and pressing Enter, for example over SSH, no longer runs a different command from the slash menu.
- Tab in session search: Pressing Tab while searching in the `/resume` picker now switches tabs. Previously it added a tab character to the search, which hid every session.
- Partly downloaded profile skills: When a skill download from a stage fails partway, auto-apply profiles no longer keep the incomplete copy. CoCo CLI downloads it again on the next launch.
- Antivirus false positive on Windows: The Windows x64 CoCo CLI was changed to avoid a ClamAV false positive (`Win.Ransomware.Solaso`).

## 1.2.58 (Nov 30, 2026)

### Added

- Verified queries in semantic view details: `cortex semantic-views describe` now lists a semantic view’s verified queries near the top, with each question and how to use it through `cortex analyst query --view=...` or `cortex semantic-views get`. `--json` output now includes `verifiedQueries`.
- Click to move the cursor: You can now click in the prompt to move the cursor there. Turn it on with the `mouseClickToMoveCursor` setting in `/settings` (Preferences) or `COCO_MOUSE_CLICKS=1`. While it’s on, select text with Shift-drag (Option-drag in iTerm2) and scroll history with the keyboard.
- Search every object type at once: `cortex search object --types=all` searches every account object type in one call. When you ask CoCo CLI to find an object by name without saying its type, it now uses this search, so application services are no longer missed.
- Subscriptions: Added `cortex subscriptions create|list|get|delete|notify` for managing Cortex Triggers subscriptions.
- Auto mode over ACP: `cortex acp serve --auto-mode` starts sessions in auto mode, where a classifier approves safe tool calls, if auto mode is enabled for the account.
- Session resume over ACP: `cortex acp serve` now supports `session/resume`. Clients that opt in can also have idle sessions unloaded and be notified when that happens, so long-running ACP servers no longer keep every session in memory.
- `CORTEX_CODE_NO_DEBUG_HISTORY`: Set this environment variable, or the matching `env` key in `settings.json`, to stop CoCo CLI from writing local debug conversation logs. Conversation history and resume keep working.

### Changed

- Plan mode without confirmation: When the agent asks to switch into plan mode, CoCo CLI now switches right away, including in auto mode, instead of asking you first. Approving the plan before implementation is still a separate step.
- `-c` with a different account: If `settings.json` pins the agent connection to one account and you start CoCo CLI with `-c` for a connection on another account, CoCo CLI now asks whether the agent should also use the `-c` connection or only SQL should. Your choice applies to that launch only. Headless runs keep the existing behavior and don’t ask.
- `--type` required for memory saves: `cortex memory remember` now requires `--type` (or `--rule`). `--tags` and `CORTEX_MEMORY_TAGS` now also scope its duplicate and related-memory checks.
- Repository hooks require trust: Hooks from repository settings and repository plugins now run only when the project is trusted and its settings source is selected.
- Dashboard validation: `cortex dashboard validate` now reports Vega expressions and field names that don’t parse, which previously passed validation and failed later in Snowsight. A `spec_revision` newer than CoCo CLI supports is now a warning, and the other rules still run. Dashboard spec support is updated to 2.20.0.
- Safer config writes: `settings.json` and `connections.toml` are now written atomically, so a crash or a full disk can’t leave them empty or truncated. A newly created `connections.toml` is readable only by you (`0600`).
- Credentials redacted in logs: Bash commands and SQL in permission log lines are now redacted before they’re written to the log file.
- Faster exit: CoCo CLI now waits at most 2 seconds for telemetry when it exits, so an unreachable collector no longer adds up to 30 seconds to each command.
- Skill and plugin search ranking: `cortex skill find` and `cortex plugin find` now keep the search service’s ranking, so relevant results are no longer dropped by the default `--limit`.
- ACP thinking level per session: Setting `thought_level` over ACP now changes only that session. It no longer changes other sessions or `settings.json`.
- Cortex Sense wording: The Cortex Sense inbox no longer shows internal user ID numbers. Next steps no longer show internal question types. The notes step now asks which types of questions a skill or agent should refuse to answer.

### Fixed

- SQL failing for the rest of a session: After a session expired or a proxy refused a request, `sql_execute` could fail every query with `SQL execution returned no query ID and result is unavailable`. It now sees the real error and reconnects.
- Turns failing on slow agent profile checks: A slow `SHOW AGENTS` no longer fails turns with `could not describe agent profile`. CoCo CLI now checks the profile at startup, on reconnect or a connection or role change, and when you act on profiles, instead of before every request.
- `snow -c` session handoff: When the agent runs `snow -c <connection>`, CoCo CLI now hands off the session for that connection, not the active one. If it can’t tell which connection a command uses, it hands off none.
- Hooks that ignore termination: An interactive hook that times out and ignores `SIGTERM` is now force-stopped, and the terminal is always released.
- Clean shutdown: CoCo CLI no longer exits abruptly on `SIGINT` or `SIGTERM` while Jupyter or MCP sign-in is in use, so its own cleanup runs. `cortex mcp serve` now exits within 5 seconds of shutdown.
- `python_repl` tool results: Text and number results from `coco.tool()` are now real `str`, `int`, and `float` values, so `json.loads`, `json.dumps`, and `in` work on them. `coco.tools()` can now be awaited, and a failure shows its reason, as `coco.tool()` does.
- Catalog skills in Snowsight: A catalog skill with nested sub-skills now stays installed after a version update. Replacing an installed skill no longer fails with `ENOTEMPTY`. A skill installed from one workspace no longer shows as a conflicting local skill in another.
- Symlinks in skill archives: Archive extraction now rejects symlinks that point to a sibling directory whose name starts with the target folder’s name.

## 1.2.46 (Nov 16, 2026)

### Added

- Background completion notices: When a background agent or background shell command finishes, CoCo CLI now notifies the session that started it, and the agent continues from there. For a shell command, the notice includes the exit code and an output preview. This also works with `cortex acp serve`.
- Per-connection token variables: Connections that use a programmatic access token now read `SNOWFLAKE_CONNECTIONS_<NAME>_TOKEN` and `SNOWFLAKE_CONNECTIONS_<NAME>_TOKEN_FILE_PATH`, as Snowflake CLI does.

### Changed

- MCP sign-in on first use: CoCo CLI no longer opens a browser at startup for MCP servers that need sign-in. The agent keeps the tools CoCo CLI last saw from such a server, and sign-in starts the first time the agent calls one. In a headless run, that call fails right away with a hint about how to sign in.
- New MCP servers start off: MCP servers you add with `cortex mcp add` or `/mcp`, and servers from plugins or a Claude Code import, now start turned off until you turn them on in `/mcp`. Servers you pass for a single run, for example with `--mcp-config`, start on. When you upgrade, servers that were working stay on, and servers that need sign-in start off.
- Plugin connection consent: Installing or updating a catalog plugin that connects to remote locations through MCP servers or local commands now lists those connections and asks you to confirm first. For non-interactive installs, pass `--allow-mcp-servers` to `cortex plugin install` or `cortex plugin update`.
- Automation schedules avoid :00 and :30: `cortex automation create` and `cortex automation update --schedule` now move a schedule that lands on minute 0 or 30 to another minute, chosen from the automation’s name. Pass `--no-jitter` to keep the exact minute.
- Faster typing and submission: Prompts appear sooner after you press Enter, and typing no longer lags in the slash command menu, while a response streams, or in fullscreen views such as `/help`.
- Faster startup with a large SQL cache: CoCo CLI now cleans up its SQL result cache in the background, so a large cache no longer delays startup.
- Read-only connections in `--cloud` sessions: In a `--cloud` session, `/connections` and Settings now show connections as read-only, because the session’s connection can’t change.
- Clearer skill share privilege errors: When sharing a skill to your personal database fails with insufficient privileges, the error now names both possible causes: no secondary roles in the session, or a session policy that doesn’t allow grant management.
- Clearer FIPS errors on macOS: When CoCo CLI can’t set up FIPS mode on macOS because the system `openssl` has no `fipsinstall` command, the error now tells you to install OpenSSL 3.x or set `OPENSSL_BIN`.

### Fixed

- Missing characters on Enter: Pressing Enter right after typing no longer sends the prompt without its last few characters.
- Context usage over 100%: The context usage that CoCo CLI reports now reflects the conversation’s actual size. Previously it could exceed 100% and start compaction early, and a running subagent could briefly replace it with its own usage.
- `-c` for SQL: When you start CoCo CLI with `-c <connection>`, SQL now runs on that connection even when `sqlConnectionName` in `settings.json` names a different one. `/status` now shows where the SQL connection comes from.
- Stopping during background waits: Stopping a turn now ends any wait on a background command or agent right away, instead of after the wait times out.
- Private sessions: Follow-up prompts in `--private` sessions no longer hit a server error and resend the whole conversation.
- Resuming a session whose conversation is gone: Resuming a session whose conversation no longer exists on the server now works, instead of failing every turn with HTTP 500.
- Switching back to an earlier connection: Switching back to a connection used earlier in the session, such as an SSO connection, no longer makes SQL fail with `Master token not available in the current session`.
- `--mcp-wait` in stream-json sessions: With `--mcp-wait` or `"mcpWait": true`, a stream-json session now waits for every MCP server before its first turn. Previously, the agent could start with only some servers’ tools.
- Freezes on macOS with MCP sign-in: Fixed CoCo CLI freezing for up to 30 seconds, ignoring typing and `Ctrl+C`, while it read MCP sign-in tokens from the macOS keychain.
- Background permission requests: Permission requests from background agents are no longer denied automatically when more than 10 are waiting.
- Notices in the wrong session: A background agent’s or background command’s completion notice now reaches only the session that started it. Previously, another CoCo CLI session started in a folder with the same name could receive it.
- Dropping files with special characters: Dragging several files into the input now attaches all of them when a file name contains characters such as parentheses. Previously, none of them were attached.
- Duplicate final response: Fixed the final response sometimes appearing twice when you pressed `Ctrl+O` as a turn finished.
- Status line overflow: The status line shown while CoCo CLI works no longer wraps or adds blank lines when it’s wider than the terminal.
- Local deny rules in `--cloud` sessions: Deny rules in a device’s `managed-settings.json` no longer remove tools from `--cloud` sessions, which run their tools in the Snowflake sandbox. Previously, a rule such as `Bash(rm:*)` removed the `bash` tool entirely. `--disallowed-tools` and `--allowed-tools` still apply.
- `oauth_redirect_uri` in `connections.toml`: CoCo CLI now reads `oauth_redirect_uri`, the key that Snowflake drivers and Snowflake CLI use. Previously it read only `oauthRedirectUri`.
- Catalog skills with nested sub-skills: Installing a catalog skill whose bundle contains nested sub-skills now installs the skill at the root of the bundle. Previously, on Windows, CoCo CLI could install one of the nested sub-skills instead.
- Catalog download retries: Installing a skill or plugin from the catalog now retries a file download that fails with a transient network error, such as `ECONNRESET`.
- Empty catalog publishes: `cortex skill catalog publish` now fails when a file upload doesn’t succeed, instead of publishing a version with missing files.
- Slow `cortex plugin find`: `cortex plugin find` again uses the Snowflake object search service instead of listing every extension in the account.
- Automation run history: `cortex automation doctor` and `cortex automation execute --wait` no longer show runs from an earlier automation that had the same name, and a run whose conversation started a few seconds late now links to that conversation instead of showing as Unknown.

## 1.2.35 (Nov 2, 2026)

### Added

- Validate semantic views: Added `cortex agent-studio sv-validate` so you can check a semantic view YAML against Snowflake without creating the object.
- Session forking over ACP: `cortex acp serve` now supports forking a session, so editor integrations can branch a side conversation from an existing one.

### Changed

- Faster skill search: `cortex skill find` and `cortex search object --types=skill` now use the Snowflake object search service by default, instead of listing every extension in the account, so searches in large accounts no longer appear to hang.
- Catalog download scan: Skills you install from the catalog are now checked against their security scan status.
- Clearer stage storage errors: When skill sharing or installation hits an unreadable response from stage storage, CoCo CLI now shows a message that tells you to retry instead of raw driver output.

### Fixed

- Welcome banner printed twice: Fixed the welcome banner appearing twice on startup.
- Plan approval over ACP: Approving a plan from an ACP client now leaves plan mode as expected. Previously the session stayed read-only and kept refusing tool calls.
- Connection protocol in Agent API URLs: Agent API requests now respect the protocol set on your connection, which fixes setups that route through an HTTP egress proxy.

## 1.2.24 (Oct 27, 2026)

### Added

- Tool restrictions for ACP: `cortex acp serve` now accepts `--allowed-tools` and `--disallowed-tools`, matching the main CLI.
- `/compact` for ACP clients: `/compact` is now a built-in command over ACP, so editor integrations can compact a conversation.
- `--connection` for memory: Every `cortex memory` subcommand accepts `-c` or `--connection` to use a specific Snowflake connection instead of the agent connection.
- Application services in object search: `cortex search object --types=app-service` now finds application services.

### Changed

- New share link format: `cortex conversations share` now prints links in the `#/coco/shared/<id>` form. `cortex --fork` accepts both the new and old forms.
- Memory scope in confirmations: `cortex memory remember` and `cortex memory edit` now print the project and Git remote a memory is saved under.

### Fixed

- `--sql-read-only` enforcement: `--sql-read-only` is now enforced in headless mode, in sessions that use `--allowed-tools`, and in read-only child sessions.
- Plugin permission rules: Plugin policy is now enforced during discovery, install, enable, and update, and plugin deny rules no longer affect unrelated tool permission rules.
- Percent signs in Windows arguments: Fixed the Windows launcher expanding `%` sequences inside command-line arguments.
- Hyphenated stage names: `cortex skill add` now accepts double-quoted stage identifiers such as `@DB.SCHEMA."MY-STAGE"` instead of failing with “Invalid stage path format”.
- Failed skill publishes: `cortex skill publish --to-stage` now reports failed uploads and exits with a non-zero code instead of printing a success message.
- Catalog install safety: A catalog skill install now stops with an error instead of silently dropping the ownership records of other installed skills when `skills.json` can’t be read.
- Claude MCP OAuth client IDs: MCP servers imported from `~/.claude.json` now keep their `oauth.clientId` setting.
- Scheduled prompts during a turn: A scheduled prompt that fires while a turn is running now runs after the turn finishes instead of being dropped.
- Read-only after plan mode: Fixed a session staying read-only after you exit plan mode when its restricted child session had expired.

## 1.2.18 (Oct 19, 2026)

### Added

- `cortex automation update`: Added `cortex automation update <name>` to edit an automation’s prompt or schedule in place without recreating it.
- Automation outcomes in the terminal: The `/automation` view now shows each run’s outcome (succeeded, partially done, or failed) in the list, history, and thread views.
- `cortex automation execute --wait` results: `cortex automation execute --wait` now returns the run’s thread ID and its outcome.
- `snowpipe` and `copy-load` skills: The bundled `snowpipe` and `copy-load` skills now load for every account.

### Changed

- Automations use your saved GitHub integration: Automations now use your saved GitHub selection even when you create them without `--github`.
- Compact todo tray: The todo tray above the input now starts collapsed to one line. Press `Ctrl+\` to expand it.
- Summaries for large SQL results: When a SQL result is too large to send to the model, the agent now gets a summary of the result instead of only a file path.
- Clearer network errors: Network failures that happen before the server responds are now reported as connection failures, and the CLI retries agent requests that fail before connecting.

### Fixed

- Comma-separated `--disallowed-tools`: `--disallowed-tools web_search,write` now denies both tools. Previously the value was read as one pattern that matched nothing.
- Bash permission rules with quoted substitutions: Deny and ask rules now match commands inside command substitutions that appear behind quotes.
- Symlink checks in file permissions: File permission checks now resolve relative symlink targets correctly.
- MCP sign-in recovery: CoCo CLI now recovers from stale MCP OAuth client registrations, and starts re-authentication when a refresh token is rejected during an MCP tool call.
- Image paste on WSL: Pasting images now works on Windows Subsystem for Linux.
- Hang on parallel indexing prompts: Fixed a hang when the agent ran two code searches at once on folders that both needed indexing consent.
- Hang after a timed-out question: Fixed the session getting stuck after a question asked from Python REPL code timed out.
- Deleted working directory: CoCo CLI now tells you when the directory it was started in has been deleted, for example after `git worktree remove`.
- Broken skill symlinks: A broken symlink in a skills directory no longer stops other skills in that directory from loading.
- Automation suspend and resume: `cortex automation suspend` and `cortex automation resume` now report the resulting state instead of the previous one.

## 1.2.14 (Oct 12, 2026)

### Added

- `xhigh` effort level: `--effort` and `/effort` now accept `xhigh` for models that support it.
- `--worktree-base`: Choose the revision a new worktree branch is created from.
- Transcript summary: `cortex conversations transcript <id> --print` now shows the run’s status, each failed tool call, and the final message, plus the outcome for cloud runs.
- `automation` skill for everyone: The bundled `automation` skill is now available to all accounts, and `/automation` uses it.

### Changed

- One dock for background work: Background agents, shells, and monitors now appear in a single tabbed dock in the footer instead of several separate hints.
- Daily usage hint: The footer’s 24-hour usage hint now appears only once you reach 90% of a daily credit limit. `/status` always shows it.
- Commit attribution: Commits that CoCo CLI writes now credit `Snowflake CoCo` as the co-author.
- ACP sessions kept open: `cortex acp serve` no longer closes older sessions once more than 10 are open. Sessions stay until the client closes them.

### Fixed

- Clean copy from the input box: Selecting part of your prompt no longer copies the input box’s side borders.
- `cortex exec --mode`: Fixed `cortex exec` treating the value of `--mode` as part of the prompt.
- Model list after idle: `/model` now recovers expired authentication and shows the server’s model list instead of a fallback list.
- Disabled MCP servers: CoCo CLI no longer connects to MCP servers you’ve disabled when it starts.
- Large ACP tool results: Large results from ACP client tools are now saved to a file the agent can read, instead of being truncated.

## 1.1.104 (Oct 5, 2026)

### Added

- MCP authorization status: Added `cortex mcp list --cloud` to list the MCP servers registered in your Snowflake account and whether you’ve authorized each one.
- Publish to a specific location: Added `--push-to-fqn` to `cortex skill catalog publish` and `cortex plugin publish` to publish to a specific Cortex Extension, overriding the stored target.
- Clickable links in tmux: Links in the CLI are now clickable inside tmux and in more terminals.
- Managed settings on macOS and Windows: Administrators can now deliver managed settings as a macOS configuration profile or through the Windows registry.
- Office files in the read tool: The read tool now reads Excel, PowerPoint, and Word files locally instead of rejecting them as binary files.

### Changed

- API error details: API error messages now include the request ID, and timeouts (HTTP 408) are described in plain language.
- Breaking: Automation `--async` removed: Removed the `--async` option from `cortex automation create`. There is no replacement; remove the flag from any scripts that pass it.

### Fixed

- MCP credentials in `cortex mcp list`: `cortex mcp list` now masks all credential values stored in MCP server configuration.
- `cortex skill add` behind a proxy: Fixed intermittent failures when downloading skills through an HTTPS proxy.
- `cortex skill add` on Windows: Fixed installing skills to paths that contain `~` on Windows.
- New catalog skills in autocomplete: Skills you install from the catalog now appear in `/` autocomplete right away.
- MCP sign-in after a rejected token: An MCP server whose refresh token is rejected while connecting now asks you to sign in again instead of retrying forever.
- Claude command hooks: Command hooks imported from Claude Code now receive their arguments.
- Plan confirmation: The plan confirmation prompt no longer appears when there is no plan.

## 1.1.87 (Sep 14, 2026)

### Added

- Continue from a shared conversation: `cortex --fork <artifact-id>` and `/fork <share-url>` now work for everyone, so you can open a conversation someone shared with you and pick up where they left off. Previously this worked only for internal users, and the `--fork` command that `/share` prints returned “No conversations found” for the recipient.
- Conversation recall: The agent can now find and reference your earlier conversations. When you ask about past work, it searches your prior sessions with `cortex conversations search`. To turn it off, set `CORTEX_CODE_EXPERIMENTAL_FEATURES={"conversationRecall":false}`.
- Search past conversations by pattern: Added `--query-type` to `cortex conversations search` so you can choose fuzzy matching, which stays the default, or regular-expression matching with `--query-type=REGEX`.
- `/stats` command: The `/stats` command is now available to everyone. Use it to view statistics about your current session.
- `--mcp-wait` flag: Added the `--mcp-wait` flag, equivalent to `"mcpWait": true` in `settings.json`, so a session waits for MCP servers to finish starting before it begins. Cap the wait with `COCO_MCP_WAIT_TIMEOUT_MS`, which defaults to five minutes.
- `--no-email` for automations: Added `--no-email` to `cortex automation create` so a single automation opts out of the report email it sends after each run, without changing your other automations.
- Isolate plugins and skills for applications: Added the `--only-explicit-plugins` and `--only-explicit-skills` flags so an application loads only the plugins and skills you pass in and skips the ones configured elsewhere, matching the existing `--only-explicit-mcp-servers` flag.

### Changed

- Restricted session scope on by default: Restricted session scope, and its child-session support, are now enabled by default for everyone instead of only internal users, so your session runs with SQL guardrails applied automatically. To turn it off, set `CORTEX_CODE_EXPERIMENTAL_FEATURES={"restrictedSessionScope":false}`.
- Conversation thread kept through summarization: When a long session is summarized to save context, Cortex Code now keeps your Snowflake conversation thread attached instead of detaching it, so your history and continuity are preserved. Using `/compact` still starts a fresh thread.

### Fixed

- PowerShell remote code execution on Windows: Fixed a security vulnerability where launching Cortex Code from an untrusted repository on Windows could run a malicious `powershell.exe`, `pwsh`, or `where.exe` placed in the working directory. The CLI now always runs these programs from their absolute system paths.
- Model streaming behind a proxy: Fixed a regression that made every model and chat request fail with a `fetch failed` error within a second when a mandatory HTTP proxy was configured. Affected users no longer need to roll back to an earlier version.
- Crash in unattended `cortex exec` runs: Fixed a crash where a long-running `cortex exec` session, such as a scheduled job, could exit with a “Couldn’t access platform storage” error when the operating system keychain handle expired mid-run. The CLI now falls back to its on-disk credential copy as intended.
- MCP OAuth in editor sessions: Fixed OAuth-protected MCP servers being unusable under `cortex acp serve`, the mode the Snowflake Visual Studio Code extension uses. You can now complete the browser sign-in and connect these servers.

## 1.1.78 (Sep 7, 2026)

### Added

- Skill catalog on by default: The skill catalog is now available to everyone without an experimental flag, so you can browse and install shared skills from the catalog with no extra configuration. To turn it off, set `CORTEX_CODE_EXPERIMENTAL_FEATURES={"enableSkillCatalog":false}`.
- `/restart` command: Added the `/restart` command to relaunch the current session with the same flags. Unlike an in-place reload, a restart picks up a new binary after `cortex update`, along with changed environment variables and startup settings. It’s equivalent to quitting and rerunning `cortex --resume` with the same flags.

### Fixed

- Model preserved on resume: Resuming a session no longer drops the model you chose and falls back to the global default. The CLI now stores the model you selected with `--model` or `/model` in the session and restores it when you resume.
- Steering messages on cancel: A message you type while the agent is busy, and send with double-Enter, is no longer lost or resubmitted after you cancel the turn.
- Interface freeze after background subagents: Fixed a case where the CLI could stay in a responding state and stop accepting input after a background subagent finished or failed.
- Nested skills in `cortex skill add`: `cortex skill add <org>/<repo>` no longer fails with a “No valid skills found” error when a repository’s `SKILL.md` files are nested more than one level deep.

## 1.1.65 (2026-08-11)

### Added

- Data exploration subagent: CoCo CLI now includes a `data-discovery` subagent that can explore your Snowflake databases, schemas, and tables to answer questions about your data. It’s enabled by default for all accounts. To turn it off, set `CORTEX_CODE_EXPERIMENTAL_FEATURES={"dataDiscovery":false}`.
- Managed settings enforcement: Administrators can enforce organization policies through a managed settings file. You can limit the Snowflake accounts and authentication methods that CoCo CLI is allowed to use, and require a minimum CLI version. Use `cortex managed-settings` to inspect the active policy.
- Snowflake authentication for MCP servers: HTTP and SSE MCP servers can now authenticate with a named Snowflake connection. Add a `snowflake_connection` field to the server’s entry in `mcp.json`, or use `cortex mcp add`, and CoCo CLI injects a fresh session token on every request. This gives you zero-configuration access to MCP servers hosted on Snowpark Container Services without a static token.
- Ignore ambient MCP servers: Added the `--only-explicit-mcp-servers` flag so a session loads only the MCP servers you pass in, for example with `--mcp-config`, and skips the servers configured in `mcp.json` and `~/.claude.json`.

### Changed

- `/clear` resets your conversation: `/clear` now starts a new conversation and clears the context instead of only clearing the screen. To clear just the screen, use the new `/cls` command or `Ctrl+L`. Your previous session is still available through `/resume`.
- Automatic VM sandbox management: When you use the VM sandbox, CoCo CLI now installs and maintains a version-matched sandbox for you. The `cortex update --with-vm-sandbox` flag has been removed because it’s no longer needed.

### Fixed

- Symlink handling in file permission checks: File write and edit permission checks now resolve symbolic links before deciding whether a path is inside your workspace. Previously a symlink inside the workspace could point outside it and slip past the sandbox boundary.
- Typing lag: Fixed occasional input lag while typing in the CLI inside a Git repository, caused by a repeated `git` lookup on every keystroke.

## 1.1.60

This release is identical to version 1.1.53 and contains no new features, fixes, or other changes. We published it only to revert an earlier, unintended rollout: a later build that hadn’t finished testing was briefly promoted to the stable channel by mistake. Version 1.1.60 returns the stable channel to the known-good 1.1.53 build, so if you auto-updated during that window, updating to 1.1.60 restores you to the same code as 1.1.53.

## 1.1.53

### Added

- Private sessions with `--private`: Added the `--private` flag to `cortex` and `cortex exec` so a session runs without saving conversation history. Previously you could only turn history off with the `CORTEX_CODE_NO_HISTORY_MODE` environment variable or `cortex exec --no-history`.
- Reuse your Claude Code configuration: Cortex Code can now pick up an existing Claude Code setup. It merges MCP servers from `~/.claude.json` at read time (your Cortex Code, profile, and plugin servers still win on a name conflict), and the new `/import-claude-config` command does a one-time import of your theme and permission rules. Set `importClaudeMcpServers` to `false` to opt out of the MCP merge.
- MCP OAuth authorization server override: MCP server OAuth configuration now honors the `authorization_server_url` field, so you can point Cortex Code at a specific authorization server instead of the one it discovers from the MCP server. This helps with Snowflake-managed MCP servers that authenticate against an external identity provider.
- Find sessions by directory: The `/resume` picker adds a “This Directory” tab that lists sessions started in your current working directory, so you can change into a project folder and pick up its sessions first.

### Fixed

- Session resume across repositories: The “This Branch” tab in `cortex --resume` and `/resume` now also matches the current repository, so sessions from other repositories that share a branch name (for example, `main`) no longer appear there. They move to “Other Sessions”.
- Safer command approval: Fixed a case where approving a base command (for example, `git` or `curl`) for the session could then auto-approve a later command that redirects to a network path such as `/dev/tcp`, or writes to an unexpected file. Those commands now prompt for approval again.
- File mentions for added directories: `@` file completion now includes directories added with `/add-dir`, not just the directory you started in.
- Local plugin install: `cortex plugin install <path>` no longer crashes when a plugin’s `plugin.json` has a `commands`, `skills`, or `agents` field that isn’t a string. Cortex Code ignores the malformed field, warns you about it, and finishes the install.
- Large paste responsiveness: Resizing the terminal, or exiting fullscreen, in a session that contains a very large pasted message no longer freezes the interface for several seconds.

### Changed

- Thinking metrics in the status bar: While the model is thinking, the status bar now shows the current `/effort` level, an estimated token count, and elapsed thinking time instead of opaque activity blocks.
- Terminal-aware SQL tables: Inline SQL result tables now size to your terminal width instead of a fixed width, and the fullscreen table view starts with a collapsed query panel (press `e` to expand) so a large query doesn’t hide the results.

## 1.1.52

### Added

- `cortex agent-studio` commands: The commands for managing Semantic Views and Cortex Agents (read, write, deploy, query, and evaluate) are now available in the CLI without an experimental flag.
- MCP OAuth client secrets: MCP server OAuth configuration now accepts a `client_secret`, so you can connect to servers that use a pre-registered confidential OAuth client.
- Inherit a subagent’s model: The `task` tool accepts `model: "inherit"` so a subagent runs with the same model as the session that spawned it. You can also set `model: inherit` in an agent definition’s front matter.
- More object types in object search: `cortex search object` can now search for streams, stages, tasks, and pipes with `--types`, in addition to the object types it already supported.

### Fixed

- Proxy support for model streaming: The CLI again honors the `HTTP_PROXY` and `HTTPS_PROXY` environment variables when it streams responses from the model. Proxy support on this path regressed after Cortex Code moved to the Node.js runtime.
- Selection prompts: Fixed rendering problems in interactive selection prompts, such as permission approvals, plan review, and clarifying questions. Long option lists could hide choices, the prompt could overwrite earlier transcript output, and text could be truncated even when space was available.
- Windows sign-in: Fixed a “Cannot find module” error during connection setup on Windows that could interfere with OAuth sign-in, including authorization for MCP servers.

### Changed

- Fewer prompts for read-only system functions: Expanded the read-only SQL allowlist so that more read-only `SYSTEM$` functions run without a permission prompt. For example, `SYSTEM$GET_SERVICE_STATUS`, `SYSTEM$CLUSTERING_INFORMATION`, and `SYSTEM$READ_YAML_FROM_SEMANTIC_VIEW`.
- Catalog skills install globally: Skills that you install from the catalog now always install to `~/.snowflake/cortex/skills/`, so they’re available from any Cortex Code session no matter which directory you start from. Skills installed by earlier versions continue to load.
- Live output for background subagents: When you wait on a background subagent, its output now streams live as it runs instead of appearing all at once after it finishes.

## 1.1.47

### Added

- MCP OAuth for remote and headless machines: HTTP MCP servers that require OAuth can now be authorized by opening the printed authorization URL in any browser and pasting the redirect URL back into the terminal, so sign-in completes even when the OAuth callback can’t reach a cloud workspace or remote development box.
- FIPS 140 mode for government and FedRAMP accounts: The CLI now bundles the CMVP-validated OpenSSL 3.1.2 FIPS provider across all supported platforms and enables FIPS 140 mode automatically on government and FedRAMP deployments.
- Background monitors view: Added the `/monitors` command and monitor detail panels to inspect long-running background processes, plus a footer hint that shows the number of active monitors.
- Warehouse credit attribution: Added the `COCO_ADDITIONAL_QUERY_TAGS` environment variable to inject custom key-value pairs into the `QUERY_TAG` on every Snowflake connection, so you can attribute warehouse credits by application or team.

### Fixed

- Plan mode commands: Bash commands in plan mode again defer to the normal permission system instead of being blocked. A previous change restricted plan mode to a handful of commands, which prevented routine read-only commands and produced worse plans.
- Model picker: The `/model` picker now shows a clear warning when it can’t reach the model service and falls back to a default list, and it no longer hangs on a stalled request because of a new 15-second timeout.
- Windows connection sync: Sync from Snowflake no longer hangs on Windows hosts where `localhost` resolves to IPv6 first.
- Profile handling: The CLI no longer crashes when a profile name is empty or undefined.

### Changed

- Faster Cortex Extension plugin installs: `cortex plugin install` now downloads extension files in parallel, which greatly reduces install time for large extensions. For example, a 108-file extension dropped from about 50 seconds to about 12 seconds.
- Project settings source: Cortex Code no longer reads `.claude/settings.json` as project settings. Only its own `.cortex/settings.json` is used, so move any project-level configuration into `.cortex/settings.json`.

## 1.1.41

### Added

- Team mode: Run collaborative multi-agent workflows with shared session semantics and improved cleanup on interrupt.
- Connections manager: The `/connections` page supports add, edit, and delete with in-place list refresh after changes.
- Authenticator picker: Choose an authentication method from a unified picker with per-method guidance and conditional credential fields.
- Plugin discovery: `cortex plugin find` prefers Snowscope search for extension discovery.
- Usage tracking: Subagent token usage is recorded in `stats/usage.json` alongside the main session.
- SQL read-only allowlist: Added `SYSTEM$GET_APPLICATION_SERVICE_DEFAULTS` to the read-only SQL function allowlist.

### Fixed

- `/automation history` no longer hangs when an account has a very large automation history.
- Ctrl-Z and foreground resume no longer drop conversation chunks from the transcript.
- Permission prompts behave correctly when multiple clients operate on the same thread.
- Skill improver and curator background review no longer loop indefinitely.
- Windows hosts bind the connection-retrieval helper to `localhost` instead of `127.0.0.1` to avoid IPv6 resolution hangs.

### Changed

- `cortex ws` workspace commands are generally available; an internal kill switch remains for emergency disable.
- Skill and plugin catalog installs report progress, honor certified versions, and align behavior with Snowsight catalog flows.
- Government and FedRAMP deployments bundle the validated OpenSSL FIPS provider alongside runtime FIPS enforcement.

## 1.1.27

### Added

- Named Restricted Session Scope: Use `--with-restricted-session-scope` and `/guardrails` to discover and apply named RSS objects.
- FIPS 140 mode: Government and FedRAMP accounts enforce FIPS 140 mode on Snowflake connections.
- Windows signed CLI: Windows ships a signed single-file executable to reduce false positives from antivirus tools.
- Sandbox AWS SigV4: Phased support for AWS SigV4 signing inside the sandbox for guest workloads.
- Undo and external editor: Esc-u undoes the last `/rewind` step, and Ctrl-Q opens the current prompt in `$EDITOR`.
- Workspace CLI improvements: `cortex workspace` emits usage metrics and clearer copy summaries.

### Fixed

- Windows self-update works with the Node-based launcher and correct install paths.
- RSS role catalog fetching retries when the SQL connection is stale and parses `SHOW TERSE ROLES` output reliably.
- Plugin registry recovery clears stale lock files instead of failing permanently.
- Skill improver background review no longer enters a dead loop.

### Changed

- Auto-update follows the stable or beta channel pointer, including downgrades when stable is rolled back to an earlier build.
- Two sandbox experimental capabilities are enabled by default for new sessions.
- Auto-approve `sql_execute` when an active Restricted Session Scope child session is in effect.

## 1.1.8

### Added

- `cortex exec`: Run Cortex Code non-interactively for CI/CD and automation pipelines.
- `cortex workspace`: Manage Snowflake Workspace files from the CLI.
- Restricted Session Scope: Initial SQL session guardrails limit what the agent can run before broader RSS features shipped in later releases.
- Profile subagents: Profiles can reference subagents, and plan auto-accept settings propagate through spawned subagents.
- Plugin trust boundary: Untrusted plugins cannot silently register MCP servers, OAuth flows, or skill updates.
- MCP reconnect: Reconnect failed MCP servers from `/mcp` or reconnect all servers in one action.
- Memory setting: The `enableMemory` setting gates all memory read and write features.
- Government indicator: The CLI footer shows when you are connected to a government region.
- Skill sync: Background skill channel sync and the `cortex skill sync` command keep bundled skills current between releases.

### Fixed

- Plugin MCP tools no longer double-prefix tool names, which had prevented plugin tools from running.
- The `/mcp` manager stops flashing on refresh and supports Enter to reconnect failed servers.
- Profile inheritance through subagent spawn chains applies the intended profile and skill paths.
- `--resume` no longer corrupts transcripts when static logs contained ANSI color codes.

### Changed

- SQL execution tool naming: The permission pattern and tool name are `sql_execute` instead of `snowflake_sql_execute`. Update managed settings and allowlists that still reference the old name.

## 1.0.77

### Added

- `/changelog` command: View release notes directly in the CLI.
- `/mcp` manager overhaul: Split-pane view with search and filter, add/edit/delete server controls, source badges, OAuth state display, invalid-tool diagnostics, and correct disable semantics.
- SQL read-only mode: `--sql-read-only` launch flag and `/sql-writes on|off|status` slash command to restrict write operations.
- Project skill discovery: Added `.agents/skills` as a project-level skill discovery directory alongside the existing `.snowflake/cortex/skills`.
- Clipboard shortcut: Added `ESC+C` to copy the current input to the clipboard.
- Fast in-repo search: Added `/index` command backed by an FTS5 trigram index for instant grep across large codebases.
- ACP session identity: Editor integrations can now supply a session ID via `_meta.sessionId` in ACP requests.
- GPT 5.5 model support: Added GPT 5.5 to available coding and reasoning models.
- Mac workspace acceleration: `ws create --hv=vz` uses the Apple Virtualization framework directly for ~1-second boots without Lima.
- Rule management: Session-scoped rule suppression and inline editing of rule text, category, and tags.
- Agent SDK: Support for custom MCP tool definitions and hook callbacks.

### Fixed

- Role switching: `USE ROLE` via `sql_execute` no longer causes 403 errors on subsequent agent API calls (dedicated connection isolation).
- Large command output: Bash commands producing more than 30K characters are no longer silently truncated; output between 30K–50K is preserved inline and output over 50K is offloaded to a file.
- Plan mode: Plan mode is now correctly disabled immediately after the user approves a plan.
- Memory search: No longer silently disabled when the snowmem embed endpoint returns a malformed response.
- Snowflake OAuth retry: Retrying OAuth no longer purges all stored credentials.
- `data_diff`: Now works correctly on user machines after bundling the required PBS Python runtime.
- Snowmem embed parsing: Fixed incorrect 1-dimensional response handling; responses are now correctly parsed as 1024-dimensional vectors.

### Changed

- Permission prompts: `tgrep` and `cron_create` now prompt for permission approval instead of auto-approving.

## 1.0.65

### Added

- Managed plugins and marketplace installs: Added registry-backed plugin install, update, enable, disable, validate, and uninstall flows, plus marketplace-backed installs and a fullscreen plugin manager.
- Runtime plugin refresh: Added in-process plugin reloads so lifecycle changes can refresh commands, skills, agents, hooks, and MCP servers without restarting Cortex Code.

### Changed

- Disabled plugin handling: Switched disabled plugins to explicit activation metadata so inactive installs stay discoverable without loading their full runtime contents.

## 1.0.59

### Added

- Postgres connections and SQL workflows: Added Postgres connection management, Snowflake Postgres token authentication, and dialect-aware `/sql` execution across Snowflake and Postgres.
- ACP editor integration: Added `cortex acp serve` with streaming editor sessions, native permission routing, clarifying-question prompts, and diff-based file edit previews.

### Changed

- Postgres safety and credential handling: Hardened Postgres permission analysis, secured Snowflake Postgres token generation, and removed shell-exposed password flags in favor of secure prompts or `~/.pgpass`.

## 1.0.28+173700.0975210405a4 (2026-03-02)

### Added

- Faster guardrails: Reduced guardrail latency so protected requests feel less disruptive during streaming.
- Browser workflows: Added `cortex browser` and improved browser recovery flows.
- Team workflows: Expanded swarm and background-agent collaboration flows.

### Changed

- Sandbox coverage: Expanded sandbox support across more platforms and workflows.
- Profiles and tool controls: Added richer profiles and easier tool allow or deny controls.

## 1.0.17+201538.00c735fc7e3a (2026-02-19)

### Added

- Windows platform support: Added broader Windows compatibility across shell, file, and CLI workflows.
- Background agents: Improved reconnect, resume, and navigation flows for `/agents`.
- Permission rules: Added configurable permission rules for safer command execution.

### Fixed

- Auth and credential resilience: Improved token storage, migration, and recovery for authentication flows.
- Shell safety and controls: Strengthened shell safeguards and expanded usage, model, and view controls.

## 1.0.11+011422.721be00264d0 (2026-02-12)

### Added

- Skill updates and remote plugins: Added versioned skill updates and support for plugins hosted in GitHub repositories.
- Inter-agent coordination: Added agent-to-agent messaging and stronger multi-agent task coordination.
- Model discovery: Improved model discovery and request routing.

### Changed

- Resume and sandbox controls: Improved session resume behavior and sandbox testing controls.

## 1.0.10+223843.7a31e1a1441a (2026-02-11)

### Added

- Skill and plugin packaging: Bundled the Airflow plugin and added tarball-based skill installs.
- Performance and output handling: Improved startup time and large tool-output handling.
- Notebook execution robustness: Improved notebook execution permissions, reliability, and diagnostics.

### Changed

- Inter-agent orchestration: Expanded agent coordination and task flows.
- Model and skill management: Improved model discovery and skill update flows.

## 1.0.9+154353.e3dd198d62ee (2026-02-09)

### Added

- Instruction management: Added instruction settings and clearer visibility into loaded instruction files.
- Fork and rewind reliability: Made `/fork` and `/rewind` more reliable and easier to follow.
- Custom slash commands: Expanded custom slash command naming and collision handling.

### Changed

- MCP workflow: Improved live updates when changing MCP server configurations.
- Rendering polish: Reduced noisy spinners and improved transcript rendering behavior.

## 1.0.7+015551.0d10922ac7fe (2026-02-06)

### Added

- Background agents and `/agents`: Added background-agent launch flows and stronger plan handling for interactive sessions.
- Settings and fullscreen controls: Added tabbed settings views and a more capable fullscreen settings experience.
- Session browsing and docs: Added session search and a `/docs` shortcut to open documentation.

### Changed

- Model selection: Expanded `/model` options and improved default model behavior for subagents.
- Semantic and dbt helpers: Improved semantic and dbt assistant workflows.

## 1.0.6+020057.75a0ba5e6a69 (2026-02-04)

### Added

- Snowflake config and path handling: Improved Snowflake home and config resolution plus safer connection setup workflows.
- Secret and connection tooling: Added `cortex secret` and better support for local connections.
- Worktree and remote-source improvements: Expanded worktree creation and improved remote skill and repository sourcing.

### Changed

- Notebook actions: Improved notebook permissions and notebook-action reliability.
- CLI and session resilience: Improved interrupt handling, screen clearing, and table rendering in the terminal.
