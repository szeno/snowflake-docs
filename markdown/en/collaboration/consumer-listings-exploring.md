# Explore listings

Use the Snowflake Marketplace to find listings, preview what a listing contains, and try paid or limited trial listings
before you purchase or request them. If there are listings or providers you need that are currently unavailable, you can
request new data or providers on the Snowflake Marketplace.

You must be a Snowflake listing consumer to access or purchase a listing. See [Use listings as a consumer](/collaboration/consumer-becoming).

## Browse listings on the Snowflake Marketplace

You can browse listings on the Snowflake Marketplace whether you have a Snowflake account or not:

- **On the web:** Go to the [Snowflake Marketplace](/collaboration/collaboration-marketplace-about).
- **In Snowsight:** Sign in to [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in), and then in the navigation menu, select
  **Marketplace** » **Snowflake Marketplace**.

To narrow the results, search by keyword or use the filters in the panel on the right side of the page, such as
**Product** and **Pricing**.

After you find a listing relevant to your use cases, you can:

- Preview its contents. See [Preview the contents of a listing with data dictionaries](#label-consumer-data-dictionary).
- Get a free listing. See [Access and install listings as a consumer](/collaboration/consumer-listings-access).
- Trial a paid or limited trial listing. See [Trial a listing](#label-trial-paid-listing).
- Get a remote MCP server. See [Access remote MCP servers on the Snowflake Marketplace](/collaboration/consumer-listings-access#label-access-remote-mcp-servers).

### Filter listings by product

The **Product** filter shows only listings that include a specific kind of product. By default, **All** is selected
and listings of every product are shown.

The **Product** filter groups products into the following categories:

| Category | Product | Includes |
| --- | --- | --- |
| **Data** | **Tables** | Tables, views, and other table-like objects. |
| **Data** | **Semantic views** | Semantic views. |
| **Data** | **Functions & procedures** | User-defined functions (UDFs) and stored procedures. |
| **AI** | **Agents** | Cortex Agents. |
| **AI** | **MCP servers** | Snowflake-managed MCP servers and remote MCP servers. |
| **AI** | **Cortex Search services** | Cortex Search services, including Cortex Knowledge Extensions. |
| **Applications** | **Native Apps** | Snowflake Native App listings, including connectors and clean rooms. |
| **Applications** | **Integrated SaaS** | Connected apps, which are SaaS applications that connect to your Snowflake account. |

Expand

Show lessSee more

The **Product** filter works with other filters as follows:

- **Within the Product filter, selections are combined with OR.** Listings that include any of the selected products
  are shown. For example, selecting **Tables** and **Agents** shows listings that include tables, agents, or both.
- **Across filters, selections are combined with AND.** Only listings that match every filter are shown. For example,
  selecting **Agents** in the **Product** filter and **Free to Try** in the **Pricing** filter shows only listings
  that include an agent and are labeled **Free to Try**.

### Export listings to CSV

When you browse or search listings on the Snowflake Marketplace in Snowsight, you can download the matching listings as a CSV file.

To export listings to CSV:

1. Sign in to [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in).
2. In the navigation menu, select **Marketplace** » **Snowflake Marketplace**.
3. Enter a search term or select **Listings** at the top of the page.
4. Optionally select filters such as **Product** and **Pricing** to narrow the results.
5. In the results header, select **Export CSV**.

Snowsight queries [AVAILABLE\_LISTINGS](/sql-reference/functions/available_listings) for the listings that match your current search or filter selections and downloads a CSV file (`marketplace-listings-YYYY-MM-DD-HHmm.csv`) in result order.

You must be signed in to Snowsight and have an available default warehouse configured in your user preferences. To customize the output columns, query [AVAILABLE\_LISTINGS](/sql-reference/functions/available_listings) directly in SQL or use the [`marketplace-listing-catalog-query`](/user-guide/cortex-code/bundled-skills#label-bundled-skill-marketplace-listing-catalog-query) Cortex Code skill.

## Preview the contents of a listing with data dictionaries

A data dictionary lets you preview the contents of a listing before you install it in your account. It displays the
tables, views, and functions within the listing in two ways:

- **Featured objects:** the most important objects in the listing, selected by the provider.
- **All objects:** every object in the listing.

To preview the contents of a listing, do the following:

1. On the Snowflake Marketplace, search for the listing, and then select it.
2. Review the items that appear under **Data Dictionary**.
   - To view the contents of a featured object, select the object’s name.
   - To view all of the objects within a listing, select **View all objects**. You can browse
     through the contents of a listing or search for specific items.
   - To view the data dictionary associated with an object, select its **Data Preview** tab.

     If Data Preview is enabled for the selected listing, then up to 10 rows of data are displayed.

## View listing information

You can also use SQL or Cortex Code to view and query information about listings available to you:

- Query the [AVAILABLE\_LISTINGS](/sql-reference/functions/available_listings) Information Schema table function to filter, aggregate, or export metadata across listings available to you.
- Ask Cortex Code catalog-wide questions or export listings with the [`marketplace-listing-catalog-query`](/user-guide/cortex-code/bundled-skills#label-bundled-skill-marketplace-listing-catalog-query) skill.
- Run [SHOW AVAILABLE LISTINGS](/sql-reference/sql/show-available-listings) to list all the listings available to you.
- Run [DESCRIBE AVAILABLE LISTING](/sql-reference/sql/desc-available-listing) to view detailed information about a listing.

## Trial a listing

You can trial a limited trial or paid listing to explore the data available in the listing.

After you explore the data, you can [purchase the listing](/collaboration/consumer-listings-access#label-access-paid-listings) or
[request the full data product](/collaboration/consumer-listings-access#label-request-limited-trial-listing).

Note

You must use the ACCOUNTADMIN role or a custom role with the CREATE DATABASE and IMPORT SHARE privileges to trial a listing.

1. Sign in to [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in).
2. In the navigation menu, select **Marketplace** » **Snowflake Marketplace**, and then search for the listing that you want to trial.

   The pricing status of each listing is indicated on the listing. To view only listings available to trial, select
   the **Data products** tab, and then in the **Pricing** filter, select **Free to Try**.
3. Select a paid or limited trial listing. The listing description page opens and you can read about the listing.
4. Select **Get**. You can read the description of the trial available for the listing.
5. Enter your preferred name for the database created from the data product in the listing.
6. Select **Get Data**.
7. If you want to query the data in the listing immediately, select **Open** to open a [Snowsight worksheet](/user-guide/ui-snowsight-worksheets)
   containing example SQL queries for the listing’s dataset. Otherwise, select **Done**.

### About trialing listings

When you trial a listing, you might have any of the following types of access:

- Indefinite access to a limited set of data.
- Indefinite access to limited functionality of the Snowflake Native App.
- Time-limited access to all data or a limited set of data.
- Time-limited access to all functionality or limited functionality of the Snowflake Native App.

If you are trialing a paid listing, you are not charged for the listing when your trial ends. You are only charged if you choose to purchase
the paid listing.

Using the data product in a listing that you’re trialing works similarly to using a database that you have full access to:

- An account administrator, the role that created the database (if different than the account admin), or any role with the global
  MANAGE GRANTS privilege can grant other roles access to the database and database objects (e.g. tables, views).
- Querying data while you trial a listing incurs compute charges in your Snowflake account, but you do not incur any charges for the listing.
- If the listing provides access to a limited set of data or functionality and you attempt to perform actions that are
  accessible only to consumers with full access to the listing, you see no results.

When your time-limited trial ends, or when you have finished exploring the limited trial data product, decide what to do with the listing:

- If you decide to purchase the data product of a paid listing, see [Accessing paid listings](/collaboration/consumer-listings-access#label-access-paid-listings).
- If you want to request unlimited access to the full data product of a limited trial listing, see [Request a limited trial listing](/collaboration/consumer-listings-access#label-request-limited-trial-listing).
- If you don’t want to purchase the data product, an account administrator can drop the database created or Snowflake Native App installed for your trial.
- If you want to continue trialing the data product but the time period of a time-limited trial has expired, other accounts in your
  organization can start a new trial of the listing.
