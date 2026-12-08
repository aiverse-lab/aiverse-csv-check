# AIVerse CSV Check — Lite

**Free, offline CSV quality checker.** Find missing IDs, repeated keys, empty cells and malformed amounts without uploading your files.

**Version:** 1.1 · Desktop browser · UTF-8 CSV · Local processing

## Try it

1. Download `Open_AIVerse.html` from this repository (open the file and choose Download raw file), or use Code → Download ZIP and extract it.
2. Open the HTML in a modern desktop browser.
3. Select **Load sample**, then **Run data check**. You should see six input rows and four flags.

No installation, API key or network connection is required after download.

## Gumroad editions

[CSV Check — Lite (free)](https://aiverselabs.gumroad.com/l/vvgiue?utm_source=github&utm_medium=referral&utm_campaign=csv_lite) will also be available on Gumroad after release. Use the repository download above in the meantime.

## Need to compare two CSV exports?

The separate [Data Intelligence — Pro](https://aiverselabs.gumroad.com/l/ectxat?utm_source=github&utm_medium=referral&utm_campaign=csv_lite) product is designed for grouping and comparing expected and actual amounts by reference, including split payments and refunds. Its availability is subject to release. This repository contains Lite only.

## Your own data
Export UTF-8 CSV from your spreadsheet; do not simply rename an XLSX. Choose delimiter, upload files, select key and amount columns. Keys are case-sensitive after trimming. Preserve leading zeros when exporting. Amounts are plain decimal values, at most 2 decimal places, same currency and sign convention. Max 10 MB and 50,000 rows per file. Empty records are ignored; invalid CSV structure is rejected.

Lite flags repeated nonblank keys, blank keys, empty cells and invalid amount strings when an amount column is selected. Multiple flags per row are possible. Repeated keys are not necessarily errors.

Download the complete CSV report. Preview is limited to 500 results. Reports contain source identifiers; keep them private. Formula-like text is prefixed with an apostrophe on CSV export as a precaution; import as text when possible. No data is changed automatically.

Limitations: Repeated keys may be legitimate. No automatic cleaning. Not a financial or accounting audit. Use synthetic sample before using real files. No warranties about third-party file formats or accounting outcomes.

## Feedback

Use repository Issues for reproducible bugs or feature requests. Never include private or customer data; share synthetic examples only.