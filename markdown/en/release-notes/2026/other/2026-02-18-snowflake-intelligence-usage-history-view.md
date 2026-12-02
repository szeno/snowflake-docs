# Feb 18, 2026: Account Usage New SNOWFLAKE\_INTELLIGENCE\_USAGE\_HISTORY view (*Preview*)

The ACCOUNT\_USAGE schema now includes a new [SNOWFLAKE\_INTELLIGENCE\_USAGE\_HISTORY](/sql-reference/account-usage/snowflake_cowork_usage_history_view)
view that provides visibility into the usage history of Snowflake CoWork.

The information in the view includes the number of credits consumed each time a user interacts
with Snowflake CoWork. A request results in one or more calls to underlying agents and any
tools (for example, Cortex Analyst and Cortex Search). Each row in the view represents a call to the agent and provides detail on
the aggregated tokens and credits in the call as well as granular detail. The view also includes
relevant metadata, such as the user ID, request ID, Snowflake CoWork ID, and the agent ID.

This view has since been renamed to SNOWFLAKE\_COWORK\_USAGE\_HISTORY. For more information, see
[SNOWFLAKE\_COWORK\_USAGE\_HISTORY view](/sql-reference/account-usage/snowflake_cowork_usage_history_view).
