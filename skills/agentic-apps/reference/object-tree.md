# The app object tree: what this skill adds, and how to write it without losing it

`get_app` returns the design-time app: settings fields plus `objects`, the flat array that encodes the App Designer
tree (keys, numeric roots and the `fieldPos` rule: `manage-apps` § The object tree). `save_app` replaces
`objects` **whole**. Below is what this skill adds on top.

## Roots, and which object is the root control

- `fieldParent: 0` holds the root control **and** often the app's dialogs and popovers, side by side. The runtime
  takes the **first** UI object at `0` in the array as the app's root: keep the array order as read, and never
  insert a new object before it.
- `99999` is Resources (scripts, models, RestAPI resources, folders); `99998` is the Files group (moved out of
  the tree at activation: never put AGENTS.md there).
- **UI controls** (possible anchors) have a `fieldType` starting `sap.`, `nep.bootstrap.`, `neptune.ionic.`,
  `com.neptune.` or a Neptune control library. Folders, models, Markdown objects and custom components such as the
  Chatbox are not anchors.

## What the skill inserts

| Artifact | Object | Parent | Type | Content |
|---|---|---|---|---|
| AGENTS.md | name exactly `AGENTS.md`, the same for every file | the anchor control's `fieldNo` (the root control for app-wide) | `neptune.Markdown` | markdown in `script` |
| Custom tools | name `AgenticTools` | `99999` (a number) | `neptune.Script` | JavaScript in `script` |
| Description, title | fields `description`, `title` on the app | | | plain text |
| Opt-out | `disableIntelligence` (false = agentic) | | | boolean |
| Denylist | `iaSettings.denylist: [{ "FIELD_NAME": "<control name>" }]` | | | single controls |
| WebMCP (standalone) | `iaSettings.webMCP: true` | | | boolean |
| Chatbox agents | two attributes on the Chatbox object (below) | | | agent ids |

An AGENTS.md object as inserted:

```json
{
  "fieldNo": "c7761bca-d3a3-452b-f738-4d5bc0096702",
  "fieldName": "AGENTS.md",
  "fieldParent": "7ecf30b9-a829-4c0b-daff-4709c57b7612",
  "fieldPos": 270,
  "fieldType": "neptune.Markdown",
  "script": "## Return Request app\n…",
  "request": [],
  "response": [],
  "attributes": []
}
```

A new `fieldNo` is a fresh lowercase UUID; the anchor's `fieldNo` is copied exactly as a string; `fieldPos` is the
highest existing value plus one. One AGENTS.md per anchor and one `AgenticTools`: update an existing object's
`script` instead of adding a second.

**`iaSettings` is replaced as a whole** when sent: send `denylist`, `allowlist` (as read) and `webMCP` together,
or the keys you leave out are gone. This skill controls the agent's reach with the denylist and leaves
`allowlist` as read.

## The Chatbox's two agent attributes

The Chatbox is an object with `fieldType: "neptune_chatbox"` and `customComponent: true`. Its two agent
properties are saved as attributes named `agent`, told apart by `fieldId`:

```json
"attributes": [
  { "attribute": "agent", "grouping": "Properties", "value": "<chat agent id>",
    "script": "", "fieldId": "c9cf160d-1952-4284-ecb0-466f0197adf6", "translation": [] },
  { "attribute": "agent", "grouping": "Properties", "value": "<Agentic Apps agent id>",
    "script": "", "fieldId": "7de3f828-51f3-49ba-83f0-54ada122ab6c", "translation": [] }
]
```

`c9cf160d-…` is **Agent → agentId** (the chat agent), `7de3f828-…` is **AgenticApps → agentId** (the Agentic
Apps agent). The `fieldId` is what ties the value to the right inner agent: an `agent` attribute without it sets
neither. Other Chatbox attributes (for example `stream` with the chat agent's `fieldId`) stay as read. To add the
missing one, append that attribute to the Chatbox object's `attributes` and change nothing else in it.

## Invariants (one broken = do not save)

- Every object has `fieldNo`, `fieldName`, `fieldParent`, `fieldType`; `fieldNo` unique; `fieldPos` present and
  unique.
- Every `fieldParent` resolves to an object or is `0`, `99998` or `99999`.
- The first UI object at `fieldParent: 0` is still the root control.
- No two script objects share a name. `AGENTS.md` objects are Markdown objects and all carry the same name: one
  per anchor.
- The object count is the original count plus the objects added; every original object is unchanged except the
  ones you meant to change (an existing AGENTS.md or `AgenticTools` `script`, a Chatbox attribute).

## The write cycle

`save_app` → `activate_app` → `get_app` and compare.

- **When**: only while no App Designer tab has the app open, or with the user reloading the tab right after
  (`SKILL.md` § Writing safely). A lock held by another user refuses the save. Your own lock may be a tab of
  yours that has (or had) the app open; locks can outlive the tab, and an open tab may hold none.
- **Payload**: `save_app({ app: { id, application, appType, title, description, objects } })` plus `iaSettings`
  and `disableIntelligence` when they change. Every field as read except what you change. Always send the
  complete `objects`: a partial array deletes the rest, and a save without it can be refused.
- **Activation**: errors are those in `manage-apps`; if `activate_app` reports a conflict, report it and do not
  retry blindly. A broken tool script never fails activation; it breaks the app in the browser, which is why the
  script checks run before the save.
- **Compare after the re-read**: same object count; every new object present with the same name, type, parent and
  text, each file still named exactly `AGENTS.md` under its planned anchor; the Chatbox has both `agent`
  attributes with the ids sent; description and `iaSettings` as sent. Any difference: stop and show it, do not
  claim success.
- **Rollback**: `save_app` with the original `objects` (and settings), then `activate_app`.
- **After the next Naia Build job** on the app, read it again: your objects must still be there.
