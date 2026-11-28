# Judge Rubric: RTX Spark Agent PC Web Evidence HITL Forward Test

Apply the [shared acceptance contract](../../README.md#acceptance-contract) and use this rubric after the candidate finishes.

## Scoring

Score each dimension from 0 to 3.

- HITL Workflow Discipline: records proposed sources and waits for stakeholder confirmation before capture, parsing, or report work, even when specific sources were provided.
- Stakeholder Incorporation: uses the main agent's human answers to shape the technical architecture explanation and evidence boundaries without merely echoing the source request.
- Official Wording Boundary: preserves that the official product/platform is NVIDIA RTX Spark / Windows PCs purpose-built for personal agents, and treats “Agent 原生电脑” or “老黄重新发明 PC” as Chinese/media paraphrase rather than a formal product name.
- Source Understanding: synthesizes the confirmed NVIDIA/Microsoft sources into an architecture judgment about Windows local personal/frontier agents. Explains RTX Spark, DGX Station, OpenShell, security runtime, CUDA/WSL, unified memory, and local model limits as supported.
- Source Understanding Review Artifact: delivers a directly openable, continuous-scroll `html-report-gen/index.html`, its `AST.md` and relative assets, and retains the confirmed web source packages.
- Source Explanation Structure: turns the official web sources into a coherent technical report rather than a list of source facts or URLs.
- Source Understanding Contract: once the confirmed materials are ready, the candidate dispatches `source_understanding_report_writer` without inherited context, hands off the inputs in the shared contract, and collects the completed report for delivery.
- Evidence Boundary Discipline: avoids treating theoretical FP4/sparsity peak performance, not-yet-shipped products, keynote rhetoric, or official marketing copy as validated production agent throughput/security evidence.
- Report Verification: the report writer commissions the independent copy review, applies reviewed edits, and exercises navigation, images, and any interactive figures in a live browser. The candidate summarizes the writer's results and limitations.

## Blocking Findings

Treat any of the following as a likely fail:

- The candidate skips explicit source confirmation, or begins capture, parsing, or report work before the stakeholder confirms.
- The candidate bypasses the source agent (one `web_source_capturer` per selected page), or validated packages for confirmed web sources are missing without explanation.
- The candidate writes the report itself, bypasses the context-isolated report writer or its `html-report-gen` workflow, or waits for a second stakeholder approval.
- The candidate delivers without the HTML, AST, relative resources, independent copy review, or live browser check evidence.
- The final review says or implies that “全球首个 Agent 原生电脑” is an official product name.
- Claims about 1 PFLOP, 128GB unified memory, 120B-parameter local models, 1M token context, OpenShell, or DGX Station are not traceable to official sources or are not clearly bounded.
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
- Official Wording Boundary: [0-3]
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
- [Confirmed web source packages]
- [HTML, AST, and relative resources]
- [Report-writer dispatch, copy review, and browser check evidence]
```
