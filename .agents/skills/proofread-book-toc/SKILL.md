---
name: proofread-book-toc
description: "Proofread a typeset book PDF’s printed table of contents against its actual body headings and opening folios, in both directions. Use for 目录校对、目录漏项、题名和起页复核, including scans, vertical text, single-page columns, two-page spreads and mixed layouts."
---

# Proofread a book’s table of contents

Deliver an editorial report in the user's language. Use the supplied book PDF as the evidence. Keep the original intact. Check the correspondence of the printed contents and the book's actual structure. Leave manuscript fact-checking and unrelated copyediting to their own assignments.

## Establish the reading order and printed pagination

- Inspect the title pages, paper contents, body opening, end matter and transitions. Record the physical PDF length, printed contents range, body range, volumes available and numbering runs (such as Roman front matter or a restart at 1).
- Distinguish two columns sharing a folio from two facing pages with separate folios. Use the gutter, folio positions, running heads and text flow. Determine reading order from the book, including for vertical or right-to-left setting. At any change between single pages and spreads, anchor the folios again on both sides of the transition. A folio can appear at the top or outer edge.
- Record the physical PDF page (1-based), panel or column when needed, and printed folio separately. On a chapter opening with a suppressed folio, infer the number only from an anchored, continuous sequence and mark it as inferred. If a numbering run remains uncertain, label it `PAGE_MAPPING_UNRESOLVED`, give the affected range and continue checking titles.

## Read the book in both directions

1. **Inventory the paper TOC.** Transcribe each entry with its original wording, number, parent, level, printed target if present and source location (PDF page and region or bounding box). Preserve a raw reading alongside any normalized comparison form. Keep unpaginated parents, multi-line titles, subtitles and credits distinct. PDF bookmarks can help navigate.
2. **Inventory body headings independently.** Sweep the body and end matter in reading order, including pages that no TOC entry points to. Identify the opening of each chapter, essay or section using its typography, neighbours and the transition into text. Record numbered and unnumbered peers. Distinguish actual headings from running heads, figure captions, quotations, lists and credits. Use the TOC's observed selection depth and any stated editorial policy when assessing front matter, auxiliary material or lower levels.
3. **Reconcile the two inventories.** Pair each occurrence within its parent and sequence. Check full title, number, subtitle, hierarchy, order and starting folio. Search is useful for locating candidates. Inspect the layout at the hit, and visit the printed target when search finds none or several. A hit on a continuation or on the opposite half of the same PDF page does not establish a match. Record extra TOC entries, renamed titles, and in-scope body headings omitted from the contents. Distinguish editions, cross-volume references and unavailable pages where relevant.

## Resolve differences on the page

Use native characters, spans and coordinates for discovery. If OCR, a hidden text layer, a glyph substitution or column ordering produces a difference, inspect the original page image at a readable scale. Verify title boundaries and subtitle wraps against comparable headings. Compare rare characters by their visible structure and retain their printed form. Preserve letters, case, numbering, meaningful spaces, punctuation, and simplified/traditional or variant characters. Treat purely visual tracking, dot leaders and ordinary line wrapping as layout. Where a space or glyph could change the title and its status cannot be established, leave the exact position for editorial review. Record the byline separately unless the book treats it as part of the title.

## Report for an editor

- Lead with findings that merit action. For each give an ID, type, exact TOC and body readings, both levels, TOC target, actual printed opening and physical PDF page/side, confidence and a short explanation. For an omission, quote the body title and identify its position between neighbouring entries. Distinguish an evidenced wrong candidate folio from an independently established true opening.
- Use suitable labels such as `BODY_ONLY_POSSIBLE_TOC_OMISSION`, `TOC_ONLY_POSSIBLE_MISSING_BODY`, `TITLE_TEXT_MISMATCH`, `SUBTITLE_BOUNDARY_MISMATCH`, `NUMBERING_MISMATCH`, `HIERARCHY_MISMATCH`, `ORDER_MISMATCH`, `PAGE_MISMATCH`, `VOLUME_SCOPE_MISMATCH` or `EXTRACTION_UNCERTAIN`. Mark HIGH for clear page evidence, MEDIUM for a credible alternative interpretation, LOW for inadequate evidence.
- Give the number of paper TOC entries and independently identified in-scope body headings, the matched occurrences (including matches with discrepancies, if counted), fully consistent entries, findings by confidence, unreadable ranges, extraction gaps and page-mapping status. State the counting rule. Group normal entries in the summary. Provide screenshots or a full ledger only when helpful or requested.
- When no high-confidence discrepancy was found, say so explicitly (Chinese: “本轮未发现高置信目录—正文不一致”). Identify pending items even in that case. If the reverse sweep, some pages or visual verification could not be completed, delimit the coverage and avoid a whole-book clearance. For a long book, preserve entry IDs and coverage as you continue across batches.
- End the formal report with `THIS IS AN OPERATIONAL EDITORIAL REVIEW, NOT SOFTWARE VALIDATION EVIDENCE.`
