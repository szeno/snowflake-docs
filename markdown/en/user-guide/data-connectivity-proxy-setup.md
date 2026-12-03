# Set up Data Connectivity Proxy

Complete these steps to create a Data Connectivity Proxy (DCP) object, deploy an agent on your network, and route Openflow connector
traffic to a private data source. The same agent and proxy also serve an AIM Data Exchange Worker on Snowpark Container Services
created with `scai data worker setup --dcp`.

The agent host needs at least 1 vCPU and 512 MB of memory. For the full prerequisite list, see
[Prerequisites](/user-guide/data-connectivity-proxy#label-dcp-prerequisites).

Complete the steps in order. Each step uses objects or values from earlier steps.

## Step 1: Create a network rule for the private destination

Create a network rule that names the host and port the agent should reach. Use a DNS hostname, not a raw IP address. Use
`MODE = DATA_CONNECTIVITY_PROXY_EGRESS` and `TYPE = HOST_PORT`. Ordinary `MODE = EGRESS` rules aren’t applied to DCP.

Copy code

```
CREATE NETWORK RULE my_private_network_rule
  MODE = DATA_CONNECTIVITY_PROXY_EGRESS
  TYPE = HOST_PORT
  VALUE_LIST = ('my-private-db.internal:5432');
```

If the destination has no DNS name, add a host entry that’s visible inside the agent container so the hostname in
`VALUE_LIST` resolves there. Pass `--add-host <hostname>:<ip>` to the `docker run` command in
[Step 6](#label-dcp-setup-deploy-agent). The agent container has its own `/etc/hosts` and doesn’t read the Docker
host’s `/etc/hosts`, so editing the host’s file has no effect. If the name doesn’t resolve, the agent can still
report `AGENT_HEALTH = HEALTHY` and list the name in `REACHABLE_DESTINATIONS`, but connections fail.

If you don’t deploy with `docker run`, use the equivalent setting:

- Docker Compose: `extra_hosts`
- Kubernetes: `hostAliases`

For more information, see [CREATE NETWORK RULE](/sql-reference/sql/create-network-rule).

## Step 2: Create an external access integration

Create an external access integration (EAI) that references the DCP network rule:

Copy code

```
CREATE EXTERNAL ACCESS INTEGRATION my_private_source_eai
  ALLOWED_NETWORK_RULES = (my_private_network_rule)
  ENABLED = TRUE;
```

Traffic to destinations in that rule is eligible for DCP because the rule uses `MODE = DATA_CONNECTIVITY_PROXY_EGRESS`.

You associate this EAI with the DCP object in [Step 3](#label-dcp-setup-create-object), and with the Snowflake workload that uses the
connection (for example, an Openflow runtime) in [Step 8](#label-dcp-setup-connector).

For more information, see [Creating and using an external access integration](/developer-guide/external-network-access/creating-using-external-network-access).

## Step 3: Create a DCP object and associate the EAI

Create a Data Connectivity Proxy object using the ACCOUNTADMIN role (or a role with the `CREATE DATA CONNECTIVITY PROXY` privilege).

You can associate the external access integration from [Step 2](#label-dcp-setup-eai) when you create the DCP object:

Copy code

```
CREATE DATA CONNECTIVITY PROXY my_dcp_client
  EXTERNAL_ACCESS_INTEGRATIONS = (my_private_source_eai)
  ENABLED = TRUE;
```

You can also create the DCP object first:

Copy code

```
CREATE DATA CONNECTIVITY PROXY my_dcp_client;
```

Then associate the EAI with the DCP object and enable it. Skip this `ALTER` if you already set these properties when you created the
object:

Copy code

```
ALTER DATA CONNECTIVITY PROXY my_dcp_client
  SET EXTERNAL_ACCESS_INTEGRATIONS = (my_private_source_eai)
      ENABLED = TRUE;
```

Attaching a network policy is optional. Use this only if you want a DCP-specific network policy that restricts which source IPs can connect
to the DCP control plane:

Copy code

```
CREATE DATA CONNECTIVITY PROXY my_dcp_client
  NETWORK_POLICY = my_network_policy;
```

You can also attach or change the policy later with `ALTER DATA CONNECTIVITY PROXY ... SET NETWORK_POLICY`. For more information, see
[Controlling network traffic with network policies](/user-guide/network-policies).

## Step 4: Generate a bootstrap token

Generate a one-time bootstrap JWT that the agent uses to authenticate with Snowflake and receive its mTLS certificates. The second argument
is the token validity in days:

Copy code

```
SELECT SYSTEM$GENERATE_DATA_CONNECTIVITY_PROXY_BOOTSTRAP_TOKEN('my_dcp_client', 7);
```

Save the output token. You will write it to a credentials file on the agent host.

Important

The token format must be a Snowflake Access JWT. Tokens that begin with `PAT_` aren’t accepted and cause the agent to fail to start.

## Step 5: Write the credentials file

On the agent host, write the token to a file. The agent reads this file at startup and during certificate rotation:

Copy code

```
echo '<token from Step 4>' > /etc/dcp-agent/secrets/dcp-bootstrap-token
chmod 600 /etc/dcp-agent/secrets/dcp-bootstrap-token
```

The agent re-reads this file on every certificate rotation cycle. You can update the token without restarting the agent; see
[Rotate the bootstrap token without downtime](#label-dcp-rotate-bootstrap-token).

### Store the token in a secrets manager

Don’t leave the bootstrap JWT in a world-readable file or in your orchestration manifests. Store it in a secrets manager such as AWS
Secrets Manager, Microsoft Azure Key Vault, Google Cloud Secret Manager, or HashiCorp Vault, then write it to the credentials path the
agent mounts.

The agent only reads a local file (`--sf-bootstrap-credentials`, default `/etc/dcp-agent/secrets/dcp-bootstrap-token`). It doesn’t call a
secrets manager API itself. Fetch the secret at deploy time or from a sidecar, then place it at that path. Restrict file permissions
(`chmod 600`) and limit the IAM or RBAC identity that can read the secret.

The following examples write the secret to `/etc/dcp-agent/secrets/dcp-bootstrap-token`. Adapt the secret name and then start the agent as
in [Step 6](#label-dcp-setup-deploy-agent).

AWS Secrets Manager:

Copy code

```
aws secretsmanager get-secret-value \
  --secret-id dcp/my_dcp_client/bootstrap-token \
  --query SecretString \
  --output text > /etc/dcp-agent/secrets/dcp-bootstrap-token
chmod 600 /etc/dcp-agent/secrets/dcp-bootstrap-token
```

Microsoft Azure Key Vault:

Copy code

```
az keyvault secret show \
  --vault-name <your-key-vault> \
  --name dcp-my-dcp-client-bootstrap-token \
  --query value \
  --output tsv > /etc/dcp-agent/secrets/dcp-bootstrap-token
chmod 600 /etc/dcp-agent/secrets/dcp-bootstrap-token
```

Google Cloud Secret Manager:

Copy code

```
gcloud secrets versions access latest \
  --secret=dcp-my-dcp-client-bootstrap-token > /etc/dcp-agent/secrets/dcp-bootstrap-token
chmod 600 /etc/dcp-agent/secrets/dcp-bootstrap-token
```

When you rotate the bootstrap token, update the secret in the manager, rewrite the credentials file (see
[Rotate the bootstrap token without downtime](#label-dcp-rotate-bootstrap-token)), and leave the agent running. You can also mount the
secret with a CSI driver or an init container as long as the file appears at `--sf-bootstrap-credentials` (or the default mount path)
before the agent starts.

## Step 6: Deploy the agent

Before you start the agent, confirm the following:

- The network rule uses `MODE = DATA_CONNECTIVITY_PROXY_EGRESS` and lists the destination host and port
  ([Step 1](#label-dcp-setup-network-rule)).
- The EAI references that network rule and is enabled ([Step 2](#label-dcp-setup-eai)).
- The DCP object is enabled and associated with the EAI ([Step 3](#label-dcp-setup-create-object)). In
  `DESCRIBE DATA CONNECTIVITY PROXY` output, check the `ENABLED` and `EXTERNAL_ACCESS_INTEGRATIONS` columns.
- The credentials file is in place on the agent host ([Step 5](#label-dcp-setup-credentials-file)).

If the Snowflake workload that will use the connection already exists (for Openflow, the runtime), attach the same EAI to it now, as
described in [Step 8](#label-dcp-setup-connector). If another team sets up the workload later, you can start the agent first. The agent
connects to Snowflake and waits; workload connections can use it only after both EAI associations are complete, as described in
[Step 8](#label-dcp-setup-connector).
For the agent’s log events, see [Agent logs](/user-guide/data-connectivity-proxy-monitor#label-dcp-agent-logs).

Pull and start the agent container, mounting the credentials file:

Copy code

```
docker run -d \
  --name dcp-agent \
  --restart unless-stopped \
  -v /etc/dcp-agent/secrets/dcp-bootstrap-token:/etc/dcp-agent/secrets/dcp-bootstrap-token:ro \
  -e DCP_METRICS_PORT=9092 \
  -p 9092:9092 \
  snowflakedb/dcp-client:latest
```

The control plane URL and account identity come from the bootstrap JWT.

Mounting the token at `/etc/dcp-agent/secrets/dcp-bootstrap-token` is the default path, so you don’t need to pass
`--sf-bootstrap-credentials`. Pass it only if you mount the token somewhere else.

Setting `DCP_METRICS_PORT` and publishing the port is recommended: by default the metrics and `/ready` endpoints bind to
loopback inside the container, unreachable from a monitoring stack on the host. See
[Prometheus metrics (agent-side)](/user-guide/data-connectivity-proxy-monitor#label-dcp-prometheus).

If the agent host pulls the image from Docker Hub, allow outbound HTTPS to `*.docker.io`. You can skip this if you copy the image into a
private registry and pull from there.

The agent starts, authenticates with the control plane using the bootstrap JWT, receives its mTLS certificate pair, and connects to the
relay. It uses a short-lived token for subsequent control plane requests. The bootstrap JWT is used again for certificate rotation or
if the agent bootstraps again after a control plane reconnect.

## Step 7: Verify the agent is connected

In Snowflake, describe the DCP client to confirm it shows a connected status:

Copy code

```
DESCRIBE DATA CONNECTIVITY PROXY my_dcp_client;
```

Check that `AGENT_STATUS` is `DCP_AGENT_LIFECYCLE_CONNECTED` and review `AGENT_HEALTH` and the individual status and failure-reason
columns. `AGENT_HEALTH` can’t tell you whether a workload or EAI association is missing. Instead, investigate any reported
authentication, certificate, or connectivity failures. For column details, see [Monitor Data Connectivity Proxy](/user-guide/data-connectivity-proxy-monitor).

A connected status confirms that the agent has an authenticated control connection to Snowflake. It doesn’t confirm that a Snowflake
workload can route traffic through the agent, or that the agent can reach the destination. The agent’s local `/ready` endpoint reports
only that the agent process finished starting and isn’t shutting down. [Step 8](#label-dcp-setup-connector) validates the path from the
Snowflake workload to the destination.

## Step 8: Configure the workload and validate connectivity

Attach the same EAI to the Snowflake workload that uses the connection. For Openflow, attach the EAI to your Openflow runtime in the
Openflow UI so the connector is allowed to open connections to the destination, then configure the connector to use the source FQDN and
port as usual. You don’t need an explicit tunnel reference on the connector. For the UI steps, see
[Attach the external access integration to the runtime](/user-guide/data-integration/openflow/setup-openflow-spcs-dcp#label-openflow-spcs-dcp-attach-eai). For current DCP availability, see
[Data Connectivity Proxy](/user-guide/data-connectivity-proxy).

Then run the connector’s connectivity check, or start the workload and confirm that it connects to the destination. A successful
workload connection validates more of the path than the agent checks in [Step 7](#label-dcp-setup-verify): from the Snowflake workload
through the DCP object and the agent to the destination. If the workload can’t connect, see
[Connector can’t reach a private source](/user-guide/data-connectivity-proxy-troubleshoot#label-dcp-ts-cannot-reach-source).

## Networking requirements

### Outbound ports

The agent requires only outbound access on port 443. You don’t need to open inbound ports.

Allow the control plane, fallback relay, and telemetry hostnames in the table below. In the default `DCP_CONNECTION_MODE=auto` mode, the agent
also tries relay public IP addresses and uses the fallback hostname only if the direct attempt fails with a retryable connection
error. If your network can’t allow the relay public IPs, set `DCP_CONNECTION_MODE=fallback-only` to skip the direct path.

Important

By default, the agent requires unintercepted end-to-end TLS connectivity to these destinations. An outbound allow rule isn’t
sufficient if a firewall or proxy intercepts or modifies the TLS connection without being configured for DCP inspection.

If your network applies TLS inspection by default, exempt the required destinations from inspection (including relay public IPs in
`auto` mode), or follow [Inspect agent traffic](#label-dcp-setup-tls-inspection) and use `fallback-only`. An intercepted direct
relay connection might not fall back automatically.

In these patterns, `<cloud>` is the cloud provider that hosts your Snowflake account: `aws`, `azure`, or `gcp`. The segment reflects the
hostname format only. It doesn’t mean the agent’s traffic transits that provider’s network.

| Destination | Port | Protocol | Purpose |
| --- | --- | --- | --- |
| `dcp.<org>-<account>.<region>.<cloud>.snowflake.com` | 443 | TLS | DCP control plane |
| `dcp-proxy.<org>-<account>.<region>.<cloud>.snowflake.com` | 443 | TLS | Relay (direct path; the agent dials its public IP address) |
| `dcp-proxy-fallback.<org>-<account>.<region>.<cloud>.snowflake.com` | 443 | TLS | Relay (fallback path), used in `fallback-only` mode or after a retryable direct failure in `auto` mode |
| `<org>-<account>.telemetry.<deployment>.snowflakecomputing.com` | 443 | TLS | Agent telemetry. Snowflake delivers this hostname to the agent at bootstrap. Connection history and some route-check stages stay empty until it’s reachable. |

Expand

Show lessSee more

Required hostnames vary by cloud and region. To get the definitive list for your account, query
[SYSTEM$ALLOWLIST](/sql-reference/functions/system_allowlist):

Copy code

```
SELECT endpoint.value:host::STRING AS host,
       endpoint.value:port::INT    AS port,
       endpoint.value:type::STRING AS type
FROM TABLE(FLATTEN(input => PARSE_JSON(SYSTEM$ALLOWLIST()))) endpoint
WHERE type LIKE 'DCP%' OR type = 'EXTERNAL_TELEMETRY';
```

For more information about TLS inspection, see
[Corporate proxy support](/user-guide/data-connectivity-proxy-security#label-dcp-corporate-proxy).

### Route the agent through a corporate proxy

If the agent host can’t reach the Snowflake hostnames directly, send the agent’s traffic through an HTTP proxy server that
supports `CONNECT`. Set `HTTPS_PROXY` on the agent container. The following command is the command from
[Step 6](#label-dcp-setup-deploy-agent) with the `HTTPS_PROXY` variable added:

Copy code

```
docker run -d \
  --name dcp-agent \
  --restart unless-stopped \
  -v /etc/dcp-agent/secrets/dcp-bootstrap-token:/etc/dcp-agent/secrets/dcp-bootstrap-token:ro \
  -e HTTPS_PROXY=http://proxy.example.com:3128 \
  -e DCP_METRICS_PORT=9092 \
  -p 9092:9092 \
  snowflakedb/dcp-client:latest
```

The agent sends control plane and relay traffic through the proxy. Connections from the agent to your data sources don’t use the
proxy. For the related variables, see [Agent environment variables](/user-guide/data-connectivity-proxy-reference#label-dcp-env).

The proxy must allow `CONNECT` to the control plane and relay destinations on port 443. In `auto` mode, these include relay
public IP addresses and the `dcp-proxy-fallback` hostname. If your policy can’t allow relay public IPs, use `fallback-only`.
Also note:

- If your proxy only allows `CONNECT` to hostnames, set `DCP_CONNECTION_MODE=fallback-only`. In the default `auto` mode, the
  agent first sends `CONNECT` to the relay’s public IP address. A rejected `CONNECT` or TLS verification failure doesn’t cause
  an automatic fallback to `dcp-proxy-fallback`.
- If your proxy URL starts with `https://`, change it to `http://`. The agent can’t use the `dcp-proxy-fallback` hostname through
  an `https://` proxy URL. To keep an `https://` proxy URL, set `DCP_CONNECTION_MODE=direct-only` and allow `CONNECT` to the
  relay’s public IP addresses.
- If a network policy applies to the account or the DCP object, allow the proxy’s egress IP address. Snowflake sees
  connections from the proxy, not the agent host.
- By default, telemetry doesn’t use the proxy. To route it through the proxy, set `AGENT_OTLP_ALLOW_PROXY=true` and configure
  `HTTPS_PROXY` or `ALL_PROXY`. Allow `CONNECT` to the telemetry hostname on port 443 too.
  Telemetry doesn’t use `HTTP_PROXY`; `NO_PROXY` applies to it.

### Inspect agent traffic

A proxy can inspect control plane and telemetry traffic, and the outer TLS connection to the fallback relay, but not the direct
relay path to public IP addresses. For details about what an inspecting proxy can see, see
[TLS inspection](/user-guide/data-connectivity-proxy-security#label-dcp-tls-inspection).

To allow inspection:

1. Create a CA bundle from the agent image’s trust store and your proxy’s CA. On the agent host, use the same image tag you deploy in
   [Step 6](#label-dcp-setup-deploy-agent):

   Copy code

   ```
   cid=$(docker create snowflakedb/dcp-client:latest)
   docker cp -L "$cid:/etc/ssl/certs/ca-certificates.crt" /etc/dcp-agent/ca-bundle.pem
   docker rm "$cid"
   cat proxy-ca.pem >> /etc/dcp-agent/ca-bundle.pem
   ```

   `SSL_CERT_FILE` replaces the container’s trust store. Starting with its bundle preserves the CAs needed for connections you
   exempt from inspection. Make sure the container can read the resulting file, and rebuild the bundle if you update the agent
   image.
2. Start the agent with the bundle mounted, `SSL_CERT_FILE` pointing to it, and `DCP_CONNECTION_MODE=fallback-only` so the agent
   doesn’t use relay public IP addresses. Compared with the command in [Step 6](#label-dcp-setup-deploy-agent), this adds the CA
   bundle mount and the `SSL_CERT_FILE`, `HTTPS_PROXY`, and `DCP_CONNECTION_MODE` variables:

   Copy code

   ```
   docker run -d \
     --name dcp-agent \
     --restart unless-stopped \
     -v /etc/dcp-agent/secrets/dcp-bootstrap-token:/etc/dcp-agent/secrets/dcp-bootstrap-token:ro \
     -v /etc/dcp-agent/ca-bundle.pem:/etc/dcp-agent/ca-bundle.pem:ro \
     -e SSL_CERT_FILE=/etc/dcp-agent/ca-bundle.pem \
     -e HTTPS_PROXY=http://proxy.example.com:3128 \
     -e DCP_CONNECTION_MODE=fallback-only \
     -e DCP_METRICS_PORT=9092 \
     -p 9092:9092 \
     snowflakedb/dcp-client:latest
   ```
3. Confirm the agent is connected, as described in [Step 7](#label-dcp-setup-verify).

### DNS

The agent resolves Snowflake endpoint hostnames using standard public DNS. Don’t override those names to PrivateLink hostnames or
PrivateLink IP addresses. Connecting the DCP agent through a PrivateLink endpoint isn’t supported.

## High availability

Run at least two agent instances in separate failure domains (for example, on different VMs or in different availability zones) to provide
failover coverage.

Each instance is live and handles its own set of connections simultaneously. The control plane maintains a routing table that maps each
workload-to-destination pair to a specific agent. If an agent becomes unavailable, the control plane updates the routing table to redirect
affected connections to a healthy instance.

Important

When an agent fails, the tunnels it was handling break and the workload’s TCP connections are torn down. The application must reconnect.
DCP doesn’t shield the application from the connection reset. Make sure your connector is configured with reconnect logic.

Active-active load-balancing across agents for the same destination is planned for a future release.

### Scaling for throughput

The agent is I/O-bound rather than CPU-bound. Data frames are encrypted with AES-256-GCM; on hardware with AES-NI, encryption isn’t a
throughput bottleneck. The relay uses zero-copy kernel I/O to minimize CPU cost per byte. The practical limit is available network bandwidth
on the agent host.

For more throughput, run additional agent instances (more containers or VMs) and split destinations across them with separate EAIs. DCP
doesn’t load-balance individual connections for the same destination across agents.

## Upgrade agents

To upgrade an agent, pull the new image and recreate the container. Restarting an existing container doesn’t update its image. Using
`docker run` with `snowflakedb/dcp-client:latest` can reuse a locally cached image unless you explicitly pull it first to fetch the current
image tagged as latest, which may be newer.

Replacing the container can interrupt active TCP connections to the data source. The agent supports graceful drain: on receiving
`SIGTERM`, it stops accepting new connections and waits for active connections to finish before exiting. Connections that are still
active when the stop timeout expires are interrupted. Usually services using DCP connections will automatically reconnect once DCP
connectivity is restored following an upgrade.

If you run multiple agents for [high availability](#label-dcp-high-availability), upgrade one instance at a time. If an orchestrator
manages your agents, use its rollout process to pull the new image and replace each instance instead of running the following Docker
commands.

The following procedure uses the container name `dcp-agent` and the image `snowflakedb/dcp-client:latest`. Replace the container name if
needed. To deploy a specific release, use its tag instead of `latest` in the `docker pull`, `docker image inspect`, and replacement
commands. Available release tags are listed on [Docker Hub](https://hub.docker.com/r/snowflakedb/dcp-client/tags). Select a release tag if
you need to specify the exact version before the upgrade.

1. Prepare the complete replacement `docker run` command before stopping the agent. Preserve its credential mounts, environment
   variables, agent flags, network and DNS settings, `--add-host` mappings, published ports, restart policy, and resource limits.

   Confirm that the bootstrap token hasn’t expired and that the replacement container can read it. The
   `dcp_agent_bootstrap_jwt_expires_at_seconds` [metric](/user-guide/data-connectivity-proxy-monitor#label-dcp-prometheus) reports its
   expiry. If you mount a credentials file, preserve that mount. If you pass the token through `DCP_BOOTSTRAP_TOKEN`, preserve or update
   that setting. If you need a new token, follow [Generate a bootstrap token](#label-dcp-setup-bootstrap-token) and
   [Write the credentials file](#label-dcp-setup-credentials-file) before continuing. Don’t substitute the example deployment command for
   your existing configuration if you customized it.
2. Pull the image before stopping the existing container:

   Copy code

   ```
   docker pull snowflakedb/dcp-client:latest
   docker image inspect snowflakedb/dcp-client:latest --format '{{.Id}} {{json .RepoDigests}}'
   ```

   If the pull fails, leave the existing container running and resolve the error before continuing. Record the image ID returned by
   `docker image inspect` so you can compare it with the replacement container’s image. If you use `latest`, use the returned repository
   digest to identify the release on Docker Hub for the version check after the upgrade.
3. Save any logs you need before removing the container. Then stop it, allowing up to 300 seconds for active connections to finish:

   Copy code

   ```
   docker stop --time 300 dcp-agent
   ```

   After the stop command succeeds, remove the stopped container:

   Copy code

   ```
   docker rm dcp-agent
   ```

   If the container was started with `--rm`, Docker removes it automatically when it stops. Skip `docker rm` in that case.
4. Run the replacement command you prepared before stopping the agent, changing only the image reference to the image you pulled.
5. Verify the replacement container’s image and startup logs:

   Copy code

   ```
   docker inspect dcp-agent --format '{{.Image}} {{.State.Status}}'
   docker logs --timestamps --since 5m dcp-agent
   ```

   Confirm that the container is running and its image ID matches the ID recorded after the pull. Repeat this check for every agent
   instance you upgrade.

   In the Snowflake account that owns the DCP object, run the following command, replacing `my_dcp_client` with your DCP object name:

   Copy code

   ```
   DESCRIBE DATA CONNECTIVITY PROXY my_dcp_client;
   ```

   Confirm that `AGENT_VERSION` reports the intended release, `AGENT_HEALTH` is `HEALTHY`, and `AGENT_STATUS` is
   `DCP_AGENT_LIFECYCLE_CONNECTED`. `AGENT_VERSION` is the last version reported by the DCP client; it doesn’t verify the image of every
   container when multiple instances use the same DCP object. For column details, see [Monitor Data Connectivity Proxy](/user-guide/data-connectivity-proxy-monitor).

   Test a new connection from your Snowflake workload to the private source and confirm that connector processing resumes. A running
   container or a healthy status alone doesn’t verify source connectivity.

## Rotate the bootstrap token without downtime

The agent re-reads the credentials file on every certificate rotation cycle. To replace the token without interrupting active connections,
write the new token to the file (from a secrets manager if that’s where you store it):

Copy code

```
# Write the new token to a temporary file
echo '<new-token>' > /etc/dcp-agent/secrets/dcp-bootstrap-token.new
chmod 600 /etc/dcp-agent/secrets/dcp-bootstrap-token.new

# Atomically replace the credentials file
mv /etc/dcp-agent/secrets/dcp-bootstrap-token.new /etc/dcp-agent/secrets/dcp-bootstrap-token
```

The agent picks up the new token on its next rotation cycle. No restart is required, and no connections are interrupted.

Note

Set an alert on the `dcp_agent_bootstrap_jwt_expires_at_seconds` Prometheus metric so you have advance warning before the token expires. If
the token expires before you replace it, the agent continues running on its current certificates but can’t obtain refreshed credentials at
the next rotation. Active connections aren’t immediately dropped, but rotation fails until a valid token is in place.
