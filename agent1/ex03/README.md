# Exercise 03 — Three Profiles, One Format

## Format Robustness

### Which candidate can break the format?
Candidate 3 is the incomplete profile: name, role, experience and skills are all unknown, and education is not supplied. Without an explicit missing-data rule, the model might omit fields, invent facts, or give an unsupported verdict. No live Groq failure was observed during preparation; this is the edge case identified from the supplied input.

### How the incomplete profile is handled
Keep every required labeled field. Use "Unknown" for the missing name and role, one "- Not provided" skill bullet, and an explicit request for a complete profile instead of guessing.

```text
PROFILE: Unknown | Unknown
STRENGTHS:
- Not provided
VERDICT: Insufficient information for assessment; request a complete profile.
```


### How the prose prompt was adapted
The prose prompt preserves the same information categories, but expresses them in exactly three sentences, without field labels, bullets or headings.

```text
The candidate's name and role are unknown. Skills are not provided. Insufficient information is available for assessment; request a complete profile.
```


These examples describe the required behavior, not captured live API output.

## Run

From this directory with a configured project-level .env:

```powershell
python profile.py
start index.html
```

The script makes six API requests (three labeled and three prose), then generates two sections of three cards each in index.html.

## Peer Evaluation

- Explain why the system prompt stays fixed while the user template receives different candidate data.
- Show the labeled and plain-prose sections in the browser.
- Point out the handling of the third candidate and explain the three robustness rules.
- Use your own Groq API key locally for the live demonstration; never commit the key.
