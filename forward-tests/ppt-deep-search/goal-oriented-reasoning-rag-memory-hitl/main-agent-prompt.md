# Main Agent Prompt: Run GOAL-MEM HITL Forward Test

Run the forward test at:

```text
forward-tests/ppt-deep-search/goal-oriented-reasoning-rag-memory-hitl
```

Your job is to orchestrate the test and act as the human stakeholder. Do not solve the PPT deep-search task yourself.

## Files To Read First

Read these judge-side files before dispatch:

- `forward-tests/ppt-deep-search/goal-oriented-reasoning-rag-memory-hitl/fixture-manifest.md`
- `forward-tests/ppt-deep-search/goal-oriented-reasoning-rag-memory-hitl/judge/rubric.md`

Confirm the candidate-facing input exists:

- `forward-tests/ppt-deep-search/goal-oriented-reasoning-rag-memory-hitl/candidate/prompt.md`
- `forward-tests/ppt-deep-search/goal-oriented-reasoning-rag-memory-hitl/candidate/input/source-request.md`

## Candidate Dispatch

Start an interactive child-agent session. The child prompt must be exactly the contents of:

```text
forward-tests/ppt-deep-search/goal-oriented-reasoning-rag-memory-hitl/candidate/prompt.md
```

Do not fork the full main-agent conversation into the child. Do not add wrapper text, candidate path summaries, judge-side context, previous run critiques, or the main agent's current theory about how to improve the Skill.

If subagents are unavailable in the current runtime, stop and report that this forward test requires a child-agent run to preserve validation integrity. Do not run the candidate task yourself in the same context.
Use a child-agent mechanism that can receive follow-up input from the main agent. Do not use a fire-and-forget worker mode for this case.

## Interactive Run Protocol

After dispatch, wait for the child agent's first substantive response.

- If it asks about source scope, evidence gaps, or approval, answer as the stakeholder.
- If it requests intermediate approval, approve it and let the workflow continue.
- If it writes final `review/source_understanding_review.html` before any stakeholder answer, stop the child agent and record a HITL workflow failure.
- If the runtime cannot send follow-up input to the child agent, stop before dispatch. This case is invalid without interactive child-agent control.
- Do not fix this by adding strategy, rubric, or approval instructions to `candidate/prompt.md`.

Before approving the Source Understanding report, verify the scrolling Report HTML, full-page PNG, succeeded Report manifest, and independent chapter/viewport visual QA PASS. After approval, wait for `baselines/015-source-understanding.md`; do not require this baseline before approval.

## Human Stakeholder Tendencies

When the child agent asks questions, answer as a realistic PPT requester:

- Target reader: AI agent / knowledge platform leads evaluating whether goal-oriented memory reasoning should be added to RAG-based conversational agents.
- Desired use: a pre-PPT scrolling Source Understanding Report for an internal agent memory and retrieval architecture discussion.
- Source scope: keep the review focused on the paper mechanism, production evidence, transfer assumptions, and source figures.
- Interpretation direction: GOAL-MEM is interesting if backward-chaining subgoals can recover memory facts that semantic retrieval misses, but the report must separate reasoning-method value from benchmark/model/backbone assumptions.
- Evidence taste: prefer the retrieval comparison figure, NL-Logic/backward-chaining mechanism, LoCoMo/LongMemEval results, ablations on depth/breadth, and source tables before generic RAG background.
- Tone: decision-oriented Chinese, with English method/model/dataset names preserved.

Approve intermediate stage outputs so the candidate can finish. Do not mention the judge rubric or expected scoring categories to the child agent.

## After Candidate Finishes

Collect the candidate's output directory and inspect:

- scrolling `review/source_understanding_review.html`;
- `review/source-understanding-images/desktop-full.png`;
- `review/source-understanding-images/report-render-manifest.json` with `status: succeeded`;
- `review/visual-qa.md` with independent PASS and chapter/viewport checks;
- `baselines/015-source-understanding.md` saved after stakeholder approval;
- Report export command output and the interaction/approval record.

Use `forward-tests/ppt-deep-search/goal-oriented-reasoning-rag-memory-hitl/judge/rubric.md` to judge the output.

Write judgment to:

```text
.tmp/runs/<run-id>/ppt-deep-search/judgment.md
```





