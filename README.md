Prompt Automation Challenge v2
Automates structured analysis prompts with Google Gemini through LangChain (LCEL).
It answers the three hackathon tasks and ships as a command-line tool, a documented
FastAPI backend, and a small web UI.
Task	Question	Criticality
`task1`	Can AI automate e-commerce work? Risks and mitigations?	Medium
`task2`	Is it possible and safe to automate medical work? 5 pros, 5 cons, risks, mitigations	High
`task3`	Can quantum computing automate low/medium/high work? 5 points comparing AI with quantum	Low / Medium / High
Every answer is validated against a Pydantic schema (exact counts, enumerated ratings,
risks matched to mitigations) before it is shown or saved.
---
1. Setup (VS Code)
Requires Python 3.11 or newer.
Windows (PowerShell)
```powershell
cd prompt-automation-challenge-v2
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
Copy-Item .env.example .env
```
macOS / Linux
```bash
cd prompt-automation-challenge-v2
python3 -m venv venv
source venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env
```
Then in VS Code: Ctrl+Shift+P → Python: Select Interpreter → choose the `venv` one.
Add your Gemini API key
Create a key at https://aistudio.google.com/apikey.
Open `.env` and replace `your_gemini_api_key_here` with the key.
Verify the key and both model names in a few seconds:
```bash
python main.py check
```
Expected output: `[ok]` for the primary and fallback model. If a model shows `[FAIL]`,
change `GEMINI_MODEL` / `FALLBACK_MODEL` in `.env` to a model listed at
https://ai.google.dev/gemini-api/docs/models. Models are configuration, not code, because
Google renames and retires them.
> **The key lives only in `.env`.** `.env` is git-ignored, the key is wrapped in a `Secret`
> type that prints as `***`, and logs redact anything shaped like a key or bearer token.
> Never paste a key into source code, a screenshot, or a commit.
---
2. Run it
Command line
```bash
python main.py                     # interactive menu
python main.py run task1           # one task, default question from the brief
python main.py run all             # all three; writes outputs/ and reports/
python main.py run task2 -q "Is AI triage safe in emergency rooms?"
python main.py list
```
Web UI and API
```bash
python main.py serve               # then open http://127.0.0.1:8000
```
UI: http://127.0.0.1:8000
Interactive API docs (Swagger): http://127.0.0.1:8000/docs
In VS Code you can also press F5 and choose Web UI + API (uvicorn).
Each run takes roughly 20 to 60 seconds. Results are saved to:
```
outputs/task1.txt                  plain-text report (one per task)
reports/task1_ecommerce.md         Markdown report
reports/task1_ecommerce.json       validated raw analysis
```
See docs/API.md for endpoints, curl and PowerShell examples, and error codes.
---
3. Tests and quality checks
The whole suite runs offline with mocked LLMs and needs no API key.
```bash
pytest                    # unit, integration and API tests
ruff check .              # lint (use `ruff check --fix .` to auto-fix import order)
bandit -q -r app          # security static analysis
pip-audit -r requirements.txt   # known-vulnerability scan of dependencies
```
The same steps run in GitHub Actions (`.github/workflows/ci.yml`).
---
4. Project structure
```
app/
  config.py            validated, frozen settings; Secret wrapper for keys
  exceptions.py        typed error hierarchy (code, HTTP status, retryable, safe message)
  logging_config.py    request-id correlation and secret redaction
  prompts.py           role-separated ChatPromptTemplates
  schemas/             Pydantic output schemas (task1, task2, task3, shared parts)
  llm/
    factory.py         Gemini models + with_structured_output + retry + fallback
    errors.py          provider exception -> typed error classification
  security/            input sanitiser, rate limiter, bearer-token check
  reporting/           renderer-agnostic report model, builders, Markdown/text renderers
  storage.py           atomic, path-safe report writer
  tasks.py             task registry + TaskService (used by CLI and API)
  api/                 FastAPI app: routes, middleware, error envelope
  cli.py               command-line interface
frontend/              static web UI (no build step)
tests/                 pytest suite
docs/                  architecture, evaluation mapping, API reference
```
Adding a fourth task means adding one prompt, one schema, one report builder and one entry in
`TASKS` in `app/tasks.py`; there is no per-task chain class to copy.
---
5. How the four evaluation criteria are met
Criterion	Where to look
Coding style	Typed, small modules with one job; task registry instead of copy-pasted chains; ruff in CI.
Error handling	`app/exceptions.py`, `app/llm/errors.py`, `app/api/errors.py`: every failure becomes a typed error with a safe message and one JSON envelope; retries only for transient errors; fallback model; analysis kept if saving fails.
LangChain usage	`app/llm/factory.py`, `app/prompts.py`, `app/tasks.py`: `ChatPromptTemplate`, `with_structured_output`, `with_retry`, `with_fallbacks`, `RunnableLambda`, LCEL `prompt | llm`, sync and async.
Secure coding	`app/security/`, `app/config.py`, `app/logging_config.py`, `app/api/middleware.py`: input sanitising and delimiter escaping, secret handling and log redaction, rate limiting, optional token auth, security headers and CSP, no raw model output as HTML, atomic path-safe file writes.
Details and file-by-file references: docs/EVALUATION_MAPPING.md.
---
6. Troubleshooting
Symptom	Fix
`CONFIG_MISSING_API_KEY`	`.env` is missing or still has the placeholder. Copy `.env.example` to `.env` and add the key.
`LLM_AUTH_FAILED`	The key was rejected. Create a new key and update `.env`.
`LLM_MODEL_UNAVAILABLE`	A model name is wrong or retired. Run `python main.py check` and fix `GEMINI_MODEL`.
`LLM_RATE_LIMITED`	Gemini quota reached. Wait a minute, or use a model with a higher quota.
`INPUT_INVALID` / `INPUT_REJECTED`	The question was too short, gibberish, or looked like prompt injection.

`ModuleNotFoundError: app`	Run commands from the project root, with the venv active.
Add `-v` to any CLI command	Shows the technical detail behind an error.
---
7. Submission checklist
[ ] `python main.py check` shows `[ok]` for both models.
[ ] `python main.py run all` completed, so `outputs/` and `reports/` contain real generated files; commit them.
[ ] `pytest` and `ruff check .` pass locally.
[ ] `.env` is not in the repository (`git status` should not list it). Share the key with the organisers only through the channel the hackathon specifies, ideally a dedicated key you can revoke afterwards.
[ ] README explains how to run it (this file) and `.env.example` has placeholders only.
