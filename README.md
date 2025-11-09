# Copper Spec Extractor

Brief utility for turning manufacturer spec sheets into something spreadsheet-friendly. Drop the PDFs for copper control cables into the project, run the OCR/parser helper, and you get a single CSV with the key commercial data that matters for quick quoting.

## What You Get
- Brand + product family straight from the datasheet header.
- Insulation material, captured once per product line so you can filter on jacket chemistry.
- Every published part number with its conductor count and gauge (metric + AWG when available).

## Tech Snapshot
- OCR: Poppler renders the PDF pages, Tesseract pulls the text.
- Extraction: A short Python script cleans the text and normalizes the tables into CSV.
- Output: `copper_specs.csv` is ready for Excel or to hand off to colleagues.

## Where To Go Next
- Point it at other cable families—just swap in new PDFs.
- Expand the parser if you need pricing, weight, or bend radius.
- Wire it into a larger supply-chain quoting workflow.

This isn’t meant as a tutorial; it’s a teaser so folks can see the value before we dive deeper.

