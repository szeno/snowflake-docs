# Configuring Snowflake CLI

Use `config.toml` to change how Snowflake CLI behaves, including output, logging, encoding, and updates. To sign in, choose an authentication method, or manage saved connections, see [Managing Snowflake connections](/developer-guide/snowflake-cli/connecting/configure-connections).

## Find and edit `config.toml`

Run `snow --info` and check `default_config_file_path` to find the default file. If the file doesn’t exist, Snowflake CLI creates it when a command initializes its configuration. The file uses [TOML](https://toml.io/en/) 1.0.0.

Snowflake CLI looks for its default configuration directory in this order:

1. If `SNOWFLAKE_HOME` is set and points to an existing directory, use it.
2. If `SNOWFLAKE_HOME` isn’t set and `~/.snowflake` exists, use `~/.snowflake`.
3. Otherwise, use the operating system’s configuration directory:
   - Linux: `~/.config/snowflake/` by default, or `snowflake/` under `XDG_CONFIG_HOME` if set.
   - macOS: `~/Library/Application Support/snowflake/`.
   - Windows: `%USERPROFILE%\AppData\Local\snowflake\`.

If `SNOWFLAKE_HOME` points to a directory that doesn’t exist, Snowflake CLI skips `~/.snowflake` and uses the operating system’s configuration directory.

On macOS and Linux, keep `config.toml` readable and writable only by its owner. If you create the file yourself, run these commands from its directory:

Copy code

```
chown $USER config.toml
chmod 0600 config.toml
```

### Choose a different configuration file

Use `--config-file` to load a different `config.toml` for one command:

Copy code

```
snow --config-file ./my_config.toml connection list
```

The flag doesn’t change where Snowflake CLI looks for `connections.toml`. If that file exists in the default configuration directory, it still supplies the saved connections. `default_connection_name` remains a `config.toml` setting. See [Connection files](/developer-guide/snowflake-cli/connecting/configure-connections#label-snowcli-define-connections).

### Override settings with environment variables

To override a setting in `config.toml`, use an uppercase environment variable with the `SNOWFLAKE_` prefix. Replace periods in the section name with underscores:

Copy code

```
SNOWFLAKE_<SECTION>_<SETTING>=<VALUE>
```

For example, to override `path` in `[cli.logs]`, set:

Copy code

```
export SNOWFLAKE_CLI_LOGS_PATH="/path/to/snowcli_logs"
```

For a top-level setting, omit the section name. For example, set `SNOWFLAKE_DEFAULT_CONNECTION_NAME=myconnection` to select an existing connection. For variables that set connection parameters or credentials, see [Use environment variables for Snowflake credentials](/developer-guide/snowflake-cli/connecting/configure-connections#label-snowcli-environment-creds).

## Manage version updates

### Enable automatic upgrades

Automatic upgrades are off until you opt in. They apply only to a standalone install and stay on the same major version.

Set `auto_upgrade` in `config.toml`:

Copy code

```
[cli]
auto_upgrade = true
```

Or set `SNOWFLAKE_CLI_AUTO_UPGRADE=1` in your environment. The variable overrides `config.toml`: `1`, `true`, `yes`, and `on` enable automatic upgrades. Any other value disables them.

Use `--no-auto-upgrade` to skip the upgrade for one command.

To allow automatic upgrades to the next major version, set `auto_upgrade_allow_major = true` in `[cli]`. The manual [`snow upgrade`](/developer-guide/snowflake-cli/command-reference/upgrade-commands/upgrade) command ignores this setting.

Snowflake CLI disables automatic upgrades in air-gapped mode (`cli.air_gapped` or `SNOWFLAKE_CLI_AIR_GAPPED`).

### Suppress version update notifications

By default, Snowflake CLI checks for a newer version and displays a notification when one is available. To turn off the notification, set `ignore_new_version_warning` in `config.toml`:

Copy code

```
[cli]
ignore_new_version_warning = true
```

Or set `SNOWFLAKE_CLI_IGNORE_NEW_VERSION_WARNING=true` in your environment.

## Configure output and logging

### Set a default output format

By default, Snowflake CLI prints command results as a table. To change the default, use `TABLE`, `JSON`, `JSON_EXT`, `CSV`, or `PLAIN`. The `--format` option overrides the default for one command.

Set `output_format` in `config.toml`:

Copy code

```
[cli]
output_format = "JSON"
```

Or set `SNOWFLAKE_CLI_OUTPUT_FORMAT=JSON` in your environment.

### Configure logging

Snowflake CLI saves messages at `info` level and above to log files by default. To change these settings, edit `[cli.logs]` in `config.toml`:

Copy code

```
[cli.logs]
save_logs = true
level = "info"
path = "/path/to/snowcli_logs"
```

- `save_logs`: Set to `false` to stop writing log files. The default is `true`.
- `level`: Set the minimum severity to log. From lowest to highest: `debug`, `info` (default), `warning`, `error`, and `critical`.
- `path`: Set an absolute directory path. On Windows, use single quotes around a path with backslashes, such as `path = 'C:\Users\yourname\snowcli_logs'`. If you omit `path`, Snowflake CLI uses a `logs` directory next to `config.toml`.

Warning

Debug logs can contain sensitive information, such as SQL queries. Review the logs before sharing them.

Snowflake CLI writes to `snowflake-cli.log` and renames a rotated log to `snowflake-cli.log.YYYY-MM-DD`.

To collect Snowflake Connector for Python logs when troubleshooting, add a separate `[log]` section in `config.toml`. See [Snowflake Connector for Python logging](/developer-guide/python-connector/python-connector-example#label-python-easy-logging).

Copy code

```
[log]
save_logs = true
path = "/path/to/snowcli_logs"
level = "DEBUG"
```

### Configure encoding

By default, Snowflake CLI uses the operating system’s default text encoding to read files, decode output from external processes, and write to standard output. On modern Linux and macOS systems, this is usually UTF-8. Run `locale` to check.

On Windows, a legacy code page can corrupt non-ASCII characters in SQL files or output. If you aren’t already using a UTF-8 environment such as Windows Subsystem for Linux (WSL), choose one of the following options. If you use Windows PowerShell 5.x, see [Additional step for Windows PowerShell 5.x](#additional-step-for-windows-powershell-5x) too.

#### Option 1: Enable Python UTF-8 mode

Set the `PYTHONUTF8` environment variable to `1` before running Snowflake CLI. This applies UTF-8 to all of Python’s input and output.

- PowerShell (add to your `$PROFILE` to make it permanent):

  Copy code

  ```
  $env:PYTHONUTF8=1
  ```
- Command Prompt:

  Copy code

  ```
  set PYTHONUTF8=1
  ```
- Git Bash:

  Copy code

  ```
  export PYTHONUTF8=1
  ```

#### Option 2: Set encodings in `config.toml`

Add a `[cli.encoding]` section to your `config.toml` file:

Copy code

```
[cli.encoding]
file_io = "utf-8"
subprocess = "utf-8"
stdout = "utf-8"
```

- `file_io` controls how Snowflake CLI reads and writes project files such as SQL scripts and `snowflake.yml`.
- `subprocess` controls how Snowflake CLI decodes output from external processes such as `pip` or `docker`.
- `stdout` controls how Snowflake CLI writes to standard output.

#### Option 3: Set encodings using environment variables

Set the matching environment variables instead of editing `config.toml`. For example, in PowerShell:

Copy code

```
$env:SNOWFLAKE_CLI_ENCODING_FILE_IO='utf-8'
$env:SNOWFLAKE_CLI_ENCODING_SUBPROCESS='utf-8'
$env:SNOWFLAKE_CLI_ENCODING_STDOUT='utf-8'
```

#### Additional step for Windows PowerShell 5.x

PowerShell 7 or later defaults to UTF-8 without a byte order mark (BOM). In Windows PowerShell 5.x, set PowerShell’s encoding as well as the CLI’s. Otherwise, the shell can corrupt non-ASCII characters when you pipe or redirect CLI output, even if Snowflake CLI emits UTF-8.

Add the following to your PowerShell session or profile (`$PROFILE`):

Copy code

```
[Console]::OutputEncoding = [Text.UTF8Encoding]::new()
$OutputEncoding = [Text.UTF8Encoding]::new()
$PSDefaultParameterValues['Out-File:Encoding'] = 'utf8'
```

In Windows PowerShell 5.x, `>` and `Out-File` with `utf8` write a BOM, which Snowflake CLI doesn’t strip. To create a BOM-free UTF-8 input file or rewrite an existing UTF-8 file without a BOM, use `[System.IO.File]::WriteAllText`:

Copy code

```
$Path = "C:\path\to\file.sql"
$Content = "SELECT 1;" # Or use (Get-Content -Raw -Encoding UTF8 $Path) for an existing UTF-8 file.
[System.IO.File]::WriteAllText($Path, $Content)
```

If the existing file uses another encoding, convert it to UTF-8 without a BOM in a text editor that supports both encodings.

## Configure network and access

### Use a proxy server

Set `HTTP_PROXY` and `HTTPS_PROXY` for the protocols you want to proxy. For example:

Linux or macOS:
:   Copy code

    ```
    export HTTP_PROXY='http://username:password@proxyserver.example.com:80'
    export HTTPS_PROXY='http://username:password@proxyserver.example.com:80'
    ```

Windows:
:   Copy code

    ```
    set HTTP_PROXY=http://username:password@proxyserver.example.com:80
    set HTTPS_PROXY=http://username:password@proxyserver.example.com:80
    ```

Note

Snowflake doesn’t support proxies that intercept TLS and replace the Snowflake certificate. If you use a TLS proxy, configure it to pass the Snowflake certificate through unchanged.

Use `NO_PROXY` to bypass the proxy for specific destinations. Specify a hostname, hostname suffix, or IP address. Separate multiple values with commas. Wildcards aren’t supported.

```
NO_PROXY=localhost,.amazonaws.com,.snowflakecomputing.com,192.168.1.15
```

### Add an authentication policy that limits access to Snowflake CLI only

To let specific users connect with Snowflake CLI without allowing access from other Snowflake drivers, set up an [authentication policy](/user-guide/authentication-policies) first. Then configure Snowflake CLI to identify itself separately from the driver.

#### Create an authentication policy limited to Snowflake CLI

1. Use [CREATE AUTHENTICATION POLICY](/sql-reference/sql/create-authentication-policy) with `CLIENT_TYPES` set to `('SNOWFLAKE_CLI')`:

   Copy code

   ```
   CREATE AUTHENTICATION POLICY snowflake_cli_only
     CLIENT_TYPES = ('SNOWFLAKE_CLI');
   ```
2. Apply the policy to the user:

   Copy code

   ```
   ALTER USER user1
     SET AUTHENTICATION POLICY snowflake_cli_only;
   ```

#### Enable the policy in the Snowflake CLI configuration

Warning

If a user’s current policy allows drivers but doesn’t allow `SNOWFLAKE_CLI`, enabling this setting blocks that user from connecting with Snowflake CLI. Make sure the user’s policy allows `SNOWFLAKE_CLI` first.

Set `enable_separate_authentication_policy_id` in `config.toml`. This setting affects all connections from this Snowflake CLI configuration:

Copy code

```
[cli.features]
enable_separate_authentication_policy_id = true
```
