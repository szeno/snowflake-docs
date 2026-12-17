# Dec 9, 2026: Openflow deployment tagging and tag-based budgets (*General availability*)

You can now set object tags on gen 2 Openflow deployments and add those tagged deployments to a
custom budget. Use `CREATE OPENFLOW DEPLOYMENT ... WITH TAG` or
`ALTER OPENFLOW DEPLOYMENT ... SET TAG` to apply a tag, then add the tag to a custom budget so the
budget monitors Openflow compute usage for the deployment.

Setting tags on Openflow runtimes or connectors isn’t supported.

For an end-to-end example, see
[Track a gen 2 deployment with a tag and a custom budget](/user-guide/data-integration/openflow/cost-spcs#label-openflow-spcs-cost-tag-budget).
For more information, see [ALTER OPENFLOW DEPLOYMENT](/sql-reference/sql/alter-openflow-deployment),
[Introduction to object tagging](/user-guide/object-tagging/introduction), and [Monitor credit usage with budgets](/user-guide/budgets).
