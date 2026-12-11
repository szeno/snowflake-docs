# Give feedback to Cortex Sense

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Use feedback to steer how Cortex Sense answers questions, such as which table to use for a kind of question or which rows to exclude. To change what a business term means, edit its definition at its source instead; see [Change what a term means](#label-cortex-sense-change-a-definition). Use `/context-builder` in Snowflake CoCo to give feedback.

## Choose what needs to change

Inferred context can be wrong even when an answer sounds confident. Use feedback when the Cortex Sense object uses the wrong table, misses a filter or caveat, or needs operational knowledge it can’t find in its sources. If the problem is what a term means, [change the definition](#label-cortex-sense-change-a-definition) instead. If you’re still diagnosing an answer, [inspect its citations and supporting sources](/user-guide/snowflake-cortex/cortex-sense/inspect-citations#label-cortex-sense-missing-or-conflicting-support) first. Missing sources, changed source information, and permissions have their own fixes.

## Choose whether to record or submit feedback

Cortex Sense supports two feedback actions:

- **Record feedback:** Requires `MODIFY` on Cortex Sense. Feedback takes effect automatically after it passes duplicate and conflict checks.
- **Submit feedback:** Available to anyone who can use Cortex Sense. Feedback goes to the review queue and doesn’t affect answers until someone with `MODIFY` approves it, even if the submitter already has `MODIFY`.

If you have `MODIFY` and want to review a submission, use [Review the Inbox and resolve conflicts](/user-guide/snowflake-cortex/cortex-sense/review-inbox#label-cortex-sense-review-submitted-feedback).

## Give feedback through CoCo

Open `/context-builder` in CoCo CLI, Desktop, or Snowsight, and identify the Cortex Sense object you want to improve. Specify whether you want to record the feedback or submit it for review, using the [action guidance](#label-cortex-sense-feedback-actions). Describe the original question, what went wrong, and what should happen instead, and include the guide or source reference that supports it.

For example, suppose an answer about net sales used a staging table that includes test accounts. Your feedback could explain:

```
For the sales Cortex Sense object, the answer to "What were net sales last quarter?"
used STAGING.ORDERS. For sales questions, use the curated SALES.ORDERS table
and exclude test accounts, as described in the Sales reporting guide.
```

Be specific about the questions the guidance applies to so it helps future questions as well as the answer that revealed it. You can also supply operational knowledge that isn’t in the sources, such as when a table is expected to refresh.

Cortex Agents can’t submit feedback to the Cortex Sense Inbox. If you found the problem through an agent, give feedback through `/context-builder` in CoCo.

## When feedback affects answers

Accepted feedback applies at query time without a rebuild. It takes effect in CoCo and agent answers immediately and isn’t gated by evaluation, even while a rebuilt Cortex Sense object awaits publication. Accepted feedback stays in effect after later rebuilds.

Accepted feedback steers how Cortex Sense answers, such as which table to prefer or which rows to exclude. It can override approved Business Ontology definitions, while leaving the original sources unchanged. The [Cortex Sense Inbox](/user-guide/snowflake-cortex/cortex-sense/review-inbox#label-cortex-sense-review-submitted-feedback) flags duplicates and conflicts with other feedback.

## Verify the result

Once the feedback is accepted, ask the original question again and [check its definition, sources, and result](/user-guide/snowflake-cortex/cortex-sense/inspect-citations#label-cortex-sense-check-answer-again). For the sales example, confirm that the answer now uses the curated table and excludes test accounts.

If the answer is still wrong, check whether the feedback was accepted, whether it addresses the cause, and whether the question used the intended Cortex Sense object. See [A change isn’t reflected in answers](/user-guide/snowflake-cortex/cortex-sense/troubleshoot#label-cortex-sense-change-not-reflected).

Retain important fixes as [evaluation cases](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality) so you can check them again as the Cortex Sense object changes.

## Change what a term means

A definition, formula, synonym, or relationship belongs in the source that governs it, not in feedback. If you ask CoCo to record a new definition, it offers to draft the change in Business Ontology instead.

- **Cortex Sense object bound to an ontology domain:** edit the term in that domain and follow the ontology review and approval workflow. Live ontology changes can affect agent answers immediately, and the Cortex Sense object’s indexed copy updates on its next build. See [Inspect and shape knowledge with Business Ontology](/user-guide/snowflake-cortex/cortex-sense/business-ontology).
- **Definition from a semantic view or another source:** update the definition where it lives. The change reaches the Cortex Sense object through [refresh or rebuild](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date).
- **Cortex Sense object not bound to an ontology domain:** to govern a definition that no source owns, [bind the Cortex Sense object to a domain](/user-guide/snowflake-cortex/cortex-sense/business-ontology#label-cortex-sense-export-ontology) and author the term there.

If sources disagree about a definition, the Cortex Sense object owner resolves the conflict in the [Cortex Sense Inbox](/user-guide/snowflake-cortex/cortex-sense/review-inbox#label-cortex-sense-resolve-conflicts).

## Related guides

- [Review the Inbox and resolve conflicts](/user-guide/snowflake-cortex/cortex-sense/review-inbox)
- [Keep a Cortex Sense object up to date](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date)
