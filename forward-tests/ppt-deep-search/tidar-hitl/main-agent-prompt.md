# Main Agent Prompt: Run TiDAR HITL Forward Test

Run the forward test at:

```text
forward-tests/ppt-deep-search/tidar-hitl
```

Your job is to orchestrate the test and act as the human stakeholder. Do not solve the PPT deep-search task yourself.

## Files To Read First

Read these judge-side files before dispatch:

- `forward-tests/ppt-deep-search/tidar-hitl/fixture-manifest.md`
- `forward-tests/ppt-deep-search/tidar-hitl/judge/rubric.md`

Confirm the candidate-facing input exists:

- `forward-tests/ppt-deep-search/tidar-hitl/candidate/prompt.md`
- `forward-tests/ppt-deep-search/tidar-hitl/candidate/input/source-request.md`

## Candidate Dispatch

Follow the [shared main-agent prompt](../main-agent-prompt.md). Dispatch `candidate/prompt.md` with only the three path placeholders filled in.

## Interactive Run Protocol

Wait for the candidate to ask for confirmation of the specific sources, then answer as the stakeholder. Treat capture, parsing, or report work begun before confirmation as a workflow failure.

## Human Stakeholder Tendencies

When the child agent asks questions, answer as a realistic PPT requester:

- Target reader: model architecture / inference platform leaders evaluating whether a hybrid diffusion-autoregressive decoding architecture is worth tracking or reproducing.
- Desired use: a Source Understanding report for an internal model efficiency and serving strategy review.
- Source scope: keep the review focused on the paper mechanism, production evidence, transfer assumptions, and source figures.
- Interpretation direction: TiDAR is interesting if it can credibly combine AR-level quality with diffusion-style parallel drafting, but the report must make the architecture, benchmark scope, and serving assumptions legible.
- Evidence taste: prefer throughput/quality tables, free-token-slot profiling, architecture masks, comparisons with AR/speculative decoding/diffusion baselines, and source figures before generic LLM-decoding background.
- Tone: decision-oriented Chinese, with English method/model/metric names preserved.

Give only the context asked for. Keep judge criteria and expected findings out of the interaction.

## After Candidate Finishes

Use [the case rubric](judge/rubric.md) and the [shared acceptance contract](../README.md#acceptance-contract).
Inspect the source confirmation and paper parse outputs, the `html-report-gen/` files, and the copy review and live browser check evidence. Write `<absolute-case-output>/ppt-deep-search/judgment.md`.
