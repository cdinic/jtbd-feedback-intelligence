# JTBD Feedback Intelligence

Prompts, specs, and agent workflows for turning raw customer feedback into Jobs-To-Be-Done.

This repo gives away the core ideas behind a feedback intelligence pipeline:

1. split raw feedback into discrete intent-level datapoints
2. embed each datapoint for semantic retrieval
3. match datapoints to an account-specific JTBD taxonomy
4. synthesize a new JTBD when no close match exists
5. generate evidence-first research briefings from the resulting feedback map

The useful principle is simple: treat raw feedback as evidence, and treat synthesized JTBDs as the durable analysis layer.

## What's Inside

```text
prompts/
  split-feedback-into-datapoints.md
  match-datapoint-to-jtbd.md
  synthesize-jtbd.md
  research-briefing.md

specs/
  ai-agent-rebuild-spec.md
  system-architecture.md

examples/
  sample-feedback.csv
  sample-datapoints.json
  sample-jtbds.json
  sample-research-brief.md

skills/
  codex-skill/
  claude-skill/

articles/
  how-the-pipeline-works.md
  prompt-design-notes.md
```

## The Pipeline

```text
CSV / structured feedback
  -> quality screen
  -> split into datapoints
  -> calculate embeddings
  -> retrieve similar JTBDs
  -> LLM semantic scoring
  -> assign to existing JTBD or synthesize a new one
  -> research briefings, heatmaps, and feedback browsers
```

## Prompt Pack

The prompt pack is the fastest way to reuse the system:

- [Split feedback into datapoints](prompts/split-feedback-into-datapoints.md)
- [Match a datapoint to existing JTBDs](prompts/match-datapoint-to-jtbd.md)
- [Synthesize a new JTBD](prompts/synthesize-jtbd.md)
- [Generate a research briefing](prompts/research-briefing.md)

These prompts are written as plain Markdown so they are easy to inspect, version, fork, and tune.

## Agent Rebuild Spec

The full product spec lives here:

- [AI Agent Rebuild Spec](specs/ai-agent-rebuild-spec.md)

Give this file to a coding agent and ask it to build a local JTBD feedback intelligence system. The spec is intentionally stack-agnostic and organized with progressive disclosure.

## Why This Works

Most feedback systems fail because they summarize too early. They collapse raw feedback into vague themes before preserving the atomic evidence.

This approach keeps the chain clean:

- raw source record
- intent-level datapoint
- embedding
- matched or synthesized JTBD
- evidence-backed research output

That makes the analysis easier to audit, correct, and improve over time.

## Suggested Uses

- turn support tickets into a JTBD map
- analyze NPS verbatims by durable user need
- cluster sales call notes into product demand
- build a feedback heatmap by week, month, or quarter
- give product teams evidence-backed research briefs
- create a lightweight alternative to manual tagging

## License

MIT. Use it, adapt it, and build from it.

