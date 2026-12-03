# Monitor Snowpipe with alerts

Snowpipe loads files in the background, so a problem such as a pipe that stops or a file that fails to load can go unnoticed until someone checks the copy history. A Snowflake [alert](/user-guide/alerts) checks a condition on a schedule, or when new rows arrive in a table, and runs an action when the condition is met. Most Snowpipe alerts check the Snowpipe events in your event table. You can create an alert in the following ways:

- **By using a template.** Snowflake provides [templates](#label-snowpipe-alerts-templates) for common Snowpipe problems, such as pipes that stop. You choose the pipes to monitor and where to send notifications, and Snowflake writes the condition and the notification for you.
- **By writing your own alert.** Your alert’s condition can query any Snowpipe event, such as the event for a file that fails to load. The alert’s action can run any SQL statement, such as a call to a stored procedure that pauses a pipe.

Snowpipe can also send [error notifications](/user-guide/data-load-snowpipe-errors) to your cloud messaging service when a file fails to load. For Snowpipe Streaming, see [Monitor Snowpipe Streaming](/user-guide/snowpipe-streaming/snowpipe-streaming-event-table-telemetry).

## Choose between alerts and error notifications

The following table compares alerts with error notifications:

| Characteristic | Alerts | Error notifications |
| --- | --- | --- |
| What they report | Pipes that stop or stall because of an error, notification channel errors, throttled pipes, and files that arrive for a paused pipe. An alert that you write yourself can also report files that fail to load, or pipes that stop loading files for any reason, such as event notifications that stop arriving. | Files that fail to load. |
| How you’re notified | Email or webhook, through a notification integration. An alert created from a template can also send an email or in-app notification to the user who creates the alert, without an integration. An alert that you write yourself can also send a message to Amazon SNS, Google Cloud Pub/Sub, or Microsoft Azure Event Grid, or run any SQL statement. | A message in Amazon SNS, Google Cloud Pub/Sub, or Microsoft Azure Event Grid, through an error integration. |
| When you’re notified | The next time the alert runs. Alerts created from templates run every 5 or 15 minutes by default. | Shortly after a file fails to load. |
| Pipes covered | Every pipe in an account, database, or schema, or only the pipes whose names start with specified text. Pipes in a database that has its own event table need a separate alert. | Each pipe that you add an error integration to. |
| What you set up | An event level that records the events, the alert, and a notification integration. An alert created from a template doesn’t need an integration to notify the user who creates it. | An error integration and the `ERROR_INTEGRATION` property on each pipe. |
| Costs | Event logging, and the compute that the alert uses each time it runs. For more information, see [Alert costs](#label-snowpipe-alerts-costs). | No event logging or alert compute. |

Expand

Show lessSee more

Use error notifications if you need to know only about files that fail to load and you already consume messages from your cloud messaging service. Use alerts if you also want to know when a pipe stops or Snowflake can’t read a notification channel, if you want email, webhook, or in-app notifications, or if you want one alert to cover many pipes. You can use both for the same pipe.

Neither option reports the following problems without extra work:

- **Files that load partially.** If a pipe’s `ON_ERROR` setting lets Snowpipe load the valid rows of a file that contains errors, Snowpipe doesn’t send an error notification or record a `FAILED` event for the file. To find these files, query the [COPY\_HISTORY](/sql-reference/functions/copy_history) table function for the `Partially loaded` status from a [scheduled alert](/user-guide/alerts#label-alerts-type-scheduled), or turn on [error logging](/user-guide/data-load-error-tables) for the target table and create an [alert on the error table](/user-guide/data-load-error-tables-query#label-data-load-error-tables-alert).
- **Files that never reach Snowpipe.** If your cloud storage service stops sending event notifications, or your application stops calling the Snowpipe REST API, no file fails and Snowpipe records no error. To catch this problem, [write a scheduled alert](#label-snowpipe-alerts-custom-idle) that checks when the pipe last loaded a file.

To find out when a pipe breaks, create an alert from the `SNOWPIPE_PIPE_ERROR` template and an [alert on pipes that haven’t loaded files recently](#label-snowpipe-alerts-custom-idle). If your pipes use event notifications from Google Cloud Storage or Microsoft Azure, also create an alert from the `SNOWPIPE_NOTIFICATION_CHANNEL_ERROR` template. No template reports files that fail to load. To catch them, keep error notifications, or create an [alert on files that fail to load](#label-snowpipe-alerts-custom-errors) before you [remove the error integration](/user-guide/data-load-snowpipe-errors#label-snowpipe-errors-manage) from each pipe.

## Alert costs

Alerts that check Snowpipe events need event logging, which incurs costs for recording the events in the event table. For more information, see [Costs of telemetry data collection](/developer-guide/logging-tracing/logging-tracing-billing).

Every alert also incurs costs for the compute that it uses each time it runs, on a warehouse or on [serverless compute](/user-guide/alerts#label-alerts-serverless-compute). One alert can monitor many pipes, so the compute cost depends mostly on how many alerts you create and how often they run. For example, an alert that runs every 5 minutes runs 288 times a day. To see the credits that serverless alerts use, query the [SERVERLESS\_ALERT\_HISTORY view](/sql-reference/account-usage/serverless_alert_history).

If an alert uses a warehouse, each run resumes the warehouse if it’s suspended, and Snowflake bills at least one minute each time the warehouse resumes. If the warehouse’s `AUTO_SUSPEND` time is longer than the time between runs, the warehouse doesn’t suspend between runs, so you pay for the warehouse the whole time that the alert is active. To avoid this cost, use serverless compute, or make the time between runs longer than the warehouse’s `AUTO_SUSPEND` time. For more information, see [Understanding the costs of alerts](/user-guide/alerts#label-alerts-costs).

## Snowpipe alert templates

The following table lists the Snowpipe alert templates. Under each template ID is the name that Snowsight shows for the template:

| Template | What it reports | Required `LOG_EVENT_LEVEL` | Default schedule |
| --- | --- | --- | --- |
| `SNOWPIPE_PIPE_ERROR`  **Pipe error alert** | Pipes that stop or stall because of an error, such as a dropped stage or a missing permission. For the pipe states, see [Pipe execution states](/user-guide/data-load-snowpipe-ts#label-snowpipe-ts-execution-states). At `WARN`, the template also reports pipes that Snowflake stops (`STOPPED_BY_SNOWFLAKE_ADMIN` or `STOPPED_FEATURE_DISABLED`) and cloned pipes (`STOPPED_CLONED`). | `ERROR` or `WARN` | 5 minutes |
| `SNOWPIPE_NOTIFICATION_CHANNEL_ERROR`  **Notification channel error alert** | Errors reading the Google Cloud Pub/Sub subscription or Microsoft Azure storage queue that sends event notifications to your pipes. These errors usually mean a configuration problem, such as missing permissions. To fix the problem, see [Event notifications don’t reach Snowflake](/user-guide/data-load-snowpipe-ts#label-snowpipe-ts-notifications-not-received). The alert identifies the notification channel, not the pipes that use the channel. Snowflake doesn’t record these errors for Amazon S3. To find out when event notifications stop arriving from any cloud storage service, [write a scheduled alert](#label-snowpipe-alerts-custom-idle). | `ERROR`, set on the account | 5 minutes |
| `SNOWPIPE_PIPE_THROTTLED`  **Pipe throttled alert** | Pipes that Snowflake throttles because the account, the pipe, or the target table exceeds a rate limit. For pipes that use automated loading, throttling delays loading. If you call the Snowpipe REST API, throttled requests fail, so submit those files again. | `WARN` | 15 minutes |
| `SNOWPIPE_FILES_RECEIVED_FOR_PAUSED_PIPE`  **Files received for paused pipe alert** | Files that arrive for a paused pipe. Snowpipe keeps these files in the pipe’s queue for up to 14 days, and loads them after you [resume the pipe](/user-guide/data-load-snowpipe-manage#label-snowpipe-manage-pause-resume). The template doesn’t report pipes that were paused before you set `LOG_EVENT_LEVEL`. To find paused pipes, each run checks every `pipe_lifecycle` event in the event table, so runs take longer and cost more as the event table grows. | `DEBUG` | 15 minutes |

Expand

Show lessSee more

At the `DEBUG` level, Snowpipe records at least one event for every file, so `DEBUG` costs more than `ERROR`, `WARN`, or `INFO`.

At the `WARN` level, an alert created from `SNOWPIPE_PIPE_ERROR` reports every pipe in a cloned database or schema, because each cloned pipe records the `STOPPED_CLONED` state. If you clone databases or schemas often, set `SCOPE_ACTIVE` to `DATABASE` or `SCHEMA`, and name the database or schema that contains your pipes, so that the alert doesn’t cover clones outside it. A `DATABASE` scope still covers schemas that someone clones within that database.

Snowflake might add templates or change their variables. To see the current templates and variables, call the functions shown in the first two steps of [Create an alert from a template](#label-snowpipe-alerts-create).

### Template variables

The templates have the following variables, which you set in the `template_variables` object of the `TEMPLATE_PARAMS` clause:

- `SCOPE_ACTIVE`: The pipes to monitor. Valid values are `ACCOUNT` (the default), `DATABASE`, and `SCHEMA`. For `DATABASE`, also set `SCOPE_DATABASE`. For `SCHEMA`, also set `SCOPE_DATABASE` and `SCOPE_SCHEMA`. The database and schema names that you set aren’t case-sensitive. If you misspell a name, the alert runs but never finds a problem.
- `PIPE_NAME_FILTER`: Optional text that limits the alert to pipes whose names start with the text. The filter isn’t case-sensitive. In the filter, `_` matches any single character, and `%` matches any sequence of characters, so to match text anywhere in a pipe name, start the filter with `%`.
- `NOTIFICATION_MODE`: How the alert sends notifications. Valid values are `EMAIL` (the default), `IN_APP`, and `WEBHOOK`. Specify the value in uppercase.
- `EMAIL_NOTIFICATION_INTEGRATION` or `WEBHOOK_NOTIFICATION_INTEGRATION`: The notification integration that sends the notification, for the `NOTIFICATION_MODE` that you choose. For `EMAIL`, omit the integration to send the email to the user who creates the alert. `IN_APP` doesn’t use an integration, and sends the notification to the user who creates the alert. `WEBHOOK` requires an integration.

`SNOWPIPE_NOTIFICATION_CHANNEL_ERROR` always monitors the whole account, so it doesn’t have the scope and pipe name variables, and Snowflake returns an error if you set them. Instead, it has a `CHANNEL_NAME_FILTER` variable, which limits the alert to notification channels whose names contain the filter text anywhere, not only at the start. This filter also isn’t case-sensitive, and `_` and `%` are wildcards.

### What each run reports

Each run checks the events that Snowpipe recorded since the previous successful run. The templates don’t remove duplicate notifications, so if Snowpipe keeps recording a problem, such as a throttled pipe, the alert sends a notification on every run. Each run of `SNOWPIPE_PIPE_ERROR` reports up to 50 of the most recent events. To see all the events, [query the event table](/user-guide/data-load-snowpipe-monitor-events#label-snowpipe-events-query).

## Before you create an alert

Make sure that you have the following:

- **Snowpipe events.** Set `LOG_EVENT_LEVEL` on the pipes, or on their schema, database, or account, to a level that records the events that the alert checks. For the level that each template needs, see [Snowpipe alert templates](#label-snowpipe-alerts-templates). For example, to record the `ERROR` events that `SNOWPIPE_PIPE_ERROR` checks for every pipe in `mydb`, run `ALTER DATABASE mydb SET LOG_EVENT_LEVEL = ERROR;`. To set the level on a database, you need the `MODIFY LOG EVENT LEVEL` privilege on the account and the `MODIFY` privilege on the database. For more information, see [Enable Snowpipe events](/user-guide/data-load-snowpipe-monitor-events#label-snowpipe-events-enable). If the level doesn’t record the events, the alert runs but never finds a problem.
- **A way to be notified.** An alert created from a template can send an email to your own verified email address, or an in-app notification to you, without a notification integration. To notify other users, or to send a webhook notification, create an [email](/user-guide/notifications/email-notifications) or [webhook](/user-guide/notifications/webhook-notifications) notification integration. To send notifications to a chat tool such as Slack or Microsoft Teams, use a webhook notification integration. An alert that you write yourself needs a notification integration to send any notification. For email through an integration, note the following:

  - Recipients must be users in your account who have [verified their email addresses](/user-guide/notifications/email-notifications#label-email-notification-verify-address). Administrators can start email verification for other users, such as a user for a team mailing list, by calling [SYSTEM$START\_USER\_EMAIL\_VERIFICATION](/sql-reference/functions/system_start_user_email_verification).
  - If the integration sets `ALLOWED_RECIPIENTS`, every recipient must be in that list.
  - Alerts that don’t specify recipients, such as the alerts in [Write your own alert](#label-snowpipe-alerts-custom), send email to the integration’s `DEFAULT_RECIPIENTS`.

  The following example uses the `ACCOUNTADMIN` role, which can create integrations, to create the email notification integration that the examples in this topic use:

  Copy code

  ```
  USE ROLE ACCOUNTADMIN;

  CREATE NOTIFICATION INTEGRATION my_email_int
    TYPE = EMAIL
    ENABLED = TRUE
    ALLOWED_RECIPIENTS = ('jsmith@example.com')
    DEFAULT_RECIPIENTS = ('jsmith@example.com');
  ```
- **Privileges.** Use a role that has the [privileges to create alerts](/user-guide/alerts#label-alerts-privileges-granting) and the `USAGE` privilege on the notification integration, if you use one. The examples in this topic create serverless alerts, which also require the `EXECUTE MANAGED ALERT` privilege on the account. The alert runs with the privileges of the role that owns it, so that role must also be able to query the event table:

  - **The default event table, `SNOWFLAKE.TELEMETRY.EVENTS`.** Templates query the `SNOWFLAKE.TELEMETRY.EVENTS_VIEW` view, which requires the `SNOWFLAKE.EVENTS_VIEWER` application role. The [alert on files that fail to load](#label-snowpipe-alerts-custom-errors) queries `SNOWFLAKE.TELEMETRY.EVENTS`, which requires the `SNOWFLAKE.EVENTS_ADMIN` application role. That role can also delete events from the event table.
  - **An event table that you created.** Grant the role the `SELECT` privilege on the event table, and the `USAGE` privilege on its database and schema.

  The following example creates a role and grants it to a user. The role gets the privileges to create serverless alerts from templates in the `mydb.myschema` schema when the default event table is active, and to use the `my_wh` warehouse for queries such as checking the alert history. For the [alert on files that fail to load](#label-snowpipe-alerts-custom-errors), grant `SNOWFLAKE.EVENTS_ADMIN` instead of `SNOWFLAKE.EVENTS_VIEWER`. If you don’t use a notification integration, omit the `GRANT USAGE ON INTEGRATION` statement. Only the `ACCOUNTADMIN` role can grant the `EXECUTE ALERT` privilege, so the example uses that role:

  Copy code

  ```
  USE ROLE ACCOUNTADMIN;

  CREATE ROLE IF NOT EXISTS my_alert_role;
  GRANT EXECUTE ALERT, EXECUTE MANAGED ALERT ON ACCOUNT TO ROLE my_alert_role;
  GRANT USAGE ON DATABASE mydb TO ROLE my_alert_role;
  GRANT USAGE, CREATE ALERT ON SCHEMA mydb.myschema TO ROLE my_alert_role;
  GRANT APPLICATION ROLE SNOWFLAKE.EVENTS_VIEWER TO ROLE my_alert_role;
  GRANT USAGE ON INTEGRATION my_email_int TO ROLE my_alert_role;
  GRANT USAGE ON WAREHOUSE my_wh TO ROLE my_alert_role;
  GRANT ROLE my_alert_role TO USER jsmith;
  ```

  Before you create an alert, switch to that role and its warehouse, for example with `USE ROLE my_alert_role;` and `USE WAREHOUSE my_wh;`, so that the role owns the alert and can run the queries in this topic. For more information, see [Roles for access to the default event table and EVENTS\_VIEW](/developer-guide/logging-tracing/event-table-setting-up#label-logging-event-table-default-roles).
- **The right database for the alert.** Most templates query the event table that’s active for the database that contains the alert, and report only the events in that table. If some of your databases have their own event tables, an alert with `SCOPE_ACTIVE` set to `ACCOUNT` doesn’t report pipes in those databases, so create an alert in each of those databases. `SNOWPIPE_NOTIFICATION_CHANNEL_ERROR` always queries the account’s event table, because Snowflake records notification channel events there.

## Create an alert from a template

To create an alert from a template in Snowsight, complete the steps in [Before you create an alert](#label-snowpipe-alerts-before-you-begin), and then see [Creating a new alert](/user-guide/alerts-ui#label-alerts-center-create). To notify other users, or to send a webhook notification, select a notification integration.

To create an alert from a template with SQL, complete the following steps:

1. To list the Snowpipe templates that are available in your account, call [SYSTEM$LIST\_ALERT\_TEMPLATES](/sql-reference/functions/system_list_alert_templates):

   Copy code

   ```
   SELECT SYSTEM$LIST_ALERT_TEMPLATES('SNOWPIPE');
   ```

   If the function doesn’t return any templates, contact [Snowflake Support](/user-guide/contacting-support).
2. To see a template’s variables, their defaults, and their allowed values, call [SYSTEM$GET\_ALERT\_TEMPLATE](/sql-reference/functions/system_get_alert_template):

   Copy code

   ```
   SELECT SYSTEM$GET_ALERT_TEMPLATE('SNOWPIPE_PIPE_ERROR');
   ```
3. Create the alert with [CREATE ALERT … FROM TEMPLATE](/sql-reference/sql/create-alert#label-create-alert-from-template-syntax). The following example monitors every pipe in the `mydb` database and sends an email when a pipe stops:

   Copy code

   ```
   CREATE ALERT mydb.myschema.pipe_error_alert
     FROM TEMPLATE SNOWPIPE_PIPE_ERROR
     TEMPLATE_PARAMS = '{
       "template_variables": {
         "SCOPE_ACTIVE": "DATABASE",
         "SCOPE_DATABASE": "MYDB"
       }
     }';
   ```

   Because `TEMPLATE_PARAMS` doesn’t name a notification integration, the alert sends the email to you, the user who creates the alert. If you haven’t [verified your email address](/user-guide/notifications/email-notifications#label-email-notification-verify-address), the `CREATE ALERT` statement fails. To send the notification another way, or to other users, do one of the following:

   - To send yourself an in-app notification instead, add `"NOTIFICATION_MODE": "IN_APP"` to `template_variables`.
   - To send an email to other users, set `EMAIL_NOTIFICATION_INTEGRATION` in `template_variables` to your email notification integration. Then add a `notification_config` object that names the same integration and lists the recipients:

     Copy code

     ```
     CREATE OR REPLACE ALERT mydb.myschema.pipe_error_alert
       FROM TEMPLATE SNOWPIPE_PIPE_ERROR
       TEMPLATE_PARAMS = '{
         "template_variables": {
           "SCOPE_ACTIVE": "DATABASE",
           "SCOPE_DATABASE": "MYDB",
           "EMAIL_NOTIFICATION_INTEGRATION": "my_email_int"
         },
         "notification_config": {
           "notification_integration": "my_email_int",
           "email_config": { "toAddress": ["jsmith@example.com"] }
         }
       }';
     ```

     If you omit `notification_config`, the alert sends email to the integration’s `DEFAULT_RECIPIENTS`.
   - To send a webhook notification, set `NOTIFICATION_MODE` to `WEBHOOK` and `WEBHOOK_NOTIFICATION_INTEGRATION` to your webhook notification integration. If you don’t set the integration, the alert’s action fails each time the alert finds a problem.

   An alert sends notifications in one mode, so to send both an email and a webhook notification, create two alerts.

   The alert runs on the template’s default schedule, which is every 5 minutes for this template. To run it less often and reduce its cost, add a `SCHEDULE` clause after `FROM TEMPLATE`, such as `SCHEDULE = '30 MINUTE'`. The example doesn’t specify a warehouse, so the alert uses [serverless compute](/user-guide/alerts#label-alerts-serverless-compute). To use a warehouse instead, add a `WAREHOUSE` clause after `FROM TEMPLATE`. For more information about how each choice affects cost, see [Alert costs](#label-snowpipe-alerts-costs).
4. Snowflake creates alerts in a suspended state. To start the alert, resume it:

   Copy code

   ```
   ALTER ALERT mydb.myschema.pipe_error_alert RESUME;
   ```

   The first run checks the events from the previous hour.
5. To check that the alert runs, use the role that owns the alert, or the `ACCOUNTADMIN` role, to query the [ALERT\_HISTORY](/sql-reference/functions/alert_history) table function:

   Copy code

   ```
   SELECT scheduled_time, state, sql_error_message
     FROM TABLE(mydb.INFORMATION_SCHEMA.ALERT_HISTORY(
       SCHEDULED_TIME_RANGE_START => DATEADD('hour', -1, CURRENT_TIMESTAMP()),
       ALERT_NAME => 'PIPE_ERROR_ALERT'))
     ORDER BY scheduled_time DESC;
   ```

   In the `STATE` column, look for the following values:

   - `SCHEDULED` or `EXECUTING`: The run hasn’t started yet, or is in progress.
   - `CONDITION_FALSE`: The alert ran and found no problems. You also see this state if `LOG_EVENT_LEVEL` doesn’t record the events that the template checks, or if the scope names a database or schema that doesn’t exist.
   - `TRIGGERED`: The alert found a problem and ran its action. If the email went only to the user who created the alert instead of to your recipients, check that `template_variables` sets `EMAIL_NOTIFICATION_INTEGRATION`.
   - `FAILED`, `CONDITION_FAILED`, or `ACTION_FAILED`: The alert failed. The `SQL_ERROR_MESSAGE` column explains why. For example, the action fails if `NOTIFICATION_MODE` is `WEBHOOK` and `template_variables` doesn’t set `WEBHOOK_NOTIFICATION_INTEGRATION`, if the notification integration was dropped, if the role that owns the alert no longer has the `USAGE` privilege on the integration, or if a recipient isn’t a verified user or isn’t in the integration’s `ALLOWED_RECIPIENTS` list.
   - `CANCELLED`: The run was canceled, for example because the alert was suspended.
6. Optional: If the alert uses an email notification integration, check that the integration delivers email to your recipients before a pipe has a problem. To send a test message, call [SYSTEM$SEND\_SNOWFLAKE\_NOTIFICATION](/sql-reference/stored-procedures/system_send_snowflake_notification):

   Copy code

   ```
   CALL SYSTEM$SEND_SNOWFLAKE_NOTIFICATION(
     SNOWFLAKE.NOTIFICATION.TEXT_PLAIN('This is a test of Snowpipe alerts.'),
     SNOWFLAKE.NOTIFICATION.EMAIL_INTEGRATION_CONFIG(
       'my_email_int',
       'Snowpipe alert test',
       ARRAY_CONSTRUCT('jsmith@example.com')));
   ```

## Change or stop an alert created from a template

To change an alert’s variables or recipients, use [ALTER ALERT … FROM TEMPLATE](/sql-reference/sql/alter-alert) with the same template ID. The statement replaces the alert’s settings, so specify the complete `TEMPLATE_PARAMS` clause, and repeat any `SCHEDULE`, `COMMENT`, or `RUNBOOK` that you set. If you omit a setting, the following happens:

- **Variables, `SCHEDULE`, `COMMENT`, and `RUNBOOK`.** Each setting resets to the template’s default.
- **`notification_config`.** If the alert sends email through an integration, it sends the email to the integration’s `DEFAULT_RECIPIENTS`. If the integration doesn’t set `DEFAULT_RECIPIENTS`, the alert’s action fails.
- **`WAREHOUSE`.** The alert keeps its current warehouse.

For example, the following statement limits the alert to pipes whose names start with `orders`:

Copy code

```
ALTER ALERT mydb.myschema.pipe_error_alert FROM TEMPLATE SNOWPIPE_PIPE_ERROR SET
  TEMPLATE_PARAMS = '{
    "template_variables": {
      "SCOPE_ACTIVE": "DATABASE",
      "SCOPE_DATABASE": "MYDB",
      "PIPE_NAME_FILTER": "orders"
    }
  }';
```

To stop notifications while you fix a pipe, run `ALTER ALERT mydb.myschema.pipe_error_alert SUSPEND;`, and resume the alert when you’re done. To remove the alert, use [DROP ALERT](/sql-reference/sql/drop-alert).

## Write your own alert

Write your own alert when no template covers the problem, such as files that fail to load, or when you want the alert to do more than send a notification. To send a notification from your own alert, call [SYSTEM$SEND\_SNOWFLAKE\_NOTIFICATION](/sql-reference/stored-procedures/system_send_snowflake_notification) with a notification integration. Before you create an alert, complete the steps in [Before you create an alert](#label-snowpipe-alerts-before-you-begin).

### Create an alert on files that fail to load

Before you create an alert on files that fail to load, make sure of the following:

- `LOG_EVENT_LEVEL` is `ERROR` or more verbose for the pipes that you want to monitor, so that Snowpipe records an event for each file that fails to load.
- Change tracking is enabled on the event table that the alert queries. It’s already enabled on `SNOWFLAKE.TELEMETRY.EVENTS`. For an event table that you created, run `ALTER TABLE mydb.myschema.my_events SET CHANGE_TRACKING = TRUE;`.
- The notification integration sets `DEFAULT_RECIPIENTS`, because the example doesn’t specify recipients.
- The alert queries the event table that receives your pipes’ events. Events for pipes in a database that has its own event table don’t go to the account’s event table, so create another alert that queries that database’s event table.

The following example sends an email through the `my_email_int` notification integration shortly after a file fails to load:

Copy code

```
CREATE OR REPLACE ALERT mydb.myschema.failed_file_alert
  IF (EXISTS (
    SELECT *
      FROM SNOWFLAKE.TELEMETRY.EVENTS
      WHERE record_type = 'EVENT'
        AND record:"name" = 'file_lifecycle'
        AND record:"severity_text" = 'ERROR'
  ))
  THEN
    CALL SYSTEM$SEND_SNOWFLAKE_NOTIFICATION(
      SNOWFLAKE.NOTIFICATION.TEXT_PLAIN('A file failed to load into a pipe. Check the event table for details.'),
      '{"my_email_int": {}}'
    );

ALTER ALERT mydb.myschema.failed_file_alert RESUME;
```

Because the alert has no schedule, it’s an [alert on new data](/user-guide/alerts#label-alerts-type-streaming): Snowflake evaluates its condition each time new rows arrive in the event table, and checks only the new rows. Rows can arrive often, so the example uses serverless compute to limit the cost. For more information, see [Alert costs](#label-snowpipe-alerts-costs).

To include details such as the pipe name and the error message in the email, use the results of the condition in the action. For more information, see [Checking the results of the SQL statement for the condition in the alert action](/user-guide/alerts#label-alerts-check-condition).

When you get the email, find the file and its error by running the query in [Find recent errors](/user-guide/data-load-snowpipe-monitor-events#label-snowpipe-events-query-errors). Snowpipe doesn’t try a failed file again, so after you fix the problem, [reload the file](/user-guide/data-load-snowpipe-manage#label-snowpipe-manage-reload-files).

### Create an alert on pipes that haven’t loaded files recently

Error notifications and Snowpipe events report only problems that Snowflake detects. If event notifications stop arriving, for example after someone deletes the event notification on your bucket, Snowflake doesn’t record an error. To catch that problem, create a [scheduled alert](/user-guide/alerts#label-alerts-type-scheduled) that calls [SYSTEM$PIPE\_STATUS](/sql-reference/functions/system_pipe_status) and checks whether `lastIngestedTimestamp` is older than the longest normal gap between your files. This alert doesn’t query the event table, so it works even if `LOG_EVENT_LEVEL` is `OFF`, and its role doesn’t need access to the event table. The role that owns the alert needs the `MONITOR` or `OWNERSHIP` privilege on the pipe, or the `MONITOR EXECUTION` privilege on the account.

The following alert checks every hour and sends an email through the `my_email_int` notification integration if `orders_pipe` hasn’t loaded a file in the last two hours:

Copy code

```
CREATE OR REPLACE ALERT mydb.myschema.orders_pipe_idle_alert
  SCHEDULE = '60 MINUTE'
  IF (EXISTS (
    SELECT 1
      FROM (SELECT PARSE_JSON(SYSTEM$PIPE_STATUS('mydb.myschema.orders_pipe')) AS pipe_status)
      WHERE pipe_status:lastIngestedTimestamp::TIMESTAMP_LTZ < DATEADD('hour', -2, CURRENT_TIMESTAMP())
  ))
  THEN
    CALL SYSTEM$SEND_SNOWFLAKE_NOTIFICATION(
      SNOWFLAKE.NOTIFICATION.TEXT_PLAIN('orders_pipe has not loaded a file in the last 2 hours.'),
      '{"my_email_int": {}}'
    );

ALTER ALERT mydb.myschema.orders_pipe_idle_alert RESUME;
```

To check several pipes with one alert, call `SYSTEM$PIPE_STATUS` once for each pipe in the subquery, and combine the results with `UNION ALL`. If your pipes have different normal gaps between files, create one alert for each group of pipes that have a similar gap.

If the pipe hasn’t loaded any files yet, for example right after you create or recreate it, `SYSTEM$PIPE_STATUS` doesn’t return `lastIngestedTimestamp`, and this alert doesn’t send an email. While the pipe stays idle, the alert sends an email every hour. To stop the emails while you investigate, run `ALTER ALERT mydb.myschema.orders_pipe_idle_alert SUSPEND;`.

## Resume alerts after a failover

If a failover group replicates an alert to another account, including an alert that you write yourself, the replicated alert doesn’t run while the group is read-only in that account. After a failover, resume each alert in the account that becomes the primary. Account-level parameters, such as `LOG_EVENT_LEVEL` set on the account, replicate only if the failover group includes `ACCOUNT PARAMETERS`, and notification integrations replicate only if it includes `INTEGRATIONS` and its `ALLOWED_INTEGRATION_TYPES` includes `NOTIFICATION INTEGRATIONS`. Otherwise, set them up in that account before you resume the alerts. Event tables aren’t replicated, so an alert checks only the events in the event table of the account where it runs. For more information, see [Introduction to replication and failover across multiple accounts](/user-guide/account-replication-intro).
