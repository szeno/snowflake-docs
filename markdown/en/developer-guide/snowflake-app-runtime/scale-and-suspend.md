# Start, stop, and scale an app

This topic describes how to stop and start an app and how many instances it
runs. Both depend on the app’s
[compute option](/developer-guide/snowflake-app-runtime/serverless#label-snowflake-app-runtime-serverless-compare):

- On managed compute, an app runs until you suspend it.
- On serverless compute (Public Preview), an app starts on the first request
  and suspends after an idle period. If you set `min_instances` to `1` or
  higher, it keeps running.

To have an app suspend when nobody uses it, see
[Move an existing app to serverless compute](/developer-guide/snowflake-app-runtime/serverless#label-snowflake-app-runtime-serverless-switch).

## Stop and start an app

To stop and start an app on managed compute, suspend and resume it. Suspending
releases its compute:

Copy code

```
ALTER APPLICATION SERVICE my_db.my_schema.my_app SUSPEND;
ALTER APPLICATION SERVICE my_db.my_schema.my_app RESUME;
```

After `RESUME`, requests return errors until the app is ready. Wait until the
app is `RUNNING` before you send traffic to it. To check its state, see
[Check service status](/developer-guide/snowflake-app-runtime/observability#label-snowflake-app-runtime-observability-service-status).
If `RESUME` fails because the runtime image is blocked, upgrade to a new
package version first. See
[Snowflake App Runtime limitations](/developer-guide/snowflake-app-runtime/limitations).

Serverless apps don’t support `SUSPEND` and `RESUME`. A serverless app suspends
on its own when idle and resumes on the next request. See
[Set the idle timeout for a serverless app](#label-snowflake-app-runtime-scale-idle-timeout). To take a serverless app
offline, disable it. See
[Disable and enable a serverless app](#label-snowflake-app-runtime-scale-serverless-disable).

You need `OWNERSHIP` or `OPERATE` on the service to suspend, resume, disable,
or enable it. See
[Delegate lifecycle control](/developer-guide/snowflake-app-runtime/access-control#label-snowflake-app-runtime-access-control-delegate-lifecycle).

### Set the idle timeout for a serverless app

[![Snowflake logo in black (no text)](/static/images/logo-snowflake-black.png)](/static/images/logo-snowflake-black.png) [Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

By default, Snowflake suspends a serverless app after 3600 seconds (1 hour)
without requests. An app is idle when it receives no requests. CPU use,
including from a background job, doesn’t count as activity. To use a longer
idle period, set `auto_suspend_secs` in
[`app.yml`](/developer-guide/snowflake-app-runtime/app-yml):

Copy code

```
auto_suspend_secs: 7200
```

For valid values, see
[`auto_suspend_secs`](/developer-guide/snowflake-app-runtime/app-yml#label-snowflake-apps-manifest-auto-suspend-secs).
To keep a serverless app from suspending, set `min_instances` to `1` or
higher. See
[Keep a serverless app running](#label-snowflake-app-runtime-scale-serverless-keep-running).

Serverless apps always start on request, so you can’t set
`auto_resume: false`. A request can’t start an app that you disabled.

### Disable and enable a serverless app

[![Snowflake logo in black (no text)](/static/images/logo-snowflake-black.png)](/static/images/logo-snowflake-black.png) [Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Disabling stops a serverless app until you enable it again. No request can
start a disabled app:

Copy code

```
ALTER APPLICATION SERVICE my_db.my_schema.my_app DISABLE;
ALTER APPLICATION SERVICE my_db.my_schema.my_app ENABLE;
```

While disabled, the app keeps its Application Service object, deployed
package, configuration, privilege grants, and endpoint URL. Enabling recreates
the serverless runtime with the same endpoint.

You can’t upgrade, redeploy, or change the configuration of a disabled app.
Enable it first.

## Scale an app

An app can run more than one instance. You set the range with `min_instances`
and `max_instances` in
[`app.yml`](/developer-guide/snowflake-app-runtime/app-yml). The defaults and
behavior depend on the app’s compute option.

### Scale an app on managed compute

On managed compute, an app starts as one instance. To run more, set
`min_instances` and `max_instances`:

Copy code

```
min_instances: 2
max_instances: 5
```

- `min_instances`: fewest instances Snowflake runs while the app is up. Must
  be at least `1`. Default is `1`.
- `max_instances`: most instances Snowflake runs. Must be at least
  `min_instances` and no more than `10`. Default is `1`.

If `max_instances` is greater than `min_instances`, Snowflake adds instances
when CPU is high and removes them when CPU is low. See
[How CPU-based autoscaling works](/developer-guide/snowpark-container-services/scaling-services#label-spcs-working-with-services-enabling-autoscaling).

You pay for compute nodes, not per instance. Snowflake packs instances onto a
node and adds a node only when the existing ones are full. See
[Cost and credit usage for Snowflake App Runtime](/developer-guide/snowflake-app-runtime/cost).

### Scale a serverless app

[![Snowflake logo in black (no text)](/static/images/logo-snowflake-black.png)](/static/images/logo-snowflake-black.png) [Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

A serverless app scales automatically with demand. It can scale out to more than
one instance when load rises and scale back in when load drops. With
`min_instances` of `0`, it scales to zero when requests stop. Each instance has 2 vCPU and 4 GiB of memory. Snowflake scales out by adding instances and scales
in by removing them. Set `min_instances` and `max_instances` in `app.yml`:

Copy code

```
version: 2
name: MY_APP
compute_resource: SERVERLESS
min_instances: 0
max_instances: 3
```

- `min_instances`: fewest instances Snowflake runs. Default is `0`. Set it to
  `1` or higher to keep that many instances running.
- `max_instances`: most instances Snowflake runs. Must be at least
  `min_instances` and no more than `10`. Default is `1`. Set it higher than `1`
  to let the app scale out.

During Public Preview, the default for `max_instances` is `1`, so a serverless
app doesn’t scale out until you raise it.

Snowflake adds an instance when CPU use is high, up to `max_instances`, and
removes an instance when CPU use is low, down to `min_instances` or to one
instance if `min_instances` is `0`. Scaling isn’t instantaneous. Brief spikes
don’t trigger it.

The last instance is different. If `min_instances` is `0`, Snowflake suspends
the app by removing its last instance, but only after the idle period in
`auto_suspend_secs` passes with no requests. CPU use doesn’t delay suspension.
The next request resumes the app.

Snowflake routes requests to the running instances in round-robin order. Any
instance can restart at any time, and each instance has its own memory and
local disk. Design your app so it doesn’t depend on data held in one instance.
See
[Design for ephemeral compute](/developer-guide/snowflake-app-runtime/serverless#label-snowflake-app-runtime-serverless-state-caching).

### Keep a serverless app running

By default, with `min_instances: 0`, a serverless app suspends after the idle
period in `auto_suspend_secs` and resumes on the next request. To keep the app
from suspending, set `min_instances` to `1` or higher:

Copy code

```
min_instances: 1
max_instances: 3
```

When `min_instances` is `1` or higher, `auto_suspend_secs` doesn’t apply.
Snowflake doesn’t suspend the app. Credits are per
instance, so they grow with the number of running instances. See
[Cost and credit usage for Snowflake App Runtime](/developer-guide/snowflake-app-runtime/cost).

You can also set the values in SQL. For example, to run between 1 and 3
instances of an existing serverless app:

Copy code

```
ALTER APPLICATION SERVICE my_db.my_schema.my_app SET MIN_INSTANCES = 1 MAX_INSTANCES = 3;
```

To set them when you create the service, see
[CREATE APPLICATION SERVICE](/sql-reference/sql/create-application-service). For more about changing an
existing service, see [ALTER APPLICATION SERVICE](/sql-reference/sql/alter-application-service).

## Changes from ALTER don’t survive deploy

You can set instance counts and other properties with
[`ALTER APPLICATION SERVICE`](/sql-reference/sql/alter-application-service)
as well. That change isn’t permanent: the next `snow app deploy` puts the
values back to what’s in `app.yml`, or to the defaults if those keys aren’t
there. There are two
[exceptions](/developer-guide/snowflake-app-runtime/app-yml#label-snowflake-apps-manifest-validation):
`compute_resource` keeps its current value when omitted, and
`execute_as_role` can’t change after the app is created. To keep a value,
put it in `app.yml`.

## Next steps

- See what your apps cost: [Cost and credit usage for Snowflake App Runtime](/developer-guide/snowflake-app-runtime/cost).
