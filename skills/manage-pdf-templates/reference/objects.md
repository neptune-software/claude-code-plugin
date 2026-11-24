# PDF object types and attributes

Generated from the platform's `pdf-attributes.json` and `pdf-objects.json`. Each attribute is `{ grouping, attribute, value }` on the object's `attributes` array — `grouping` must be the group name shown here. Attributes in the **Function** group take their code in `script`, not `value` (see SKILL.md).

## `neptune.pdf.settings`

Parents: root (`fieldParent: 0`). Container: no.

- **Page**: `pageSize` (default `A4`), `pageOrientation` (default `portrait`), `pageMargins` (default `[40,40,40,40]`)
- **Properties**: `userPassword`, `ownerPassword`, `downloadName`
- **Permissions**: `modifying` (default `false`), `copying` (default `false`), `annotating` (default `true`)

## `neptune.pdf.defaultstyle`

Default style for the entire PDF document

Parents: root (`fieldParent: 0`). Container: no.

- **Properties**: `font` (default `Roboto`), `fontSize` — The value must be a number (e.g., 12 or 12.5) representing the font size in points., `lineHeight` — The value must be a number (e.g., 1 or 1.5) representing the line height multiplier., `bold`, `italics`, `alignment` (default `left`), `color` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `background` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `markerColor` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `decoration`, `decorationStyle`, `decorationColor` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `fillColor` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `columnGap` — The value must be a number representing the space between columns (e.g., 0, 15, 100.5)., `noWrap` (default `false`)

## `neptune.pdf.watermark`

Parents: root (`fieldParent: 0`). Container: no.

- **Font**: `bold` (default `false`), `italics` (default `false`), `color` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `opacity` — The value must be a number between 0 (fully transparent) and 1 (fully opaque) (e.g., 0.5)., `fontSize` — The value must be a number (e.g., 12 or 12.5) representing the font size in points.
- **Properties**: `text`, `angle` — The value must be a number representing the angle in degrees (e.g., 45, -30, 0)., `visible`

## `neptune.pdf.background`

Parents: root (`fieldParent: 0`). Container: yes.

No attributes.

## `neptune.pdf.header`

Parents: root (`fieldParent: 0`). Container: yes.

No attributes.

## `neptune.pdf.content`

Parents: root (`fieldParent: 0`). Container: yes.

No attributes.

## `neptune.pdf.footer`

Parents: root (`fieldParent: 0`). Container: yes.

No attributes.

## `neptune.pdf.styles`

Parents: root (`fieldParent: 0`). Container: yes.

No attributes.

## `neptune.pdf.canvas`

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper. Container: no.

- **Properties**: `x` (default `0`) — The value must be a number representing the X-coordinate (e.g., 0, 15, 100.5)., `y` (default `0`) — The value must be a number representing the Y-coordinate (e.g., 0, 15, 100.5)., `w` (default `100`) — The value must be a number representing the width in points (e.g., 100, 250.5)., `h` (default `100`) — The value must be a number representing the height in points (e.g., 100, 250.5)., `r` — The value must be a number representing the border radius in points (e.g., 0, 5, 12.5)., `color` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `lineColor` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `visible`

## `neptune.pdf.columns`

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper. Container: yes.

- **Font**: `bold` (default `false`), `color` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `fontSize` — The value must be a number (e.g., 12 or 12.5) representing the font size in points., `lineHeight` — The value must be a number (e.g., 1 or 1.5) representing the line height multiplier., `italics` (default `false`), `alignment`, `background` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `font` (default `Roboto`), `noWrap` (default `false`)
- **Margin**: `left` — The value must be an integer representing the margin size in points., `right` — The value must be an integer representing the margin size in points., `top` — The value must be an integer representing the margin size in points., `bottom` — The value must be an integer representing the margin size in points.
- **Properties**: `width` — The value must be a number (e.g., 100, 250.5), 'auto', '*', or a percentage string (e.g., '20%', '12.5%')., `style`, `columnGap` — The value must be a number representing the space between columns (e.g., 0, 15, 100.5)., `visible`, `snakingColumns` (default `false`)
- **Position**: `y` — The value must be a number representing the Y-coordinate (e.g., 0, 15, 100.5)., `x` — The value must be a number representing the X-coordinate (e.g., 0, 15, 100.5).

## `neptune.pdf.image`

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper, styles, image, qr, style. Container: yes.

- **Properties**: `src`, `fit` — The value must be an array of two numbers or bindings [width, height] (e.g., [100, 100] or [{/logo/width}, 100] or [{width}, 100])., `opacity` — The value must be a number between 0 (fully transparent) and 1 (fully opaque) (e.g., 0.5)., `width` — The value must be a number representing the width in points (e.g., 100, 250.5)., `height` — The value must be a number representing the height in points (e.g., 100, 250.5)., `style`, `alignment`, `visible`, `resizeEmpty` (default `true`)
- **Margin**: `bottom` — The value must be an integer representing the margin size in points., `top` — The value must be an integer representing the margin size in points., `left` — The value must be an integer representing the margin size in points., `right` — The value must be an integer representing the margin size in points.
- **Page**: `pageOrientation`, `pageBreak`
- **Barcode**: `isBarcode` (default `false`), `BarcodeValue`, `BarcodeType` (default `code128`), `scale` (default `3`) — The value must be a positive integer., `includetext` (default `false`)
- **Position**: `x` — The value must be a number representing the X-coordinate (e.g., 0, 15, 100.5)., `y` — The value must be a number representing the Y-coordinate (e.g., 0, 15, 100.5).
- **Cell (Table)**: `colSpan` — The value must be a positive integer representing the number of columns to span., `rowSpan` — The value must be a positive integer representing the number of rows to span., `border` — Must be an array of 4 values, each true, false or a binding such as {/order/showLeft} or {showLeft}, representing borders in order: left, top, right, bottom (e.g., [true, false, {/order/showRight}, false])., `fillColor` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `fillOpacity` — The value must be a number between 0 and 1 representing the opacity (e.g., 0, 0.5, 1).

## `neptune.pdf.ol`

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper. Container: yes.

- **Page**: `pageOrientation`, `pageBreak`
- **Position**: `y` — The value must be a number representing the Y-coordinate (e.g., 0, 15, 100.5)., `x` — The value must be a number representing the X-coordinate (e.g., 0, 15, 100.5).
- **Properties**: `visible`

## `neptune.pdf.qr`

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper. Container: yes.

- **Properties**: `foreground` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `background` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `qr`, `visible`, `fit` — The value must be an integer representing the size of the output QR code (e.g., 100).
- **Page**: `pageBreak`, `pageOrientation`
- **Position**: `y` — The value must be a number representing the Y-coordinate (e.g., 0, 15, 100.5)., `x` — The value must be a number representing the X-coordinate (e.g., 0, 15, 100.5).

## `neptune.pdf.stack`

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper. Container: yes.

- **Font**: `bold` (default `false`), `color` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `fontSize` — The value must be a number (e.g., 12 or 12.5) representing the font size in points., `lineHeight` — The value must be a number (e.g., 1 or 1.5) representing the line height multiplier., `italics` (default `false`), `alignment`, `background` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `font` (default `Roboto`), `noWrap` (default `false`)
- **Margin**: `left` — The value must be an integer representing the margin size in points., `right` — The value must be an integer representing the margin size in points., `top` — The value must be an integer representing the margin size in points., `bottom` — The value must be an integer representing the margin size in points.
- **Properties**: `width` — The value must be a number (e.g., 100, 50.5), a percentage (e.g., 50%), or 'auto'., `style`, `visible`
- **Page**: `pageBreak`, `pageOrientation`, `unbreakable` (default `false`)
- **Position**: `y` — The value must be a number representing the Y-coordinate (e.g., 0, 15, 100.5)., `x` — The value must be a number representing the X-coordinate (e.g., 0, 15, 100.5).

## `neptune.pdf.style`

Parents: styles. Container: yes.

- **Properties**: `font` (default `Roboto`), `fontSize` — The value must be a number (e.g., 12 or 12.5) representing the font size in points., `lineHeight` — The value must be a number (e.g., 1 or 1.5) representing the line height multiplier., `bold`, `italics`, `alignment` (default `left`), `color` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `background` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `markerColor` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `decoration`, `decorationStyle`, `decorationColor` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `fillColor` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `columnGap` — The value must be a number representing the space between columns., `noWrap` (default `false`)

## `neptune.pdf.svg`

Display an SVG vector image

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper. Container: no.

- **Properties**: `svg` — Must be a valid raw SVG string starting with <svg> and ending with </svg>., `fit` — The value must be an array of two numbers or bindings [width, height] (e.g., [100, 100] or [{/logo/width}, 100] or [{width}, 100])., `height` (default `100`) — The value must be a number representing the height in points (e.g., 100, 250.5)., `width` (default `100`) — The value must be a number representing the width in points (e.g., 100, 250.5)., `alignment`, `visible` (default `true`)

## `neptune.pdf.table`

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper. Container: yes.

- **Properties**: `headerRows` — The value must be a non-negative integer (e.g., 0, 1, 2)., `widths` — Must be an array of values (e.g., [100, '*', 'auto', '25%']), where each item can be a number, '*', 'auto', a percentage string, or a binding such as {/order/width} or {width}., `heights` — An array of numbers or bindings, e.g., [100, {/order/rowHeight}, {rowHeight}]. Leave empty for automatic sizing., `layout`, `style`, `visible`, `dontBreakRows` (default `false`)
- **Font**: `bold` (default `false`), `color` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `fontSize` — The value must be a number (e.g., 12 or 12.5) representing the font size in points., `lineHeight` — The value must be a number (e.g., 1 or 1.5) representing the line height multiplier., `italics` (default `false`), `alignment`, `background` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `font` (default `Roboto`), `noWrap` (default `false`)
- **Margin**: `left` — The value must be an integer representing the margin size in points., `right` — The value must be an integer representing the margin size in points., `top` — The value must be an integer representing the margin size in points., `bottom` — The value must be an integer representing the margin size in points.
- **Page**: `pageBreak`, `pageOrientation`
- **Function**: `hLineWidth`, `vLineWidth`, `hLineColor`, `vLineColor`, `hLineStyle`, `vLineStyle`, `paddingLeft`, `paddingRight`, `paddingTop`, `paddingBottom`, `fillColor`, `fillOpacity`
- **Position**: `x` — The value must be a number representing the X-coordinate (e.g., 0, 15, 100.5)., `y` — The value must be a number representing the Y-coordinate (e.g., 0, 15, 100.5).
- **Cell (Table)**: `autoColSpan` (default `false`)

## `neptune.pdf.tablerow`

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper. Container: yes.

No attributes.

## `neptune.pdf.text`

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper. Container: no.

- **Properties**: `text`, `link`, `linkType` (default `none`), `verticalAlign` (default `normal`), `style`, `visible`, `tocItem`, `width` — The value must be a number representing the width (e.g., 100, 250.5).
- **Page**: `pageOrientation`, `pageBreak`
- **Font**: `bold` (default `false`), `color` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `fontSize` — The value must be a number (e.g., 12 or 12.5) representing the font size in points., `lineHeight` — The value must be a number (e.g., 1 or 1.5) representing the line height multiplier., `italics` (default `false`), `alignment`, `background` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `font` (default `Roboto`), `noWrap` (default `false`)
- **Margin**: `left` — The value must be an integer representing the margin size., `right` — The value must be an integer representing the margin size., `top` — The value must be an integer representing the margin size., `bottom` — The value must be an integer representing the margin size.
- **Cell (Table)**: `colSpan` — The value must be a positive integer representing the number of columns to span., `rowSpan` — The value must be a positive integer representing the number of rows to span., `border` — Must be an array of 4 values, each true, false or a binding such as {/order/showLeft} or {showLeft}, representing borders in order: left, top, right, bottom (e.g., [true, false, {/order/showRight}, false])., `fillColor` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `fillOpacity` — The value must be a number between 0 (fully transparent) and 1 (fully opaque) (e.g., 0, 0.5, 1).
- **Position**: `x` — The value must be a number representing the X-coordinate (e.g., 0, 15, 100.5)., `y` — The value must be a number representing the Y-coordinate (e.g., 0, 15, 100.5).

## `neptune.pdf.textwrapper`

Sequentializes all containing text-elements

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper. Container: yes.

- **Position**: `x` — The value must be a number representing the X-coordinate (e.g., 0, 15, 100.5)., `y` — The value must be a number representing the Y-coordinate (e.g., 0, 15, 100.5).
- **Font**: `color` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `fontSize` — The value must be a number (e.g., 12 or 12.5) representing the font size in points., `background` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `bold`, `font`, `italics`, `noWrap`, `alignment`
- **Properties**: `visible`, `style`
- **Margin**: `bottom` — The value must be an integer representing the margin size., `left` — The value must be an integer representing the margin size., `right` — The value must be an integer representing the margin size., `top` — The value must be an integer representing the margin size.

## `neptune.pdf.toc`

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper. Container: no.

- **Properties**: `id`, `text`, `style`
- **Page**: `pageOrientation`, `pageBreak`
- **Margin**: `bottom` — The value must be an integer representing the margin size., `left` — The value must be an integer representing the margin size., `right` — The value must be an integer representing the margin size., `top` — The value must be an integer representing the margin size.
- **Font**: `alignment`, `background` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `bold` (default `false`), `color` — The value must be a color name (e.g., blue) or a hex color (e.g., #ff5500)., `font` (default `Roboto`), `fontSize` — The value must be a number (e.g., 12 or 12.5) representing the font size in points., `italics` (default `false`), `lineHeight` — The value must be a number (e.g., 1 or 1.5) representing the line height multiplier., `noWrap`

## `neptune.pdf.ul`

Parents: background, content, footer, header, columns, ol, ul, stack, table, tablerow, textwrapper. Container: yes.

- **Page**: `pageBreak`, `pageOrientation`
- **Position**: `y` — The value must be a number representing the Y-coordinate (e.g., 0, 15, 100.5)., `x` — The value must be a number representing the X-coordinate (e.g., 0, 15, 100.5).
- **Properties**: `visible`
