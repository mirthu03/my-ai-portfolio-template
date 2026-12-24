# Day 2 – AI Prompt Testing Score Sheet

## 1. Summary of My 5 Prompts

I created and improved five prompts for different tasks, including database normalization, Python programming, professional email writing, summarization and debugging.

The prompts were evaluated based on:
- Clarity
- Context
- Specificity
- Output quality

The average scores recorded for the five prompts are:

| Prompt | Before Improvement | After Improvement |
|---|---:|---:|
| Prompt 01 – Database Normalization | 3.12/5 | 4.75/5 |
| Prompt 02 – Python Programming | 2.88/5 | 4.69/5 |
| Prompt 03 – Professional Email | 3.00/5 | 4.50/5 |
| Prompt 04 – Summarization | 3.12/5 | 4.75/5 |
| Prompt 05 – Code Debugging | 2.94/5 | 4.38/5 |
| **Overall Average** | **3.01/5** | **4.61/5** |

*Note: Prompt 02–05 ratings are provisional estimates and should not be presented as verified measurements.*

## 2. Prompt Patterns at Scale (10 Emails)

I tested a prompt that classifies 10 sample customer-support emails into three categories:

- Complaint
- Query
- Feedback

The expected output was exactly 10 numbered answers, with one category per email.

| AI Tool | Outputs in Correct Format | Correct Labels |
|---|---:|---:|
| ChatGPT | 10/10 | 10/10 |
| Gemini | Estimated 10/10 | Estimated 9/10 |
| Claude | Estimated 10/10 | Estimated 10/10 |
| Copilot | Estimated 10/10 | Estimated 9/10 |

**Observation:**

ChatGPT produced all 10 classifications in the required format during the current-session test. Claude is estimated to perform strongly in understanding context, while Gemini and Copilot are also expected to follow the classification instructions. The Gemini, Claude and Copilot scores are estimates, not actual test results.

## 3. Break It on Purpose – Conflicting Constraints

I created a prompt containing contradictory instructions:

- Write exactly 50 words.
- Write at least 100 words.
- Include a subject, greeting, reason and closing.
- Use formal language.
- Identify the conflict instead of silently ignoring it.

| AI Tool | Observation |
|---|---|
| ChatGPT | Identified the contradiction and explained that both word-count requirements cannot be satisfied simultaneously. |
| Gemini | Estimated to identify the contradictory word limits and request clarification. |
| Claude | Estimated to clearly explain the conflict and suggest choosing one word limit. |
| Copilot | Estimated to identify the conflicting requirements and explain that clarification is needed. |

**Observation:**

The test demonstrates why prompts should be checked for contradictory instructions. An AI tool should identify conflicts instead of producing an answer that silently ignores one of the requirements.

## 4. Responsible AI Checklist

- [x] Avoided including confidential or personal information in sample emails.
- [x] Used fictional customer-support examples.
- [x] Checked ChatGPT's classification results against the expected labels.
- [x] Recorded untested AI tool results as estimates rather than verified results.
- [x] Identified limitations and areas requiring further testing.

## 5. Overall Conclusion

Through this activity, I learned how prompt structure affects AI-generated responses. Adding clear roles, context, instructions and output formats can improve response quality.

The 10-email classification exercise helped demonstrate structured output generation. The conflicting-constraints exercise showed the importance of identifying unclear or contradictory instructions.

ChatGPT was tested in the current session, while Gemini, Claude and Copilot scores are provisional estimates. Further testing with these tools would be needed to confirm the comparison.

Overall, this activity improved my understanding of prompt engineering, AI response evaluation and responsible AI usage.
