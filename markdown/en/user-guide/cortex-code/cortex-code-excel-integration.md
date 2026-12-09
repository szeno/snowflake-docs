# Snowflake CoCo for Microsoft Excel

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

## Overview

Snowflake CoCo for Microsoft Excel adds CoCo as a chat pane in Microsoft Excel, connected to your live Snowflake data,
so you don’t export data or learn a separate tool. Queries run under your own role, so access control, masking, and row
access policies still apply to the data that reaches your workbook.

The add-in is part of Snowflake CoCo. For an overview of the other CoCo experiences, see
[CoCo](/user-guide/cortex-code/cortex-code).

## Requirements

- Microsoft Excel for Microsoft 365 on Windows, Mac, or the web.
- A Snowflake account with Snowflake Cortex and [CoCo](/user-guide/cortex-code/cortex-code) enabled.
  [Cross-region inference](/user-guide/snowflake-cortex/cross-region-inference) is required only when the model you
  select isn’t available in your region.

## Key capabilities

- **Query with natural language or SQL:** Describe the data you want, and CoCo finds the tables, views, and
  [semantic views](/user-guide/views-semantic/overview) your role can access, runs the query, and loads the results
  into your worksheet. You can also give CoCo SQL to run, or pick columns with
  [`/catalog`](#label-cortex-code-excel-catalog).
- **Build pivots, charts, and formulas:** CoCo creates native Microsoft Excel PivotTables, charts, and formulas. A
  [live pivot](#label-cortex-code-excel-live-pivot) pivots Snowflake data without loading its rows into the workbook.
- **Format and organize your workbook:** Format cells, add conditional formatting or data validation, sort and filter,
  find and replace, fill a series, create named ranges, and manage sheets.
- **Refresh data:** Re-run the queries behind your data on demand or when the workbook opens. See
  [Intelligent refresh](#label-cortex-code-excel-refresh).
- **Call CORTEX functions in cells:** Use formulas such as `=CORTEX.ASK()` and `=CORTEX.SENTIMENT()` to run Cortex AI
  Functions. See [Use CORTEX functions in cells](#label-cortex-code-excel-functions).
- **Use skills, MCP connectors, and files:** Run commands and skills from the
  [`/` menu](#label-cortex-code-excel-slash-menu), use the tools of
  [connected MCP servers](#label-cortex-code-excel-mcp), and [attach files](#label-cortex-code-excel-attachments).
- **Review changes and trace sources:** By default, accept or reject each change before it’s applied, and trace values
  back to their source. See [Review changes and track sources](#label-cortex-code-excel-review).

## How it works

Snowflake CoCo for Microsoft Excel is a Microsoft Excel add-in that opens a CoCo pane next to your worksheet. CoCo runs
each request against your Snowflake account with your privileges and writes the results into the sheet. Data is read
from Snowflake at query time, so results reflect live data rather than a static export.

## Install the add-in

During the current stage of the preview, Snowflake CoCo for Microsoft Excel is distributed as an add-in manifest that
you sideload into Microsoft Excel. You can sideload it in Microsoft Excel on Mac, on Windows, or on the web, and the
steps differ by platform. On Mac and Windows, you sideload the manifest once for your own user account on each machine
where you use the add-in. On the web, you sideload it once in each browser.

A Microsoft 365 administrator can instead install the add-in for everyone in your organization, so users don’t sideload
the manifest themselves. See [Install the add-in for your organization](#label-cortex-code-excel-admin-install).

Sideloading the manifest only makes the add-in available in Microsoft Excel. Before you can sign in from the pane, an
account administrator creates an OAuth security integration and gives you the resulting client ID. See
[Create a security integration for OAuth](#label-cortex-code-excel-oauth).

### macOS

1. Quit Microsoft Excel.
2. Create the Microsoft Excel add-in folder, if it doesn’t already exist:

   Copy code

   ```
   mkdir -p "$HOME/Library/Containers/com.microsoft.Excel/Data/Documents/wef"
   ```
3. Download the manifest into that folder:

   Copy code

   ```
   curl -sS https://ai.snowflake.com/static/excel/releases/prod/manifest.xml \
     -o "$HOME/Library/Containers/com.microsoft.Excel/Data/Documents/wef/snowflake-coco-excel.xml"
   ```
4. Open Microsoft Excel and create a new blank workbook.
5. On the **Home** tab, select **Add-ins**, then select **Snowflake CoCo**. If the add-in isn’t listed, restart
   Microsoft Excel.

### Windows

Important

Use only one of the following sideload methods on a given machine. Both methods register the same add-in ID. If you
use both, **Snowflake CoCo** appears twice in the **Add-ins** dialog, and Microsoft Excel can silently load an older
copy of the manifest. If you already used one method,
[remove its registration](#label-cortex-code-excel-windows-remove) before you use the other.

Microsoft Excel on Windows can load a sideloaded add-in in two ways:

- [Use a trusted add-in catalog](#label-cortex-code-excel-windows-catalog): Point Microsoft Excel at a folder that holds
  the manifest. The folder has to be on a network file share.
- [Register the manifest with PowerShell](#label-cortex-code-excel-windows-registry): Add the manifest to a registry
  key for your Windows user account on one machine. This method needs no network share.

#### Use a trusted add-in catalog

Important

Microsoft Excel accepts only a network file share as an add-in catalog. A local folder path such as `C:\CoCoExcel`
doesn’t work with this method, and entering one is a common reason the add-in never appears in the **Add-ins** dialog.
If you don’t have a share you can use,
[register the manifest with PowerShell](#label-cortex-code-excel-windows-registry) instead.

1. Download the manifest from `https://ai.snowflake.com/static/excel/releases/prod/manifest.xml` and save it to a
   folder on a network file share. Don’t save it to a local folder.
2. In Microsoft Excel, select **File** > **Options** > **Trust Center** > **Trust Center Settings** >
   **Trusted Add-in Catalogs**.
3. Enter the full network path to the shared folder, such as `\\server\share\coco`. Select **Show in Menu**, then
   select **OK**.
4. Restart Microsoft Excel.
5. On the **Home** or **Insert** tab, select **Add-ins** > **My Add-ins** > **Shared Folder**, then select
   **Snowflake CoCo**.

#### Register the manifest with PowerShell

Microsoft Excel loads sideloaded add-ins listed under the `WEF\Developer` registry key for the current Windows user. The
following steps download the manifest to a per-user folder and add it to that key.

1. Quit Microsoft Excel. Confirm that no Microsoft Excel process is still running in the background, because
   Microsoft Excel reads the registry key only at startup.
2. In Windows PowerShell, run the following commands to download the manifest and register it:

   Copy code

   ```
   $manifestDir  = "$env:LOCALAPPDATA\Snowflake\CoCoExcel"
   $manifestPath = "$manifestDir\snowflake-coco-excel.xml"
   $developerKey = "HKCU:\Software\Microsoft\Office\16.0\WEF\Developer"

   New-Item -Path $manifestDir -ItemType Directory -Force | Out-Null
   Invoke-WebRequest -Uri "https://ai.snowflake.com/static/excel/releases/prod/manifest.xml" -OutFile $manifestPath

   if (-not (Test-Path $developerKey)) { New-Item -Path $developerKey -Force | Out-Null }
   Set-ItemProperty -Path $developerKey -Name "SnowflakeCoCoExcel" -Value $manifestPath
   ```
3. Confirm that the entry exists and points at the manifest:

   Copy code

   ```
   Get-ItemProperty -Path "HKCU:\Software\Microsoft\Office\16.0\WEF\Developer"
   ```
4. Open Microsoft Excel and create a new blank workbook.
5. On the **Home** tab, select **Add-ins**, then select **Snowflake CoCo** under **Developer Add-ins**.

Note the following about this method:

- `16.0` in the registry path is the Office major version for Office 2016 and all later builds, including
  Microsoft 365. Don’t replace it with a year.
- The entry applies only to your Windows user account. Each person who uses the add-in on a shared machine runs the
  commands under their own account.
- With the `%LOCALAPPDATA%` folder used in the example, the commands don’t require administrator rights. A folder at
  the root of the `C:` drive prompts for elevation in many configurations.
- Microsoft Excel reads the manifest from the registered path every time it starts. If you move or delete the file,
  the add-in stops loading, so don’t save it to a folder that gets cleaned up, such as your Downloads folder.
- A permissions error from `Set-ItemProperty` means that your organization might restrict registry changes.
  [Use a trusted add-in catalog](#label-cortex-code-excel-windows-catalog) instead, or ask your IT administrators to
  make the change.

#### Remove the add-in from Windows

To remove a trusted add-in catalog, select **File** > **Options** > **Trust Center** > **Trust Center Settings** >
**Trusted Add-in Catalogs**, select the catalog, then select **Remove**.

To remove a registry entry created by
[Register the manifest with PowerShell](#label-cortex-code-excel-windows-registry), quit Microsoft Excel and run the
following:

Copy code

```
Remove-ItemProperty -Path "HKCU:\Software\Microsoft\Office\16.0\WEF\Developer" -Name "SnowflakeCoCoExcel"
```

Restart Microsoft Excel after either change.

### Microsoft Excel on the web

1. Download the manifest from `https://ai.snowflake.com/static/excel/releases/prod/manifest.xml`.
2. Open a workbook in Microsoft Excel on the web.
3. On the **Home** tab, select **Add-ins**, then select **More Settings**.
4. In the **Office Add-ins** dialog, select **Upload My Add-in**. Browse to the manifest file that you downloaded, then
   select **Upload**.
5. On the **Home** tab, select **Add-ins**, then select **Snowflake CoCo**.

Microsoft Excel on the web stores a sideloaded add-in in your browser’s local storage. If you clear the browser’s cache
or switch to a different browser, sideload the add-in again.

## Install the add-in for your organization

A Microsoft 365 administrator can install Snowflake CoCo for Microsoft Excel for everyone in the organization, or for
specific users and groups, from the Microsoft 365 admin center. This method uses the Microsoft 365 centralized
deployment feature. Assigned users get the add-in in Microsoft Excel for Windows, Mac, and the web, and they don’t need
to sideload the manifest.

During the current stage of the preview, Snowflake CoCo for Microsoft Excel isn’t listed on Microsoft Marketplace, so
you deploy it as a custom add-in from its manifest. Snowflake plans to make the add-in available on Microsoft
Marketplace in a later stage of the preview.

Before you begin, confirm the following:

- Your organization meets the Microsoft requirements for centralized deployment. For example, users need Exchange
  Online mailboxes. See
  [Determine if centralized deployment of Office Add-ins works for your organization](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/centralized-deployment-of-add-ins).
- You have a Microsoft 365 administrator role that can deploy add-ins. The same Microsoft article lists the required
  roles.

To install the add-in for your organization, follow these steps:

1. Sign in to the [Microsoft 365 admin center](https://admin.microsoft.com).
2. In the left navigation, select **Show all**, then select **Settings** > **Integrated apps**.
3. Near the top of the **Integrated apps** page, select **Add-ins**.
4. Select **Deploy Add-in**, then select **Next**.
5. Select the option to upload a custom add-in. If the wizard asks for an app type, select **Office Add-in**.
6. Provide the manifest in one of the following ways, then select **Upload**:

   - Select the option to provide a URL for the manifest, and enter
     `https://ai.snowflake.com/static/excel/releases/prod/manifest.xml`.
   - Download the manifest from `https://ai.snowflake.com/static/excel/releases/prod/manifest.xml`, select the option
     to upload the manifest file, and then select the file you downloaded.
7. Choose who gets the add-in: **Everyone**, **Specific users/groups**, or **Just me**. To test the add-in before a
   wider rollout, select **Just me** first.
8. Select **Deploy**.

Note the following about this method:

- Microsoft notes that a deployed add-in can take up to 72 hours to appear for every user. Users might need to restart
  Microsoft Excel. After the add-in appears, users open the pane as described in
  [Get started](#label-cortex-code-excel-start).
- Deploying the add-in doesn’t connect it to your Snowflake account. An account administrator still creates an OAuth
  security integration and shares the client ID with users. See
  [Create a security integration for OAuth](#label-cortex-code-excel-oauth).
- If users already sideloaded the manifest, have them remove the sideloaded copy, because both copies register the same
  add-in ID. On Windows, see [Remove the add-in from Windows](#label-cortex-code-excel-windows-remove). On macOS, delete
  `snowflake-coco-excel.xml` from the `wef` folder and restart Microsoft Excel.
- Microsoft treats an add-in that you deploy from your own manifest as a line-of-business add-in. If the manifest
  changes, deploy the update yourself: select the add-in on the **Add-ins** page, then select **Update**.
- To change who has the add-in, or to remove it, see
  [Manage add-ins in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-addins-in-the-admin-center).

## Get started

1. **Install the add-in.** See [Install the add-in](#label-cortex-code-excel-install). Skip this step if your Microsoft
   365 administrator installed it for your organization.
2. **Open the pane.** On the **Home** tab, in the **Snowflake** group, select **CoCo**.
3. **Sign in.** Enter your Snowflake [account identifier](/user-guide/admin-account-identifier) and the OAuth client ID
   that your account administrator provides, then select **Sign in with Snowflake**. See
   [Sign in from the pane](#label-cortex-code-excel-sign-in).
4. **Choose a role (optional).** Your session uses the role you entered at sign-in, or your default role. To change it,
   select **More** (…) > **Settings** > **Role**. Changing the role signs you in again.
5. **Start asking.** Describe what you want, and CoCo writes the result into your worksheet. Refine, pivot, chart, or
   add `CORTEX` formulas in the same chat.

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
| Enrich with Cortex AI | “Summarize the feedback column for each row.” |
| Consistent metrics | “Using the revenue semantic view, show revenue by segment for last quarter.” |

Expand

Show lessSee more

### Sign in from the pane

1. Enter your account identifier in **Account identifier** and the client ID in **OAuth client ID**. Optionally, enter
   a role in **Role**; otherwise, your session uses your default role.
2. Select **Sign in with Snowflake**, and sign in with your own Snowflake credentials in the browser window that opens.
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
- **Appearance:** In **More** (…) > **Settings** > **Appearance**, choose **System**, **Light**, or **Dark**.
- **Sign out:** Select **More** (…) > **Sign out**.

### Explain cells with CoCo

To ask what cells hold and where they came from, select them and use either of the following:

- **`/explain`:** CoCo traces the selection back to its source: the Snowflake query behind a CoCo table, the formulas
  that feed it, and CoCo’s [citation log](#label-cortex-code-excel-review). With one cell selected, CoCo explains the
  whole sheet. `/explain` doesn’t change the workbook.
- **Explain with CoCo:** Right-click the selection and select **CoCo** > **Explain with CoCo**. CoCo describes what the
  selection contains and what it’s for, walks any formula chain, and flags problems such as wrong types, gaps, or
  outliers.

![The Microsoft Excel cell context menu for a selected range of totals, with the CoCo submenu open and Explain with CoCo in the submenu.](/static/images/screens/cortex-code-excel-explain-with-coco.png)

### Commands and skills in the `/` menu

Enter `/` in the pane to open the menu. Built-in commands come first. Each runs as soon as you select it, except
`/explain`, which you send like a message, optionally with a question:

- `/catalog`: Pick columns from the Snowflake catalog. See [Browse the catalog](#label-cortex-code-excel-catalog).
- `/explain`: Explain the selection and where it came from. See
  [Explain cells with CoCo](#label-cortex-code-excel-explain).
- `/feedback`: Send feedback to Snowflake. See [Feedback](#label-cortex-code-excel-feedback).
- `/pivot`: Create or reopen a live pivot. See [Live pivots](#label-cortex-code-excel-live-pivot).
- `/refresh`: Re-run the queries behind the data on the sheet. See
  [Intelligent refresh](#label-cortex-code-excel-refresh).

Your own skills come next, then the skills available in your account, each group in alphabetical order. You can also
run a skill from **Add context** (+) > **Run a skill**. The pane reads your workspace skills when it opens, so
reopen the pane to see a skill you just added.

![The / menu in the CoCo pane listing the built-in commands Catalog, Explain, Feedback, Pivot, and Refresh with their descriptions, above the message box.](/static/images/screens/cortex-code-excel-slash-menu.png)

### Suggestions and queued messages

After an answer, CoCo can suggest up to three follow-up requests. Select **See more** to show them all, and select one
to send it.

You can send messages while CoCo works. CoCo queues up to five messages and runs them in order after the current
request. You can edit, remove, or drag a queued message. To give CoCo a message during the current request, select
**Send now**: CoCo reads the message between steps, or runs it next if the request ends first.

## Review changes and track sources

In **Manual** [permission mode](#label-cortex-code-excel-pane), the default, CoCo shows a before-and-after of each
change for you to accept or reject. Accepted changes are applied together. In **Bypass** mode, CoCo applies changes
without a preview.

![A CoCo preview in the Microsoft Excel pane that stages a margin formula and a percent format for column E, with Reject and Accept buttons.](/static/images/screens/cortex-code-excel-preview.png)

You can undo an accepted change, but it often takes more than one undo step, and the first might not change anything
visible. The following changes can’t be fully reversed:

- **Copying or deleting a sheet:** Microsoft Excel can’t undo these, and they clear the earlier undo history. In
  Microsoft Excel for Windows and Mac, renaming, moving, hiding, or unhiding a sheet does the same.
- **[Refreshing a table](#label-cortex-code-excel-refresh):** Undo doesn’t restore the table’s earlier data. It can
  revert PivotTables refreshed with the table without reverting the table, which leaves them out of step.

CoCo logs where each value it writes came from, in a hidden sheet named `_CORTEX_CITATIONS`. Data from a Snowflake
query cites that query, a formula cites the formula, and a value that CoCo works out itself cites the model. On an
accepted change, select a citation to select the cells it wrote. To ask where cells came from, use
[`/explain`](#label-cortex-code-excel-explain).

## Browse the catalog

Use `/catalog` to pick data from the Snowflake catalog without writing SQL. Enter `/catalog`, and the **Pull data**
dialog opens. To close it, select **Cancel** or press Esc.

![The Pull data dialog opened from /catalog in Microsoft Excel, with a database, schema, and table selected and two of the table's four columns checked.](/static/images/screens/cortex-code-excel-catalog.png)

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

Pulled data goes into a Microsoft Excel table, and CoCo saves the query so you can
[refresh](#label-cortex-code-excel-refresh) it. The data lands at the selected cell if that cell is below the sheet’s
data or past a blank column to its right, and the area is clear of tables, merged cells, and live pivots. Otherwise,
the data lands below the existing data.

If the result has more rows than fit, CoCo asks before it writes anything: “The query has N rows, which is more than
can fit. Click Accept to import the first M, or Reject to import nothing.”

The dialog remembers the database and schema you used last while you’re signed in, but not the fields.

## Live pivots

A live pivot is a pivot of a Snowflake table, view, or semantic view that Snowflake computes and CoCo draws as cells in
your sheet. The source rows stay in Snowflake. Each time you change the layout, expand a group, or refresh, CoCo queries
Snowflake again and redraws the pivot, so every total and subtotal comes from Snowflake. Each query uses warehouse
compute.

A live pivot isn’t a Microsoft Excel PivotTable: it’s a block of ordinary cells that CoCo manages, so PivotTable
commands don’t apply to it. CoCo can also build a native PivotTable from data in the workbook.

The workbook stores only each live pivot’s layout, not its SQL or any credentials. CoCo rebuilds the query from the
layout each time, and the query runs with the Snowflake access of whoever opens or refreshes the pivot.

### Create a live pivot

1. Select the cell where you want the pivot to go.
2. Enter `/pivot`. The **Build a pivot** dialog opens.
3. Select a database, a schema, and a table, view, or semantic view. The pivot panel opens in the pane.
4. Add fields to the **Rows**, **Columns**, **Values**, and **Filters** zones. No query runs until you pull.
5. Select **Pull**. In **Manual** mode, confirm the range with **Accept**, or select **Cancel** to go back to the
   layout. In **Bypass** mode, CoCo draws the pivot without asking.

After the pivot is placed, each layout change re-queries Snowflake and redraws it. To cancel a running query or a large
draw, select **Stop**. If you stop the first pull, nothing is placed and the layout is kept. If you stop a change, the
pivot keeps the last layout that finished drawing. If you stop while CoCo writes to the sheet, the pivot can be partly
drawn; select **Refresh from Snowflake** to draw all of it.

You can also ask CoCo in chat to create or change a live pivot. In **Manual** mode, you accept a preview first.

To reopen the panel, select a cell in the pivot, or select a pivot cell and enter `/pivot`. The panel closes when you
move to a sheet without that pivot.

### The pivot panel

The pivot panel has the following parts:

- **Header:** **Back to chat** returns to the chat. **Refresh from Snowflake** re-runs the pivot’s query.
- **Focus card:** Shows where the selected row or column heading sits, with plus and minus signs to expand or collapse
  each level.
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

![A live pivot in a Microsoft Excel sheet showing a sum of order totals by order priority and order status, next to the pivot panel with its field list and the Filters, Columns, Rows, and Values zones.](/static/images/screens/cortex-code-excel-pivot-panel.png)

### Show row fields in separate columns

By default, all row fields share one column, indented by level. To give a row field and the fields above it their own
columns, like the Microsoft Excel Tabular Form, open the field’s menu in **Rows** and select **Show in separate
column**. The pivot needs two or more row fields. To repeat each label on every row it covers, select **Repeat item
labels**.

### Expand and collapse rows and columns

A new live pivot opens collapsed at the outermost row field and the first column field. A field you add later arrives
collapsed under the groups you opened. A collapsed group still shows its subtotal, and CoCo doesn’t fetch its rows until
you expand it.

To expand or collapse a heading, select a cell in it and use any of the following:

- Select the plus or minus sign on the focus card.
- Right-click the cell, then select **CoCo** > **Expand** or **CoCo** > **Collapse**.
- Press Ctrl+Alt+Shift+Right arrow to expand or Ctrl+Alt+Shift+Left arrow to collapse on Windows. On Mac, use
  Control+Option+Shift instead.

To open or close every level, select **Expand all** or **Collapse all** in the header of the **Rows** or **Columns**
zone. These appear when the zone holds two or more fields. **Collapse all** returns to the outermost field. A reopened
group shows what was open under it before.

### Placement and limits

A live pivot goes at the selected cell, but never on top of a Microsoft Excel table or another live pivot. If the
selected cell is on one of them, the pivot goes one blank column to its right, level with its top, or below it if
there’s no room. If no spot fits, CoCo asks you to select an empty area and pull again.

If the area holds other data, the confirmation says how many cells will be replaced. When a layout change makes a pivot
grow over other data, select **Undo the change** or **Overwrite**. A change that would run into a table or another live
pivot is refused, and the earlier layout is put back.

To remove a live pivot, clear or delete its cells.

Live pivots also have the following limits:

- **Warehouse:** A live pivot runs on your current warehouse. To choose one, select **More** (…) > **Settings** >
  **Warehouse**.
- **Too many rows:** A sheet ends at row 1,048,576. If a pivot with nothing expanded by hand needs more rows, for
  example after **Expand all** or after its source grows, CoCo collapses it at the deepest level that fits. If you
  expanded groups yourself, CoCo refuses the change and suggests
  filtering, moving a field to **Columns**, or adding a field above it.
- **Too many columns:** If a pivot needs more columns than a sheet has, CoCo refuses the change and suggests filtering
  or moving a field from **Columns** to **Rows**.

## Intelligent refresh

CoCo can re-run the Snowflake queries behind the tables it loaded and the
[live pivots](#label-cortex-code-excel-live-pivot) it drew, without asking the model again.

### Refresh tables from the pane

CoCo loads query results into a Microsoft Excel table and saves the query with the workbook. Because CoCo finds the data
by its table, moving the table, inserting rows above it, or renaming the sheet doesn’t break refresh.

To start a refresh, select **Refresh data** in the pane header, select **Refresh sheet data** on an empty chat, or enter
`/refresh`.

![The CoCo pane header in Microsoft Excel, with the Refresh data button highlighted between the All chats and More buttons.](/static/images/screens/cortex-code-excel-refresh-data.png)

A refresh covers the CoCo tables and live pivots on the active sheet. To refresh only some of them, first select cells
that overlap them; each one the selection touches is refreshed in full. Selecting a single cell doesn’t narrow the
refresh.

CoCo re-runs each saved query under your current role and warehouse, then shows the new results as a preview. When a
refresh covers more than one table, you choose which results to apply. Live pivots are redrawn without a preview, the
way Microsoft Excel refreshes a PivotTable. CoCo skips any saved query that isn’t read-only, and you can’t start a
refresh while another preview is waiting.

Refresh has the following limits:

- If a table has a total row and the refresh would change its row count, CoCo skips that table. Turn off **Total Row**
  on the **Table Design** tab to refresh it.
- A refresh writes only the rows that fit below the table’s header. See
  [Limitations](#label-cortex-code-excel-limitations).
- If a refresh stops partway, the table can hold a mix of old and new rows. CoCo reports how many rows it wrote. Run the
  refresh again to finish it.

### PivotTables and live pivots over a refreshed table

When you accept a refresh, CoCo also refreshes each PivotTable built over the whole table, which is how CoCo builds
them. A PivotTable over a fixed cell range isn’t refreshed. If a refreshed PivotTable needs more room, it shows
`#SPILL!`, and CoCo names the PivotTable and its sheet. Clear or move what’s in the way, and the PivotTable redraws.
When a table grows, CoCo moves a PivotTable or live pivot below it down as a whole.

### Refresh when the workbook opens

To refresh a workbook each time it opens, select **More** (…) > **Settings**, then turn on **Refresh when opening**
under **Auto-refresh**. The setting reads: “Re-runs every CoCo table on every sheet when you open this file. Each run
uses warehouse credits.”

![The Auto-refresh section of CoCo Settings, showing the Refresh when opening switch and its description.](/static/images/screens/cortex-code-excel-refresh-on-open.png)

The workbook stores the refresh request with its saved queries, but your agreement to run them isn’t stored in the
file. It applies only to you, for your Snowflake account, on the computer where you turned it on. A workbook someone
sends you doesn’t run its queries as you until you turn on the setting yourself.

Refresh on open runs only the queries you agreed to: those in the workbook when you turned on the setting, plus each
table you add, or whose refresh you accept, while it’s on. If someone edits or adds a saved query, CoCo names its table
instead of running it. To approve it, enter `/refresh` on that sheet and accept the result.

Refresh on open runs after you sign in, and shows the results as a preview. It’s skipped while the workbook is
read-only or someone else is editing it. Turning off the setting removes your agreement. Because the workbook stores the
refresh request, turning off the setting also stops it from refreshing on open for everyone.

## Use CORTEX functions in cells

Snowflake CoCo for Microsoft Excel adds seven functions in the `CORTEX` namespace. Enter them like any formula, with
text or cell references as arguments:

| Function | Description |
| --- | --- |
| `=CORTEX.ASK(prompt, [context])` | Asks Cortex a question. Use the optional `context` argument to give Cortex text to answer from. |
| `=CORTEX.COMPLETE(prompt)` | A shorter form of `CORTEX.ASK` that takes only a prompt. |
| `=CORTEX.SUMMARIZE(text)` | Summarizes text or a range of cells. |
| `=CORTEX.SENTIMENT(text)` | Returns a sentiment score from -1.0 to 1.0. |
| `=CORTEX.CLASSIFY(text, labels, ...)` | Classifies text into one of the labels that you provide. Provide at least two labels, as separate arguments or as a range. |
| `=CORTEX.TRANSLATE(text, targetLanguage, [sourceLanguage])` | Translates text into the target language. Use the optional `sourceLanguage` argument to name the language of the original text. |
| `=CORTEX.FILTER(text, question)` | Answers a yes-or-no question about the text and returns `TRUE` or `FALSE`. |

Expand

Show lessSee more

Each function runs a [Cortex AI Function](/user-guide/snowflake-cortex/aisql) on your current warehouse, and your active
role needs access to Cortex AI Functions. See
[Privileges and model access for Cortex AI Functions](/user-guide/snowflake-cortex/aisql-privileges-and-access).

When a cell holds only a `CORTEX` call, CoCo replaces the formula with its result once the answer arrives, so the call
doesn’t run again. A formula that wraps the call, such as `=UPPER(CORTEX.ASK(A2))`, stays a formula.

The functions work only after you sign in from the pane. If you aren’t signed in, the cell waits up to 30 seconds, then
shows an error that asks you to sign in.

## Use MCP connectors

CoCo can use the tools of the external MCP servers you’ve connected to Snowflake. Your active role needs the `USAGE`
privilege on a server, and you need to have signed in to it. You can’t connect a server from the pane; see
[MCP Connectors](/user-guide/cortex-code/cortex-code-snowsight/mcp-connectors).

To choose which servers CoCo uses, select **More** (…) > **Capabilities** > **MCP Connectors**, and turn each
server’s switch on or off. Servers are on by default, including ones you connect later. A server whose sign-in expired
shows “Sign-in expired. Reconnect it in Snowsight.” instead of a switch. To pick up changes, such as a server you just
connected, select **Refresh**.

![The Capabilities page in the CoCo pane showing MCP Connectors, with a Refresh button and an on switch for each connected server.](/static/images/screens/cortex-code-capabilities-mcp-connectors.png)

## Attach files

To attach files for CoCo to read, select **Add context** (+) > **Upload files** in the message box, or paste or drag
files into it.

![The CoCo message box in Microsoft Excel with an attached top_customers.sql file above the prompt, and the Add context button and model picker below it.](/static/images/screens/cortex-code-excel-attachments.png)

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
modify your credentials, and it performs only the actions your active role permits. For the steps to sign in, see
[Sign in from the pane](#label-cortex-code-excel-sign-in).

Because queries run under your role, CoCo can read only the databases, schemas, tables, views, and semantic views
that your active role is authorized to access, and masking and row access policies apply automatically. Query results
are written into your workbook, but the underlying data remains governed by Snowflake.

Before you can use OAuth, an account administrator creates a security integration for your account. See
[Create a security integration for OAuth](#label-cortex-code-excel-oauth).

### Create a security integration for OAuth

Before anyone can sign in from the pane with OAuth, an account administrator creates a Snowflake OAuth security
integration for a custom client. You create the integration once per Snowflake account, not once per user. Only users
with the `ACCOUNTADMIN` role, or a role with the global `CREATE INTEGRATION` privilege, can run this command.

Snowflake CoCo for Microsoft Excel and Snowflake CoCo for Google Sheets use the same OAuth redirect URI. If your account
already has a security integration for Snowflake CoCo for Google Sheets, Snowflake CoCo for Microsoft Excel can use the
same integration and the same client ID, and you don’t need to create another one. To get its client ID, pass that
integration’s name to `SYSTEM$SHOW_OAUTH_CLIENT_SECRETS`, as shown later in this section.

Register the add-in as a public client. The pane runs in the Microsoft Excel browser runtime, so it can’t store a client
secret, and the add-in uses Proof Key for Code Exchange (PKCE) instead. The following example creates an integration for
Snowflake CoCo for Microsoft Excel:

Copy code

```
CREATE SECURITY INTEGRATION IF NOT EXISTS coco_excel_oauth
  TYPE = OAUTH
  OAUTH_CLIENT = CUSTOM
  OAUTH_CLIENT_TYPE = 'PUBLIC'
  OAUTH_REDIRECT_URI = 'https://ai.snowflake.com/static/excel/oauth/callback.html'
  OAUTH_ENFORCE_PKCE = TRUE
  OAUTH_ISSUE_REFRESH_TOKENS = TRUE
  OAUTH_REFRESH_TOKEN_VALIDITY = 86400
  ENABLED = TRUE
  COMMENT = 'Snowflake CoCo for Microsoft Excel add-in';
```

Important

Set `OAUTH_REDIRECT_URI` to exactly `https://ai.snowflake.com/static/excel/oauth/callback.html`. Snowflake
compares this value to the one the add-in sends, so any difference, such as a trailing slash or a different host,
makes sign-in fail. That URL is the OAuth callback page for the add-in manifest at
`https://ai.snowflake.com/static/excel/releases/prod/manifest.xml`, which you sideload in
[Install the add-in](#label-cortex-code-excel-install).

`OAUTH_ENFORCE_PKCE = TRUE` requires PKCE on every authorization. PKCE is optional by default, and Snowflake recommends
requiring it for a more secure OAuth flow. The refresh token settings keep users signed in across Microsoft Excel
sessions. `OAUTH_REFRESH_TOKEN_VALIDITY` is in seconds, so the example’s `86400` is one day.

The example uses `CREATE SECURITY INTEGRATION IF NOT EXISTS` rather than `CREATE OR REPLACE`. Replacing an existing
integration generates a new client ID and invalidates its refresh tokens, which signs out every user of the add-in. To
change the settings of an existing integration, use
[ALTER SECURITY INTEGRATION (Snowflake OAuth)](/sql-reference/sql/alter-security-integration-oauth-snowflake).

To get the client ID that the add-in uses, call
[SYSTEM$SHOW\_OAUTH\_CLIENT\_SECRETS](/sql-reference/functions/system_show_oauth_client_secrets). The integration name is
case-sensitive and must be uppercase:

Copy code

```
SELECT SYSTEM$SHOW_OAUTH_CLIENT_SECRETS('COCO_EXCEL_OAUTH');
```

Snowflake generates the client ID when you create the integration, so the value is unique to your account. Share the
client ID with the people who use the add-in. After they install the add-in and open the pane, they enter the client ID
and your account identifier, then sign in with their own Snowflake credentials. See
[Sign in from the pane](#label-cortex-code-excel-sign-in).

By default, Snowflake blocks the `ACCOUNTADMIN`, `ORGADMIN`, `GLOBALORGADMIN`, and `SECURITYADMIN` roles from
authenticating through OAuth, so users sign in with a non-privileged role. To limit the integration to specific roles,
add `ALLOWED_ROLES_LIST`. For the full set of parameters, see
[CREATE SECURITY INTEGRATION (Snowflake OAuth)](/sql-reference/sql/create-security-integration-oauth-snowflake). For
more information about custom clients, see
[Snowflake OAuth for custom clients](/user-guide/oauth-custom).

## Limitations

CoCo writes at most 1,048,575 data rows in a single import or refresh, which is the most a Microsoft Excel sheet holds
below a header row. If a query returns more rows, CoCo writes only the first 1,048,575 and says so on the preview: “The
query has N rows. Only the first M are imported.” The full limit fits only when the data starts in row 1. Lower on the
sheet, a [refresh](#label-cortex-code-excel-refresh) or a [`/catalog` pull](#label-cortex-code-excel-catalog) writes
only the rows that fit, and an import that CoCo proposes in chat is refused before CoCo writes anything. Rows arrive in
batches after you accept, so undoing a large import can take several undo steps.

For the limits of live pivots, see [Placement and limits](#label-cortex-code-excel-live-pivot-limits).

## Feedback

To report a bug or send feedback, enter `/feedback`. In the **Send feedback** dialog, choose the feedback type, describe
the issue, optionally attach images, and select **Send**. To rate a single answer, select the thumbs-up or thumbs-down
icon under it and optionally add a note.

## Cost

Snowflake CoCo for Microsoft Excel is billed based on token consumption, consistent with other CoCo experiences, and
doesn’t require a separate per-seat license. Pricing details are provided in the
[Snowflake Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf).

Any Snowflake compute or storage consumed separately from CoCo usage is billed at standard Snowflake on-demand rates,
as described in the
[Snowflake Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf). Examples
include virtual warehouse compute used to run your queries and storage costs. A
[live pivot](#label-cortex-code-excel-live-pivot) runs a query on your warehouse each time you pull it, change its
layout, expand or collapse it, or refresh it.

Each [CORTEX function](#label-cortex-code-excel-functions) in a cell runs a Cortex AI Function on your current
warehouse. It uses virtual warehouse compute, and the AI Function is billed for the tokens it processes. See
[Cost considerations for Cortex AI Functions](/user-guide/snowflake-cortex/aisql-cost).

[Refreshing data](#label-cortex-code-excel-refresh) from the pane doesn’t consume CoCo tokens. The workbook stores the
SQL behind each CoCo table, and a refresh runs that saved SQL directly, without a request to the model. This applies
to **Refresh data**, **Refresh sheet data**, `/refresh`, and refresh when the workbook opens. Each refresh still uses
virtual warehouse compute to run the queries. If you ask CoCo in a chat message to refresh data, that request
consumes CoCo tokens like any other CoCo request.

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
