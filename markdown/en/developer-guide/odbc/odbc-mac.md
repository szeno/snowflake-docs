# Installing and configuring the ODBC Driver 4.x for macOS

**Version: 4.x.** [Switch to ODBC 3.x](/developer-guide/odbc/odbc-mac-3x) · [Choose another task](/developer-guide/odbc/odbc).

Similar to Windows, macOS utilizes named data sources (DSNs) for connecting ODBC-based client applications to Snowflake.

Important

These instructions install ODBC 4.x. Installing 4.x replaces 3.x on the machine. If you currently use 3.x,
read the [migration guide](/developer-guide/odbc/odbc-migration) and validate on a separate host first.
To stay on 3.x, use the [3.x macOS instructions](/developer-guide/odbc/odbc-mac-3x).

## Prerequisites

### Operating system

For a list of the operating systems supported by Snowflake clients, see [Operating system support](/release-notes/requirements#label-client-operating-system-support).

### iODBC

The following instructions use iODBC. If your application uses unixODBC, configure the driver-manager encoding as described below.

**Install with Homebrew**

To install iODBC with [Homebrew](https://brew.sh), run:

Copy code

```
brew install libiodbc
```

**Install the SDK package**

Alternatively, install the iODBC SDK package.

You can download the iODBC from:

> <https://www.iodbc.org/dataspace/doc/iodbc/wiki/iodbcWiki/Downloads>

To install the iODBC SDK package:

1. After downloading iODBC, double-click on the downloaded .dmg file.
2. Double-click on the installer file, `iODBC-SDK.pkg`, and follow the prompts.

   By default, the package installs the software in the `/Library/Application Support/iODBC/bin` directory. You can add this directory to the
   `$PATH` environment variable to avoid needing to specify the full pathname to execute any of the iODBC commands.

## Step 1: Install the ODBC Driver

**Install with Homebrew**

To install the Snowflake ODBC driver for macOS with [Homebrew](https://brew.sh), run:

Copy code

```
brew install --cask snowflake-odbc
```

To upgrade the driver later, run:

Copy code

```
brew upgrade --cask snowflake-odbc
```

**Install the driver package manually**

Alternatively, to install the driver manually:

1. If you haven’t already downloaded the driver, download it now. For details, see [Downloading the ODBC Driver 4.x](/developer-guide/odbc/odbc-download).
2. Open the downloaded disk image, `snowflake-odbc-<version>.universal.dmg`.
3. Open the `.pkg` installer in the disk image, and follow the prompts.

   You will likely be prompted for the administrator/sudo password for the machine on which you are installing the driver.

If you choose the default directory when prompted, the installer installs the ODBC driver files in the following directories:

> `/opt/snowflake/snowflakeodbc`
>
> `/Library/ODBC`

The 4.x installer places a default `sf.odbc.ini` at `/opt/snowflake/snowflakeodbc/` with `DriverManagerEncoding=UTF-32`,
which matches iODBC. macOS 27 and later doesn’t have a built-in driver manager, so you must install one
(iODBC or unixODBC) before you use the driver. If you use unixODBC on macOS, create a user-level file at
`~/.snowflake/sf.odbc.ini` and set `DriverManagerEncoding=UTF-16`. See
[Configuration differences](/developer-guide/odbc/odbc-migration#label-odbc-migration-config).

## Step 2: Configure the ODBC Driver

To configure the ODBC driver for macOS, create one or more data source (DSNs), which are stored in the following files, depending on the type of DSN you create:

> - User DSNs: `~/Library/ODBC/odbc.ini`
> - System DSNs: `/Library/ODBC/odbc.ini`

To create a DSN, edit the appropriate `odbc.ini` file.

### Creating a DSN by adding an entry in the `odbc.ini` file

If a user or system DSN has already been created for the driver, add the new entry to the `odbc.ini` file that already exists in the corresponding directory for the type of DSN you are creating. If you are creating the first DSN
for the driver, you must manually create the `odbc.ini` file and add the entry to the file.

For each DSN, specify:

- DSN name and driver name (**Snowflake ODBC**), in the form of `<dsn_name> = <driver_name>`.
- Directory path and name of the driver file. Version 4.x installs `libsfodbc.dylib` under `/opt/snowflake/snowflakeodbc/`.
- Connection parameters, such as `server` and `uid` (user login name). Any connection parameters you add to the DSN do not need to be specified in the ODBC connect string.
- Any additional parameters, such as default `role`, `database`, and `warehouse`.

Parameters are specified in the form of `<parameter_name> = <value>`. For details about the parameters that can be set for each DSN, see [ODBC configuration and connection parameters](/developer-guide/odbc/odbc-parameters).

The following example illustrates an `odbc.ini` file that configures two data sources that use different forms of an
[account identifier](/user-guide/gen-conn-config) in the `server` URL:

- `testodbc1` uses the [account name as an identifier](/user-guide/admin-account-identifier#label-account-name-using) for the account `myaccount` in the
  organization `myorganization`.
- `testodbc2` uses the [account locator](/user-guide/admin-account-identifier#label-account-locator) `xy12345` as the account identifier.

  Note that `testodbc2` uses an account in the AWS US West (Oregon) region. If the account is in a different region or if
  the account uses a different cloud provider, you need to
  [specify additional segments after the account locator](/user-guide/admin-account-identifier#label-account-locator).

  Copy code

  ```
  [ODBC Data Sources]
  testodbc1 = Snowflake ODBC
  testodbc2 = Snowflake ODBC

  [testodbc1]
  Driver      = Snowflake ODBC
  Description =
  uid         = peter
  server      = myorganization-myaccount.snowflakecomputing.com
  role        = sysadmin

  [testodbc2]
  Driver      = Snowflake ODBC
  Description =
  uid         = mary
  server      = xy12345.snowflakecomputing.com
  role        = analyst
  database    = sales
  warehouse   = analysis
  ```

Note the following:

- Both `testodbc1` and `testodbc2` have default roles.
- `testodbc2` also has a default database and warehouse.

## Step 3: Test the ODBC Driver

You can use the `iodbctest` command-line utility provided with iODBC to test the DSNs you create. If the utility isn’t installed,
install iODBC as described in the iODBC section of this topic.

- The Homebrew `libiodbc` formula is keg-only, so `iodbctest` isn’t linked into your `PATH`. It’s at
  `$(brew --prefix libiodbc)/bin/iodbctest`.
- The iODBC SDK package installs the utility in `/Library/Application Support/iODBC/bin`.

If you installed iODBC another way, use the `iodbctest` executable from that installation instead.

When prompted for the ODBC connect string, enter the required connection parameters (DSN name, server, user login name, and password), as well as any other parameters that you would like to enter as part of the connect string. The
connect string takes parameters in the form of `<parameter_name>=<value>`, e.g. `dsn=testodbc2`, with each parameter separated by a semi-colon (`;`) and no blank spaces. For the list of supported parameters, see
[ODBC configuration and connection parameters](/developer-guide/odbc/odbc-parameters).

Note

If you set the server and user login name in the DSN, the only required parameters in the connect string are the DSN name and user password.

Start the test utility. If you installed iODBC with Homebrew:

Copy code

```
"$(brew --prefix libiodbc)/bin/iodbctest"
```

If you installed iODBC with the SDK package:

Copy code

```
"/Library/Application Support/iODBC/bin/iodbctest"
```

Enter your DSN and authentication parameters when prompted. After connecting, confirm that the driver reports
version 4.x. For an application-level check, call `SQLGetInfo(SQL_DRIVER_VER)`; 4.0.0 reports `04.00.0000`.
