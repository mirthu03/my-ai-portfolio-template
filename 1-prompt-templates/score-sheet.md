# Day 2 Score Sheet

## Summary of my 5 prompts

| Prompt | Best tool | Before avg | After avg | Improved? |
|--------|-----------|-----------:|----------:|-----------|
| prompt-01 | ChatGPT / Claude (tie)* | 3.12 | 4.75 | Yes* |
| prompt-02 | ChatGPT* | 2.88 | 4.69 | Yes* |
| prompt-03 | Claude* | 3.00 | 4.50 | Yes* |
| prompt-04 | ChatGPT / Claude (tie)* | 3.12 | 4.75 | Yes* |
| prompt-05 | ChatGPT / Claude (tie)* | 2.94 | 4.38 | Yes* |

*Prompt ratings and tool selections are provisional, not verified comparative measurements.*

## Prompt patterns at scale (10 emails)

| Tool | Outputs in the correct format (out of 10) | Correct labels (out of 10) |
|------|-------------------------------------------|----------------------------|
| ChatGPT | 10/10 | 10/10 |
| Gemini | Not tested | Not tested |
| Claude | Not tested | Not tested |
| Copilot | Not tested | Not tested |

**Observation:**

I tested ChatGPT using 10 customer support emails. It followed the required numbered output format and correctly classified all 10 emails as Complaint, Query or Feedback. This showed consistent instruction-following in this test.

## Break it on purpose (conflicting constraints)

| Tool | What it did (asked, explained, ignored a rule) |
|------|-----------------------------------------------|
| ChatGPT | Identified the conflict and explained that both word-count requirements cannot be satisfied simultaneously. |
| Gemini | Not tested |
| Claude | Not tested |
| Copilot | Not tested |

**Observation:**

I tested conflicting instructions involving exactly 50 words and at least 100 words. ChatGPT identified the contradiction and explained the limitation instead of silently following both impossible requirements.

## Responsible AI checklist

- [x] I verified the expected classification labels against the answer key.
- [x] I used fictional email examples without personal or confidential data.
- [x] I recorded the limitations and test results honestly.

## Overall Conclusion

This activity helped me understand the importance of structured prompting and comparing different AI tools. I learned that clear instructions and expected output formats can improve AI responses.

The 10-email test showed that ChatGPT followed the requested format and correctly classified all 10 emails. The conflicting-instructions test also demonstrated the importance of identifying contradictions in prompts.

I understood that AI-generated information should be checked before using it. Responsible AI usage requires verification, privacy protection and honest documentation of failures.
