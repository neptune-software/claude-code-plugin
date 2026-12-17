# Bulk translations: export and import as a file

How to move the texts and translations of one i18n model to a CSV file and back with the i18n tools. No tool reads or writes files: the client gives you the file the user provides (or the user pastes its content), you compose every save yourself, and for an export you write the CSV yourself. Read the Save rules in `SKILL.md` first.

## File layout

One row per text. Columns, in this order:

| Column | Content |
|---|---|
| `name` | The text name. A child text keeps its full name (`menu.open`). |
| `type` | The text type (`XBUT`, `XFLD`, `NOTR`, …; `list_i18n_attribute_types`). |
| `text` | The default text. |
| `description` | The text's description, empty when it has none. |
| One column per language | Header = the `locale` of an entry of the model's `locales`, spelled as there (`en`, `de`, `pt-BR`); cell = that translation. |

`maxLength` and `parent` are not in the file: an import takes them from the model.

```csv
name,type,text,description,en,de,fr
save,XBUT,Save,Save button,Save,Speichern,Enregistrer
cancel,XBUT,Cancel,,Cancel,Abbrechen,
menu,XTIT,Menu,,Menu,Menü,
menu.open,XBUT,Open,,Open,Öffnen,Ouvrir
greeting,XMSG,"Hello, ""friend""",,"Hello, ""friend""","Hallo, ""Freund""",
brand,NOTR,Neptune DXP,,,,
```

## Export

1. `get_i18n_model` by `id` or `name`; an app's own model by `application`.
2. Columns: the model's `locales`, in their order. When texts carry translations under a language the model does not list (the read shows them as extra keys such as `"he": { "text": "…" }`), tell the user and add those columns only if they want them.
3. Rows: every text, in the order the read returns them. A cell is the translation's `text`, empty when the read has none for that language. A removed translation reads as `null` (empty cell). A translation stored as an empty text is never returned, so it also gives an empty cell.
4. `NOTR` ("No translation") texts: export the row with its default text and leave the language cells empty unless they hold translations. The Cockpit does not list these texts for translation; tell translators to skip them.
5. The fallback-language column often repeats the default text: the Cockpit writes the default text into the fallback language when a text is created there.
6. An enhancement's read holds only the texts it overrides; export those. An enhancement text replaces the base text in every language, so export the base model too when the user wants the full picture.
7. Write the file with the CSV rules below. A client that cannot save files: show the CSV in a code block, or say that the model is too large for that.
8. Report the rows, the languages, the model's `updatedAt`, the `NOTR` rows and the cells a spreadsheet may change (see CSV rules).

## Import (a merge)

1. **Read the file.** Import it into the model it was exported from. Take the separator from the header row (`,` or `;`). Map `name`, `type`, `text` and `description`, and each language column to an entry of the model's `locales` by its `locale` (case-insensitive), else by `isoCode` or language name from `list_i18n_languages`. A column for a region of a listed language (`de-DE` when the model lists `de`), or a header that fits several locales (`PT`: `pt`, `pt-BR`), is the user's decision: never fold it into the listed language. Ask about any column you cannot map. Stop on broken characters (see CSV rules).
2. **Read the model twice.** `get_i18n_model({ id, locales: [] })` (`{ application, locales: [] }` for an app's own model) returns every text without translations (`name`, `text`, `type`, `description`, `maxLength`, `parent`, ids): this is what you send back. `get_i18n_model({ id, locales: ["de", …] })` returns the stored translations of the file's languages to compare with.
   - A read the client shortened is not a base for a save: the texts it cut would be deleted. Count the texts in the read and name the count in the preview.
   - If the read holds a name twice, stop and tell the user.
   - If the model's `updatedAt` is later than the one in the export report, say that changed rows may undo newer edits.
3. **Sort every row by `name`** (exact match). A row that fits several kinds counts under the first that applies, in this order:
   - **unknown**: needs a decision (empty `name`, a name that appears twice in the file, a new name that differs from an existing one only in case or surrounding spaces, a translation on a `NOTR` text that differs from the stored one, a column you could not map, a cell that looks damaged by a spreadsheet);
   - **new**: the model has no text with this name;
   - **changed**: at least one non-empty cell differs from the stored value;
   - **unchanged**: every non-empty cell equals the stored value (nothing is sent for it);
   - **empty**: no cell besides `name` has a value.

   Also count the model's texts that are not in the file: they stay as they are.
4. **Preview, then wait for the go-ahead.** The number of texts in the read and its `updatedAt`, counts per kind with up to five examples each, the languages to add, the new names, cells longer than the text's `maxLength`, and every decision you need:

   ```text
   Model: 700 texts, updatedAt 2026-12-12 09:14
   File: 703 rows; languages en, de, fr, pt (pt is not in the model yet)
   New: 3 (help_title, help_body, help_link): add them?
   Changed: 41 (save: de "Speichern" → "Sichern"; cancel: fr (none) → "Annuler"; …)
   Unchanged: 640 · Empty: 12
   Unknown: 7 (name twice: order_no; Save next to save; NOTR with translations: brand, sku; …)
   Longer than maxLength: 2 (save: fr, cancel: pt)
   Kept as they are (in the model, not in the file): 15
   Add language: pt (PT, Portuguese)?
   ```
5. **Save.** `save_i18n_model({ "i18n": { "id": "…", "locales": […], "attributes": […] } })`:
   - Right before the save, re-read with `locales: []`. If `updatedAt` or the number of texts differs from the read behind the preview, build the preview again: a save from an old read deletes the texts added since.
   - `attributes` = every text of that read, in its order (leave out `id` and `parentId`, keep `parent`), with the file's changes to `text`, `type` and `description` and the translations to set; then the confirmed new texts the model does not hold yet.
   - Send each translation under the `locale` exactly as `locales` spells it (`de`, `pt-BR`), never another spelling (`DE`, `pt-br`).
   - Never leave a text out (it is deleted), never send a text as `{ "name": … }` alone (its default text and type are lost), and never send a name twice.
   - A translation that reads as `null` was removed; sending it back as read keeps it removed.
   - `locales` only when a language is added: the stored list plus the new `{ "isoCode": "PT", "locale": "pt" }`. Left out, the stored list stays.
   - **Enhancements**: a row the enhancement does not hold is a new override of the base text in every language: ask first. For a text taken over from the base model, `text`, `type`, `description` and `maxLength` read as the base model's values: change only its translations.
6. **Check.** Re-read with `locales: [<imported languages>]`, compare every value you sent, and report:

   ```text
   Texts: 700 before, 703 after
   de: 703 of 703 texts have a translation
   pt: 698 of 703 (missing: txt_013, txt_044, …)
   Differences from the file: none
   ```

## Cell rules

| In the file | What you send |
|---|---|
| Translation cell empty | Nothing for that language: the stored translation stays. |
| Translation equal to the stored one | Nothing. |
| Translation differs from the stored one | `"de": { "text": "<cell>" }` |
| The user asks to remove a translation (by name, or with a marker agreed before the import) | `"de": null`: that language falls back to the fallback-language translation, then to the default text. Never `{ "text": "" }` to clear: users of that language would see an empty text, and reads do not show it. |
| `text`, `type` or `description` empty on an existing text | The stored value. |
| `text` changed | The new default text. When the fallback-language translation still holds the old default text, ask whether to change it too: users of a language see its translation, not the default text. |
| A name the model does not have | After the user confirms: a text with `name`, `text`, `type` (`XTXT` when empty), `description` when given, and its translations. For a dotted name (`menu.close`) ask whether it is a child: a child needs `"parent": "menu"` and a text `menu` in the model; a dot alone does not make a child. Keep names to letters, digits and `_`: that is all the Cockpit accepts in a name (it adds the parent and the dot of a child itself). |
| A text of the model missing from the file | Sent as read, unchanged. |
| A language column not in `locales` | After the user confirms, add its `{ isoCode, locale }` from `list_i18n_languages` to `locales`. Without that, the model does not list the language. |
| A name twice in the file | Stop and ask which row counts. |
| Translations on a `NOTR` row | Ask; send them only when the user wants them. |

## CSV rules that keep a round trip exact

- **Encoding**: write UTF-8 with a byte order mark, so Excel shows accented letters. On import, text such as `MenÃ¼` or `�` means the file was saved in another encoding: ask for a UTF-8 CSV ("CSV UTF-8" in Excel) instead of guessing.
- **Separator**: write commas; accept semicolons, which Excel uses in many regions.
- **Quoting**: put double quotes around a cell that holds the separator, a double quote, a line break or a leading or trailing space, and double each quote inside (`"Hello, ""friend"""`). Read quoted cells the same way.
- **Line breaks**: keep each stored text exactly as read: a real line break stays real inside a quoted cell, the two characters `\n` stay two characters. The Cockpit stores a line break as the two characters `\n`, and a real line break cuts the text in App Designer apps. When the file gives a text a new real line break, ask whether to store it as `\n`.
- **Spaces**: leading and trailing spaces are saved as sent. Spreadsheets and editors may drop them, so list a row whose only difference is surrounding spaces apart in the preview, and keep the stored value unless the user says otherwise.
- **Formulas**: a cell starting with `=`, `+`, `-` or `@` can turn into a formula when the file is opened in a spreadsheet and come back as a computed value or `#NAME?`. On export, name those cells; on import, flag cells holding `#NAME?`, `#VALUE!`, `#REF!` or `#DIV/0!`, and changes to stored texts that start with those characters.
- **Numbers and dates**: a spreadsheet can turn `007` into `7` and `1/2` into a date. They appear as changed rows in the preview: point them out.
- **Excel files**: when the client can read them, read the cell values of the sheet the user names (the first sheet otherwise), header in the first row, with the same rules. An export is always CSV.

## Size

- Every save carries every text of the model; there is no save of only some texts. The smallest save sends each text as read with `locales: []`, without ids, plus one language. In two runs with 700 texts of 22 and 26 characters of default text on average, that save was about 72,000 and 83,000 characters (102,000 and 114,000 with ids); longer texts make it larger.
- The `locales: []` read shows the size of the smallest save (about the same, less the ids). If you cannot write that much in one call, stop before the first save. Never split the texts over several saves: each save deletes the texts it does not carry.
- Reads are larger than the save. A read the client shortened is not a base for a save: count the texts in the read and name the count in the preview.
- One language per save, ids left out. Re-read with `locales: []` after each save and build the next save from that read: the new texts are in the model after the first save, so they are not added again. Tell the user up front how many saves it takes.
- After a save that fails or is cut off, re-read the model and compare its text count with the read before the save before doing anything else.

## What you cannot do

- Read or write a file without the client: with no file access, the user pastes the CSV, and you show an export in the chat (small models only).
- Produce an Excel file: an export is CSV, which Excel opens.
- Save only the changed rows: every save carries every text.
- See translations stored as an empty text: reads never return them.

When the client has no file access, or the model is too large to write out in one call, the texts are edited in the Cockpit (I18n Text & Translation).
