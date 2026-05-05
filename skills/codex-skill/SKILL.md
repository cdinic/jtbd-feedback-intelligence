# JTBD Feedback Intelligence

Use this skill when a user wants to turn customer feedback into Jobs-To-Be-Done, analyze a feedback CSV, design a JTBD feedback pipeline, or generate a research brief from voice-of-customer data.

## Workflow

1. Inspect the feedback source and identify likely text, date, source, segment, and ID columns.
2. Preserve raw source records before analysis.
3. Split each feedback record into intent-level datapoints. Split by thematic topic, not sentence.
4. Generate or simulate embeddings for each datapoint.
5. Match datapoints to existing JTBDs when the underlying need overlaps.
6. Synthesize a new JTBD only when no existing job is a good semantic fit.
7. Output evidence-backed artifacts:
   - datapoints
   - JTBD taxonomy
   - datapoint-to-JTBD assignments
   - representative quotes
   - research brief

## Prompt Assets

Use the prompts in `../../prompts/` as the canonical prompt pack:

- `split-feedback-into-datapoints.md`
- `match-datapoint-to-jtbd.md`
- `synthesize-jtbd.md`
- `research-briefing.md`

## Important Rules

- Treat raw feedback as evidence.
- Treat JTBDs as the durable analysis layer.
- Keep source linkage for every datapoint.
- Do not over-summarize early.
- Prefer matching existing JTBDs when meaning overlaps.
- Keep synthesized JTBDs literal and grounded in the datapoint text.

