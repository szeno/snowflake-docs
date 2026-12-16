# About multi-agent orchestration in Snowflake CoWork

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

With multi-agent orchestration, your users don’t pick an agent. They ask a question, and an agent
router sends it to the specialist agent best suited to answer.

An agent router is a Cortex Agent with an [`agent_router`](/user-guide/snowflake-cortex/cortex-agents-router)
tool, attached to your Snowflake CoWork object. It names the specialist agents it can route to, the
instructions that decide which one answers, and the skills and connectors available in the
conversation.

Most accounts need one agent router for everyone. If different groups of users need separate
governance, so that each group owns its own specialist agents, routing instructions, and access,
you can run more than one agent router. When your account has more than one agent router, each one
is a profile. Profiles are in preview. For more information, see
[Govern multiple agent routers with profiles](#label-cowork-profiles-two-ways).

## What an agent router contains

- **Specialist agents.** The agents the agent router can route to. You can add any agent in the
  account, not only agents already used in Snowflake CoWork.
- **Instructions.** General instructions that apply to every answer, and routing instructions that
  tell the agent router which specialist agent handles which kind of question.
- **Skills and connectors.** The skills and MCP servers the agent router itself can use. Specialist
  agents carry their own. For more information, see
  [Where capabilities come from](#label-cowork-profiles-capabilities).

Routing is one level deep. The agent router routes to specialist agents, and a specialist agent
doesn’t route further to agents of its own. Nested routing isn’t supported.

## How users experience an agent router

Users open Snowflake CoWork, ask a question, and get an answer from whichever specialist agent
fits. They don’t choose an agent first.

You control who gets routing by granting USAGE on the agent router. When every user has access, the
agent picker moves under the **+** menu, so users can still choose an agent directly but don’t have
to. Users whose roles don’t have access keep the agent picker at the top level. Granting access to
one role at a time lets you roll routing out gradually.

## Govern multiple agent routers with profiles

Start with one agent router. Use profiles only when one agent router can’t meet your governance
needs, for example when a function must own its own specialist agents, routing instructions, and
access.

**One agent router for everyone.** A single agent router, granted to every user, that routes across
a trusted handful of specialist agents. This suits accounts where one team curates the whole
Snowflake CoWork experience. You can have hundreds of agents in the account while the agent router
routes to only the ten that work well for everybody.

**One profile per function.** Separate agent routers for sales, finance, legal, and everyone else,
each owned and governed by a lead from that function. This suits accounts where functional leads
must control their team’s specialist agents, routing instructions, and access end to end. It costs
more to maintain, because each profile carries its own specialist agents and routing instructions.

When your account has more than one agent router, each one is a profile, and the **Agents** tab in
CoWork Admin becomes the **Profiles** tab. Users who have access to more than one profile pick one from the account menu. One profile is active at a
time, and the active profile appears under the user’s name. Switching profiles changes which agents
answer. It does not end the conversation. A user with access to a single profile sees no picker.

Adding a profile does not change the agent routers you already have.

### Example: Profiles for four groups

Consider an organization with four profiles, each owned by the corresponding functional lead or a
central administrator. Users have access to the profile for their job function:

- Go-to-market (GTM) for sales and marketing staff.
- Finance for finance staff.
- Legal for legal staff.
- General for everyone outside those three groups.

In this example, General is a working profile for the remaining users, not an empty profile that
everyone must open before requesting access to another profile. A user in GTM has access to GTM
rather than both GTM and General. An administrator who manages both profiles can have access to both.

The groups are distinct, but their specialist agents can overlap. For example, GTM and General both
include an HR agent, a sales agent, and a product analytics agent. Users can ask HR questions from
their usual profile without switching to a separate HR profile.

Routing instructions can favor different agents for the same question. For “What is happening with
this customer?”, GTM’s instructions prefer the sales agent for account activity and sales
opportunities. General’s instructions prefer the product analytics agent for product usage. The
profiles share agents, but each profile describes which agent to prefer for an overlapping topic.

Each profile can also have its own connectors and preinstalled skills. In this example, GTM has a
customer relationship management MCP connector and a sales preparation skill. General has a project
management MCP connector and a project status skill. These are capabilities configured on the
profiles themselves. Agents shared between profiles keep their own capabilities, as described in
[Where capabilities come from](#label-cowork-profiles-capabilities).

Including an agent in several profiles does not give every user access to that agent. Access still
depends on the user’s role-based access control (RBAC) grants. Profile owners choose the experience
for each group, while the existing grants determine which agents each user can use.

### Plan your profiles

A few constraints are worth knowing before you design a set of profiles.

**Profiles should divide your users cleanly.** A user who holds roles mapping to several profiles
gets a picker rather than a single answer. Choose a boundary where most people land in exactly one
group. Function works for some organizations and reporting line for others.

**You cannot express “everyone except one group”.** Snowflake privileges grant access rather than
withhold it, so there is no way to say “everyone but sales”. Instead, grant each profile to the
roles that should have it and use a general profile as the fallback for everyone else. When you add
a profile for one function, remove that function’s users from the general profile.

**Overlapping topics need routing instructions.** Several profiles can share an agent. When two
agents within a profile answer similar questions, their descriptions and the profile’s routing
instructions need to distinguish when to use each agent. The
[four-group example](#label-cowork-profiles-job-function-example) shows how different profiles can
prefer different agents for the same question.

## Who owns what

With one agent router, a central team usually owns it. With profiles, you can split ownership so
that a function changes its own agent router without waiting on a central team.

- The **Snowflake CoWork administrator** owns the Snowflake CoWork object, decides which agent
  routers exist, and grants users access to them.
- An **agent router owner** owns the contents of one agent router: its specialist agents,
  instructions, skills, and connectors. Owners cannot grant access to their own agent router.
- An **account administrator** creates the roles that back ownership and access.

A common pattern is one role per agent router for owners and one for users, with the user role
populated from an identity provider group through SCIM. Because a user’s group memberships decide
which agent routers they reach, adding someone to a team in your identity provider is enough to
give them the right one.

## What an agent router controls

An agent router controls routing. It does not change data access.

- **Routing.** Questions route only to the agent router’s specialist agents. Tagging an agent with
  `@` works only for agents the agent router contains.
- **Privileges.** An agent router does not grant or revoke access to data. Users reach specialist
  agents under the grants those agents already carry, and Snowflake CoWork runs every query as the
  user who asked, so row access and masking policies continue to apply.
- **Direct links.** A link to a specific agent still opens that agent, which lets you test an agent
  before adding it to an agent router.

Because an agent router controls routing rather than access, you do not need a separate profile to
keep an agent away from part of a team. An engineering agent router can contain an agent that only
managers have privileges on, and engineers who lack those privileges never see it.

When another team must own a specialist’s data or instructions, and grants must decide which
specialist each user reaches, see the
[multi-agent orchestration cookbook recipe](/developer-guide/cortex-ai-cookbook/multi-agent-orchestration).

## Where capabilities come from

A capability is anything an agent can do beyond answering from its own knowledge: web search, code
execution, a skill, or an MCP server. An agent router carries capabilities, and so does every
specialist agent it routes to. You configure the two separately, and neither one edits the other.

The difference shows when the two disagree. A specialist agent that has web search keeps web search
even when the agent router does not have web search. Turning a capability off on an agent router
turns it off for the agent router and leaves the specialist agents untouched. Skills and MCP servers
work the same way, so a skill on a specialist agent stays on that agent whether or not the agent
router lists it.

An agent router is therefore not a way to take a capability away. To stop an agent from using web
search, turn web search off on that agent. To keep that agent’s capabilities out of one group’s
experience, stop routing to the agent from the agent router that serves that group.

Whichever agent answers is the agent whose capabilities run. When the agent router answers a
question itself, it uses its own capabilities. When it routes the question, the specialist agent
that receives it uses its own. A capability that only one agent holds is reachable only when
routing reaches that agent, which is another reason to give each agent a description that says what
it is for.

Web search and code execution also have an account-level setting, and the account setting wins over
both layers. If an administrator turns web search off for the account, no agent router and no
specialist agent can use it, whichever configuration they carry. You also cannot add it to an agent
router while it is off, and the editor shows the option turned off. An agent configured before the
setting changed still lists web search in its own configuration, so check the account setting first
when a capability does not behave the way the configuration suggests. For more information, see
[Manage web search](/user-guide/snowflake-cortex/cortex-agents-manage#label-cortex-agents-web-search).

## Agent routers and the Snowflake CoWork object

The Snowflake CoWork object holds the agent routers available in your account. Attaching an agent
router to the object makes it reachable by users you granted access to. For more information about
the object, see [User access and settings for agents](/user-guide/snowflake-cortex/snowflake-cowork/deploy-agents).

An agent router is an agent, so the SQL commands that create and change it are agent commands. An
agent with an `agent_router` tool that you attach to the Snowflake CoWork object is an agent
router. An agent without one is a specialist agent that an agent router can route to. CoWork Admin
creates agent routers in the `SNOWFLAKE_INTELLIGENCE.PROFILES` schema. If your organization does not
allow that database, you can create an agent router with SQL in a database and schema you already
have. For more information, see
[Create an agent router in your own database and schema](/user-guide/snowflake-cortex/snowflake-cowork/set-up-cowork-profile-routing#label-cowork-profiles-custom-location).
Because an agent router is an agent, your applications can also call it directly. See
[Call a Snowflake CoWork agent router from the Cortex Agents API](/user-guide/snowflake-cortex/snowflake-cowork/call-cowork-profile-from-api).

If your account has agents but no agent router, your users pick an agent themselves and nothing
routes yet. Other accounts route every question through a single account-wide agent named Main
Agent. Either way, see
[Set up an agent router in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/set-up-cowork-profile-routing) to start routing
through an agent router.

## Evaluate an agent router

An agent router inspects each user question and routes it to the appropriate specialist agent, or
answers directly using its own [capabilities](#label-cowork-profiles-capabilities). Because routing
is its primary job, evaluating `agent_router` is central to verifying that your routing instructions
and agent descriptions work as intended.

Because an agent router is a Cortex Agent, you can evaluate it using
[Cortex Agent evaluations](/user-guide/snowflake-cortex/cortex-agents-evaluations). You can use
system and custom metrics such as answer correctness and logical consistency to measure overall
response quality and reasoning, and use the tool metrics to evaluate routing behavior through
`agent_router`:

- **Tool selection accuracy (TSA).** Measures whether the agent router invokes `agent_router` when a
  question should be routed to a specialist agent.
- **Tool execution accuracy (TEA).** Measures whether `agent_router` routes the question to the
  expected specialist agent (`subagent_name`).

For instructions on creating a ground truth evaluation dataset (`ground_truth_invocations`), along
with details on how TSA and TEA are graded, see
[Dataset format](/user-guide/snowflake-cortex/cortex-agents-evaluations#label-agent-evaluation-dataset-format)
and
[Tool selection and execution metrics ground truth](/user-guide/snowflake-cortex/cortex-agents-evaluations#label-cortex-agent-evaluation-tool-metrics).
For details on the `agent_router` tool specification and inputs, see
[Route questions between agents with the agent router](/user-guide/snowflake-cortex/cortex-agents-router) and
[Cortex Agents tools](/user-guide/snowflake-cortex/cortex-agents#label-cortex-agents-tools).
