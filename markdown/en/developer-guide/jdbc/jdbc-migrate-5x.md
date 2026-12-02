# Migrating from JDBC Driver 4.x to 5.x

Version 5.x of the Snowflake JDBC Driver is built on the [Universal Core](/developer-guide/universal-core/universal-core). The `jdbc:snowflake:` URL and the JDBC API stay the same, except where this page notes differences. `net.snowflake.client.jdbc.SnowflakeDriver` still loads. It is deprecated in favor of `net.snowflake.client.api.driver.SnowflakeDriver`, which is the class registered with `java.sql.Driver`.

Migrating from JDBC Driver 3.x to 5.x requires the 4.x API migration first. See [Migrating from JDBC Driver 3.x to JDBC Driver 4.x](/developer-guide/jdbc/jdbc-migration). This page starts from that API.

The Universal Core (`sf_core`) is a shared Rust library that implements the networking, authentication, result-set fetching, and stage-transfer logic that every Snowflake driver needs. Each driver wraps that core in a thin, language-specific layer that exposes the interface its ecosystem expects; the Rust layer is not visible to application code.

Snowflake previously maintained a separate implementation of this logic in each driver, so a security fix or protocol change had to be applied separately to every one. Because the core is shared, a change to it reaches every driver built on it in that driver’s next release.

Replace `snowflake-jdbc` or `snowflake-jdbc-thin` with one 5.x artifact. Do not leave a 4.x jar on the same classpath: both drivers register `jdbc:snowflake:`, and `DriverManager` uses whichever it finds first. Most applications that are already on the 4.x API need no code changes. Validate on a non-production application before you change the production dependency.

## Install

Important

The driver loads a native library with JNI. It runs only on a JVM that permits JNI and native library loading.

The driver runs only when all of the following are true:

- A 64-bit JVM, Java 8 or later.
- Linux x86\_64 or aarch64, macOS x86\_64 or aarch64, or Windows x86\_64 or ARM64. On Linux the driver selects the glibc or musl library. When it cannot detect the C library, it selects glibc. Set `-Djdbc.libc=musl` on a musl host in that case.
- `net.snowflake:snowflake-jdbc-native:5.0.0` with a platform classifier, or `net.snowflake:snowflake-jdbc-native-all:5.0.0`.
- A writable `java.io.tmpdir`. The driver copies the native library from the jar there and loads it with JNI.
- No `snowflake-jdbc`, `snowflake-jdbc-fips`, or `snowflake-jdbc-thin` jar on the classpath.

Choose one package. `snowflake-jdbc-native` is the smaller one: the driver classes plus the native library for a single platform. Its other dependencies, such as protobuf, Jackson, and the SLF4J API, resolve from the POM. `snowflake-jdbc-native-all` is one larger jar that contains every platform and shades those dependencies, except SLF4J. Use it when the same jar has to run on more than one platform.

JNA is not required.

To replace `snowflake-jdbc-fips`, use `snowflake-jdbc-native-fips` with a platform classifier, or `snowflake-jdbc-native-all-fips`. See [Downloading / integrating the JDBC Driver](/developer-guide/jdbc/jdbc-download). The FIPS packages differ from `snowflake-jdbc-fips` in these ways:

- They neither bring nor use BouncyCastle FIPS. Cryptography and TLS run in the native library, so registering the `BCFIPS` provider, approved-only mode, and `jdk.tls.*` properties have no effect.
- They run on Linux with glibc 2.28 or later only. On a musl host, the connection fails with error `200900` and SQLSTATE `08001`.
- They reject `verify_certificates=false`, `tls_skip_verify=true`, and a private key that is 3DES-encrypted PKCS#8 or traditional encrypted PEM. AES-encrypted PKCS#8 and unencrypted keys work.
- `SnowflakeDriver.getFipsStatus().isFips()` reports whether the process loaded the FIPS build in FIPS mode.

After connecting, `DatabaseMetaData.getDriverVersion()` returns `5.0.0`.

### `snowflake-jdbc-native`

Set the classifier to the platform where the application runs: `linux-x86_64`, `linux-aarch_64`, `osx-x86_64`, `osx-aarch_64`, `windows-x86_64`, or `windows-aarch_64`. The examples use Linux x86\_64. With no classifier, the jar contains no native library and the driver does not run.

Maven:

Copy code

```
<dependency>
  <groupId>net.snowflake</groupId>
  <artifactId>snowflake-jdbc-native</artifactId>
  <version>5.0.0</version>
  <classifier>linux-x86_64</classifier>
</dependency>
```

Gradle:

Copy code

```
implementation "net.snowflake:snowflake-jdbc-native:5.0.0:linux-x86_64"
```

### `snowflake-jdbc-native-all`

This jar bundles a native library for every supported architecture and selects the one for the host at runtime.

Maven:

Copy code

```
<dependency>
  <groupId>net.snowflake</groupId>
  <artifactId>snowflake-jdbc-native-all</artifactId>
  <version>5.0.0</version>
</dependency>
```

Gradle:

Copy code

```
implementation "net.snowflake:snowflake-jdbc-native-all:5.0.0"
```

### Set the classifier from the build machine

Maven and Gradle do not detect the platform. To use the machine that runs the build, add the plugin below and use its property as the classifier in the `snowflake-jdbc-native` dependency above, in place of `linux-x86_64`. `snowflake-jdbc-native-all` does not use a classifier.

The [os-maven-plugin](https://github.com/trustin/os-maven-plugin) extension sets `${os.detected.classifier}`:

Copy code

```
<build>
  <extensions>
    <extension>
      <groupId>kr.motd.maven</groupId>
      <artifactId>os-maven-plugin</artifactId>
      <version>1.7.1</version>
    </extension>
  </extensions>
</build>
```

The [osdetector](https://github.com/google/osdetector-gradle-plugin) plugin sets `osdetector.classifier`:

Copy code

```
plugins {
    id 'com.google.osdetector' version '1.7.3'
}
```

## Native library and JVM settings

The JDBC classes stay in the JVM. Login, query execution, authentication, TLS, HTTP, and PUT and GET run in the Universal Core native library, loaded with JNI from the jar. JDBC Driver 4.x uses JNA for its credential cache. This driver does not. Do not add the JNA jars.

Result data and network buffers live off the JVM heap, so `-Xmx` does not limit them. `CLIENT_MEMORY_LIMIT` limits buffered result chunks, in megabytes. The default is 1536. A value of 0 removes that limit. Values the application reads, such as strings, still occupy the JVM heap.

Snowflake traffic does not use JSSE or the Apache HTTP client. These settings do not apply:

- `javax.net.ssl.trustStore`, `javax.net.ssl.trustStorePassword`, `javax.net.ssl.trustStoreType`. Set `custom_root_store_path` to a PEM file. It replaces the default root store, so the file has to contain every certificate authority the connection needs.
- `jdk.tls.client.protocols`, `jdk.tls.disabledAlgorithms`. Set `min_tls_version` and `max_tls_version` to `tls12` or `tls13`. The 4.x spellings `TLSv1.2` and `TLSv1.3` are also accepted, in any letter case.
- A default `SSLSocketFactory` or `HostnameVerifier` on `HttpsURLConnection`.
- `net.snowflake.jdbc.ocspFailOpen`, `net.snowflake.jdbc.ocspResponseCacheDir`. *(BD#46)*
- `net.snowflake.jdbc.enableBouncyCastle`, `net.snowflake.jdbc.useBundledBouncyCastleForPrivateKeyDecryption`. `privateKey`, `private_key_file`, and `private_key_base64` still work.
- `net.snowflake.jdbc.max_connections`, `net.snowflake.jdbc.max_connections_per_route`.
- `net.snowflake.jdbc.http_client_connection_timeout_in_ms`, `net.snowflake.jdbc.http_client_socket_timeout_in_ms`. The connection properties `HTTP_CLIENT_CONNECTION_TIMEOUT`, `HTTP_CLIENT_SOCKET_TIMEOUT`, and `networkTimeout` take milliseconds and apply in whole seconds, rounded up. Each HTTP attempt uses a 300-second wall-clock timeout, measured from the start of the attempt to the end of the response body, so arriving bytes do not extend it and a response that takes longer than five minutes fails. Result-chunk downloads are outside that limit. A chunk download that receives no data for 30 seconds times out and is retried with backoff. Set the timeout in seconds with `chunkDownloadReadTimeout`; setting `HTTP_CLIENT_SOCKET_TIMEOUT` explicitly also sets it, and `0` or a negative value disables the timer. A body that breaks off mid-download is retried either way. `networkTimeout` does not bound retries of query requests. *(BD#77, BD#78)*

## Proxy

Set an HTTP or HTTPS proxy with `useProxy`, `proxyHost`, and `proxyPort`, or with `-Dhttp.useProxy=true` plus `http.proxyHost` or `https.proxyHost` and the matching port. The JVM properties apply when the connection does not set a proxy, and both a host and its port must be set. `http.nonProxyHosts` is included, and the `NO_PROXY` environment variable is merged into it.

`-DsocksProxyHost`, `-DsocksProxyPort`, and `java.net.useSystemProxies` do not apply. `disableSocksProxy` does not change routing. *(BD#64)*

The macOS or Windows system proxy is used only when `use_proxy_env=true` (default `false`) and no proxy environment variable is set. The driver reads it when it builds an HTTP client. Connections with the same TLS, proxy, and connect-timeout settings share that client, so a later change to the system proxy is not picked up until those settings change, the JVM restarts, or `SNOWFLAKE_DISABLE_HTTP_CLIENT_CACHE=true` is set. Explicit proxy settings (`useProxy`, `proxyHost`, `http.useProxy`) are unaffected.

`nonProxyHosts=foo.com` bypasses `foo.com` and its subdomains. JDBC 4.x bypasses only the exact host. `*` bypasses domains and not IP addresses. `10.0.0.0/8` is a CIDR. `192.168.*` is not. Matching is case-sensitive. *(BD#65)*

## Logging

Driver messages and native-library messages are delivered to the application logger. Native-library messages use `net.snowflake.client.CoreLogger`. DEBUG is the finest level.

SLF4J is recommended. `snowflake-jdbc-native` depends on the SLF4J API. `snowflake-jdbc-native-all` does not include it, so add `slf4j-api` to the application. Add a binding such as Logback, and select the SLF4J logger:

```
-Dnet.snowflake.jdbc.loggerImpl=net.snowflake.client.log.SLF4JLogger
```

Set the level on `net.snowflake.client` and `net.snowflake.client.CoreLogger`.

When `net.snowflake.jdbc.loggerImpl` is unset, delivery uses `java.util.logging` (`net.snowflake.client.log.JDK14Logger`). With that logger, a `tracing` connection property writes `%h/snowflake_jdbc%u.log` unless `java.util.logging.config.file` is set.

`SNOWFLAKE_TROUBLESHOOTING_ENABLED=true`, set before the process starts, writes `sf_driver_troubleshooting.log`. `SNOWFLAKE_TROUBLESHOOTING_REPORT_PATH` selects the directory. Otherwise the file is written in the current directory.

## Configuration differences

Camel-case names such as `proxyHost`, `loginTimeout`, `putGetMaxRetries`, and `oauthClientId` are mapped to the names the Universal Core uses. `browser_response_timeout` is mapped to `authentication_timeout`.

| 4.x name or call | 5.x |
| --- | --- |
| `clientRequestMfaToken`, `setEnableClientRequestMfaToken` | Ignored, with a log warning. Use `clientStoreTemporaryCredential`. *(BD#5)* |
| `setEnableClientStoreTemporaryCredential` | Removed. Use `setClientStoreTemporaryCredential`. *(BD#31)* |
| `setOcspFailOpen`, `disableOCSPChecks`, `insecureMode` | No OCSP. Set `crl_check_mode` to `ENABLED` (fail-close) or `ADVISORY` (fail-open). The default is `DISABLED`. *(BD#46)* |
| `ocspFailOpen` | Still accepted, but it is no longer a TLS setting: it is forwarded as a login session parameter and checks no certificate. *(BD#46)* |
| `setHttpHeadersCustomizers` | Removed. *(BD#43)* |
| `setClientConfigFile` | Removed. Configure logging on the application logger. *(BD#31)* |
| `SnowflakeDataSource.setNetworkTimeout` | Absent. `Connection.setNetworkTimeout` does not store the value, and `getNetworkTimeout` returns `0`. *(BD#31, BD#41)* |
| `setEnablePutGet` | Absent. The connection property `enablePutGet` still applies. *(BD#31)* |
| `setStringsQuotedForColumnDef` | Absent. The connection property `STRINGS_QUOTED_FOR_COLUMN_DEF` still applies. *(BD#31)* |
| `setDisableGcsDefaultCredentials`, `disableGcsDefaultCredentials` | Not read. *(BD#31)* |
| `ownerOnlyStageFilePermissionsEnabled` | Not read. A GET writes mode `0600` on Unix. Set `unsafe_file_write` to `true` to restore the process umask. *(BD#56)* |
| `putGetMaxRetries` unset | PUT and GET retry 6 times. JDBC 4.x retries 25. A zero or negative value also gives 6. A positive value is used as given. *(BD#79)* |
| `maxHttpRetries` | Counts total attempts, not retries after the first attempt. The default is 6, where JDBC 4.x defaults to 7 retries. `0` or a negative value is ignored and the default applies, so there is no unlimited setting. It does not apply to PUT and GET, which use `putGetMaxRetries`, or to logout. Set `maxHttpRetries=N+1` to match a 4.x setting of `N`. |
| `client_config_file`, `SF_CLIENT_CONFIG_FILE`, `sf_client_config.json` | Easy Logging is not supported. No file is read, and the environment variable and default locations are ignored without a message. `client_config_file` is accepted, ignored, and logs an `Unknown parameter` warning. To capture logs, use `SNOWFLAKE_TROUBLESHOOTING_ENABLED`, the `tracing` property, `-Djava.util.logging.config.file`, or SLF4J. |
| `disablePlatformDetection` | Trimmed and case-insensitive. `true`, `1`, and `on` disable detection; `false`, `0`, and `off` keep it on. Any other value is ignored without a warning. JDBC 4.x accepted only `true` and `on` for the connection property and only `true` for the system property. `SNOWFLAKE_DISABLE_PLATFORM_DETECTION` still disables only for `true`. |
| `SnowflakeDriver.EMPTY_PROPERTIES` | Always empty and read-only. Every `Properties` mutator, including on a `clone()`, throws `UnsupportedOperationException`. Copy it into a new `Properties` before adding entries. Passing it to `connect` is unaffected. |
| `disableQueryContextCache`, `private_key_pwd`, `PRIVATE_KEY_PWD`, `PRIVATE_KEY_BASE64`, `wifHost`, `workloadIdentityHost` | No longer applied in a `connections.toml` or `config.toml` profile, and the setting is lost without an error. `disable_query_context_cache`, `PRIVATE_KEY_FILE_PWD`, and `workload_identity_host` still apply. *(BD#71)* |
| `/snowflake/session/token`, `SKIP_TOKEN_FILE_PERMISSIONS_VERIFICATION` | Not read. Supply the token file path explicitly. `SNOWFLAKE_HOME` is used only when that directory exists; otherwise the platform config directory is used. *(BD#71)* |

Expand

Show lessSee more

Drivers built on the Universal Core do not support OCSP-based certificate revocation checking. Revocation checking is available only through CRLs (certificate revocation lists), and it is off by default.

If you require revocation checking, enable CRL checking and evaluate it in a non-production environment under a realistic workload. Confirm that your network allows outbound access to the CRL distribution points named in Snowflake’s certificate chain: a driver that cannot reach a distribution point cannot complete a revocation check.

## Behavior differences

### Authentication

- **`clientRequestMfaToken=false` does not turn caching off.** Set `clientStoreTemporaryCredential=false`. That one property covers MFA, browser, and OAuth token caching. Both default to `true`. *(BD#5)*
- **OAuth token and authorization URLs must use HTTPS.** A non-loopback `http://` value is rejected at connect. *(BD#10)*
- **Remove workload-identity settings unless `authenticator=WORKLOAD_IDENTITY`.** A non-empty provider, Entra resource, Azure client id, impersonation path, or `wif_host`, or `workloadIdentityAwsUseOutboundToken=true`, fails the connection. JDBC 4.x ignored those settings on other authenticators. *(BD#48)*
- **Remove `workloadIdentityImpersonationPath` when the provider is `OIDC`.** JDBC 4.x ignored the path and logged in as the original identity. *(BD#49)*
- **An Azure `workloadIdentityImpersonationPath` with one entry is accepted.** JDBC 4.x fails any non-empty path on Azure with `Identity impersonation is not available on Azure`. Outside AKS, a path with exactly one comma-separated entry is accepted and the entry is not validated as an Azure client id. Two or more entries fail. On AKS any path fails and the injected identity is used directly. *(BD#74)*
- **Remove `workloadIdentityAwsExternalId`.** With AWS workload identity a non-empty value fails the connection. The value is not sent on `AssumeRole`. *(BD#73)*
- **Local workload-identity failures have no SQLSTATE or vendor code.** `getSQLState()` is null and `getErrorCode()` is `0`. JDBC 4.x used `08000` and `200071`. *(BD#75)*
- **A missing OAuth client id, secret, or token URL is one error** naming every missing `oauth_client_id`, `oauth_client_secret`, and `oauth_token_request_url`. JDBC 4.x reports the first gap as vendor code `200001`. *(BD#6)*
- **A workload-identity token without `iss` or `sub` is sent to Snowflake.** JDBC 4.x rejects it locally for the `OIDC`, `AZURE`, and `GCP` providers. A token that is not three dot-separated segments with a base64url JSON payload still fails before login. Azure and GCP tokens are sent as returned.
- **`clientStoreTemporaryCredential=true` enables the external-browser ID-token cache on Linux.** JDBC 4.x on Linux uses the cache only when the `CLIENT_STORE_TEMPORARY_CREDENTIAL` session parameter is `true`. The property and the session parameter are one setting. *(BD#42)*
- **Concurrent interactive logins that share a token-cache key raise one prompt.** With `clientStoreTemporaryCredential` and `DISABLE_PARALLEL_USER_PROMPT` both `true`, the first login stores the token and the others reuse it. `DISABLE_PARALLEL_USER_PROMPT` defaults to `true` and does not exist in JDBC 4.x, which raises one browser or MFA prompt per connection. Set it to `false` to restore a prompt per connection. A first login that fails or times out does not suppress the other prompts. *(BD#55)*
- **`private_key` accepts a PEM string.** It starts with `-----BEGIN` and is decrypted with `private_key_password` when that is set. A malformed PEM fails with `Invalid private key format`, and setting both `private_key` and `private_key_file` is rejected. JDBC 4.x has no `private_key` property. The `PrivateKey` object, `private_key_file`, and `private_key_base64` work as before. *(BD#52)*

OAuth authorization-code login differs from JDBC 4.x:

- **Configuration is validated later.** Only a malformed or non-HTTPS URL fails at connect. An `https` redirect URI is accepted, but the browser redirect does not complete because the local callback listener serves plain HTTP. A single `oauthAuthorizationUrl` or `oauthTokenRequestUrl` is accepted, and the other defaults to the account host. Unset client credentials are sent as they are and the identity provider rejects them. No host-mismatch warning is logged. The default `LOCAL_APPLICATION` client applies only when `oauthClientId` and `oauthTokenRequestUrl` are both unset, so setting the token URL to the account’s own endpoint without credentials fails.
- **A client id without a client secret is accepted.** The token request sends the client id in the form body, with no `Authorization` header and no `client_secret`. A provided secret is still sent as HTTP Basic. JDBC 4.x fails with `passing oauthClientSecret is required for OAUTH_AUTHORIZATION_CODE authentication`.
- **A refresh-token request is retried less often.** It is retried only when the connection was never made or on HTTP 429 or 503, where JDBC 4.x retries on 408, 429, 5xx, and network errors until the login timeout. After any failure the driver starts browser login at once. The cached token is kept after a connect failure or HTTP 429 or 503, and deleted when the identity provider rejects it. JDBC 4.x deletes it after any failed refresh.

Password, key-pair, and external-browser login keep the same authenticator names.

### Statements and batches

- **`Statement.getQueryID()` after a synchronous multi-statement execute returns the parent id.** JDBC 4.x returns the first child’s id. *(BD#24)*
- **`getUpdateCount()` after a result-set statement returns `-1`**, including `SELECT`, PUT, GET, and REMOVE. *(BD#58)*
- **`executeBatch()` with an update count above `Integer.MAX_VALUE` returns `SUCCESS_NO_INFO` (`-2`).** JDBC 4.x throws `BatchUpdateException` vendor code `200058`. *(BD#2)*
- **`getBatchQueryIDs()` keeps one slot per statement**, including a failed statement. An array bind records one id. JDBC 4.x records none. *(BD#3)*
- **`getUpdateCount()` after `executeBatch()` returns `-1`.** JDBC 4.x returns the last count. *(BD#4)*
- **`addBatch()` rejects a later row that omits a placeholder bound on the first row.** *(BD#11)*
- **A failed array-bind `executeBatch()` throws `BatchUpdateException`.** `catch (SnowflakeSQLException)` does not see it. *(BD#72)*

### Results

- **`JDBC_ARROW_TREAT_DECIMAL_AS_INT` applies to JSON results.** With `JDBC_QUERY_RESULT_FORMAT=JSON`, `JDBC_TREAT_DECIMAL_AS_INT=false`, and `JDBC_ARROW_TREAT_DECIMAL_AS_INT` left at its default `true`, `getObject()` returns `Long` for a scale-0 number. JDBC 4.x returns `BigDecimal`. Metadata still follows `JDBC_TREAT_DECIMAL_AS_INT`, so the SQL type can be `DECIMAL` while `getObject()` returns `Long`. A connection that leaves both properties at `true` sees no change. *(BD#60)*
- **A `GEOGRAPHY` or `GEOMETRY` column in `WKB` or `EWKB` output reports `VARCHAR`.** `getColumnType()` is `VARCHAR` and `getColumnClassName()` is `java.lang.String`, while `getObject()` and `getBytes()` still return the bytes. JDBC 4.x reports `BINARY`. Code that reads the column type and then treats the value as text can mangle the bytes. `GeoJSON` and `WKT` output is `VARCHAR` on both drivers. *(BD#53)*
- **`getDate(int, Calendar)` accepts a null `Calendar`.** It returns the stored calendar day without applying the JVM default time zone. JDBC 4.x throws `NullPointerException`. *(BD#8)*
- **`getBoolean()` on a `TIME` column with scale 0 to 4 reports `type:boolean`.** It still throws vendor code `200038`. JDBC 4.x reports `type:Boolean`. *(BD#9)*
- **`getFunctionColumns` fills `FUNCTION_SCHEM` with the function’s schema.** JDBC 4.x copies the schema pattern, so `%` or null appears in the column. An exact schema name matches. When the driver substitutes the session database for a null catalog, `FUNCTION_CAT` holds that database, where JDBC 4.x leaves it null. *(BD#19, BD#20)*
- **`isLast()` and `isAfterLast()` on a `DatabaseMetaData` result set return a boolean.** JDBC 4.x throws a `SQLFeatureNotSupportedException` subclass from the query-backed metadata calls, so a `catch` around those two methods no longer runs. *(BD#21)*

### DataSource

- **`DataSource.getProperties()` returns a copy.** Configure the DataSource with its setters: editing the returned map no longer changes later connections. A user and password passed to `getConnection(username, password)` apply to that call only and no longer appear in a later `getProperties()`. *(BD#44)*
- **`DataSource.getConnection()` no longer rejects a missing username up front.** A programmatic-access-token, `OAUTH_AUTHORIZATION_CODE`, or `OAUTH_CLIENT_CREDENTIALS` login, and OAuth or workload identity set outside `setAuthenticator`, connect with no username. Password, key-pair, external-browser, Okta, and MFA login still fail, but at connect and with the message `Missing required parameter: user`, so code matching on `Cannot create connection because username is missing in DataSource properties.` has to change. An empty-string username counts as missing. *(BD#45)*
- **`PooledConnection.getConnection()` invalidates the handle it returned last.** Code still holding the older handle gets vendor code `200052` and SQLSTATE `08003` from `createStatement()` and the other calls that need a live connection, and `isClosed()` returns `true`. JDBC 4.x leaves both handles working against the same session. *(BD#36)*
- **A closed logical handle no longer reaches the physical connection.** `setClientInfo`, both `getClientInfo` methods, `unwrap`, and `isWrapperFor` throw vendor code `200052` and SQLSTATE `08003`. `unwrap(Connection.class)` returns the closed handle itself. *(BD#29, BD#33)*
- **`PooledConnection.getConnection()` after `close()` throws a `SnowflakeSQLException`** with vendor code `200052` and SQLSTATE `08003`. JDBC 4.x throws `NullPointerException`, so a `catch (NullPointerException)` there no longer runs. *(BD#27)*
- **`abort()` on a pooled handle marks it closed and fires `connectionErrorOccurred`.** `isClosed()` returns `true`, and `PooledConnection.getConnection()` then throws vendor code `200052` and SQLSTATE `08003`. JDBC 4.x leaves `isClosed()` false and fires no event when the abort succeeds. *(BD#40)*
- **`connectionErrorOccurred` no longer fires for caller mistakes.** A `SQLFeatureNotSupportedException`, a rejected client-info property, and an `unwrap` to an unsupported type reach the caller without the event, so a pool no longer evicts a healthy connection over them. Any other `SQLException` still fires it. *(BD#26, BD#32, BD#35)*
- **A listener that throws a `RuntimeException` no longer stops dispatch or escapes `close()`.** The exception is logged and the remaining listeners still run. An `Error` still propagates. *(BD#28)*
- **A listener handling `connectionClosed` observes `isClosed()` as `true`.** JDBC 4.x reports `false`. *(BD#30)*

### Driver

- **`Driver.getPropertyInfo` asks for `user` and `password`** when `authenticator` is empty or `USERNAME_PASSWORD_MFA`. *(BD#68, BD#69)*
- **`Driver.getPropertyInfo` does not include a malformed URL.** SQLSTATE stays `08000` and vendor code stays `200059`. *(BD#66)*
- **`Driver.getPropertyInfo` rejects a non-String `proxy_host`, `proxy_port`, `proxyHost`, or `proxyPort`** with SQLSTATE `22023` and vendor code `200033`. `connect` applies no such check, so an integer `proxy_port` still connects. Only a `Properties.put` of a non-`String` reaches this; a URL query value is always a string. *(BD#67)*
- **`Driver.getPropertyInfo` parses a `jdbc:snowflake:auto` URL the same way `connect` does.** A malformed auto URL reports `INVALID_PARAMETER_VALUE` rather than `INVALID_CONNECTION_STRING`, so code matching the latter has to accept it. *(BD#71)*

### Connection

- **`jdbc:snowflake:auto` also reads `[connections.<name>]` from `config.toml`.** `connections.toml` wins when both files define the name. Profile selection falls back through `SNOWFLAKE_DEFAULT_CONNECTION_NAME`, `default_connection_name` in `config.toml`, and then `default`. *(BD#71)*
- **`jdbc:snowflake:auto` validates strictly.** A malformed query, a URL fragment, a duplicate alias, and a non-String selector in `Properties` report `INVALID_PARAMETER_VALUE`. Two aliases with equal values are accepted, where JDBC 4.x rejected them. *(BD#71)*
- **A missing profile carries SQLSTATE `22023` and vendor code `200047`.** The message is unchanged, so it can be classified instead of string-matched. JDBC 4.x reported no SQLSTATE and vendor code `0`. *(BD#71)*
- **`unwrap` and `isWrapperFor` work on more types.** `DatabaseMetaData.isWrapperFor`, `DataSource.unwrap`, `createClob()` results, and `PooledConnection` implement them. JDBC 4.x throws from `DatabaseMetaData.isWrapperFor`, returns null from `DataSource.unwrap`, and has no `unwrap` on the other two. `getClob()` results have none on either driver. *(BD#12)*
- **`submitTelemetry(null)` throws `SnowflakeSQLException`** with the message `jsonPayload must not be null`, no SQLSTATE, and vendor code `0`. JDBC 4.x throws `IllegalArgumentException`, so a `catch (IllegalArgumentException)` no longer runs.
- **A response without a query context keeps the query-context cache.** An empty `entries` array clears it. JDBC 4.x clears the cache when the query context is missing. The cache is internal, so no application change is needed.
- **`Properties` override URL options, and `connectionName` and `connection_name` are matched case-insensitively.** JDBC 4.x matched the exact, case-sensitive `connectionName` URL key. A `url` entry in `Properties` supplies the auto URL when the JDBC URL argument is blank. *(BD#71)*

### Clob

- **`setAsciiStream` writes characters.** `'a'` then `'b'` yields `"ab"`. JDBC 4.x yields `"98"`. *(BD#14)*
- **`free()` invalidates the handle.** JDBC 4.x leaves an empty Clob that still accepts calls. *(BD#15)*
- **`position` searches forward from 1.** `position("world", 1)` on `"hello world"` returns `7`. *(BD#16)*
- **`setString(pos, str, offset, len)` copies `len` characters.** `setString(1, "XXhelloYY", 2, 5)` writes `"hello"`. JDBC 4.x writes `"hel"`. *(BD#17)*
- **`setString` overwrites.** `"hello world"` plus `setString(1, "HELLO")` is `"HELLO world"`. JDBC 4.x yields `"HELLOhello world"`. *(BD#13)*

### PUT and GET

- **PUT canonicalizes every source path**, including `..` and a symlink. A symlinked file is uploaded under the target’s base name. *(BD#57)*
- **An auto-compressed PUT does not store `Content-Encoding: gzip`.** GET and COPY still use the compression recorded with the file. *(BD#76)*
- **The size columns are `BIGINT`, not `DECIMAL`.** Under the default `JDBC_TREAT_DECIMAL_AS_INT=true`, PUT `source_size` and `target_size` and GET `size` report `BIGINT`, type name `NUMBER`, precision 64, and `getObject()` returns `Long`, so a cast of `getObject()` to `BigDecimal` throws `ClassCastException`. `getLong`, `getString`, and `getBigDecimal` are unaffected. `status` and `message` are `VARCHAR` with declared length 10000 rather than 20480. *(BD#54)*
- **A GET writes mode `0600` on Unix** rather than following the process umask. A second local account or group that could read downloaded stage files loses access unless the deployment sets `unsafe_file_write` to `true`. Windows is unaffected. *(BD#56)*
- **A failed GET leaves an existing destination file intact.** The download is staged as `<dst>.part` and renamed on success, so cleanup code that deleted a truncated destination is no longer needed. A hard process kill can leave a `.part` file behind. *(BD#25)*
- **A GET whose files collapse to one local basename logs a `WARNING`** naming every colliding basename. The result status and the surviving file are unchanged. *(BD#61)*
- **Client-side-encrypted Azure and GCS uploads record `EncryptionLibrary` as `Rust(OpenSSL)`.** JDBC 4.x records `Java 5.3.0`. Download ignores the field on both drivers, so a GET of a file either driver uploaded still decrypts.
- **Snowflake can choose the GCS storage endpoint.** The driver declares the `GCS_ENDPOINT_IN_STAGE_LOCATIONINFO` login capability and uses the `endPoint` that Snowflake returns. Otherwise it computes the host as before, except that `useVirtualUrl` takes precedence over a regional host. `SNOWFLAKE_GCS_FORCE_VIRTUAL_STYLE_DOMAINS` is ignored.

### TLS

- **The TLS ClientHello offers a classical key share first.** It offers X25519 first (P-256 in FIPS builds) and sends one classical key share, so it fits in one packet whatever the JDK version. X25519MLKEM768 is still offered, and a server that prefers it asks for it with a HelloRetryRequest, which costs one extra round trip. Set `tls_prefer_post_quantum=true` to offer X25519MLKEM768 first. `jdk.tls.namedGroups` has no effect. JDBC 4.x follows the JDK defaults: JDK 26 and earlier offer X25519 and no post-quantum group, and JDK 27 and later offer X25519MLKEM768 first with a ClientHello of about 1.5 KB.

### Errors

- **`STATEMENT_CLOSED` (`200024`) and `INVALID_VALUE_CONVERT` (`200038`) have no SQLSTATE.** JDBC 4.x reports `0A000`, which pools such as HikariCP treat as a reason to evict the connection. Match on the vendor code instead. Constants that carry `0A000`, such as `RESULTSET_ALREADY_CLOSED`, keep it.
- **Many error codes are never raised.** Failures in login, connection properties, server responses, and result handling report vendor code `0` and no SQLSTATE, unless Snowflake or the core sets one (for example `HYT00` for timeouts). A login that Snowflake rejects still reports `08001`. A missing `user` or `password` raises `MISSING_USERNAME` or `MISSING_PASSWORD`. PUT and GET I/O failures raise `FILE_OPERATION_UPLOAD_ERROR`, `FILE_OPERATION_DOWNLOAD_ERROR`, or `IO_ERROR`. Code that matches `CONNECTION_ERROR`, `MISSING_CONNECTION_PROPERTY`, `FILE_IS_DIRECTORY`, `BAD_RESPONSE`, `INTERRUPTED`, `STATEMENT_ALREADY_RUNNING_QUERY`, `MAX_RESULT_LIMIT_EXCEEDED`, or `NO_VALID_DATA` no longer matches.
- **Some failures JDBC 4.x raised no longer occur.** A second execution on a running statement waits and runs. Truncated results and malformed multi-statement metadata succeed. `Thread.interrupt()` does not end a wait for a result.
- **A `SnowflakeSQLException` built with an unknown vendor code has the code as its message.** The message is `<code>: [params]` when parameters are given. JDBC 4.x renders `!<code>!` and drops the parameters. There is no message bundle, so `ErrorCode.errorMessageResource` no longer exists and code that references it does not compile. Only exceptions that application code builds itself are affected.

### Loader API

- **Names that contain a double quote work.** Database, schema, table, column, and key names have embedded quotes doubled, so `A"B` becomes `"A""B"`. JDBC 4.x places the name unescaped in the SQL and the load fails. Vector column names in the cast list are also quoted, so names that are not all upper case now resolve.
- **The local staging directory stays under `<java.io.tmpdir>/snowflake/stage/`.** A table named `.` uses `_` and `..` uses `__`. On Windows, `/`, `<`, `>`, `:`, `"`, `|`, `?`, and `*` in the name become `_`. A path that still resolves outside the staging base fails with `Could not initialize the local staging area`.
- **Local staging batch directories have mode `0700` on POSIX file systems.** JDBC 4.x uses the process umask, for example `0755`. Windows is unchanged.
- **`close()` closes both connections** even when closing the first throws `SQLException`. It throws `Loader.ConnectionError` for the first failure and adds a second failure as a suppressed exception. JDBC 4.x leaves the upload connection open.
- **`finish()` before `start()` reports `the loader was never started`.** JDBC 4.x includes the message of an internal `NullPointerException`. The exception type and the `Failed to join StreamLoader queue:` prefix are unchanged.

Every behavior difference between the generally available driver and the version built on the Universal Core is catalogued in the driver source repository, as a machine-readable file listing each entry’s previous behavior, new behavior, classification, and whether it is a breaking change. Read it in full before you upgrade an application you cannot easily roll back:

- [Snowflake JDBC Driver 5.x behavior-difference catalog](https://github.com/snowflakedb/drivers/tree/main/jdbc/behavior_differences)

The sections above summarize the entries most likely to affect an existing application. The catalog is the complete list.

## Differences removed during preview

Earlier preview builds differed from JDBC Driver 4.x on these items. Those behavior differences have been removed:

- `Statement.executeLargeUpdate(String)`, `PreparedStatement.executeLargeUpdate()`, and `Statement.getLargeUpdateCount()` threw `UnsupportedOperationException`. They now return the update count as a `long`. `executeLargeUpdate(sql, Statement.NO_GENERATED_KEYS)` runs the statement, and `RETURN_GENERATED_KEYS`, column indexes, and column names throw `SQLFeatureNotSupportedException`, as `executeUpdate` does in JDBC 4.x.
- `Statement.getGeneratedKeys()` threw `SQLFeatureNotSupportedException`. It now returns an empty result set whose getters return type defaults, as in JDBC 4.x.
- `Connection.prepareStatement` with generated-keys flags, column indexes, or column names reported SQLState `0A000` and vendor code `200035`. It now reports no SQLState and vendor code `0`, as in JDBC 4.x.
- A programmatic-access-token login with a token and no password connects. *(BD#1)*
- Binding a `DATE` when `DATE_OUTPUT_FORMAT` contains `MON` succeeds. *(BD#7)*
- `getTransactionIsolation()` returns the value last set. The default is `TRANSACTION_NONE`. *(BD#18)*
- A query-context cache entry is displaced when a new id arrives at the same priority. *(BD#59)*
- An Okta authenticator rejection includes the Snowflake message. *(BD#63)*
- `setClientInfo` on a closed connection throws `SQLClientInfoException` with SQLSTATE `08003` and vendor code `200052`. *(BD#22)*
- `isValid()` on a closed pooled handle returns `false` without calling the physical connection. *(BD#34)*
- A closed logical connection rejects statement, metadata, and transaction calls with vendor code `200052` and SQLSTATE `08003`. *(BD#37)*
- A pooled `DataSource` is not `Referenceable` and cannot be rebuilt from a JNDI `Reference`, and `PooledConnection` statement-event listeners are accepted but never called. *(BD#38, BD#39)*
- A GCS PUT with `OVERWRITE=TRUE` re-uploads the file and reports `UPLOADED`, even when the content matches. *(BD#47)*
- `putGetMaxRetries` has no upper bound: `101` is used as `101`. *(BD#62)*
- A GET from a client-side-encrypted GCS stage over virtual-host URLs writes decrypted bytes. *(BD#70)*
