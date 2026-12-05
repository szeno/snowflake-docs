# Dec 4, 2026: Faster SCD Type 2 pipelines with Dynamic Tables

For supported definitions using top-level LEAD or LAG window functions, Dynamic Tables incremental refresh now reuses
stored values to reduce refresh work.

This can speed up slowly changing dimension (SCD) Type 2 pipelines, which preserve changes to customer, product, or other
records over time for historical reporting.

For more information, see
[Benefit from top-level LEAD and LAG](/user-guide/dynamic-tables/refresh-optimization#label-dynamic-tables-refresh-optimization-top-level-lead-lag).
