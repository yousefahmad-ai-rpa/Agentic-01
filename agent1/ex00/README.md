# Exercise 00 — Two Layers, One AI

This exercise compares a single combined message with separate system and user prompts.

## System Prompt Observations

The outputs below are example responses generated for the supplied instructions in ChatGPT while preparing this solution. They are not logs of independent browser sessions with a separately configured system-instructions field. To reproduce the experiment exactly, use the prompts in two fresh browser sessions and compare or replace the example outputs with your actual results.

### Test A — Everything in one message

**User prompt:**
```text
You are an HR recruiter. Summarize this candidate:
Name: Alice Martin. 5 years in marketing.
Skills: SEO, copywriting, project management.
```

**Full example result:**
```text
**Candidate Summary**
Alice Martin is a marketing professional with five years of experience. Her core skills include SEO, copywriting, and project management.
```


### Test B — System prompt first

**System prompt:**
```text
You are an HR recruiter at a tech company that uses ATS software.
You write concise, structured candidate summaries.
Respond in plain text, 3 sentences maximum.
Never add greetings, opinions, or extra commentary.
```

**User prompt:**
```text
Name: Alice Martin. 5 years in marketing.
Skills: SEO, copywriting, project management.
Write a summary.
```

**Full example result:**
```text
Alice Martin has five years of experience in marketing. Her skills include SEO, copywriting, and project management.
```


### What changed?

The system prompt separates standing rules from candidate-specific content, so the same response constraints can be reused for every new candidate. This makes the responses easier to compare and more predictable, although a prompt alone does not guarantee perfect compliance.

### Reproduce the experiment

1. Send Test A in a fresh browser conversation.
2. Create a separate conversation or project with Test B as its system instructions.
3. Send Test B as the user message.
4. Save both complete replies here and optionally repeat each test three times.
