Categories:
:   [Information Schema](/sql-reference/info-schema#label-info-schema-functions) , [Table functions](/sql-reference/functions-table)

# AVAILABLE\_LISTINGS

Returns all listings that are available for the consumer to discover and access.

## Syntax

Copy code

```
AVAILABLE_LISTINGS(
      [ IS_IMPORTED => { TRUE | FALSE | NULL } ]
      [ , IS_ORGANIZATION => { TRUE | FALSE | NULL } ]
      [ , IS_SHARED_WITH_ME => { TRUE | FALSE | NULL } ] )
```

## Arguments

You can optionally specify the following arguments to filter listings in this view.

Note

Only one of the arguments can be `TRUE` at a time.

`IS_IMPORTED => { TRUE | FALSE | NULL }`
:   Set to `TRUE` to return only imported listings; set to `FALSE` or `NULL` to return all listings.

    Default: `NULL`.

`IS_ORGANIZATION => { TRUE | FALSE | NULL }`
:   Set to `TRUE` to return only organization listings; set to `FALSE` or `NULL` to return all listings.

    Default: `NULL`.

`IS_SHARED_WITH_ME => { TRUE | FALSE | NULL }`
:   Set to `TRUE` to return only listings that have been shared privately with the current account; set to `FALSE` or `NULL` to return all listings.

    Default: `NULL`.

## Output

The function returns the following columns:

| Column | Data type | Description |
| --- | --- | --- |
| GLOBAL\_NAME | VARCHAR | The global name of the listing. |
| CREATED\_ON | TIMESTAMP\_LTZ | The timestamp when the listing was created. |
| TITLE | VARCHAR | The title of the listing. |
| SUBTITLE | VARCHAR | The subtitle of the listing. |
| DESCRIPTION | VARCHAR | The description of the listing. |
| IS\_MONETIZED | BOOLEAN | Indicates whether the listing is monetized. |
| IS\_BY\_REQUEST | BOOLEAN | Indicates whether the listing is by request (personalized listing). |
| IS\_LIMITED\_TRIAL | BOOLEAN | Indicates whether the listing is limited trial. |
| IS\_READY\_FOR\_IMPORT | BOOLEAN | Indicates whether the listing is ready for import. |
| IS\_IMPORTED | BOOLEAN | Indicates whether the listing has been imported. |
| IS\_APPLICATION | BOOLEAN | Indicates whether the listing is associated with an application. |
| IS\_PRIVATE | BOOLEAN | Indicates whether the listing is private. |
| CATEGORIES | ARRAY(VARCHAR) | Categories associated with the listing (for example, `FINANCIAL`, `HEALTH`, or `WEATHER`). |
| DATA\_ATTRIBUTES | VARCHAR | Data attributes associated with the listing. |
| TERMS | VARCHAR | Terms of service for the listing. |
| RESOURCES | VARCHAR | Resources associated with the listing. |
| DISTRIBUTION | VARCHAR | The distribution of the listing. Possible values are `EXTERNAL` and `ORGANIZATION`. |
| UNIFORM\_LISTING\_LOCATOR | VARCHAR | The uniform listing locator (ULL) of the listing. Not populated (`NULL`) for listings on the public Snowflake Marketplace. |
| ORGANIZATION\_PROFILE\_NAME | VARCHAR | The organization profile attached to the listing, if any. Not populated (`NULL`) for listings on the public Snowflake Marketplace. |
| IS\_DISCOVERY\_ONLY | BOOLEAN | Indicates whether the listing is discovery only (`FALSE` for listings on the public Snowflake Marketplace). |
| SUPPORT\_CONTACT | VARCHAR | The support contact information associated with the listing. Not populated (`NULL`) for listings on the public Snowflake Marketplace. |
| REQUEST\_APPROVAL\_TYPE | VARCHAR | The request approval type of the listing. Indicates whether the consumer listing requests will be approved within or outside of Snowflake. Not populated (`NULL`) for listings on the public Snowflake Marketplace. |
| IS\_CORTEX\_KNOWLEDGE\_EXTENSION | BOOLEAN | Indicates whether this listing has Cortex Search services attached. |
| PROVIDER\_COMPANY\_NAME | VARCHAR | The company name of the listing provider. |
| RESHARING | VARCHAR | Resharing configuration of the listing. |
| PRODUCT\_TYPE | ARRAY(VARCHAR) | Product types included in the listing. Possible element values are `SHARE`, `NATIVE_APP`, `SAAS_CONNECTED_APP`, and `REMOTE_MCP`. Empty (`[]`) if no product types are listed, or `NULL` if product type metadata isn’t set. |
| ACCESS\_TYPE | VARCHAR | How consumers get access to the listing. Possible values are `BY_REQUEST`, `LIMITED_TRIAL`, `PAID`, and `FREE` (evaluated in that order of precedence), or `NULL` if `IS_DISCOVERY_ONLY` is `TRUE`. |
| FIRST\_PUBLISHED\_ON | TIMESTAMP\_LTZ | The timestamp when the listing was first published, or `NULL` if the listing hasn’t been published. |
| LAST\_PUBLISHED\_ON | TIMESTAMP\_LTZ | The timestamp when the listing was most recently published, or `NULL` if the listing hasn’t been published. |
| UPDATED\_ON | TIMESTAMP\_LTZ | The timestamp when the provider last updated the listing. |
| LISTING\_URL | VARCHAR | URL to open the listing in Snowsight (`https://app.snowflake.com/marketplace/listing/<global_name>` for listings on the public Snowflake Marketplace, or the Internal Marketplace URL for organizational listings). `NULL` for private listings. |
| AUTOFULFILLMENT | BOOLEAN | Indicates whether cross-region auto-fulfillment is enabled for the listing. |
| REGIONS | VARCHAR | Cloud regions where the listing is available (`ALL` or a comma-separated list of region-group-qualified region names, such as `PUBLIC.AWS_US_WEST_2`). `NULL` for private listings. |
| COMPLIANCE\_BADGES | ARRAY(VARCHAR) | Compliance badge types associated with the listing (such as `SOC2`, `FEDRAMP`, `GDPR`, `HIPAA`, `ISO27001`, and `PCIDSS`). Empty (`[]`) if no badges are listed, or `NULL` if compliance badge metadata isn’t set. |
| BUSINESS\_NEEDS | VARCHAR | JSON array of business needs satisfied by the listing, where each object includes keys such as `type`, `name`, and `description`, or `NULL` if none are specified. |
| QUICK\_START\_EXAMPLES | VARCHAR | JSON array of sample SQL queries provided with the listing, where each object includes keys such as `title`, `description`, and `query`, or `NULL` if none are specified. |
| LISTING\_CONTACTS | VARCHAR | JSON object containing listing-level contact information (`support` and `approver` keys when present), or `NULL` if no listing-level contacts are configured. |
| PROVIDER\_DISPLAY\_NAME | VARCHAR | Public display name from the provider profile on the Snowflake Marketplace, or the organization profile title for organizational listings. `NULL` for private listings without a profile. |
| PROVIDER\_DESCRIPTION | VARCHAR | Description from the provider profile on the Snowflake Marketplace, or from the organization profile for organizational listings. `NULL` if not set or for private listings without a profile. |
| PROVIDER\_CONTACTS | VARCHAR | JSON object containing provider profile contact information (`sales` and `support` keys for listings on the Snowflake Marketplace, or `owner` and `approver` keys for organizational listings), or `NULL` if no contacts are configured. |

Expand

Show lessSee more

## Usage notes

- When calling an Information Schema table function, the session must have an `INFORMATION_SCHEMA` schema in use or the function name must be fully qualified (for example, `SNOWFLAKE.INFORMATION_SCHEMA.AVAILABLE_LISTINGS()`). For more information, see [Information Schema](/sql-reference/info-schema#label-info-schema-functions).
- `CATEGORIES`, `PRODUCT_TYPE`, and `COMPLIANCE_BADGES` are structured `ARRAY(VARCHAR)` columns. When filtering with [ARRAY\_CONTAINS](/sql-reference/functions/array_contains), pass a `VARCHAR` value directly (for example, `ARRAY_CONTAINS('FINANCIAL', CATEGORIES)`), without casting the search value to `VARIANT`.

## Examples

Retrieve all available listings in the current account:

Copy code

```
SELECT * FROM TABLE(<any_database>.INFORMATION_SCHEMA.AVAILABLE_LISTINGS());
```

Retrieve all available listings that have been imported by the current account:

Copy code

```
SELECT * FROM TABLE(<any_database>.INFORMATION_SCHEMA.AVAILABLE_LISTINGS(IS_IMPORTED => TRUE));
```

Retrieve all available organization listings in the current account:

Copy code

```
SELECT * FROM TABLE(<any_database>.INFORMATION_SCHEMA.AVAILABLE_LISTINGS(IS_ORGANIZATION => TRUE));
```

Retrieve all available listings that have been shared privately with the current account:

Copy code

```
SELECT * FROM TABLE(<any_database>.INFORMATION_SCHEMA.AVAILABLE_LISTINGS(IS_SHARED_WITH_ME => TRUE));
```

Retrieve public financial listings published in the last 30 days, along with their provider display name, access type, and Snowsight URL:

Copy code

```
SELECT
    TITLE,
    COALESCE(PROVIDER_DISPLAY_NAME, PROVIDER_COMPANY_NAME) AS provider,
    ACCESS_TYPE,
    FIRST_PUBLISHED_ON,
    LISTING_URL
  FROM TABLE(SNOWFLAKE.INFORMATION_SCHEMA.AVAILABLE_LISTINGS())
  WHERE NOT IS_PRIVATE
    AND ARRAY_CONTAINS('FINANCIAL', CATEGORIES)
    AND FIRST_PUBLISHED_ON >= DATEADD(day, -30, CURRENT_TIMESTAMP())
  ORDER BY FIRST_PUBLISHED_ON DESC;
```
