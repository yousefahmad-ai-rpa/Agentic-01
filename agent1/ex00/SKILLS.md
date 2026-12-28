# SKILLS.md — HR Recruiter

This is the HR recruiter skills file, separate from the journalist skills file from Agentic 0.

## System Prompt Observations

**Test A result (everything in one message):**
```text
**Candidate Summary**
Alice Martin is a marketing professional with five years of experience. Her core skills include SEO, copywriting, and project management.
```

**Test B result (with system prompt):**
```text
Alice Martin has five years of experience in marketing. Her skills include SEO, copywriting, and project management.
```

These are example responses, not independent browser-session logs (see ex00 README).

## Chosen Approach

The system prompt separates standing rules from candidate-specific content, so the same response constraints can be reused for every new candidate. This makes the responses easier to compare and more predictable, although a prompt alone does not guarantee perfect compliance.
