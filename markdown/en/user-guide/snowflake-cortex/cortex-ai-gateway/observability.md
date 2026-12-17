# Observability for Cortex AI Gateway

Cortex AI Gateway records traces and spans for all requests traversing the gateway. Traces give you
full execution transparency into agent behavior: which models were invoked, step timing, token
consumption, and failure reasons.

Query traces with the `AGENT_TRACE_TABLE` table function:

Copy code

```
-- Retrieve request and response records for the SNOWFLAKE gateway
SELECT * FROM TABLE(AGENT_TRACE_TABLE('SNOWFLAKE'));
```

With the MONITOR or OWNERSHIP privilege on the gateway, `AGENT_TRACE_TABLE` returns every user’s spans.
With USAGE only, it returns just your own. See
[Access control](/user-guide/snowflake-cortex/cortex-ai-gateway#label-cortex-ai-gateway-access-control).

To chart this data in Snowsight instead of querying it, see
[Trace analytics for Cortex AI Gateway](/user-guide/snowflake-cortex/cortex-ai-gateway/observability/trace-analytics).

Note

Traces the gateway records, and traces client applications export to it, land directly in customer-owned
event tables inside your Snowflake security boundary, where access is governed by native Snowflake RBAC.
Credit and usage metering is collected separately and surfaced in
[AI\_GATEWAY\_USAGE\_HISTORY view](/sql-reference/account-usage/ai_gateway_usage_history).

By default the gateway records metadata about each request, not its content. Prompt and response
payloads are captured only when payload capture is explicitly enabled. See
[Change the specification](/user-guide/snowflake-cortex/cortex-ai-gateway#label-cortex-ai-gateway-change-specification).

## How traces are structured

The gateway models AI activity using standard OpenTelemetry execution hierarchies:

- **Conversation thread** (`conversation_id`): an optional identifier grouping related multi-turn
  interactions over time.
- **Trace** (`trace_id`): a single end-to-end execution, or agent turn, which can encompass multiple
  model calls.
- **Span** (`span_id`): a single atomic unit of work within a trace, such as one inference call. Each
  span records timing, status, the model requested, token counts, and outcome metadata.

Each span is one row. Group rows by `trace_id` to assemble a trace, and a `conversation_id` groups
related traces into one thread:

```
conversation_id          Optional. Groups related turns in one thread.
    └── trace_id         One agent turn, which may encompass multiple model invocations.
        └── span         operation = 'chat'          An inference call.
```

Every inference span has `gen_ai.operation.name` set to `chat`.

To inspect traces, spans, and conversations without assembling any of this yourself, use the AI Gateway
Observability page in Snowsight.

Note

Both identifiers come from the request itself:

- `conversation_id` is populated from a specific request header, so it’s only present when the client
  sends it.
- `trace_id` comes from the request’s `traceparent` header, following the
  [W3C Trace Context](https://www.w3.org/TR/trace-context/) convention.

## Send client traces to the gateway

The spans the gateway records are what it sees from the outside: one span per request it serves. A client
that uses OpenTelemetry can also export its own traces to the gateway, which adds the client’s view of
the same work, including the steps it took between requests.

Client telemetry is off until you turn it on in the gateway specification:

Copy code

```
ALTER AI GATEWAY SNOWFLAKE FROM SPECIFICATION $$
schema_version: 1
models:
  - name: '*'
logging:
  enabled: true
  enable_client_telemetry: true
$$;
```

`FROM SPECIFICATION` replaces the whole specification, so start from what `DESCRIBE AI GATEWAY` returns.
See [Change the specification](/user-guide/snowflake-cortex/cortex-ai-gateway#label-cortex-ai-gateway-change-specification).

The gateway then accepts OTLP traces over `http/protobuf` or `http/json` at
`<gateway-endpoint>/telemetry/v1/traces`, authenticated with a token, the same as for
inference. See
[Setting up authentication](/user-guide/snowflake-cortex/cortex-ai-gateway/inference#label-cortex-ai-gateway-authentication). Get the endpoint from `DESCRIBE AI GATEWAY SNOWFLAKE`, as described in
[Gateway endpoint](/user-guide/snowflake-cortex/cortex-ai-gateway/inference#label-cortex-ai-gateway-url-format).

Client-exported spans land in `AGENT_TRACE_TABLE` alongside the spans the gateway records, so a single
query covers both.

The attributes a client exports are the client’s own, so they vary by client and aren’t described here.
When the client propagates its trace context on the requests it sends, its spans share a `trace_id` with
the gateway’s, so grouping on it reassembles a turn from both sides. See
[Trace context propagation](#label-cortex-ai-gateway-trace-propagation).

### What the exporter has to be set to

Whatever client you’re configuring, its OTLP trace exporter needs these three values:

| Setting | Value |
| --- | --- |
| Protocol | `http/protobuf` or `http/json`. |
| Endpoint | `<gateway-endpoint>/telemetry/v1/traces`. |
| Authorization header | `Bearer <token>`, the same as for inference. |

Expand

Show lessSee more

A client that reads the standard OpenTelemetry environment variables takes these as
`OTEL_EXPORTER_OTLP_TRACES_PROTOCOL`, `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, and
`OTEL_EXPORTER_OTLP_TRACES_HEADERS`, with `OTEL_TRACES_EXPORTER` set to `otlp`. Clients that keep
telemetry behind a switch of their own need that turned on as well.

### Trace context propagation

For client spans and gateway spans to join into one turn, the client has to send a `traceparent` header
on its requests. Without it both sides are still recorded, they just don’t share a `trace_id`.

For how to turn propagation on when setting up a coding agent, see
[Instrument a coding agent](/user-guide/snowflake-cortex/cortex-ai-gateway/inference#label-cortex-ai-gateway-coding-agents).

### Example: OpenCode

OpenCode exports through an OpenTelemetry plugin, configured in
`~/.config/opencode/opencode.json`:

Copy code

```
{
  "plugin": [
    [
      "@devtheops/opencode-plugin-otel",
      {
        "enabled": true,
        "protocol": "http/protobuf",
        "endpoint": "<gateway-endpoint>/telemetry",
        "otlpHeaders": "Authorization=Bearer {env:SNOWFLAKE_TOKEN}",
        "tracePropagationProviders": ["snowflake-cortex"]
      }
    ]
  ]
}
```

`endpoint` takes the base, and the exporter appends the OTLP path, so requests arrive at
`<gateway-endpoint>/telemetry/v1/traces`. `{env:SNOWFLAKE_TOKEN}` reads the token from an environment
variable, so it isn’t stored in the file.

### Example: Fireworks Nexus CLI

Fireworks Nexus routes coding-agent model calls to Fireworks. The gateway receives only the OpenTelemetry trace spans, so you can query each turn in `AGENT_TRACE_TABLE`. Before you start, enable client telemetry on the gateway as described in [Send client traces to the gateway](#label-cortex-ai-gateway-client-traces). You need the MONITOR privilege on the gateway to query the table.

1. Install the Nexus CLI and sign in with your Fireworks API Key.
2. Configure your harness to send traces to the gateway, with a Snowflake programmatic access token (PAT) as the Bearer token:

   - Claude Code: see [Trace Claude requests](#label-cortex-ai-gateway-claude-traces).
   - OpenCode: see [Example: OpenCode](#example-opencode).
3. After a run, query the spans:

   Copy code

   ```
   SELECT * FROM TABLE(AGENT_TRACE_TABLE('SNOWFLAKE')) LIMIT 20;
   ```

   Claude Code emits a `claude_code.interaction` span for each user turn and a `claude_code.llm_request` span for each model call.

To compare models, summarize Claude Code model calls over the last 7 days:

Copy code

```
SELECT
  RECORD_ATTRIBUTES:"gen_ai.request.model"::STRING AS requested_model,
  COUNT(*)                                         AS turns,
  SUM(RECORD_ATTRIBUTES:"input_tokens"::NUMBER)    AS input_tokens,
  SUM(RECORD_ATTRIBUTES:"output_tokens"::NUMBER)   AS output_tokens,
  ROUND(AVG(RECORD_ATTRIBUTES:"duration_ms"::NUMBER)) AS avg_duration_ms
FROM TABLE(AGENT_TRACE_TABLE('SNOWFLAKE'))
WHERE RESOURCE_ATTRIBUTES:"service.name"::STRING = 'claude-code'
  AND RECORD_ATTRIBUTES:"span.type"::STRING = 'llm_request'
  AND TIMESTAMP >= DATEADD(day, -7, CURRENT_TIMESTAMP())
GROUP BY requested_model
ORDER BY turns DESC;
```

For Nexus Auto (`auto`) turns, this query groups by the requested model. The span doesn’t record the model that served the turn. Get the served model from `nexus claude usage`, which also reports spend.

### Trace Claude requests

You can send Claude traces to the gateway from your application, through the Anthropic SDKs or Claude
Code, and from the Claude API. Set up either one, or both. For an overview of how Claude traces work, see
[OpenTelemetry tracing for the Claude API](https://platform.claude.com/docs/en/manage-claude/opentelemetry).

#### Claude Code and Anthropic SDK

The Anthropic SDKs and Claude Code emit an OpenTelemetry span for each request they send. Configure the
exporter to send spans to the gateway, and route the requests through the gateway. Each client span then
shares a `trace_id` with the gateway span for the same request.

Anthropic SDK PythonAnthropic SDK TypeScriptClaude Code

Register a tracer provider before the first call. The SDK uses whichever provider your application
registers:

Copy code

```
from anthropic import Anthropic
from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

PAT = "<SNOWFLAKE_PAT>"

provider = TracerProvider()
provider.add_span_processor(
  BatchSpanProcessor(
    OTLPSpanExporter(
      endpoint="<gateway-endpoint>/telemetry/v1/traces",
      headers={"Authorization": f"Bearer {PAT}"},
    )
  )
)
trace.set_tracer_provider(provider)

client = Anthropic(base_url="<gateway-endpoint>", auth_token=PAT)

message = client.messages.create(
  model="claude-sonnet-5-5",
  max_tokens=1024,
  messages=[{"role": "user", "content": "How does a snowflake get its unique pattern?"}],
)
```

Register a tracer provider before the first call. The SDK uses whichever provider your application
registers:

Copy code

```
import Anthropic from "@anthropic-ai/sdk";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-proto";
import { BatchSpanProcessor, NodeTracerProvider } from "@opentelemetry/sdk-trace-node";

const PAT = "<SNOWFLAKE_PAT>";

const provider = new NodeTracerProvider({
  spanProcessors: [
    new BatchSpanProcessor(
      new OTLPTraceExporter({
        url: "<gateway-endpoint>/telemetry/v1/traces",
        headers: { Authorization: `Bearer ${PAT}` },
      }),
    ),
  ],
});
provider.register();

const client = new Anthropic({ baseURL: "<gateway-endpoint>", authToken: PAT });

const message = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "How does a snowflake get its unique pattern?" }],
});
```

Claude Code reads its telemetry settings from the `env` block of `~/.claude/settings.json`:

Copy code

```
{
  "env": {
    "ANTHROPIC_BASE_URL": "<gateway-endpoint>",
    "ANTHROPIC_AUTH_TOKEN": "<SNOWFLAKE_PAT>",
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "CLAUDE_CODE_ENHANCED_TELEMETRY_BETA": "1",
    "CLAUDE_CODE_PROPAGATE_TRACEPARENT": "1",
    "OTEL_TRACES_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_TRACES_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_TRACES_ENDPOINT": "<gateway-endpoint>/telemetry/v1/traces",
    "OTEL_EXPORTER_OTLP_TRACES_HEADERS": "Authorization=Bearer <SNOWFLAKE_PAT>"
  }
}
```

Tracing requires both `CLAUDE_CODE_ENABLE_TELEMETRY` and `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA`. By
default, Claude Code sends the `traceparent` header only to the Anthropic API.
`CLAUDE_CODE_PROPAGATE_TRACEPARENT` sends it to the gateway as well, which is required for trace
correlation between client and server spans. For more information, see
[Claude Code monitoring](https://code.claude.com/docs/en/monitoring-usage).

By default, the SDKs record metadata, not prompts or responses. To record prompts and responses, or to
change the content size limit, set a conversation ID, or turn off tracing for a client, see the SDK options in
[Set up OpenTelemetry with the Anthropic SDK](https://platform.claude.com/docs/en/manage-claude/opentelemetry/sdk#4-configure-the-sdk).

#### Claude API

The Claude API exports spans for the requests it serves, including each model run and each server tool
it runs. To enable this, add the gateway as a telemetry destination in the Claude Console. Your
application code doesn’t change.

API export works on the Claude API, Claude Platform on AWS, and Claude Models on Google Cloud
(Anthropic managed). It doesn’t cover Amazon Bedrock, Google Vertex AI, or Microsoft Foundry, though
Anthropic SDK tracing works on all of them.

Add the destination in the Claude Console as an admin. An API key, including an Admin API key, can only
view and test destinations.

1. In the Claude Console, open the
   [Add destination page](https://platform.claude.com/settings/opentelemetry/new?provider=snowflake).
   **Provider** is already set to **Snowflake**.
2. Enter the gateway’s base URL, derived by running `DESCRIBE AI GATEWAY SNOWFLAKE`.
3. Enter an authorization token: a programmatic access token, or another form of identification accepted by
   the gateway for inference. See [Setting up authentication](/user-guide/snowflake-cortex/cortex-ai-gateway/inference#label-cortex-ai-gateway-authentication).
4. Save the destination. The destination’s page opens. Click **Send test** to send a test span.

Note

By default, a programmatic access token works only for a user who is subject to a network policy. If you
use one here, the user’s network policy must allow traffic from the Claude API, which sends spans from
[Anthropic’s IP addresses](https://platform.claude.com/docs/en/api/ip-addresses) (`160.79.104.0/21` or `153.61.216.0/21`). Claude Platform on AWS sends traffic from different addresses. For more information,
see [Network policy requirements](/user-guide/programmatic-access-tokens#label-pat-prerequisites-network).

The other fields are optional. **Span content** defaults to metadata only, and **Workspaces** sets which
Claude Console workspaces send spans.

Claude API spans have `service.name` set to `claude-platform`. If the request came from an Anthropic SDK
client with tracing set up, the API span appears under the SDK span in the same trace. For more
information about destination settings, delivery, and limits, see
[Set up OpenTelemetry with the Claude API](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api).

### Attribute requests with baggage

To tag requests with the agent or conversation that made them, send a W3C `baggage` header on the
inference request. The gateway records each baggage entry on its span:

```
baggage: gen_ai.agent.id=claims-agent,gen_ai.agent.name=Claims%20Agent,gen_ai.agent.version=2026-09-24,team=claims
```

- `gen_ai.agent.id`, `gen_ai.agent.name`, `gen_ai.agent.version`, `gen_ai.agent.description`, and
  `gen_ai.conversation.id` are recorded under the same names in `record_attributes`. Keys are
  case-sensitive.
- Any other key is recorded as `http.request.header.baggage.<key>`, for example
  `http.request.header.baggage.team`.
- Values are percent-decoded. The `baggage` header itself isn’t recorded.
- A value the gateway already sets takes precedence. For example, an
  `x-snowflake-ai-gateway-conversation-id` header wins over a `gen_ai.conversation.id` baggage key.
- If the header isn’t valid W3C baggage, no baggage entries are recorded for that request.

Baggage values are stored in the event table as sent, and should be treated with similar care as taken with any
PII or personal data.

## What the gateway records

Traces are stored in a Snowflake [event table](/developer-guide/logging-tracing/event-table-setting-up),
so they use the standard event table schema: identifiers and timing are top-level columns, while
semantic detail lives in the `scope`, `record`, `record_attributes`, and `resource_attributes` objects,
which you extract with the colon operator and cast. For the full schema, see
[Event table columns](/developer-guide/logging-tracing/event-table-columns). Because every gateway row is a span,
`record_type` is always `SPAN`. For the fields a span carries, see
[the `SPAN` record type](/developer-guide/logging-tracing/event-table-columns#label-event-table-record-column-span).

### Span identity and outcome

| Column or attribute | Description |
| --- | --- |
| `start_timestamp`, `timestamp` | When the span started and ended. Subtract them for duration. |
| `trace:"trace_id"` | Which execution the span belongs to. Group on this to reassemble a turn. |
| `trace:"span_id"` | The span’s own identifier. |
| `record:"parent_span_id"` | The parent span. `NULL` marks the root span of a trace. |
| `record:"name"` | The operation and model, such as `chat claude-sonnet-5`. |
| `record:"kind"` | The span kind. The gateway’s own spans are `SPAN_KIND_SERVER`. |
| `scope:"name"` | What emitted the span. The gateway’s own spans are `aigateway/tracing`. See [Send client traces to the gateway](#label-cortex-ai-gateway-client-traces). |
| `record:"status":"code"` | The outcome: `STATUS_CODE_OK`, `STATUS_CODE_ERROR`, or `STATUS_CODE_UNSET`. |
| `record:"status":"message"` | Either `client_error` or `server_error`. Set only when the span failed. |

Expand

Show lessSee more

### Gateway and user

These live in `resource_attributes`, because they describe the process that emitted the span rather than
the individual request.

| Attribute | Description |
| --- | --- |
| `resource_attributes:"snow.ai_gateway.id"` | The identifier of the gateway that served the request. |
| `resource_attributes:"snow.ai_gateway.name"` | The name of the gateway that served the request. |
| `resource_attributes:"snow.user.name"` | The user who sent the request. |
| `resource_attributes:"snow.ai_gateway.payload_capture"` | Whether prompt and response content was captured for the request: `CAPTURED`; `NOT_REQUESTED` when the specification doesn’t turn on capture; `SUPPRESSED_BY_POLICY` when the user is excluded through [`exclude_tags`](/user-guide/snowflake-cortex/cortex-ai-gateway#label-cortex-ai-gateway-exclude-from-capture); or `SUPPRESSED_ON_ERROR` when the exclusion check couldn’t run, so capture was turned off. |

Expand

Show lessSee more

### Request and response

| Attribute | Description |
| --- | --- |
| `record_attributes:"gen_ai.operation.name"` | The operation. Inference calls are `chat`. |
| `record_attributes:"gen_ai.provider.name"` | The provider that served the request, `anthropic` or `openai`. |
| `record_attributes:"gen_ai.request.model"` | The model requested. `unknown` when the model couldn’t be resolved. |
| `record_attributes:"gen_ai.response.model"` | The model that served the response. Set on responses only. |
| `record_attributes:"gen_ai.conversation.id"` | The conversation thread the turn belongs to, taken from the `x-snowflake-ai-gateway-conversation-id` header, or `x-claude-code-session-id` when that isn’t present. If neither header is sent, the `gen_ai.conversation.id` [baggage](#label-cortex-ai-gateway-baggage) key is used. |
| `record_attributes:"gen_ai.agent.id"`, `record_attributes:"gen_ai.agent.name"`, `record_attributes:"gen_ai.agent.version"`, `record_attributes:"gen_ai.agent.description"` | The agent that sent the request, taken from the matching [baggage](#label-cortex-ai-gateway-baggage) keys. Set only when the caller sends them. |
| `record_attributes:"gen_ai.usage.input_tokens"`, `record_attributes:"gen_ai.usage.output_tokens"` | Total input tokens, including cached input tokens, and total output tokens for the span. |
| `record_attributes:"gen_ai.usage.cache_creation.input_tokens"`, `record_attributes:"gen_ai.usage.cache_read.input_tokens"` | Prompt cache write and read tokens. These counts are subsets of `gen_ai.usage.input_tokens`, not additional tokens. Populated intermittently. |
| `record_attributes:"gen_ai.request.max_tokens"` | The `max_tokens` value sent with the request. |
| `record_attributes:"gen_ai.request.temperature"`, `record_attributes:"gen_ai.request.seed"` | Sampling parameters, set only when the caller sends them. `seed` applies to OpenAI Chat Completions only. |
| `record_attributes:"gen_ai.output.type"` | The output type, `text`. Unset for reasoning-only responses. |
| `record_attributes:"gen_ai.client.operation.duration"` | Client-observed duration of the inference call. |
| `record_attributes:"openai.api.type"` | The OpenAI API surface used, `chat_completions`. |
| `record_attributes:"gen_ai.input.messages"`, `record_attributes:"gen_ai.output.messages"`, `record_attributes:"gen_ai.system_instructions"` | Prompt, response, and system prompt content. Populated only when request and response capture is enabled. |

Expand

Show lessSee more

Don’t add the cache counts to `gen_ai.usage.input_tokens`, because doing so counts those tokens twice.
Calculate non-cached input as `input tokens - cache read input tokens - cache write input tokens`.

For credits consumed, see [AI\_GATEWAY\_USAGE\_HISTORY view](/sql-reference/account-usage/ai_gateway_usage_history).

### HTTP

| Attribute | Description |
| --- | --- |
| `record_attributes:"http.request_id"` | The request identifier. Set on every span. |
| `record_attributes:"http.status_code"` | The HTTP status code of the response. A value of 400 or greater marks a failed span. |
| `record_attributes:"http.request.header.*"` | Selected request headers, including `:method`, `user-agent`, `content-length`, `anthropic-beta`, and `x-claude-code-session-id`. Snowflake-internal headers are excluded. Baggage keys other than the agent and conversation keys are recorded as `http.request.header.baggage.<key>`. |

Expand

Show lessSee more

## Query traces

Two queries cover most of what you need: one that lists turns, and one that opens a turn up into its
spans.

Neither filters on scope, so both cover client-exported spans as well as the gateway’s own. Add
`scope:"name"::string = 'aigateway/tracing'` to either to see only what the gateway recorded.

### List turns

Each span is one row, so this rolls the rows of a trace into a single row per turn:

Copy code

```
WITH ev AS (
  SELECT trace:"trace_id"::string                                       AS trace_id,
         trace:"span_id"::string                                        AS span_id,
         record_attributes:"gen_ai.request.model"::string               AS model,
         record_attributes:"gen_ai.input.messages"::string              AS llm_input,
         record_attributes:"gen_ai.conversation.id"::string             AS conversation_id,
         resource_attributes:"snow.user.name"::string                   AS user_name,
         TRY_TO_NUMBER(record_attributes:"http.status_code"::string)     AS http_status,
         start_timestamp,
         timestamp
  FROM TABLE(AGENT_TRACE_TABLE('SNOWFLAKE'))
  WHERE timestamp >= '<start>' AND timestamp < '<end>'
)
SELECT trace_id,
       MIN(start_timestamp)                                          AS started_at,
       DATEDIFF('millisecond', MIN(start_timestamp), MAX(timestamp)) AS duration_ms,
       COUNT(*)                                                      AS span_count,
       MAX(user_name)                                                AS user_name,
       MIN_BY(model, IFF(model IS NULL, NULL, timestamp))            AS model,
       COUNT(DISTINCT model)                                         AS model_count,
       MAX(conversation_id)                                          AS conversation_id,
       MIN_BY(llm_input, IFF(llm_input IS NULL, NULL, timestamp))    AS first_input,
       IFF(COUNT_IF(http_status >= 400) = 0, 'SUCCESS', 'FAILURE')   AS status
FROM ev
GROUP BY trace_id
ORDER BY started_at DESC
LIMIT 10000;
```

### Inspect one turn

Take a `trace_id` from the previous query. One row per span means no rollup is needed:

Copy code

```
SELECT trace:"span_id"::string                                              AS span_id,
       record:"name"::string                                                AS span_name,
       record_attributes:"gen_ai.operation.name"::string                    AS operation,
       start_timestamp                                                      AS span_start,
       DATEDIFF('millisecond', start_timestamp, timestamp)                  AS duration_ms,
       DATEDIFF('millisecond', MIN(start_timestamp) OVER (), start_timestamp) AS offset_ms,
       record:"status":"code"::string                                       AS status,
       TRY_TO_NUMBER(record_attributes:"http.status_code"::string)          AS http_status,
       record_attributes:"gen_ai.request.model"::string                     AS model,
       TRY_TO_NUMBER(record_attributes:"gen_ai.usage.input_tokens"::string)  AS input_tokens,
       TRY_TO_NUMBER(record_attributes:"gen_ai.usage.output_tokens"::string) AS output_tokens
FROM TABLE(AGENT_TRACE_TABLE('SNOWFLAKE'))
WHERE timestamp >= '<start>' AND timestamp < '<end>'
  AND trace:"trace_id"::string = '<trace_id>'
ORDER BY span_start
LIMIT 2000;
```

To read the prompts and responses, add the content attributes. They’re large, so select them only when
you need them:

Copy code

```
record_attributes:"gen_ai.input.messages"        AS input_messages,
record_attributes:"gen_ai.output.messages"       AS output_messages,
record_attributes:"gen_ai.system_instructions"   AS system_instructions
```

Note

Capturing message content is opt in, so these attributes are populated only when the gateway
specification has both `logging.enabled` and `logging.capture_payload.request_response` set to `true`.
Payload capture records nothing on its own while logging is off. To turn them on, see
[Change the specification](/user-guide/snowflake-cortex/cortex-ai-gateway#label-cortex-ai-gateway-change-specification).
They are also not captured for users excluded through `logging.capture_payload.exclude_tags`; see
[Exclude users from payload capture](/user-guide/snowflake-cortex/cortex-ai-gateway#label-cortex-ai-gateway-exclude-from-capture).

Once it’s on, the captured prompts and responses are retained in the event table in your own account.
Treat that data as sensitive: it contains everything your users sent through the gateway.

## Cost considerations

Traces are stored in an event table, so gateway observability is billed the way other telemetry data is:
Snowflake charges for the serverless compute used to ingest the traces, and for the storage they occupy
in the event table. Refer to the
[Snowflake Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf)
for the applicable rates. For more detail on how telemetry ingestion is billed and how to keep it down,
see [Costs of telemetry data collection](/developer-guide/logging-tracing/logging-tracing-billing).

Turning on payload capture records the full prompts and responses, so it increases the volume stored per
request.

## Usage notes

- **Individual records are capped at 1 MB.** Records larger than that are truncated. Truncation behavior preserves the beginning and the end of the record, and truncates the middle sections.
