---
name: manage-pdf-templates
description: Create, design, update, activate, generate or delete Neptune DXP PDF templates (PDF Designer) via the MCP tools `list_pdf_templates`, `get_pdf_template`, `save_pdf_template`, `activate_pdf_template`, `delete_pdf_template`, `generate_pdf_document`, `get_pdf_document`, `list_pdf_documents`. Covers the `objects` tree a template's design actually is (root sections, object types, attributes, parents), data bindings and table data sources, expressions, styles, images, links, custom fonts, the interface and test data, and the syntax check that save reports and activate enforces. Use when the user wants to build or change a PDF template, an invoice, report, certificate or letter, add a table, image, QR code, link or custom font, bind data into a PDF, fix a PDF that renders wrong, generate a PDF from data, or fetch a stored PDF. Trigger phrases include "create a PDF template", "design a PDF", "make an invoice PDF", "add a table to the PDF", "bind data in the PDF", "activate the PDF", "generate the PDF", "PDF syntax errors", "PDF Designer", "get the generated PDF". Read this BEFORE any `save_pdf_template` payload with `objects` — it replaces the whole tree, and image `src`, canvas positions and fonts have non-obvious rules.
---

# Managing Neptune DXP PDF templates via MCP

A **PDF template** (Cockpit: PDF Designer) is a design plus metadata. The design is one flat array, **`objects`**: every element of the page is an object that points at its parent. The platform compiles that tree into a pdfmake document at activation and binds the caller's data into it at generation. Templates have two copies:

| Copy | Written by | Read by |
|---|---|---|
| Design-time (`pdf`) | `save_pdf_template` | `get_pdf_template`, `list_pdf_templates`, the PDF Designer |
| Runtime (`pdf_runtime`) | `activate_pdf_template` | `generate_pdf_document`, the runtime `/api/pdf` routes |

A save never reaches runtime: **always activate after saving** a change you want generated.

Requires the **`pdfdesigner`** Cockpit role for the design tools (manage-roles). `generate_pdf_document` and `get_pdf_document` check the template's own `roles` instead: none means every logged-in user; otherwise the user needs one of them.

## Tools

| Tool | Behavior |
|---|---|
| `list_pdf_templates({ listOptions? })` | Summary rows: `id`, `application` (the template name), `description`, `package`, `ver`, `connector`, `changedBy`, `updatedAt`. Filter with `where: { application: … }`. |
| `get_pdf_template({ id })` | The full design-time record: `objects`, `interface`, `testdata`, settings. Read it before every update. |
| `save_pdf_template({ id?, …fields })` | Creates (no `id`; `application` required) or updates. Only the fields you send change — except `objects`, which **replaces the whole tree** (verified). With `objects`, the response carries `syntaxMessages` (see Syntax check). |
| `activate_pdf_template({ id })` | Copies the saved design to runtime. **Refused while the syntax check reports any `Error`**, listing each one (verified); warnings do not block. Also refused while another user holds the template's lock. |
| `delete_pdf_template({ id })` | Deletes the template. |
| `generate_pdf_document({ pdf, data?, objectKey?, securityKey?, language? })` | Renders the **activated** template (`pdf` = `application` name or id) with `data` and returns the PDF file (verified). With `objectKey` the result is also stored (see Generated documents). Never-activated or `disabled` template → `not found or disabled`. |
| `get_pdf_document({ pdf, objectKey, securityKey? })` | A stored document. `securityKey` is required when it was stored with one. |
| `list_pdf_documents({ dateStart, dateEnd, applications?, pagination })` | Stored documents in a date range, each with its `objectKey`. |

## The template record

| Field | Rules |
|---|---|
| `application` | The template's name: unique, max 64 chars, used by `generate_pdf_document` and the runtime URL. Required on create. Use letters, digits and `_`. |
| `description` | Free text. |
| `objects` | The design. See below. Leave it out to change only settings — the tree stays as it is (verified). On create without `objects` the template gets the PDF Designer's default skeleton. |
| `interface` | The documented data shape, `[{ id, name, parent, objectType, … }]` with `objectType` one of `string`, `number`, `boolean`, `object`, `array`; children point at their parent's `id`, top-level entries use `parent: ""`. The Designer uses it for its binding picker; generation does not enforce it. Names must be letters, digits and `_` (the syntax check reports anything else). |
| `testdata` | A **JSON string** (not an object) with sample data. The Designer previews with it. Keep it in the same shape as the real `data`. |
| `disabled` | `true` hides the template from generation. |
| `roles` | Runtime access: `roles: [{ id }]` limits who may generate and fetch documents; empty lets every logged-in user. |
| `publicAccess`, `enableStorage` | Stored with the template, but generation reads neither: storing depends only on `objectKey` (Generated documents). |
| `connector`, `enableConnector`, `connectorSettings` | Bind the template to a connector as its data source (manage-connectors). |
| `package` | Package id (manage-packages). The package lists a template only after it is activated. |

## The `objects` tree

Every object is:

```json
{
  "fieldNo": "<unique id, a UUID>",
  "fieldParent": "<parent's fieldNo>",
  "fieldPos": 12,
  "fieldType": "neptune.pdf.text",
  "fieldName": "txtTitle",
  "attributes": [
    { "grouping": "Properties", "attribute": "text", "value": "Invoice {/invoiceNo}" },
    { "grouping": "Font", "attribute": "fontSize", "value": "22" }
  ]
}
```

- `fieldNo` must be unique across the template. `fieldPos` orders siblings (render order).
- `fieldName` is the object's name in the Designer tree; the syntax check rejects an empty one.
- `attributes[].grouping` must match the attribute's group (`Properties`, `Font`, `Margin`, `Page`, `Position`, `Cell (Table)`, `Function`, …) — every type's attributes and groups are listed in **`reference/objects.md`**. `script` and `translation` are optional.
- All attribute values are **strings**: `"true"`, `"22"`, `"[40,36,40,50]"`, `"['*','*',70]"`. Most have a format check (the syntax check reports a mismatch); a value in `{…}` is a binding and is not format-checked.
- `disabled: true` on an object removes it and its whole subtree from the PDF.
- Unknown extra keys on an object are kept.

### Root sections

Root objects use **`fieldParent: 0`** (the number). Use at most one of each:

| `fieldType` | Holds |
|---|---|
| `neptune.pdf.settings` | Page size, orientation, `pageMargins` (`[left, top, right, bottom]`), passwords, `downloadName`. No children. |
| `neptune.pdf.defaultstyle` | Default font, size, colour for the whole document. |
| `neptune.pdf.watermark` | Diagonal watermark text. |
| `neptune.pdf.background` | Drawn behind every page, from the page's top-left corner (ignores margins). |
| `neptune.pdf.header` / `neptune.pdf.footer` | Repeated on every page, inside the page margins. |
| `neptune.pdf.content` | The flowing body. Everything that is not a page decoration goes here. |
| `neptune.pdf.styles` | Holds `neptune.pdf.style` children: named styles. |

### Building blocks

| `fieldType` | Use |
|---|---|
| `neptune.pdf.text` | Text. `Properties.text`; links via `link` + `linkType` (`link` for a URL, `page` for a page number; `none` turns it off). |
| `neptune.pdf.stack` | Vertical group. Also the way to put several objects into one table cell. |
| `neptune.pdf.columns` | Side by side. Each child is one column. |
| `neptune.pdf.table` → `neptune.pdf.tablerow` → cells | A table needs at least one `tablerow` child; each child of a row is one cell (text, stack, image, …). |
| `neptune.pdf.ul` / `neptune.pdf.ol` | Bullet / numbered list; each child is an item. |
| `neptune.pdf.image` | Image. See Images. |
| `neptune.pdf.svg` | Inline SVG markup or a binding to it. |
| `neptune.pdf.qr` | QR code: `qr` (content), `fit` (size), `foreground`. |
| `neptune.pdf.canvas` | A rectangle: `x`, `y`, `w`, `h`, `r` (corner radius), `color`. |
| `neptune.pdf.textwrapper` | Runs its text children together as one paragraph (inline bold, coloured words). |
| `neptune.pdf.toc` | Table of contents of the texts marked `tocItem`. |

Valid parents per type are in `reference/objects.md`; the PDF Designer enforces them, MCP does not.

## Data binding

`data` passed to `generate_pdf_document` (and `testdata` at design time) is bound into attribute values:

- `{/path}` reads from the root: `"Bill to: {/customer/name}, {/customer/city}"` — several bindings and plain text can mix in one value (verified).
- Any attribute can be bound, not only text: `"color": "{/components/statusColor}"` colours each row from the data (verified).
- `{= expression}` evaluates JavaScript. In the header and footer, `currentPage` and `pageCount` are available: `"{= `Page ${currentPage} of ${pageCount}`}"` (verified).

**Repeating rows**: set `dataSource` on a `neptune.pdf.table` (also on lists and stacks) to an array in the data; its rows repeat once per item. A table with a data source may have **only `tablerow` children** — put fixed rows such as the header first and set `headerRows` to their count. Two path styles, and the syntax check reports mixing them:

| `dataSource` | Bindings inside | Example |
|---|---|---|
| `{/items}` (with braces) | Full paths | `{/items/product}` (verified) |
| `items` (no braces, UI5 style) | Relative to the current row | `{product}`; nested sources are relative too |

## Styles

Add `neptune.pdf.style` objects under the root `neptune.pdf.styles`; the style's `fieldName` is its name. Apply it with `Properties.style` = that name on a text, table or column (verified). Use styles for headings and links instead of repeating font attributes.

## Table look (`Function` attributes)

A table's lines, padding and row fills are **functions**, not values: put the function body in `script` and leave `value` empty. The body gets `i` (row or line index) and `node`:

```json
{ "grouping": "Function", "attribute": "hLineWidth", "value": "", "script": "return (i === 1) ? 1.5 : 0.5;" },
{ "grouping": "Function", "attribute": "vLineWidth", "value": "", "script": "return 0;" },
{ "grouping": "Function", "attribute": "hLineColor", "value": "", "script": "return (i === 1) ? '#0F1B3D' : '#E3E7EF';" },
{ "grouping": "Function", "attribute": "fillColor", "value": "", "script": "return (i > 0 && i % 2 === 0) ? '#F2F5FB' : null;" },
{ "grouping": "Function", "attribute": "paddingTop", "value": "", "script": "return 6;" }
```

That gives a heavy rule under the header, hairlines between rows, no vertical lines and zebra rows (verified). A single cell's background is `Cell (Table).fillColor` on the cell object, e.g. on a stack used as a KPI card (verified). `widths` takes numbers, `'*'`, `'auto'` or percentages: `"[110,'*',70]"`.

## Images

**The `src` attribute is what is rendered**: a data URI (`data:image/png;base64,…`) used as is, or a URL / Media Library path the server fetches at generation (verified). The object's `imageData` field is only the Designer's preview — an image with `imageData` and a placeholder `src` such as `logo.png` renders as nothing (verified). The syntax check requires a non-empty `src` but cannot tell a working one from a broken one, so always render and look. Size it with `width` / `height` or `fit` (`"[100,60]"`). PNG and JPEG work.

## Fonts

The default font is **Roboto**. A custom font is referenced by the **font's name** in `Font.font` (or a style's `font`) and must be PDF-enabled with `.ttf`/`.otf` files — `list_fonts` and `enablePDF: true` (manage-fonts). An unknown or not-PDF-enabled font falls back to Roboto and the syntax check reports a **Warning** (does not block activation).

Characters missing from the font render as empty boxes with no error: Roboto has Latin-1 punctuation (`·`, `»`, `€`) but not arrows such as `→` (verified). Stick to Latin-1 symbols, or use a font that has the glyph.

## Background and canvas positions

Children of `neptune.pdf.background` are stacked vertically like any content: each one's `y` counts from where the previous one ended, not from the top of the page (verified). A full-width band followed by a 4pt accent line under it is `{ y: 0, h: 128 }` then `{ y: 0, h: 4 }` — not `y: 128`. A4 is 595 × 842 pt; content starts at the `pageMargins` top, so a dark band behind the title needs the title inside the first `h` points, and white text.

## Syntax check

The platform's PDF syntax check is the same one the PDF Designer's Syntax button runs. Each message is `{ fieldId, fieldName, severity: "Error" | "Warning", message }`. It reports, among others: empty object names, attribute values in the wrong format, unknown fonts (Warning), tables without rows, `headerRows` above the row count, non-row children of a table with a data source, table rows with no content, images without `src`, SVGs that are not SVG, snaking columns with fewer than two texts, old-style bindings inside a UI5-style data source (with the fix), and interface names with spaces or special characters.

- `save_pdf_template` with `objects` **saves anyway** and returns `syntaxMessages` (`[]` when clean) (verified). Read it after every save and fix every `Error` before activating.
- `activate_pdf_template` **refuses** while there is any `Error` and lists them (verified).
- The Designer can activate past errors with *Ignore*; MCP cannot.
- **No `syntaxMessages` key in a save response that sent `objects` means the server predates design editing over MCP**: it dropped `objects` without saving them. Tell the user the design must be edited in the PDF Designer on that release.

A clean syntax check does not mean the PDF looks right. **Always generate and look at the result** (`generate_pdf_document` with the test data, then read the file).

## Generated documents

`generate_pdf_document` with an `objectKey` (e.g. an order number) also stores the PDF under that template and key; with a `securityKey` the stored copy can be fetched only with the same key. Generating again with the same `objectKey` and `securityKey` overwrites the stored copy. Without `objectKey` nothing is stored. Stored documents are read with `get_pdf_document` and listed with `list_pdf_documents`.

## Workflows

**Create a template**
1. `list_pdf_templates` with `where: { application: "<name>" }` must return nothing.
2. Decide the data shape; write `interface` and `testdata` (JSON string) for it.
3. Build `objects`: `settings`, `content` (and `header` / `footer` / `background` / `styles` as needed) at `fieldParent: 0`, the elements under them. Use fresh UUIDs for `fieldNo`, consecutive `fieldPos`.
4. `save_pdf_template({ application, description, interface, testdata, objects })` → note `id`; fix every `Error` in `syntaxMessages` and save again.
5. `activate_pdf_template({ id })`.
6. `generate_pdf_document({ pdf: "<name>", data: <test data> })` and look at the PDF. Fix and repeat from 4.

**Update a template**
1. `get_pdf_template({ id })` — the current `objects` is your starting point.
2. Change the objects you need **in that full array**: keep every other object, its `fieldNo` and its attributes. Sending only the changed objects deletes the rest.
3. `save_pdf_template({ id, objects })` → check `syntaxMessages`.
4. `activate_pdf_template({ id })` → `generate_pdf_document` → look.

Settings-only changes (description, roles, package, test data): `save_pdf_template({ id, <fields> })` without `objects`; activate if runtime should see them.

**Generate for a caller**: `generate_pdf_document({ pdf, data, objectKey? })`. From a server script or app use the runtime PDF API instead (search-docs).

## What this skill does not cover

- Translating template texts: i18n models (manage-i18n).
- Feeding a template from a table, script or API automatically: connectors (manage-connectors).
- Letting an AI agent generate PDFs: the PDF AI tool (manage-ai-tools).
