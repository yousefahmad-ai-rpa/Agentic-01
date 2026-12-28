
## System Prompt Observations

### Test A — Everything in One Message

#### User Prompt

```text
You are an HR recruiter. Summarize this candidate:
Name: Alice Martin. 5 years in marketing.
Skills: SEO, copywriting, project management.
```

#### Result

```text
**Candidate Summary**
Alice Martin is a marketing professional with
five years of experience. Her core skills
include SEO, copywriting, and project management.
```

#### Observation

The role, task, and candidate information were provided
in a single user prompt. The AI had more freedom to
choose its response structure and formatting.

---

### Test B — System Prompt and User Prompt

#### System Prompt

```text
You are an HR recruiter at a tech company that uses ATS software.
You write concise, structured candidate summaries.
Respond in plain text, 3 sentences maximum.
Never add greetings, opinions, or extra commentary.
```

#### User Prompt

```text
Name: Alice Martin. 5 years in marketing.
Skills: SEO, copywriting, project management.
Write a summary.
```

#### Result

```text
Alice Martin has five years of experience in marketing.
Her skills include SEO, copywriting, and project management.
```

#### Observation

The system prompt established the AI's role,
behavior, and output constraints. The user prompt
provided only the candidate information and task.

---

### Comparison

| Criteria | Test A | Test B |
|---|---|---|
| Prompt Structure | Single prompt | Separate prompts |
| Role Definition | User prompt | System prompt |
| Output Constraints | Flexible | Explicit |
| Reusability | Lower | Higher |
| Format Consistency | Less predictable | More predictable |

These are illustrative responses, not independently
verified browser-session results.

## Chosen Approach

I chose the system prompt approach because it separates
persistent instructions from dynamic candidate information.
This improves output consistency and allows the same
instructions to be reused when processing multiple profiles.
