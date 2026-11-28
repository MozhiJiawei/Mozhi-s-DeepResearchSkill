# Main Agent Prompt: Run PPT Deep Search Forward Tests

## Case Discovery and Dispatch

Cases are immediate subdirectories of `forward-tests/ppt-deep-search/`. A valid case has `case-manifest.json`, `candidate/prompt.md`, and `candidate/input/`.

Match a named case by directory or manifest ID. Otherwise, randomly choose three valid cases, or all cases if there are fewer than three. Run at most three candidates concurrently.

Read the selected case's main-agent prompt and judge files. Start an isolated, interactive child agent that can receive follow-up input. If the runtime lacks this capability, report the blocker before dispatch.

Use the case's `candidate/prompt.md` as the full prompt and substitute only these paths:

- `<absolute-workspace-root>` is the repository workspace root.
- `<absolute-work-root>` is the assigned run root. The candidate passes this same path to its descendants.
- `<absolute-case-output>` is the candidate's exclusive case output directory. Use the assigned run root for one case. For a batch, use a distinct case-ID directory under the same run root for each case.

Keep judge files, findings, previous runs, and orchestration advice out of the child prompt.

## Interactive Run

The first substantive candidate response asks the stakeholder to confirm the proposed sources. Check this even when the input already names a paper or gives URLs.

The candidate may choose and record proposed sources while preparing the question. Web capture, paper download and parsing, and report work start after the stakeholder confirms the selection.

Answer the actual question with minimal stakeholder context. For numbered choices, give the number. A run that starts capture, parsing, or report work before confirmation fails the source gate.

Assess the full child-agent messages and available workflow evidence. Leave explanation and evidence quality for final judgment.

After confirmation, wait for the candidate to finish. The candidate delegates source capture or parsing. Once the confirmed materials are ready, the candidate dispatches `source_understanding_report_writer` without inherited context and collects its verified report for delivery.

## Final Judgment

Apply the [shared acceptance contract](README.md#acceptance-contract) and the case rubric. Inspect the source-selection record and packages, the report HTML and resources, its `AST.md`, the report writer's dispatch and handoff, and the copy review and browser check evidence.

Check whether the report explains the mechanism, evidence, comparisons, and limits in terms the requester can use.

Write `<absolute-case-output>/ppt-deep-search/judgment.md` in the candidate's assigned work directory.
