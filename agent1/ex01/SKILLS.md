# SKILLS.md — HR Recruiter

This is the HR recruiter skills file, separate from the journalist skills file from Agentic 0.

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
Alice Martin is a marketing professional with five years of experience. Her core skills include SEO, copywriting, and project management.
```

#### Observation

The role, task, and candidate information were provided in a single user prompt. The AI had more freedom to choose its response structure and formatting.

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
Alice Martin has five years of experience in marketing. Her skills include SEO, copywriting, and project management.
```

#### Observation

The system prompt established the AI's role, behavior, and output constraints, while the user prompt provided only the candidate information and task.

### Comparison

| Criteria | Test A | Test B |
|---|---|---|
| Prompt structure | Single prompt | Separate prompts |
| Role definition | User prompt | System prompt |
| Output constraints | Flexible | Explicit |
| Reusability | Lower | Higher |
| Format consistency | Less predictable | More predictable |

These are example responses, not independent browser-session logs (see ex00 README).

## Chosen Approach

I chose the system prompt approach because it separates persistent instructions from dynamic candidate information. This improves output consistency and allows the same instructions to be reused when processing multiple profiles, although prompt compliance is not guaranteed.

---

## Format Tests

The outputs below are example responses generated for the supplied instructions in ChatGPT while preparing this solution. They are not logs of independent browser sessions with a separately configured system-instructions field. To reproduce the experiment exactly, use three fresh browser sessions, one per format and compare or replace the example outputs with your actual results.

Use the same candidate profile and request in each of the three tests; only the system prompt changes.

**User message:**
```text
Name: Sophie Bernard
Experience: 3 years as customer support manager
Skills: conflict resolution, CRM tools, English (fluent)
Education: Bachelor in Business Administration
Summarize this candidate.
```

### Format A — Labeled fields
**System prompt:**
```text
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```

**Full example result:**
```text
PROFILE: Sophie Bernard has three years of experience as a customer support manager and holds a Bachelor in Business Administration.
STRENGTHS: She has skills in conflict resolution and CRM tools and is fluent in English.
WATCH OUT: The profile does not specify the size of the team she managed.
```


**Observation:** The fixed labels support predictable field extraction and indicate missing information.

### Format B — Bullet list
**System prompt:**
```text
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.
```

**Full example result:**
```text
- Sophie Bernard has three years of experience as a customer support manager.
- Her skills include conflict resolution and CRM tools.
- She is fluent in English.
- She holds a Bachelor in Business Administration.
```


**Observation:** The output is concise and readable, but the individual bullets do not have fixed field names.

### Format C — One-line verdict
**System prompt:**
```text
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.
```

**Full example result:**
```text
SHORTLIST: Sophie's customer support management experience and CRM skills warrant further review for a support-management role.
```


**Observation:** The single sentence is compact, but it omits separate details about skills and missing information.

### Recommendation
I recommend Format A because its fixed field names let an ATS extract the profile, strengths, and missing information more easily. Unlike bullets or a single verdict, labeled fields also make it easier to compare candidates and identify incomplete records.

The shortlist example is a format demonstration, not a final hiring decision; no job description was supplied.

## Chosen Format

**Exact selected system prompt:**
```text
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```

I chose this format because stable labels are easier to parse, validate, and compare across candidate profiles.
