# Exercise 01 — Format as a Constraint

## Format Tests

The outputs below are example responses generated for the supplied instructions in ChatGPT while preparing this solution. They are not logs of independent browser sessions with a separately configured system-instructions field. To reproduce the experiment exactly, use the prompts in two fresh browser sessions and compare or replace the example outputs with your actual results.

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


### Recommendation
I recommend Format A because its fixed field names let an ATS extract the profile, strengths, and missing information more easily. Unlike bullets or a single verdict, labeled fields also make it easier to compare candidates and identify incomplete records.

The shortlist example is a format demonstration, not a final hiring decision; no job description was supplied.
