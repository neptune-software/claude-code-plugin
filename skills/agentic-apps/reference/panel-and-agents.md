# The chat panel and its two agents

## Standalone app: a Chatbox in the app

A standalone app needs its own chat panel: the platform's Chatbox component, with **both** agent properties set
(`SKILL.md` § The Chatbox has two agents).

### 1. The agents (`manage-ai-agents`)

| Agent | Payload essentials | Instructions |
|---|---|---|
| Agentic Apps agent | `enableIntelligentApps: true`, `config.modelConfig.response_format: "text"`, the model the user chose, a `description` naming the app | not used on app turns (the platform's prompt, the app description and the AGENTS.md files replace them); keep the default |
| Chat agent | a normal agent (`enableIntelligentApps` false), the model the user chose | short, about this app: template below |

Reuse an existing agent only when the user names it. Never choose the model: show `list_ai_models` (`outputType:
"text"`) with name and `createdBy` and let the user pick; a model someone else created is used only when the user
names it. Without a model of their own, offer to register one without a key (`manage-ai-models`); the user enters
the key in the Cockpit, and until then every message is answered with an error text.

Chat agent instructions (adapt the nouns; `{{name}}` is filled by the platform with the signed-in user's name):

```text
You are the assistant inside the <title> app, talking to {{name}}, <who the users are>. You cannot see the
screen or the data; the app can. Hand every question or task about <the app's objects and verbs> to the app
with your app interaction tool, passing the user's request word for word in one call. After the call, add
nothing: the app's reply reaches the user directly. Never invent <data>, and never say an action was done
unless the app reported it. Answer chit-chat yourself, briefly, in the user's language.
```

The platform adds its own routing guidance to the chat agent on these turns; the instructions only need to name
the app's world. Questions normally reach the app as explain turns, which can call the tools marked
`readOnly: true`, so the instructions need no rule steering data questions to "act".

### 2. The panel (`naia-build`)

Build the panel with Naia Build (`naia-build`): a side panel the user opens, closes and resizes, holding the
platform's Chatbox. Name both properties with their ids in the job, for example:

```text
Add a chat panel on the <left|right> side with the platform's Chatbox chatAssistant. Set its property
Agent → agentId to <chat agent id> (<chat agent name>) and its property AgenticApps → agentId to
<Agentic Apps agent id> (<Agentic Apps agent name>). Keep every other part, binding and style as it is.
```

Or the user adds the Chatbox in App Designer and fills both properties. Afterwards `get_app`: the Chatbox object
must carry both `agent` attributes (`reference/object-tree.md`). If the AgenticApps one is missing, add it in the
direct save of step 3 (tab closed or reloaded after) or with a one-concern Naia Build job naming the property and
id, then read back.

Add the panel's open and close buttons to the denylist. The Chatbox's own controls (input, send, history) are
never offered to the agent; do not denylist them.

## App in a launchpad: the launchpad's panel

A launchpad has its own chat panel and needs no Chatbox in the app. Its Agent tab holds the chat agent (AI Agent),
the switch *Enable Agentic Apps* and the *Agentic Apps Agent*; `save_launchpad` sets the same fields
(`agentId`, `enableIntelligentApps`, `iaAgentId`, `iaSettings.webMCP`; `manage-launchpads`). Every app the
launchpad hosts takes part unless it opted out.

- **No chat agent (`agentId`), no chat panel**, even with Agentic Apps on.
- **Agentic Apps loads only with the toggle on and an Agentic Apps Agent selected.** The toggle without an agent,
  or the toggle off, loads no runtime: the hosted apps' files, tools, denylist and WebMCP do nothing, and any
  in-app Chatbox chats but never acts, without an error.
- **The launchpad's Agentic Apps Agent needs *Enable use with Agentic Apps* too.** `save_launchpad` accepts any
  agent id; an unflagged one makes every app request fail.
- **An in-app Chatbox keeps its own two properties** inside a launchpad (hosted apps receive the tile's start
  parameters, not the launchpad's agents). Put one panel on the page: a launchpad with its own panel does not need
  an in-app Chatbox as well.
