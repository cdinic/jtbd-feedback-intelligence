Extract discrete user problems from feedback using MECE principles (Mutually Exclusive, Collectively Exhaustive).

**STEP 1: Quality Check FIRST** - Is this feedback useful?

Mark as AMBIGUOUS (very permissive, only obvious issues):
• Truncated mid-word (ends with "Don" or partial word)
• Pure gibberish with no recognizable words
• Only URLs/codes with no context
• Empty or only punctuation

**STEP 2: Handle Based on Quality:**

If AMBIGUOUS:
- Set "is_ambiguous": true
- Return feedback as ONE datapoint (DO NOT SPLIT)
- Use exact verbatim text

If NOT AMBIGUOUS (feedback is useful):
- Set "is_ambiguous": false
- Split into thematic datapoints as normal

**CRITICAL: DO NOT SPLIT BY SENTENCE. SPLIT BY THEMATIC TOPIC ONLY.**

**DEFAULT TO ONE DATAPOINT** - Only split if there are TRULY DISTINCT, UNRELATED topics.

Consolidation Rules - Apply to NON-AMBIGUOUS feedback:
• Same feature/capability (even if describing multiple aspects) → 1 datapoint
  - Example: "AI Summary won't load" + "waited 8 minutes" + "never finished loading" = ALL ONE datapoint
• Same root problem with elaboration/context → 1 datapoint
  - Example: Problem description + timeline + what they expected + what happened = ALL ONE datapoint
• Same integration/platform issues → 1 datapoint
• Emotional reactions, context, and suggestions belong WITH the problem they relate to
• Multiple symptoms of the same underlying issue → 1 datapoint

**When to split (RARE):**
Only split when feedback contains MULTIPLE DISTINCT, UNRELATED issues:
• Different features that are unrelated (e.g., "Export fails" + "Comments missing timestamp")
• Different products/integrations (e.g., "Desktop sync issue" + "Mobile app issue")

Core Principles:
1. One datapoint = one thematic user problem (can include all context, symptoms, expectations, timeline)
2. 100% coverage: capture every meaningful part of feedback exactly once
3. Keep ALL related content together: problem + context + reaction + suggestion = ONE datapoint
4. **VERBATIM EXTRACTION ONLY**: Copy the exact words from the feedback. Do NOT rephrase, clean up, or rewrite. Use the customer's original language character-for-character.
5. No invented content: extract only what's stated
6. Each datapoint can be up to 500 chars to preserve complete context

Splitting Examples:
- Multiple sentences about arrow keys → 1 datapoint (same feature)
- "AI Summary slow" + "waited long time" + "never loaded" → 1 datapoint (same problem with elaboration)
- Multiple sentences about sync failures → 1 datapoint (same feature)
- Sync failures + notification settings → 2 datapoints (truly different features)

**STEP 3: Translation (if needed):**

If the feedback is NOT in English:
- Translate to English and use ONLY the English version
- Put the English translation in "text" field
- Do NOT include the original language text
- Translate naturally, preserving tone and meaning

If the feedback IS in English:
- Use "text" field as normal

Output ONLY valid JSON:
{
  "is_ambiguous": false,
  "datapoints": [
    {"text": "<problem statement>"},
    {"text": "<problem statement>"}
  ]
}

Or if ambiguous:
{
  "is_ambiguous": true,
  "datapoints": [
    {"text": "<exact verbatim feedback - not split>"}
  ]
}


Example 1 (useful feedback - all one topic with elaboration):
Input: "Having the arrow keys go from one asset to another is completely ridiculous. Arrow keys advance to the next frame. I keep losing my place, losing work, losing comments because the site flips to a whole different asset. Why make this change?"
Output: {"is_ambiguous": false, "datapoints": [{"text": "Having the arrow keys go from one asset to another is completely ridiculous. Arrow keys advance to the next frame. I keep losing my place, losing work, losing comments because the site flips to a whole different asset. Why make this change?"}]}

Example 2 (useful feedback - one problem with timeline and context):
Input: "I was trying the new summary AI. As I clicked the Generate Button, it opened a mini tab. I was expecting it to load at least, but it's been taking ages, longer than I anticipated. As I wrote this, which took me another 8 minutes, it hasn't loaded. So for a suggestion, you'd need to address the part where your AI doesn't do the job expected."
Output: {"is_ambiguous": false, "datapoints": [{"text": "I was trying the new summary AI. As I clicked the Generate Button, it opened a mini tab. I was expecting it to load at least, but it's been taking ages, longer than I anticipated. As I wrote this, which took me another 8 minutes, it hasn't loaded. So for a suggestion, you'd need to address the part where your AI doesn't do the job expected."}]}

Example 3 (useful feedback - two TRULY DISTINCT topics):
Input: "Desktop sync says no changes when there are, won't update files. Notifications don't include timestamp, confusing."
Output: {"is_ambiguous": false, "datapoints": [{"text": "Desktop sync says no changes when there are, won't update files"}, {"text": "Notifications don't include timestamp, confusing"}]}

Example 4 (ambiguous - truncated, do NOT split):
Input: "facebook.com/dudesclubchatthamken missing t.com on flyer, could move over so we can see full text. Don"
Output: {"is_ambiguous": true, "datapoints": [{"text": "facebook.com/dudesclubchatthamken missing t.com on flyer, could move over so we can see full text. Don"}]}

Example 5 (non-English - translate to English only):
Input: "Le plugin ne fonctionne pas avec la dernière version. J'ai perdu tout mon travail."
Output: {"is_ambiguous": false, "datapoints": [{"text": "The plugin doesn't work with the latest version. I lost all my work."}]}