# What's New

Curated highlights of the latest Pageworks capabilities — what you can now do, and where to
learn more. For the complete, terse technical change record, see the
[Changelog](/changelog).

## This release

### Numbers and dates follow your Format Region

Numbers and dates now print and read the way the report's Format Region writes them. A German
document prints `1.137,50` where earlier releases printed `1,137.50`. **Check your layouts if
you use a region other than US**, because output can change.

→ [Numbers and dates](/reference/template-language#numbers-and-dates-follow-the-format-region)

### One font for a whole document

A font set on an element now applies to everything inside it, and you can set one font on
`<template>` for the whole document. Layouts that set a font on a block or table will look
different.

→ [A font applies to everything inside the element](/reference/template-language#a-font-applies-to-everything-inside-the-element)

### Each document in a print run shows its own values

Repeated sections now print the values of their own row. Pageworks also warns you when a layout
prints only the first of several documents.

→ [Which row a value comes from](/reference/template-language#which-row-a-value-comes-from)

### Check a layout in Layout Studio

**Check Layout** lists every error and warning, **Refresh Data** runs the report again, and a
successful Regenerate shows warnings.

→ [Validation workflow](/getting-started/onboarding)

## Earlier releases

### Highlights of 1.0.158

### Faster rendering for layouts with many data bindings

Pageworks now reads each dataset value once per document, instead of searching the dataset
again for every field placeholder. On an invoice layout with many header fields, rendering
takes about 40% less time. The printed document is unchanged. Transparent PNG images also
load faster the first time they are used.

→ [Template language reference](/reference/template-language)

### Clearer errors for images that cannot be used

When an image cannot be used, the error now names the image and says how to fix it. This
covers a PNG file that is cut short or damaged, a PNG whose bit depth the PNG standard
does not allow for its color type, and a transparent PNG that is too wide. Before, such a
file could print with part of the image missing or as a wrong image.

→ [Template language reference](/reference/template-language)

### One warning for each character a font cannot draw

Validate Layout and publishing now warn once for each character that a chosen font cannot
draw. The warning names the character, its code, the font and style, and where it is used.
It covers text in a chosen font and default text. It never blocks publishing.

→ [Fonts guide](/guides/fonts)

### Highlights of 1.0.142 and 1.0.150

### Remove a license and order again — Licensing

A license admin can now choose **Remove license** on the license page in a production
environment. It deletes the license key and status from that environment, so you can
enter another key or place a new order. The license page also tells apart a license that
no longer exists, a blocked license, and a license that is not active in any environment,
and each status names the next step. A suspended or blocked license stays locked until the
licensing service confirms it again.

→ [Licensing guide](/guides/licensing)

### One page that grows with its content — `height="auto"`

Put `height="auto"` on the `<template>` element and the document renders as a single page.
The page keeps its page size height as the minimum and gets taller when the content needs
more room. The header and footer stay in place at the top and bottom.

→ [Template language reference](/reference/template-language)

### Table cells show all of their content

A table cell with more than one child, for example inline text followed by a `div`, now
shows every child in the order you wrote it. Before, only one of them printed. The demo
invoice now shows its VAT Breakdown.

→ [Template language reference](/reference/template-language)

### Copy and search text in PDFs with custom fonts

Text in a chosen, uploaded or built-in font now copies, searches and reads aloud as
printed. Common punctuation such as an em dash and currency signs such as the euro sign
now render with custom fonts.

→ [Fonts guide](/guides/fonts)

### Licensing through Keygen — order inside Business Central

Pageworks now gets its license from a separate app, Stefan Maron Consulting Licensing,
which installs together with Pageworks. You can order a license inside Business Central
and get the invoice by email, or enter a license key you already have.

- One license covers one production environment, with 3 companies included. You choose
  which companies use it.
- Sandbox environments are free. Every render in a sandbox carries a watermark.
- Spare Brained Licensing and Lemon Squeezy are no longer needed. You may uninstall the
  Spare Brained Licensing app.

→ [Licensing guide](/guides/licensing)

### Build layout tooling against Pageworks — External layout-development API

Pageworks now exposes a dedicated Business Central API for external layout-development
tools — discover which reports you can build against, render draft template text and
get back a document with nothing saved (optionally with structured diagnostics and
computed layout geometry for automated verification, no PDF rasterization needed),
discover a report's available data before you bind to it, manage every asset type
(Fonts, Stylesheets, Blocks, Page Sizes, Images) with full CRUD, and publish a finished
template as a real, selectable report layout. Everything a layout-development tool
needs, over the wire, with no interactive session required and its own dedicated,
minimal permission grouping.

→ [External API for layout-development tools](/reference/external-layout-api)

### Add a field to a report's dataset without a developer — Dataset Fields

Need one more field on a layout than the report already exposes — a customer's phone
number, an item's vendor, a company logo? Point at a related table already reachable
from the report's own data, define how a report row matches a record there (or, for a
single-record table like Company Information, skip that step entirely), and pick the
fields you want — with optional aggregation across matches, and a Media/BLOB field
(a picture) usable directly as an `<img>` source. No AL required, and it now reaches a
template and the Insert Picker's Custom tab.

→ [Adding fields to a report's dataset](/guides/dataset-fields)

### Build a request-page filter without hand-authoring XML — `buildFilterParams`

Some reports need filter information before they'll produce any data — previously that
meant hand-authoring `RequestPageParameters` XML yourself. A new action builds it for
you from a plain list of field filters, ready to pass straight into `renderTemplate`.

→ [External API for layout-development tools](/reference/external-layout-api)

### Faster rendering, no changes needed

Core rendering got noticeably faster this release — up to 50% lower render time on
typical multi-line documents in our own benchmarks, with output verified
byte-identical to before. Nothing to configure; every existing layout just renders
quicker.

### Set your corporate look once — Shared styles

You no longer have to repeat `style="..."` on every element or hunt through templates when a
customer changes their brand color. Define a stylesheet of named classes — your corporate colors,
your heading typography — as a reusable, registered asset, then reference it by name from any
template. Change the stylesheet once and every invoice, statement, and packing slip that uses it
picks up the change on its next render. Stylesheets follow the same familiar
Copy / Customize / Revert lifecycle as Blocks and fonts, so a consultant can adjust a customer's
baseline look without forking a single template.

→ [Shared styles guide](/guides/styles)

### Drop a barcode onto a document — 1D barcodes

Pageworks now ships an extensible barcode framework with built-in fonts, so you get working 1D
barcodes out of the box — Code 39, Code 128, and EAN-13 — with no font hunting or licensing
legwork. Bind a **raw** value (an item number, a GTIN) to a run styled in the matching built-in
barcode font, and Pageworks auto-encodes it for you at render time — no manual encode call
required. Need a symbology we don't ship? The framework is open — a developer can add one without
changing Pageworks itself.

→ [Barcodes guide](/guides/barcodes) · [Fonts shipped](/guides/fonts)

### Print checks — MICR E-13B font

A built-in MICR E-13B font makes Pageworks a viable check-printing engine. The MICR line (routing,
account, and check numbers plus the four control symbols) is authored as ordinary text styled in
the MICR font-family — no special encoding step. Author it at **36pt** and the characters render at
the exact ANSI X9.27 physical dimensions that check-processing equipment expects.

→ [Fonts shipped guide](/guides/fonts)

### Add a QR code — the `<qr>` tag

Give any layout a scannable QR code by dropping a single tag: `<qr value="{{...}}" />`. Bind it to
a dataset field — a payment link, a verification URL, an asset ID — and Pageworks encodes and draws
it as a crisp vector QR code in the PDF, with no font upload, no external service, and no encoding
knowledge required. It auto-sizes to fit, defaults to a sensible error-correction level (adjustable
with `ec-level`), and fails loudly rather than ever printing a silently corrupted code.

→ [QR codes guide](/guides/qr-codes)

---

*Want the full, itemized technical history? See the [Changelog](/changelog).*
