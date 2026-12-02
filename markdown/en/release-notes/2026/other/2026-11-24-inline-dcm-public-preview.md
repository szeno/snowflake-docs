# Nov 24, 2026: Inline DCM (*Preview*)

With this preview release, you can plan or deploy [Snowflake DCM](/user-guide/dcm-projects/dcm-projects-overview) definitions inline in a SQL statement, without a DCM Project object.

`EXECUTE DCM ... PLAN` and `EXECUTE DCM ... DEPLOY` compile, sort, and run `DEFINE`, `GRANT`, and `ATTACH` statements written in a `BEGIN ... END` block. This form, called inline DCM, doesn’t require a manifest file or deployment artifacts. `PLAN` validates the definitions against the account and returns a JSON changeset, without applying the changes. Each statement and its changeset remain in query history.

For more information, see [Inline DCM](/user-guide/dcm-projects/dcm-projects-inline) and [EXECUTE DCM](/sql-reference/sql/execute-dcm).
