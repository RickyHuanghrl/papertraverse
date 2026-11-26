# PaperTraverse

English | [简体中文](README.zh-CN.md)

Markdown workflow and standalone agent skills for multi-round literature research where reading can split branches, overturn assumptions, or reframe the question.

## Repository contents

| Path | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Entry point for file-capable agents; points tasks to the right skill and sets evidence and revision rules |
| [WORKFLOW.md](WORKFLOW.md) | Canonical workflow covering workspace layout, search relations, reading states, evidence, branching, and handover |
| [skills/research-paper-reading/](skills/research-paper-reading/SKILL.md) | Single-paper reading and revisit skill, with [short note](skills/research-paper-reading/assets/quick-note.md), [paper note](skills/research-paper-reading/assets/paper-note.md), and [questions by contribution](skills/research-paper-reading/references/reading-by-contribution.md) |
| [skills/open-research-exploration/](skills/open-research-exploration/SKILL.md) | Exploration, synthesis, and ideation skill, with [topic synthesis](skills/open-research-exploration/assets/topic-synthesis.md) and [idea note](skills/open-research-exploration/assets/idea-note.md) |

Instructions, templates, and reading guides are maintained in English. Ask for notes, syntheses, and reports in any language you prefer.

## How a research cycle works

1. **Start or resume from the open question.** Begin from a new phenomenon, a seed paper, or a disputed claim in an ongoing project, keeping existing folder names and paper IDs.
2. **Explore in both directions and screen.** Search outward from practical needs or another field's terminology, and inward from existing assumptions and citations. Record screening decisions in a paper register before reading the main text.
3. **Read to the depth the decision needs.** Keep screening rows (`Screened`) in the paper register; once you read the text or inspect a figure or appendix, create one note for that paper and reuse it across later revisits. Label actual coverage (`Screened`, `Skimmed`, `Partly read`, or `Read in depth`); these states are not a fixed sequence: a background paper can stay `Skimmed`, and a targeted check on an appendix can go straight to `Partly read`. Record the version actually read, per-experiment protocols, and stable claim IDs (`R02 / C1 / Fig. 3b / v2`).
4. **Synthesize and compare directions.** Align claims around a shared question in a continuously updated topic synthesis, and break out standalone idea notes when warranted. Assess research value, evidence basis, execution conditions, and draft maturity separately so a longer write-up does not outweigh a stronger question.
5. **Revisit, backtrack, and hand over.** When new evidence (such as an appendix or closer neighbor) changes a claim, update the paper note in place under the same claim ID, trace references into affected topic syntheses and idea notes, revise only passages depending on the changed condition, and leave one concrete next step.

## How to use it

- **With a file-capable agent:** open this repository alongside your own research folder and ask the agent to read [AGENTS.md](AGENTS.md).
- **As installed skills:** copy `skills/research-paper-reading/` and `skills/open-research-exploration/` into your agent's skill discovery directory. Each folder is self-contained with its own templates and references.
- **Manually:** copy the template body below the `---` divider from any file in `skills/*/assets/` into your research folder (skip the header above the line) and follow [WORKFLOW.md](WORKFLOW.md).

### Example requests

Explore a question:

> Read AGENTS.md. Explore [question or phenomenon] starting from [seed papers, notes, or field]. Save outputs in [my research folder] and write in [language]. Use open-research-exploration to search both existing leads and terminology from another field, log coverage, and return live branches with primary evidence.

Read or revisit a paper:

> Use research-paper-reading on [paper, DOI, or local PDF] to inform [specific decision]. Update [existing note or notes folder] in [language]. Trace one case through the method, record version, location, and per-experiment conditions for [claim], and separate author findings from inferences.

Revisit a premise or appendix:

> Check "[current claim]" in [file path] where I am unsure about [condition or appendix result]. Verify the primary source and nearby work if search is available, explain what holds and what changes, and revise only the affected passages in the paper note, topic synthesis, and idea notes.

Compare directions:

> Read [INDEX.md / current question], [topic synthesis], and linked notes. Act as a planning partner: form your own explanation before comparing [candidate ideas]. Assess research value, evidence basis, execution conditions, and draft maturity separately for each live option, identify a check that would shift the choice, and return the reasoning for my decision.

## Practical notes

- **Keep research files outside this repository.** Start with a single Markdown file for a single paper or small question; add `INDEX.md`, `papers.md`, `notes/`, `searches.md`, `topics/`, `ideas/`, and `reports/` only as needed (see [WORKFLOW.md](WORKFLOW.md#workspace-layout-optional-default)).
- **Check what your host provides.** Local file access handles supplied notes and text. Live web search, bibliographic lookup, PDF extraction, and visual figure or equation checks depend on your agent host or existing tools such as Zotero or ScholarAIO. Keep version and page or figure locations alongside any library link so another PDF copy still locates the passage.
- **Split roles only when useful.** One person or chat can run the full loop, or you can separate evidence gathering from independent critique while keeping direction and resource decisions with the researcher. If multiple chats share one folder, assign each chat distinct files to write.

## License

[MIT](LICENSE) © 2026 Ziyu Huang
