# Reading the whole app, and turning what you find into a plan

The plan comes from the app, not from an interview. Read everything once, write the inventory down, derive every
artifact from it, and ask the user only what the app cannot tell you.

## 1. The inventory

`get_app({ id })` returns the design-time app: settings fields plus `objects`, a flat array where `fieldParent`
links each object to its parent (`fieldNo`) or to a numeric root: `0` = the root level, `99999` = Resources
(scripts, models, RestAPI resources), `99998` = the Files group (`manage-apps` § The object tree). Walk it by
`fieldParent` and write down, in this order:

| What | How to find it | Why |
|---|---|---|
| Root control | the first UI object at `fieldParent: 0` in the array (usually `sap.m.App` or `sap.m.Shell`) | anchor of the app-wide file and of the tools |
| Dialogs and popovers | `sap.m.Dialog`, `sap.m.Popover`, … They often sit at `fieldParent: 0` beside the root control, or in a folder | one file per dialog that writes |
| Pages, tabs, panels | `sap.m.Page`, NavContainer pages, `IconTabFilter` and the container inside it, `sap.m.Panel` and boxes shown only in one state | the scoped files |
| Lists and tables | `sap.m.List`, `sap.m.Table`, `sap.ui.table.Table` and their item templates | the agent reads at most 20 rows (a `sap.ui.table.Table` only its rendered rows): more → a tool for counts |
| Sharp edges | `sap.m.DatePicker` (its `valueFormat` attribute), sliders, wizards, file uploads | a rule in the page file |
| Events | each object's `attributes` with `grouping: "Events"` (`press`, `change`, `select`, `itemPress`, …) and its `script` | which handler does what |
| Functions | the script objects under `99999` (often `GlobalFunctions`): each function's name, what it reads, what it sets on screen, which `api<Resource>(…)` it calls | stop points, reusable tool bodies |
| Models | `neptune.model` objects under `99999` (`model<Name>` in scripts) | data a tool can read without a request |
| RestAPI resources | `neptune.restapi` objects: `restSource` (the API id), `restOperation` (the operation id), their `ajaxSuccess` / `ajaxError` scripts | the operations a tool can reuse |
| The API behind each | `get_api({ id: restSource })` → the path whose `id` is `restOperation`: method, path, parameters, responses, server script | read or write, and the exact call |
| Server scripts | `get_server_script` on a path's `serverScript`, when its effect is unclear | whether an operation writes |
| What exists | AGENTS.md objects, scripts calling `registerTools`, Chatbox objects (`fieldType: "neptune_chatbox"`) and their two `agent` attributes, `title`, `description`, `disableIntelligence`, `iaSettings` | update, never duplicate |
| Where it runs | standalone, or `list_tiles` with `where: { actionApplication: <application> }` for its launchpads, and the sibling apps of those tile groups | Chatbox or launchpad agent; the WebMCP switch; "Not for …" |

Follow each button to the end of its chain: `press` script → function in `GlobalFunctions` → `api<Resource>(…)`
→ RestAPI object → API operation → method. A button that opens a dialog is followed to the dialog's confirm
button.

## 2. From inventory to plan

| Inventory finding | Becomes |
|---|---|
| The app's purpose, users, screens, where its data lives | the app-wide file's "who and what", and the description (for every app, also one that runs standalone today) |
| A chain ending in POST, PUT, PATCH, DELETE or a writing script | a **stop point** on the button that fires it, in the file of the screen holding that button (the dialog's file when the write is a dialog's confirm) |
| A dialog with a writing confirm | a dialog file: what it writes, the read-back line, confirm only on an explicit yes, what to report |
| A button that stays disabled until a condition holds | a rule: "if X is disabled, say which fields are missing" |
| A list or table that can hold more than 20 rows, or is filtered on the server | a read tool on its GET operation (count, total, "which ones"), `readOnly: true` |
| A detail the screen shows only for the open item | a read tool on the detail GET operation that takes a number or name, `readOnly: true` |
| An open, find or refresh that takes several clicks, and an app function that already does it | a navigation tool calling that function (not `readOnly`: it changes the screen) |
| A derived value, a code, a policy, a threshold visible only in a script or on the server | an AGENTS.md rule, or a tool when it needs data |
| The panel's own open and close buttons; a control the user must operate personally | the denylist (single controls) |
| A DatePicker | "set the date as `<valueFormat>`", naming the control's value format (the agent cannot see it) |
| No `title`, or a technical one | a proposed title (the agents call the app by it) |
| A description a person already wrote | kept; the proposed text is shown beside it in the plan, and the user chooses |
| A script that wires an agent into the Chatbox by looking up its inner controls | remove it once the Chatbox property is set |

Writes are not turned into tools. They stay on the app's buttons, where the app's own validation runs and the stop
points apply; a writing tool would also be offered over WebMCP, where AGENTS.md is never read.

## 3. A worked inventory (an accounts payable worklist, abridged)

```
root control   App (sap.m.App)        dialogs at the root level: dlgRelease, dlgReduce, dlgAsk
page           pgMain: list pane (filters ddl_*, segView Open/Handled, lstInvoices with CustomListItem rows)
               + detail pane (boxDetail; tabLines sap.m.Table; lstLog) + panel boxAssistant (chatAssistant)
functions      GlobalFunctions: apbLoadList, apbOpenInvoice(id), onReleaseConfirm, onReduceConfirm, onAskConfirm …
RestAPI        getList → GET /list   getInvoice → GET /invoice   postRelease → POST /release
               postReduce → POST /reduce   postSendToBuyer → POST /sendtobuyer
chains         btnReleaseConfirm → onReleaseConfirm → apipostRelease → POST  ⇒ stop point (dlgRelease file)
               btnReduceConfirm, btnAskConfirm likewise ⇒ stop points in their dialog files
               lstInvoices itemPress → apbOpenInvoice → apigetInvoice ⇒ reusable "open" function
data           list filtered on the server (company, supplier, reason, open/handled) ⇒ read tool on GET /list
               three-way match only for the open invoice ⇒ read tool on GET /invoice
denylist       btnAssistant, btnAssistantClose (the panel's own buttons)
```

Plan derived from it: description; app-wide file + three dialog files; `findBlockedInvoices` and
`getInvoiceMatch` (`readOnly: true`, calling GET /list and GET /invoice directly so the screen's list is not
replaced) and `openInvoice` (calls `apbOpenInvoice`, not `readOnly`); the denylist above; two agents; the panel
through Naia Build with both Chatbox properties.
