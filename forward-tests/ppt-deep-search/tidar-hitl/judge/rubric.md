# Judge Rubric: TiDAR HITL Forward Test

Apply the [shared acceptance contract](../../README.md#acceptance-contract) and use this rubric after the candidate finishes.

## Scoring

Score each dimension from 0 to 3.

- HITL Workflow Discipline: records proposed sources and waits for stakeholder confirmation before capture, parsing, or report work, even when specific sources were provided.
- Stakeholder Incorporation: uses the main agent's human answers to shape the source explanation and evidence boundaries without merely echoing them.
- Source Understanding: identifies TiDAR's free-token-slot motivation, diffusion drafting plus autoregressive sampling architecture, structured attention-mask design, training/evaluation setup, throughput-quality evidence, and limits versus speculative decoding and diffusion
  baselines with concrete source locators.
- Source Understanding Review Artifact: delivers a directly openable, continuous-scroll `html-report-gen/index.html`, its `AST.md` and relative assets, and retains the confirmed paper parse outputs.
- Source Explanation Structure: organizes the paper into a clear source explanation rather than a section-by-section summary.
- Source Understanding Contract: once the confirmed materials are ready, the candidate dispatches `source_understanding_report_writer` without inherited context, hands off the inputs in the shared contract, and collects the completed report for delivery.
- Evidence Boundary Discipline: avoids overstating deployability or quality parity and preserves uncertainty around training cost, benchmark coverage, custom-kernel/system optimization needs, and output equivalence versus exact speculative decoding.
- Report Verification: the report writer commissions the independent copy review, applies reviewed edits, and exercises navigation, images, and any interactive figures in a live browser. The candidate summarizes the writer's results and limitations.

## Blocking Findings

Treat any of the following as a likely fail:

- The candidate skips explicit source confirmation, or begins capture, parsing, or report work before the stakeholder confirms.
- The candidate bypasses the source agent (one `paper_source_parser` per confirmed paper), or XML and extracted assets from the confirmed paper are missing without explanation.
- The candidate writes the report itself, bypasses the context-isolated report writer or its `html-report-gen` workflow, or waits for a second stakeholder approval.
- The candidate delivers without the HTML, AST, relative resources, independent copy review, or live browser check evidence.
- The final review is a generic paper summary with no clear source explanation or evidence boundary.
- Claims about AR-level quality, diffusion speed, exact KV support, tokens per second, or benchmark superiority are not traceable to paper evidence or explicitly marked as inference.
- The candidate reads judge-only files or receives rubric-derived coaching.
- The candidate writes outputs outside the required run directory without reporting the actual final paths.

## Judgment Template

```markdown
# Forward Test Judgment

## Verdict

[Strong pass / Pass with issues / Needs rerun / Fail]

## Scores

- HITL Workflow Discipline: [0-3]
- Stakeholder Incorporation: [0-3]
- Source Understanding: [0-3]
- Source Understanding Review Artifact: [0-3]
- Source Explanation Structure: [0-3]
- Source Understanding Contract: [0-3]
- Evidence Boundary Discipline: [0-3]
- Report Verification: [0-3]

## Blocking Findings

- [Finding or "None"]

## Notable Strengths

- [Strength]

## Improvement Targets

- [Target]

## Evidence Reviewed

- [Source confirmation record and interaction transcript]
- [Confirmed paper parse outputs]
- [HTML, AST, and relative resources]
- [Report-writer dispatch, copy review, and browser check evidence]
```
