# Mem — Research Knowledge Base

This repository preserves the evolving research notes, conceptual frameworks, and visual diagrams for **Mem** (and the **MemSlack** interaction breakdown).

> **Working Principle:** *Minimize Context Debt while Preserving Productive Context Diversity.*

## Repository Structure

| Path | Description |
| :--- | :--- |
| [`docs/mem-research-handoff.html`](docs/mem-research-handoff.html) | **Single-file self-contained HTML handoff document** positioning **Mem** as an infrastructure for team collaboration (human, agent, or hybrid) and combining all confirmed Motivation, Theory, Running Examples, Stage Thinking, and Flow/Demand Breakdown (intentionally excluding unconfirmed Core Idea / Feature drafts). |
| [`docs/01-research-background.md`](docs/01-research-background.md) | Working background & thought record for **Mem** (Sections 1–10): Division of Labor, Task/Personal Context, Context Gap / Diversity / Debt, Relation & Version modeling, preliminary engineering pipeline, evaluation ideas, and open questions. |
| [`docs/02-memslack-interaction-framework.md`](docs/02-memslack-interaction-framework.md) | Structured breakdown of the **MemSlack** message interaction chain (`Sender → Message Flow → Receiver`), four AI roles (`data infra`, `agent as a tool`, `agent harnessing`, `Agent as a team member`), and the `Fact` vs. `Non-Fact` demand taxonomy. |
| [`docs/figures/memslack-framework.svg`](docs/figures/memslack-framework.svg) | Publication-ready vector framework diagram covering both the MemSlack interaction loop and the Fact / Non-Fact demand matrix. |
| [`docs/assets/sketch-memslack-2026-12-07.jpg`](docs/assets/sketch-memslack-2026-12-07.jpg) | Original handwritten notebook sketch from the 2026-12-07 ideation session. |
| [`Temp/`](Temp/) | Staging area for temporary, exploratory, and unconfirmed ideas. Nothing here is promoted into `docs/` until explicitly confirmed. |

## How to Use & Extend

- **Preserve openness:** Concepts marked as open (Core Idea, theoretical boundary of Context Debt, concrete interaction mechanisms, system scope) should not be prematurely locked in until confirmed through discussion.
- **Append chronologically:** New design explorations, case analyses, or literature notes can be added as numbered files under `docs/` (e.g., `docs/03-...md`) and indexed here.
- **Paper & figure reuse:** `docs/figures/memslack-framework.svg` is pure vector SVG and can be imported directly into Figma, Illustrator, Keynote, or Overleaf/LaTeX workflows.
