---
name: research-paper-reading
description: Screen, skim, read in depth, or revisit a research paper and maintain its single evolving note. Use when understanding a method, checking a figure or appendix, selecting a baseline, verifying whether a result supports a downstream claim, or revising notes after a correction.
---

# Read and revisit a research paper

Start from the decision or question this paper might change. Check the researcher's project register and notes first to find any existing paper ID, note file, saved copy, and version. Resolve identity by title, authors, and DOI or preprint ID. Reuse existing material to avoid duplicate notes or redundant checks. Write notes in the researcher's requested language (or match the conversation and existing project notes if unspecified).

## Choose reading depth and track status

Keep screening entries in the paper register; once you read the text or inspect a figure or appendix, keep one note per paper under its paper ID and update it in place:

- **Screen** in the paper register: verify identity and abstract, record the task, authors' stated contribution, and reason to follow or defer (distinguishing "covered by a similar paper", "missing background", and "not prioritized yet").
- **Skim** the main text using [assets/quick-note.md](assets/quick-note.md): trace the problem, method outline, and main finding with exact locations, and record what remains unread.
- **Read in depth or run a targeted check** in the same note using [assets/paper-note.md](assets/paper-note.md) and the matching section of [references/reading-by-contribution.md](references/reading-by-contribution.md). A targeted check can verify one claim while the paper stays `Partly read`.

Track four properties separately: file availability, planned role (such as "planned for deep reading"), actual reading state (`Screened`, `Skimmed`, `Partly read`, `Read in depth`), and extra checks (`code inspected`, `derivation checked`, `experiment run`, each with exact scope). Never overwrite actual reading state with planned effort, and never batch-reclassify `Partly read` entries as `Skimmed` without verifying each paper.

## Revisit an existing paper

When reopening a paper to resolve a doubt, check an appendix, or verify a figure:

1. Start from the existing note and downstream topic or idea to pinpoint the exact gap.
2. Reuse already-extracted text and skip re-verifying already-confirmed metadata or explained mechanisms.
3. Check attachment titles and contents before reading so a reporting checklist is not mistaken for a technical appendix.
4. Inspect the original PDF page whenever text extraction obscures an equation, axis, denominator, or table entry.
5. After filling the gap, update the note's research story and conclusions so old and new sections stay consistent, and add a dated revision entry.

## Reconstruct method and verify evidence

Identity verification and claim verification are separate tasks: a valid DOI does not confirm that the paper supports a specific downstream sentence. Cite the published version when available, and always record the version actually read alongside section, figure, table, equation, or proposition locations (for example, `R02 / C1 / Fig. 3b / v2`).

- **Method**: trace one concrete case from input to output, separating information accessible during training or fitting from information available at inference or use. Distinguish reused standard components from the step carrying the contribution. Label any hand derivation as your own with its assumptions.
- **Per-experiment protocol**: attach data source, independent sample units, split, comparator setup, budget, metric definition, and uncertainty to each individual experiment. A single paper can use different splits or budgets across its main table and appendix.
- **Figures and theory**: check axes, units, legends, denominators, and error definitions on decisive figures; note which factors an ablation changes together. For theory, check assumptions, quantifiers, proof structure, and whether the analyzed object matches the implemented algorithm, recording separately whether you followed the outline or checked steps line by line.
- **Facts vs. inference**: keep author-reported findings, evidence-supported interpretations, your own derivations, and proposed tests separate. Distinguish `not read in this round`, `not reported in the paper`, and `evidence shows not done`. Include unfavorable results with their conditions, and report completeness, validity, and reproducibility separately without collapsing them into one score.
- **Implementation checks**: record repository version, file, and function inspected, noting any discrepancy between the paper and code.

## Propagate corrections downstream

Assign stable claim IDs (`C1`, `C2`, ...) to results reused elsewhere, and keep the same ID if a claim is narrowed or corrected. When a revisit changes an interpretation:

1. Update the paper note and log the change with date, new source location, and affected claim IDs.
2. Search ongoing topic syntheses and idea notes in the researcher's project for that paper ID and claim ID.
3. Check why each file cites the paper: revise only the passages that depend on the changed condition, leaving unaffected ideas that cite the same paper for another reason intact. Keep dated reports unchanged, adding a correction link if readers still rely on them.

## Handle missing files or host tool limits

Use whatever local file, PDF, vision, or web tools the host provides to inspect full text and supplements. If only an abstract is accessible or a figure or appendix cannot be read, record the authors' stated contribution, name the exact missing section and affected claim, and continue with accessible evidence; do not guess or treat an abstract as full-text verification.
