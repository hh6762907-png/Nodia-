# skill.md — AGENT-ONLY SKILL: Nodia Sample-Paper Extraction

> **PRIVATE AGENT SKILL — NOT USER DOCUMENTATION.**
> This file is my own operating manual: how *I* extracted 22 question-only
> sample-paper PDFs from the Nodia source books without errors, under the
> user's hard constraints. If you are an agent resuming this work, read this
> whole file before touching anything, then read `PHASE_2_PROGRESS.md` and
> `extracted_papers/phase_2_audit_report.md`. Do not delete this file.
> Everything here is drawn from the Phase-1/Phase-2 work that actually ran in
> this workspace (commit `9ced072`), not from theory.

---

## 1. What this skill is for

**Job:** take Nodia's Class-12 Mathematics sample-paper books (which interleave
questions and fully worked solutions, plus ads) and produce clean,
question-only PDFs — all questions, MCQ options, passages, case studies,
tables, graphs, figures, equations and internal-choice alternatives kept; every
answer/solution removed; original formatting, two-column layout, fonts, math
and vector graphics preserved exactly; page numbering made consistent.

**Delivered result (Phase 2):** `extracted_papers/Paper_01.pdf` …
`extracted_papers/Paper_22.pdf` (121 pages total) + two audit reports,
commit `9ced072` on branch `arena/7d4f68ab-nodia`.

**Operating principle:** *native PDF editing only.* Content is re-arranged by
pasting clipped page regions of the source PDF (Form XObjects via
`page.show_pdf_page`). **Never retype, never rebuild from extracted text, never
rasterize.** Retyping destroys math glyphs and fonts; rasterizing destroys
vector quality and bloats files.

---

## 2. Environment — how to get a working toolbox in minutes

- Python venv at `/home/user/venv` (create with `python3 -m venv /home/user/venv`
  if missing — **venvs do not survive sandbox snapshots**, so expect to
  recreate it). Use `/home/user/venv/bin/python`.
- Install: `pip install pymupdf pypdf pillow numpy`.
- **`import pymupdf` — NOT `import fitz`.** The old `fitz` name fails on the
  installed versions.
- System `pip install` is blocked (PEP 668 externally-managed environment) —
  never fight it, always use the venv.
- `apt-get install qpdf poppler-utils` fails (mirrors unreachable) — do not
  retry. PyMuPDF + pypdf cover everything qpdf/poppler would have been used
  for.
- For rendering QA pages: `pymupdf` pixmap rendering (`.nodia_work2/renders/`).
- GitHub side: `git` and `gh` are authenticated; never ask for tokens.

---

## 3. Anatomy of the source material (learned the hard way)

### 3.1 Two source books

| Book | File | Content | Phase-2 treatment |
|---|---|---|---|
| New (2025-26) | `Maths 12th Sample Papers.pdf` (358 pp, 576×792 pt) | SAMPLE PAPER 01..20 with solutions, 4 ad blocks | Question-only extraction → `Paper_03..22` |
| Old (2025/2026 exam papers) | Phase-1 outputs `Paper_01.pdf`, `Paper_02.pdf` at repo root | Already question-only, but huge white gaps | Compaction only → `extracted_papers/Paper_01,02` |

Source files must **never** be modified or deleted.

### 3.2 The 358-page new source

- Classification (from per-page text dumps + geometry): **312 content pages,
  40 advertisement pages** (4 blocks of 10 pages: 15–24, 110–119, 197–206,
  302–311), **4 front-matter pages** (1–4), **2 blank/image-only** (5, 358).
- Contents page (p3) lists 20 papers — but **the contents page is NOT proof of
  anything**; always audit actual pages.
- **Page order inside each paper is BOOKLET-IMPOSED (scrambled).** Physical
  page order is meaningless. Logical order must be *solved*, never assumed
  (see §5.2).

### 3.3 Page geometry (576×792 pt)

- Two columns: left ≈ x 45–288, right ≈ x 294–552 (column classifier in
  `extract.py:classify_col`). Full-width items (titles, rules, tables) span
  both.
- Content band: **y 56 … 745**. Running header baseline y ≈ 44.0083
  (ArialNarrow 11 pt, color #939598). Footer band below 745 carries per-parity
  ad banners (Amazon red / pdf.tube navy) — preserve them.
- First page of each paper: title block above y ≈ 330 is one wide block
  (rows interleave across column classes — force `col="W"` for y0 ≤ 330 on the
  first page of a paper).

### 3.4 Marker taxonomy (the heart of the whole job)

| Marker | Appearance | Role | Action |
|---|---|---|---|
| Question anchor | `^(\d{1,2})\.\s*(\S.{0,22})?$`, bold, at x<45 (left) or x 294–303 (right) | Start of question N | KEEP; resets state to keep |
| `SSol :` | Euclid-Bold, gray #939598 (789× in source) | Start of worked solution | DROP everything until next anchor/section/qualified separator |
| `Ans :` (rare, 5×: pp. 35, 66, 69×2, 82, 86) | same styling | Solution heading variant | same as `SSol :` |
| `SECTION - A..E` | heading row | Section break | KEEP; ends drop state |
| ` O` / `\x01O` standalone row | bold serif (Euclid/Minion) | Internal-choice separator — **two possible roles** | See §6.4 |

**Traps:**
- The solution regex is `^[\s\u0001]*(S+ol|Ans)\s*:` — matches `SSol :`,
  `Sol :`, `Ans :`, but **never** the word "Answer". Do NOT treat
  "explain/calculate/answer/show" in question text as markers — MCQ options
  and imperative question words stay.
- In the **new** source, `or` spans at x=54/315 are solution-math line
  fragments, **not** choice separators. Choice separators are only the
  bold-serif standalone ` O` / `\x01O` rows.
- False prose ("Solving", "solution of", "Solve:", "Very Short Answer") is
  never a solution marker.

### 3.5 Chrome (headers/footers/watermarks)

- New papers: running headers "SAMPLE PAPER NN" / "page N" / book title;
  footer ad banners alternate by page parity — keep as-is.
- Old papers: "CBSE Examination Paper 2026/2025" chrome; a rotated
  Helvetica-Bold #ff073a "NODIA" watermark appears on **some** pages
  (Paper_01: pp. 2,5,7,9,11,12,14 of the original; Paper_02 also 16).
  **Page 1 never has the watermark** — this matches the user's own
  screenshot reference. Preserve watermark placement semantics when
  compacting.

---

## 4. HARD CONSTRAINTS (user's rules — violate one and the work is rejected)

1. Execute end-to-end. Never stop at plans or code. Work autonomously; resume,
   never restart; don't re-announce plans.
2. **Small batches only**: map → SP01–05 → validate → 06–10 → validate →
   11–15 → validate → 16–20 → validate → Paper_01/02 fix → final QA →
   commit+push. Validate after *every* batch.
3. Maintain `PHASE_2_PROGRESS.md` as a resumable checkpoint; update it after
   every completed batch.
4. Never modify/delete original source PDFs; never delete
   `PROJECT_HANDOFF_NODIA_EXTRACTION.md`; never discard extraction history.
5. Never rasterize whole PDFs; preserve vector graphics + original fonts;
   prefer native PDF editing; never retype/rebuild from plain text.
6. Don't redesign, don't shrink content, don't change question wording, don't
   randomly adjust margins. **Minimum necessary spacing — NOT zero spacing.**
   Professional density, not maximum compression. Compact only when safe.
7. Preserve the two-column structure. Each question (with its options,
   diagrams, tables, internal choices) is one logical block. Keep reading
   order. Never detach MCQ options from their question.
8. Separate questions from solutions using text coordinates, fonts, layout and
   columns — never drop question text just because it contains math, and never
   keep a solution just because it shares a page with questions.
9. Retain duplicate paper instances if genuinely separate; audit the actual
   count first; the contents page is not proof — inspect actual pages.
10. Never claim success or push without verification; never force-push; report
    exact problems for anything unextractable; don't waste time retrying
    unavailable package installs (qpdf not required).
11. Use the repo copy of the source, not Google Drive (Drive only if the source
    is genuinely missing from the repo).
12. Page renumbering 1..N per output is *permitted* (counts changed), and must
    then be consistent within each output.
13. Keep generated artifacts and large datasets out of Git unless required;
    `.nodia_work2/` stays untracked.
14. Commit message for the Phase-2 deliverable was fixed by the user:
    `feat: extract 20 new Nodia sample papers and optimize 2 existing papers`.
15. Report in plain professional language; when auditing, label every claim
    **VERIFIED** or **ASSUMED** — never over-claim.

---

## 5. Pipeline (order of operations)

### 5.0 Setup
1. Recreate venv if needed (§2).
2. Dump per-page text of the source once (`.nodia_work2/pages/0001.txt…0358.txt`)
   — all later analysis reads dumps, not the PDF, for speed.

### 5.1 Source map
Run `map_source.py` → `.nodia_work2/source_map.json`: classifies all 358 pages
(content/ad/front/blank) and records per-paper source page ranges. **Cross-check
against actual page content**, never against the contents page alone.

### 5.2 Solve logical page order (the step everyone gets wrong)
For each paper (`extract.py:solve_page_order`):
- Collect per-page metadata: question-anchor numbers present (`minq`), printed
  page number (`PRINTED_RE = page\s+(\d+)`), title-page flag.
- Printed number = logical position + a per-paper constant `c`. Enumerate
  candidate `c` values from printed pages; keep orders where positions are
  unique, the title page lands at position 1, and anchors increase
  monotonically along the order.
- Anchorless continuation pages are slotted by greedy smallest-minq +
  pdf-adjacency preference; every anchorless page is then **content-inspected**
  to confirm the slot is safe (4 of 5 were solution continuations; p165 is
  SP09 case-study sub-questions and must stay in the question region).
- **Acceptance criterion:** in the solved order, the anchor stream is exactly
  1..38, each once — for every paper. Log solved orders to
  `.nodia_work2/log_spNN.json` (needed for post-mortems).

### 5.3 Probe before extracting
Run `extract.py probe 1..20` first. Never batch-extract a paper whose probe
failed. The probe verifies anchors, order solvability and marker counts.

### 5.4 Batch extraction with validation gates
- `extract.py new N` for SP N → `Paper_{N+2}.pdf`, in batches of 5,
  `extract.py validate` after each batch (constraint #2).
- `extract.py old 1 2` for the compacted old papers.
- Update `PHASE_2_PROGRESS.md` after every batch (constraint #3).

### 5.5 Final QA → reports → commit
1. Full validation run on all 22 files (§7).
2. Visual QA renders (§7.3) with honest coverage disclosure.
3. Write `extracted_papers/extraction_report.md` and
   `extracted_papers/phase_2_audit_report.md` (VERIFIED/ASSUMED labels).
4. `git add` only deliverables (22 PDFs + 2 reports + `PHASE_2_PROGRESS.md`);
   commit with the exact required message; `git push origin arena/7d4f68ab-nodia`
   (no force); verify the push (`git log origin/<branch>`).
5. This `skill.md` is agent-private — keep it out of pushed deliverables unless
   the user asks otherwise.

---

## 6. Engine internals (`.nodia_work2/scripts/extract.py`, 862 lines)

### 6.1 Row model
Each `page.get_text("dict")` line fragment becomes a `Row` with bbox, spans,
column (`W`/`L`/`R`), role, keep/drop, block id. White-only drawing groups are
excluded (see §8 — old papers' masking rectangles).

### 6.2 Visual-line clustering (`_cluster_rows` / `_make_groups`)
- **Problem:** one printed line is split into many dict-line fragments
  (solution math runs, mixed fonts). Handling fragments individually cuts
  glyphs at keep/drop boundaries.
- **Fix:** merge rows into visual-line groups when their y-bands overlap
  (gap ≤ 0.5 pt), **per column**. Distinct printed lines never overprint, so
  band-overlap is a sound line test.
- **Never cluster across a `SSol` boundary** (solutions start mid-visual-line
  in some layouts); sol clusters get their own x/split rules.

### 6.3 Roles and the keep/drop state machine (`build_stream`)
Role priority: `anchor` > `sol` > `sect` > `mark` > `plain`.

State machine over groups, with **precomputed lookahead arrays**
(`next_sol[i]`, `next_anch[i]`):
- `anchor` → state = keep (new question block).
- `sol` → state = drop (drop until next anchor / section / qualified mark).
- `sect` → keep, and ends drop.
- `mark` (` O` separator): see §6.4.

### 6.4 The ` O` separator lookahead rule (two distinct layouts exist!)
Verified patterns in SP01/02/03/15/16/20:
1. `[Q(a)  O  Q(b)] [SSol] [sol(a)  O  sol(b)]` — separator between question
   alternatives must be KEPT; separator between the two worked solutions must
   be DROPPED.
2. `[Q(a)] [SSol] [sol(a)] [O] [Q(b)]` — the separator after a solution
   RESUMES question content.

Rule: while in drop state, a `mark` resumes keeping **iff** another `sol`
marker occurs before the next question anchor (lookahead); otherwise the mark
and everything after stays dropped. When in keep state, marks are always kept.
Counters (`mark_resume/mark_sep/mark_keep`) are logged per paper — check them
when something looks wrong.

### 6.5 Clip computation (`_compute_clips`)
- Dropped rows are removed by painting only kept rows' y-bands.
- Cuts are **x-aware**: a y-band cut only applies to the x-range of the dropped
  rows it belongs to (a dropped solution row in the right column must not cut a
  kept question row at the same y in the left column).
- **Never paint a whole piece bounding box** — cross-column pieces double-paint
  (title duplication bug) and dropped rows leak back in.
  `_paint_piece` paints **per-group clip slabs**, merged only when rects
  overlap.

### 6.6 Pieces and packing (`build_pieces`, `pack`)
- A `Piece` = question block = anchor row + following kept content
  (options, figures, tables, case-study text, internal choices), sub-split at
  large gaps (old papers: ≥ 30 pt) when needed.
- Pack: sequential reading order → two output columns. WIDE pieces (native
  width > column, e.g. large figures/tables) render first at full width;
  narrow pieces flow left column top→bottom, then right.
  - `Y_COL_START = 72`, content bottom 745, `QUESTION_GAP = 8`,
    `INTRA_GAP = 4`, `OLD_PIECE_GAP = 8`.
  - Column move = pure x-translation `dx ≈ ±261 pt` (source columns are
    identical in width) — translation-only guarantees fonts/math survive.
- Old-paper compaction (`compact_old`) re-packs the Phase-1 output's own pieces;
  excludes the Phase-1 white masking rectangles (invisible white-fill drawings
  up to 125 pt tall that blocked compaction and bridged gaps) — this took
  Paper_01/02 from 13/14 → 6/6 pages.

### 6.7 Painting (`render_new` / `_paint_piece`)
- Output pages are copies of the source paper's own pages (chrome intact);
  only the content band is replaced.
- Content pasted via `page.show_pdf_page(rect, src, pno, clip=cliprect)` —
  clipped Form XObject references: bit-exact fonts, math, vectors, images.
- **PyMuPDF API gotcha:** there is no `Rect.t(0, …)` (AttributeError hints
  'tl'); construct target `pymupdf.Rect(...)` directly.

### 6.8 Headers and renumbering
- New papers: insert `PAGE  N  ` in the source's own ArialNarrow 11 pt #939598
  at baseline y=44.0083. **Subset-font quirk: the extracted ArialNarrow subset
  maps lowercase→caps** (the source itself renders "page" as "PAGE") — so
  write uppercase deliberately; extract the embedded TTF buffer and
  `insert_text` with it (insert_text with extracted TTF buffers works).
- Old papers: "Page  N " in Euclid; Helvetica-Bold "NODIA" watermark re-added
  at the same page indices as the originals (§3.5).

---

## 7. Validation protocol — NEVER claim success without this

### 7.1 Mechanical checks (`extract.py validate`, over all 22 files)
1. Opens cleanly in **both** pypdf and PyMuPDF.
2. Every page 576×792 pt.
3. Question anchors 1..38 each exactly once — scan **both column margins**
   (x<60 and x 290–312) so no anchor hides in the right column.
4. **Zero solution-marker leaks**: no text matching `SSol`, `Sol:`, `Ans:` in
   any text layer of any page. Marker-leak scanner is in `trace_leak.py`.
5. Clean parse of text order (no clipped/cut glyph residue detectable in text).

### 7.2 Structural checks
- Question blocks intact: no MCQ option detached from its question; internal
  choices present; case-study passages + sub-questions together.
- Reading order: two-column, left→right, per block.
- Page numbering consistent 1..N.

### 7.3 Visual QA
- Render pages to PNG (`.nodia_work2/renders/`) and inspect with image reads.
- Minimum coverage actually done in Phase 2: Paper_03 all 5 pages; Paper_04
  p1/p3; Paper_05 p1/p2; Paper_06/07 first pages; Paper_08 p1; Paper_11 p6;
  Paper_17 p3; Paper_22 p5; Paper_01 p1/p2; Paper_02 p1. **Disclose spot-check
  coverage honestly** in the audit report — never imply full visual proof.
- Look specifically for: solution remnants, cut glyphs at band edges, duplicated
  titles, options separated from questions, broken figures, footer/header
  collisions, gap consistency.

---

## 8. Failure modes & dead ends (do NOT re-enter these)

| Symptom | Root cause | Fix that worked |
|---|---|---|
| `pip install` fails (PEP 668) | system Python is externally managed | use `/home/user/venv` |
| `import fitz` ImportError | modern PyMuPDF dropped the alias in env | `import pymupdf` |
| venv/tools vanish after a pause | sandbox snapshots exclude venvs/caches | recreate `/home/user/venv`; `import pymupdf` |
| `apt-get` hangs/fails | package mirrors unreachable | PyMuPDF+pypdf only; qpdf not needed |
| Extracted papers in wrong order | source is booklet-imposed (scrambled) | solve order from anchors+printed numbers (§5.2); never trust physical order or the contents page |
| Cut/half glyphs at keep–drop edges | dict-line fragments treated as lines | band-overlap clustering (gap ≤ 0.5 pt); never cluster across `SSol` |
| `SSol` leaks into output | `show_pdf_page` over a whole piece clip re-paints dropped rows | per-group clip slabs with x-aware cuts (§6.5) |
| Title printed twice | cross-column piece painted from both column placements | rect-overlap piece merging; never paint piece bounding boxes |
| `AttributeError: … 'tl'` | `Rect.t(0,…)` doesn't exist | build target Rects directly |
| Header text renders wrong case | ArialNarrow subset maps lowercase→caps | write `PAGE  N  ` uppercase; use extracted TTF buffer |
| Solution content survives near `Ans` | rare `Ans :` marker (5×) not in first regex | `SOL_RE = ^[\s\u0001]*(S+ol|Ans)\s*:` (safe: won't match "Answer") |
| Old papers won't compact; giant gaps remain | Phase-1 white masking rectangles (invisible drawings up to 125 pt) | exclude white-only drawing groups in `page_rows` (13/14 → 6/6 pages) |
| Kept/dropped choices wrong at `or` | treated x=54/315 `or` spans as choice markers (they're solution math fragments in the new source) | only bold-serif standalone ` O`/`\x01O` rows are separators; role via lookahead (§6.4) |
| `gh repo view --json visibility` errors | invalid field name | `--json isPrivate` |
| Anchor missing from check | scanned only left margin | scan both column margins (§7.1) |
| Page-1 size used as PW/PH → validate fails | front-matter pages can have a different trim than content pages (2026-27: 572.4×788.4 vs 576×792) | measure a CONTENT page for PW/PH |
| Red watermark fragments appear in output | source prints rotated NODIA overlays ON TOP of content (2026-27 book); pasted clips carry the overlay glued to its text | exclude overlays from rows (rotated-line filter), let riding fragments stay (source-faithful); disclose — erasing them punches holes in question text |
| Ad pages assumed contiguous between papers | 2026-27 book interleaves full-page image ads INSIDE paper blocks | classify content by header marker (run header OR printed number), never by adjacency; inspect every anchorless page |
| Contents page disagrees with solved printed numbers | contents listed SP01 at printed 5; truth was printed = pos + 3 | contents only disambiguates; anchor-stream check proves membership |
| Huge source file can't reach the sandbox via curl | bash egress limited; Google blocked | Drive connector `download_file` stages binaries to `google_drive/<name>` in the workspace — use it |

---

## 9. Key constants (copy exactly)

```
PW, PH               = 576.0, 792.0
CONTENT_TOP, BOT     = 56.0, 745.0
Y_WIDE_START         = 65.0
Y_COL_START          = 72.0
QUESTION_GAP         = 8.0    # between question blocks
INTRA_GAP            = 4.0    # between pieces of one block
OLD_PIECE_GAP        = 8.0    # old-paper sub-split pieces
QNUM_RE   = ^(\d{1,2})\.\s*(\S.{0,22})?$            # anchor, bold, x<45 or 294–303
SOL_RE    = ^[\s\u0001]*(S+ol|Ans)\s*:               # solution start
MARK_RE   = ^[\s\u0001]*O[\s\u0001]*$|^\s*or\s*$     # separator candidate (must ALSO be bold+serif)
SECT_RE   = ^(SECTION|Section)\s*[-–—]?\s*[A-E]$
PRINTED_RE= page\s+(\d+)
HEADER: ArialNarrow 11pt #939598, baseline y=44.0083
column dx translation ≈ ±261 pt
```

Paper numbering: `Paper_{N+2}` = SAMPLE PAPER `N` (new book); source ranges in
`extracted_papers/extraction_report.md`. Old papers: Paper_01 = CBSE Exam Paper
2026, Paper_02 = CBSE Exam Paper 2025.

**2026-27 book (`Nodia_2026-27/`, separate deliverable):** `Paper_01..20` =
SAMPLE PAPER 01..20, year heading "Class - 12th Exam - 2026 - 27"; content
pages 576×792; CONTENT_TOP=56, CONTENT_BOT=755 (content reaches 749.6;
footer line at y 769–783); header baseline unchanged (44.0083); anchors at
x=36/297 only; dx ±261 unchanged; 795 `SSol :` markers + `Ans :` variant in
SP04 (marker rows may carry a leading \x01 — regex must allow it);
engine `.work/extract27.py` (paths + rotated-NODIA filter + 545 redaction
right edge are the only deltas from the 2025-26 engine).

**Solutions PDFs (`Nodia_2026-27/solutions/`, `solutions27.py`):** inverted
keep/drop machine over the same stream (anchor → drop question text + label
slot "N." bound to the following piece so labels never orphan across columns;
`SSol`/`Ans` → keep; sect → keep; mark → drop until next sol). Preamble: keep
title rows + rule, drop General Instructions (row clusters can mix title with
instruction lines — split at ROW level). Inline book ads = curved-text boxes
at exact width 243pt (h=50 odd / 71 even papers, 16 of 20 papers) and star
rows `***` — drop (never in question PDFs; they live in solution regions).
Answer-key letters: 353 from conclusion phrases ("Thus (b) is correct option"),
47 from letters printed after `SSol :`/`Ans :` (SP03/04 style) or
concluded-value↔option matches — always verify against solution text.
Base-14 Times-Bold ('tibo') for inserted labels/key: the source's embedded
Euclid-Bold is a subset that silently lacks glyphs (e.g. 'B'). Save deliverables
with `garbage=4, deflate=True, use_objstms=1` (slab-built PDFs shrink ~5×).

---

## 10. Deliverables & repo state (as of commit `9ced072`)

- `extracted_papers/Paper_01..22.pdf` — the 22 question-only papers (page
  counts 6,6,5,6,5,5,5,6,5,5,6,5,5,6,6,6,5,5,5,5,5,5).
- `extracted_papers/extraction_report.md` — source→output mapping + method.
- `extracted_papers/phase_2_audit_report.md` — VERIFIED/ASSUMED audit.
- `PHASE_2_PROGRESS.md` — resumable checkpoint (all stages done).
- `PROJECT_HANDOFF_NODIA_EXTRACTION.md` — Phase-1 history (never delete).
- Repo: `hh6762907-png/Nodia-`, branch `arena/7d4f68ab-nodia`, remote pushed.
- Untracked working tree: `.nodia_work2/` (engine, dumps, logs, renders) —
  keep untracked; it is the reproducible workshop for any fix.

## 11. If asked to fix/re-run something

1. Read `PHASE_2_PROGRESS.md` + this file + the audit report.
2. Reuse `.nodia_work2/scripts/extract.py` (probe → new/old → validate); do
   not rewrite the engine unless a fix requires it.
3. Fix in small batches with validation gates; update the checkpoint file.
4. Re-verify before claiming success (§7); amend or add a new commit on the
   same branch; push without force.

---
*End of agent skill. Keep this file current: after any future fix, append the
new failure mode to §8 and the new constant/behavior to §9.*
