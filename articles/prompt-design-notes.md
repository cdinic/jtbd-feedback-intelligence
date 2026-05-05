# Prompt Design Notes

These prompts are designed for a feedback-to-JTBD pipeline, not generic summarization.

## 1. The Split Prompt Is Conservative

The split prompt tells the model not to split by sentence. It should split only when feedback contains truly distinct, unrelated topics.

This matters because over-splitting destroys context. A user complaint often includes symptoms, timeline, expectations, and emotion. Those belong together when they describe the same root problem.

## 2. The Match Prompt Separates Keywords From Need

The match prompt asks the model to compare:

- core user need
- context and use case
- desired outcome
- pain points versus feature requests

This avoids shallow keyword matching.

## 3. The Synthesis Prompt Stays Literal

The synthesis prompt explicitly tells the model not to infer context that is not present.

For example, if a datapoint says "captions" but does not say "video", the JTBD should not assume the medium is video.

This keeps generated JTBDs grounded in evidence.

## 4. The Research Brief Prompt Refuses Recommendations

The research prompt asks the model to present evidence without prescribing actions.

That makes the output more useful for product leadership. It shows the shape of the demand without prematurely deciding the roadmap.

## 5. The Prompts Are Product Assets

The prompts live as Markdown files because they should be:

- readable without code
- diffable in pull requests
- easy to tune
- easy to reuse in other systems
- observable when output quality changes

