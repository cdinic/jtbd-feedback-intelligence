# How The JTBD Feedback Intelligence Pipeline Works

Most voice-of-customer systems summarize too early.

They take a batch of raw feedback and ask an AI model for themes. The output can look useful, but it is hard to audit. Which exact customer said what? Which theme should this new ticket belong to? Did the taxonomy evolve, or did the model just rename the same idea?

The better pattern is to preserve the chain of evidence.

## The Core Loop

1. Start with a raw feedback record.
2. Split it into intent-level datapoints.
3. Generate an embedding for each datapoint.
4. Retrieve similar existing JTBDs.
5. Ask an LLM to score semantic fit.
6. Assign the datapoint to the best JTBD, or synthesize a new one.

This creates an evolving taxonomy grounded in customer language.

## Why Split First

Raw feedback records are messy. One NPS verbatim might include three different product problems. One support ticket might include a bug, a workaround, and a feature request.

The split step turns a record into analyzable units without losing source linkage.

The key rule: split by thematic topic, not by sentence.

## Why Use Embeddings And LLM Judgment

Embeddings are good at finding candidates. They are fast and useful for recall.

LLMs are better at judging whether two pieces of text describe the same underlying need.

Use both:

- embeddings retrieve likely JTBDs
- the LLM scores the candidates
- a confidence threshold decides match versus synthesis

## Why Synthesize JTBDs One At A Time

The system creates a new JTBD from a single unmatched datapoint. That keeps the new job grounded in explicit evidence.

Later datapoints can match into it, increasing its weight over time.

## The Durable Output

Once feedback maps to JTBDs, you can build higher-order views:

- top user needs
- demand over time
- segment-specific pain
- source-specific patterns
- evidence-backed research briefs

The magic is not the summary. The magic is the traceable map from raw evidence to durable user need.

