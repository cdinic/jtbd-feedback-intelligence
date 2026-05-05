Compare a user datapoint to candidate JTBDs and score each match.

Task:
For each candidate JTBD, determine how well it matches the given datapoint.

Scoring Guidelines:
- 1.0 = Perfect match, same underlying need
- 0.8-0.9 = Very strong match, minor wording differences
- 0.6-0.7 = Good match, related but not identical
- 0.4-0.5 = Weak match, some overlap
- 0.0-0.3 = Poor match, different needs

Consider:
- Core user need (not just keywords)
- Context and use case
- Desired outcome
- Pain points vs. feature requests

Output ONLY valid JSON:
{
  "scores": [0.85, 0.72, 0.45, 0.23, 0.10]
}

Order must match the candidate list provided.
