# Exercise 02 — First Card in Code

## User Prompt Template

Unlike the fixed USER_PROMPT in Agentic 0's article.py, USER_PROMPT_TEMPLATE includes the dynamic `{candidate_profile}` placeholder, which is replaced with the actual profile at runtime. This allows one reusable prompt to process multiple candidates without rewriting their instructions manually.

## Run

From this directory with a configured project-level .env:

```powershell
python profile.py
start index.html
```

On Linux/macOS, use `python3 profile.py` and open index.html in a browser.

The original Python infrastructure makes one Groq request for the first candidate and regenerates index.html automatically.

## Expected example card

```text
PROFILE: Sophie Bernard | Customer Support Manager
STRENGTHS:
- Conflict resolution
- Team coordination
- CRM tools (Zendesk, HubSpot)
VERDICT: Three years of documented support-team management provide a basis for further review.
```

This is illustrative output, not a live API result. The actual model response may vary.
