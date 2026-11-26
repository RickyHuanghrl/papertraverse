# Research workflow

This workflow supports multi-round literature research where reading can split, redirect, or reframe the question. Each round starts with a concrete uncertainty and ends when the researcher has evidence for a decision or knows exactly which source is still missing. Instructions and templates are maintained in English; write notes, syntheses, and reports in the language the researcher specifies.

For quick orientation and example requests, see [README.md](README.md).

## 1. Start, resume, and organize records

Start at the specific point you need to resolve. For a factual check, inspect the cited passage. For a method comparison, align the two experimental protocols. For a proposed idea, inspect the premise that could change its usefulness. For a draft discussion, check the sentence that needs support and revise the passage.

A solo researcher handles both evidence gathering and direction choices. In a team or multi-agent setup, keep evidence gathering and analysis distinct from choosing a direction, committing resources, or starting implementation. When multiple chats share one research directory, assign each chat distinct files to write and pass findings through file links.

### Workspace layout (optional default)

Keep your research records in your own project directory outside this repository. For a single paper or quick question, one Markdown file is enough. Create additional files only when the project grows, or map these roles onto your existing folder names and paper IDs:

| Default location | What it stores | How to maintain it |
| --- | --- | --- |
| `INDEX.md` | Current question, entry links, live branches, recent decisions, and next step | Read first when resuming. Update the current judgment directly and log only changes that alter direction. |
| `papers.md`, `notes/` | Register of paper IDs, versions, file paths, and reading states; one evolving note per paper | Keep screening rows in `papers.md`. Expand into `notes/Rxx_short-title.md` when reading the text, keeping stable claim IDs (`C1`, `C2`, ...). |
| `searches.md` | Triggering question, sources, queries or citation trails, hits, and stop reason | Use when searches might repeat across rounds or when new terminology uncovers a branch. |
| `topics/` | Living cross-paper syntheses answering a shared question | Link directly to paper notes and claim IDs. Revise in place when new evidence resolves or reframes a divergence. |
| `ideas/` | Standalone notes for ideas that merit independent tracking | Keep status, evidence links, competing explanations, and revision history together. |
| `reports/` | Dated snapshots prepared for a meeting or handover | Preserve the date and context of that meeting; link back to living topics and ideas so readers find later updates. |

### Host tool boundaries

Reading supplied notes or text requires only local file access. Live web search, bibliographic lookup, PDF text extraction, and visual inspection of figures or equations rely on tools provided by the host agent or an external library such as Zotero or ScholarAIO. When a source or tool is unavailable, name the exact missing section and affected claim, then continue with accessible evidence.

## 2. Explore in both directions and manage branches

Keep two complementary search paths open:

1. Outward exploration: start from an observed need, recurring phenomenon, survey, conference program, or dataset to surface problem formulations and methods outside your current vocabulary.
2. Inward verification: follow an existing idea back through its assumptions, foundational methods, later citations, and competing explanations to test whether the premise holds.

After each reading batch, state what new knowledge it added, what earlier understanding changed, and what question it raised before choosing the next step.

| What the evidence shows | Next move | Record update |
| --- | --- | --- |
| Results keep coming from one group, dataset, or vocabulary | Search from another community's terms or from an independent practical need | Log the new query and added coverage |
| A result would alter a proposal, but its conditions are unclear | Reopen the relevant method section, figure, appendix, or newer version | Revise the paper note and trace every downstream claim that relies on it |
| Two mechanisms predict the same outcome under current observations | Identify a condition where their predictions diverge and check whether it is observable | Keep both open while the distinction matters; merge proposals only when goal, operation, and relevant conditions coincide |
| A close neighbor already solves part of the task | Identify the remaining gap and judge whether it still matters to the user | Adopt, narrow, redirect, or pause the idea with an explicit reason |
| The choice turns on an assumption, resource, or trade-off | Present the live alternatives and their evidence to the decision-maker | Record the decision and the condition under which deferred branches reopen |

### Separate value, evidence, feasibility, and draft maturity

When comparing candidate directions, assess four dimensions separately and avoid collapsing them into one score:

- Research value: why solving the problem matters if the mechanism works.
- Evidence and method basis: what primary sources or derivations already support versus what remains hypothesized, and what distinguishes it from the closest work.
- Execution conditions: whether required data, observations, ground truth, or compute exist now or still need to be built.
- Draft maturity: how detailed or polished the current write-up is.

A well-developed draft often reflects time already spent, not stronger merit. Living syntheses may keep branches at different stages of maturity without forcing a fixed candidate count or premature ranking.

## 3. Search, screen, and track coverage

Choose the search relation explicitly before writing queries:

- Direct substitute: encode the decision to be made, the information available at decision time, and the main cost constraint.
- Transferable mechanism: keep the core operation or constraint in the query and replace domain-specific terms.
- Citation tracing: trace references backward to foundational methods and forward to follow-up studies. Read the citing paragraph to verify whether it adopts the mechanism, presents a counterexample, or cites the paper only as background.

Use complementary sources suited to the field (proceedings, journals, academic indexes, preprints, and author repositories). Citation counts and public search rankings help discovery, reflecting only that search's scope. Treat a paper's future-work paragraph as a search lead: check later citations and adjacent communities before claiming a gap remains open.

Record the date, source, query or citation trail, paper IDs found, reason to read or defer, and any shift in judgment. Exploratory work adjusts queries as evidence changes the question; a formal systematic review requires its own protocol, inclusion criteria, and screening counts.

Each screening entry in `papers.md` needs at least paper identity, abstract-level task and contribution, reason to follow or defer, and reading state. Deferring a paper does not mean it lacks value; distinguish "covered by a similar paper", "missing background", and "not prioritized yet".

## 4. Identify papers, versions, and materials

Check the existing register before downloading another copy or assigning a new ID. Match titles, authors, DOI, and preprint identifiers.

- Group a preprint and its published version under one paper ID, logging each version separately.
- Assign separate IDs to distinct dataset, method, and follow-up papers from the same group, with cross-links noting reused samples or experiments so syntheses do not count one experiment twice.
- Cite the published version when available (verifying accepted, online-first, and volume/issue metadata) and record the version actually read, including source, date, and local relative path. If you use Zotero, ScholarAIO, or another library, keep library links alongside version and figure or section locations so someone with a different PDF copy can still locate the passage.
- Verify attachment identity by title and content; distinguish main text, web previews, reporting summaries, and full technical supplements.

Identity verification and claim verification are separate tasks. A confirmed DOI does not verify that the paper supports the sentence citing it; core claims must locate the section, figure, table, equation, or proposition in the version actually read. When a revision, erratum, or retraction affects a conclusion, update the paper note and dependent records while preserving a dated explanation.

## 5. Read selectively and revisit notes

Match reading depth to the decision at hand. Keep screening rows in the paper register; once you read the text or inspect a figure or appendix, keep one note per paper under the same ID and expand it in place.

| Reading state | What it means | Expected record |
| --- | --- | --- |
| `Screened` | Identity and abstract checked | Register row with task, authors' stated contribution, and reason to follow or defer |
| `Skimmed` | Main text and main results traced | Short note explaining question, method outline, principal finding with location, and unread scope |
| `Partly read` | Selected sections checked, or key gaps remain | Main note naming read locations, verified claims within that scope, and remaining reading gaps |
| `Read in depth` | Main question, method, evidence, and conclusion reconstructed across the material supporting core claims | Complete main note with explicit coverage and any remaining specialist questions |

Track four properties separately: file availability, planned role (such as "planned for deep reading"), actual reading state, and extra checks (code inspection, hand derivation, or experiment run). Downloading a PDF does not automatically schedule deep reading. Planned effort never overwrites actual reading state, and `Partly read` entries must not be batch-reclassified as `Skimmed` without verifying each paper.

Prioritize deep reading for papers that carry decisive evidence, serve as direct competitors, supply foundational theory or algorithms, or create substantive conflicts. Use [skills/research-paper-reading/SKILL.md](skills/research-paper-reading/SKILL.md) with its [short note](skills/research-paper-reading/assets/quick-note.md), [paper note](skills/research-paper-reading/assets/paper-note.md), and [questions by contribution](skills/research-paper-reading/references/reading-by-contribution.md).

### Progressive reading and targeted revisits

For full reading, move through three passes: (1) grasp the question, structure, contribution, and main figures; (2) trace input-to-output flow, assumptions, and claim-evidence links; (3) work through decisive proofs, ablations, appendices, a concrete example, or relevant source code. For long papers, read by complete mechanism or experiment, updating the note after each unit, then review coherence across the whole note.

When revisiting a paper already in the project:

1. Start from the register, existing note, and topic synthesis to pinpoint the exact gap.
2. Reuse already-extracted text and skip re-checking confirmed identity or already-explained mechanisms.
3. Inspect the original PDF page whenever text extraction obscures an equation, axis, denominator, or table entry.
4. Check supplement headers and contents so a reporting checklist is not mistaken for a technical appendix.
5. If access is blocked, record the exact missing section and move on to other papers.
6. After filling the gap, update the research story and conclusions so old and new passages stay consistent.

## 6. Extract reusable evidence

Assign stable claim IDs (`C1`, `C2`, ...) to results reused downstream and cite them with location and version, such as `R02 / C1 / Fig. 3b / v2`. Keep the same claim ID even when a claim is later narrowed or corrected so downstream citations remain searchable.

Attach comparison conditions to each individual experiment; avoid recording a single paper-wide setting. A single paper can use one split in its main table and a different split or budget in its appendix. Record task, dataset, independent sample units, split, comparator information, budget, metric definition, and uncertainty alongside each result, and keep those conditions attached when citing the claim in syntheses so repeated summaries do not strip away applicability limits.

Keep facts, inferences, and gaps distinct:

- Separate author-reported results, evidence-supported interpretations, your own derivations, and proposed tests.
- Separate `not read in this round`, `not reported in the paper`, and `evidence shows not done`.
- Record unfavorable results honestly with the conditions under which they occur; a secondary gap does not automatically invalidate an entire paper.
- Check independent units, splits, information access, and budgets for empirical studies; check assumptions, quantifiers, and theorem-to-algorithm alignment for theory. Report completeness, validity, and reproducibility separately; do not collapse them into one quality score.

## 7. Compare papers on a shared question

State the shared question before assembling results. Compare papers across six dimensions in a living [topic synthesis](skills/open-research-exploration/assets/topic-synthesis.md):

| Dimension | What to compare |
| --- | --- |
| Goal | What each paper actually predicts, estimates, optimizes, or explains |
| Information | Data, supervision, observations, priors, and allowed actions |
| Mechanism | Representation, state updates, optimization, solver, or control process |
| Conditions | Critical assumptions, compute budget, and evaluation protocol |
| Evidence | Theoretical, empirical, dataset, and verification status |
| Relations | Consensus, divergence, conflict, and transferable components |

Verify that papers address the same task before comparing outcomes. Explain results from incompatible splits, supervision, budgets, or metrics side by side under their respective protocols; do not rank their numbers directly.

When results appear to conflict, check definitions, versions, data, implementations, and protocols first. Preserve unresolved conflicts as explicit research questions with each side's evidence and a discriminating test. Count a repeated citation of the same experimental result once. When multiple studies share a dataset, note what is shared and assess the independence of samples, implementations, and experimental runs separately.

A synthesis maps how papers relate, explains why they differ, and names open questions; do not just stitch paper summaries together. Anchor core judgments to verified paper notes and claim IDs, marking leads from skims or abstracts at their actual reading depth.

## 8. Develop ideas and respond to close neighbors

For any candidate idea, specify who needs the capability, what currently fails, which mechanism step changes, why that change should work, and what outcome matters. Keep motivating observations separate from your inferences. For cross-field analogies, explicitly map states, inputs, outputs, feedback, timescales, constraints, and available information, naming what survives the move and what needs redesign.

When developing a new idea, work out the mechanism independently before comparing it against the closest prior work. When returning to an existing draft, state both what the researcher has reason to keep and which specific premise is under review, then go straight to the comparison that tests it. Use [skills/open-research-exploration/SKILL.md](skills/open-research-exploration/SKILL.md) and move longer proposals into an [idea note](skills/open-research-exploration/assets/idea-note.md).

When a close neighbor turns up, decide which of four responses fits:

1. Adopt it: record the exact conditions under which the existing method solves the need.
2. Narrow or redefine the gap: specify what the neighbor still lacks (an unavailable input, a different evaluation unit, or a tighter budget) and check whether that gap matters.
3. Separate competing mechanisms: if two explanations fit the same observations, design an observation or derivation where they predict different outcomes.
4. Archive the duplicate: record the neighbor as the existing solution in the topic synthesis and return to the original motivating phenomenon if needed.

If a revision alters the core research goal, lay out what keeping versus changing the goal produces so the researcher can choose.

## 9. Prepare for discussion or experiment design

### Preparing a decision discussion

When preparing for a meeting or switching sessions, focus on the two or three live choices that need attention now. For each option, explain plainly who needs it, where existing approaches fall short, what the closest work already accomplishes, what trade-off separates the options, and what concrete check would change the choice. Leave deferred branches in the index with their reopen conditions.

### Preparing an experiment plan

Prepare an implementation-oriented plan only when a direction is close to execution. State:

- The research question and intended main claim.
- Where data, supervision, splits, and ground truth come from.
- Three baseline roles where applicable: a simple baseline (to check whether the mechanism is needed at all), a specialized baseline, and a general-purpose baseline.
- Decisive experiments, ablations, and mechanism checks tied to specific claims.
- Compute, storage, and materials still to obtain.
- Expected deliverables and how each plausible outcome would change the judgment.

Keep hand derivations, code inspection, and formal experiments recorded separately, and keep estimated costs distinct from measured resources. Begin implementation only when authorized by the decision-maker.

## 10. Revise on turning points and hand over

Update the register and main note after each substantive reading session, update ongoing topics when cross-paper relationships shift, and update idea notes when premises change. Keep dated reports as historical records of a meeting; add a correction pointer if readers still rely on an older report.

### Tracing downstream impact after a correction

When a revisit changes how a result is interpreted (for example, an appendix reveals a different split or budget than the main table):

1. Update the paper note's claim, claim-evidence row, and research story while keeping the same Claim ID, and add a dated entry to its revision log.
2. Search ongoing topic syntheses and idea notes for that Paper ID and Claim ID (standard text search covers small and medium projects).
3. Check why each matching file cites that paper: does the correction change a number, narrow a comparison scope, or invalidate a core premise? Two ideas can cite the same paper for different reasons; revise only the passages that depend on the changed condition.
4. Update `INDEX.md` (or your project entry file) if the correction changes the active branch or next priority, leaving one concrete next step (exact section, condition, or derivation) and relative paths within the project directory.

When the work later moves into manuscript drafting, draw background, related work, motivation, and evidence tables from these accumulated notes, then unify the narrative, terminology, and citations around the actual experimental results.
