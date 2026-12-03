# Dec 8, 2026: HTTP rules for external access integrations (*Preview*)

You can now create HTTP rules and add them to external access integrations. An HTTP rule allows outgoing requests by destination,
method, and path: for example, `GET` requests under one path of an API, and no other method or path. A network rule allows every
request to the hosts it names.

HTTP rules apply in Cortex Code cloud sandboxes. Other features that use external access integrations, such as UDFs and stored
procedures, use only an integration’s network rules.

This feature is in preview and is available to all accounts.

For more information, see [HTTP rules](/user-guide/http-rules) and [CREATE HTTP RULE](/sql-reference/sql/create-http-rule).
