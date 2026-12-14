---
name: agentic-apps
description: Make a Neptune DXP App Designer app agentic end to end — read the whole app, then add the description, scoped AGENTS.md files, custom tools registered with `neptune.ia.registerTools` (also offered over WebMCP), a chat panel whose Chatbox has both agents set, the denylist and the WebMCP switch, and verify — via the MCP tools `list_apps`, `get_app`, `save_app`, `activate_app`. Use when the user says "make my app agentic", "add a chat panel and make it agentic", "write the AGENTS.md", "write custom tools", "registerTools", "WebMCP", "AgenticApps agent", "the chat answers but never acts", "the agent guessed a value", "the launchpad opens the wrong app", "where does AGENTS.md go", "make the app ready for a launchpad", "denylist", "Disable Agentic Apps", or asks why the agent ignores an app or a tool. Read this BEFORE adding any AGENTS.md, tool script or Chatbox to an app — names, anchors, the Chatbox's second agent and an open App Designer tab fail silently.
---

# Agentic Apps: make an App Designer app agentic

Every App Designer app is agentic unless it opts out: an Agentic Apps agent reads the screen and presses, fills
and selects for the user. It works **well** when the app carries the five parts below. A user may ask for all of
them at once ("build a chat panel on the left, make the app agentic, write the tools and AGENTS.md") or for one:
either way read the whole app, show one plan, build on approval, verify.

| Part | What it does | Where it lives |
|---|---|---|
| **Title and description** | Tell a launchpad which app a request belongs to, and tell both agents which app is on screen | app `title`, `description` |
| **AGENTS.md files** | Order of work, rules the screen does not show, stop points, how to talk, each scoped to where it sits | `neptune.Markdown` objects in the tree, every one named `AGENTS.md` |
| **Custom tools** | Answers the screen cannot give: counts over all rows, lookups, an item not on screen, a multi-step open. Offered to the in-app agent, and over WebMCP to an assistant in the user's browser | one `neptune.Script` named `AgenticTools`, under Resources |
| **An agent where the app runs** | Standalone: a **Chatbox in the app with two agent properties**. In a launchpad: the launchpad's chat panel and its Agentic Apps agent | the Chatbox object, or the launchpad |
| **Settings** | Disable Agentic Apps (`disableIntelligence`, false = agentic), the denylist, Enable WebMCP | `disableIntelligence`, `iaSettings` |

Say **Agentic Apps**, **Agentic Apps agent** (an agent with *Enable use with Agentic Apps* on), **chat agent**,
**AGENTS.md files**, **custom tools**, **denylist**, **WebMCP**, **Chatbox**, **Agent Trace**.

## How a request reaches the app

| Step | What the platform reads | So put it here |
|---|---|---|
| 1. In a launchpad, the chat agent picks the app | each app's technical name and its `description`, nothing else | the words users say: the app `description` |
| 2. The app is on screen | `title` and `description`: the Agentic Apps agent's prompt includes "You are operating (on questions: looking at) the "<title>" app — <description>", and the chat agent is told the same way which app the user is looking at | a title and a description that read well in that sentence |
| 3. For as long as the app is on screen | the `AGENTS.md` under the root control, and any `AGENTS.md` with no UI control above it | app-wide rules: `AGENTS.md` under the root control |
| 4. While a page, dialog or section is showing | the `AGENTS.md` under that control, checked again on every step of a turn | that screen's rules: `AGENTS.md` under that control |
| 5. When the screen cannot answer | the custom tools registered on the root control | `AgenticTools` under Resources |

A standalone app starts at step 2. The files are built into the app at activation and arrive with it: a launchpad
reads none of them, and no other app's files are read while this one is on screen.

## The Chatbox has two agents

| App Designer property | Saved by `get_app` as | Must hold |
|---|---|---|
| **Agent → agentId** | attribute `agent`, `fieldId` `c9cf160d-1952-4284-ecb0-466f0197adf6` | the agent the user talks to (the chat agent). Empty: the Chatbox does not start |
| **AgenticApps → agentId** | attribute `agent`, `fieldId` `7de3f828-51f3-49ba-83f0-54ada122ab6c` | an agent with *Enable use with Agentic Apps* on. Empty: the chat answers but never acts in the app, and nothing says why |

- The chat agent hands each request about the app to the Agentic Apps agent; the user sees an "Interact with
  application" step in the chat. The chat agent needs no Agentic Apps flag: a normal agent whose instructions
  name this app is the usual choice. One flagged agent may fill both properties.
- The Agentic Apps agent **must** have the flag (`enableIntelligentApps: true`); give it text output. With an
  unflagged agent every app request fails: the server refuses the turn. Its own instructions are not used on app
  turns: the platform's prompt, the description and the AGENTS.md files replace them.
- Read both back from the Chatbox object (`fieldType` `neptune_chatbox`): two `agent` attributes, told apart by
  `fieldId`, each holding an agent id. It shows which property holds which agent.
- Never wire the second agent with app script (looking up the Chatbox's inner controls by id): set the property.
- In a launchpad, the launchpad's chat panel uses the launchpad's agents (`manage-launchpads`). A Chatbox inside an
  app keeps its own two properties there, and can act only when the launchpad loads Agentic Apps: its toggle on
  **and** an Agentic Apps Agent selected. Otherwise the runtime is not on the page, without an error.

## Hard rules: what fails silently when wrong

1. **Every file is named exactly `AGENTS.md`**, the page and dialog files too, and is not empty. An app
   normally holds several objects with that one name: the parent tells them apart, one per anchor. Any other name
   (`AGENTS_orders`, `agent.md`, `Agents`) is ignored. Put each file under the UI control whose screen it
   describes; with no UI control above it (e.g. under Resources) it is global and sent on every turn. Never in the
   Files group: activation moves those objects out of the app and the file is lost without an error.
2. **The anchor is the nearest enclosing UI control**: root control = whenever the app is on screen; a page =
   while it is shown; a dialog = while it is open; an `IconTabFilter` = on every tab (anchor per-tab files to the
   container inside the tab). Files join general-first with no header naming them: every scoped file names its
   screen first.
3. **Stop points bind; values do not.** "Ask for X", never "use X". Routing words go in the description.
4. **No `${…}`, `{{…}}` or level-1 `#` heading** in a file. Use `##`.
5. **`neptune.ia?.registerTools(<RootControl>, …)`**: the `?.`, and the app's root control object as anchor; never
   an inner control, never a name string, never a bare `localViewID` (it throws on a standalone page). The tool
   script starts with `;` before its `(() => {`: without it a neighbouring script can blank the whole app.
6. **Mark every tool that only reads `readOnly: true`.** The chat agent normally sends questions as explain turns,
   which are offered only `readOnly` tools, so a counting tool without the flag usually never sees "how many…".
7. **Keep the tool contract** (`reference/custom-tools.md`). A malformed tool is dropped with a `custom tool
   skipped` warning; a malformed `parameters` is silently treated as none; a malformed result reaches the model as
   a failure.
8. **The provider runs on every iteration, on questions and for WebMCP** (with an empty task). It builds the list
   and changes nothing.
9. **WebMCP callers never see AGENTS.md.** A tool's description is all they get, so it must say what the tool
   returns and when to use it on its own. Writes stay on the app's buttons, behind stop points.
10. **Always send the complete `objects`** with `save_app`: a partial array deletes the rest, and a save without it
    can be refused. An App Designer tab that has the app open overwrites a direct save ("Writing safely").
11. **Denylist single controls, never a container** (a container takes every control inside with it).

## Workflow

Nothing is written before the user approves the plan of step 2. Build what the request asks for:

| The user asks | Build | Leave, and say so |
|---|---|---|
| "make it agentic", "add a chat panel and make it agentic" | all five parts | |
| "write the AGENTS.md", "describe the app for the agent" | the description, a title if missing, the `AGENTS.md` set | tools, agents, panel |
| "write custom tools" | `AgenticTools`; name each tool in the `AGENTS.md` that exists | the other parts |
| a symptom ("answers but never acts", "opens the wrong app") | Symptoms below, then that fix only | the other parts |

Every request starts with step 1 and ends with one list: which of the five parts the app now has, and which it
still lacks before the agent can act in it.

**Ready for a launchpad.** Build every app so it works on its own and can join a launchpad later without a second
pass: whenever the request covers the files, write the description and a missing title from what the app shows;
always anchor the tools on the root control object and guard with `neptune.ia?.`. Three things wait until a
launchpad is named: the "Not for X" sentence of the description (it needs the sibling apps), the launchpad's own
agents and WebMCP switch, and the choice between the launchpad's chat panel and one inside the app.

### 0. Preconditions

- `list_apps`, `get_app`, `save_app` and `activate_app` must be in your tool list, and `get_app` must return the
  field `disableIntelligence`; otherwise this server has no Agentic Apps over MCP. `naia_build_status`,
  `list_locks`, `list_tiles`, `get_launchpad`, `save_launchpad`: use them when present; without one, skip that
  step and say so (`dxp-overview`). `iaSettings` may be `null`; send it as a whole object when you set it.
- `list_apps` with `where: { application }` → `id`, `appType`. `A` and `C` have a tree. `F` (Adaptive) is agentic
  by default but has no tree to hold files; work on its template app instead. `L` and `E` are out of scope.
- Where does it run today? Standalone (its own URL) or in a launchpad (`list_tiles` with `actionApplication`). It
  decides where the agent comes from (Chatbox or launchpad) and which WebMCP switch counts; the description, the
  files and the tools are built the same either way.

### 1. Read the whole app (read only)

`get_app` and keep the full result (base for the payload and rollback copy; large results land in a file: search
it). Then follow every thread to its end, as `reference/app-inventory.md` lists it: the tree (root control, pages,
dialogs, tabs, lists, sharp-edge controls), every event handler down to the function, RestAPI resource and API
operation it reaches (`get_api`; `get_server_script` when an effect is unclear), what exists already (AGENTS.md
objects, tool scripts, Chatbox agents, `title`, `description`, `iaSettings`), and in a launchpad the sibling apps.

### 2. Derive the plan, then show it once

From the app, not from an interview (`reference/app-inventory.md` § From inventory to plan), for the parts the
request covers:

- **Description** (recipe below) and, if empty or technical, a **title**. Where a person already wrote one, show
  it beside the proposed text and change it only on the user's word.
- **AGENTS.md set**: one app-wide file, one per page, one per dialog that writes, panels and tabs only with rules
  of their own (`reference/agents-md.md`).
- **Stop points**: every button whose handler reaches a writing operation (POST, PUT, PATCH, DELETE or a writing
  script), named in the file of the screen that holds its confirm button.
- **Custom tools**: two to five, built on the app's own GET operations and functions; reads `readOnly: true`, no
  writing tools (`reference/custom-tools.md`).
- **Denylist**: the panel's own open and close buttons, and controls the user names as theirs.
- **Agents and panel**: a chat agent and an Agentic Apps agent, and the panel built through `naia-build` with
  both properties named (`reference/panel-and-agents.md`). In a launchpad, the launchpad's panel instead.
- **WebMCP**: on when the user asked for it (`reference/custom-tools.md` § Over WebMCP).

Run the checks of each reference file against every text, then show **one** message: a table (artifact, anchor or
field, in scope when, purpose), the full texts and the script, a Checks block (tree, files, script, description:
passed, object count before and after), and **only the decisions the user must make**, asked together:

1. **Which AI model each new agent runs on.** Show `list_ai_models` (`outputType: text`) with name and
   `createdBy`. Never pick one yourself, and never take a model someone else created unless the user names it.
   No model of their own: offer one without a key (`manage-ai-models`); the user adds the key in the Cockpit.
2. Panel side and the agents' names, if the request did not say.
3. Anything the app could not settle: a policy the screen does not show, a field the agent must never fill, an
   existing description to keep or replace.

Build when the user says yes. A changed text gets its checks again.

### 3. Build, in this order

1. **Agents** with `manage-ai-agents`: the Agentic Apps agent (flag on, text output) and the chat agent
   (instructions for this app, template in `reference/panel-and-agents.md`), on the model the user chose.
2. **Panel** with `naia-build`, the job naming **Agent → agentId** and **AgenticApps → agentId** with both ids.
   Then `get_app`: the Chatbox has both `agent` attributes.
3. **AGENTS.md files, `AgenticTools`, description, denylist, WebMCP** and a missing Chatbox property: one
   `save_app` (complete `objects`), `activate_app`, `get_app` and compare (`reference/object-tree.md`).

### 4. Verify

MCP cannot run the agent, so there are three layers. Report which layer each result comes from.

1. **MCP read-back (yours, always).** `get_app`: every file named exactly `AGENTS.md` under its planned anchor,
   `AgenticTools`, both Chatbox `agent` attributes, `title`, `description`, `iaSettings`, `disableIntelligence`
   false. `get_ai_agent`: the Agentic Apps agent flagged, text output, the chosen model. In a launchpad,
   `get_launchpad`: `agentId` set (else no chat panel), `enableIntelligentApps` true, `iaAgentId` a flagged agent.
2. **Console reads, no model needed (the user's step).** In the app opened with `?iaDebug=true` before any `#`:
   `neptune.ia.getAgentFiles()` lists every AGENTS.md with its anchor path (`""` = global);
   `(await neptune.ia.getOfferedTools('act')).map((t) => t.name)` lists every `custom-<name>`, and with
   `'explain'` exactly the `readOnly` ones. No `custom tool skipped` warning.
3. **Model turns (the user's step, once the model works).** A question the tools answer; a writing request (the
   agent reads back and waits for a yes); a rule of a page or dialog file, on and off its screen; in a launchpad,
   the job described without naming the app. Then read the turns with `inspect-agent-traces` (Triggered From
   `agentic-apps`).

Hand layers 2 and 3 to the user filled in with the real names, URLs and questions, and ask for the output back if
anything differs.

## Writing safely: the open App Designer tab

An App Designer tab works on its own copy of the open app. Its next save, or the next Naia Build job that changes
the app, writes that copy over a direct `save_app` without a warning. MCP cannot see every tab, so:

- Check `naia_build_status` (it names the app of your relaying tab only) and `list_locks` with
  `where: { objectID: <app id> }`. A lock held by another user refuses the save. Your own lock may be a tab of
  yours that has (or had) the app open; locks can outlive the tab, and an open tab may hold none. Ask the user.
- **No tab has the app open:** save directly, activate, read back.
- **A tab has it open** (it will, right after the panel is built): ask the user to close the tab or switch it to
  another app, then save directly; or save, then have the user reload the tab before its next save or job. After
  the next job, read the app back: your objects must still be there.
- **The user keeps building in the tab:** send each artifact as a one-concern Naia Build job quoting its exact
  text and placement, then read back and compare the text character for character.

## Description recipe

One paragraph, plain words, no technical name or tile title, about 600 characters at most:

1. The domain in a few words. 2. "Use this app to <the verbs users say>: <the objects>." 3. The words users say
when they mean this app. 4. In a launchpad: "Not for X, not for Y." naming the colliding sibling apps.

Write items 1 to 3 for every app, a standalone one too: the text opens the agent's prompt there (it must read well
after "You are operating the "<title>" app —"), and it is all a launchpad has to route on the day the app joins
one. An app without a description is close to invisible to the launchpad's router. Keep a description a person
wrote unless it is empty or only a technical name: show old and new in the plan and let the user choose.

## Symptoms

Trace lines in backticks (not warnings or errors) appear in the console only with `?iaDebug=true`.

| Symptom | Cause | Fix |
|---|---|---|
| Chat answers, never acts, no "Interact with application" step | AgenticApps → agentId empty, or the app opted out | set the property; untick Disable Agentic Apps; activate |
| Every app request fails | the AgenticApps agent lacks *Enable use with Agentic Apps* | flag it (`manage-ai-agents`) |
| Chatbox shows nothing or ignores messages | Agent → agentId empty | set the chat agent |
| In-app panel acts standalone but not in the launchpad | the launchpad's Agentic Apps toggle is off or has no agent | turn it on with its agent, or use the launchpad's panel |
| Tool works for "do X" but not for "how many…" | tool not `readOnly: true` | add the flag to tools that only read |
| `custom tools collected { registered: [...], active: [] }` | wrong anchor | the app's root control object |
| No `custom tools collected` line | the script did not register | `neptune.ia` guard, script under Resources, script errors |
| Tool offered but never called | description or files never say when | "Use this whenever…"; name it in AGENTS.md |
| `custom tool skipped` warning | name, description, execute or `readOnly` invalid; duplicate | the reason is in the warning |
| `getAgentFiles()` empty, or one file missing from it | a name other than `AGENTS.md` (page and dialog files too), an empty file, or the Files group | rename or move it, activate |
| Page file applies everywhere | anchored to an `IconTabFilter` or the root | anchor to the page or tab content |
| Agent fills a value it was not given | files cannot supply values | "ask for X" |
| Agent skips the confirmation | rule phrased as advice | a stop point: "never press X in the turn that…" |
| Launchpad opens another app | description lacks the users' words | sharpen it; "Not for …" on the sibling |
| Your AGENTS.md or tools vanished after a Naia Build job | the tab's copy overwrote your save | save again, have the tab reloaded |
| App blank, `localViewID is not defined` | bare `localViewID` on a standalone page | anchor on the root control |
| App blank after the tools were added, `… is not a function` in the console | the tool script starts with `(` right after a script that ends without `;` | start the tool script with `;` |

## What MCP cannot do here

- Run the agent, or see the browser console: the user runs those checks (step 4). Read the agent's turns with
  `inspect-agent-traces` (`triggeredFrom` `agentic-apps`).
- See whether an App Designer tab has the app open: `naia_build_status` sees only the user's relaying tab, and
  locks are no reliable sign. Nor make a tab reload, or protect a direct save from a tab's stale copy.
- Set an AI model's key: the user does that in the Cockpit.
- Place files in an Adaptive app (no tree), or make WebMCP work in a browser that does not implement it.
- Enforce a stop point: it holds as far as the model honours it. A hard guarantee belongs in the app's own
  handler or the server script.

## Permissions

As in `manage-apps` (`appdesigner`), `manage-apis`, `manage-ai-agents` and `manage-ai-models`. A missing role
fails that one call with a permission error.

## Related skills

- **`naia-build`**: the chat panel and any UI change; **`manage-apps`**: save, activate, the tree.
- **`manage-ai-agents`** and **`manage-ai-models`**: the two agents and their model.
- **`manage-launchpads`**: the launchpad's chat panel, Agentic Apps agent and WebMCP switch.
- **`manage-apis`**, **`manage-server-scripts`**: the operations the tools read.
- **`inspect-agent-traces`**: what the agent received and called. **`search-docs`**: the page "Agentic Apps".
