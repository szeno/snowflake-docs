# External data quality ingestion

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

External data quality ingestion extends Snowflake’s [data quality monitoring](/user-guide/data-quality-intro) to include quality
results produced by external data quality tools, giving you a single place to see data quality across your data ecosystem. External
results are stored in the same data quality monitoring event table as native [data metric function (DMF)](/user-guide/data-quality-intro)
results and appear alongside them in the unified results view.

This feature extends the [OpenLineage](https://openlineage.io) ingestion API, the same endpoint used for
[external lineage](/user-guide/external-lineage), to also accept data quality metrics and assertions. You can send data quality
results on their own, or include them in the same events you already send for external lineage.

External tools send data quality results to Snowflake as OpenLineage events, where the metrics and assertions are carried as
*facets* on the datasets in the event. Snowflake extracts these facets and writes them to the data quality event table.

External lineage REST endpoint
:   Copy code

    ```
    /api/v2/lineage/external-lineage
    ```

Snowflake base URL for REST endpoints
:   Copy code

    ```
    https://<account_identifier>.snowflakecomputing.com
    ```

    Where `account-identifier` is the [account identifier](/user-guide/admin-account-identifier) of your
    Snowflake account. You can use either the account name format or the account locator format as your account identifier.

    For example, if your account identifier is `myorg-dev_account`, then the base URL of the endpoint is:
    `https://myorg-dev_account.snowflakecomputing.com`

## Workflow

Ingesting external data quality results consists of the following tasks:

1. [Grant the necessary privileges](#label-external-dq-privilege) to the user who authenticates to the endpoint.
2. [Construct OpenLineage events](#label-external-dq-payload) that carry data quality facets, and configure your data quality tool or
   process to send them to the Snowflake REST endpoint.
3. [Choose an authentication method](#label-external-dq-auth) that works for Snowflake REST APIs, and configure your tool to use it.
4. Send events. Snowflake writes the results to the data quality event table, where you can [view them](#label-external-dq-view)
   alongside native results.

## Grant privileges

After a REST request is [authenticated](#label-external-dq-auth), Snowflake checks whether the user associated with the request is
authorized to ingest data. The user must have a role that is granted the `INGEST LINEAGE` privilege on the account. This is the same
privilege used for [external lineage](/user-guide/external-lineage) ingestion.

For example, to let requests sent by the service user `dq_integration_user` ingest external data quality results, run the following
commands as an administrator:

Copy code

```
CREATE ROLE dq_ingest_role;
GRANT INGEST LINEAGE ON ACCOUNT TO ROLE dq_ingest_role;
GRANT ROLE dq_ingest_role TO USER dq_integration_user;
```

Snowflake writes the results to the account’s data quality event table on your behalf; the ingesting user doesn’t need any privileges
on the event table itself.

## Data quality event payload

The request body is an OpenLineage event, sent with `Content-Type: application/json`. The event must meet the following requirements:

- The `eventType` property must be `COMPLETE`. Snowflake rejects other event types.
- The `inputs` property must list the datasets that the quality results apply to. Snowflake reads the data quality facets from each
  input dataset and records them regardless of whether the event also carries lineage.
- `outputs` is optional:
  - With no `outputs` (or an empty array), the event is a *standalone data quality event*: Snowflake records the data quality
    facets and captures no lineage. Each input must have a `dataQualityMetrics` or `dataQualityAssertions` facet and must not have
    a `columnLineage` facet.
  - If you include `outputs`, the event is also processed as an [external lineage](/user-guide/external-lineage) event (lineage edges
    are stored) in addition to recording the data quality facets.
- Each input dataset must include `namespace` and `name`. Use the fully qualified object name (`DATABASE.SCHEMA.TABLE`) as the `name`.

You attach data quality results to an input dataset using two standard
[OpenLineage dataset facets](https://openlineage.io/docs/spec/facets/) in the dataset’s `facets` object: `dataQualityMetrics` and
`dataQualityAssertions`. Populate them with the standard OpenLineage fields. Snowflake stores the values and surfaces them in the
data quality views.

`dataQualityMetrics`
Quality metrics for the dataset, following the OpenLineage `dataQualityMetrics` facet. Snowflake surfaces the following in
`DATA_QUALITY_MONITORING_RESULTS`:

- `rowCount`: the number of rows in the dataset.
- `columnMetrics`: a map of column name to per-column metrics; Snowflake surfaces `nullCount` and `distinctCount`.

`dataQualityAssertions`
Assertion (pass/fail) results, following the OpenLineage `dataQualityAssertions` facet. Each entry in the `assertions` array
requires:

- `assertion`: the assertion kind, such as `not_null` or `unique`.
- `success`: `true` if the check passed, `false` if it failed.

Any other standard assertion fields you include (such as `column`, `name`, `severity`, `expected`, `actual`, `description`,
`content`, `contentType`, and `params`) are captured and exposed in the `external_data_quality_context` column (see
[View external data quality results](#label-external-dq-view)).

### Example payload

The following event reports a row count, a per-column null count, and a failed `not_null` assertion for the `EMAIL` column of the
`MY_DB.MY_SCHEMA.CUSTOMERS` table:

Copy code

```
{
  "eventType": "COMPLETE",
  "eventTime": "2026-07-28T10:30:00.000Z",
  "producer": "https://example.com/my-data-quality-tool",
  "schemaURL": "https://openlineage.io/spec/2-0-2/OpenLineage.json",
  "job": { "namespace": "dq_checks", "name": "customers_quality_run" },
  "run": { "runId": "123e4567-e89b-12d3-a456-426614174000" },
  "inputs": [
    {
      "namespace": "snowflake://myorg-dev_account",
      "name": "MY_DB.MY_SCHEMA.CUSTOMERS",
      "facets": {
        "dataQualityMetrics": {
          "rowCount": 1000000,
          "columnMetrics": {
            "EMAIL": { "nullCount": 42, "distinctCount": 987654 }
          }
        },
        "dataQualityAssertions": {
          "assertions": [
            {
              "assertion": "not_null",
              "success": false,
              "column": "EMAIL",
              "name": "email_not_null",
              "severity": "error",
              "expected": "0",
              "actual": "42",
              "description": "EMAIL must not contain NULL values"
            }
          ]
        }
      }
    }
  ],
  "outputs": []
}
```

## Choose an authentication method

Snowflake provides multiple ways to authenticate requests to a Snowflake REST endpoint. For a complete list of authentication methods,
see [Authenticating Snowflake REST APIs with Snowflake](/developer-guide/snowflake-rest-api/authentication).

After you select an authentication method, generate a security token for a specific user. The token associates the request with a user
so that Snowflake can authenticate the user and verify that the user is [authorized to ingest data](#label-external-dq-privilege).
Configure your data quality tool to send this token in the `Authorization` header of its requests.

## Send a manual request

You can send an event to the endpoint using any tool or language that can make POST requests. A valid request uses the following
method, [base URL](/user-guide/data-quality-external-ingestion#label-external-dq-base-url), and [endpoint](/user-guide/data-quality-external-ingestion#label-external-dq-endpoint):

Copy code

```
POST https://<account_identifier>.snowflakecomputing.com/api/v2/lineage/external-lineage
```

Include the following request headers:

- `Content-Type: application/json`.
- `Authorization: Bearer <token>`, where the token is the security token for the [authenticated user](#label-external-dq-auth).
- `X-Snowflake-Authorization-Token-Type: <type>`, where the type matches your authentication method (for example,
  `KEYPAIR_JWT` for key pair authentication).

The following example uses curl to send a data quality event, where `request_body.json` contains a payload like the
[example payload](#label-external-dq-payload):

Copy code

```
curl -i -X POST \
 -H "Content-Type: application/json" \
 -H "Authorization: Bearer eyJ0eXAiOiJKV1QiLsecuritytoken..." \
 -H "Accept: application/json" \
 -H "X-Snowflake-Authorization-Token-Type: KEYPAIR_JWT" \
 -d "@request_body.json" \
 "https://myorg-dev_account.snowflakecomputing.com/api/v2/lineage/external-lineage"
```

### Responses

A successful request returns HTTP `200`. The response body is empty, and the request ID is returned in the `X-Snowflake-Request-ID`
response header:

Copy code

```
HTTP/1.1 200 OK
X-Snowflake-Request-ID: 01b5e7a8-1234-5678-9abc-def012345678
```

A `200` response means the event was accepted. Snowflake writes the data quality results to the event table asynchronously, so a
successful response doesn’t guarantee that every metric was stored.

If a request fails, the endpoint returns an HTTP error status, such as:

- `400 Bad Request`: the payload is not a valid `COMPLETE` OpenLineage event, a required property is missing, or a referenced
  Snowflake object doesn’t exist.
- `401 Unauthorized`: authentication failed or the token is invalid.
- `403 Forbidden`: the user lacks the `INGEST LINEAGE` privilege.
- `404 Not Found`: the external lineage ingestion endpoint isn’t available.
- `429 Too Many Requests`: the request was rate-limited.

## View external data quality results

External results are stored in the account’s data quality monitoring event table and surface alongside native DMF results through two
views:

- Metrics (such as row counts and column statistics) are in `SNOWFLAKE.LOCAL.DATA_QUALITY_MONITORING_RESULTS`.
- Assertion (pass/fail) results are in `SNOWFLAKE.LOCAL.DATA_QUALITY_MONITORING_EXPECTATION_STATUS`.

In both views, external rows have a non-null `EXTERNAL_DATA_QUALITY_CONTEXT` column and a `METRIC_PRODUCER` that identifies the tool
that produced the result.

To query external metrics:

Copy code

```
SELECT
    measurement_time,
    table_name,
    metric_name,
    value,
    metric_producer,
    external_data_quality_context
FROM SNOWFLAKE.LOCAL.DATA_QUALITY_MONITORING_RESULTS
WHERE external_data_quality_context IS NOT NULL
ORDER BY measurement_time DESC;
```

To query external assertion results:

Copy code

```
SELECT
    measurement_time,
    table_name,
    metric_name,
    expectation_violated,
    metric_producer,
    external_data_quality_context
FROM SNOWFLAKE.LOCAL.DATA_QUALITY_MONITORING_EXPECTATION_STATUS
WHERE external_data_quality_context IS NOT NULL
ORDER BY measurement_time DESC;
```

The relevant columns are:

- `measurement_time`: when the external tool measured the result (from the event’s `eventTime`).
- `table_name`: the dataset the result applies to (the input dataset `name`).
- `metric_name`: the metric name or assertion kind.
- `value`: the reported value. In `DATA_QUALITY_MONITORING_RESULTS`, this is the metric value; in
  `DATA_QUALITY_MONITORING_EXPECTATION_STATUS`, it’s `1` (pass) or `0` (fail) for an assertion.
- `expectation_violated`: `TRUE` when the assertion failed (`DATA_QUALITY_MONITORING_EXPECTATION_STATUS` only).
- `metric_producer`: for results sent through the REST endpoint, the OpenLineage event’s `job.namespace` value when provided.
  For connector results, the connector type, such as `dbt`.
- `external_data_quality_context`: a JSON object with additional context from the event:

  - `dataset_namespace`: the input dataset’s `namespace` (for example, `snowflake://myorg-dev_account`).
  - `run_id`: the OpenLineage run ID (the parent run ID if the event has one, otherwise the run ID).
  - `parent_job`: the parent job, as `namespace.name`, if the event includes one.
  - `column_name`: the column the metric or assertion applies to, for column-level results.
  - `assertion`: for assertion results, an object with the assertion’s `name`, `severity`, `description`, `expected`, `actual`,
    `content`, `content_type`, and `params`.

You can also view external results in Snowsight on the
[data quality monitoring dashboard](/user-guide/data-quality-centralized-dashboard), which shows data quality across your account
alongside native results.

## Related information

- [Introduction to data quality checks](/user-guide/data-quality-intro): Introduction to Snowflake data quality monitoring
- [Monitoring data quality checks in Snowsight](/user-guide/data-quality-ui-monitor): Monitor data quality in Snowsight
- [Using the data quality monitoring dashboard](/user-guide/data-quality-centralized-dashboard): View account-wide data quality on the monitoring dashboard
- [External lineage](/user-guide/external-lineage): Ingest external lineage through the same OpenLineage endpoint
- [Authenticating Snowflake REST APIs with Snowflake](/developer-guide/snowflake-rest-api/authentication): Authenticate to Snowflake REST APIs
