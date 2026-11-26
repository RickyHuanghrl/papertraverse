# Paper note template

Use one stable file per paper (for example, `notes/R01_short-title.md`). Copy everything below the horizontal rule (`---`) into your research folder; the instructions and repository links above the divider stay here. Start with what you have actually read and expand the same file over later rounds. Write mostly in plain prose, use tables to align claims with conditions, omit sections that do not apply to the paper, and remove empty placeholder rows once filled.

For a first skim of the main text, start with the [short paper note](quick-note.md) and upgrade in place when the paper becomes central. Select domain-specific checks from [questions by contribution](../references/reading-by-contribution.md). Length depends on the paper's complexity; coverage and clarity matter more than word count.

---

# Rxx: Full paper title

## Identity and reading status

| Field | Record |
| --- | --- |
| Paper ID & identity | `Rxx`, full title, authors, venue/year, DOI or official identifier |
| Primary citation | Published version when available; verify accepted, online-first, and volume/issue metadata separately |
| Material actually read | Version and date, local relative path, URL or supplement links (mark main text, preview, and attachments separately) |
| Reading purpose | Why this paper is being read and which decision or question it bears on |
| Planned role | Why full analysis is warranted (decisive evidence, direct neighbor, foundational method); keep separate from reading state |
| Reading state | `Skimmed` / `Partly read` / `Read in depth` |
| Coverage & gaps | Sections, figures, tables, and appendices read; note any access or text-extraction gaps |
| Extra checks | Code inspected, derivation verified, or experiment run, each with exact scope (record only what was done) |
| Updated & links | Date; links to related topic syntheses and idea notes |

Note any version difference between the published citation and the copy read whenever it affects interpretation. If full text is unavailable, record that gap here and avoid treating secondary summaries as primary evidence.

## 1. Research story

Open with one sentence stating the core contribution, then write the continuous argument in your own words:

Desired capability -> concrete difficulty of existing approaches -> authors' key insight -> method or study design -> primary evidence -> capability or knowledge added.

Rewrite this section after substantive revisits so it reflects the verified method and results.

## 2. Problem, setting, and closest work

- Practical or scientific need: who needs this capability, what existing methods cost or miss, and where the paper supports that need.
- Task type: prediction, generation, estimation, identification, optimization, mechanistic explanation, benchmark, or system design.
- Problem setup: inputs, outputs, sample or state unit, timescale, available information, allowed actions, and evaluation target.
- Critical assumptions: supervision, priors, independence, observability, or constraints that must hold for the method to work.
- Closest work: foundational methods the paper builds on, and how the nearest alternative differs in target, available information, mechanism, and outcome. Mark which cited papers you read directly versus only through this paper's summary.

## 3. Claims and contributions

Assign stable local claim IDs (`C1`, `C2`, ...) for results reused downstream. Keep the same ID if a claim is later narrowed or corrected so incoming links remain traceable.

| ID | Claim | Type | Essential condition | Primary location |
| --- | --- | --- | --- | --- |
| C1 | Specific capability, property, or finding | Method / theory / data / empirical / system | Assumption or protocol that determines validity | Section, theorem, figure, table, or appendix |

Separate proposed methods, proved properties, and empirical observations. Record claims such as "first" or "best" as author claims alongside the comparisons actually checked.

## 4. Method and study design

### 4.1 Overall flow and information access

Explain how components connect from input to output using prose, brief pseudocode, or a small diagram. Specify what information is accessible during training or fitting versus during inference, deployment, or control.

### 4.2 Key steps

1. Data construction and preprocessing, including whether preprocessing introduces extra supervision or reference labels.
2. What the model represents and which state it maintains.
3. Core computation, optimization objective, or solver step.
4. How parameters, policies, or states are updated.
5. Stopping rule and final output.

Explain how each key design addresses the stated difficulty. Separate standard reused components from the step that carries the main contribution.

### 4.3 Equations, algorithms, and conditions

Include only the equations needed to understand the mechanism. Define symbols, units or dimensions, relationships, approximations, and exact source locations. For numerical methods, note boundary conditions, discretization, stability, or complexity whenever the main results depend on them.

Mark any derivation you add as `Note derivation` and state its assumptions. When text extraction obscures a formula or number, inspect the original PDF page directly.

### 4.4 Worked example

Trace one concrete case from input to output, using an example from the paper or a clearly labeled custom example. For theory papers, a special or limiting case works well; for reviews, trace one representative task. Label custom examples as illustrations rather than experimental evidence.

## 5. Evidence

### 5.1 Experimental and comparison conditions

When a paper uses multiple splits, budgets, or statistical setups (for instance, one split in the main table and another in an appendix), attach each protocol to its specific experiment; avoid recording a single paper-wide setting.

Record the conditions that govern interpretation:

- Data source, size, and independent sample units; distinguish real, synthetic, simulated, and model-generated labels.
- Train, validation, and test splits; use of pretraining or external data.
- Comparator setup: information available to baselines, hyperparameter tuning budget, model capacity, and compute.
- Metric definitions, direction, units, and why each metric answers the stated question.
- Random seeds, independent repeats, and exact meaning of error bars or intervals.
- Training cost versus inference or deployment cost, including hardware, end-to-end timing, or simulator calls.

Record missing details explicitly as `not reported in paper`, `not read in this round`, or `evidence shows not done`, and note whether the gap affects interpretation.

### 5.2 Claim-evidence mapping

| Claim ID | Evidence and location | Setup and comparator | Result | What it establishes / remaining explanations |
| --- | --- | --- | --- | --- |
| C1 | e.g., Sec. 4.2, Fig. 3b, Table 2 (v2) | Data, split, budget, baseline | Reported value or verified trend | Link back to the claim and note other possible explanations |

Keep metric, conditions, and source location with every reported number. Distinguish percentage points from relative change, average from best run, independent repeats from repeated measurements on the same unit, and values read off a plot (mark as estimated) from reported figures.

### 5.3 Key figures, ablations, and alternative explanations

For decisive figures, verify axes, units, legends, denominators, and error definitions, and explain what question the plot resolves. For ablations, note which factors changed together (such as architecture plus capacity or data) and whether gains could arise from compute, tuning, or setup differences.

Include unfavorable results that affect the central claim, stating the conditions under which they appear and the authors' explanation. Link supplementary experiments to the claims they affect; omit unrelated appendix figures.

### 5.4 Theoretical results (when applicable)

State the object class, assumptions, conclusion type (existence, uniqueness, identifiability, convergence, error bound, complexity, or impossibility), main proof steps, and how the theoretical object matches or differs from the implemented algorithm. Note whether the bound is asymptotic or finite-sample and whether it is informative at the experimental scale. Record separately whether you followed the proof outline or verified steps line by line.

## 6. Conclusions, value, and scope

Return to the opening question and state what the evidence jointly establishes, which trade-offs appear between performance and cost, and which condition changes would require re-evaluating the conclusion. Separate three things:

- The authors' conclusions.
- The interpretation supported by the evidence inspected so far.
- Specific unresolved issues that affect the main claims.

Report completeness, validity, and reproducibility separately; do not collapse them into one quality score.

## 7. Open questions and author outlook

Keep author-stated future work separate from your own questions. For each substantive question, record the triggering location or observation, current understanding, missing information, and which downstream judgment the answer would change.

Check supplements or author code before concluding an item was omitted. For apparent contradictions with other work, compare task definition, data, available information, and evaluation protocol before calling it a direct conflict.

## 8. Connections and reuse ideas

- Transferable mechanism, representation, computation, experimental design, or evaluation protocol.
- Shared objects and concrete differences relative to other papers in the project.
- Target setting, available information, and components that would need redesign.
- New hypotheses and the observation, derivation, or experiment that would distinguish competing explanations.
- Links to relevant topic syntheses and idea notes.

Keep paper findings, your own inferences, and proposed tests clearly separated. Preserve early ideas with their motivating observation even when details are incomplete.

## 9. Code, data, and reuse conditions

Record actual availability by stage: `claimed public` / `located` / `downloadable` / `interface inspected` / `executed`. When inspecting code, list the repository, version or commit, files or functions checked, and known discrepancies between the paper and implementation.

When reuse is planned, record license terms, data access requirements, required fields and storage size, dependencies, and compute requirements. Note that downloadable data still requires checking alignment with your supervision, split, and evaluation protocol. Reading a paper in depth does not require installing or running the authors' code.

## 10. Next steps and revision log

Name concrete follow-up actions (which section, citation, code file, or derivation to check and why). When a revisit changes an interpretation, update the main sections above first and record the change below so downstream notes can be traced.

| Date | New material or location | New finding or correction | Affected claims, topics, or ideas |
| --- | --- | --- | --- |

## Pre-completion check for `Read in depth`

Update the status to `Read in depth` when all five hold within the recorded coverage:

- You can explain the research question, method, primary evidence, and conclusion coherently.
- You can explain the key steps and equations in plain words without just repeating the paper's terms.
- Main claims are mapped to verified evidence, including decisive figures and supplements.
- Author results, own derivations, and completed verification checks are clearly distinguished, with exact locations for open questions.
- A later reader can locate the primary source, understand the main contribution, and pick up the next step.

Leave specialist proofs or secondary settings for later targeted reading when they do not govern the main claims, and note them in the coverage field.
