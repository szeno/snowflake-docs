# Snowflake Connector for Kafka: Configure proxy access

Configure the Snowflake Connector for Kafka to route outbound HTTPS traffic to Snowflake through an HTTP forward
proxy.

- **Recommended setup:** Set the per-connector `snowflake.https.proxy.*` properties in your
  connector configuration. These properties were introduced in version **4.4.0**; use version
  **4.5.0 or later** for consistent OAuth proxy support.
- **What is proxied:** Snowflake login and SQL, OAuth token requests (Snowflake or an external
  identity provider), Snowpipe Streaming ingestion, and file uploads to Amazon S3 and Azure Blob
  Storage.
- **Google Cloud exception:** File uploads to Google Cloud Storage don’t use connector or JVM proxy
  properties and require additional worker environment variables. See
  [Accounts on Google Cloud](#label-kafkahp-proxy-gcp).

![The Snowflake connector runs in a Kafka Connect worker and is configured with snowflake.https.proxy.host and snowflake.https.proxy.port. It sends HTTPS traffic to the HTTP forward proxy, which forwards it to Snowflake for login, SQL, and OAuth token requests, to Snowpipe Streaming for data ingestion, and to cloud storage on Amazon S3 or Azure Blob Storage.](/static/images/kafka-connector/kafka-connector-proxy.svg)

## Configure the proxy (recommended)

Connector proxy properties apply only to the connector instance where you set them. Different
connectors on the same Kafka Connect worker can use different proxies, or connect directly, without
affecting one another.

1. Add the proxy properties to the `config` object of your connector configuration:

   Copy code

   ```
   {
     "snowflake.https.proxy.host": "proxy.example.com",
     "snowflake.https.proxy.port": "3128",
     "snowflake.proxy.bypasshosts": "localhost|127.*|*.internal.example.com",
     "snowflake.https.proxy.username": "<proxy_user>",
     "snowflake.https.proxy.password": "<proxy_password>"
   }
   ```
2. Create or update the connector.

   Connector validation fails before opening a connection if any proxy property is invalid,
   incomplete (for example, `host` without `port`), or uses a removed `jvm.proxy.*` or
   `jvm.nonProxy.hosts` key.

The following table describes the connector proxy properties:

| Property | Required | Format and notes |
| --- | --- | --- |
| `snowflake.https.proxy.host` | Required with `port` | Host name or IP address of the HTTP forward proxy, without a scheme (`http://` or `https://`). Wrap IPv6 addresses in brackets (for example, `[::1]`). |
| `snowflake.https.proxy.port` | Required with `host` | Proxy port (`1` to `65535`). The connector connects to the proxy over plain HTTP and tunnels HTTPS traffic using HTTP `CONNECT`. Proxies that require TLS to the proxy itself aren’t supported. |
| `snowflake.proxy.bypasshosts` | Optional | Hosts reached directly instead of through the proxy. Applies only when `host` and `port` are set. See [Bypass list format](#label-kafkahp-proxy-bypass-list). |
| `snowflake.https.proxy.username` | Optional (set with `password`) | User name for Basic authentication to the proxy. Applies only when `host` and `port` are set. |
| `snowflake.https.proxy.password` | Optional (set with `username`) | Password for Basic authentication to the proxy. Defined as a Kafka Connect `PASSWORD` property and supports Kafka Connect config providers. |

Expand

Show lessSee more

Note

Don’t configure proxy parameters in `snowflake.jdbc.map`. Duplicating JDBC proxy parameters (such
as `useProxy` or `proxyHost`) when `snowflake.https.proxy.*` is set causes connector initialization
to fail. Even when `snowflake.https.proxy.*` is unset, `snowflake.jdbc.map` doesn’t configure the
Snowpipe Streaming SDK.

## Proxy resolution order

The connector checks proxy sources in the following order and uses the first configured option. It
doesn’t fall back to another option if a configured proxy is unreachable. If no proxy source is
configured, all traffic connects directly:

| Priority and source | Traffic routed through the proxy | Guidance |
| --- | --- | --- |
| **1. Connector properties** (`snowflake.https.proxy.host` and `snowflake.https.proxy.port`) | Snowflake login and SQL (JDBC), OAuth token requests, Snowpipe Streaming, and Amazon S3 or Azure Blob Storage uploads. Excludes Google Cloud Storage. Overrides worker JVM properties and `HTTPS_PROXY`. | **Recommended.** Scoped per connector. On Google Cloud, also set `HTTPS_PROXY` and `NO_PROXY` on each worker. |
| **2. Worker JVM properties** (`-Dhttps.proxyHost` and `-Dhttps.proxyPort`, for example in `KAFKA_OPTS`) | Same coverage as connector properties, applied to every connector on the worker when connector properties aren’t set. | Use when every connector on the worker shares one proxy. See [Worker JVM proxy requirements](#label-kafkahp-proxy-jvm-worker). On Google Cloud, also set `HTTPS_PROXY` and `NO_PROXY` on each worker. |
| **3. `HTTPS_PROXY` environment variable only** (no connector or JVM proxy properties) | **Partial coverage only:** Snowpipe Streaming, Azure Blob Storage, and Google Cloud Storage use the proxy. JDBC login and SQL, OAuth token requests, and Amazon S3 connect directly. | Not sufficient on its own. Configure connector properties instead. |

Expand

Show lessSee more

## Worker JVM proxy requirements

If you leave `snowflake.https.proxy.*` unset and use worker-level JVM system properties:

- Set both `-Dhttps.proxyHost` and `-Dhttps.proxyPort`. For Basic authentication, also set
  `-Dhttps.proxyUser` and `-Dhttps.proxyPassword`. Setting only `-Dhttp.proxyHost` doesn’t proxy
  Snowflake traffic because all Snowflake endpoints use HTTPS.
- Don’t set `-Dhttp.useProxy=true` unless you also set `-Dhttp.proxyHost` and `-Dhttp.proxyPort` to
  the same HTTP forward proxy. Setting `-Dhttp.useProxy=true` without `-Dhttp.proxyHost` and
  `-Dhttp.proxyPort` causes the connector to attempt a TLS connection to the proxy itself, which
  fails against a plain HTTP proxy.
- If you set `-Dhttp.nonProxyHosts`, follow the [Bypass list format](#label-kafkahp-proxy-bypass-list).
  Unsupported entries (such as commas or CIDR ranges) cause connector startup to fail.

## Accounts on Google Cloud

Connector and worker JVM proxy properties don’t apply to file uploads to Google Cloud Storage. If
your Snowflake account is on Google Cloud, configure both the connector and every Kafka Connect
worker:

![On a Kafka Connect worker for a Snowflake account on Google Cloud, two settings are needed. The connector properties snowflake.https.proxy.* send Snowflake traffic, including login, SQL, the OAuth token, and Snowpipe Streaming, through the HTTP forward proxy. The environment variables HTTPS_PROXY and NO_PROXY send file uploads to Google Cloud Storage through the same proxy.](/static/images/kafka-connector/kafka-connector-proxy-google-cloud.svg)

1. **Connector configuration:** Set the connector proxy properties as described in
   [Configure the proxy (recommended)](#label-kafkahp-proxy-configure) (or configure worker JVM
   proxy properties).
2. **Every Kafka Connect worker:** Export `HTTPS_PROXY` and `NO_PROXY` before starting the worker:

   Copy code

   ```
   export HTTPS_PROXY=http://proxy.example.com:3128
   export NO_PROXY=localhost,127.0.0.1,.internal.example.com
   ```

   - `HTTPS_PROXY`: Point to the same proxy as the connector properties. For Basic authentication,
     embed credentials in the URL (for example,
     `http://<proxy_user>:<proxy_password>@proxy.example.com:3128`). Note that other processes or
     users on the host might be able to read worker environment variables.
   - `NO_PROXY`: List the same bypass hosts as `snowflake.proxy.bypasshosts`, separated by **commas**
     (not pipes).
3. **Restart every worker.** Restarting only a connector or task doesn’t reload worker environment
   variables.

## Bypass list format

`snowflake.proxy.bypasshosts` (and `-Dhttp.nonProxyHosts` when using a worker JVM proxy) uses the
JDK `http.nonProxyHosts` format:

- Separate entries with a pipe (`|`) and use `*` as a wildcard (for example,
  `localhost|127.*|*.internal.example.com`).
- Each entry matches the whole host name and isn’t case-sensitive.
- Allowed characters: letters, digits, `.`, `-`, `_`, `:`, `*`, `[`, and `]`. Wrap IPv6 addresses
  in brackets (for example, `[::1]`).
- Commas and CIDR ranges (such as `10.0.0.0/8`) aren’t supported and fail validation.
- If you use external OAuth (`snowflake.oauth.token.endpoint`) with an internal identity provider
  that shouldn’t be proxied, add its host name to `snowflake.proxy.bypasshosts`.

## Upgrading from earlier versions

Version 4.4.0 removed the `jvm.proxy.*` and `jvm.nonProxy.hosts` properties and replaced them with
per-connector `snowflake.*` properties. When upgrading from Kafka connector v3 or v4.0–4.3 to
v4.4.0 or later, rename the properties in your connector configuration:

| Removed property (v3 and v4.0–4.3) | Replacement (v4.4.0 and later) |
| --- | --- |
| `jvm.proxy.host` | `snowflake.https.proxy.host` |
| `jvm.proxy.port` | `snowflake.https.proxy.port` |
| `jvm.nonProxy.hosts` | `snowflake.proxy.bypasshosts` |
| `jvm.proxy.username` | `snowflake.https.proxy.username` |
| `jvm.proxy.password` | `snowflake.https.proxy.password` |

Expand

Show lessSee more

Connector validation rejects the removed property names and reports the replacement key to use.
