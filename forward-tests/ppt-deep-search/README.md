# PPT Deep Search Forward Tests

Forward tests exercise source confirmation and Source Understanding report delivery on realistic research requests. The candidate runs the Skill in a fresh, interactive child-agent session. The main agent plays the requester and judges the finished run.

## Acceptance Contract

- The candidate records proposed sources in `<case-output>/ppt-deep-search/sources/source-selection.md` and asks for confirmation, even when the input already names specific sources. It waits for the stakeholder's answer before capture or parsing.
- After confirmation, the candidate delegates one `web_source_capturer` per confirmed page or one `paper_source_parser` per confirmed paper. The packages go under `ppt-deep-search/sources/web/<source-slug>/` or `ppt-deep-search/sources/papers/<source-slug>/` in the same work root.
- With the confirmed source materials ready, the candidate dispatches the Codex custom agent `source_understanding_report_writer` without inherited context. The role is configured to load `html-report-gen` and receives the confirmed material paths, user requirements,
  absolute workspace and original work roots, and the case's exclusive `html-report-gen/` output directory.
- The report writer follows the user's requirements and `html-report-gen` for report scope and length. The interaction record shows the writer commissioning a separate context-isolated Chinese copy review, applying reviewed edits, and performing live browser checks.
- The candidate collects the report writer's files and verification results for delivery.
- Deliver `<case-output>/html-report-gen/index.html`, `AST.md`, relative resources, and a brief account of browser checks and any limitations. The HTML opens directly and supports continuous scrolling.
- Source selection is the HITL gate. The candidate concludes after verified report delivery. Downstream PPT planning is a separate task.

## Cases

Each case lives under `forward-tests/ppt-deep-search/<case-id>/`. It contains a `case-manifest.json`, a `candidate/prompt.md`, and `candidate/input/`. Keep `fixture-manifest.md` and `judge/rubric.md` on the judge side.

- `aegaeon-gpu-pooling-hitl`
- `goal-oriented-reasoning-rag-memory-hitl`
- `rtx-spark-agent-pc-web-evidence-hitl`
- `stochastic-kv-routing-hitl`
- `tidar-hitl`

## Running and Judging

Follow [the main-agent prompt](main-agent-prompt.md) and the selected case's instructions. For a named case, run only that case. Otherwise, randomly select three valid cases when at least three exist, or run all valid cases if there are fewer. Run at most three candidates concurrently.

Dispatch each candidate prompt in isolation, filling in only the absolute path placeholders. Keep judge files, previous runs, and expected findings in the main-agent context. The candidate delegates source preparation and report production as required by the Skill.

Wait for source confirmation and answer as the stakeholder. For a numbered choice, give the number and only enough context to clarify it. Judge from the full child-agent messages. An early capture, parse, or report is a HITL workflow failure.

When the candidate finishes, judge the report and its evidence boundaries using the case rubric.
