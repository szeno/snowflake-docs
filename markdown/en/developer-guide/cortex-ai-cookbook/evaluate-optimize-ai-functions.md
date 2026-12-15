# Evaluate and optimize custom AI functions with experiments

Score a built-in AI call and a custom AI function on a labeled dataset, optimize the custom function’s prompt and model, then deploy and compare the winner.

|  |  |
| --- | --- |
| Stage | Evaluate, Build |
| Topics | Cortex AI Functions |
| Status | GA |
| Time to complete | 30min |
| Edition | Any edition with Cortex AI functions |
| Regions | Regions where AI\_CLASSIFY and the candidate and reflection models are served, or cross-region inference enabled |
| Privileges | ACCOUNTADMIN for [sql/01\_setup.sql](/developer-guide/cortex-ai-cookbook/evaluate-optimize-ai-functions/code#label-cookbook-evaluate-optimize-ai-functions-sql-01-setup-sql) and [sql/99\_teardown.sql](/developer-guide/cortex-ai-cookbook/evaluate-optimize-ai-functions/code#label-cookbook-evaluate-optimize-ai-functions-sql-99-teardown-sql); 02 to 04 run as COOKBOOK\_EVALUATE\_OPTIMIZE\_AI\_FUNCTIONS\_ROLE |
| Related skills | `cortex-ai-function-studio` (bundled with Cortex Code) |
| Last verified | 2026-12-02 |
| Authors | Anthony Melatti |
| Code | [View all files](/developer-guide/cortex-ai-cookbook/evaluate-optimize-ai-functions/code) or download [evaluate-optimize-ai-functions.zip](/static/samples/cortex-ai-cookbook/evaluate-optimize-ai-functions.zip), which includes this page as `README.md`. Teardown: [sql/99\_teardown.sql](/developer-guide/cortex-ai-cookbook/evaluate-optimize-ai-functions/code#label-cookbook-evaluate-optimize-ai-functions-sql-99-teardown-sql) |

Expand

Show lessSee more

This recipe is a reference implementation: review the code and adapt it to your environment before production use.

## When to use this

- You have a custom AI function (a prompt wrapped in `AI_COMPLETE`) and want a number for its accuracy before and after a change.
- You want to compare a cheaper model with a more capable one on the same labeled data, with a cost ratio for each candidate.
- You want to promote an optimized prompt into a reusable function that downstream queries call by name.

When not to use it:

- You have no labeled examples. Evaluation and optimization score against ground truth. Create a small labeled set first.
- Your function calls `AI_COMPLETE` more than once. Optimization supports exactly one `AI_COMPLETE` call per function.
- You need a judge that is not in the experiment metric list. Use a custom metric UDF (see the AI function evaluation reference) or a separate evaluation harness.

## How it works

[![Diagram: How it works](/static/images/cortex-ai-cookbook/evaluate-optimize-ai-functions/diagram-5371ca1d.svg)](/static/images/cortex-ai-cookbook/evaluate-optimize-ai-functions/diagram-5371ca1d.svg)

- **Dataset version.** Experiments read an immutable, versioned `SNOWFLAKE.ML.DATASET` (here `TICKETS_DS`, version `v1`), not a table. Rebuild the dataset as a new version when the labels change, and keep the version name in the spec so runs stay comparable.
- **Custom AI function.** `CREATE AI FUNCTION` packages a single `AI_COMPLETE` call behind a stable SQL signature. The optimizer rewrites the body (prompt, model, and any pre- or post-processing) but keeps the signature and return type, so callers do not change.
- **Experiments.** `AI_FUNCTION_EVALUATION` scores one expression with one metric. `AI_FUNCTION_OPTIMIZATION` searches for better implementations of a function, one search per candidate model, and records quality (`val_score`) and cost (`cost_compared_to_seed`) for every candidate. Both run asynchronously on serverless compute.
- **Promotion.** `CREATE AI FUNCTION ... FROM EXPERIMENT <exp> RUN <run>` materializes a chosen optimization run as a new function. The seed function stays in place, so you can run both side by side.
- **Security model.** `01_setup.sql` creates the account objects with `ACCOUNTADMIN`. Everything else runs as `COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_ROLE`, which holds the `SNOWFLAKE.CORTEX_USER` database role and owns only the recipe database. The recipe grants nothing to `PUBLIC` and creates no users, network rules, or integrations.

## Prerequisites

| Requirement | Notes |
| --- | --- |
| Cortex AI functions, including `CREATE AI FUNCTION` and `CREATE EXPERIMENT` | Available in any edition that includes Cortex AI functions. |
| Models in your region | The recipe uses `llama3.1-8b`, `claude-haiku-4-5`, and `openai-gpt-5.1` as candidates, and `claude-opus-4-7` as the reflection model. A model that is not served in your region fails the experiment. Enable cross-region inference with `ALTER ACCOUNT SET CORTEX_ENABLED_CROSS_REGION = 'ANY_REGION'` (an admin step, not run by this recipe), or edit the model lists in `03_optimize.sql`. |
| `ACCOUNTADMIN` | Only for the account statements in `01_setup.sql` (role, warehouse, database, and grants) and for `99_teardown.sql`. |
| Warehouse | The recipe creates an XSMALL `COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_WH`. Experiments run on serverless compute, so the warehouse only runs the setup and the `SELECT` queries. |

Expand

Show lessSee more

## Quickstart

Run the scripts in order in one session (Snowsight worksheet, or `snow sql -f <file>`):

1. [sql/01\_setup.sql](/developer-guide/cortex-ai-cookbook/evaluate-optimize-ai-functions/code#label-cookbook-evaluate-optimize-ai-functions-sql-01-setup-sql): creates the recipe role, warehouse, database, a 40-row synthetic ticket table, and dataset version `v1`.
2. [sql/02\_baseline\_and\_custom\_function.sql](/developer-guide/cortex-ai-cookbook/evaluate-optimize-ai-functions/code#label-cookbook-evaluate-optimize-ai-functions-sql-02-baseline-and-custom-function-sql): scores the built-in `AI_CLASSIFY` call, creates the naive `TRIAGE_TICKET` function, and scores it on the same dataset.
3. [sql/03\_optimize.sql](/developer-guide/cortex-ai-cookbook/evaluate-optimize-ai-functions/code#label-cookbook-evaluate-optimize-ai-functions-sql-03-optimize-sql): starts the `AI_FUNCTION_OPTIMIZATION` experiment `OPT_TRIAGE`. It runs for several minutes.
4. [sql/04\_deploy\_and\_compare.sql](/developer-guide/cortex-ai-cookbook/evaluate-optimize-ai-functions/code#label-cookbook-evaluate-optimize-ai-functions-sql-04-deploy-and-compare-sql): after every `OPT_TRIAGE` run is `FINISHED`, creates `TRIAGE_TICKET_V2` from the best candidate, scores it, and compares all three evaluations.
5. Run the queries in [Verify](#verify).
6. [sql/99\_teardown.sql](/developer-guide/cortex-ai-cookbook/evaluate-optimize-ai-functions/code#label-cookbook-evaluate-optimize-ai-functions-sql-99-teardown-sql) when you are done.

## Walkthrough

### 1. Build a versioned dataset

Experiments need a `SNOWFLAKE.ML.DATASET` version, so `01_setup.sql` wraps the labeled table in a dataset and adds version `v1`. Version names are case-sensitive.

Copy code

```
CREATE OR REPLACE DATASET TICKETS_DS;
ALTER DATASET TICKETS_DS ADD VERSION 'v1' FROM (SELECT TICKET_TEXT, CATEGORY FROM SUPPORT_TICKETS);
```

The 40 tickets are fictional. Some are deliberately hard: they mention billing or cancellation but belong in another queue, so a naive prompt misroutes them.

### 2. Score a built-in function

`02_baseline_and_custom_function.sql` evaluates `AI_CLASSIFY` with the same labels the custom function will use. The experiment’s `query_text` is any SQL expression over the dataset columns, and the metric is `exact_match`.

Copy code

```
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
  $$;
EXECUTE EXPERIMENT EVAL_BUILTIN_CLASSIFY;
```

### 3. Create the custom function

The custom function is deliberately simple: a small model and a prompt with no routing rules. It is the seed that the optimizer starts from.

Copy code

```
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
    response_format => PARSE_JSON('{ ... structured JSON schema with one "category" property ... }')
  ):category::VARCHAR
$$;
```

The full `response_format` schema is in the script. Its `category` property is what the function returns.

### 4. Optimize

`03_optimize.sql` tells the optimizer which function to improve, which dataset and label to score against, which models to try, and how much search effort to spend:

Copy code

```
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
```

The run produces a `SEED` run (the original function) and `ITER_<N>` candidates. `ultra-light` is a small search that fits a first run. Use `light`, `medium`, or `heavy` for real work.

### 5. Deploy the winner and compare

`04_deploy_and_compare.sql` reads the runs with `SHOW RUNS`, chooses the highest `val_score` among finished `ITER_<N>` candidates whose `cost_compared_to_seed` is at most `max_cost` (50 by default), and materializes it:

Copy code

```
CREATE OR REPLACE AI FUNCTION TRIAGE_TICKET_V2(TICKET_TEXT VARCHAR)
  RETURNS VARCHAR
  FROM EXPERIMENT OPT_TRIAGE RUN <best_run>;
```

The script then evaluates `TRIAGE_TICKET_V2` on the same dataset version and compares the scores. Change `max_cost` to favor cheaper candidates.

## Verify

Run these as `COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_ROLE` after `04_deploy_and_compare.sql` finishes and all three evaluations are `FINISHED`. Each check tests the outcome: a score, a status, or a function that returns the expected values.

Copy code

```
USE ROLE COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_ROLE;
USE WAREHOUSE COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_WH;
USE SCHEMA COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS.TRIAGE;

-- All evaluations finished, with a quality score on each.
SHOW RUNS IN EXPERIMENT EVAL_BUILTIN_CLASSIFY;
SHOW RUNS IN EXPERIMENT EVAL_TRIAGE_CUSTOM_V1;
SHOW RUNS IN EXPERIMENT EVAL_TRIAGE_V2;

-- Both functions, run over the labeled tickets: how many match the ground-truth category?
SELECT COUNT_IF(TRIAGE_TICKET(TICKET_TEXT) = CATEGORY)    AS V1_CORRECT,
       COUNT_IF(TRIAGE_TICKET_V2(TICKET_TEXT) = CATEGORY) AS V2_CORRECT,
       COUNT(*)                                           AS TOTAL
FROM SUPPORT_TICKETS;
```

Expected, approximately (AI output varies between runs):

- `EVAL_BUILTIN_CLASSIFY` and `EVAL_TRIAGE_CUSTOM_V1`: `score` near 0.925, status `FINISHED`.
- `EVAL_TRIAGE_V2`: `score` near 0.975, status `FINISHED`. The optimized function should score at or above the naive function.
- `OPT_TRIAGE` `SEED` run: `val_score` near 0.95 with `cost_compared_to_seed` of 1.0.
- `OPT_TRIAGE` `ITER_<N>` candidate chosen by `04`: `cost_compared_to_seed` at or below `max_cost`.
- Label match query: `TOTAL` is 40, `V1_CORRECT` is about 37, and `V2_CORRECT` is about 39 to 40 (near 0.975 to 1.0). `V2_CORRECT` should be at least `V1_CORRECT`.

Check that the optimized function does not cost more than you accept: `cost_compared_to_seed` above 1.0 means the candidate is more expensive than the seed.

## Gotchas

| Symptom | Cause | Fix |
| --- | --- | --- |
| `SHOW RUNS` returns “No data” right after `EXECUTE EXPERIMENT` | Experiments run asynchronously. The first run takes a few seconds to appear. | Rerun the status query until the run shows `FINISHED`. |
| `04` reports “No finished ITER\_<N> run within the cost ceiling” | Every candidate costs more than `max_cost` times the seed, or no candidate has finished. | Wait for `03`’s runs to finish, or raise `max_cost`. |
| The optimizer’s best candidate costs many times the seed | With `strategy: quality_first`, the optimizer ranks by quality and does not weigh cost, so the candidate with the top `val_score` can cost many times the seed. | Read `cost_compared_to_seed` next to `val_score`. Use `strategy: balanced` or `cost_first`, or lower `max_cost`. |
| `OPT_TRIAGE` fails for a model | The model is not served in your region, or your account is not authorized for it. | Remove the model from `optimization.models`, or enable cross-region inference (an admin step). |
| `CREATE EXPERIMENT` rejects the spec | A key is misspelled or unsupported. Specs are validated at creation. | Check the key names against the `AI_FUNCTION_OPTIMIZATION` reference. |
| `CREATE AI FUNCTION ... FROM EXPERIMENT` fails with a signature error | The declared signature and return type must match the optimized function. | Use the same argument list and `RETURNS VARCHAR` as the seed. |

Expand

Show lessSee more

## Teardown

`sql/99_teardown.sql` runs as `ACCOUNTADMIN`. It drops the recipe database (which holds the tables, dataset, functions, and experiments), the warehouse, and the role, then lists anything left with the `COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS` prefix. Setup changes no account-level settings, so teardown restores nothing else.

Copy code

```
-- sql/99_teardown.sql
DROP DATABASE IF EXISTS COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS;
DROP WAREHOUSE IF EXISTS COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_WH;
DROP ROLE IF EXISTS COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS_ROLE;
```

## Adapt this recipe

Keep these, so a customized version keeps the recipe’s security model:

- Least privilege: `ACCOUNTADMIN` only for the scripts listed under Privileges; everything else runs as the recipe’s own role.
- No grants to `PUBLIC`.
- Credentials: this recipe needs no keys, tokens, or secrets. If you add a step that does, create it yourself in a separate terminal.
- Dynamic SQL: `04` builds one statement from a run name it read from `SHOW RUNS`, filtered to `ITER_<N>` names. Keep that filter if you change the code.

Change these to fit your use case:

- Data: replace the synthetic tickets with your labeled table. Rebuild the dataset as a new version and update the `version` in every spec. Stay within the dataset size limit.
- Labels and signature: keep the argument list and `RETURNS` type stable, because the optimizer preserves them.
- Models and budget: pick candidates that your region serves, and move to `light` or `medium` for a real search.
- Cost ceiling: set `max_cost` for the trade-off you accept.

To have a coding agent adapt it:

```
Adapt the evaluate-optimize-ai-functions recipe in evaluate-optimize-ai-functions/ to <describe your use case>.
Read README.md first. Keep everything the "Adapt this recipe" section says to keep.
Change only names, data, and models, and the cost ceiling.
Show me each changed file before you run anything, then run the recipe's Verify steps.
```

## Run it with a coding agent

```
Install or enable these Cortex Code skills before you start, and use them for the sub-tasks they cover:
cortex-ai-function-studio (custom AI function creation, evaluation, and optimization).

Run the recipe in evaluate-optimize-ai-functions/ on my current Snowflake connection.
1. Confirm the target with SELECT CURRENT_ACCOUNT(), CURRENT_REGION(), CURRENT_ROLE() and show me before continuing.
2. sql/01_setup.sql makes account-level changes as ACCOUNTADMIN: a role, a warehouse, a database, and grants of the role and SNOWFLAKE.CORTEX_USER. Show me those statements and wait for my confirmation.
3. Run sql/01_setup.sql through sql/04_deploy_and_compare.sql in order. Do not rename objects. Stop on the first error. Wait for the optimization runs to finish before running sql/04.
4. Run every Verify query from the README and report the actual values.
5. When I say so, run sql/99_teardown.sql, then confirm nothing named COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS% remains. Only drop objects named COOKBOOK_EVALUATE_OPTIMIZE_AI_FUNCTIONS*.
```

## Related skills

- `cortex-ai-function-studio` (bundled): the guided workflow for creating, evaluating, and optimizing custom AI functions, which this recipe follows.

## References

- [AI function evaluation](/sql-reference/functions/ai_function_evaluation)
- [Optimize an AI function (AI\_FUNCTION\_OPTIMIZATION)](/sql-reference/functions/ai_function_optimization)
- [CREATE AI FUNCTION](/sql-reference/sql/create-ai-function)
- [CREATE EXPERIMENT](/sql-reference/sql/create-experiment)
- [CREATE DATASET](/sql-reference/sql/create-dataset)
- [AI\_CLASSIFY](/sql-reference/functions/ai_classify)
