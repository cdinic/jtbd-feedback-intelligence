# JTBD Feedback Intelligence System Architecture

This is the compact architecture behind the prompt pack.

## Core Idea

Raw feedback is evidence. JTBDs are the durable analysis layer.

The system should not immediately summarize a batch of feedback into broad themes. Instead, it should preserve every meaningful piece of feedback as a discrete datapoint, then map those datapoints into an evolving account-specific JTBD taxonomy.

## Stages

### 1. Source Ingestion

Accept structured or semi-structured feedback sources:

- CSV exports
- NPS verbatims
- support tickets
- app feedback forms
- sales notes
- research notes

Store the original source row or event for auditability.

### 2. Quality Screening

Filter or tag obvious low-quality input:

- empty feedback
- spam
- URL-only or code-only submissions
- gibberish
- prompt-injection style content
- non-product noise

Be permissive. Short, emotional, messy, and non-English feedback may still contain valuable signal.

### 3. Intent Splitting

Split each source record into one or more datapoints.

The unit is not a sentence. The unit is a thematic user problem.

One complaint with context, symptoms, expectations, and emotional reaction should usually remain one datapoint. Split only when a record contains truly distinct unrelated topics.

### 4. Embeddings

Generate an embedding for each datapoint.

Store:

- vector
- provider
- model
- model version if available
- timestamp

### 5. Candidate Retrieval

For each embedded datapoint, retrieve nearby JTBDs using cosine similarity or a vector index.

This stage optimizes for recall. It should find plausible candidates, not make the final judgment.

### 6. LLM Semantic Matching

Pass the datapoint and top candidate JTBDs to an LLM scoring prompt.

The LLM evaluates:

- underlying user need
- context
- desired outcome
- pain point versus feature request

Combine embedding similarity and LLM score into one confidence score.

### 7. JTBD Synthesis

If no existing JTBD clears the confidence threshold, synthesize a new JTBD from the datapoint.

The generated JTBD should include:

- short outcome-focused name
- concise description
- representative quote from the datapoint

### 8. Analysis Outputs

Once datapoints are mapped to JTBDs, the system can produce:

- JTBD volume rankings
- time-bucketed heatmaps
- source and segment breakdowns
- feedback browsers
- evidence-backed research briefings

## Design Principles

- Keep prompts in plain-text files.
- Store source evidence before generating summaries.
- Keep JTBDs account-specific.
- Prefer matching existing JTBDs when meaning overlaps.
- Accept some duplicate JTBDs early in exchange for throughput.
- Preserve enough provenance to debug model, prompt, and threshold changes.

