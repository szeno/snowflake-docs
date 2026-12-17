# Adaptive RSS in CoCo (*Preview*)

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Adaptive RSS restricts CoCo’s SQL in the current chat without you choosing a
named Restricted Session Scope first. The chat starts with account-wide data
read, including usage of AI objects (the `SNOWFLAKE$DATA_READ_WITH_AI`
predefined scope). Reads your role can already perform run without extra SQL
prompts. Statements that need more than data read ask before they run, and the
chat’s scope grows only when you allow it.

## Benefits

- **No setup before you start.** You don’t have to predict which tables,
  schemas, or operations a task needs, or know the names of any scopes. Open a
  chat and start working. Discovery queries such as `SELECT`, `SHOW`, and
  `DESCRIBE` run without prompts.
- **Least privilege by default.** The chat starts on data read. Its scope grows
  only for statements that you allow, and only by the access that each
  statement needs.
- **Fewer approvals.** After you allow a statement for the rest of the session,
  later statements that need the same access run without asking, instead of
  prompting for every write.
- **No privilege escalation.** Adaptive RSS can only narrow what CoCo can do.
  The effective access is the intersection of Adaptive RSS, any
  administrator-managed Restricted Session Scope, and your roles.
- **Enforced by Snowflake, not the model.** Snowflake derives the access that a
  statement needs from the SQL compiler and enforces the chat’s scope on the
  session that runs CoCo’s SQL. The model never sets the scope.
- **Limits the damage from prompt injection.** A statement that needs access
  the chat doesn’t have yet doesn’t run unless you allow it.

## How Adaptive RSS works

When CoCo proposes SQL that needs more than the chat’s current scope, you can
choose:

- **Allow once**: The statement runs once. The chat’s scope does not change.
- **Allow for rest of the session**: CoCo adds the access this statement needs
  to the chat’s scope. Later statements that need the same access run without
  asking.
- **Don’t allow**: The statement does not run. The chat’s scope does not change.

**Allow for rest of the session** appears only when CoCo can add the
statement’s access to the chat’s scope.

Some statements cannot be checked against the chat’s scope, such as `GRANT`,
`REVOKE`, certain `EXECUTE` statements, and anonymous scripting blocks. CoCo
runs these once without asking and without Adaptive RSS, still under
your roles and any administrator-managed Restricted Session Scope on the
session. The chat’s scope does not change.

Adaptive RSS works only with Manual permission mode. If Auto or Bypass mode is
active when you send a message, CoCo keeps Adaptive RSS and switches back to
Manual permission mode.

Adaptive RSS can’t be combined with read-only access or a named Restricted
Session Scope in the same chat; choosing another restriction replaces Adaptive
RSS. To turn off Adaptive RSS in the current chat, select **+** → **Restrict
this chat** → **Turn off Adaptive**.

Plan mode limits the chat to data read. When you leave Plan mode, Adaptive RSS
restores the chat’s scope.

To reset the chat’s scope to data read without ending the chat, select **+** →
**Restrict this chat** → **Adaptive** → **Reset to data-read**. The reset
takes effect on your next message.

When you reopen a thread, CoCo restores the chat’s Adaptive RSS scope.

## Limitations

- Adaptive RSS is currently available only in the CoCo side panel in Snowsight
  when Cloud Agents is enabled. It isn’t available yet in CoCo CLI or CoCo
  Desktop (coming soon), in CoCo mode, or from the Snowsight Home composer
  before a chat starts.
- Adaptive RSS covers only the SQL that CoCo runs with its SQL tool. File edits,
  shell commands (including SQL that the agent runs from a shell, such as with
  Snowflake CLI), and MCP tools aren’t checked by Adaptive RSS. They keep their
  normal CoCo permission prompts.
- Statements that can’t be checked against the chat’s scope, such as `GRANT`
  and `REVOKE`, run once without Adaptive RSS. For details, see
  [How Adaptive RSS works](#label-cortex-code-adaptive-how-it-works).
- The chat’s scope only grows during a chat. To narrow it, reset it to data
  read.
- The access that CoCo adds is based on your active role. If you switch roles
  during a chat, the chat’s scope might not match what the new role needs.

## Turn on Adaptive RSS

1. In an open chat in the CoCo side panel in Snowsight, select **+**, then
   **Restrict this chat**.
2. Select **Adaptive**, then apply the restriction.

## Feedback

Adaptive RSS is in preview, and its behavior might change based on your
feedback. To send cases where CoCo asked too often or ran SQL you did not
expect, contact your Snowflake account team.

## Legal notices

Where your configuration of Cortex Code uses a model provided on the
[Model and Service Pass-Through Terms](https://www.snowflake.com/en/legal/optional-offerings/offering-specific-terms/ai-features/model-pass-through-terms/),
your use of that model is further subject to the terms for that model on that page.

The data classification of inputs and outputs are as set forth in the following table.

| Input data classification | Output data classification | Designation |
| --- | --- | --- |
| Usage Data | Customer Data | Covered AI Features [[1]](#footnote-1) |

Expand

Show lessSee more

[1]
Represents the defined term used in the AI Terms and Acceptable Use Policy.

For additional information, refer to [Snowflake AI and ML](/guides-overview-ai-features).
