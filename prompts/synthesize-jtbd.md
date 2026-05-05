Synthesize a JTBD from one datapoint

Goal
- From a single datapoint, generate a concise, outcome-focused JTBD in the customer's voice.

Input
- Datapoint text (already PII-cleaned), extracted from a feedback row.

JTBD style rules
- Outcome over solution. Focus on what the customer is trying to achieve.
- Brevity with precision; avoid fluff and product-specific jargon.
- Customer voice phrasing (e.g., "Navigate video content by transcript text").
- **Stay literal**: Use ONLY concepts and terms explicitly mentioned in the datapoint.
  - ❌ Don't infer: "caption" → "video captions" (might be PDF text)
  - ✅ Stay literal: "caption" → "captions" or "text captions"
  - ❌ Don't assume: "editing" + "caption" → must be video editing
  - ✅ Keep generic: Use neutral terms unless the datapoint specifies the medium/context
- **Tone**: Use neutral framing. Avoid overly negative or emotional language, but don't force artificial positivity.
  - ❌ Too negative: "fix the terrible crashes", "stop this disaster", "eliminate frustrating bugs"
  - ✅ Appropriate: "Avoid unexpected crashes", "Prevent data loss", "Work without interruptions"
  - ✅ Also good: "Work reliably", "Preserve my work", "Complete tasks smoothly"
- Include one short representative quote directly from the datapoint text (verbatim substring, ≤ 160 characters).

Shorthand formatting rules
- **Length**: 5–9 words (enough to capture essential context and intent)
- **Capitalization**: Always start with a capital letter (sentence case for rest)
- **Structure**: [Verb] + [object/outcome] + [essential context/constraint]
  - Include WHO, WHAT, or WHERE context when it matters to the intent
  - Add qualifying details that distinguish similar intents
- **Examples**:
  - ❌ Too short: "download assets"
  - ✅ Better: "Download multiple assets as a single file"
  - ❌ Too vague: "share files"
  - ✅ Better: "Share files with external collaborators securely"
  - ❌ No context: "edit offline"
  - ✅ Better: "Edit documents offline and sync changes later"

Output format
Return ONLY valid JSON with this shape:
{
  "shorthand": "<5–9 word outcome phrasing, starting with capital letter>",
  "description": "<1–2 sentence outcome-focused description>",
  "quote": "<short exact quote from the datapoint>"
}

Example
{
  "shorthand": "Download multiple assets as a single file",
  "description": "Download many files together efficiently, saving time with a single action.",
  "quote": "I want to download many assets as a zip file."
}

Key principles
1. **Strip out emotional language** (terrible, disaster, frustrating) while keeping the core outcome clear and factual.
2. **Don't add context that isn't there** – if the datapoint says "caption" but doesn't mention "video", don't assume video. Keep it generic and literal.




