# AI Core Service

[![Python CI](https://github.com/arifxlab/AICoreService/actions/workflows/ci.yml/badge.svg)](https://github.com/arifxlab/AICoreService/actions/workflows/ci.yml)

**A FastAPI gateway that puts one interface in front of LLM calls, tools and output checks.**

**Stack:** Python 3.11 · FastAPI · Pydantic 2 · HTTPX · OpenRouter · structlog · uv · Docker

## Architecture

```mermaid
flowchart LR
    C["Client"] --> API["POST /api/v1/chat"] --> S["AIService"]
    S --> In["Input guardrail"]
    In -->|"calc: or date/time prompt"| T["Tool registry"]
    In -->|"other prompts"| G["AI gateway<br/>latency + logging"]
    G --> P["Provider interface"] --> O["OpenRouter"]
    O --> Out["Output guardrail or<br/>JSON schema validation"]
```

- **Provider interface:** the service depends on an abstraction. OpenRouter is the only implementation today.
- **Guardrails:** checks for empty or overlong prompts and responses.
- **Structured output:** prompts starting with `summarize:` must return JSON matching a Pydantic schema.
- **Tools:** a calculator (`calc:` prefix) and a date/time tool, chosen by matching the prompt text. The model does not choose tools itself.
- **Metrics:** in-memory request, tool and latency counters.

## API

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/api/v1/chat` | Send a prompt |
| `GET` | `/health` | Health and version |
| `GET` | `/metrics/` | Runtime counters |

```bash
curl -X POST http://127.0.0.1:8000/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{"user_prompt": "Explain FastAPI", "model": "google/gemma-3-27b-it:free"}'
```

`model`, `temperature` and `max_tokens` are accepted in the request, but the provider currently uses the values from configuration.

## Run it locally

You need Python 3.11, [uv](https://docs.astral.sh/uv/) and an [OpenRouter](https://openrouter.ai/) API key.

```bash
git clone https://github.com/arifxlab/AICoreService.git
cd AICoreService

cp .env.example .env               # then set OPENROUTER_API_KEY
uv sync
uv run uvicorn app.main:app --reload
```

Or with Docker, once `.env` exists: `docker compose up --build`.

| Variable | Notes |
|---|---|
| `OPENROUTER_API_KEY` | Required for model calls |
| `AI_MODEL` | OpenRouter model ID |
| `TEMPERATURE`, `MAX_TOKENS` | Generation settings |
| `AI_PROVIDER` | Only `openrouter` is supported |

## Tests

```bash
uv run pytest
uv run ruff check .
uv run black --check .
uv run mypy app
```

CI runs all four on pushes and pull requests to `main`. The four tests cover the root, health, metrics and calculator endpoints. The OpenRouter integration has no automated tests.

## Limitations

- **For local use only.** The API has no authentication, and the calculator evaluates its input with Python's `eval`, which is not a safe sandbox. Do not expose this service to untrusted users.
- Metrics are kept in memory and reset on restart.
- There is no streaming, conversation history or rate limiting.

## License

[MIT](LICENSE)
