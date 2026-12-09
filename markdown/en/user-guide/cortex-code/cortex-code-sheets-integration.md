# Snowflake CoCo for Google Sheets

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

## Overview

Snowflake CoCo for Google Sheets™ adds CoCo as a chat pane in Google Sheets, connected to your live Snowflake data, so
you don’t export data or learn a separate tool. Queries run under your own role, so access control, masking, and row
access policies still apply to the data that reaches your spreadsheet.

The add-on is part of Snowflake CoCo. For an overview of the other CoCo experiences, see
[CoCo](/user-guide/cortex-code/cortex-code).

## Requirements

- Google Sheets in a web browser on a computer. The add-on doesn’t run in the Google Sheets apps for Android or iOS.
- A Snowflake account with Snowflake Cortex and [CoCo](/user-guide/cortex-code/cortex-code) enabled.
  [Cross-region inference](/user-guide/snowflake-cortex/cross-region-inference) is required only when the model you
  select isn’t available in your region.

## Key capabilities

- **Query with natural language or SQL:** Describe the data you want, and CoCo finds the tables, views, and
  [semantic views](/user-guide/views-semantic/overview) your role can access, runs the query, and loads the results
  into your sheet. You can also give CoCo SQL to run, or pick columns with
  [`/catalog`](#label-cortex-code-sheets-catalog).
- **Build pivots, charts, and formulas:** CoCo creates native Google Sheets pivot tables, charts, and formulas. A
  [live pivot](#label-cortex-code-sheets-live-pivot) pivots Snowflake data without loading its rows into the
  spreadsheet.
- **Format and organize your sheets:** Format cells, add conditional formatting or data validation, sort, find and
  replace, fill a series, create named ranges, insert or delete rows and columns, and manage sheets.
- **Refresh data:** Re-run the queries behind your data on demand. See
  [Intelligent refresh](#label-cortex-code-sheets-refresh).
- **Use skills, MCP connectors, and files:** Run commands and skills from the
  [`/` menu](#label-cortex-code-sheets-slash-menu), use the tools of
  [connected MCP servers](#label-cortex-code-sheets-mcp), and [attach files](#label-cortex-code-sheets-attachments).
- **Review changes and trace sources:** By default, accept or reject each change before it’s applied, and trace values
  back to their source. See [Review changes and track sources](#label-cortex-code-sheets-review).

Some features of Snowflake CoCo for Microsoft Excel aren’t available in Google Sheets. See
[Limitations](#label-cortex-code-sheets-limitations).

## How it works

Snowflake CoCo for Google Sheets is a Google Workspace add-on that opens a CoCo pane in a sidebar next to your sheet.
CoCo runs each request against your Snowflake account with your privileges and writes the results into the sheet. Data
is read from Snowflake at query time, so results reflect live data rather than a static export.

## Install the add-on

Snowflake CoCo for Google Sheets is available on the
[Google Workspace Marketplace](https://workspace.google.com/marketplace/app/snowflake_coco_for_google_sheets/469296519287).
You install it once for your Google Account, and it’s then available in every spreadsheet that you open. Google updates
the add-on for you when Snowflake publishes a new release.

A Google Workspace administrator can instead install the add-on for everyone in your organization, so users don’t
install it themselves. See [Install the add-on for your organization](#label-cortex-code-sheets-admin-install). If your
organization restricts which Marketplace apps users can install, ask your Google Workspace administrator to allow or
install the add-on.

Installing the add-on only makes it available in Google Sheets. Before you can sign in from the pane, an account
administrator creates a security integration for your Snowflake account and gives you the OAuth client ID. See
[Create a security integration for OAuth](#label-cortex-code-sheets-oauth).

To install the add-on, follow these steps:

1. Go to the
   [Snowflake CoCo for Google Sheets](https://workspace.google.com/marketplace/app/snowflake_coco_for_google_sheets/469296519287)
   listing on the Google Workspace Marketplace, and select **Install**. You can also open the listing from Google
   Sheets: select **Extensions** > **Add-ons** > **Get add-ons**, and then search for `Snowflake CoCo`.
2. Review the permissions that the add-on requests, and allow them.
3. Open a spreadsheet in Google Sheets, and select **Extensions** > **Snowflake CoCo for Google Sheets** >
   **Open Coco**. The **Snowflake CoCo** pane opens on the right side of the spreadsheet.

![The Google Sheets Extensions menu with the CoCo add-on submenu open, showing the Open Coco and Help items.](/static/images/screens/cortex-code-sheets-open-coco-menu.png)

## Install the add-on for your organization

A Google Workspace administrator can install Snowflake CoCo for Google Sheets for everyone in the organization, or for
specific organizational units and groups, from the Google Admin console. The users you install it for get the add-on in
every spreadsheet, and they don’t need to install it themselves. To install apps for your organization, you must be
signed in as a Google Workspace super administrator. See
[Install Marketplace apps for your organization](https://support.google.com/a/answer/172482).

To install the add-on for your organization, follow these steps:

1. In the Google Admin console, go to **Menu** > **Apps** > **Google Workspace Marketplace apps** > **Apps list**.
2. Select **Install app**. Search the Google Workspace Marketplace for `Snowflake CoCo for Google Sheets`, and select
   it.
3. Select **Admin install**, then select **Continue**. Review the data access requirements, developer terms, and
   developer policies.
4. Choose who gets the add-on:

   - To install it for everyone, select **Everyone at your organization**.
   - To install it for specific users, select **Certain groups or organizational units**, then select **Next**. Select
     the organizational units and groups, then select **Select**.
5. Select **Finish**.

Note the following about this method:

- Google notes that changes can take up to 24 hours to apply, though they typically apply sooner. After the add-on
  appears, users open the pane as described in [Get started](#label-cortex-code-sheets-start).
- Installing the add-on doesn’t connect it to your Snowflake account. An account administrator still creates an OAuth
  security integration and shares the client ID with users. See
  [Create a security integration for OAuth](#label-cortex-code-sheets-oauth).
- To change who has the add-on, or to uninstall it, see
  [Install Marketplace apps for your organization](https://support.google.com/a/answer/172482).

## Get started

1. **Install the add-on.** See [Install the add-on](#label-cortex-code-sheets-install). Skip this step if your Google
   Workspace administrator installed it for your organization.
2. **Open the pane.** Select **Extensions** > **Snowflake CoCo for Google Sheets** > **Open Coco**.
3. **Sign in.** Enter your Snowflake [account identifier](/user-guide/admin-account-identifier) and the OAuth client ID
   that your account administrator provides, then select **Sign in with Snowflake**. See
   [Sign in from the pane](#label-cortex-code-sheets-sign-in).
4. **Choose a role (optional).** Your session uses the role you entered at sign-in, or your default role. To change it,
   select **More** (…) > **Settings** > **Role**. Changing the role signs you in again.
5. **Start asking.** Describe what you want, and CoCo writes the result into your sheet. Refine, pivot, chart, or
   format the results in the same chat.

### Example prompts

For accurate results, include the database, schema, and objects you want to work with:

| Task | Example prompt |
| --- | --- |
| Load data | “Show last quarter’s revenue by region.” |
| Explore without SQL | “Find tables related to customer churn and pull in the churn rate by month.” |
| Pivot | “Pivot these results by product line and quarter.” |
| Chart | “Add a bar chart of total sales by month.” |
| Formula | “Add a column that calculates margin as profit divided by revenue.” |
| Format | “Highlight the rows where margin is below 10%.” |
| Consistent metrics | “Using the revenue semantic view, show revenue by segment for last quarter.” |

Expand

Show lessSee more

### Sign in from the pane

1. Enter your account identifier in **Account identifier** and the client ID in **OAuth client ID**. Optionally, enter
   a role in **Role**; otherwise, your session uses your default role.
2. Select **Sign in with Snowflake**, and sign in with your own Snowflake credentials in the browser tab that opens.
3. Select **Copy code**. The code works once and expires in about a minute.
4. In the pane, paste the code in **Paste your sign-in code** or select **Paste**, then select **Finish sign-in**.

### Work in the pane

- **Starter prompts:** An empty chat offers **Browse available data**, **Summarize this sheet**, **Pivot my data**,
  **Refresh sheet data**, and **Visualize my data**, along with your **Recent chats**.
- **Model:** Choose the model in the message box. New chats use Claude Opus 5.5 if your account offers it, and **Auto**
  otherwise. **Other models** lists earlier versions. The ring in the message box shows how much of the model’s context
  the chat uses.
- **Permission mode:** Choose the mode in the message box. **Manual**, the default, previews each change for you to
  accept or reject. **Bypass** applies changes without asking.
- **Mentions:** To point CoCo at a sheet or range, enter `@` or select **Add context** (+) > **Mention a sheet or
  range**. CoCo also sees your current selection with each message.
- **Questions:** When CoCo needs a decision, it shows a question with options and **Something else** for your own
  answer, and waits for you. Select **Minimize** to look at the sheet first, or **Cancel** to skip the question.
- **Steps and queries:** Each answer shows CoCo’s steps above the reply; select a step to see it. Each query that CoCo
  runs has its own **Stop**. To stop the whole request, select **Stop** in the message box.
- **Chats:** Select **New chat** to start over, or **All chats** to search and reopen earlier chats and mark them read
  or unread. To include chats from other CoCo surfaces, such as CoCo in Snowsight, select **More** (…) >
  **Settings** and turn on **Show chats from all apps**.
- **Appearance:** The pane is light only, because Google Sheets doesn’t support dark mode.
- **Documentation and sign out:** Select **More** (…) > **Documentation** to open this page, or **More** (…) >
  **Sign out**.

### Explain cells with CoCo

To ask what cells hold and where they came from, select them and enter `/explain`. CoCo traces the selection back to its
source: the Snowflake query behind data CoCo loaded, the formulas that feed it, and CoCo’s
[citation log](#label-cortex-code-sheets-review). With one cell selected, CoCo explains the whole sheet. `/explain`
doesn’t change the spreadsheet.

### Commands and skills in the `/` menu

Enter `/` in the pane to open the menu. Built-in commands come first. Each runs as soon as you select it, except
`/explain`, which you send like a message, optionally with a question:

- `/catalog`: Pick columns from the Snowflake catalog. See [Browse the catalog](#label-cortex-code-sheets-catalog).
- `/explain`: Explain the selection and where it came from. See
  [Explain cells with CoCo](#label-cortex-code-sheets-explain).
- `/feedback`: Send feedback to Snowflake. See [Feedback](#label-cortex-code-sheets-feedback).
- `/pivot`: Create or reopen a live pivot. See [Live pivots](#label-cortex-code-sheets-live-pivot).
- `/refresh`: Re-run the queries behind the data on the sheet. See
  [Intelligent refresh](#label-cortex-code-sheets-refresh).

Your own skills come next, then the skills available in your account, each group in alphabetical order. You can also
run a skill from **Add context** (+) > **Run a skill**. The pane reads your workspace skills when it opens, so
reopen the pane to see a skill you just added.

### Suggestions and queued messages

After an answer, CoCo can suggest up to three follow-up requests. Select **See more** to show them all, and select one
to send it.

You can send messages while CoCo works. CoCo queues up to five messages and runs them in order after the current
request. You can edit, remove, or drag a queued message. To give CoCo a message during the current request, select
**Send now**: CoCo reads the message between steps, or runs it next if the request ends first.

## Review changes and track sources

In **Manual** [permission mode](#label-cortex-code-sheets-pane), the default, CoCo shows a before-and-after of each
change for you to accept or reject. Nothing changes until you select **Accept**. In **Bypass** mode, CoCo applies
changes without a preview.

![A CoCo preview in the Google Sheets pane that stages a margin formula and a percent format for column E, with Reject and Accept buttons.](/static/images/screens/cortex-code-sheets-preview.png)

A change to cell values takes one undo. Structural changes, such as formatting, frozen rows, and conditional
formatting, can take several undo steps. So can large query results, which CoCo writes in batches.

CoCo logs where each value it writes came from, in a hidden sheet named `_CORTEX_CITATIONS`. Data from a Snowflake
query cites that query, a formula cites the formula, and a value that CoCo works out itself cites the model. On an
accepted change, select a citation to select the cells it wrote. To ask where cells came from, use
[`/explain`](#label-cortex-code-sheets-explain).

## Browse the catalog

Use `/catalog` to pick data from the Snowflake catalog without writing SQL. Enter `/catalog`, and the **Pull data**
dialog opens over the pane. To close it, select **Cancel** or press Esc.

![The Pull data dialog opened from /catalog in the Google Sheets pane, with Database, Schema, and Table / View lists and Pull data and Cancel buttons.](/static/images/screens/cortex-code-sheets-catalog.png)

To pull data with `/catalog`, follow these steps:

1. Select a database, a schema, and a table, view, or semantic view. The list shows only objects your role can access.
2. Choose the fields to pull:

   - For a table or view, select columns under **Columns**. Use the search box or the select-all toggle.
   - For a semantic view, select **Add** under **Dimensions**, **Metrics**, or **Facts**, then search for and select
     fields. **Select all** selects every field that the search shows. Fields you already added are tagged **added**.
3. Optionally, choose **Unique values** to return only distinct rows, or **All rows** to return every row.
4. Optionally, add filters:

   - Text and `BOOLEAN` fields: select **Only these** or **Exclude these**, then pick values. To match a value that
     the list doesn’t show, search for it and select the option to match rows that contain your text.
   - `DATE`, `TIMESTAMP`, and `TIME` fields: enter a **From** and a **To** value.
   - Numeric fields and semantic view metrics: enter a **Min** and a **Max** value. For a metric, the range applies to
     its total.
   - `VARIANT`, `OBJECT`, `ARRAY`, `BINARY`, `GEOGRAPHY`, `GEOMETRY`, and `VECTOR` fields can’t be filtered.
5. Select **Pull data**. CoCo runs the query in the chat and shows the results as a preview.

CoCo writes pulled data below the existing data on the active sheet, in a named range whose name starts with
`CocoTable_`, and saves the query so you can [refresh](#label-cortex-code-sheets-refresh) it. If the result has more
rows than fit, CoCo asks before it writes: “The query has N rows, which is more than can fit. Click Accept to import the
first M, or Reject to import nothing.”

The dialog remembers the database and schema you used last while you’re signed in, but not the fields.

## Live pivots

A live pivot is a pivot of a Snowflake table, view, or semantic view that Snowflake computes and CoCo draws as cells in
your sheet. The source rows stay in Snowflake. Each time you change the layout, expand a group, or refresh, CoCo queries
Snowflake again and redraws the pivot, so every total and subtotal comes from Snowflake. Each query uses warehouse
compute.

A live pivot isn’t a Google Sheets pivot table: it’s a block of ordinary cells that CoCo manages. CoCo can also build a
native pivot table from data in the spreadsheet.

The spreadsheet stores only each live pivot’s layout, not its SQL or any credentials. CoCo rebuilds the query from the
layout each time, and the query runs with the Snowflake access of whoever refreshes the pivot.

### Create a live pivot

1. Enter `/pivot`, then select a database, a schema, and a table, view, or semantic view. The pivot panel opens in the
   pane.
2. Add fields to the **Rows**, **Columns**, **Values**, and **Filters** zones. No query runs until you pull.
3. Select the cell where you want the pivot to go, then select **Pull**. In **Manual** mode, confirm the range with
   **Accept**, or select **Cancel** to go back to the layout. In **Bypass** mode, CoCo draws the pivot without asking.

After the pivot is placed, each layout change re-queries Snowflake and redraws it. To cancel a running query or a large
draw, select **Stop**. If you stop the first pull, nothing is placed and the layout is kept. If you stop a change, the
pivot keeps the last layout that finished drawing. If you stop while CoCo writes to the sheet, the pivot can be
partly drawn; select **Refresh from Snowflake** to draw all of it.

You can also ask CoCo in chat to create or change a live pivot. In **Manual** mode, you accept a preview first.

Selecting a pivot cell doesn’t reopen the panel in Google Sheets. To reopen it, select a cell in the pivot and enter
`/pivot`.

### The pivot panel

The pivot panel has the following parts:

- **Header:** **Back to chat** returns to the chat. **Refresh from Snowflake** re-runs the pivot’s query.
- **Focus card:** Shows the position of the row or column heading that you selected before you entered `/pivot`, with
  plus and minus signs to expand or collapse each level.
- **Field list:** Lists a semantic view’s **Dimensions** and **Metrics**, or a table’s or view’s **Fields**. Select a
  field to add or remove it, or drag it to a zone. In the search box, press Enter to add the first match.
- **Zones:** **Filters**, **Columns**, **Rows**, and **Values**. A semantic view’s metrics go only in **Values**, and
  its dimensions never do. A table or view column can go in any zone.

Select a field in a zone to open its menu, where you can move, remove, sort, or filter the field, or change a value’s
aggregation.

To filter a field, select **Filter**, then select **Only these** or **Exclude these** and pick the members. The list
shows every member. Members with no data under the pivot’s other filters are marked **(no data)** and listed last, and
you can still pick them. For a date, time, or number field, select **Range** to filter by a range instead. CoCo keeps
these member lists until you refresh the pivot.

A field in **Values** shows its aggregation, such as “Sum of AMOUNT”. A number column can use **Sum**, **Count**,
**Average**, **Min**, **Max**, or **Distinct count**, and other columns can use **Count**, **Distinct count**, **Min**,
or **Max**. A semantic view’s metric has its aggregation built in. To show a column twice with different aggregations,
ask CoCo in chat.

To give a row field and the fields above it their own columns, open the field’s menu in **Rows** and select **Show in
separate column**. The pivot needs two or more row fields. To repeat each label on every row it covers, select **Repeat
item labels**.

### Expand and collapse rows and columns

A new live pivot opens collapsed at the outermost row field and the first column field. A field you add later arrives
collapsed under the groups you opened. A collapsed group still shows its subtotal, and CoCo doesn’t fetch its rows until
you expand it.

To expand or collapse a level, select the plus or minus sign on the focus card. Google Sheets has no right-click command
or keyboard shortcut for this. To open or close every level, select **Expand all** or **Collapse all** in the header of
the **Rows** or **Columns** zone. These appear when the zone holds two or more fields. **Collapse all** returns to the
outermost field. A reopened group shows what was open under it before.

### Placement and limits

A live pivot never goes on top of a table or another live pivot. If the area holds other data, the confirmation says
how many cells will be replaced. When a layout change makes a pivot grow over other data, select **Undo the change** or
**Overwrite**. A change that would run into a table or another live pivot is refused, and the earlier layout is put
back.

To remove a live pivot, clear or delete its cells.

Live pivots also have the following limits:

- **Warehouse:** A live pivot runs on your current warehouse. To choose one, select **More** (…) > **Settings** >
  **Warehouse**.
- **Cell limit:** CoCo refuses a pull or change that would take the spreadsheet past the Google Sheets cell limit.

## Intelligent refresh

CoCo can re-run the Snowflake queries behind the data it loaded and the
[live pivots](#label-cortex-code-sheets-live-pivot) it drew, without asking the model again. Snowflake CoCo for Google
Sheets refreshes only when you start a refresh, not when the spreadsheet opens.

### Refresh data from the pane

CoCo writes query results as plain cells, creates a named range over them whose name starts with `CocoTable_`, and saves
the query with the spreadsheet. Because CoCo finds the data by its named range, moving the data, inserting rows above
it, or renaming the sheet doesn’t break refresh. If the data becomes a Google Sheets table, the table keeps the saved
query.

To start a refresh, select **Refresh data** in the pane header, select **Refresh sheet data** on an empty chat, or enter
`/refresh`.

![The CoCo pane header in Google Sheets, with the Refresh data button highlighted between the All chats and More buttons.](/static/images/screens/cortex-code-sheets-refresh-data.png)

A refresh covers the data CoCo loaded and the live pivots on the active sheet. To refresh only some of them, first
select cells that overlap them; each one the selection touches is refreshed in full. Selecting a single cell doesn’t
narrow the refresh.

CoCo re-runs each saved query under your current role and warehouse, then shows the new results as a preview. When a
refresh covers more than one result, you choose which results to apply. Live pivots are redrawn without a preview. CoCo
skips any saved query that isn’t read-only, and you can’t start a refresh while another preview is waiting.

Refresh has the following limits:

- If the new results have more or fewer rows or columns, CoCo inserts or deletes cells below or beside the data, and
  any table or named range there moves with them. If the shift would split a table or named range, CoCo skips that
  data and names what’s in the way. Move it, then refresh again.
- A refresh counts toward the Google Sheets cell limit. If the data doesn’t fit, CoCo doesn’t write it. See
  [Limitations](#label-cortex-code-sheets-limitations).
- If a refresh stops partway, the data can hold a mix of old and new rows. CoCo reports how many rows it wrote. Run the
  refresh again to finish it.

## Use MCP connectors

CoCo can use the tools of the external MCP servers you’ve connected to Snowflake. Your active role needs the `USAGE`
privilege on a server, and you need to have signed in to it. You can’t connect a server from the pane; see
[MCP Connectors](/user-guide/cortex-code/cortex-code-snowsight/mcp-connectors).

To choose which servers CoCo uses, select **More** (…) > **Capabilities** > **MCP Connectors**, and turn each
server’s switch on or off. Servers are on by default, including ones you connect later. A server whose sign-in expired
shows “Sign-in expired. Reconnect it in Snowsight.” instead of a switch. To pick up changes, such as a server you just
connected, select **Refresh**.

![The Capabilities page in the Google Sheets pane showing MCP Connectors, with a Refresh button and an on switch for each connected server.](/static/images/screens/cortex-code-capabilities-mcp-connectors.png)

## Attach files

To attach files for CoCo to read, select **Add context** (+) > **Upload files** in the message box, or paste or drag
files into it.

![The CoCo message box in Google Sheets with an attached top_customers.sql file above the prompt, and the Add context button and model picker below it.](/static/images/screens/cortex-code-sheets-attachments.png)

You can attach the following files:

- **Images:** Up to 20 per message, each up to 5 MB.
- **Documents:** CSV, JSON, text (`.txt`), SQL (`.sql`), YAML (`.yaml` or `.yml`), PDF, PowerPoint (`.pptx`),
  Microsoft Excel (`.xlsx`), Tableau (`.twb`, `.twbx`, `.tds`, or `.tdsx`), and Power BI (`.pbix` or `.pbit`) files,
  each up to 10 MB. Other types, such as Word (`.docx`) and Markdown (`.md`), aren’t supported.

Documents require Snowflake OAuth sign-in and a selected workspace; CoCo uploads them to your personal workspace.
Without a workspace, you can attach only images. A message with a document must also include text. A reopened chat
shows your text but not the documents.

## Authentication and access control

You sign in to Snowflake from the pane using OAuth. CoCo authenticates with your own Snowflake identity and operates
under Snowflake [role-based access control (RBAC)](/user-guide/security-access-control-overview). It doesn’t store or
modify your credentials, and it performs only the actions your active role permits. Snowflake CoCo for Google Sheets
supports OAuth sign-in only. It doesn’t support programmatic access tokens. For the steps to sign in, see
[Sign in from the pane](#label-cortex-code-sheets-sign-in).

Because queries run under your role, CoCo can read only the databases, schemas, tables, views, and semantic views
that your active role is authorized to access, and masking and row access policies apply automatically. Query results
are written into your spreadsheet, but the underlying data remains governed by Snowflake.

Your sign-in tokens stay in the CoCo pane in your browser. Requests to Snowflake also come from your browser, so your
account’s [network policies](/user-guide/network-policies) evaluate your own IP address.

The add-on’s Apps Script code, which runs on Google’s servers, is the only part that reads and writes the spreadsheet.
It never receives your Snowflake sign-in tokens, and it has no permission to make network requests.

When you install the add-on, Google asks you to allow the permissions that the add-on requests: to see, edit, create,
and delete all your Google Sheets spreadsheets; to display and run third-party web content in prompts and sidebars,
which is how the CoCo pane appears; to see your primary Google Account email address; and to see your personal info,
including any personal info you’ve made publicly available. The add-on needs the broader spreadsheet permission because
it creates and resizes tables through the Google Sheets API, which access to only the current spreadsheet doesn’t
allow. The add-on reads and writes only the spreadsheet where you open the pane.

### Create a security integration for OAuth

Before anyone can sign in from the pane with OAuth, an account administrator creates a Snowflake OAuth security
integration for a custom client. You create the integration once per Snowflake account, not once per user. Only users
with the `ACCOUNTADMIN` role, or a role with the global `CREATE INTEGRATION` privilege, can run this command.

Snowflake CoCo for Google Sheets and Snowflake CoCo for Microsoft Excel use the same OAuth redirect URI. If your account
already has a security integration for Snowflake CoCo for Microsoft Excel, Snowflake CoCo for Google Sheets can use the
same integration and the same client ID, and you don’t need to create another one. To get its client ID, pass that
integration’s name to `SYSTEM$SHOW_OAUTH_CLIENT_SECRETS`, as shown later in this section.

Register the add-on as a public client. The pane runs in your browser, so it can’t store a client secret, and the
add-on uses Proof Key for Code Exchange (PKCE) instead. The following example creates an integration for Snowflake
CoCo for Google Sheets:

Copy code

```
CREATE SECURITY INTEGRATION IF NOT EXISTS coco_sheets_oauth
  TYPE = OAUTH
  OAUTH_CLIENT = CUSTOM
  OAUTH_CLIENT_TYPE = 'PUBLIC'
  OAUTH_REDIRECT_URI = 'https://ai.snowflake.com/static/excel/oauth/callback.html'
  OAUTH_ENFORCE_PKCE = TRUE
  OAUTH_ISSUE_REFRESH_TOKENS = TRUE
  OAUTH_REFRESH_TOKEN_VALIDITY = 86400
  ENABLED = TRUE
  COMMENT = 'Snowflake CoCo for Google Sheets add-on';
```

Important

Set `OAUTH_REDIRECT_URI` to exactly `https://ai.snowflake.com/static/excel/oauth/callback.html`. Snowflake compares this
value to the one the add-on sends, so any difference, such as a trailing slash or a different host, makes sign-in fail.
The URL contains `excel` because Snowflake CoCo for Google Sheets and Snowflake CoCo for Microsoft Excel share the same
OAuth callback page.

`OAUTH_ENFORCE_PKCE = TRUE` requires PKCE on every authorization. PKCE is optional by default, and Snowflake recommends
requiring it for a more secure OAuth flow. The refresh token settings keep users signed in across sessions.
`OAUTH_REFRESH_TOKEN_VALIDITY` is in seconds, so the example’s `86400` is one day.

The example uses `CREATE SECURITY INTEGRATION IF NOT EXISTS` rather than `CREATE OR REPLACE`. Replacing an existing
integration generates a new client ID and invalidates its refresh tokens, which signs out every user of the add-on. To
change the settings of an existing integration, use
[ALTER SECURITY INTEGRATION (Snowflake OAuth)](/sql-reference/sql/alter-security-integration-oauth-snowflake).

To get the client ID that the add-on uses, call
[SYSTEM$SHOW\_OAUTH\_CLIENT\_SECRETS](/sql-reference/functions/system_show_oauth_client_secrets). The integration name is
case-sensitive and must be uppercase:

Copy code

```
SELECT SYSTEM$SHOW_OAUTH_CLIENT_SECRETS('COCO_SHEETS_OAUTH');
```

Snowflake generates the client ID when you create the integration, so the value is unique to your account. Share the
client ID with the people who use the add-on. After they install the add-on and open the pane, they enter
the client ID and your account identifier, then sign in with their own Snowflake credentials. See
[Sign in from the pane](#label-cortex-code-sheets-sign-in).

By default, Snowflake blocks the `ACCOUNTADMIN`, `ORGADMIN`, `GLOBALORGADMIN`, and `SECURITYADMIN` roles from
authenticating through OAuth, so users sign in with a non-privileged role. To limit the integration to specific roles,
add `ALLOWED_ROLES_LIST`. For the full set of parameters, see
[CREATE SECURITY INTEGRATION (Snowflake OAuth)](/sql-reference/sql/create-security-integration-oauth-snowflake). For
more information about custom clients, see
[Snowflake OAuth for custom clients](/user-guide/oauth-custom).

## Limitations

The following limits come from Google Sheets:

- The CoCo sidebar is a fixed 300 pixels wide, and you can’t resize it.
- The pane can’t open by itself, and it closes when you reload the spreadsheet. To open it, select **Extensions** >
  **Snowflake CoCo for Google Sheets** > **Open Coco**.
- Google Sheets limits the total number of cells in a spreadsheet, and empty columns count toward that limit. CoCo
  checks each query result or [refresh](#label-cortex-code-sheets-refresh) against the limit. If the data fits only
  without the sheet’s trailing empty columns, CoCo deletes them when you accept. If the data doesn’t fit, CoCo doesn’t
  write it.

CoCo also writes at most 1,048,575 data rows in a single import or refresh, and says so on the preview: “The query has
N rows. Only the first M are imported.”

The following Snowflake CoCo for Microsoft Excel features aren’t available in Google Sheets:

- [Explain with CoCo](/user-guide/cortex-code/cortex-code-excel-integration#label-cortex-code-excel-explain) in the
  cell context menu. Use [`/explain`](#label-cortex-code-sheets-explain) instead.
- `CORTEX` functions in cells, such as `=CORTEX.ASK()`.
- Selecting a [live pivot’s](#label-cortex-code-sheets-live-pivot) cells to open its panel, and the context-menu and
  keyboard commands to expand or collapse it. Use `/pivot` and the pivot panel instead.
- Dark mode for the pane.
- [Refresh when the workbook opens](/user-guide/cortex-code/cortex-code-excel-integration#label-cortex-code-excel-refresh-on-open).

## Feedback

To report a bug or send feedback, enter `/feedback`. In the **Send feedback** dialog, choose the feedback type, describe
the issue, optionally attach images, and select **Send**. To rate a single answer, select the thumbs-up or thumbs-down
icon under it and optionally add a note.

## Cost

Snowflake CoCo for Google Sheets is billed based on token consumption, consistent with other CoCo experiences, and
doesn’t require a separate per-seat license. Pricing details are provided in the
[Snowflake Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf).

Any Snowflake compute or storage consumed separately from CoCo usage is billed at standard Snowflake on-demand rates,
as described in the
[Snowflake Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf). Examples
include virtual warehouse compute used to run your queries and storage costs. A
[live pivot](#label-cortex-code-sheets-live-pivot) runs a query on your warehouse each time you pull it, change its
layout, expand or collapse it, or refresh it.

[Refreshing data](#label-cortex-code-sheets-refresh) from the pane doesn’t consume CoCo tokens. The spreadsheet stores
the SQL behind each result that CoCo loaded, and a refresh runs that saved SQL directly, without a request to the
model. This applies to **Refresh data**, **Refresh sheet data**, and `/refresh`. Each refresh still uses virtual
warehouse compute to run the queries. If you ask CoCo in a chat message to refresh data, that request consumes CoCo
tokens like any other CoCo request.

To set daily credit usage limits for CoCo users, see
[Managing CoCo credit usage limits](/user-guide/cortex-code/credit-usage-limit).

## Legal notices

Where your configuration of Cortex Code uses a model provided on the
[Model and Service Pass-Through Terms](https://www.snowflake.com/en/legal/optional-offerings/offering-specific-terms/ai-features/model-pass-through-terms/),
your use of that model is further subject to the terms for that model on that page.

The data classification of inputs and outputs are as set forth in the following table.

| Input data classification | Output data classification | Designation |
| --- | --- | --- |
| Usage Data | Customer Data | Covered AI Features [[1]](#footnote-1) |

Expand

Show lessSee more

[1]
Represents the defined term used in the AI Terms and Acceptable Use Policy.

For additional information, refer to [Snowflake AI and ML](/guides-overview-ai-features).

Snowflake’s use of raw or derived user data received from the Sheets API will adhere to the
[Google User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use
requirements.

*Google Sheets is a trademark of Google LLC.*
