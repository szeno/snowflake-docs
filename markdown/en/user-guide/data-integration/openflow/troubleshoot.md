# Troubleshoot Openflow

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

This topic describes the steps to troubleshoot the Openflow components.

## Snowpipe Streaming errors

Openflow connectors write data to Snowflake by using Snowpipe Streaming. If a connector
fails with one of the following errors, the connector has reached a Snowpipe Streaming limit.
For the current limit values, see
[Limitations and considerations for Snowpipe Streaming with high-performance architecture](/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-limitations#label-snowpipe-streaming-high-performance-limitations).

### Error `PER_CHANNEL_UNCOMPRESSED_BYTES_RATE_LIMIT_EXCEEDED` (HTTP 429)

A single Snowpipe Streaming channel received data faster than its throughput limit.
Snowflake rejects the request with an HTTP 429 response, and ingestion falls behind
until the channel’s data rate drops below the limit.

To reduce the load on each channel, spread the data across more channels. For processors
that have a **Channel Group** property, such as
[PublishSnowpipeStreaming 2026.11.12.16](/user-guide/data-integration/openflow/processors/publishsnowpipestreaming), the default
value `SHARED` sends all data for a table through one channel. Set **Channel Group** to a value that
partitions FlowFiles, for example by using Expression Language on a FlowFile attribute, so
that FlowFiles go to different channels.

### Error `FILE_FRAGMENT_UNCOMPRESSED_SIZE_EXCEEDS_LIMIT`

A file fragment sent to Snowpipe Streaming exceeded the maximum uncompressed
fragment size of 512 MB. This typically happens when a single FlowFile is already
larger than that limit. The **File Fragment Size** and **File Fragment Count** properties only control how
smaller FlowFiles are grouped into fragments. They can’t split a FlowFile that is
already too large.

To resolve the error, reduce the size of the FlowFiles that reach the processor,
for example by splitting the source data into smaller batches earlier in the flow.

## Openflow BYOC troubleshooting

### BYOC custom ingress troubleshooting

For help with BYOC custom ingress, see [Custom ingress troubleshooting](/user-guide/data-integration/openflow/setup-openflow-byoc-custom-ingress#label-openflow-byoc-custom-ingress-troubleshooting).

### General BYOC troubleshooting

If any part of a deployment, connector, or runtime is causing problems,
you can use a built-in tool to generate a diagnostic bundle. This bundle
includes the information necessary to keep your Openflow BYOC deployment
secure while allowing the [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support) team to
troubleshoot the issue. To share the diagnostic bundle with [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support), attach it to your support case.

1. From the AWS Console UI for EC2, right-click on the **openflow-agent-{deployment-key}** instance with your Deployment Key.
2. In the context menu, click the **Connect** button.
3. Switch from **EC2 Instance Connect** to **Connect using EC2 Instance Connect Endpoint**. Leave the default **EC2 Instance Connect Endpoint** in place.
4. Click the **Connect** button. A new browser tab or window will appear with a command-line interface.
5. Run `./diagnostics.sh` from this browser-based CLI. Follow a few simple prompts to confirm that you want to create the bundle, and then optionally create a shareable link. The diagnostic utility will upload the file to an S3 bucket created for the Deployment using the Deployment Key. For example, `s3://byoc-tf-state-{deployment-key}/diagnostics/openflow_20250131123456.tar.gz`

With the pre-signed URL, you can safely share temporary access to the
diagnostic bundle with the Snowflake team for up to 1 hour. Your S3 bucket and all of its
contents remain private.
