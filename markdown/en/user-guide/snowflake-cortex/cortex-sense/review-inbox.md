# Review the Inbox and resolve conflicts

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Use the Inbox to review submitted feedback and conflicting definitions detected by Cortex Sense. A role with `MODIFY` on Cortex Sense can approve feedback. Only the Cortex Sense object owner can resolve conflicting definitions. If you want to submit your own feedback, use [Give feedback to Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/give-feedback).

The Inbox automatically surfaces conflicting definitions, not knowledge gaps. If an answer reveals missing knowledge, [submit feedback](/user-guide/snowflake-cortex/cortex-sense/give-feedback), [add the definition at its source](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-change-a-definition), or [add the relevant source to scope](/user-guide/snowflake-cortex/cortex-sense/scope-and-build#label-cortex-sense-change-scope).

![Illustrative CoCo CLI Inbox interaction in which an owner reviews a conflict between Power BI and a semantic view over the NRR definition and adds a Sense rule to resolve it.](/static/images/user-guide/cortex-sense/conflicts-and-corrections.webp)

An illustrative example of reviewing a conflict in the CoCo CLI Inbox.

## Review the Inbox

Select Cortex Sense in Snowflake CoCo. Use a role with `MODIFY` to approve submitted feedback, or the owner role to resolve conflicting definitions.

- **CLI or Desktop:** open `/sense`, select the Cortex Sense object, and choose **Inbox**.
- **Snowsight:** open `/context-builder`, identify the Cortex Sense object, and ask to review its Inbox items.

CLI controls

Press `1` for **Pending** items or `2` for **Resolved** items, use the arrow keys to select an item, and press Enter to open it. On a feedback item, press `A` to approve it, `E` to edit it, or `X` to reject pending feedback or remove accepted feedback. On a conflict, choose **Accept** to keep what Cortex Sense did, a source fix, **Write your own** to add a Sense rule, or **Dismiss**, then press Enter.

Choose the task that matches the item:

- [Review submitted feedback](#label-cortex-sense-review-submitted-feedback) when feedback is submitted for review, including your own submissions.
- [Resolve conflicting definitions](#label-cortex-sense-resolve-conflicts) when sources disagree about a business term.

## Review submitted feedback

Use a role with `MODIFY` on Cortex Sense to approve submitted feedback. Submission always requires approval, even if the submitter already has `MODIFY`.

Review the original question, the proposed guidance, and the supporting source before accepting or rejecting feedback. For example, if a user says sales answers should use the curated orders table and exclude test accounts, check that guidance against the authoritative reporting guide before accepting it. The Inbox flags feedback that duplicates or conflicts with other feedback.

Accepted feedback affects answers without waiting for a rebuild. See [When feedback affects answers](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-when-feedback-affects-answers) for how feedback relates to source definitions, persistence, and evaluation gates.

## Resolve conflicting definitions

Compare the definitions and their sources to decide which meaning should apply to this Cortex Sense object. For example, two reports might use different treatments of returns when naming a metric “net sales.” Establish whether one definition is outdated or whether the reports serve different business purposes.

Fix the definition in the source that owns it, write a Sense rule that resolves the conflict, keep what Cortex Sense did, or dismiss the conflict. A source fix resolves the conflict at the next build that no longer finds it; see [refresh or rebuild](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date). Cortex Sense applies a Sense rule from the next build and leaves the original sources unchanged.

## Verify the result

Ask a question affected by the feedback or resolution, then [inspect its definition and supporting sources](/user-guide/snowflake-cortex/cortex-sense/inspect-citations). Confirm that the answer uses the intended meaning. Keep important cases in your [evaluation set](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality).

## Related guides

- [Give feedback to Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/give-feedback)
- [Manage access and ownership](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership)
