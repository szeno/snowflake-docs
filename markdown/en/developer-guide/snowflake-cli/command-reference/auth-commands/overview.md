# snow auth oidc commands

Use `snow auth oidc read-token` to retrieve a short-lived OpenID Connect (OIDC) token from a GitHub Actions runner. The command retrieves the token; it doesn’t sign in to Snowflake or save a connection.

- For command syntax, see [snow auth oidc read-token](/developer-guide/snowflake-cli/command-reference/auth-commands/read-token).
- To authenticate to Snowflake with an OIDC token, [configure workload identity federation](/developer-guide/snowflake-cli/connecting/configure-connections#label-snowcli-wif). If you’re not using GitHub Actions, obtain the token from your runtime’s OIDC provider.
