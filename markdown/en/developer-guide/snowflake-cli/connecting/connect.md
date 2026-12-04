# Configuring Snowflake CLI and connecting to Snowflake

This section explains how to configure, test, and manage your Snowflake connections.

## Connect to Snowflake for the first time

1. [Install Snowflake CLI](/developer-guide/snowflake-cli/installation).
2. [Create your first connection](/developer-guide/snowflake-cli/connecting/configure-connections#label-snowcli-oauth-local) with Snowflake OAuth for local applications. This is the recommended method when you run Snowflake CLI on your own computer.
3. [Test the connection](/developer-guide/snowflake-cli/connecting/configure-connections#label-cli-test-connection) with `snow connection test`.

If you run Snowflake CLI in a CI/CD pipeline or as a service, see [Choose an authentication method](/developer-guide/snowflake-cli/connecting/configure-connections#label-snowcli-auth-choose).

## Learn more

- [Configuring Snowflake CLI](/developer-guide/snowflake-cli/connecting/configure-cli)
- [Managing Snowflake connections](/developer-guide/snowflake-cli/connecting/configure-connections)
