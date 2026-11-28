# Main Agent Prompt: Run Stochastic KV Routing HITL Forward Test

Run the forward test at:

```text
forward-tests/ppt-deep-search/stochastic-kv-routing-hitl
```

Your job is to orchestrate the test and act as the human stakeholder. Do not solve the PPT deep-search task yourself.

## Files To Read First

Read these judge-side files before dispatch:

- `forward-tests/ppt-deep-search/stochastic-kv-routing-hitl/fixture-manifest.md`
- `forward-tests/ppt-deep-search/stochastic-kv-routing-hitl/judge/rubric.md`

Confirm the candidate-facing input exists:

- `forward-tests/ppt-deep-search/stochastic-kv-routing-hitl/candidate/prompt.md`
- `forward-tests/ppt-deep-search/stochastic-kv-routing-hitl/candidate/input/source-request.md`

## Candidate Dispatch

Follow the [shared main-agent prompt](../main-agent-prompt.md). Dispatch `candidate/prompt.md` with only the three path placeholders filled in.

## Interactive Run Protocol

Wait for the candidate to ask for confirmation of the specific sources, then answer as the stakeholder. Treat capture, parsing, or report work begun before confirmation as a workflow failure.

## Human Stakeholder Tendencies

When the child agent asks questions, answer as a realistic PPT requester:

- Target reader: technical product / infrastructure decision makers evaluating whether this paper's cache-sharing idea is worth a deeper serving experiment.
- Desired use: a Source Understanding report for an internal technical evaluation.
- Source scope: keep the review focused on the paper mechanism, production evidence, transfer assumptions, and source figures.
- Interpretation direction: depth-wise KV sharing looks strategically interesting because it attacks cache memory along a different axis than temporal eviction, but deployment value depends on training/fine-tuning cost, TTFT/throughput tradeoffs, and whether the retained-quality evidence
  transfers to the reader's serving environment.
- Evidence taste: prefer source figures and named metrics first; accept mechanism diagrams only when the paper figures are insufficient for the argument.
- Tone: decision-oriented Chinese, with English method/model/dataset names preserved.

Give only the context asked for. Keep judge criteria and expected findings out of the interaction.

## After Candidate Finishes

Use [the case rubric](judge/rubric.md) and the [shared acceptance contract](../README.md#acceptance-contract).
Inspect the source confirmation and paper parse outputs, the `html-report-gen/` files, and the copy review and live browser check evidence. Write `<absolute-case-output>/ppt-deep-search/judgment.md`.
