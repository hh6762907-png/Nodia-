# Extraction Report — Nodia 2026-27 Sample Papers

Date: 2026-12-13 · Branch `arena/7d4f68ab-nodia` · Engine: `.work/extract27.py`
Material: `CBSE 12th Maths 2026-27.pdf` (390 pp, from the user's Google Drive;
kept out of git per its size — see `.gitignore`). This work is fully separate
from the 2025-26 deliverables (`/extracted_papers/`), nothing was mixed.

## Deliverables (20 question-only PDFs, in `Nodia_2026-27/extracted_papers/`)

| File | Sample paper | Year (first heading) | Pages | Source pages (solved logical order) |
|---|---|---|---|---|
| Paper_01.pdf | Sample Paper 01 | 2026-27 | 5 | 7,24,8,9,11,12,14,15,16,17,18,19,21,22,23 |
| Paper_02.pdf | Sample Paper 02 | 2026-27 | 6 | 27–29,31–36,38,39,41–46 |
| Paper_03.pdf | Sample Paper 03 | 2026-27 | 5 | 48,66,51–58,60,61,63–65 |
| Paper_04.pdf | Sample Paper 04 | 2026-27 | 5 | 68,70–73,75–78,80–85,87 |
| Paper_05.pdf | Sample Paper 05 | 2026-27 | 5 | 88,90–97,100–103 |
| Paper_06.pdf | Sample Paper 06 | 2026-27 | 6 | 105,122,106,107,109,110,112–117,119–121 |
| Paper_07.pdf | Sample Paper 07 | 2026-27 | 5 | 125–127,129–134,136,137,139–141 |
| Paper_08.pdf | Sample Paper 08 | 2026-27 | 5 | 142–146,149–156,158 |
| Paper_09.pdf | Sample Paper 09 | 2026-27 | 5 | 159,161–166,168–171,173–176,178 |
| Paper_10.pdf | Sample Paper 10 | 2026-27 | 5 | 179–182,191,185,193,188,186,190,183,192,189 |
| Paper_11.pdf | Sample Paper 11 | 2026-27 | 5 | 203,198,201,200,199,202,205,204,195,207,215,210,208,212 |
| Paper_12.pdf | Sample Paper 12 | 2026-27 | 5 | 211,214,213,217–219,228,222–225,227,220,229–231 |
| Paper_13.pdf | Sample Paper 13 | 2026-27 | 6 | 232,255,234,240,237,242,239,238,241,235,243,251,248,253,250,249,252 |
| Paper_14.pdf | Sample Paper 14 | 2026-27 | 6 | 244,257,265,260,263,262,268,264,258,267,261,269,280,272 |
| Paper_15.pdf | Sample Paper 15 | 2026-27 | 5 | 278,282,274,275,277,273,279,270,281,285,284,292,287,290,289,288,291 |
| Paper_16.pdf | Sample Paper 16 | 2026-27 | 5 | 294,297,304,299,302,301,298,303,300,306,312,309,307,311 |
| Paper_17.pdf | Sample Paper 17 | 2026-27 | 5 | 310,313,314,316–318,322,321,329,323,327,326,324,328 |
| Paper_18.pdf | Sample Paper 18 | 2026-27 | 5 | 319,349,330,341,333,337,336,339,338,331,340,334,342,343,346,353,348 |
| Paper_19.pdf | Sample Paper 19 | 2026-27 | 5 | 351,352,347,355,361,358,366,360,359,362,363,365,356 |
| Paper_20.pdf | Sample Paper 20 | 2026-27 | 5 | 378,370,376,372,371,375,373,377,368,379,380,382,383,385,390,387,386,389 |

Total: 20 PDFs, 104 pages. Every first page heading reads
"Sample Paper NN / Class - 12th Exam - 2026 - 27 / Mathematics (Code-041)"
(verified programmatically on all 20 outputs).

## Method (native PDF editing — no retyping, no rasterizing)

- Content copied region-by-region via clipped Form XObjects
  (`page.show_pdf_page(rect, src, pno, clip=...)`), translate-only (±261 pt
  column move): fonts, math (Euclid + MathType MMaVariable glyph runs),
  vector figures, tables and photos are preserved exactly as rendered.
- Output pages = copies of the source book's own pages (chrome preserved:
  running headers "SAMPLE PAPER NN" / "page N" + book title, per-page footer
  line — pdf.tube / Amazon / Flipkart variants — margins, two-column grid),
  content band replaced by the reflowed question content.
- Solutions removed at bold-gray `SSol :` markers (795 in this book; this
  edition has no `Ans :` variant) by coordinate/dict-line analysis; internal
  choice separators ("OR" / ` O` bold-serif rows) resolved by lookahead —
  question alternatives kept, solution separators dropped (verifiable in the
  mark statistics logged per paper).
- Booklet-imposed (scrambled) physical page order solved per paper from
  printed-number arithmetic (printed = logical position + c) + monotonic
  question anchors; every paper's anchor stream verified 1..38 exactly.
- Ad pages (full-page image ads) and ornament pages excluded; blank/image
  pages inside paper blocks inspected before exclusion (all ads — Nodia
  Class-10 promo, "Better than book", etc.).
- Page numbering: even output pages carry "PAGE  N  " in the source's own
  ArialNarrow header style (odd pages carry the source's "SAMPLE PAPER NN"
  header only, exactly as the source book alternates its headers).
- Rotated red "NODIA" watermark overlays of the source are anti-solution
  protection printed *on top of* content; wherever kept question content
  carried such an overlay in the source, the overlay fragment travels with it
  unchanged (removing it would punch holes in question text). Watermarks over
  solutions disappear together with the solutions.

## Verification (see audit_report.md for VERIFIED/ASSUMED labels)

- All 20 PDFs open cleanly in pypdf + PyMuPDF; all pages 576×792 pt.
- Question anchors 1..38 present exactly once in every paper (both column
  margins scanned).
- Zero solution-marker text (`SSol`, `Sol :`, `Ans :`) in any text layer.
- Visual QA renders inspected (coverage listed in the audit report).
