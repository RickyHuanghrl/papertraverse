---
name: open-research-exploration
description: Explore an open research question, compare mechanisms across papers or fields, develop and revise candidate ideas, and prepare decision discussions. Use when new evidence can redirect the question, branches are being compared, or a premise needs checking against primary sources and recent neighbors.
---

# Explore a research question and develop ideas

For an ongoing project, start from the researcher's entry file (`INDEX.md` or equivalent), existing notes, and the exact unresolved sentence in the current synthesis, idea, or draft. Keep existing paper IDs, claim IDs, and folder conventions. For a new topic, start from the motivating need or phenomenon, available materials, and the decision the researcher wants to make. Write outputs in the researcher's requested language (or match the conversation and existing project notes if unspecified).

The research agent selects queries, follows citations, checks primary evidence, and develops explanations. Decisions to commit to a direction, allocate resources, or start implementation stay with the researcher or designated decision-maker.

## Search in both directions and log coverage

Pursue two complementary paths so early framing does not lock in the search:

- **Inward**: trace an existing observation or proposal back to its foundational methods, assumptions, follow-up studies, and competing explanations.
- **Outward**: look from a practical task, dataset, recurring observation, or adjacent discipline independently of the most developed draft, searching by what the method must do across communities' vocabularies.

State the search relation explicitly before querying:

- **Direct substitute**: encode the decision to make, information available at that moment, and main cost constraint.
- **Transferable mechanism**: keep the core operation or constraint and replace domain-specific terms.
- **Citation tracing**: follow references backward and forward, reading the citing paragraph to check whether it adopts the mechanism, supplies a counterexample, or cites the paper only as background.

When a paper names a future direction, search later citations and adjacent terms before treating it as an open gap. Record useful queries, sources, paper IDs, and what changed coverage. When a judgment depends on a specific figure, appendix, or protocol, retrieve the primary passage and carry its version and conditions (`Paper ID / Claim ID / Location / Version`); if a dedicated paper-reading skill is available, use it to update the paper's main note.

## Develop ideas and handle close neighbors

Explain each mechanism on its own terms before proposing a transfer. For cross-field analogies, map source and target states, inputs, outputs, timing, feedback, supervision, and constraints explicitly, naming what is missing in the target setting and what requires redesign. Use a small worked example or derivation when it makes the transfer concrete.

- **New ideation**: develop an independent explanation first, then test or sharpen it against the closest prior work.
- **Revisiting an existing draft**: identify both what the researcher has reason to keep and which premise is under review, then go straight to the comparison that could change the question, method, evaluation, or contribution.

When a close neighbor appears, decide which of four responses fits:

1. **Adopt**: record the exact conditions under which the existing solution meets the need.
2. **Narrow or redefine**: specify the unmet requirement (unavailable input, different evaluation unit, or stricter budget) and check whether it still matters.
3. **Discriminate**: when two mechanisms fit the same observations, name a passage, data audit, or test where their predictions diverge.
4. **Archive**: record the neighbor as the existing solution in the topic synthesis and return to the original motivating phenomenon if needed.

## Compare candidate directions

Keep four assessments separate for every live branch; do not collapse them into one score:

- **Research value**: why solving the problem matters if the mechanism holds.
- **Evidence and method basis**: what primary sources or derivations already support versus what remains hypothesized, and what it adds beyond the closest work.
- **Execution conditions**: what data, observations, ground truth, or compute exist now versus still need to be built.
- **Draft maturity**: how polished or lengthy the current write-up is.

An early observation with strong value can warrant investigation even when another branch already has a longer draft. Ongoing syntheses may keep branches at different stages of maturity without forcing premature ranking.

## Synthesize, backtrack, and prepare discussions

Use [assets/topic-synthesis.md](assets/topic-synthesis.md) when multiple papers address a shared question, and [assets/idea-note.md](assets/idea-note.md) when an idea warrants its own multi-round file. Link every decisive comparison to paper notes and claim IDs, keep verified evidence separate from skim or abstract leads, and explain results under incompatible protocols side by side; do not rank their numbers directly.

When new reading or a revisited appendix alters an earlier claim:

1. Trace which ongoing syntheses and idea notes cite that `Paper ID / Claim ID`.
2. Revise only passages that depend on the changed condition; another idea may cite the same paper for an unrelated reason and remain intact.
3. Keep dated reports unchanged as historical snapshots, adding a correction link if readers still rely on them. If a revision changes the core goal of an idea, lay out what keeping versus changing the goal yields for the researcher to decide.

At a decision checkpoint or handover, focus on the two or three live choices that matter most right now. For each option, explain plainly who needs it, the current bottleneck, what the closest work already achieves, the deciding trade-off, and what concrete check would shift the choice. Keep deferred branches indexed with explicit reopen conditions, and end with one concrete next step.

## Handle host tool limits

Use whatever local file, PDF, or web-search tools the host environment provides. When external search or full text is unavailable, work from existing notes and supplied materials, name the exact unverified claim or missing neighbor check, and record the concrete queries to run once search access is available.
