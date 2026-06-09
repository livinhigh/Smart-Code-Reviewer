# WorkOS Smart Code Reviewer

WorkOS Smart Code Reviewer is a low-latency code quality gateway built with Streamlit, Pydantic, and the Groq Python SDK. It is designed to evaluate code before human review, returning a strict structured assessment with scores, critical flaws, and a refactored snippet.

## Project Overview & Architecture

This project is a 0-to-1 prototype for automated code review at the edge of developer workflows. The design choice is intentionally monolithic in deployment shape: one Streamlit application compiles the UI, orchestration logic, schema validation, and LLM invocation into a single runtime that is easy to start, easy to ship, and easy to iterate on.

That said, the code is still organized in a decoupled, function-based style. The core review logic is isolated in a dedicated function, the response contract is enforced through a Pydantic model, and the display layer stays separate from the model-call path. This makes the current layout fast for deployment while also keeping the code easy to lift into a standalone FastAPI microservice later with minimal refactoring.

In practical terms, the current architecture follows this flow:

1. User enters a language and code payload in the Streamlit UI.
2. The app sends the payload to Groq using a structured JSON completion.
3. The response is parsed, validated, and normalized through Pydantic.
4. Streamlit renders the review as metrics, flaws, and a syntax-highlighted refactor suggestion.

## Core Tech Stack

- Python
- Streamlit
- Groq SDK
- Pydantic

Groq was selected over traditional LLM APIs to satisfy an instant-performance mindset: the application is optimized for ultra-low latency Llama-3 inference and a responsive review loop that feels immediate to engineers. For a reviewer gateway, speed is not a convenience feature; it is part of the product contract.

## Core Features

- Deterministic structured JSON generation with strict schema validation.
- AST-oriented defect mapping and critical issue summarization.
- Output bounded to the top 3 critical flaws to reduce token truncation risk.
- Automated syntax-highlighted refactoring output for fast developer consumption.
- Strong response parsing through `json.loads()` plus Pydantic validation.
- Model selection support for multiple Groq-hosted Llama and Mixtral options.

The review output is intentionally concise and operational. The model is instructed to behave like a senior systems architect, focus on structural defects, and avoid verbose commentary that would dilute the signal.

## Local Installation & Setup

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd "WorkOS Smart Code Reviewer"
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Set the Groq API key

Windows PowerShell session:

```powershell
$env:GROQ_API_KEY="your_groq_api_key_here"
```

macOS / Linux session:

```bash
export GROQ_API_KEY="your_groq_api_key_here"
```

### 6. Launch the app

```bash
streamlit run app.py
```

Open the Streamlit URL shown in the terminal, paste in a code sample, choose a language, and run the review.

## Production Deployment Engineering

This application is packaged to run cleanly in containerized environments and managed hosting platforms such as Hugging Face Spaces or Streamlit Cloud. The deployment model is intentionally simple: the app is a single Streamlit entry point with all runtime dependencies captured in `requirements.txt`, which makes image builds and platform bootstrapping straightforward.

### Deployment characteristics

- Stateless runtime: no local persistence is required.
- Externalized secrets: API secrets are injected through environment variables instead of being committed to source control.
- Portable dependency manifest: `requirements.txt` is sufficient for reproducible installs.
- Predictable startup path: `streamlit run app.py` is the only application entrypoint.

### Secure secret handling

The Groq API key should be supplied through environment variable injection in production:

- Hugging Face Spaces secrets or variables
- Streamlit Cloud secrets management
- Docker environment variables
- Cloud runtime config or secret manager bindings

Never hardcode the API key into the source tree. The application is already designed to read `GROQ_API_KEY` from the environment, which makes it compatible with secure deployment pipelines and ephemeral runtime platforms.

### Container and cloud readiness

Because the app is self-contained and function-based, it can be containerized without changes to business logic. A production deployment can simply:

1. Install Python dependencies.
2. Inject `GROQ_API_KEY` at runtime.
3. Launch `streamlit run app.py`.

This keeps the deployment surface small, reduces operational drift, and preserves the fast iteration loop that is useful for prototype-to-production evolution.

## Project Notes

- `app.py` contains the full frontend, orchestration layer, schema model, and Groq integration.
- `requirements.txt` pins the runtime dependencies used by the app.
- The architecture is intentionally minimal today, but the review logic can be lifted into a FastAPI service later if the product needs an API-first deployment model.

## Sample Workflow

1. Paste a code snippet.
2. Select the target language.
3. Click **Run Smart Review**.
4. Review the readability and maintainability scores.
5. Inspect the top critical flaws.
6. Use the refactored snippet as a starting point for human review or direct remediation.

## Operational Goal

The purpose of this system is not to replace engineering judgment. It is to act as a fast, structured, automated gate that reduces noise before humans spend time on a review. The output should be sharp, deterministic, and optimized for developer decision-making.