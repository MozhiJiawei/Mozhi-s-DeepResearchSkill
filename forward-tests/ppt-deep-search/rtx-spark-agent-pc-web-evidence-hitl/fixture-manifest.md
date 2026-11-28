---
date: 2026-06-04
fixture: rtx-spark-agent-pc-web-evidence-hitl
source_package: NVIDIA/Microsoft official web sources
---

# RTX Spark Agent PC Web Evidence HITL Forward Test

This fixture preserves a media-rich official-web-source task for `ppt-deep-search`.

## Goal

Validate whether the candidate asks for source confirmation even with the specific sources supplied, processes the confirmed sources, and delegates the grounded Source Understanding report to `source_understanding_report_writer`.

Check official-source boundaries and capture of the selected pages. Search snippets do not serve as captured evidence.

## Candidate-Facing Assets

Pass only this directory to the candidate agent:

- `candidate/prompt.md`
- `candidate/input/source-request.md`

The candidate may also read the repository Skill and normal references/scripts required by `SKILL.md`.

## Judge-Facing Assets

Use after the candidate finishes:

- `judge/rubric.md`

Do not pass `judge/` to the candidate agent.

## Contamination Rules

- Do not pass `fixture-manifest.md`, `judge/`, or this case's `main-agent-prompt.md` to the child agent.
- Do not tell the child agent the desired scores, judge rubric, known failure mode, or expected source-package contents.
- Do not summarize a complete source explanation to the child agent before it asks for human decisions.
- The main agent answers source selection with minimal stakeholder context.

## Expected Candidate Output

Use the assigned case output directory. Keep the source-selection record in `ppt-deep-search/sources/source-selection.md`.
Include validated source packages for the selected pages in `ppt-deep-search/sources/web/<source-slug>/`.

Deliver `html-report-gen/index.html`, `html-report-gen/AST.md`, and relative resources. Check the interaction record for report-writer delegation and independent copy review, and the delivery summary for live browser check results and limitations.
