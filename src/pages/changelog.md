---
title: Changelog
description: Notable user-facing changes to Pageworks, grouped by version — newest first.
---

# Changelog

Notable changes to Pageworks that affect how you author layouts or configure the app,
grouped by the **version** each change first shipped in — check the version shown on
your install's Extension Management page, then read down to see what's new since. This
list covers **user-facing** changes only — it is not an exhaustive build log. For
what's coming next, see the [Roadmap](/roadmap).

Changes are grouped as **Added** (new capabilities), **Changed** (existing behaviour that
now works differently), **Deprecated** (things that still work but will go away), **Removed** (things you no longer need),
**Security** (changes to protect your license and data), and **Fixed** (corrected defects).

## Unreleased

Merged and slated for the next version — not yet on AppSource.

### Added

- **A warning when only the first document will print.** Validation, the Layout Studio preview and Check Layout say which `data-each` to add. Printing and publishing are not blocked.
- **One font for the whole document.** Write `<template style="font-family: Source Serif 4">` and the body, headers, footers and positioned regions print in that font. An element with its own font keeps it. Only `font-family` can be set on `<template>`.
- **The template checker warns about two things that do not print.** `LF-TABLETEXT`: text directly inside a `table` or `tr`, outside a cell. `LF-INLINESTYLE`: alignment, padding, background, border or margin on `span`, `strong` or `em`; put those on a `p`. Existing layouts may show the new warnings. Neither warning changes the output or stops a print or a publish.
- **A lone block `width` now gets a warning.** A percentage `width` on a table, `div` or `section` only works when a neighboring block declares one too. Validation now says so (`LF-WIDTH`).
- **Layout Studio has a Check Layout action and shows warnings after a successful Regenerate.** Check Layout lists every error and warning for the current template without running the report again.
- **The Layout Studio preview warns when a `height="auto"` layout falls back to normal pages.**
- **Layout Studio has a Refresh Data action.** Regenerate reuses the report data captured earlier. Refresh Data runs the report again.
- **Render telemetry covers more.** The render events (LF0001, LF0002) now say whether the render came from a print or from design time (`renderKind`), which report action started it (`reportAction`) and how many documents the dataset holds (`documentCount`). Layout Studio previews, external API renders and failed dataset captures now log render events too. A new event, LF0018, logs each layout saved through the external API or Layout Studio. It carries no layout name.
- **Errors raised while rendering are now reported to your telemetry.** Errors such as an unreadable barcode value or a missing image now send the Pageworks error code, the report and the layout name as event LF0002. The event never contains data from the document.
- **License checks now send telemetry to the publisher, refused prints included.** Each check reports whether it was allowed or refused, why, and whether it came from a print, a Layout Studio preview or the external API. It carries your tenant ID and environment name, and no company name, license key or document data. Every telemetry event now also says whether it came from Microsoft-hosted infrastructure. License decisions and report output do not change.

### Changed

- **Numbers and dates now follow the report's Format Region. This can change existing output.** For example, a number format that printed `1,137.50` now prints `1.137,50` on a German region. Each document of a print run uses its own region. A US region prints numbers as before.
  - Totals, `data-if` and `format=` now work with German and other local numbers.
  - Date formats on date columns now work on every region, US included. Before, the date printed unchanged.
  - Custom dataset fields follow the region too.
  - Running totals without `format=` print the region's decimal separator, without a thousands separator.
  - `<Standard Format,9>` always prints the neutral form, for example `1137.5`. Use it for values that a machine reads.
  - The template checker warns (`LF-BARCODE-FORMAT`) when text in a barcode font has another number format.
  - A narrow no-break space in layout text now prints as a normal space in the built-in fonts.
  - Month and weekday names in a print run that mixes regions can still follow the last region.
- **A table's `margin-bottom` now replaces the 8 pt gap below it.** Before, the margin was added to that gap. Layouts that already set `margin-bottom` on a table now print 8 pt less space below that table. Tables without `margin-bottom` print as before.
- **The layout check treats a font taken from a surrounding element like the print does.** A font name that does not exist is still an error. A missing bold or italic file, or a character the font cannot print, is a warning, because that text prints in the default font.
- **The layout check judges a paragraph's own font in the style the paragraph prints.** A bold or italic block around a paragraph whose own font has no regular file is now blocked at publish. Such a layout already failed when printed.
- **A font can print at most 255 different characters in one document, for each of regular, bold, italic and bold italic.** A font set on a block, a table or the whole document covers more text, so a document can reach this limit and stop with an error.
- **Top-level inline tags now share a line.** `span`, `strong`, `em` and `br` next to each other directly in the body, a header, a footer or a region print as one paragraph, as in HTML. Use `p` or `br` to stack them. Uploaded layouts may move.
- **A lone `span`, `strong` or `em` outside a paragraph no longer keeps its own alignment, padding, background, border or margin.** Put those on a `p`. A lone `strong` or `em` there now prints bold or italic.
- **Keep-together warnings now count blocks that hold only text.**
- **The Validate Layout page can be found through search.**
- **Set as Default Layout accepts only Pageworks layouts that the current company can use.**
- **The Pageworks External Layout API permission set now works at two levels.** With Microsoft's LOGIN set and this set, a user can make the read, filter and schema calls. Creating, changing and deleting through the API pages, publishing and rendering also need Microsoft's D365 BASIC set. Read rights on report data still come from the user's own permission sets.

### Fixed

- **This fix can change existing output.** Inside a repeating section, `{{DataItem.Column}}` now prints the value of the current row, not the first row of the print. Where the current row or document has no value, it now prints blank. See [Which row a value comes from](/reference/template-language#which-row-a-value-comes-from).
- **A line without its own related row now prints blank,** also on a single-invoice print.
- **A repeating section over the document that is only in a positioned region no longer changes the page body.**
- **`data-page-context="true"` on a table row now works,** and positioned regions follow page context too.
- **A font set on an element now reaches everything inside it.** Layouts that set a font on the body, a header, a footer, a region, a block or a table will look different, and lines and pages may break in other places. To keep the old look, set the font on the child elements that should use it.
- **Table rows with a background no longer show thin light lines** in some PDF viewers. A faint line can still show next to a border.
- **Previews and API renders no longer change your data,** such as "No. Printed". Reports that run a codeunit and check its result cannot be captured.
- **Loose text next to blocks now prints.** Existing layouts that contain such text will look different.
- **The layout validator returns warnings when a layout has no errors.**
- **Background colors and borders now cover the whole padded box,** and never cover text. A border on a header or footer paragraph now takes up space, so the content around it can move.
- **Borders on headings in headers and footers, and borders and padding on headings in positioned regions, are now accepted.**
- **Publishing no longer replaces a layout that is not a Pageworks layout, or that belongs to another company.** The external layout API returns `layoutNameInUse`.
- **Publishing over an all-companies layout keeps it for all companies.**
- **A table in a positioned region no longer leaves blank space for content it does not draw.**
- **Render diagnostics no longer report problems that are not there** for content next to a table row or inside a region.
- **A `height="auto"` page that cannot hold its content on one page now falls back to normal pages.**
- **A kept-together block with side-by-side columns now counts the tallest column, not all columns added up.**
- **A table without rows no longer pushes the footer down.**
- **A QR code in a header or footer table cell is now printed.**
- **A table in a padded column of a header or footer now starts in the right place.**
- **A Code 128 value that is not plain ASCII now fails with a clear message.**

## 1.0.158.0 — 2026-12-09

### Changed

- **Layout validation now warns once for each character a font cannot draw.** The warning names the character, its code, the font and style, and where it is used. It covers text in a chosen font as well as default text. Before, it warned once per paragraph, for default text only. Rendering and the Layout Studio preview no longer show this warning; it comes from Validate Layout and publishing, and it never blocks publishing.
- **A PNG file that is cut short is now rejected with an error that says the image is damaged.** Before, such a file could print with part of the image missing. A damaged PNG whose chunk length or image size is out of range now gets the same error, instead of "Arithmetic operation resulted in an overflow."
- **Transparent PNG images load faster on first use.**
- **When an image cannot be used, the error now names the image and says how to fix it.** A PNG file whose bit depth the PNG standard does not allow for its color type is now rejected with that error instead of printing as a wrong image.
- **Very wide transparent PNG images are now rejected with an error that names the image.** A typical PNG with transparency can be up to 124,999 pixels wide.
- **Faster rendering for layouts with many data bindings.** Pageworks now reads each dataset value it needs once per document, instead of searching the dataset again for every field placeholder. On an invoice layout with many header fields, rendering takes about 40% less time. The printed document is unchanged.

## 1.0.150.0 — 2026-12-08

### Added

- **A license can be removed in Business Central.** A license admin can choose **Remove license** on the license page in a production environment. It deletes the license key and license status from that environment, so another key can be entered or a new order placed. Company assignments stay. A suspended or blocked license cannot be removed.
- **New license statuses.** The license page now tells apart a license that no longer exists, a blocked license, and a license that is not active in any environment. A license that no longer exists can be ordered again.

### Changed

- **A suspended or blocked license stays locked.** It stays locked until the licensing service confirms it again. An outage, or turned-off web requests, no longer starts a grace period after it. The same applies after a license has expired, no longer exists, is not a license for this app, or is not active in any environment.
- **Each license status names the next step.** For example, "registered to another environment" says which two values to send to the publisher.

## 1.0.142.0 — 2026-12-07

### Added

- **A template can now render as one page that grows with its content.** Put `height="auto"` on the `<template>` element. The page keeps its page size height as the minimum and gets taller when the content needs more room. The footer and `bottom` regions sit at the bottom of the grown page, the header and top regions stay at the top, and the page count is 1. A `bottom` region adds its height plus its inset to the page, and the largest one counts. A template with `height="auto"` cannot contain a page break (`data-break`). When the content needs more than 14,400 pt, the document prints on normal pages as before and a warning goes to telemetry.

### Changed

- **The demo invoice's VAT Breakdown amounts now print with two decimals.** A whole-number amount such as 964 now prints as 964.00 instead of 964.
- **Table cells now show all of their content.** A table cell that holds more than one child, for example inline text followed by a `div`, or two `div`s, used to show only one of them and drop the rest without a message. Every child now renders, top to bottom in the order you wrote it, in the document body and in header and footer rows. The row grows to fit all of it and still never splits across a page. A template that only looked right because content was dropped will now show that content. The demo invoice now shows its VAT Breakdown. Cells with a single child are unchanged. A cell with a row span, and positioned region tables, are not covered yet. In a positioned region table, such a cell already reserves the height of all its content but still shows only one child, so it can leave blank space. This also fixes nested tables inside several blocks of one cell.
- **A table that sets `margin-top` now starts 4 pt higher than before.** The table's `margin-top`
  used to come on top of a fixed 4 pt gap. It now replaces that gap. Each such table moves up 4 pt,
  so content below two or three of them moves up 8 pt or 12 pt, and a page break can move. To keep
  the old position, add 4 pt to the table's `margin-top`. Tables without `margin-top` do not move.
- The sandbox overlay is now always drawn on top of page content. It now also shows on dark
  backgrounds.
- The watermark entry in the diagnostics geometry list now comes last on each page.
- A PDF that contains a barcode now starts with the header `%PDF-1.5` instead of `%PDF-1.4`.
- **Clearer wording in messages, captions and tooltips.** The Format Expression teaching tip now states which formats are supported. The glyph-limit message names the limit of 255 characters per style. The messages for a data-if condition with a running-total token, a CFF font, CJK text and unsupported characters now use plain wording. The script class "Deferred CJK" is now called "CJK". Several tooltips and font descriptions now use plain wording.

### Fixed

- **A table's `margin-top` now replaces the 4 pt gap above it, so a table can reach the top page edge.** A table with a row background and `margin-top: 0` now starts flush with the top of the page. Tables without `margin-top` keep the 4 pt gap.
- **`margin-top` and `margin-bottom` on a table now work in headers and footers.** Before, a table
  `margin-top` there failed validation with an `LF-UNSUP` error and was ignored when rendering.
- **Margins and padding now accept a bare `0`.** `margin-top: 0` and `padding: 0` no longer need a unit.
- **Text in PDFs that use custom fonts can be copied and searched.** Text printed in a chosen,
  uploaded or built-in font (including the MICR font) now copies, searches and reads aloud exactly
  as printed, so accounts-payable tools and screen readers get the customer, address, line and
  amount text. A character the font does not have prints and copies as "?". Barcodes copy as the
  value they encode, for example the invoice number.
- **Common punctuation and currency signs no longer fail a custom-font render.** A document
  whose data contains punctuation such as an em dash, or a currency sign such as the euro
  sign, in a text run with a chosen font now renders instead of failing. Invisible
  direction-control characters are still rejected. A character the font does not have prints
  as "?" (or the font's missing-character box). Switching to another font for single
  characters is not part of this change.
- **Uppercase text now covers more letters.** The uppercase text transform previously left
  letters such as "ł", "ź", "ș" and "ґ" in lowercase. It now uppercases every letter in
  Latin Extended-A (for example "Łódź" prints as "ŁÓDŹ"), the Romanian letters "ș" and "ț",
  the Greek and Coptic block with accents kept ("ά" prints as "Ά"), and the Ukrainian "ґ".
- **"ß" prints as "SS" when uppercased.** Right-aligned and wrapped text measures it as two
  letters. The long s "ſ" prints as "S", and the dotless "ı" prints as "I". The text value in
  your document is never changed.
- **Letters with no single-letter capital stay as they are.** This includes the micro sign
  "µ" and letters such as "ĸ" and "ŉ".
- **Text after a missing character in a custom font is positioned correctly.** When a custom
  font has no glyph for a character, Pageworks draws a "?" in its place. The text that
  follows now starts where that "?" ends, so it no longer overlaps or leaves a gap.
- **Stylesheet text no longer prints on a document.** A `<style>` or `<style-sheets>` element
  placed inside a section or a block used to print its stylesheet text on the page. It is now
  left out of the rendered document.
- **Layouts you already published keep working.** They stop printing that text, and you do not
  need to change anything.
- **A misplaced style declaration is now reported when you validate or publish.** Re-publishing a
  layout that holds a `<style>` or `<style-sheets>` element in the wrong place now fails with an
  `LF-UNSUP` error. The message names the element and the places that are allowed: directly under
  the template root, or directly inside the header, body, footer, continuation header or
  continuation footer.
- **Number format pictures no longer crash and are honored as written.** A picture such as
  `<Precision,2:2><Integer Thousand><Decimals>` used to fail with "Index was outside the bounds of
  the array". It now prints the number as the picture says, thousands separators included.
  Decimal output uses '.' as the decimal separator and ',' as the thousands separator in every
  language. **A negative amount, for example a credit amount, prints without its minus unless the
  picture contains `<Sign>`, as in Business Central.** `<Precision,min:max>` with min larger than
  max rounds to max and pads to min. Precision and `Decimals,n` are limited to 25. A picture the
  layout cannot apply gets a validation error, and the value prints as its raw text. Running totals
  on pre-formatted text columns (`data-accumulate`) remain unsupported.

### Security

- **Users who hold only the Pageworks permission set can no longer change default report layouts on
  the Report Layouts page.** The set no longer grants direct access to report layouts and report layout
  selections. Set a layout as default from the Pageworks Layout Studio instead, or assign a permission
  set that grants report layout selection, such as D365 BASIC. If you made a copy of the Pageworks
  permission set, the copy keeps the old direct grants on the two layout tables; remove them from the
  copy. Publishing a layout through the external layout API (publishLayout) still needs the Pageworks
  permission set, or a set that grants more, in addition to the Pageworks External Layout API
  permission set.

## 1.0.123.0 — 2026-11-26

### Added

- **Automatic fallback font for text Helvetica cannot show.** Text with no font set now
  prints in the bundled Source Sans 3 when it contains a character Helvetica cannot show,
  such as "ń". All four styles are supported. You do not need to change any template.
  See [Automatic fallback font](/guides/fonts#automatic-fallback-font).
- **The switch happens per run of text.** One such character moves the whole run to Source
  Sans 3. In "Café Maroń", both words print in Source Sans 3.
- **A font-family you set is never replaced.** Text with a font-family set does not switch.
  A font-family on a block does not pass down to child blocks. Only inline children inherit
  it. A paragraph inside a div with a font-family uses the default font, so it can switch.
- **Characters Source Sans 3 also lacks still print "?".** This includes CJK, emoji, and
  some rare letters. Each render that prints "?" is counted, with a reason, in the
  publisher's telemetry.
- **Limit of 254 distinct characters.** Per document and style, at most 254 distinct
  characters print in Source Sans 3. After that, extra characters print "?".
- **Copied text is correct.** Text copied out of the PDF from a switched run gives the
  right characters.

### Changed

- **The design-time characters warning is narrower.** It now appears only for characters
  that neither Helvetica nor Source Sans 3 can show.
- **Literal text under the font-family "Helvetica" or "Arial" no longer gets that
  warning.** Those names are not registered fonts, so such a template already fails with a
  "font not found" error. This release does not change that error.

## 1.0.122.0 — 2026-11-26

### Security

- **License answers are signed and checked.** The licensing app signs every answer, and
  Pageworks checks the signature before it renders. Pageworks refuses an answer that is
  unsigned, altered, or meant for another app, environment, or company. The publisher
  receives a short event when this happens. The event never contains a key, token, or
  signature.
- **Company assignments and stored license state are protected.** The licensing app signs
  what it stores. If someone edits the stored data, Pageworks ignores it and asks the
  licensing service again.
- **A removed environment leaves the whitelist at once.** When an environment is removed
  from the whitelist, the change takes effect the next time Pageworks reads the list.
- **A license that has expired is refused.** Pageworks checks the expiry date on every
  render, so an expired license is no longer valid even when the last check was recent or
  the licensing service cannot be reached.
- **Every build is checked.** Each build now fails if it contains the setting that turns
  the license check off for local development.

### Changed

- **Pageworks now requires licensing app version 1.1 or later.** The update installs it
  together with Pageworks.
- **One grace period for every outage.** When the licensing service, the key vault, or the
  whitelist cannot be reached, Pageworks keeps working for 48 hours after the last
  successful check. Before, the period was 7 days for the licensing service and 72 hours
  for the whitelist. The publisher can set another period for the product. An environment
  that has never completed a check gets no grace period.

### Deprecated

- **The older procedures that register a product with the licensing app.** They are
  deprecated, and the values you pass to them are ignored. Call `Register()` instead. The
  product details now come from the product's entry in the key vault.

## 1.0.94.0 — 2026-11-20

### Added

- **A searchable licenses list.** Search for "license" in Business Central and open
  **Stefan Maron Consulting Licenses**. The list shows one row per product that uses the
  licensing app, with its status, expiry date, and assigned companies out of the limit.
  Open a row to see that product's license, order a license, or enter a key. The list is
  read-only.
- **A confirmation before an order is sent.** After you fill in the order form and choose OK,
  Business Central asks you to confirm. It says the order is legally binding, for a 12-month
  license that renews every year and is invoiced in advance. It also links to current pricing
  and to the contact page for anyone who is not sure yet. If you decline, nothing is sent and
  the order form stays open with your entries.

### Changed

- **The license page title names the product.** The page is now titled "Pageworks License"
  instead of "License".
- **The license page no longer appears in search.** Use the new licenses list instead.
- **The "choose the app" menu is gone.** Every way into the license page now opens it
  directly for the right product.
- **Order and Check now are on the license page's action bar.** The list of companies now
  uses the full width of the page, below the company fields.

## 1.0.87.0 — 2026-11-19

### Added

- **Licensing through Keygen.** Pageworks now gets its license from a separate app,
  Stefan Maron Consulting Licensing, which installs with Pageworks. You can order a
  license inside Business Central and get an invoice by email, or enter a license key you
  already have. A license belongs to one environment. By default it covers up to 3
  companies, and you choose which companies use it on the license page. Sandbox
  environments are free: every render there carries a watermark. Production environments
  without a valid license are blocked from rendering. See the
  [Licensing guide](/guides/licensing).

### Removed

- **Spare Brained Licensing and Lemon Squeezy are no longer needed.** Pageworks does not
  use them any more. You may uninstall the Spare Brained Licensing app from your
  environments.

## 1.0.68.0 — 2026-08-03

### Fixed

- **A newly added custom dataset field now appears in Layout Studio right away.** Before,
  a field added through the dataset field configuration showed up in the field picker and
  the live preview only after you closed and reopened Layout Studio. The configuration
  screen now opens as a dialog, and closing it refreshes the preview and the available
  fields, so you can use the new field without leaving Layout Studio.

## 1.0.65.0 — 2026-07-17

### Added

- **External API for layout-development tools.** Build a layout-development tool
  against Pageworks over the standard Business Central API — discover which reports
  you can build against, render draft template text against a report and get back a
  document with nothing saved (optionally with structured diagnostics and computed
  layout geometry for automated verification, via `renderTemplateWithDiagnostics`),
  discover which data a report exposes before you filter or bind to it, manage Fonts,
  Stylesheets, Blocks, Page Sizes, and Images with full create/read/update/delete, and
  publish a finished template as a real, selectable report layout. Governed by its own
  dedicated, minimal permission grouping. See [External API for layout-development
  tools](/reference/external-layout-api).
- **Dataset Fields — add fields to a report's dataset without a developer.** Pull data
  from any table already reachable from a report's own data into the dataset as new,
  bindable columns — pick a target table, define the match (or, for a single-record
  target table, skip the match entirely — see below), choose which fields to pull (with
  optional formatting and Count/Sum/Average/Min/Max aggregation across matches). A
  Media/BLOB field pulled this way works directly as an `<img>` source. See
  [Adding fields to a report's dataset](/guides/dataset-fields).
- **Dataset Fields bindings can now skip the match entirely for single-record targets.**
  A binding needs no Link Fields at all when the target table only ever has one relevant
  record (e.g. Company Information) — it resolves via a stored filter, or, absent one,
  the target table's first record. A new readiness signal (`isRenderReady` /
  `selectionBasis` at the API level) makes which mechanism a binding uses visible before
  you render, rather than a surprise. See [Adding fields to a report's dataset](/guides/dataset-fields).
- **`buildFilterParams` — build a request-page filter without hand-authoring XML.** Some
  reports require filter information before they can render; this new action builds
  valid `RequestPageParameters` XML from a plain list of field filters, ready to pass
  into `renderTemplate`. See [External API for layout-development tools](/reference/external-layout-api).
- **Caption/label binding — `{{ColumnCaption}}`.** Bind a report column's caption (its
  field label) instead of its value by appending `Caption` to the column name — each
  column's caption is independently addressable. See
  [Template language reference → Bindings](/reference/template-language#bindings).

### Changed

- **Faster rendering across typical documents.** Internal improvements to the core
  render path cut render time by up to 50% in our own benchmarks on typical
  multi-line documents, with output verified byte-identical to before — no template
  changes needed to benefit.
- **Page Size card reorganized by unit.** The custom page-size card now groups its
  geometry fields by unit (Millimeters / Inches / Points), each listing every
  dimension together, instead of grouping by dimension with all three units
  interleaved. Editing any field still updates the others automatically; no change to
  the underlying values or behavior.
- **Render-failure telemetry (`LF0002`) carries more diagnostic detail.** A failed
  render's telemetry event now includes the failing element's location and a finding
  count alongside the existing error code, so a failure can be diagnosed without
  needing the document's data. See [Telemetry](/guides/telemetry).

### Fixed

- **Dataset Fields now resolve at render time.** A field added via Dataset Fields
  (client or API) now correctly reaches `discoverDatasetSchema` and renders in a
  template — previously the configuration was accepted and validated but never
  consumed downstream. See [Adding fields to a report's dataset](/guides/dataset-fields).
- **Clearer error for a report that requires filter input.** A report that cannot
  produce data without filter information now fails with an accurate `invalidFilter`
  error naming the actual cause, instead of a misleading message that read like a
  missing-layout problem.
- **Custom and subsetted fonts no longer wrap lines too early.** Text styled in a
  custom font (including a barcode or MICR font, which are far narrower than the
  default font at the same point size) could wrap before it needed to, because line
  wrapping was measuring against the default font's metrics instead of the actual
  font in use. Existing layouts render unaffected unless they used a custom font.
- **Layout Studio no longer crashes while typing a Block parameter.** Typing a
  parameter into a Block include (e.g. `key=`) with the value not yet entered could
  crash the editor's live preview mid-keystroke. Fixed.

## 1.0.50.0 — 2026-07-13

### Fixed

- **Licensing-verification edge case.** A licensing check could incorrectly report a
  properly licensed environment as unlicensed under some Microsoft Entra tenant
  configurations. Fixed.

## 1.0.49.0 — 2026-07-12

### Added

- **Conditional display with `data-if`.** Show or hide an element based on a bound value:
  `data-if="{{Column}}"`, `data-if="{{DataItem.Column}}"`, or negated `data-if="!{{Column}}"`.
  The element is hidden when the value is empty, numeric zero, or the literal `false` —
  and a hidden element takes up no space (no blank gap). Combine it with `data-each` to
  filter individual rows, e.g. drop a tax line when its amount is zero. See
  [Template language → Conditional display](/reference/template-language#conditional-display-data-if).
- **Reusable Blocks with parameters.** A Block can now take parameters at the include site
  — `{{> lineItems item=ItemNo desc=Description qty=Quantity amount=LineAmount}}` — so one
  Block can be reused across reports whose datasets use different field names. Inside the
  Block, reference each parameter with the `{{$name}}` placeholder. Unquoted values are
  dataset field references; quoted values (`note="N/A"`) are literals. A plain
  `{{> name}}` with no parameters behaves exactly as before. See
  [Template language → Reusable Blocks with parameters](/reference/template-language#reusable-blocks-with-parameters).
- **Custom page sizes.** Define your own named page sizes as data in the client, then
  reference one by name with `page-size="MyName"`. Dimensions and margins can be entered
  in **millimetres, inches, or points** — enter whichever unit you prefer and the others
  are computed for you. A4 and Letter ship built in. See
  [Template language → Custom page sizes](/reference/template-language#custom-page-sizes).
- **Insert picker in Layout Studio.** Browse and insert dataset fields, Blocks, images,
  and fonts from the editor without memorising token syntax — inserted at the cursor in
  the Studio editor. See [Using the insert picker](/guides/using-the-insert-picker).
- **Database-backed shared styles.** Define named style classes once — inline `style="..."`
  on an element, a template's own `<style>` block, or a registered, reusable stylesheet
  asset — instead of repeating `style="..."` everywhere. Corporate colors and typography
  set once, used everywhere, adjustable in one place. A per-property cascade resolves
  inline > `<style>` block > registered stylesheet across a 22-property allowlist.
  Registered stylesheets follow the same Copy / Customize / Revert lifecycle as Blocks and
  fonts. See [Shared styles guide](/guides/styles).
- **1D barcodes with render-time auto-encode.** Bind a raw value (an item number, a GTIN)
  to text styled in a built-in barcode font — Code 39, Code 128, or EAN-13 — and Pageworks
  auto-encodes it for you at render time; no manual encode call required. The framework is
  extensible for a developer to add a symbology of their own. See
  [Barcodes guide](/guides/barcodes).
- **QR codes — the `<qr>` tag.** Render a scannable, vector QR code with a single
  `<qr value="{{...}}" />` tag bound to any dataset field, with an adjustable
  `ec-level`. See [QR codes guide](/guides/qr-codes).
- **Check printing — built-in MICR E-13B font.** Author a MICR line (routing, account,
  check number, plus the four control symbols) as ordinary styled text — at `font-size:
  36pt` the glyphs render at the exact ANSI X9.27 physical dimensions check-processing
  equipment expects. See [Fonts shipped with Pageworks](/guides/fonts).
- **Built-in general-purpose text fonts.** Every install now seeds baseline
  `Extension`-scope fonts (Source Sans 3 and Source Serif 4, all four style variants) — a
  working, professional-looking document out of the box with no font upload required. See
  [Fonts shipped with Pageworks](/guides/fonts).

### Changed

- **Layout file extension normalized to `.pageworks`.** The layout file extension is now a
  single `.pageworks` (previously the double `.pageworks.html`, which was unreliable for
  report-layout MIME derivation). Existing layouts are unaffected; new layouts should use
  the single extension.

## 1.0.38.0 — 2026-07-10

### Changed

- **"Partials" renamed to "Blocks" in the client.** User-facing captions, tooltips, and
  messages now say "Blocks" throughout. No effect on the `{{> name}}` include syntax.

### Added

- **Discoverable font upload workflow.** An improved, easier-to-find path for uploading a
  custom font asset from the client.

### Fixed

- **`<img>` / `<hr>` now honor asymmetric column insets.** Horizontal insets on a
  containing column are respected for these elements, matching other content.
- **Demo layout file uses a single `.pageworks` extension.**

## 1.0.29.1 — 2026-07-09

### Fixed

- **A `<table>`'s own padding, margin, and border now apply inside a `<region>`.**
  Previously these were ignored for a table nested inside a fixed-position region.

## 1.0.26.0 — 2026-07-09

### Changed

- **Table cells no longer add implicit padding.** `<td>`/`<th>` cells now render with no
  built-in padding, so cell spacing is fully under your control via `style` — existing
  layouts that relied on the old implicit spacing may need explicit padding added.

## 0.8.24.0 — 2026-07-08

### Added

- **Initial release.** Author report layouts as text templates (an HTML subset) with data
  bindings (`{{Column}}`, `{{DataItem.Column}}`), repeating sections (`data-each`),
  reusable Blocks (`{{> name}}`), and design-time validation that reports clear finding
  codes. Includes the **Layout Studio** editor with live preview for building and adjusting
  layouts without writing AL.
- **Images and logos.** Embed images with `<img>`, including dataset-bound images, with
  control over sizing, fit, and alignment. Extensions can supply their own images.
- **Custom fonts.** Embed custom fonts and register fonts from an extension, with support
  for non-Latin scripts (e.g. Cyrillic and Greek).
- **Invoice-grade documents.** Engine-computed carryover and running totals
  (brought-forward / carried-forward), repeating group headers, value formatting controls,
  double-rule borders on totals rows, and fixed-position `<region>` elements.
- **Box model.** Blocks support padding, vertical spacing between blocks, and coloured
  borders, for finer control over spacing and framing.
- **Richer table cells.** `<td>`/`<th>` gained `colspan`, `rowspan`, `vertical-align`,
  and the ability to nest block content inside a cell (e.g. a small key/value grid within
  one cell).
- **Side-by-side block flow.** Place blocks, tables, or sections next to each other by
  giving them a `width` (e.g. two halves at `width: 50%`) on `<table>`, `<div>`, or
  `<section>`, instead of everything stacking top to bottom — useful for headers with a
  logo on one side and address on the other. See
  [Template language](/reference/template-language).

### Fixed

- **Header and logo bands across page breaks.** Repeated header/logo bands no longer
  collide with continuation content on multi-page documents.

---

*Detailed changelog tracking begins with the entries above; version numbers are the
value shown on your install's Extension Management page.*
