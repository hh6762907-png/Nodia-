# PROGRESS — Nodia 2026-27 extraction (SEPARATE from the 2025-26 work)

Material: `CBSE 12th Maths 2026-27.pdf` (390 pp, 572.4×788.4, from user's
Google Drive). Output: `extracted_papers/Paper_01..20.pdf` = SAMPLE PAPER
01..20 (questions only). Engine: `.work/extract27.py` (adapted from the
2025-26 engine per `skill.md`).

## Stages
- [x] venv + deps (pymupdf 2.2)
- [x] source downloaded from Google Drive connector (staged to workspace)
- [x] page text dumps (390) → `.work/pages/`
- [x] source map → `.work/source_map.json` (front 6, content, ad/image pages)
- [x] anatomy verified: headers 3-part; printed = logical + c (displayed only
      on some pages); footer line y769–783 (3 variants); rotated NODIA
      watermark overlays in-band (filtered); full-page images = ads; max
      content y=749.6 → CONTENT_BOT=755
- [x] probe all 20: anchors 1..38 OK, orders solved (c = 3,20,37,54,70,83,
      100,114,128,144,158,172,187,206,219,238,252,265,284,298)
- [x] batch SP01–05 → validate (Paper_01..05: 5,6,5,5,5 pp — OK, no leaks)
- [x] batch SP06–10 → validate (Paper_06..10: 6,5,5,5,5 pp — OK, no leaks)
- [x] batch SP11–15 → validate (Paper_11..15: 5,5,6,6,5 pp — OK, no leaks)
- [x] batch SP16–20 → validate (Paper_16..20: 5,5,5,5,5 pp — OK, no leaks)
- [x] final QA (visual, 15 pages of 104 inspected incl. red-pixel scan) + reports
      (extracted_papers/extraction_report.md, extracted_papers/audit_report.md)
- [x] commit + push (deliverables only; source PDF & .work stay out of git)

## Final result
20 PDFs, 104 pages total (5,6,5,5,5,6,5,5,5,5,5,5,6,6,5,5,5,5,5,5).
All anchors 1..38 verified; zero solution leaks; all first headings
"Class - 12th Exam - 2026 - 27".

## Constraints in force
Same as `skill.md` §4 (small batches, validate after each, native PDF only,
no retyping, minimum spacing, two-column blocks intact, never claim without
verification, no force push). This work NEVER mixes with the 2025-26 files.

# Phase 2 — Solutions PDFs (same branch, folder `Nodia_2026-27/solutions/`)

## Format (user-confirmed via ask_user)
Source = the book's own printed solutions (verified: all 20 papers carry
solutions for Q1–38; SP15 Q38 is the single source defect — see below).
Two-column book style; page 1 = paper title + "SOLUTIONS" + ANSWER KEY
(Section - A, Q1–20, single vertical list "1.  B"…); then numbered solutions
1–38, solution-only (no question statements), under the book's section
headings; expert teacher quality = the book's own expert print, preserved
natively (never retyped).

## Stages
- [x] solution survey: 795 `SSol :` + `Ans :` markers; every Q1–38 of every
      paper has a printed solution EXCEPT SP15 Q38 (source defect)
- [x] answer key: 400 letters parsed/verified (353 conclusion patterns + 47
      marker-adjacent letters / value-to-option matches, all read & confirmed)
- [x] `solutions27.py` (inverted keep/drop machine over extract27 engine;
      label slots bound to solution pieces; key page; ad/star removal)
- [x] build 20/20 → validate 20/20 OK (labels 1..38 in order, key = 20 lines
      matching, no question-text leaks, marker counts 38/45 as printed)
- [x] visual QA (page 1, SP03 letter-style solutions, SP15 Q38 note, SP20
      Lavanya case study + figure)
- [x] size pass (garbage=4/objstms: 104MB → 22MB) + revalidate 20/20
- [x] report (`solutions/solutions_report.md`) + commit + push

## Final result
20 PDFs, 251 pages (12,15,13,14,10,14,13,13,13,12,9,10,15,10,15,11,12,15,12,13).
Answer keys from the book's own solution conclusions. SP15 Q38 note included
(book prints no sub-questions there). Inline book ads & star ornaments removed;
book chrome (headers/footers/page numbers) kept as in the question papers.
