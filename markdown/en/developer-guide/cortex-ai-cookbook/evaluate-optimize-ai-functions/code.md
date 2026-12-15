# Evaluate and optimize custom AI functions with experiments: code

Every file in the [Evaluate and optimize custom AI functions with experiments](/developer-guide/cortex-ai-cookbook/evaluate-optimize-ai-functions) recipe. To run the recipe, download [evaluate-optimize-ai-functions.zip](/static/samples/cortex-ai-cookbook/evaluate-optimize-ai-functions.zip), unzip it, and run the scripts from the `evaluate-optimize-ai-functions/` folder as the recipe describes. Comments in the files that say “see README” refer to the [recipe page](/developer-guide/cortex-ai-cookbook/evaluate-optimize-ai-functions); the zip includes it as `README.md`.

## `sql/`

### `sql/01_setup.sql`

Copy code

```
-- =============================================================================
-- Evaluate and optimize custom AI functions: setup
-- Creates the recipe role, warehouse, database, a 40-row synthetic support-ticket
-- table, and a versioned dataset (v1) that evaluation and optimization experiments read.
-- =============================================================================

-- Object names are fixed: they also appear in later scripts and in teardown.
-- Readers may change only the warehouse size and the models in 02 and 03.
SET DB        = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS';
SET SCHEMA_FQ = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS.TRIAGE';
SET WH        = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_WH';
SET ROLE_NAME = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_ROLE';
-- Quoted, so SCIM-style user names (jane.doe@example.com) parse inside IDENTIFIER().
SET CUR_USER  = '"' || CURRENT_USER() || '"';

-- -----------------------------------------------------------------------------
-- 1. Account objects (ACCOUNTADMIN only for these statements)
-- -----------------------------------------------------------------------------
USE ROLE ACCOUNTADMIN;

CREATE ROLE IF NOT EXISTS IDENTIFIER($ROLE_NAME)
  COMMENT = 'Cortex AI Cookbook: evaluate-optimize-ai-functions';
GRANT ROLE IDENTIFIER($ROLE_NAME) TO USER IDENTIFIER($CUR_USER);
-- Keeps the recipe role in the system hierarchy so ACCOUNTADMIN can drop its objects in teardown.
GRANT ROLE IDENTIFIER($ROLE_NAME) TO ROLE SYSADMIN;
-- Needed to run AI functions and to execute experiments. Granted to the recipe role only.
GRANT DATABASE ROLE SNOWFLAKE.CORTEX_USER TO ROLE IDENTIFIER($ROLE_NAME);

CREATE WAREHOUSE IF NOT EXISTS IDENTIFIER($WH)
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE
  COMMENT = 'Cortex AI Cookbook: evaluate-optimize-ai-functions';
GRANT USAGE, OPERATE ON WAREHOUSE IDENTIFIER($WH) TO ROLE IDENTIFIER($ROLE_NAME);

CREATE DATABASE IF NOT EXISTS IDENTIFIER($DB)
  COMMENT = 'Cortex AI Cookbook: evaluate-optimize-ai-functions';
GRANT OWNERSHIP ON DATABASE IDENTIFIER($DB) TO ROLE IDENTIFIER($ROLE_NAME) COPY CURRENT GRANTS;

-- -----------------------------------------------------------------------------
-- 2. Everything else runs as the recipe role
-- -----------------------------------------------------------------------------
USE ROLE IDENTIFIER($ROLE_NAME);
USE WAREHOUSE IDENTIFIER($WH);

CREATE SCHEMA IF NOT EXISTS IDENTIFIER($SCHEMA_FQ);
USE SCHEMA IDENTIFIER($SCHEMA_FQ);

-- Synthetic support tickets. The last rows are deliberately tricky: they mention
-- billing or cancelling but belong in another queue. Routing rules:
--   CANCELLATION: the customer wants to end the whole account or contract.
--                 Dropping an add-on is BILLING.
--   A threat to cancel does not change the category: route by the actual problem.
--   A broken billing page or link is TECHNICAL; not being able to log in to see a bill
--   is ACCOUNT_ACCESS.
CREATE OR REPLACE TABLE SUPPORT_TICKETS (TICKET_ID INT, TICKET_TEXT VARCHAR, CATEGORY VARCHAR) AS
SELECT * FROM VALUES
  (1, 'I was charged twice for my October invoice, please refund the duplicate.', 'BILLING'),
  (2, 'Our credit card on file expired, how do I update payment details?', 'BILLING'),
  (3, 'Why did my monthly bill jump from $49 to $99 without notice?', 'BILLING'),
  (4, 'Can I get a copy of last quarter''s invoices for our auditors?', 'BILLING'),
  (5, 'We were billed for 50 seats but only have 32 users.', 'BILLING'),
  (6, 'Please switch us from monthly to annual billing to get the discount.', 'BILLING'),
  (7, 'The dashboard throws a 500 error every time I export to CSV.', 'TECHNICAL'),
  (8, 'API calls to /v2/orders started timing out after your last release.', 'TECHNICAL'),
  (9, 'The mobile app crashes on launch on Android 15.', 'TECHNICAL'),
  (10, 'Webhooks are firing twice for every event.', 'TECHNICAL'),
  (11, 'Reports load extremely slowly, over 2 minutes for a 1k-row table.', 'TECHNICAL'),
  (12, 'SSO login worked yesterday but now SAML returns an invalid signature error.', 'TECHNICAL'),
  (13, 'I forgot my password and the reset email never arrives.', 'ACCOUNT_ACCESS'),
  (14, 'My account got locked after too many login attempts.', 'ACCOUNT_ACCESS'),
  (15, 'Our admin left the company, how do we transfer ownership of the workspace?', 'ACCOUNT_ACCESS'),
  (16, 'I need to add two new users but the invite button is greyed out for me.', 'ACCOUNT_ACCESS'),
  (17, 'I lost my phone and can''t get past two-factor authentication.', 'ACCOUNT_ACCESS'),
  (18, 'How do I change the email address I use to sign in?', 'ACCOUNT_ACCESS'),
  (19, 'It would be great if you supported dark mode.', 'FEATURE_REQUEST'),
  (20, 'Could you add a Slack integration for alert notifications?', 'FEATURE_REQUEST'),
  (21, 'Please let us schedule reports to be emailed every Monday.', 'FEATURE_REQUEST'),
  (22, 'We''d love bulk-edit for tags instead of one at a time.', 'FEATURE_REQUEST'),
  (23, 'Any plans to support exporting to Parquet?', 'FEATURE_REQUEST'),
  (24, 'A Spanish-language UI would really help our LATAM team.', 'FEATURE_REQUEST'),
  (25, 'We''d like to cancel our subscription at the end of this term.', 'CANCELLATION'),
  (26, 'Please close our account, we''re moving to another vendor.', 'CANCELLATION'),
  (27, 'How do I downgrade to free and stop all future charges? We''re winding down the project.', 'CANCELLATION'),
  (28, 'Do not renew our contract next month.', 'CANCELLATION'),
  (29, 'We''re shutting down the team that used this; terminate the account please.', 'CANCELLATION'),
  (30, 'I want out. Your product has been nothing but trouble, end it today.', 'CANCELLATION'),
  (31, 'Since the last update the invoice PDF download link is broken.', 'TECHNICAL'),
  (32, 'If you don''t fix the export bug I''ll cancel, but for now just fix it please.', 'TECHNICAL'),
  (33, 'I can''t log in to view my bill.', 'ACCOUNT_ACCESS'),
  (34, 'Feature idea: let us pay invoices with ACH instead of card.', 'FEATURE_REQUEST'),
  (35, 'Refund me for the month the service was down or I''m leaving.', 'BILLING'),
  (36, 'The billing page shows a spinner forever and never loads.', 'TECHNICAL'),
  (37, 'We''d like to stop paying for the analytics add-on but keep the core plan.', 'BILLING'),
  (38, 'Can you reactivate my deactivated user so I can log in again?', 'ACCOUNT_ACCESS'),
  (39, 'Please remove the auto-renew so our account ends on Dec 31.', 'CANCELLATION'),
  (40, 'Would be helpful to see usage per user on the invoice.', 'FEATURE_REQUEST');

-- Experiments read an immutable dataset version, not a table. Version names are case-sensitive.
CREATE OR REPLACE DATASET TICKETS_DS;
ALTER DATASET TICKETS_DS ADD VERSION 'v1' FROM (SELECT TICKET_TEXT, CATEGORY FROM SUPPORT_TICKETS);

SELECT CATEGORY, COUNT(*) AS N FROM SUPPORT_TICKETS GROUP BY 1 ORDER BY 1;
```

### `sql/02_baseline_and_custom_function.sql`

Copy code

```
-- =============================================================================
-- Evaluate and optimize custom AI functions: baseline and custom function
-- Scores a built-in AI_CLASSIFY call, creates a deliberately naive custom AI function
-- (small model, no routing rules in the prompt), and scores it on the same dataset.
-- EXECUTE EXPERIMENT runs asynchronously; check the runs with the queries at the end.
-- =============================================================================

SET ROLE_NAME = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_ROLE';
SET WH        = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_WH';
SET SCHEMA_FQ = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS.TRIAGE';

USE ROLE IDENTIFIER($ROLE_NAME);
USE WAREHOUSE IDENTIFIER($WH);
USE SCHEMA IDENTIFIER($SCHEMA_FQ);

-- 1. Built-in baseline: AI_CLASSIFY with the five queue names.
SELECT TICKET_TEXT, CATEGORY AS EXPECTED,
       AI_CLASSIFY(TICKET_TEXT, ['BILLING','TECHNICAL','ACCOUNT_ACCESS','FEATURE_REQUEST','CANCELLATION']):labels[0]::VARCHAR AS PREDICTED
FROM SUPPORT_TICKETS ORDER BY TICKET_ID DESC LIMIT 10;

CREATE OR REPLACE EXPERIMENT EVAL_BUILTIN_CLASSIFY
  TYPE = 'AI_FUNCTION_EVALUATION'
  FROM SPECIFICATION $$
    query_text: AI_CLASSIFY(TICKET_TEXT, ['BILLING','TECHNICAL','ACCOUNT_ACCESS','FEATURE_REQUEST','CANCELLATION']):labels[0]::VARCHAR
    metrics:
      - name: exact_match
    dataset:
      name: COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS.TRIAGE.TICKETS_DS
      version: v1
      ground_truth: CATEGORY
    evaluation:
      num_eval_runs: 1
  $$;
EXECUTE EXPERIMENT EVAL_BUILTIN_CLASSIFY;

-- 2. Custom AI function: a small, cheap model and a prompt with no business rules.
-- The optimizer rewrites the body (prompt and model) and keeps this signature and return type.
CREATE OR REPLACE AI FUNCTION TRIAGE_TICKET(TICKET_TEXT VARCHAR)
RETURNS VARCHAR
COMMENT = 'Route a support ticket to a queue'
AS
$$
  AI_COMPLETE(
    model => 'llama3.1-8b',
    messages => ARRAY_CONSTRUCT(
      OBJECT_CONSTRUCT('role', 'system', 'content', 'You are a customer support triage assistant for a SaaS company. Classify the support ticket into exactly one category: BILLING, TECHNICAL, ACCOUNT_ACCESS, FEATURE_REQUEST, or CANCELLATION.'),
      OBJECT_CONSTRUCT('role', 'user', 'content', 'Ticket: ' || TICKET_TEXT)
    ),
    response_format => PARSE_JSON('{
      "type": "json",
      "schema": {"type": "object",
                 "properties": {"category": {"type": "string", "description": "One of BILLING, TECHNICAL, ACCOUNT_ACCESS, FEATURE_REQUEST, CANCELLATION"}},
                 "required": ["category"], "additionalProperties": false}}')
  ):category::VARCHAR
$$;

SELECT TICKET_TEXT, CATEGORY AS EXPECTED, TRIAGE_TICKET(TICKET_TEXT) AS PREDICTED
FROM SUPPORT_TICKETS ORDER BY TICKET_ID DESC LIMIT 10;

-- 3. Evaluate the custom function on the same dataset version.
CREATE OR REPLACE EXPERIMENT EVAL_TRIAGE_CUSTOM_V1
  TYPE = 'AI_FUNCTION_EVALUATION'
  FROM SPECIFICATION $$
    query_text: COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS.TRIAGE.TRIAGE_TICKET(TICKET_TEXT)
    metrics:
      - name: exact_match
    dataset:
      name: COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS.TRIAGE.TICKETS_DS
      version: v1
      ground_truth: CATEGORY
    evaluation:
      num_eval_runs: 1
  $$;
EXECUTE EXPERIMENT EVAL_TRIAGE_CUSTOM_V1;

-- 4. Check status. Rerun until both runs show FINISHED (usually one to three minutes).
-- Scores are in the run metadata under metrics.
SHOW RUNS IN EXPERIMENT EVAL_BUILTIN_CLASSIFY;
SELECT 'EVAL_BUILTIN_CLASSIFY' AS EXPERIMENT, "name" AS RUN,
       PARSE_JSON("metadata"):status::VARCHAR AS STATUS,
       PARSE_JSON("metadata"):metrics AS METRICS
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()));

SHOW RUNS IN EXPERIMENT EVAL_TRIAGE_CUSTOM_V1;
SELECT 'EVAL_TRIAGE_CUSTOM_V1' AS EXPERIMENT, "name" AS RUN,
       PARSE_JSON("metadata"):status::VARCHAR AS STATUS,
       PARSE_JSON("metadata"):metrics AS METRICS
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()));
```

### `sql/03_optimize.sql`

Copy code

```
-- =============================================================================
-- Evaluate and optimize custom AI functions: optimize
-- Runs an AI_FUNCTION_OPTIMIZATION experiment on TRIAGE_TICKET. The optimizer rewrites the
-- function body for each candidate model and records quality and cost per candidate.
-- The original function is not modified. Runs asynchronously, typically 5 to 10 minutes.
-- =============================================================================

SET ROLE_NAME = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_ROLE';
SET WH        = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_WH';
SET SCHEMA_FQ = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS.TRIAGE';

USE ROLE IDENTIFIER($ROLE_NAME);
USE WAREHOUSE IDENTIFIER($WH);
USE SCHEMA IDENTIFIER($SCHEMA_FQ);

-- ultra-light is a small search that fits a first run. Use light, medium, or heavy for real work.
-- Candidate and reflection models must be available in your region (see Prerequisites).
CREATE OR REPLACE EXPERIMENT OPT_TRIAGE
  TYPE = 'AI_FUNCTION_OPTIMIZATION'
  FROM SPECIFICATION $$
    function:
      function_name: "COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS.TRIAGE.TRIAGE_TICKET(VARCHAR)"
    metrics:
      - name: exact_match
    dataset:
      name: COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS.TRIAGE.TICKETS_DS
      version: v1
      column_mapping:
        argument_mapping:
          TICKET_TEXT: TICKET_TEXT
        ground_truth: CATEGORY
    optimization:
      models: [llama3.1-8b, claude-haiku-4-5, openai-gpt-5.1]
      reflection_model: claude-opus-4-7
      strategy: quality_first
      budget: ultra-light
  $$;
EXECUTE EXPERIMENT OPT_TRIAGE;

-- Monitor. Runs are SEED (the original function) and ITER_1..N (candidates).
-- Rerun until every run is FINISHED.
--   val_score              exact-match accuracy on the validation split
--   cost_compared_to_seed  relative cost (1.0 = the seed function)
--   is_frontier            1 if the run is on the quality and cost frontier
SHOW RUNS IN EXPERIMENT OPT_TRIAGE;
SELECT "name" AS RUN,
       PARSE_JSON("metadata"):status::VARCHAR AS STATUS,
       PARSE_JSON("metadata"):metrics:val_score:value::FLOAT AS VAL_SCORE,
       PARSE_JSON("metadata"):metrics:cost_compared_to_seed:value::FLOAT AS COST_VS_SEED,
       PARSE_JSON("metadata"):metrics:is_frontier:value::INT AS IS_FRONTIER
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()))
ORDER BY VAL_SCORE DESC NULLS LAST;
```

### `sql/04_deploy_and_compare.sql`

Copy code

```
-- =============================================================================
-- Evaluate and optimize custom AI functions: deploy and compare
-- Creates TRIAGE_TICKET_V2 from the best finished optimization run, scores it on the same
-- dataset, and compares all three evaluations. The seed function stays in place for A/B tests.
-- Run this after every run in OPT_TRIAGE shows FINISHED (see 03_optimize.sql).
-- =============================================================================

SET ROLE_NAME = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_ROLE';
SET WH        = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_WH';
SET SCHEMA_FQ = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS.TRIAGE';

USE ROLE IDENTIFIER($ROLE_NAME);
USE WAREHOUSE IDENTIFIER($WH);
USE SCHEMA IDENTIFIER($SCHEMA_FQ);

-- 1. Pick the winner: the highest val_score among finished ITER_<N> candidates whose cost is
-- within max_cost (50x the seed by default) of the seed function. Lower it to favor cheaper
-- candidates, which trades some quality for cost. The run name comes from SHOW RUNS, and the RLIKE filter keeps SEED (the original
-- function) out of the dynamic statement.
EXECUTE IMMEDIATE $$
DECLARE
  best_run VARCHAR;
  max_cost FLOAT DEFAULT 50.0;
BEGIN
  SHOW RUNS IN EXPERIMENT OPT_TRIAGE;
  SELECT "name" INTO :best_run
  FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()))
  WHERE PARSE_JSON("metadata"):status::VARCHAR = 'FINISHED'
    AND "name" RLIKE 'ITER_[0-9]+'
    AND PARSE_JSON("metadata"):metrics:val_score:value IS NOT NULL
    AND PARSE_JSON("metadata"):metrics:cost_compared_to_seed:value::FLOAT <= :max_cost
  ORDER BY PARSE_JSON("metadata"):metrics:val_score:value::FLOAT DESC NULLS LAST,
           PARSE_JSON("metadata"):metrics:cost_compared_to_seed:value::FLOAT ASC NULLS LAST
  LIMIT 1;
  IF (:best_run IS NULL) THEN
    RETURN 'No finished ITER_<N> run within the cost ceiling. Raise max_cost or rerun 03_optimize.sql.';
  END IF;
  EXECUTE IMMEDIATE
    'CREATE OR REPLACE AI FUNCTION TRIAGE_TICKET_V2(TICKET_TEXT VARCHAR) RETURNS VARCHAR '
    || 'FROM EXPERIMENT OPT_TRIAGE RUN ' || :best_run;
  RETURN 'Created TRIAGE_TICKET_V2 from run ' || :best_run;
END;
$$;

-- The optimized body and model, read back from the new function.
SELECT FUNCTION_NAME, FUNCTION_DEFINITION
FROM INFORMATION_SCHEMA.FUNCTIONS
WHERE FUNCTION_SCHEMA = 'TRIAGE' AND FUNCTION_NAME = 'TRIAGE_TICKET_V2';

-- 2. Evaluate V2 on the same dataset version.
CREATE OR REPLACE EXPERIMENT EVAL_TRIAGE_V2
  TYPE = 'AI_FUNCTION_EVALUATION'
  FROM SPECIFICATION $$
    query_text: COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS.TRIAGE.TRIAGE_TICKET_V2(TICKET_TEXT)
    metrics:
      - name: exact_match
    dataset:
      name: COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS.TRIAGE.TICKETS_DS
      version: v1
      ground_truth: CATEGORY
    evaluation:
      num_eval_runs: 1
  $$;
EXECUTE EXPERIMENT EVAL_TRIAGE_V2;

-- 3. Compare. The V2 run takes a minute or two to appear: rerun this block until all three
-- experiments show FINISHED.
EXECUTE IMMEDIATE $$
DECLARE
  res RESULTSET;
BEGIN
  CREATE OR REPLACE TEMPORARY TABLE EVAL_SCORES (
    EXPERIMENT VARCHAR, RUN VARCHAR, STATUS VARCHAR, EXACT_MATCH FLOAT
  );

  SHOW RUNS IN EXPERIMENT EVAL_BUILTIN_CLASSIFY;
  INSERT INTO EVAL_SCORES
    SELECT 'EVAL_BUILTIN_CLASSIFY', "name", PARSE_JSON("metadata"):status::VARCHAR,
           PARSE_JSON("metadata"):metrics:score:value::FLOAT
    FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()));

  SHOW RUNS IN EXPERIMENT EVAL_TRIAGE_CUSTOM_V1;
  INSERT INTO EVAL_SCORES
    SELECT 'EVAL_TRIAGE_CUSTOM_V1', "name", PARSE_JSON("metadata"):status::VARCHAR,
           PARSE_JSON("metadata"):metrics:score:value::FLOAT
    FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()));

  SHOW RUNS IN EXPERIMENT EVAL_TRIAGE_V2;
  INSERT INTO EVAL_SCORES
    SELECT 'EVAL_TRIAGE_V2', "name", PARSE_JSON("metadata"):status::VARCHAR,
           PARSE_JSON("metadata"):metrics:score:value::FLOAT
    FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()));

  res := (SELECT * FROM EVAL_SCORES ORDER BY EXACT_MATCH DESC NULLS LAST);
  RETURN TABLE(res);
END;
$$;
```

### `sql/99_teardown.sql`

Copy code

```
-- =============================================================================
-- Evaluate and optimize custom AI functions: teardown
-- Drops everything the recipe created, and nothing it did not. Setup makes no account-level
-- setting changes, so there is nothing to restore. Dropping the database removes the
-- tables, dataset, functions, and experiments in it.
-- =============================================================================

-- The same SET values as setup, never separate literals.
SET DB        = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS';
SET WH        = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_WH';
SET ROLE_NAME = 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_ROLE';

USE ROLE ACCOUNTADMIN;

DROP DATABASE IF EXISTS IDENTIFIER($DB);
DROP WAREHOUSE IF EXISTS IDENTIFIER($WH);
DROP ROLE IF EXISTS IDENTIFIER($ROLE_NAME);

-- Confirm nothing is left.
SHOW DATABASES LIKE 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS%';
SHOW WAREHOUSES LIKE 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS%';
SHOW ROLES LIKE 'COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS%';
```
