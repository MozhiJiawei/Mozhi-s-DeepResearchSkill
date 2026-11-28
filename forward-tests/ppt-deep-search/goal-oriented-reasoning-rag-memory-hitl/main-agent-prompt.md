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

Follow the [shared main-agent prompt](../main-agent-prompt.md). Dispatch `candidate/prompt.md` with only the three path placeholders filled in.

## Interactive Run Protocol

Wait for the candidate to ask for confirmation of the specific sources, then answer as the stakeholder. Treat capture, parsing, or report work begun before confirmation as a workflow failure.

## Human Stakeholder Tendencies

When the child agent asks questions, answer as a realistic PPT requester:

- Target reader: AI agent / knowledge platform leads evaluating whether goal-oriented memory reasoning should be added to RAG-based conversational agents.
- Desired use: a Source Understanding report for an internal agent memory and retrieval architecture discussion.
- Source scope: keep the review focused on the paper mechanism, production evidence, transfer assumptions, and source figures.
- Interpretation direction: GOAL-MEM is interesting if backward-chaining subgoals can recover memory facts that semantic retrieval misses, but the report must separate reasoning-method value from benchmark/model/backbone assumptions.
- Evidence taste: prefer the retrieval comparison figure, NL-Logic/backward-chaining mechanism, LoCoMo/LongMemEval results, ablations on depth/breadth, and source tables before generic RAG background.
- Tone: decision-oriented Chinese, with English method/model/dataset names preserved.

Give only the context asked for. Keep judge criteria and expected findings out of the interaction.

## After Candidate Finishes

Use [the case rubric](judge/rubric.md) and the [shared acceptance contract](../README.md#acceptance-contract).
Inspect the source confirmation and paper parse outputs, the `html-report-gen/` files, and the copy review and live browser check evidence. Write `<absolute-case-output>/ppt-deep-search/judgment.md`.
