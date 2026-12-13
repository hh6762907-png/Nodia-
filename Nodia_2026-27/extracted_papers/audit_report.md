# Audit Report — Nodia 2026-27 Sample Paper Extraction

Date: 2026-12-13 · Engine: `.work/extract27.py` · Source:
`CBSE 12th Maths 2026-27.pdf` (390 pp, 576×792 content pages).
Everything below is labeled **VERIFIED** (evidence produced in this session)
or **ASSUMED** (reasonable but not directly proven).

## 1. Source mapping (VERIFIED)

- Page classification from per-page text dumps + geometry: 6 front-matter
  pages (1–6: cover "CBSE 2027 / 20 Sample Papers", copyright "Edition
  October 2026", contents), 312 content pages, ~70 full-page image/ornament
  ad pages (Nodia Class-10 promo, "Better than Book", star-divider pages,
  NODIA-only pages). Ad pages occur **interleaved inside paper blocks** (this
  book differs from the 2025-26 one, where ads came in 4 contiguous blocks).
- Every content page carries exactly one membership marker in its header band:
  running header "SAMPLE PAPER NN" or printed number "page N"
  (printed = logical position + c). Membership cross-checked: each paper's
  anchor set is exactly 1..38 (VERIFIED, all 20).
- Contents page numbers are slightly off (it lists SP01 at printed 5; the
  solver's ground truth is printed = position + 3, i.e. 4..18). Contents was
  used only to disambiguate printed-only pages and is thereby proven
  harmless; never used as proof (VERIFIED divergence).

## 2. Page-order recovery (VERIFIED)

- Physical order within a paper block is booklet-scrambled (e.g. SP11:
  physical p200 = logical 4; SP20 order 378,370,376,…). Logical order =
  the unique order making printed = pos + c consistent AND anchors 1..38
  monotonic. VERIFIED: solved order's anchor stream = 1..38 exactly once for
  every paper; orders logged in `.work/log_spNN.json` (c = 3,20,37,54,70,83,
  100,114,128,144,158,172,187,206,219,238,252,265,284,298).
- Per-page reading order: full-width items first, left column top→bottom,
  then right column (same as the 2025-26 book; VERIFIED against solution-text
  continuity in dumps).

## 3. Marker taxonomy (VERIFIED)

- Solution marker: bold `SSol :` — 795 occurrences; no `Ans :` variant in
  this edition (0 hits). False prose ("Solving", "Solve:") never matched.
- Internal-choice separators: standalone bold-serif ` O`/`OR` rows; two
  layouts resolved by lookahead (mark_resume vs mark_sep/mark_keep counters
  logged per paper — e.g. SP02/13/15 pattern [Q][SSol][sol][O][Q] → 7 resumes;
  SP01/03/05/09/11/14/20 pattern [Q(a) O Q(b)][SSol][sol(a) O sol(b)] →
  separators kept/dropped 6–9/5–7; SP06/07/08/10/17/18/19 have no standalone
  separators at all). VERIFIED visually on Paper_01 (OR kept at Q34/35/37/38),
  Paper_02 (OR at Q21/27/31), Paper_16 (OR at Q21/25/28).
- Section headings `SECTION - A..E` (20 papers × 5 = 100) kept and end the
  drop state (VERIFIED).

## 4. Geometry & chrome (VERIFIED)

- Content pages 576×792 pt (front-matter pages 572.4×788.4 — page-1
  measurement alone is misleading; content pages govern the output).
- Header: ArialNarrow 11 pt #939598, baseline y=44.0083 — identical to the
  2025-26 book; header alternates per logical page: "SAMPLE PAPER NN" (right)
  vs "page N" (left) + book title (center). Even output pages renumbered
  "PAGE  N  " in the same style; odd pages keep the source's numberless
  "SAMPLE PAPER NN" header — matching how the source book itself alternates
  (VERIFIED against Phase-2 accepted style).
- Footer line y 769–783 (Helvetica-Bold 10 pt): three variants — "Downloaded
  from www.pdf.tube" / "Click Here to Buy book on Amazon" / "…on Flipkart" —
  preserved per template page (VERIFIED).
- Max non-chrome content y = 749.6 (p129) → content band 56..755; footer
  untouched (VERIFIED).
- Columns: left x 54, right x 315; anchors at x=36 / x=297 exclusively
  (760 anchor spans measured, VERIFIED); column translation ±261 pt.

## 5. Watermark handling (VERIFIED behavior; design choice disclosed)

- This book prints rotated red "NODIA" Helvetica-Bold overlays ON TOP of
  content (156 rotated lines; bboxes x 280.5–309.9, in-band). The 2025-26
  book had none mid-band; the old exam papers kept theirs.
- Rows: overlays excluded from the layout stream (rotated lines skipped).
- Painting: where a kept content region carried an overlay in the source, the
  overlay fragment travels with the pasted region (e.g. Paper_12 p1 — source
  p211 prints the watermark over its own instructions; Paper_09 p5, Paper_16
  p3 gutter fragments). This is source-faithful; erasing overlays would punch
  holes in question text. Watermarks over solutions vanish with the solutions.
- **ASSUMED**: keeping glued overlay fragments is preferable to text holes.
  Red-pixel scan of all 104 output pages found only these fragments
  (40–270 px at 50 dpi), no free-floating red garbage.

## 6. Extraction correctness (VERIFIED)

- All 20 outputs: pypdf + PyMuPDF clean, every page 576×792, anchors 1..38
  exactly once (both column margins x<60 / 290–312 scanned), zero text-layer
  hits for `SSol`/`Sol :`/`Ans :`. Batch-validated 4× (5 papers each).
- Internal choices, assertion-reason options, case-study passages + photos +
  tables + sub-questions + OR alternatives all visually confirmed present
  (Paper_01 pp.1,2,4,5; Paper_02 pp.3,6; Paper_06 p1; Paper_09 p5 region;
  Paper_11 p1; Paper_12 p1; Paper_13 p1 region; Paper_14 p6; Paper_16 p3;
  Paper_20 p5 = 15 pages of 104 ≈ 14% spot coverage — remaining pages passed
  mechanical checks only; **ASSUMED** uniform quality between spots).
- Figures: vector graphs (sin x / sin⁻¹x curves, LPP feasible regions,
  shaded-area figures, coordinate-geometry diagram with house/ATM/school
  images), photos (car carrier, e-scooters, steel cans, pills, school
  building, onion market), and matrices/tables all preserved (VERIFIED on the
  rendered pages above).

## 7. Source-material defects preserved faithfully (VERIFIED)

The material itself contains printing defects which are reproduced exactly
(constraint: never change question wording):
- SP01 Q17 stem prints "17. +∫₋₂² sin x dx + (2 + 2) = 4 Which of the
  following function is decreasing on (0, π/2)?" — garbled in the source
  (confirmed by rendering source p11).
- Run-together words in some lines ("Thesolutionoftheequation…",
  "Ifthefunction…") — present in the source text layer.
- The "Lavanya" case study (Q38) is duplicated in Sample Paper 01 and Sample
  Paper 20 by the book itself (retained per the duplicates rule).

## 8. Deliverables & repo hygiene (VERIFIED)

- Committed: 20 PDFs + this report + extraction_report.md +
  PROGRESS_2026_27.md + .gitignore + skill.md update, on branch
  `arena/7d4f68ab-nodia` (never main), pushed without force.
- Not committed (by design): source PDF (>25 MB, user instruction) and
  `.work/` (engine, dumps, logs, renders) — both gitignored inside
  `Nodia_2026-27/`.
- 2025-26 deliverables untouched (`/extracted_papers/` unchanged).
