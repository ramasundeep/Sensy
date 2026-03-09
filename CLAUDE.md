# CLAUDE.md — Sensy

AI assistant reference for working in this repository.

## Project Overview

**Sensy** is an AI/ML-based change detection system for multispectral satellite imagery. The project processes satellite data (sourced via a Google Earth API integration) and stores imagery artifacts in AWS S3.

Current state: early-stage / proof-of-concept. The repository contains a single Python script and minimal documentation.

---

## Repository Structure

```
Sensy/
├── CLAUDE.md         # This file
├── README.md         # Project description (minimal)
└── RasterPull        # Python script: fetch satellite imagery → upload to S3
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3 |
| HTTP client | `requests` |
| Cloud storage | AWS S3 via `boto3` |
| Data source | Google Earth API (URL TBD) |

No formal package manager config exists yet (`requirements.txt`, `pyproject.toml`, etc.).

---

## Key File: `RasterPull`

A procedural Python script that:
1. Calls a Google Earth API endpoint to retrieve a list of available satellite imagery.
2. Downloads each image by URL.
3. Uploads each image to the S3 bucket `my-satellite-imagery` using the image's `id` field as the S3 key.

### Known Issues in the Current Script

| Line | Issue | Description |
|---|---|---|
| 5 | Syntax error | `// Google Earth api` is a C-style comment; Python requires `#` |
| 5 | Placeholder URL | `"https://earth"` is incomplete — real endpoint must be provided |
| 8 | Hardcoded config | `bucket_name` is hardcoded; should come from environment variables |
| — | No error handling | HTTP failures, S3 errors, and missing response fields are unhandled |
| — | No credential strategy | AWS credentials assumed to be ambient (env vars, IAM role, etc.) |
| — | No logging | `print` used for output; a proper logger should be introduced |

---

## Development Conventions

### Python Style
- Follow [PEP 8](https://peps.python.org/pep-0008/) for all Python code.
- Use `snake_case` for variables, functions, and modules.
- Use `#` for all Python comments (never `//`).
- Prefer f-strings over `%`-formatting or `.format()`.

### Configuration
- Never hardcode secrets, credentials, or environment-specific values.
- Read all configurable values from environment variables.
- Provide a `.env.example` file documenting every required variable.

### Dependency Management
- Add a `requirements.txt` (or `pyproject.toml`) before introducing any new dependency.
- Pin dependency versions for reproducibility.

### Error Handling
- All HTTP requests should check response status (`.raise_for_status()` or explicit status checks).
- S3 operations should catch `botocore.exceptions.ClientError`.
- Use Python's `logging` module — avoid bare `print` statements in production code.

### Testing
- Place tests under a `tests/` directory.
- Name test files `test_<module>.py`.
- Use `pytest` as the test runner.
- Aim for unit tests on all new functions; mock external services (HTTP, S3) in tests.

---

## Environment Variables

The following environment variables are expected (none are currently wired up in code — this documents the intended contract):

| Variable | Description |
|---|---|
| `GOOGLE_EARTH_API_URL` | Full URL for the Google Earth imagery API endpoint |
| `AWS_S3_BUCKET` | Target S3 bucket name for storing satellite imagery |
| `AWS_ACCESS_KEY_ID` | AWS access key (or use IAM role / instance profile) |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key (or use IAM role / instance profile) |
| `AWS_DEFAULT_REGION` | AWS region for the S3 bucket |

---

## Git Workflow

- **Main branch**: `main`
- **Feature branches**: `claude/<description>-<session-id>` for AI-assisted work; otherwise use descriptive names like `feat/<topic>` or `fix/<topic>`.
- Write clear, descriptive commit messages in the imperative mood (e.g., `Add error handling to RasterPull`).
- Keep commits focused — one logical change per commit.
- Do not commit secrets, credentials, or `.env` files.

---

## Planned / Missing Infrastructure

The following are absent and should be added as the project matures:

- [ ] `requirements.txt` or `pyproject.toml` with pinned dependencies
- [ ] `.env.example` documenting required environment variables
- [ ] `.gitignore` (exclude `__pycache__`, `.env`, `*.pyc`, etc.)
- [ ] `tests/` directory with a `pytest` suite
- [ ] CI/CD pipeline (e.g., GitHub Actions) for linting and tests
- [ ] Dockerfile or containerization strategy
- [ ] Expanded README with setup and usage instructions

---

## Running the Script (Current State)

> **Note**: The script has a syntax error and an incomplete API URL. Do not run it as-is.

Once fixed, the expected setup is:

```bash
# Install dependencies
pip install requests boto3

# Configure AWS credentials (one of):
# - Set AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY env vars
# - Use an IAM role / instance profile
# - Run `aws configure`

# Run the script
python RasterPull
```

---

## Notes for AI Assistants

- The project is in early / scaffolding state — prioritize correctness and simplicity over premature abstraction.
- Fix the syntax error on line 5 of `RasterPull` before any other changes.
- Replace hardcoded values with environment variable lookups before adding features.
- Do not introduce new dependencies without adding them to a requirements file.
- When writing new Python code, ensure it is compatible with Python 3.8+.
