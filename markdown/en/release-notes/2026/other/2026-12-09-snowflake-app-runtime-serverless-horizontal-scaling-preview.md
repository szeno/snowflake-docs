# Dec 9, 2026: Horizontal scaling for Snowflake App Runtime serverless apps (*Preview*)

With this preview release, Snowflake App Runtime serverless apps can scale out
automatically to handle more traffic, scale back in when demand drops, and
scale to zero when requests stop. Horizontal scaling for serverless apps is now in
[Preview](/release-notes/preview-features).

By default, a serverless app runs at most one instance, so it doesn’t scale out
until you raise `max_instances`. To turn on scaling, set `min_instances` and
`max_instances` in [`app.yml`](/developer-guide/snowflake-app-runtime/app-yml#label-snowflake-apps-manifest-min-instances),
or in [`CREATE APPLICATION SERVICE`](/sql-reference/sql/create-application-service)
or [`ALTER APPLICATION SERVICE`](/sql-reference/sql/alter-application-service):

Copy code

```
compute_resource: SERVERLESS
min_instances: 1
max_instances: 3
```

- **Scale out and in.** Snowflake adds an instance when CPU use is high and
  removes one when CPU use is low, within your `min_instances` and
  `max_instances`. Requests are routed to the running instances in round-robin
  order.
- **Scale to zero.** By default, `min_instances` is `0`, so when demand stops
  the app suspends after the idle period in `auto_suspend_secs`. Set
  `min_instances` to `1` or higher to keep instances running. In that case, the
  app doesn’t suspend and `auto_suspend_secs` doesn’t apply.
- **Credits.** Credits are per instance, so an app that runs more instances
  uses more credits.

For more information, see
[Scale a serverless app](/developer-guide/snowflake-app-runtime/scale-and-suspend#label-snowflake-app-runtime-scale-serverless-instances).
For limits that apply during the preview, see
[Serverless compute and scaling](/developer-guide/snowflake-app-runtime/limitations#label-snowflake-app-runtime-limitations-serverless).
