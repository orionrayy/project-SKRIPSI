# Document Fidelity & Multi-Step Visual QA Standard v1.0

**Status:** proposed reusable document-quality contract for Project-SKRIPSI workspaces  
**Applies to:** academic papers, school assignments, PKL/internship reports, practicum reports, proposals, structured office documents and other paginated outputs.

## 1. Source precedence and fidelity

Apply sources in this order:
1. User's explicit current brief and rubric.
2. The exact client/institution template and the latest editable source.
3. Supplied supporting files, images, forms, organization charts and samples.
4. A versioned institutional/document-family profile whose origin is known.
5. Generic platform defaults.

The lower source never silently overrides a higher one. Inspect source files directly before editing. Record which version is the base. When two sources conflict, retain both observations with provenance and identify the conflict; do not reconcile by guessing.

Use evidence labels:
- **Verified:** directly inspected/measured or supported by authoritative evidence.
- **Reported:** provided by a client/user but not independently confirmed.
- **Inferred:** an interpretation that must be labeled.
- **Unknown:** not readable, missing or unsupported.
- **Deprecated:** superseded by a named newer source.

Never invent names, staff positions, signature/approval details, dates, attendance, journal activities, quotations, company procedures, structure hierarchy, sources or page references. Preserve the actual detail of supplied charts/diagrams. A summary is not a faithful substitute where the client provided a detailed source. Unreadable text remains marked unreadable.

## 2. Requirement and structure mapping

Before drafting:
- Convert the client prompt/rubric/template into a requirement matrix with one row per required section, item, table, figure, attachment or field.
- Build a semantic outline matching the actual source structure. Do not add standard sections that the template does not ask for; do not omit requested items.
- Map each content block to its evidence origin and status.
- Define the front matter, body, appendix sequence, numbering systems, captions, references and signature arrangement before styling.
- Keep academic validity/content correctness, document compliance and visual acceptance separate.

For documents with organization charts or workflows:
- Record each visible node, label, grouping, connector direction and branch relationship before rebuilding.
- Reproduce the source's topology, not merely its top-level categories.
- Validate node count and edge/connectors against the source.
- Keep ambiguous labels unknown. Do not infer a hierarchy from employee titles or supervisor relationships without source support.
- For operational workflows, separate the student's actual steps from official company SOPs or external best practice. Clearly label client-reported steps.

## 3. Document style profile

Pin the formatting profile to a source reference and version. Include:
- page size and per-section orientation;
- top/right/bottom/left margins and gutter;
- body font, body size and line spacing;
- heading levels, font sizes, weights and spacing;
- first-line/hanging indents, list alignment and numbering;
- page numbering, Roman/Arabic transitions, section restarts, header/footer linkage;
- table widths, column widths, cell padding, header-row repeats and row split policy;
- image width/height, crop, aspect ratio and alternative text;
- caption format and numbering;
- logo and color use only where evidenced by the source/template.

Do not assume that a paragraph with `alignment=CENTER` is visually centered: parent table offsets, cell widths, tab stops and inherited first-line indents can shift content. Inspect actual OOXML plus rendered pixels.

Do not use one global format correction to repair one local defect. Bold must follow semantic hierarchy rather than accidental inherited runs. Do not justify long text inside narrow table cells if this creates expanded word spacing. Protect number/identifier columns from wrapping. Tables spanning pages must repeat headers where appropriate and avoid splitting key rows. Keep captions with the associated image/table.

Signature blocks require intentional whitespace for handwritten signatures, consistent column widths and baselines, adequate spacing between names and roles, and clear distance from footer/page number. Place them according to the actual template rather than defaulting to the vertical center.

## 4. Pagination and cross-page synchronization

Treat physical PDF page index and displayed page label as separate values.
Validate:
- cover page suppression;
- Roman front matter sequence;
- Arabic body sequence starting at the correct page;
- section restarts and continuation across portrait/landscape sections;
- every TOC heading and displayed number;
- every figure and table list label/page number;
- chapter and subsection continuation;
- page-break behavior, orphan headings, widows and table/figure splits.

Recalculate page maps after any content/style/image/section/page-break change. Never reuse a stale TOC, list or PDF.

## 5. Multi-step screenshot QA — required

When the environment can render DOCX/PDF, use the full loop. A saved DOCX or technically openable PDF alone is not acceptance.

### Step A — Baseline
Render the original template and current source. Keep a baseline PDF and page images. Record renderer/version, fonts if available, DOCX/PDF hashes, page count and dimensions.

### Step B — Whole-document contact sheets
Render every page at a readable resolution (typically 150–200 dpi where feasible). Generate labeled contact sheets that cover **all** pages at a consistent thumbnail scale. Review global rhythm, margins, orientation, density, page ordering, page-number placement, blank/sparse pages and discontinuities.

### Step C — Full-resolution inspection
Open every modified page at 100% or equivalent, plus the previous and next page. Always inspect:
- cover and all front matter;
- approval/signature pages;
- TOC, list of figures and list of tables;
- chapter transitions and chapter endings;
- pages with tables, figures, diagrams and workflows;
- bibliography and every appendix;
- every page around a section or orientation change.

Inspect top, center and bottom areas, both side margins and the footer. Look for clipping, stretched images, broken lines, orphan captions/headings, asymmetry, uneven columns, inconsistent font weights, inherited indents, unusual whitespace, table splitting and number restarts.

### Step D — Defect register and local correction
Record: page, element, defect class, source evidence, severity, expected change, affected neighboring pages and validation method. Fix the source DOCX/OOXML. Do not patch the PDF as a substitute for fixing the editable file unless the user explicitly requests PDF-only editing.

### Step E — Re-render and visual diff
After each meaningful edit, render the **entire** document again. Rebuild all contact sheets. Inspect changed pages and neighbors at full resolution. Compare before/after images pixelwise where possible. Categorize changed pages as target change, expected pagination ripple, acceptable collateral, or regression. Never state that unaffected pages are identical unless the full-page diff proves it.

### Step F — Synchronization pass
Verify heading-to-TOC, figure-to-list, table-to-list and physical-page-to-displayed-label mappings using the final PDF. Verify all section dimensions and numbering after every orientation change.

### Step G — Final exact-build proof
Deliver the DOCX and PDF produced from the same exact build. Validate ZIP/OOXML integrity, PDF preflight, encryption, page count, page dimensions, image/table access semantics, and file hashes. State the number/range of pages visually inspected and unresolved warnings. Any later edit invalidates final QA.

Contact sheets help navigate, but do not replace close inspection. Thumbnails cannot certify fine alignment, small-font legibility, exact signatures, crop, line wrapping or clipped details.

## 6. Four separate acceptance gates

| Gate | Evidence |
|---|---|
| Content integrity | source traceability, full requirement coverage, no invented claims, correct transcription |
| Layout integrity | OOXML structure, section geometry, style hierarchy, pagination, tables, figures, footer |
| Visual composition | page balance, symmetry, spacing, typographic rhythm, readable diagrams, full-res screenshots |
| Reader usability/accessibility | find-and-understand tasks where appropriate, semantic table headers, meaningful alt text and navigation |

A static visual metric is a diagnostic only. It cannot certify aesthetics, readability for a real user, institutional acceptance or eye-tracking. Reader task status remains `NOT_RUN` until a real test occurs. Eye-tracking remains `NOT_MEASURED` without instrumented evidence.

## 7. Release states

Use precise status:
`SOURCE_REVIEWED` → `DRAFT_BUILT` → `RENDERED` → `STRUCTURE_VERIFIED` → `VISUAL_QA_COMPLETE` → `READY_FOR_USER_REVIEW` → `USER_ACCEPTED`.

Institutional signing is separate: `INSTITUTIONAL_SIGNOFF_PENDING` or `INSTITUTIONAL_SIGNED`. Never mark human or school acceptance by automated checks.

## 8. Regression classes to test

Maintain synthetic, privacy-safe fixtures for:
- stray/blank front matter pages and author signature orphaning;
- asymmetrical approval columns and signature blocks positioned too high or colliding with footer;
- mixed portrait/landscape sections under a portrait-only profile;
- page-number restart or wrong Roman/Arabic handoff;
- stale TOC and figure/table lists after page shifts;
- bold/italic contamination and heading-size drift;
- centered diagrams/images shifted by inherited paragraph or cell indent;
- missing organization-chart nodes or incorrect connectors;
- narrow numeric columns and awkward wrapping;
- justified narrow-cell text with stretched word spacing;
- non-repeating table headers and split rows;
- figure captions separated from images;
- aspect-ratio distortion, poor cropping and appendix image imbalance;
- transcription discrepancies when a retyped journal/table is not verified against original source images;
- clipping, overlap, widows, orphans, unusually sparse/dense pages and unintended whitespace.

Public tests must use synthetic data. Case-specific client files, names, student numbers, institutions, private hashes and source text remain private.
