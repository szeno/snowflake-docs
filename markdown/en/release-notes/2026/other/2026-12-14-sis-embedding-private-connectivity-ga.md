# Dec 14, 2026: Embedding Streamlit in Snowflake apps over private connectivity (*General availability*)

With this release, you can embed Streamlit in Snowflake apps in external pages over private connectivity. If your
account uses [private connectivity](/developer-guide/streamlit/object-management/privatelink) for
Streamlit in Snowflake, send the embed URL mint request to your account’s private URL instead of its public URL.
The headers and body don’t change. The embed URL you get back uses the app’s private hostname, so
your viewers load the app over your private endpoint.

Private connectivity doesn’t change the connections that your app’s own code opens from its container.
To keep that traffic off the public internet, connect through the `SNOWFLAKE_HOST` environment
variable, not through your account URL.

For more information, see
[Private connectivity](/developer-guide/streamlit/features/embedding/overview#label-sis-embed-private-connectivity).
