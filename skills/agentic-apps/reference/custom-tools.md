# Custom tools: `neptune.ia.registerTools`

The docs page "Agentic Apps" has the section "Register custom tools". This file is the contract, how the platform
uses a tool, how to build one on the app's own functions and API, and the checks before saving.

## When a tool earns its place

Built-in tools already read every supported control and set, press, select and navigate. A tool is for what the
screen **cannot express**:

| Add a tool when | Example | Not when |
|---|---|---|
| The answer needs more rows than the agent reads (20 per list or table) or data filtered away on the server | "How many invoices are overdue?" over the whole worklist | the answer is on screen |
| The data is in a model or behind an API but not on screen | warranty end date, three-way match of an invoice not open | a control shows it |
| A policy must be checked before a write | "Which resolutions are allowed for this delivery?" | one AGENTS.md sentence covers it |
| An open, find or refresh takes several clicks and the app has a function for it | open an invoice by number when the list is filtered | one button does it |
| The user describes a thing instead of naming its key | "the forklift by dock 3" → fleet number | a working search field exists |

Two to five tools per app, each answering a question you can name. **No writing tools**: writes stay on the app's
buttons, where its validation runs and the AGENTS.md stop points apply, and a writing tool would be callable over
WebMCP by an assistant that never reads AGENTS.md.

Putting a control on the denylist does **not** push the agent onto a tool: it removes the control's data from what
the agent sees, while the tools that act on that kind of control stay offered.

## The contract

```js
neptune.ia.registerTools(anchor, provider)

anchor    // the app's root control object, e.g. App. Pass the object: a string works only when it is the
          // runtime id, which an App Designer name is on a standalone page but not inside a launchpad
provider  // (context) => CustomTool[] | Promise<CustomTool[]>, called on every iteration
context   // { viewKey, task, threadID?, snapshot }   (task is '' when WebMCP asks)
snapshot  // { controls: [...], generatedAt, viewKey?, viewName?, openPopups?: [{ id, type, title? }] }

CustomTool {
    name: string,          // letters, digits, _ and -; at most 57 characters; unique in the app
    description: string,   // what it returns and WHEN to use it; the model reads it verbatim
    readOnly?: boolean,    // true: also offered on explain turns (questions). Default false
    parameters?: [{
        name: string,
        type: 'string' | 'number' | 'boolean' | 'date' | 'array' | (an array of those),
        required: boolean,
        description?: string,
        items?: { type: 'string' | 'number' | 'boolean' | 'date' }   // for array
    }],
    execute: (args) => result | Promise<result>
}

result { toolId: string, success: boolean, message?: string, verified?: boolean, metadata?: object }
```

No `object` parameter type, no `enum`, no nested schema; `array` items are primitives. There is no unregister;
registering again under the same anchor replaces the provider.

## What the platform drops or replaces

| Rule | Effect when broken |
|---|---|
| `name`: allowed characters, at most 57, non-empty | tool dropped, console warning `custom tool skipped` with the reason |
| `description` a string; `execute` a function | tool dropped |
| `readOnly` absent or a boolean | any other value drops the tool |
| `parameters` an array | otherwise "no parameters", no error |
| two tools with the same name | the first wins; the second is skipped with a `duplicate name` warning |
| provider throws or returns a non-array | that provider's tools are skipped for the iteration |
| result not `{ success: boolean }` with string `message`, boolean `verified`, object `metadata` | reaches the model as the failure "custom tool did not return a valid result (…)", no warning |
| `execute` throws | a failed result carrying the error text, and a `custom tool execute threw` warning |

Warnings print to the browser console with or without `?iaDebug=true`; the other lines quoted in this file
(`custom tools collected`, `tools offered`, `tools withheld by mode`) only with it.

## How the platform uses the provider

- **Called on every iteration of a turn** (up to 10 per turn) with that iteration's fresh snapshot, so the list
  can depend on what is open.
- **Act turns** (requests to do something) offer every tool; **explain turns** (questions) offer only tools with
  `readOnly: true`. The chat agent normally sends questions as explain turns, so a counting tool without
  `readOnly: true` usually never sees "how many…".
- **Also called by WebMCP**, with an empty `task`. The provider only builds the list; anything it changes would
  change on a question too.
- **Only the active view's providers are asked**, so anchor on the app: pass its root control,
  `neptune.ia?.registerTools(<RootControl>, …)`. The object resolves to the app's view in a launchpad and on a
  standalone page alike; a name string such as `'App'` names nothing inside a launchpad, and the tools are then
  never offered. An inner control's tools are offered only while that control's own view is on screen. A wrong
  anchor is silent: with `?iaDebug=true`, `custom tools collected { registered: [...], active: [], offered: [] }`.
- **`neptune.ia` can be absent**: a standalone app with Disable Agentic Apps ticked, or a launchpad without
  Agentic Apps, has no runtime on the page. A call without `?.` throws while the app loads.
- **App scripts run after the controls exist**, so registering from a script needs no polling or timers.
- An async `execute` is awaited with no time limit, so a request that hangs stalls the whole turn (the 60-second
  limit applies to each model call, not to tools). Keep it fast and give long requests their own timeout.
- The model sees `success`, `message` and `verified`; `toolId` never, `metadata` only for the latest result. So
  everything the agent must read goes in `message`, and no length cap is applied to it: cap it yourself.
- `success: false` keeps the agent working, which is right when the message says what to do next.

## What the model (and a WebMCP caller) sees

- The tool as `custom-<name>`, the description **verbatim**, a JSON schema built from `parameters` (`date` becomes
  a string with date format; a type array becomes a union).
- The description is the only thing that says **when** to call it: "Returns X. Use this whenever the user asks Y."
  A description that only says what it does is the usual reason a tool is offered and never called.
- AGENTS.md can name the tool ("run `checkDelivery` before choosing a resolution"); a WebMCP caller does not get
  that sentence, so the description must stand alone.

## Build on what the app already has

- **App functions.** The app's scripts share one scope with the tool script, so a tool can call a function from
  `GlobalFunctions` (`apbOpenInvoice(id)`) and read models and controls directly (`modelDetail.getProperty('/id')`).
  Reuse a function when its effect on the screen is what the tool wants (open, refresh, select).
- **RestAPI resources.** Calling `api<Resource>(options)` sends the request with the app's own URL, proxy and
  mobile handling, **and always runs the resource's success and error scripts and model bindings**. Use it when
  that screen update is wanted. For a read the screen must not show (a count over everything, an item not open),
  call the same API operation directly: endpoint and path from `get_api`, the same parameters, a relative URL,
  `credentials: 'same-origin'`. Say in the script which operation it mirrors.
- **A direct call mirrors only a plain API.** It skips what the resource adds: proxy encoding (an API with proxy
  on), remote-system authentication, and the server URL in the mobile client. For such an API use
  `api<Resource>`, or say in the plan that the tool will not work there.
- **Never re-implement** a calculation the app or its server script already does; read its result.
- **Never edit the customer's existing scripts.** One new `AgenticTools` object to add, one to delete.

## Template

```js
// Agentic Apps custom tools for <application>. Object: neptune.Script "AgenticTools" under Resources.
// Reads through the app's API <api name> (mirrors <GET path>) and calls <appFunction> to open items.
;(() => {   // the leading ; is required: see rule 1
    const BASE = '<API endpoint from get_api>';           // e.g. /api/serverscript/<api>
    const getJson = async (path) => {
        const res = await fetch(BASE + path, { credentials: 'same-origin', headers: { Accept: 'application/json' } });
        const body = await res.json().catch(() => ({}));
        if (!res.ok) { throw new Error(body.error || 'The server answered ' + res.status); }
        return body;
    };

    neptune.ia?.registerTools(<RootControl>, () => [
        {
            name: '<findThings>',
            readOnly: true,
            description: '<Returns the count, total and first 10 Xs matching the filters, from the server. Use this whenever the user asks how many, how much or which Xs, because the list on screen shows only its current filter.>',
            parameters: [
                { name: '<filter>', type: 'string', required: false, description: '<What it filters, e.g. "part of the supplier name">' },
            ],
            execute: async (args) => {
                const data = await getJson('<GET path>?<params from args>');
                const rows = (data.items || []).filter((row) => row.<figure> !== null && row.<figure> !== undefined);
                const skipped = (data.items || []).length - rows.length;
                return {
                    toolId: '<findThings>',
                    success: true,
                    message: JSON.stringify({ total: rows.length, skippedWithoutFigure: skipped, first10: rows.slice(0, 10) }),
                };
            },
        },
        {
            name: '<openThing>',
            description: '<Opens one X on screen by its number, also when the list is filtered. Writes nothing. Use this whenever the user asks to open or show a specific X.>',
            parameters: [{ name: 'number', type: 'string', required: true, description: '<The X number as shown on screen>' }],
            execute: async (args) => {
                const hit = <find the id via the API or a model>;
                if (!hit) {
                    return { toolId: '<openThing>', success: false, message: 'No X "' + args.number + '". Ask the user to check the number.' };
                }
                <appFunction>(hit.id);                         // the app's own open function
                return { toolId: '<openThing>', success: true, message: 'Opened X ' + args.number + '. Read the details from the screen.' };
            },
        },
    ]);
})();
```

**A tool only while a dialog is open.** Return it only when `snapshot.openPopups` contains the dialog. Match the id
exactly or by the suffix `'--' + name`: inside a launchpad `openPopups[].id` is the App Designer name, on a
standalone page the runtime id, and a bare `endsWith('Dialog')` also matches `otherDialog`. When WebMCP is on, call
`neptune.ia.refreshWebMCP()` from the app after the dialog opens: the outside list does not follow a dialog by
itself.

## Rules, and the check before saving

Write to these rules, then read the finished script top to bottom against them. Item 1 failing breaks the app for
every user.

1. `neptune.ia?.registerTools(…)` with `?.`, inside `;(() => { … })();`, nothing declared at the top level (app
   scripts share one scope; a duplicate top-level name breaks the whole app). **Keep the leading `;`**: the app's
   scripts are joined into one, and a script before yours that ends without a semicolon would otherwise run into
   your `(` and leave the app blank for every user.
2. The anchor is the app's real root control, passed as the object (no quotes): not an inner control, no name
   string, no bare `localViewID`.
3. Names: letters, digits, `_`, `-`, at most 57 characters, unique.
4. Every description: "Returns X. Use this whenever the user asks Y." It stands alone without AGENTS.md (units,
   formats, what is excluded) and never says "every turn".
5. `readOnly: true` on every tool that only reads; never on one that navigates; no writing tools.
6. Every parameter has a `type` from the list, `required: true|false` and a `description`.
7. Every return path yields `{ toolId, success, message }` (`toolId` as in the docs sample; the platform needs only
   `success`). `message` is a string the model can act on: structured data through `JSON.stringify`, only the
   fields needed, at most about 10 rows plus the total ("10 of 43").
8. Expected failures return `success: false` and the next step: "No invoice VE-1. Ask the user to check the
   number." Unexpected errors need no try/catch: a throw already comes back as a failed result.
9. Missing data is missing, not zero: walk each `execute` once with a row that lacks its figure; it is excluded
   and counted.
10. The provider is pure: it reads the snapshot, builds the array and changes nothing.
11. Every function, model, control and API path the tools use exists under that exact name (from the analysis).

## Over WebMCP

With WebMCP on, the page publishes the same tools to an AI assistant the user runs in their own browser. The docs
page "Agentic Apps" marks it beta and not for production use.

| Where the app runs | The switch that counts | Set it with |
|---|---|---|
| Standalone | the app's **Enable WebMCP** | `save_app` with `iaSettings.webMCP: true`, sending `denylist` and `allowlist` as read in the same object |
| In a launchpad | the launchpad's **Enable WebMCP**; the app's own switch is not consulted there | `save_launchpad` with `iaSettings: { webMCP: true }` (`manage-launchpads`) |

- It needs Agentic Apps loaded on the page and a browser that implements WebMCP; otherwise nothing is published.
- The outside assistant gets the tools of the app on screen, each custom tool as `custom-<name>` with its
  description verbatim. It gets **no AGENTS.md, no app description and no stop points**, and it is outside the
  configured agent's guardrails and Agent Trace.
- So every description stands alone and no tool writes. Say this to the user when they turn WebMCP on for an app
  that writes.
