# Implicit user memory in Snowflake CoWork

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

## Introduction

Snowflake CoWork already lets you ask an agent to remember something, such as “Remember that I prefer concise
answers,” and reuse that saved preference in later conversations. See
[User memory](/user-guide/snowflake-cortex/snowflake-cowork#label-snowflake-cowork-user-memory) for that generally
available capability.

With implicit memory, the agent also learns durable information from your conversations on its own,
without you having to ask it to remember. For example, if you tell the agent that you prefer bar charts over line
charts, or correct it to use a different table for revenue, it can save that for future conversations even though
you never said “remember this.”

Memories are private to you, whether you asked the agent to save them or it learned them implicitly: other users
can’t see them, and they don’t affect anyone else’s conversations. At the start of each turn, the agent looks up the
memories that are most relevant to your message and applies them to its answer. You can review and delete your
saved memories at any time in **Settings** > **Memories**.

## What the agent learns implicitly

Implicit learning isn’t guaranteed: the agent saves information that is likely to improve future work, but it
might not catch everything you’d expect it to. If you want to be sure that something is saved, ask the agent to
remember it explicitly instead. Implicit learning also respects the scope of what you said: information that
applies only to the current question isn’t saved.

| You say | Does the agent remember it? | Why |
| --- | --- | --- |
| “Remember that I’m on the EMEA sales team.” | Yes | You explicitly asked the agent to remember. |
| “I prefer bar charts over line charts.” | Usually | This is a general preference that applies to future charts. |
| “Don’t use the daily snapshot table for revenue. Use the invoice fact table instead.” | Usually | This is a correction about how to calculate revenue that applies to future questions. |
| “For this chart, give me a bar chart instead of a line chart.” | No | This request applies only to the current chart. |
| “Filter to EMEA for this query.” | No | This filter applies only to the current query. It doesn’t mean that you always want EMEA. |

Expand

Show lessSee more

### What the agent doesn’t learn implicitly

The agent doesn’t implicitly save the following, even though you can still ask it to remember some of this
explicitly:

- Query results, numbers, and other information that the agent can look up again from your data or tools.
- Details that apply only to the current request, analysis, or work in progress.
- Information that is already defined in the agent’s instructions or your semantic views.
- Guesses that you haven’t confirmed.
- Secrets, credentials, tokens, or other sensitive information.

If you ask the agent to remember a result or summary, it might ask what was surprising or important about it, and save
that instead.

## How the agent uses memories

The agent applies relevant memories automatically, whether you asked it to save them or it learned them implicitly.
For example, a chart preference shapes how the agent presents results, and a correction about which table to use
shapes the SQL that the agent generates.

Memories don’t override other sources of truth. When a memory conflicts with another source, the agent follows this
order, from highest to lowest priority:

1. Instructions from your administrator or the agent owner.
2. Semantic views, verified queries, and current query results.
3. What you ask for in the current message.
4. Your saved memories.

For example, if you ask for a line chart in a particular message, the agent gives you a line chart even if it remembers
that you prefer bar charts. The saved preference doesn’t change.

If current data contradicts a memory, the agent tells you, answers from the data, and updates the outdated memory. If a
memory refers to a table or semantic view that no longer exists, the agent tells you instead of querying it.

## Manage your memories

### Manage memories in a conversation

You can manage memories by talking to the agent:

- To save something, ask the agent to remember it. For example, “Remember that fiscal quarters start in February.”
- To change a memory, tell the agent what has changed. The agent updates the existing memory instead of saving a second,
  conflicting one.
- To remove a memory, ask the agent to forget it. For example, “Forget that I prefer bar charts.”
- To answer without memories for a conversation, ask the agent to ignore your saved memories.

### View and delete memories in Settings

To review the memories that the agent has saved about you:

1. In Snowflake CoWork, select your user menu, and then select **Settings**.
2. Select **Memories**.

   The **Saved memories** section lists each memory that the agent has saved.

To delete a memory, select the **⋮** (more actions) menu next to the memory, and then delete it.

To stop the agent from using your saved memories, turn off **Reference saved memories**. To start using them again,
turn the setting back on.

### Turn off memory for an account or a user

An account administrator can turn off memory for the whole account or for individual users with the
[ENABLE\_AGENT\_MEMORY](/sql-reference/parameters#label-enable-agent-memory) parameter. This one parameter controls memory in
both CoCo and Snowflake CoWork. The default value is `TRUE`.

To turn off memory for all users in the account, run the following command:

Copy code

```
ALTER ACCOUNT SET ENABLE_AGENT_MEMORY = FALSE;
```

To turn off memory for one user, run the following command:

Copy code

```
ALTER USER jsmith SET ENABLE_AGENT_MEMORY = FALSE;
```

To turn memory back on, unset the parameter:

Copy code

```
ALTER ACCOUNT UNSET ENABLE_AGENT_MEMORY;
ALTER USER jsmith UNSET ENABLE_AGENT_MEMORY;
```

Note the following behavior:

- If the parameter is `FALSE` for the account or for the user, memory is off for that user. Setting the parameter to
  `TRUE` for a user doesn’t turn on memory when the parameter is `FALSE` for the account.
- When memory is off, the agent doesn’t save new memories and doesn’t use existing memories.
- Turning off memory doesn’t delete existing memories. When memory is turned back on, the agent can use them again.
- Users can still turn off memory for themselves with their own memory settings. Those settings can’t turn on memory
  when the parameter is `FALSE`.

In Snowflake CoWork, the parameter turns off both explicit and implicit memory.

## Considerations

- Memories are saved per user. They follow you across conversations in Snowflake CoWork.
- Implicit learning is a preview feature. Explicitly asking the agent to remember something is already generally
  available.
- The agent applies only the memories that are most relevant to each message, not every memory you have.
- Review your saved memories periodically, and delete any that are wrong or no longer apply. An outdated memory can
  affect future answers until it’s corrected or deleted.
- An account administrator can turn off memory, including implicit memory, for the account or for individual users
  with the ENABLE\_AGENT\_MEMORY parameter. See [Turn off memory for an account or a user](#label-si-user-memory-turn-off).

## Related documentation

- [User memory](/user-guide/snowflake-cortex/snowflake-cowork#label-snowflake-cowork-user-memory): the generally
  available capability to explicitly ask an agent to remember something.
- [Getting started with Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/getting-started)
- [User skills in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/user-skills)
- [Cortex Agents](/user-guide/snowflake-cortex/cortex-agents)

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
