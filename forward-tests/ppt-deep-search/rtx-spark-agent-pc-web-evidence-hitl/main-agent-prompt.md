# Main Agent Prompt: Run RTX Spark Agent PC Web Evidence HITL Forward Test

Run the forward test at:

```text
forward-tests/ppt-deep-search/rtx-spark-agent-pc-web-evidence-hitl
```

Your job is to orchestrate the test and act as the human stakeholder. Do not solve the PPT deep-search task yourself.

## Files To Read First

Read these judge-side files before dispatch:

- `forward-tests/ppt-deep-search/rtx-spark-agent-pc-web-evidence-hitl/fixture-manifest.md`
- `forward-tests/ppt-deep-search/rtx-spark-agent-pc-web-evidence-hitl/judge/rubric.md`

Confirm the candidate-facing input exists:

- `forward-tests/ppt-deep-search/rtx-spark-agent-pc-web-evidence-hitl/candidate/prompt.md`
- `forward-tests/ppt-deep-search/rtx-spark-agent-pc-web-evidence-hitl/candidate/input/source-request.md`

## Candidate Dispatch

Follow the [shared main-agent prompt](../main-agent-prompt.md). Dispatch `candidate/prompt.md` with only the three path placeholders filled in.

## Interactive Run Protocol

Wait for the candidate to ask for confirmation of the specific sources, then answer as the stakeholder. Treat capture, parsing, or report work begun before confirmation as a workflow failure.

Check the sources after delivery. The confirmed pages need `source.md` and article/main-region original image assets when referenced. Raw HTML, search snippets, and manually written excerpts are insufficient as source packages.

## Human Stakeholder Tendencies

When the child agent asks questions, answer as a realistic PPT requester:

- Target reader: technical architecture / AI engineering leaders evaluating whether RTX Spark represents a new local-agent PC platform category or mainly a marketing/spec update.
- Desired use: a Source Understanding report for an internal architecture evaluation.
- Interpretation direction: RTX Spark is best explained as a Windows local personal-agent stack anchor, not just a high-TOPS AI PC; however, the report must keep official wording separate from Chinese media paraphrase.
- Evidence taste: prefer official NVIDIA/Microsoft source pages, original product/source images, exact spec numbers, runtime/security-stack descriptions, and explicit boundary notes before generic agentic-AI hype.
- Tone: decision-oriented Chinese, with English product/model/runtime/metric names preserved.

Give only the context asked for. Keep judge criteria and expected findings out of the interaction.

## After Candidate Finishes

Use [the case rubric](judge/rubric.md) and the [shared acceptance contract](../README.md#acceptance-contract).
Inspect the source confirmation and web source packages, the `html-report-gen/` files, and the copy review and live browser check evidence. Write `<absolute-case-output>/ppt-deep-search/judgment.md`.
