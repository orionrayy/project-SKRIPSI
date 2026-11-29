# Generalized Thesis-QA Lessons — Privacy-Safe Engineering Transfer

This document records reusable quality patterns from private thesis-review work. It intentionally excludes the student's identity, institution, title, Turnitin score, report/submission identifiers, source labels, passages, DOCX/PDF bytes, respondent names, individual scores and case-specific hashes.

## Patterns that should be enforced by the platform

1. **A similarity percentage is not a plagiarism verdict.** Report metadata, visible exclusions and matched-source inventories must be stored as provenance. The platform must not infer misconduct or predict another run's score.
2. **A before/after list is not proof of document synchronization.** Each revised passage needs a stable identifier, an exact original-source match, a candidate-document match, a unique-location status, and an explicit disposition for missing or ambiguous passages.
3. **Marked-region counts must distinguish unique passages from repeated highlights.** Duplicate source matches should preserve the underlying evidence while preventing double-counting of the same document passage. Low-confidence and unmapped regions must remain visible.
4. **Instrument validity is instrument-specific.** Evidence for one questionnaire cannot be silently transferred to a distinct oral-performance rubric. Aiken's V item coverage must be reconciled with the actual instrument version and validator forms.
5. **Reliability is construct-specific.** A combined coefficient across distinct constructs must not be used as proof that each scale is reliable. The data layout, scoring model and item grouping require review.
6. **ICC needs a fully specified model.** Record model, single/average measurement, consistency/absolute agreement, number and identity class of raters, and the actual rating design before interpreting the coefficient.
7. **Paired tests require a verified pair key.** Matching rows by table order is not enough. The platform must require a stable pseudonymous participant key in private workspaces and should block inferential interpretation when pairing is unverified.
8. **An inferential result needs the relevant output table and assumptions.** A reported t statistic and p value without the paired-test output or required assumption evidence remains conditional.
9. **The instrument, variable and outcome must not be conflated.** Survey constructs and performance-test scores are distinct outcomes unless the measurement model explicitly connects them.
10. **Causal language must reflect design strength.** A one-group pre/post design can show observed change; it does not by itself isolate the intervention from other temporal or contextual factors.
11. **Document fidelity is independent from academic validity.** DOCX/PDF openability, page layout, table/footnote integrity, citations, statistical correctness and human institutional review are separate acceptance gates.
12. **A final package needs a single provenance chain.** DOCX, rendered PDF, TXT before/after export, register, run manifest and hashes must describe the same exact build. Stale hashes must block release.

## Platform implementation references

- `src/project_skripsi/revision_qa.py`
- `src/project_skripsi/turnitin_reports.py`
- `schemas/quality/turnitin-report-audit.schema.json`
- `schemas/quality/turnitin-report-comparison.schema.json`
- `schemas/quality/empirical-study-consistency.schema.json`
- `docs/quality/REVISION_QA_V0_7.md`
- `docs/quality/TURNITIN_REPORT_QA_V0_8.md`

Tests must use synthetic fixtures or otherwise authorized, non-identifying material. Do not copy private thesis passages into public fixtures or training datasets.


## Additional sanitized document-layout lessons — 2026-11-29

A later multi-revision internship-report task exposed recurring defects that should be treated as regression classes, not as a new universal design template. No student identity, institution identifier, client source image, original manuscript text or private artifact hash is reproduced here.

1. **Template fidelity is structural.** Preserve the provided section order and source-specific conventions. Do not replace a detailed supplied organization chart with a generic chain or summary. Reconstruct all visible nodes and connector topology; label obscured items unknown.
2. **A paragraph's center alignment is not proof of visual centering.** Inherited first-line indents, table-cell widths, grid offsets and tabs can shift a centered chart or image.
3. **Inspect each OOXML section.** Unintended landscape sections can make only selected pages wider. Page-number footer linkage and Roman/Arabic numbering may reset after section changes.
4. **Front matter is a continuous composition.** A stray author-name page, orphan signature block, unbalanced approval columns, inconsistent heading weight or misaligned signature row is a document defect even when text is correct.
5. **Tables need semantic and geometric QA.** Number columns must fit the longest expected identifier; long descriptions should not be fully justified in narrow cells when words stretch; split tables need intentional repeated headers and row behavior.
6. **List-of-figures, list-of-tables and TOC are derived data.** Rebuild and compare every page reference against the final rendered PDF after every pagination mutation.
7. **Source transcription needs item-level verification.** A single incorrect journal activity is a content integrity defect even if the table looks polished. Compare each transcribed entry against the original image, retain status labels and do not infer missing activity.
8. **A complete screenshot cycle is mandatory.** Render all pages, use contact sheets for whole-document navigation, inspect changed pages and neighbors at full resolution, re-render after each fix and run a before/after pixel diff. Do not declare unaffected pages identical without full comparison.

See `docs/quality/DOCUMENT_FIDELITY_AND_VISUAL_QA_STANDARD_V1.md` for the reusable procedure. These lessons do not change the research-phase ledger or imply institutional acceptance.
