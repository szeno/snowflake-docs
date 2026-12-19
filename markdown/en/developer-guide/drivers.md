# Drivers

[Snowflake ODBC Driver 4.x](/developer-guide/odbc/odbc), the
[Snowflake Connector for Python](/developer-guide/python-connector/python-connector), and
[Snowflake JDBC Driver 5.x](/developer-guide/jdbc/jdbc) are generally available.
All three are built on the Universal Core, a shared Rust library.

See [Universal Core](/developer-guide/universal-core/universal-core).

Using languages such as Go, C#, JavaScript, and Python, you can write applications that perform operations on Snowflake. Use the drivers described in
this section to access Snowflake from applications written in the driver’s supported language.

For the recommended, minimum supported, and end-of-support versions of each driver, see [Client versions & support policy](/release-notes/requirements). For new driver releases, see [Snowflake connector, driver, and library monthly releases](/release-notes/clients-drivers/monthly-releases).

[Go Snowflake Driver](/developer-guide/golang/go-driver)
:   Connect to Snowflake and perform all standard operations with an interface for developing applications using the Go programming language.

[JDBC Driver](/developer-guide/jdbc/jdbc)
:   Connect to Snowflake from most client tools/applications that support JDBC.

[.NET Driver](/developer-guide/dotnet/dotnet-driver)
:   Connect to Snowflake with an interface to the Microsoft .NET open source software framework for developing applications.

[Node.js Driver](/developer-guide/node-js/nodejs-driver)
:   Connect to Snowflake with a native asynchronous Node.js interface.

[ODBC Driver](/developer-guide/odbc/odbc)
:   Connect to Snowflake using ODBC-based client applications.

[PHP PDO Driver for Snowflake](/developer-guide/php-pdo/php-pdo-driver)
:   Connect to Snowflake and perform all standard operations with an interface for developing PHP applications.

[Snowflake Connector for Python](/developer-guide/python-connector/python-connector)
:   Develop Python applications that can connect to Snowflake and perform all standard operations.

## Transport Layer Security (TLS) support

All Snowflake drivers support TLS to secure communications between the client and the Snowflake service. TLS 1.3 or later is supported for all drivers, except as noted in the following table.

**Snowflake Driver TLS Support**

| Driver | TLS 1.2 | TLS 1.3 | Notes |
| --- | --- | --- | --- |
| Go Snowflake Driver | ✔ | ✔ |  |
| JDBC Driver | ✔ | ✔ |  |
| .NET Driver | ✔ |  | - MacOS currently does not support TLS 1.3, but will once .NET 10 is released. - Windows supports TLS 1.3 for .NET 3.0 and .NET Framework 4.8 and later versions. |
| Node.js Driver | ✔ | ✔ |  |
| ODBC Driver | ✔ | ✔ |  |
| PHP PDO Driver for Snowflake | ✔ | ✔ |  |
| Snowflake Connector for Python | ✔ | ✔ |  |

Expand

Show lessSee more
