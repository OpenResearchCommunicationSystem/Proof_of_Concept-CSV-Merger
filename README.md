# [-> Click Here for CSV Consolidator Concept Demo <-](https://openresearchcommunicationsystem.github.io/Proof_of_Concept-CSV-Mergers/)

# CSV Consolidator

A standalone, single-file HTML tool for merging multiple CSV files into one deduplicated dataset. No installation, no internet, no dependencies — just open the file in a browser.

## What It Does

CSV Consolidator performs a **strict union with deduplication** across multiple CSV files. It is designed for situations where you have several CSV exports that share the same structure (identical columns in the same order) and you want to combine them into a single, clean dataset with no duplicate rows.

This is not a data-wrangling or transformation tool. It is purpose-built for **canonical files** — CSVs that already have a consistent, standardized schema. If a file doesn't match, it gets rejected outright.

## How to Use It

1. **Open `index.html`** in any modern web browser. No server or internet connection is needed.

2. **Load CSV files** by dragging them onto the drop zone or clicking to browse. You can select multiple files at once, or add files in separate batches.

3. **Confirm headers** — for each file, a dialog shows a preview of the first few rows and asks whether the first row contains column headers.

4. **Schema validation** — the first file you load establishes the schema (column names and order). Every subsequent file is checked against it. If a file has different columns, you'll see a detailed comparison and the file is rejected.

5. **Click "Consolidate & Deduplicate"** to merge all loaded files. The tool removes exact duplicate rows (every cell in the row must match) and displays statistics:
   - Files processed
   - Total input rows
   - Duplicates removed
   - Unique rows in the result

6. **Export** the consolidated data as a new CSV file using the export button.

## Features

- **Zero dependencies** — everything runs in a single HTML file with vanilla JavaScript
- **Fully offline** — no internet access, CDN, or server required
- **Strict schema enforcement** — columns must match exactly (names and order)
- **Row-level validation** — rows with the wrong number of columns (ragged rows) are skipped with a visible warning
- **Full-row deduplication** — only exact row matches are considered duplicates
- **RFC 4180 CSV parsing** — handles quoted fields, escaped quotes, and embedded newlines
- **Batch loading** — add files one at a time or many at once, across multiple selections
- **File removal** — remove individual files from the loaded set before processing
- **Preview table** — displays up to 500 rows of the consolidated result
- **Timestamped export** — downloads a CSV file named with the current date and time

## Running Standalone

Simply open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari). All processing happens locally in the browser — your data never leaves your machine.

## Running on a Server (Optional)

If you want to serve it from a local server:

```bash
python server.py
```

This starts a simple HTTP server on port 5000.

## Terminology

From a data science perspective, this tool performs:

- **Schema validation** — verifying that all files have matching column structures
- **Vertical concatenation** — stacking rows from multiple datasets
- **Deduplication** — removing duplicate records based on exact row content
- **Strict union** — combining datasets that share an identical schema

## Limitations

- Only processes `.csv` files (comma-delimited)
- Schema must be identical across all files — no column reordering, renaming, or subsetting
- Deduplication is strict: rows must be exact matches across all fields to be considered duplicates
- Large datasets (hundreds of thousands of rows) may be slow in the browser depending on your machine
- Preview table shows a maximum of 500 rows; export always includes all data
