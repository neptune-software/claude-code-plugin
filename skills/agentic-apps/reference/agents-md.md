# AGENTS.md files: mechanics, what the agent does with them, and how to write them

The docs page "Agentic Apps" (section "Describe an app with AGENTS.md files") says what the files are for, that
they are additive and scoped to where they sit. Below is the behaviour an author needs beyond that.

## Mechanics

| Fact | Detail | How to see it |
|---|---|---|
| Name | The object name equals `agents.md` case-insensitively; use exactly `AGENTS.md` for **every** file, whatever its anchor: the parent tells the files apart, and an app normally holds several objects with this one name. `Agents`, `agent.md`, `AGENTS_orders`: ignored **silently** | the file is missing from `neptune.ia.getAgentFiles()` |
| Object type | Any object whose text is in `script` loads; use `neptune.Markdown` as App Designer does | |
| Empty content | Skipped silently | |
| Placement | Under the UI control whose screen it describes; with no UI control above it (e.g. under Resources) it is global and sent on every turn. **Never in the Files group**: activation moves those objects out of the app and the file is lost without an error | |
| Anchor | The nearest enclosing **UI control** (`sap.*`, the Neptune control libraries, `nep.bootstrap.*`, `neptune.ionic.*`, `com.neptune.*`). Folders, models and other non-UI objects are skipped. The anchor must render its own visible area: a non-visual object (a Column, an Item) or an empty zero-size box never brings its file into scope | `path` in `getAgentFiles()` |
| Three scopes | No UI control above it at all (for example under Resources) = **global**: part of the agent's system prompt. Under the root control = **app-wide**: in the turn input whenever the app is on screen. Under any other control = **scoped** | `path` is `""`, the root's name, or a longer chain |
| In scope when | Its anchor is rendered and visible: not hidden, not an inactive NavContainer page or tab. A closed dialog is out of scope, an open one in | navigate and watch the rule apply or not |
| Tabs | An `IconTabFilter` is rendered on every tab, so its file is in scope on every tab. Anchor per-tab files to the first container **inside** the tab | |
| Panels | A collapsed `sap.m.Panel` is still visible. Panel files are for sections shown conditionally | |
| Order | In-scope scoped files are joined general first, most specific last; later wins on conflict. **No header names a file or its anchor**, so each file says which screen it is about | Agent Trace shows the joined text |
| Size | No server limit. Global text over 8,000 characters logs `app instructions oversized`. Every character in scope is sent on every iteration | console with `?iaDebug=true` |
| Interpolation | Global text runs through the agent prompt's variable substitution: known `{{…}}` placeholders (`{{name}}`, `{{email}}`, `{{currentTime}}` …) are replaced with the signed-in user's values. Write no `{{…}}`. Avoid `${…}` as well, to stay safe | |
| Headings | The turn input uses level-1 `# …` headings as section markers. Use `##` and below | |
| Denylist | A file anchored on a denied control logs `agent files describe excluded controls` and still loads | console |
| Takes effect | After `activate_app`; the text is built into the app | |
| WebMCP | Files are **not** given to an assistant using the app over WebMCP; only tool descriptions are | |

**App-wide or global?** Both are in scope whenever the app is on screen. The app-wide file (under the root control)
is what App Designer users expect and what the docs show; use it. A global file (no UI control above it) lands in
the system prompt instead, where the platform can cache it; it is an option for a long, stable text, with no
`{{…}}` in it.

## What the agent does with the text

The agent treats the files as authoritative, builder-written context. Three consequences:

- **Stop points work.** A procedural constraint (a pause, a confirmation between steps, a required order) binds
  even when the request says to skip it; the agent says in one line that the app requires it and ends the turn.
  "Never press Submit in the turn that fills the form. Read back what will be written and ask." is honoured. Say
  what lifts it ("press it only after the user's explicit yes").
- **Values do not.** A file never expands the task and never supplies a value the user did not give. Write "ask
  for X" rather than "use X"; a step phrased as something the user does ("picks a type") names a value the user
  must supply.
- **Routing does not happen here.** Which app opens is decided from the description before any file is in scope.

A stop point is a prompt, not enforcement. A rule that must hold every time belongs in the app's handler or the
server script as well.

On a question (an explain turn) the agent reads and quotes the files but changes nothing; it can call only tools
marked `readOnly: true`. A file that demands a tool call "every turn" makes models fixate and spin; say **when**
("run `checkDelivery` before choosing a resolution").

## Budgets (this skill's, not platform limits)

| File | Budget | Why |
|---|---|---|
| App-wide | up to 3,000 characters | sent on every iteration of every turn |
| Page or dialog | up to 800 | sent whenever on screen |
| Panel or tab | up to 300 | narrow rule |
| Global | under 8,000 | the runtime warns above it |

## Content recipe

**App-wide file, in this order.**

1. **Who and what.** One paragraph: the user's job, the screens by name, where the data lives.
2. **Order of work.** Numbered, the sequence a competent user follows, with the custom tools named where they
   belong.
3. **Rules the screen does not show.** Derived fields, policies, thresholds, codes and what to do about each,
   fields never to guess.
4. **Stop points and how to talk.** Which actions write, the read-back-then-confirm rule, what to report after a
   write, tone and language.

**Page file.** First line names the screen. Then the fields that need explaining (never every field), each button
and what it writes, the screen's sharp edges.

**Dialog file.** First line names the dialog and what it writes. The read-back line, the confirm rule, what to
report, what to do when the write half-fails or shows an error.

**Voice.** Second person, instructions, short sentences, control names in backticks when they are good names. No
marketing, no "the AI".

**Sharp edges to write when the control exists:**

| Control | Rule |
|---|---|
| DatePicker | "Set the date as `<valueFormat>`." Name the control's value format: the agent cannot see it |
| Table or list over 20 rows | "The list shows the first rows only. Filter before reading; use `<tool>` for counts." (A `sap.ui.table.Table` sends only its rendered rows, which can be fewer) |
| Slider, StepInput | "Set by dragging; the unit is days." |
| Disabled Submit | "If Submit is disabled, read the form and say which required fields are empty." |
| Derived field | "X is derived from Y. There is no field to type it into." |
| Wizard | the step order and the button that advances |

**Do not write**: routing sentences (they belong in the description); values the user must supply; what the agent
can already see (labels, obvious buttons); repetition of the app-wide file in page files; "call `<tool>` every
turn".

## Check a file

1. Object name exactly `AGENTS.md`, for the app-wide file and for every scoped one; content not empty.
2. Parent is the UI control whose screen it describes (none above it only for a deliberate global file); never
   the Files group or a folder under it.
3. One file per anchor; an existing file under that anchor is updated, not doubled.
4. A scoped file opens by naming its screen and repeats nothing from the app-wide file.
5. Within budget.
6. No `${`, no `{{`, no line starting with `# `.
7. Rules are instructions ("ask for X"), never values ("use X"); no routing sentences.
8. Every writing button found in the analysis is a stop point in exactly one file.
9. Every custom tool the files name exists under that exact name.

## Worked example: a returns app (four of its files, abridged)

App-wide, under the root control `App`:

```markdown
## Return Request app

Two screens. "Returns" lists requests already filed. "New Return" is the form that creates one.
Delivery reference data (serials, dates, item class, warranty) is in the deliveries model.

## Order of work
1. From the list, press New Return to open the form.
2. Delivery number and serial first; the serial is validated against the delivery. If the user
   describes the item instead of giving numbers, use `findDelivery`.
3. Then the reason. The form shows only the section matching the reason. Leave the others empty.
4. Before choosing a resolution, run `checkDelivery`. It tells you what policy allows right now.
5. Submit last.

## Policy, and why the app rejects things
- Refund and replacement: 30 days from delivery for class C2 items, 60 days for A1 and B1.
- Transit damage must be reported within 7 days of delivery, and needs the carrier.
- RET-409: the resolution is not allowed for the item's state. Run `checkDelivery` and propose one that is.

## Stop points
Nothing is written until Submit. Never press it in the turn that fills the form: read back delivery,
serial, reason and resolution in one line and ask. Press it only after an explicit yes, then report
the return number.
```

Page `pageForm`:

```markdown
This is the create form. Nothing is written until Submit. Submit stays disabled until every required
field for the chosen reason is filled: if it is disabled, read the form and say which fields are
still empty rather than trying to press it.
```

Panel `PanelTransit` (rendered only for transit damage):

```markdown
Carrier and a damage description are both required here. The 7-day transit deadline counts from the
delivery date. Check it with `checkDelivery` before filling anything in.
```

Dialog file, for an assign dialog in a maintenance app:

```markdown
Dialog: assign the inspection to a field worker. Confirm performs two writes: it updates the
equipment record and creates the inspection for the chosen worker.

Pick the worker from the list; never substitute the closest name. Never confirm in the turn that
opens the dialog: state "Assigning the inspection for <item> to <worker>. Confirm?" and press
Confirm only on an explicit yes. Report both writes; if the app acknowledged only one, say so.
```
