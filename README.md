# Offline Sheet Converter

A single-file, browser-based tool that converts trend report exports (CSV or Excel) into clean, analysis-ready CSVs. Runs entirely offline in the browser with no installation and no admin rights required.

## Why this exists

Built for an environment with no pip access and no admin rights on the office desktop. Everything needed (file parsing, zip generation) is bundled directly into one HTML file, so it runs by just opening it in a browser.

## Features

- Drag-and-drop or click to upload CSV, XLSX, XLS, or XLSB files
- Auto-detects where the actual data starts by scanning for the first row with a real timestamp, so it works across files with inconsistent header layouts
- Batch mode: convert multiple files at once and download them as a single ZIP
- Tag name cleaning:
  - Diff-by-example editor: show the tool one "before" and "after" tag name, and it applies the same suffix rule to every tag
  - Character strip: remove specific characters from tag names wherever they appear
  - Multi-position removal: remove characters at specific positions within each tag name, validated against an example so it does not silently miscut mismatched tags
- Validates all files in a batch against a reference file's tag count before converting anything, so a mismatched file does not produce a broken partial batch
- Preview table before download

## Usage

1. Open `csv_converter.html` in any modern browser (no server or install needed)
2. Drop in one file, or use batch mode for multiple files at once
3. If tag names need cleaning, use the tag edit panel to set up the rule (diff example, character strip, and/or position removal)
4. Download the converted CSV, or the ZIP if converting a batch

## Tech

Plain HTML, CSS, and JavaScript. SheetJS (XLSX parsing) and JSZip (batch ZIP output) are bundled inline in the file, so there are no external dependencies to install.
