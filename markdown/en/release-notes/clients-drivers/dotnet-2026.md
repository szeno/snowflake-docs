# .NET Driver release notes for 2026

This article contains the release notes for the .NET Driver, including the following when applicable:

- Behavior changes
- New features
- Customer-facing bug fixes

Snowflake uses semantic versioning for .NET Driver updates.

See [.NET Driver](/developer-guide/dotnet/dotnet-driver) for documentation.

## Version 6.6.0 (December 9, 2026)

### New features and improvements

- Added the `SNOWFLAKE_ENABLE_LOCAL_FS_STAGE` environment variable for tests that use a `LOCAL_FS` stage. `PUT` and `GET` with a `LOCAL_FS` stage now require it to be set to `true`, including when credentials are renewed during a transfer. The `LOCAL_FS` location type is now matched case-insensitively, so a value such as `local_fs` is treated as a `LOCAL_FS` stage instead of a remote one. S3, Azure, and GCS stages are not affected.

### Bug fixes

- Connection pool waiters no longer time out while the pool has free capacity. A session discarded on return to the pool (expired, closed, invalidated or destroyed because its properties changed) now frees its slot for the next waiter, and a woken waiter that finds no idle session opens a new one when capacity allows.
- Renewing an expired pooled session (`client_session_keep_alive=true`) no longer blocks other `Open`/`Close` calls on the same pool, and several expired sessions are now renewed in parallel instead of one at a time.
- Pooled session renewed by an async query (`ExecuteReaderAsync`, `ExecuteScalarAsync`, etc.) is no longer treated as expired, so it goes back to the pool on close instead of being discarded.
- Arrow record batches are now disposed when a result chunk is reset, retried or released, and when a data reader is closed, so their native memory is freed right away instead of waiting for finalizers. `ExecuteScalar` and `ExecuteNonQuery` now close their internal result sets.
- OAuth flows no longer clear the cached refresh token when a token response does not include a new one. If it is no longer valid, the failed refresh attempt removes it as before.

## Version 6.5.0 (November 6, 2026)

### New features and improvements

- The session heartbeat interval now honors the `CLIENT_SESSION_KEEP_ALIVE_HEARTBEAT_FREQUENCY` session parameter.
- Improved error messages when key-pair authentication fails to parse a PEM private key.
- Added the public `SnowflakeDbConnection.SessionId` property, which exposes the Snowflake session ID after you open a connection.
- Added the `SECONDARY_ROLES` connection string property to activate secondary roles at login. Accepted values are `ALL`, `NONE`, and `DEFAULT`. The driver sends the value in uppercase in the login request.

### Bug fixes

- When a cached access token is missing but a refresh token is available, the OAuth authorization code flow now exchanges the refresh token for a new access token before launching the browser.
- `CLIENT_APP_VERSION` and `SFEnvironment.DriverVersion` now always report a three-part `Major.Minor.Patch` string so `ACCOUNT_USAGE.SESSIONS` matches `SYSTEM$CLIENT_VERSION_INFO()`.
- GET file decryption now disposes the intermediate decrypt stream when decryption fails, so any spilled temporary file is deleted immediately.

## Version 6.4.0 (October 16, 2026)

### New features and improvements

- Added opt-in logging of SQL query text and bind parameter values at the INFO level. Configure `LOG_QUERY_TEXT`, `LOG_QUERY_PARAMETERS`, and `LOG_MAX_QUERY_LENGTH` through a connection string, a TOML configuration file, or the corresponding `SnowflakeDbLoggerConfig` methods. Parameter logging requires query text logging to be enabled. For configuration details, see [Query logging](https://github.com/snowflakedb/snowflake-connector-net/blob/v6.4.0/doc/Client/Logging.md#query-logging).

  Secret masking is best-effort and might not remove every sensitive value. Treat query logs as confidential data.
- Upgraded the `BouncyCastle.Cryptography` dependency from 2.6.2 to 2.7.0.

### Bug fixes

- Added error logging when Windows Credential Manager can’t cache a token because it exceeds the 2560-byte limit or the write fails. These failures were previously silent and could cause repeated browser authentication after restarting an application. Tokens that exceed the limit still can’t be cached.
- Fixed query context cache updates when processing Arrow results, avoiding unnecessary server-side work on subsequent requests.
- Fixed publication of symbol packages (`.snupkg`) to NuGet alongside the main package.

## Version 6.3.0 (September 30, 2026)

### New features and improvements

- Improved external-browser callback handling by matching Origin headers to the configured Snowflake account origin, accepting same-origin POST token callbacks, and keeping the listener open for tokenless GET requests. (SNOW-4109575)
- Prevented credential and request payload replaying to cross-origin destinations or unencrypted HTTP during IdP authentication and HTTP retry redirects by disabling automatic HTTP redirects across HTTP client handlers, validating redirect locations against the origin (scheme, host, and port) of the initial request, and enforcing port matching in Okta authenticator URL verification.
- When `MINTLS`/`MAXTLS` are set in the connection string but cannot be applied, the driver now fails instead of silently continuing on the TLS protocols chosen by the operating system. This affects .NET Framework 4.6.2 and 4.7.1, which cannot apply the setting to any connection, and stage transfers to S3 on .NET Framework, where the AWS SDK offers no configurable transport. Connections that do not set either parameter are unaffected and keep their previous behaviour.
- `MINTLS`/`MAXTLS` are now applied to stage transfers on S3 and Azure, by supplying those SDKs with a transport the driver configures. This happens only when either parameter is given in the connection string; otherwise the SDKs keep their own transports, exactly as before. Where a requested restriction cannot reach an S3 connection - .NET Framework, where the AWS SDK offers no configurable transport - the transfer is rejected rather than run outside it. Known limitation: GCS stage transfers do not honour `MINTLS`/`MAXTLS`. The storage SDK hands back a delegating handler that exposes no TLS protocol setting, and the upload/download path uses `WebRequest`, which exposes none either, so those transfers negotiate on whatever the operating system allows. The driver logs a warning when the parameters are set and the transfer proceeds.
- Added the `SNOWFLAKE_TLS_CIPHERS` environment variable to restrict TLS cipher suites on .NET 8 and newer on Linux and macOS for Snowflake, authentication, chunk-download, S3, and Azure connections; invalid or unsupported configurations fail closed, while GCS remains on the operating system cipher policy with a warning.

### Bug fixes

- Fixed token cache key collisions for multi-account (shared IdP) and multi-role scenarios by switching to a versioned, SHA256-hashed canonical-JSON key (`SnowflakeTokenCache.v2.<PascalCaseType>.<sha256>`) with flow-specific `keyData` fields, applied uniformly across Windows Credential Manager and file backends. Identifiers are normalised to lowercase; quoted values (including SQL `""` escaped quotes) are returned verbatim. Token type in the key prefix uses PascalCase (`MfaToken`, `OauthAccessToken`) instead of `SCREAMING_SNAKE_CASE`.
- `MAXTLS` is no longer discarded when `MINTLS` is not set.

## Version 6.2.0 (September 17, 2026)

### New features and improvements

- Added `ExecuteDbDataReaderWithMemoryStream` method on `SnowflakeDbCommand` for uploading data from an in-memory `MemoryStream` via PUT without writing to disk. When `AUTO_COMPRESS=TRUE`, compression is performed in-memory by default; set `SF_PUT_DISABLE_IN_MEMORY_COMPRESS=true` to use temporary files instead.
- `FILE_TRANSFER_MEMORY_THRESHOLD` connection parameter now also controls the in-memory buffer limit during PUT encryption. When the encrypted payload exceeds this threshold, the driver spills to a temporary file. Set to `-1` to keep encryption entirely in memory (no disk spill). Defaults to 1 MB when not specified.
- Added the opt-in `WORKLOAD_IDENTITY_HOST` connection property, overriding the AWS STS endpoint used by `WORKLOAD_IDENTITY` authentication. It accepts a bare host or a full URL and applies no partition or domain-suffix mapping; the value is normalized (the scheme defaults to `https`, a default port and trailing slashes are dropped) and applies to every AWS attestation flow. When unset (the default), the regional endpoint is used exactly as before. It is rejected for non-AWS workload identity providers.

### Bug fixes

- Fixed `ExecuteReader(CommandBehavior.SchemaOnly)` to send `describeOnly=true` to the server, returning column metadata without executing the query. Previously the `CommandBehavior` parameter was ignored.

## Version 6.1.0 (September 3, 2026)

### New features and improvements

- Extended log secret-masking to cover additional cloud-storage URL query parameters, and routed the telemetry loggers through the shared masking pipeline.
- Restricted the `WORKLOAD_IDENTITY` authenticator to recognized Snowflake hosts (`*.snowflakecomputing.com`/`.cn`/`.mil`), normalizing the host before a suffix-anchored match. The `SNOWFLAKE_WIF_ALLOWED_HOST_SUFFIXES` environment variable additively extends the recognized-host list.
- Performance improvements in parsing query status for a given result set.
- NuGet package now publishes `.snupkg` symbol packages, enabling source-link debugging for consumers.
- Added configurable timeouts for chunk download stream reads. `SF_CHUNK_DOWNLOAD_IDLE_TIMEOUT` (default 180s) detects stalled connections between reads; `SF_CHUNK_DOWNLOAD_READ_TIMEOUT` (default disabled) sets a per-read deadline. Both are configured in seconds; set to `0` to disable.

### Bug fixes

- Token cache file on Linux/macOS is now written as UTF-8 without a BOM for cross-driver compatibility.
- Fixed `TIMESTAMP_TZ` sub-hour timezone offsets (for example, +05:30) being truncated to whole hours in JSON result format.

## Version 6.0.0 (August 10, 2026)

### Breaking Changes

- Surface-level connection exceptions occurring in `OpenAsync` and `CloseAsync` are now thrown directly, without wrapping inside `AggregateException`.
- A fault that occurs while closing a connection now leaves it in the `Broken` state instead of `Closed`.
- A fault that occurs while opening a connection with `OpenAsync` no longer leaves the connection stuck in the `Connecting` state. Retry patterns on such failures are now possible without recreating the connection object.

### New features and improvements

- Added `CancellationToken` support to chunk download and parsing pipeline. Query result fetching now respects cancellation during both JSON and Arrow chunk parsing.
- Reduced synchronization context capture in the library, minimizing the risk of deadlocks across different code execution paths.
- Replaced NUnit tests with Xunit to modernize and stabilize existing CI/CD setup.
- Improved handling of certificate serial number matching and performance of CRL checking.
- AWS Workload Identity Federation attestation now defaults to a SigV4-presigned `GetCallerIdentity` request and attestation through the STS `GetWebIdentityToken` path (returning a signed JWT) is available as an opt-in by setting the `SNOWFLAKE_ENABLE_AWS_WIF_OUTBOUND_TOKEN=true` environment variable.
- `OpenAsync` method of `SnowflakeDbConnection` now throws the original exception on failure instead of wrapping it in an `AggregateException`.
- `CloseAsync` now throws the original exception on failure instead of wrapping it in an `AggregateException`.
- Upgraded `AWSSDK.S3` dependency. Now getting the object header invokes a HEAD S3 call instead of GET.
- Added `AllowNumberOverflowAsString` connection property. When set to `true`, numeric values that exceed the range of `System.Decimal` (or a narrower integer type) are returned as strings from `GetValue()` instead of throwing `OverflowException`.

### Bug fixes

- Fixed non-Windows builds with added NativeLibrary items in their transitively built projects that were no longer available to copy to the output directory.
- `OpenAsync` method of `SnowflakeDbConnection` now resets its state to `Closed` on failures.
- `CloseAsync` method of `SnowflakeDbConnection` now resets its state to `Closed` on cancellation and `Broken` on failures.
- Fixed session creation token leak when `GetSessionAsync` is cancelled.
- Fixed incorrect DateTime conversion for timestamps preceding Unix epoch (1970-01-01) when fractional seconds are present.
- Fixed an unnecessary second PUT (stage re-resolution) per file during GCS uploads when the server scopes upload credentials with an access token.

## Version 5.7.0 (June 12, 2026)

### New features and improvements

- Improved input handling in `ChangeDatabase` by using parameterized queries.
- Improved input validation in `QueryResultsAwaiter` with stricter UUID format checks.

### Bug fixes

- Fixed `OverflowException` when converting REST response with master token validity more than approximately 9.1 hours.
- Added path traversal protection for file downloads: destination paths are now validated against the target base directory before writing.
- Replaced use of `System.Random` with a cryptographically secure random number generator in the authenticator challenge/proof key generation and file transfer encryption key/IV generation.

## Version 5.6.0 (May 20, 2026)

### New features and improvements

- Added .NET 10 support. Changed `LangVersion` to C# 13.
- Added client-side telemetry instrumentation using `System.Diagnostics.Activity` (OpenTelemetry-compatible). When `CLIENT_TELEMETRY_ENABLED=true` (the default), the driver automatically instruments all command executions and their async variants, and sends telemetry data to Snowflake’s `/telemetry/send` endpoint. Activities are enriched with session context (warehouse, role, database, session ID) and report success or error status with exception details.
- Added the public `StartActivity` extension method on `SnowflakeDbCommand` for creating custom client-defined telemetry activities. Custom activities use a separate activity source (`Client_custom_activity`).
- Added `DbType.AnsiStringFixedLength` to the set of types mapped to Snowflake `TEXT`, matching existing support for `AnsiString`, `String`, and `StringFixedLength`.
- Extended login-request telemetry with libc detection (`LIBC_FAMILY`, `LIBC_VERSION`). On Linux, the driver now reports whether the runtime uses glibc and includes the library version.
- Reduced the default maximum CRL download size from 200 MB to 20 MB, aligning with other Snowflake drivers.

### Bug fixes

- Fixed handling of transient server issues that resulted in sending a truncated JSON response.
- Fixed an issue where connections with sessions that no longer existed on the server were reused from the pool, which previously caused repeated failures until the connection expired on its own. These connections are now detected and removed from the pool.

## Version 5.5.0 (April 13, 2026)

### New features and improvements

- The driver now includes `SPCS_TOKEN` in login requests when running inside a Snowpark Container Services (SPCS) container (detected via the `SNOWFLAKE_RUNNING_INSIDE_SPCS` environment variable).
- Extended login-request telemetry with cloud platform and environment detection (AWS Lambda, EC2, Azure VM/Functions, GCE/Cloud Run, GitHub Actions). Detection runs once at startup in the background within a 200ms timeout. You can disable this feature by setting the `SNOWFLAKE_DISABLE_PLATFORM_DETECTION` environment variable.
- Added the `workloadIdentityImpersonationPath` connection parameter for `authenticator=WORKLOAD_IDENTITY`, which allows workloads to authenticate as a different identity through transitive service account impersonation.
- Added the `HonorSessionTimezone` connection parameter (default: `false`). When set to `true`, `TIMESTAMP_LTZ` values honor the session TIMEZONE parameter (set using ALTER SESSION SET TIMEZONE) instead of the local machine timezone. This will become the default behavior in a future major release.

### Bug fixes

- Fixed an issue where idle sessions were not evicted from the connection pool when closing them fails.
- Fixed an issue where sessions that receive HTTP 401 during query execution were returned to the connection pool.
- Fixed `GetResultsFromQueryIdAsync` not aborting queries on the server when a `CancellationToken` is cancelled. Previously, only client-side polling stopped while queries continued running on Snowflake.
- Fixed Azure GET (download) operations incorrectly reporting an `UPLOADED` result status instead of `DOWNLOADED` when the server returns presigned URLs for an encrypted stage.
- Fixed query context cache not being updated when the server returns `queryContext` in a failed query response.
- Improved CRL issuer validation: issuer names are now compared using DER encoding (avoiding string-form mismatches such as `S=` vs `ST=`), and the CRL’s Authority Key Identifier is verified against the issuing CA’s Subject Key Identifier when both extensions are present.

## Version 5.4.1 (February 17, 2026)

### New features and improvements

- Extended login-request telemetry with Linux distribution details parsed from `/etc/os-release`.

### Bug fixes

- Fixed `IndexOutOfRangeException` in Arrow result chunk processing by adding retry state cleanup, batch integrity validation, and defensive bounds checking in `ExtractCell()`.
- Fixed `IndexOutOfRangeException` when reading `NUMBER`/`DECIMAL` columns with scale greater than 9 in Arrow result format.

## Version 5.4.0 (February 05, 2026)

### New features and improvements

- Added support for Red Hat Enterprise Linux (RHEL) 9.
- Added support for the [DECFLOAT](/sql-reference/data-types-numeric#label-data-type-decfloat) data type (returned as string to preserve full precision).

### Bug fixes

- Fixed `IndexOutOfRangeException` in Arrow result processing when empty batches are returned by the Snowflake backend.

## Version 5.3.0 (January 07, 2026)

### New features and improvements

- Introduced a shared library for extended telemetry to identify and prepare the testing platform for native Rust extensions.

### Bug fixes

- None.
