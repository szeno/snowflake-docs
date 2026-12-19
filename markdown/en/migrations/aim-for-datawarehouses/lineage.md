# Snowflake AIM Agent for Data Warehouses - Lineage

Lineage shows how the objects in your migration project depend on each other: which tables a view reads, which tables a procedure writes, which procedures call each other, and which pipelines and reports read the data. Use it to scope a migration, to see what a change affects, and to plan the order in which you migrate objects.

Lineage is built from the assessment of your project. Run an [Assessment](/migrations/aim-for-datawarehouses/assessment) first.

## Lineage views

The Migration Dashboard has three lineage views:

| View | Where you find it | What it shows |
| --- | --- | --- |
| **Data lineage** | **Discovery** › **Lineage** › **Data lineage** | How data moves between systems: from sources, through ETL pipelines such as SSIS packages and Informatica workflows, to targets and reports such as Power BI. |
| **Object lineage** | **Discovery** › **Lineage** › **Object lineage** | How individual tables, views, procedures, functions, and ETL objects read from, write to, and call each other. |
| Business use case **Lineage** | **Wave planning** › a business use case › **Lineage** tab | The object lineage of the objects in one business use case. |

Expand

Show lessSee more

### Open the Migration Dashboard

You can open the Migration Dashboard from the AIM app or from Snowflake CoCo CLI, where the Snowflake AIM Agent for Data Warehouses is bundled. Both show the same dashboard and the same lineage views.

**In the AIM app**

1. Select the **Tracker** tab.
2. Select **Assessment**. The dashboard opens in the app.

**In Snowflake CoCo CLI**

1. From your migration project directory, start Snowflake CoCo CLI and run an assessment with the Snowflake AIM Agent for Data Warehouses. When the assessment finishes, the agent opens the Migration Dashboard in your browser and tells you its address, for example `http://127.0.0.1:<port>/assessment`.
2. To open the dashboard later, ask the agent:

   ```
   Open the Migration Dashboard for my current migration project
   ```
3. To go straight to Object lineage, add `/discovery?lineage=object` to the dashboard address in your browser, for example `http://127.0.0.1:<port>/assessment/discovery?lineage=object`.

The static HTML assessment report in the `assessment/report` folder also has a **Lineage** section. It includes the Data Lineage map. Object Lineage is available only in the interactive Migration Dashboard, so the report shows a prompt you can copy to open it.

When you open **Discovery** › **Lineage**, the dashboard shows **Data lineage** if your project has ETL pipelines or reports to map, and **Object lineage** otherwise.

## Data lineage

Data lineage is a map with four lanes:

- **Sources**: systems that a pipeline or a report reads.
- **Pipelines**: the ETL that moves the data.
- **Targets**: systems that a pipeline writes.
- **Reports**: reports that read systems on the map. This lane appears only when your project has reports.

Sources and targets are shown by system, database, or schema, not by table. To see table-level relationships, use [Object lineage](#label-object-lineage).

To work with the map:

- Select a card to see its details: its role, type, platform, database, schema, and its upstream and downstream cards.
- Select **Set as root**, or Cmd-click (Ctrl-click on Windows) a card, to keep its lineage highlighted while you select other cards. You can set up to five roots.
- Double-click a card to expand what it contains, for example the packages in an SSIS system.
- Use **Direction** to follow **Upstream**, **Downstream**, or **Both** directions, and **Unrelated cards** to **Dim** or **Hide** the cards that are not connected to your selection.
- Use **Search this map** to find a package, system, database, or schema.
- For an ETL package, select **Open package in Object Lineage** to open it as a root in Object lineage. In a browser, it opens in a new tab so your Data lineage view stays as it is.

Below the map, **Missing inputs** lists inputs the assessment found but could not analyze, such as report files in a format it doesn’t read, and **Findings** summarizes what the map shows.

If your project has no ETL pipelines or reporting files such as Power BI, the map is empty. Select **Open Object Lineage** to see procedure, view, and table relationships.

## Object lineage

Object lineage is a graph of the objects in your project, built from the dependencies that SnowConvert AI finds in your source code. You choose one or more root objects, and the graph shows the objects that feed them, the objects they feed, or both.

Arrows follow data flow:

- An arrow from a table to a view means the view reads the table.
- An arrow from a procedure to a table means the procedure writes the table.
- A dashed arrow from one procedure to another means the second procedure calls the first.

Each arrow carries badges for its relation, such as `SELECT`, `INSERT`, `UPDATE`, `DELETE`, or `EXECUTE`. Structural relations such as indexes, foreign keys, and synonyms are not shown.

### Explore the lineage of an object

1. [Open the Migration Dashboard](#label-open-the-migration-dashboard) in the AIM app or in Snowflake CoCo CLI, select **Discovery**, and then select **Lineage** › **Object lineage**.

   Until you choose a root, the view shows **Start with a registry object**.
2. In **Find a root object…**, type part of an object’s name, then select the object in the list to add it as a root.

   To narrow the list, use **Type** (**Data objects**, **SQL code**, **ETL**, **Reports**, or **Other**) and **Platform**. Add as many roots as you need. Each root appears under **Selected roots**.

   [![Object lineage with the Find a root object search open](/static/images/migrations/migration-agent-assets/lineage-object-find-root.png)](/static/images/migrations/migration-agent-assets/lineage-object-find-root.png)
3. Set how far the graph reaches:

   - **Lineage direction**: **Upstream** follows dependencies into the roots, **Downstream** follows them out of the roots, and **Both directions** follows both. The default is **Both directions**.
   - **Lineage depth**: how many dependency hops to follow from each root, from **1 hop** to **6 hops**. The default is **2 hops**.
   - **Object limit**: the most objects the graph loads, from **25 objects** to **10,000 objects**, or **Unlimited**. The default is **100 objects**.

   If the graph reaches the object limit, the view shows **Bounded lineage view** with the number of objects and relations left out. Raise **Object limit** to see them.

   [![Object lineage graph with one root and the Lineage direction, Lineage depth, and Object limit controls](/static/images/migrations/migration-agent-assets/lineage-object-graph.png)](/static/images/migrations/migration-agent-assets/lineage-object-graph.png)
4. Read the graph. Root objects are highlighted and labeled **Root**. Each card shows the object’s name, type, and conversion status. Hover over a card to see its full name, platform, source file, wave, and how many direct inputs and outputs it has. Drag cards to rearrange the graph, and use the canvas toolbar to zoom and fit the graph to the view.

   [![Hovering over a card in the Object lineage graph shows its details](/static/images/migrations/migration-agent-assets/lineage-object-hover.png)](/static/images/migrations/migration-agent-assets/lineage-object-hover.png)
5. Select an object to see its details on the side panel: its database, schema, and name, how many objects are upstream and downstream of it, and its type, platform, wave, and source file. For an SSIS package, the panel also shows its control flow tasks and data flows. From the panel:

   - Select **Add as root** or **Remove as root**.
   - Select **Open in lineage** to start a new graph with only that object as the root.

   [![Object lineage side panel for a selected object](/static/images/migrations/migration-agent-assets/lineage-object-side-panel.png)](/static/images/migrations/migration-agent-assets/lineage-object-side-panel.png)
6. To change the roots, select a root under **Selected roots** to find it in the graph, select **×** to remove it, or use its **⋯** menu to move it earlier or later. Select **Clear roots** to remove them all.

   [![The menu of a selected root, with options to move it earlier or later](/static/images/migrations/migration-agent-assets/lineage-object-roots-menu.png)](/static/images/migrations/migration-agent-assets/lineage-object-roots-menu.png)
7. To share the view, copy the page address. It keeps the roots, direction, depth, and object limit. If an object in a shared link no longer exists in the project, the view marks it as **Stale**.

To open an object in Object lineage from elsewhere in the dashboard, select **See in lineage** in the object’s details.

Select **Refresh** to reload the graph after the agent changes your project.

## Business use case lineage

**Wave planning** is a preview section of the Migration Dashboard. It lists the business use cases found in your workload; each one groups the objects that serve one business flow. To see a use case’s lineage, [open the Migration Dashboard](#label-open-the-migration-dashboard) in the AIM app or in Snowflake CoCo CLI, select **Wave planning**, select the business use case, and then select the **Lineage** tab.

The graph works like Object lineage, with the use case’s own objects in place of roots. Use **Search objects in this graph…** to find an object, and **Object limit** to cap how many objects the graph draws.

## Export lineage to CSV files

To use lineage outside the dashboard, for example in a spreadsheet or a data catalog, ask the agent to export it. Copy this prompt into the Snowflake AIM Agent for Data Warehouses. In the AIM app, send it to the agent of your migration project. In Snowflake CoCo CLI, start CoCo from your migration project directory and paste it at the prompt.

```
Export the lineage of my current migration project to three CSV files in a lineage-export folder in the project. Use the assessment results and the source code in the project; don't connect to the source database.

1. object_lineage.csv: one row for each dependency between two objects, oriented like the Object Lineage view (data flows from upstream to downstream; for a call, the called object is upstream). Columns: upstream_database, upstream_schema, upstream_object, upstream_type, downstream_database, downstream_schema, downstream_object, downstream_type, relation (for example SELECT, INSERT, UPDATE, DELETE, EXECUTE), upstream_missing (true when the object is referenced but not in the project).

2. column_lineage.csv: for each object that writes data (views, procedures, and ETL packages), one row for each target column and each source column it is derived from. Columns: target_object, target_column, source_object, source_column, transformation (a short description such as direct copy, CAST, SUM, CASE), confidence (high, medium, or low). Derive it from the source code. After the file is written, list the objects you could not analyze and why.

3. report_lineage.csv: one row for each report and each table or view it reads. Columns: report_name, report_file, report_type (for example Power BI), source_database, source_schema, source_object, source_type, source_missing. If the project has no reports, write only the header row and tell me.

When you finish, tell me the path and the row count of each file.
```

The agent writes the files to the `lineage-export` folder of your project:

| File | Contents |
| --- | --- |
| `object_lineage.csv` | Object-to-object edges: every dependency between tables, views, procedures, functions, and ETL objects that the assessment found. |
| `column_lineage.csv` | Column-level lineage: which source columns each target column is derived from. |
| `report_lineage.csv` | Report-to-source mapping: the tables and views each report reads. |

Expand

Show lessSee more

Note

The assessment records lineage at the object level. The agent derives column-level lineage by reading your source code, so review `column_lineage.csv` before you rely on it, starting with the rows marked `medium` or `low` confidence. Report-to-source rows are available only for reports the assessment analyzed, such as Power BI report templates (`.pbit`).

## Related content

- [Assessment](/migrations/aim-for-datawarehouses/assessment)
- [Overview](/migrations/aim-for-datawarehouses/overview)
