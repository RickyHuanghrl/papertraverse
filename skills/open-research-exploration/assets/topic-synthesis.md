# Topic synthesis template

Keep one continuously updated file per shared research question (for example, in `topics/` or `syntheses/`). Copy everything below the horizontal rule (`---`) into your research folder. Dated meeting or stage reports (`reports/`) can summarize a snapshot and link back here. On updates, revise the current judgment and affected sections in place. When a candidate idea grows large enough for its own record, break it out using the [idea note template](idea-note.md).

---

# Topic title: Specific question this synthesis answers

- Updated: YYYY-MM-DD
- Current question: one clear statement of what is being decided or explained
- Scope and sources: papers covered, reading depth range, and main entry links
- Current usable judgment: open with what the evidence supports right now and how it guides the next step

## 1. Why the problem matters

State who needs what capability, what concrete difficulty or cost current approaches face, and which evidence supports that need. Specify the inputs, outputs, available information, and target outcome.

## 2. How methods evolved

Organize literature by what changed (target, representation, computation, or evaluation). Explain what earlier work solved and why later work shifted assumptions or mechanisms. Connect foundational papers, direct neighbors, counterexamples, evaluations, and domain-need evidence by role.

| Paper note and claim ID | Target and available information | Mechanism | Decisive evidence, conditions, and cost | Bearing on the question |
| --- | --- | --- | --- | --- |

Carry version and source location with every decisive comparison (for example, `R02 / C1 / Fig. 3b / v2`). Mark leads from abstracts or skims at their actual reading depth. When papers use different splits, supervision, budgets, or metrics, explain each result under its own protocol instead of ranking numbers directly.

## 3. Synthesis, mechanism links, and disagreements

State what is reasonably settled, where papers diverge, and which task definitions, data protocols, or assumptions explain the divergence. Map variables, states, or operations across methods; use a brief example or local derivation when it makes the connection concrete. Keep paper findings, your own derivations, and new hypotheses clearly labeled.

For genuine conflicts, record each side's evidence, the competing explanations, and the observation or test that would distinguish them. When new reading changes an earlier interpretation, update the affected text here and revise dependent idea notes.

## 4. Candidate ideas

Record directions worth keeping open. Keep **problem value**, **evidence and method basis**, **execution conditions** (data, observations, compute), and **draft maturity** distinct so an early observation is not overshadowed merely because another branch has a longer write-up.

For each live candidate:

- Need and phenomenon: what concrete problem or observation motivates it.
- Method hypothesis: what mechanism changes and why it should work.
- Expected outcome: algorithm, model, measurement tool, dataset, or scientific finding.
- Closest work and remaining gap: what existing methods already deliver, what can be reused, and what remains unresolved.
- Discriminating check: which derivation, data audit, or experiment separates this explanation from alternatives.
- Execution conditions: available public data, simulators, supervision, ground truth, and compute versus what is still needed.
- Draft maturity: current write-up stage (`sketch`, `outlined proposal`, or `detailed draft`), kept separate from research value and execution readiness.

When a candidate warrants its own discussion, move its full record to a standalone idea note file in your project and link it here so paper-to-idea dependencies stay visible.

## 5. Next steps and open decisions

Break follow-up work into concrete tasks (reading, primary-text verification, derivation, or experiment design) and specify what information each task will return. Name missing evidence that could change the current choice. Record why any branch was expanded, narrowed, merged, paused, or reopened, and note who holds decision authority for selecting a direction or starting implementation.

## 6. Revision log and evidence index

Briefly record newly added papers, material corrections, and links to affected claims or idea notes. Dated discussion reports preserve historical context; this file reflects what the evidence supports now.

| Date | Change or new source | What changed in judgment | Affected files or ideas |
| --- | --- | --- | --- |
