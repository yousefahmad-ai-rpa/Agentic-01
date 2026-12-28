# Agentic 1x0 — Follow the Rules

**42 Amman | Discovery Piscine — AI**

A Python-based recruitment assistant that demonstrates how system prompts, reusable prompt templates, and structured output can transform raw candidate profiles into consistent, readable HR summaries.

The project progresses from browser-based prompt experiments to an automated HR dashboard powered by the Groq API.

## Project Overview

Recruitment teams often receive candidate profiles in inconsistent formats. This project explores how a Large Language Model (LLM) can standardize those profiles while following explicit formatting rules.

Rather than training or fine-tuning a model, the project focuses on controlling its behavior through prompt engineering.

### Learning Objectives

- Understand the distinction between system prompts and user prompts.
- Design predictable, structured LLM responses.
- Integrate an LLM API with Python using standard library modules.
- Reuse prompt templates to process multiple inputs.
- Handle incomplete information without inventing candidate details.
- Generate an HTML dashboard from AI-produced summaries.

## Architecture

```mermaid
flowchart TD
    A[candidates.txt] --> B[Python candidate parser]
    B --> C[User prompt template]
    D[System prompt and formatting rules] --> E[Groq API]
    C --> E
    E --> F[Candidate summaries]
    F --> G[HTML card generator]
    H[style.css] --> I[HR Dashboard]
    G --> I
```

The Python application reads candidate profiles, inserts each profile into a reusable user prompt, sends the system and user messages to Groq, and renders the returned text as HTML cards.

## Technologies

| Technology | Purpose |
| --- | --- |
| Python 3 | Application logic, file handling, and API integration |
| Groq API | LLM inference |
| Prompt Engineering | Role, instructions, and response-format control |
| JSON and urllib | HTTP request construction and response processing |
| HTML5 | Candidate dashboard |
| CSS3 | Dashboard styling |
| Environment variables | API key configuration |

The supplied application uses Python's standard library and does not require additional Python packages.

## Exercises

| Exercise | Title | Description |
| --- | --- | --- |
| [EX00](ex00/) | Two Layers, One AI | Compare a combined prompt with separate system and user prompts. |
| [EX01](ex01/) | Format as a Constraint | Compare labeled fields, bullet lists, and one-line verdicts. |
| [EX02](ex02/) | First Card in Code | Use Python and the Groq API to generate a single candidate card. |
| [EX03](ex03/) | Three Profiles, One Format | Process three candidates in labeled and plain-prose formats. |

### EX00 — Two Layers, One AI

This exercise introduces the two main layers of an LLM conversation:

- **System prompt:** Defines the assistant's role, constraints, and expected behavior.
- **User prompt:** Provides the specific request and candidate information.

The experiment demonstrates how persistent instructions can make responses more predictable across different inputs.

### EX01 — Format as a Constraint

The same candidate profile is processed using three output formats:

1. Labeled fields.
2. Bullet points.
3. A one-line verdict.

Labeled fields are selected because predictable field names make summaries easier to compare and parse in an Applicant Tracking System (ATS).

### EX02 — First Card in Code

The first automated exercise introduces API integration and reusable prompt templates.

```python
user_prompt = USER_PROMPT_TEMPLATE.format(
    candidate_profile=candidates[0]
)
result = call_ai(SYSTEM_PROMPT, user_prompt)
```

The application reads the first candidate from `candidates.txt`, sends one API request, and generates an HTML page containing a single candidate card.

### EX03 — Three Profiles, One Format

The final exercise extends the application to all three supplied candidates, including a deliberately incomplete profile.

Two system prompts produce different representations of the same information:

- **Labeled format:** Fixed fields for the candidate profile, skills, and recruiter verdict.
- **Plain prose:** Three concise sentences without field labels or bullet points.

The application makes six API requests and produces two dashboard sections, each containing three candidate cards.

The system prompts explicitly instruct the model to mark missing information rather than inventing facts.

## Example Output

The following examples illustrate the intended format.

### Labeled Format

```text
PROFILE: Sophie Bernard | Customer Support Manager
STRENGTHS:
- Conflict resolution
- Team coordination
- CRM tools (Zendesk, HubSpot)
VERDICT: Three years of support-team management provide a basis for further review.
```

### Incomplete Candidate

```text
PROFILE: Unknown | Unknown
STRENGTHS:
- Not provided
VERDICT: Insufficient information for assessment; request a complete profile.
```

### Plain Prose

```text
The candidate's name and role are unknown.
Skills are not provided.
Insufficient information is available for assessment; request a complete profile.
```

## Project Structure

```text
agent1/
├── .env.example
├── .gitignore
├── README.md
├── ex00/
│   ├── README.md
│   └── SKILLS.md
├── ex01/
│   ├── README.md
│   └── SKILLS.md
├── ex02/
│   ├── profile.py
│   ├── candidates.txt
│   ├── style.css
│   ├── README.md
│   └── SKILLS.md
└── ex03/
    ├── profile.py
    ├── candidates.txt
    ├── style.css
    ├── README.md
    └── SKILLS.md
```

Each exercise includes its own documentation. The `SKILLS.md` files progressively record prompt design decisions, output constraints, and robustness rules.

The `index.html` files are generated automatically at runtime.

## Getting Started

### Prerequisites

- Python 3 installed.
- Internet access for EX02 and EX03.
- A valid [Groq API key](https://console.groq.com/keys).

No API key is required for the browser-based EX00 and EX01 experiments.

### 1. Configure the API key

Open a terminal inside the `agent1` directory.

**Windows (PowerShell)**

```powershell
Copy-Item .env.example .env
notepad .env
```

**Linux / macOS**

```bash
cp .env.example .env
```

Edit the `.env` file and replace the placeholder with your own key:

```dotenv
GROQ_API_KEY=your_key_here
```

Never commit the real `.env` file to GitHub. The supplied `.gitignore` excludes it.

### 2. Run EX02

From the project root, using Windows PowerShell:

```powershell
cd ex02
python profile.py
start index.html
```

On Linux or macOS:

```bash
cd ex02
python3 profile.py
```

Open the generated `index.html` in a browser.

**Expected result:** one candidate card.

### 3. Run EX03

From the project root, using Windows PowerShell:

```powershell
cd ex03
python profile.py
start index.html
```

On Linux or macOS:

```bash
cd ex03
python3 profile.py
```

Open the generated `index.html` in a browser.

**Expected result:** three labeled candidate cards and three plain-prose candidate cards.

> Return to the project root before switching exercises. If your system uses the `python3` command instead of `python`, use `python3 profile.py`.

## Verification and Limitations

- The Python source was checked for syntax errors.
- Local tests using simulated API responses verified that EX02 generates one card and EX03 generates six cards.
- The EX00 and EX01 documentation includes illustrative prompt results; independent browser experiments should be repeated for evaluation.
- Live Groq responses require a valid API key and have not been verified in the prepared solution.
- Prompt instructions improve consistency but do not guarantee schema compliance or factual accuracy.

This project is an educational demonstration, not a production recruitment or automated hiring system. Production use would require programmatic output validation, secure HTML rendering, privacy controls, and human review of candidate assessments.

## Key Takeaways

This project demonstrates that an LLM can be integrated into a repeatable software workflow by combining fixed instructions, dynamic input, API calls, and structured presentation.

The concepts introduced here form a foundation for more advanced AI agent development, intelligent automation, and enterprise AI applications.

---

**42 Amman — Discovery Piscine | Agentic 1x0**
