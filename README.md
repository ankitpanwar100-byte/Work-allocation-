# MMBC Allocation Studio — v13 (offline build)

A single HTML file that classifies MMBC insurance-broking work items into task
types, applies the numbering / combine / split / QA rules, and exports the
result to Excel or CSV. Built to run on a locked-down office laptop with **no
installs and no internet**.

Open `MMBC_Work_Allocation_Tool_v13.html` by double-clicking it. That's it.

## What changed from v12

v12 loaded the SheetJS library from a public CDN
(`cdnjs.cloudflare.com`). On a restricted network that request fails silently,
which broke Excel import, Excel export, and even comma-CSV import. v13 removes
that dependency entirely.

- **Zero external dependencies.** The CDN `<script>` is gone. A small,
  self-contained office codec is inlined in the page: CRC-32, a raw-DEFLATE
  `inflate`, a ZIP reader/writer, an `.xlsx` reader/writer, and an RFC-4180 CSV
  parser. Nothing is fetched at runtime.
- **Excel export works offline.** Produces a valid `.xlsx` (verified to open in
  Excel — all ZIP CRCs check out) with a data sheet and an info sheet.
- **Excel import works offline.** Reads real `.xlsx` files directly, including
  compressed (deflated), inline-string, shared-string, and stored workbooks.
  Date-formatted cells are converted from Excel serials to readable dates.
- **CSV / TSV import fixed and improved.** Proper quoted-field handling
  (embedded commas, quotes, and newlines), BOM stripping, and automatic
  delimiter detection (tab / comma / semicolon). Pasting a comma-separated dump
  now works too, not just tab-separated.
- **Rules is the default engine.** Fully deterministic, instant, and offline —
  the safe default on a locked-down machine. Local AI and Claude remain
  optional (they need a one-time download / network and are opt-in).
- **Bug fixes.** Removed the offline CSV crash path; wired up the engine-status
  tag that previously pointed at a missing element.

## Engines

- **Rules (default):** keyword + grammar classifier. Instant, offline, runs
  every split / combine / QA rule. Recommended on a restricted laptop.
- **Local AI (optional):** WebLLM in the browser. The runtime and model are
  downloaded once from a CDN, then run on-device with the network off. Needs
  WebGPU (Chrome / Edge 113+) and internet for the first load only.
- **Claude (optional):** most accurate, but the browser must be able to reach
  the API. Not usable on an isolated network.

## Known limitations

- The legacy binary `.xls` format is not read offline — in Excel use
  *Save As → .xlsx* or *.csv* and upload that. (The tool shows this hint if you
  drop an `.xls`.)
- Excel export uses uncompressed (stored) ZIP entries, so exported files are a
  little larger than a compressed workbook. They open normally in Excel.
- Excel date cells are converted using the cell's number format. A column that
  stores dates as plain text (e.g. ISO `2026-07-10T…`) is already read verbatim.

## For maintainers

The offline codec is developed and unit-tested separately, then inlined into the
page. Tests cover: `inflate` against independent zlib-deflated streams
(including 100 KB and random-binary payloads), `.xlsx` read against
deflate/inline/stored/date fixtures, writer round-trips cross-checked with an
independent ZIP reader, and CSV edge cases. The rules pipeline was fuzz-tested
(thousands of random inputs, no crashes) and the whole page was exercised
end-to-end in headless Chromium (sample run, Excel export/import, CSV import)
with zero JavaScript errors.

Prepared by Ankit Panwar.
