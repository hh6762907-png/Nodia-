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
