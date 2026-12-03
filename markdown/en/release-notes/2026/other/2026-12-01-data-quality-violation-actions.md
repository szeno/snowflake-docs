# Dec 1, 2026: Violation actions for data quality checks (*Preview*)

With this preview, you can automatically respond to data quality issues before they affect downstream results.

When a data quality check detects a violation, you can:

- **Protect downstream dynamic tables**: Skip their refreshes and retain their previous results while you correct the data. Refreshes
  resume automatically once the check passes. This action requires the DMF schedule to be `TRIGGER_ON_CHANGES`.
- **Trigger a task**: Start a remediation workflow, such as quarantining invalid rows, without building a separate process to poll for
  issues.

Get started by adding an `ON_VIOLATION_ACTION` to a data metric function (DMF) check. For a step-by-step example, see
[Skip downstream dynamic table refreshes when a data quality check fails](/user-guide/data-quality-skip-downstream-refresh).

This feature is available to accounts that are Enterprise Edition (or higher).

For more information, see [Trigger actions when a data quality check fails](/user-guide/data-quality-actions).
