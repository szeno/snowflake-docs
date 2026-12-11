# Dec 10, 2026: Inverse functions for UDFs and external functions (*General availability*)

With this release, we are pleased to announce the general availability of inverse functions for user-defined functions (UDFs) and
external functions. You can use the [ALTER FUNCTION](/sql-reference/sql/alter-function) command to associate an inverse function with a
function, for example a detokenization or decryption function. When you specify the RELY option, the query optimizer can rewrite
predicates such as `detok_fn(col) = 'literal'` to `col = tok_fn('literal')`. This rewrite allows Snowflake to prune micro-partitions
and to reduce the number of calls to the original function, including calls to an external function.

For more information, see the following topics:

- [Declaring an inverse function for query optimization](/developer-guide/udf/udf-overview#label-udf-inverse-function)
- [ALTER FUNCTION](/sql-reference/sql/alter-function)
- [External functions best practices](/sql-reference/external-functions-best-practices)
