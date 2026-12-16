# ACME Multimodal Content Moderation System

An AI-powered content moderation system for customer service interactions at a
fictional company, ACME Enterprise. A trainee customer service agent chats with a
simulated angry customer (played by an LLM) about a broken "ACME Power Widget Pro".
Every message and uploaded file the trainee sends is moderated before it reaches the
simulated customer.

## What it moderates

- **Text** — PII, unfriendly tone, unprofessional tone
- **Images / video** — PII (people/faces), disturbing content, low quality
- **Audio** — PII, unfriendly tone, unprofessional tone (plus transcription)

Each moderation agent returns a validated [Pydantic](https://docs.pydantic.dev/)
model (never raw text) with specific boolean flags and a `rationale` explaining the
decision — the structured output a compliance reviewer needs to audit the system.

## Architecture

- **Agents** (`multimodal_moderation/agents/`) — four moderation agents (text,
  image, video, audio) using Google Gemini via [PydanticAI](https://ai.pydantic.dev/),
  plus an LLM-played `customer_agent`
- **Frontend** — `gradio_app.py`, a Gradio Chat UI supporting text + file uploads,
  with real-time moderation and a feedback panel showing why content was flagged
- **Backend** — `fastapi_app.py`, a REST API wrapping the same agents
  (`/api/v1/moderate_text`, `/api/v1/moderate_image_file`, etc.)
- **Observability** — `tracing.py` sets up OpenTelemetry + [Arize Phoenix](https://phoenix.arize.com/)
  tracing with spans for `conversation` (session-scoped), `chat_turn`, `moderate_text`
  / `moderate_image` / etc.

## Setup

Requires Python 3.12+ (managed automatically via [uv](https://docs.astral.sh/uv/)).

```sh
pip install uv
uv sync
source .venv/bin/activate
uv pip install -e .
```

Configure credentials:

```sh
cp env.example .env
```

Then edit `.env`:
- `GEMINI_API_KEY` — your Gemini API key
- `USER_API_KEY` — any password you invent (protects the backend API; never reuse a
  real credential here)
- `GOOGLE_GEMINI_BASE_URL` — keep as `https://gemini.vocareum.com` if using a
  Vocareum-issued (`voc-`) key; remove this line for a direct Google AI Studio key

## Running

```sh
uv run multimodal-moderation
```

Starts three services:

| Service | URL |
|---|---|
| Chat app (Gradio) | http://localhost:7860 |
| Backend API docs (FastAPI) | http://localhost:8000/docs |
| Phoenix tracing dashboard | http://localhost:6006/projects |

Stop with `Ctrl+C` in that terminal (or `pkill -f multimodal-moderation` if a stray
copy is left running).

## Testing

```sh
# Unit tests (no real Gemini calls, uses PydanticAI's TestModel)
uv run pytest tests/ -vv --ignore=tests/test_env_setup.py

# Include the real-credentials/connectivity check too
uv run pytest tests/ -vv
```

## Evals

Evals call Gemini for real (once for the agent under test, once more for an LLM
judge grading its rationale), so scores vary run to run — a score below 100% is
expected and is not a defect.

```sh
uv run evals/text/test_cases.py
uv run evals/image/test_cases.py
uv run evals/audio/test_cases.py
uv run evals/video/test_cases.py
```

`EVAL_NUM_REPEATS` in `.env` controls how many times each case is repeated to
measure consistency (keep at `1` for quick/cheap runs).

## Evidence

See `RUN_EVIDENCE.pdf` for a full test run, an eval run, a screenshot of a flagged
moderation event in the Gradio UI, and a screenshot of the Phoenix tracing dashboard.
