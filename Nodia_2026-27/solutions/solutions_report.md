# Solutions — CBSE Class 12 Mathematics (Code-041), 2026-27 (Nodia)

**Deliverable:** `Solutions_Paper_01.pdf` … `Solutions_Paper_20.pdf` — one
solutions booklet per sample paper, in the format the user confirmed:

1. Page 1 heading: the paper's own title block + **SOLUTIONS**.
2. **ANSWER KEY (SECTION - A)** — Q1–20, single vertical list (`1.  B` …
   `20.  A`).
3. Solutions for **all questions 1–38**, numbered, solution-only (no question
   statements), grouped under the book's own section headings (A–E), in the
   book's two-column style.

Source: the book's own printed expert solutions (`SSol :` / `Ans :` blocks in
`CBSE 12th Maths 2026-27.pdf`), painted as native PDF vector content —
original fonts (Euclid family), math typography, tables, and solution figures
preserved exactly as printed. Nothing is retyped or rebuilt from plain text.

## Per-paper summary

| Paper | Pages | Answer key | Solution blocks | Notes |
|---|---|---|---|---|
| Solutions_Paper_01 | 12 | 20 | 38 | Q17's printed stem is garbled in the source (unaffected; solution is fine) |
| Solutions_Paper_02 | 15 | 20 | 45 | 45 = case-study sub-part solution markers |
| Solutions_Paper_03 | 13 | 20 | 38 | book prints answer letters after `SSol :` |
| Solutions_Paper_04 | 14 | 20 | 45 | uses `Ans :` markers |
| Solutions_Paper_05 | 10 | 20 | 38 | |
| Solutions_Paper_06 | 14 | 20 | 38 | |
| Solutions_Paper_07 | 13 | 20 | 38 | |
| Solutions_Paper_08 | 13 | 20 | 38 | |
| Solutions_Paper_09 | 13 | 20 | 38 | |
| Solutions_Paper_10 | 12 | 20 | 38 | |
| Solutions_Paper_11 | 9 | 20 | 38 | |
| Solutions_Paper_12 | 10 | 20 | 38 | |
| Solutions_Paper_13 | 15 | 20 | 45 | |
| Solutions_Paper_14 | 10 | 20 | 38 | |
| Solutions_Paper_15 | 15 | 20 | 45 | **Q38: source defect** — book prints only the case-study introduction + photo, no sub-questions and no solution; a note is placed under label 38 |
| Solutions_Paper_16 | 11 | 20 | 38 | |
| Solutions_Paper_17 | 12 | 20 | 38 | |
| Solutions_Paper_18 | 15 | 20 | 45 | |
| Solutions_Paper_19 | 12 | 20 | 38 | |
| Solutions_Paper_20 | 13 | 20 | 38 | Lavanya case study (same source text as SP01 Q38) |

Total: **251 pages**.

## Answer key (Q1–20)

Letters were read from the book's own solutions: 353 from explicit conclusion
phrasing ("Thus (b) is correct option.", "Reason is correct explanation…"),
47 from the answer letters the book prints after `SSol :`/`Ans :` (SP03/SP04
style) or by matching the solution's concluded value to the printed options
(SP05/07/08/09/10 style) — each verified against the solution text.

```
SP01: B D A A D A D B B B D C C C A C D D B A
SP02: B A C C D B B D B C C D C A B D B A B A
SP03: B D C A C C A B C C B B B A A A B A B B
SP04: B A C D C C B A D A A D C B D B B D D A
SP05: B C A A B C A C C B B C A C A B C B A A
SP06: C B D A C C D A B C B B C A B B B A D A
SP07: B A B A A D C B A C C A B A A B B C B A
SP08: C D B C C B C B A B B D A D D D A D B C
SP09: B A A C D A C C C A B A B A B B D D D A
SP10: B A A C C A C C A C A A B B A D A D A C
SP11: A D A B B D C A C D C A C D A B B D A C
SP12: B A B A D A C C A C D D C A A D B C A A
SP13: A D C B C B C C B B B D C B A C C A B C
SP14: C B B D C B C A B C B A D D A B D C C A
SP15: C D B A B D C C B A B C D C D B A B B A
SP16: B C C A A D B D B B C C D A D A D B A C
SP17: D C D D C A A D C C C D B A A C C D C B
SP18: B D A B D D A C A A D A A D A C B C D A
SP19: B C A B C B C B C C D D B D C D C D B B
SP20: B C B C D D D B C A B B A C B B B B C D
```

Assertion–Reason (Q19–20) follow the standard mapping: (a) both true and
reason is the correct explanation, (b) both true but reason is not the correct
explanation, (c) assertion true / reason false, (d) assertion false / reason
true.

## Method

`Nodia_2026-27/.work/solutions27.py` reuses the question engine
(`extract27.py`) page rows, grouping, clip computation, and two-column packer,
with an **inverted keep/drop machine**: question anchors drop their question
text (replaced by the question's number in bold), `SSol :`/`Ans :` markers keep
their full solution, section headings keep, internal-choice `or` separators
drop until the next solution. Question numbers are re-inserted in Times-Bold;
everything else is painted from the source pages. Book chrome (headers,
alternating footer banners, printed page numbers) is reproduced as in the
question papers; inline book advertisements and star-ornament rows are removed
(they are not part of any solution).

## Validation (20/20 OK)

- every page 576×792 pt;
- labels 1…38 present, in order, one per question;
- page-1 key = 20 lines, letters match the verified key table;
- no question-stem text appears anywhere (solution-only);
- solution marker counts match the book (38 or 45 per paper).

## Known source defects (preserved, not repaired)

1. **SP15 Q38 (Brine case study):** the book prints only the introduction and
   a photo — the sub-questions do not exist anywhere in the source, so the book
   has no solution either. Label 38 carries a short note instead. (The
   question paper has the same defect.)
2. **SP01 Q17:** the printed question stem is garbled in the source book (as
   reported previously); the printed solution itself is complete and included.
3. **Lavanya case study** is identical in SP01 Q38 and SP20 Q38 (source
   duplication) — each paper keeps its own instance, as printed.
4. Rotated red "NODIA" watermark fragments glued to source content are
   preserved (source-faithful), as disclosed for the question papers.
