# Dec 10, 2026: AI\_EXTRACT updates (*General availability*)

The AI\_EXTRACT accuracy improvements introduced in November in the [AI\_EXTRACT accuracy improvements (Preview)](/release-notes/2026/other/2026-11-20-ai-extract-accuracy) release note are now generally available.

AI\_EXTRACT now delivers a **17% relative improvement in average extraction accuracy** compared with the previous version in our internal evaluations. Extract fields, lists, and tables more accurately from complex documents, including **forms with checkboxes and handwriting, tables with empty cells, charts and graphs, and dense, multi-page tables**.

This release also includes:

- **8× higher document page limit:** Extract from documents with up to 1,000 pages, up from 125 pages.
- **More reliable multi-field extraction:** AI\_EXTRACT handles requests with many fields more robustly and returns one combined result.
- **`scale_factor` no longer needed:** AI\_EXTRACT delivers improved extraction quality without manual scaling adjustments. Existing calls continue to work unchanged; any `scale_factor` value is ignored.

With cross-region inference enabled, these improvements apply automatically, with **no SQL changes and no change in price.** Without cross-region inference, AI\_EXTRACT continues to use the previous version.

For more information, see [AI\_EXTRACT](/sql-reference/functions/ai_extract).
