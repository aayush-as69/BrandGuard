<div align="center">

<img src="assets/brandguard-logo.svg" width="104" alt="BrandGuard shield logo">

# BrandGuard

### Brand consistency, grounded in evidence.

**Catch brand mistakes before they go live.**

An explainable brand-governance workspace that checks content against approved guidelines and facts, traces every finding to its source, and keeps people in control of the final approval.

<p>
  <a href="https://github.com/aayush-as69/BrandGuard/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/aayush-as69/BrandGuard/ci.yml?branch=main&style=for-the-badge&label=CI" alt="CI status"></a>
  <img src="https://img.shields.io/badge/Python-3.11%20%E2%80%93%203.13-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python versions">
  <img src="https://img.shields.io/badge/Flask-3.x-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/SQLite-single%20file-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
  <a href="docs/README.md"><img src="https://img.shields.io/badge/Docs-available-6366F1?style=for-the-badge" alt="Documentation"></a>
</p>

<a href="#why-brandguard">Why BrandGuard</a> ·
<a href="#capabilities">Capabilities</a> ·
<a href="#quick-start">Quick start</a> ·
<a href="#deployment">Deploy</a> ·
<a href="#documentation">Documentation</a> ·
<a href="#architecture">Architecture</a>

</div>

---

## Table of contents

- [Why BrandGuard](#why-brandguard)
- [Capabilities](#capabilities)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Optional AI provider](#optional-ai-provider)
- [Demo walkthrough](#demo-walkthrough)
- [API overview](#api-overview)
- [Testing and CI](#testing-and-ci)
- [Deployment](#deployment)
- [Operations scripts](#operations-scripts)
- [Project structure](#project-structure)
- [Documentation](#documentation)
- [Security and privacy notes](#security-and-privacy-notes)
- [Known limitations](#known-limitations)
- [Contributing](#contributing)
- [Project context](#project-context)

## Why BrandGuard

Brand reviews often depend on scattered documents, memory, and subjective feedback. BrandGuard gives teams one review path with traceable evidence and clear ownership.

| Challenge | BrandGuard approach |
|---|---|
| Guidelines are spread across files | Import and manage a searchable knowledge base |
| Brand checks are hard to explain | Every finding points to a rule, approved fact, and source quote |
| AI can make unsupported claims | AI findings are verified against source text and rule evidence |
| Suggestions can change meaning | People accept, edit, or dismiss suggestions; nothing is auto-applied |
| Approval is difficult to audit | Version history, comments, decisions, and audit records stay together |
| Some facts are restricted | Role-based access and source-aware redaction protect confidential guidance |

## Capabilities

### Evidence-based content review
- Deterministic checks run first for glossary terms, tone rules, prices, dates, claims, image alt text, colour contrast, and measured image palette and logo use.
- Findings include the matched text, source, severity, and confidence.
- Claim checks distinguish supported claims, contradictions, and statements without an approved source.
- Suggested edits are presented as diffs. Authors can accept, edit, or dismiss them.
- Checked rewrites (minimal, balanced, full) are re-validated by the rules engine, keep facts identical and apply only on click.
- Image files are measured from real pixels: brand palette share, logo presence, size and clear space, and text contrast.

### A controlled review workflow
- Creator, manager, reviewer, and administrator roles, plus external agency writers.
- Comments, content versions, review decisions, and an audit trail.
- Approval is enforced by the server: every finding must be decided, and an approver cannot approve their own work.
- Approved content is locked against further edits.

### Knowledge base and access controls
- Import guidelines from PDF, DOCX, TXT, and Markdown.
- Manage approved facts, glossary terms, assets, and access levels.
- Public, internal, confidential, and restricted source visibility.
- External agency users cannot browse the knowledge base; restricted source details and suggested fixes are redacted.

### Optional AI tone and messaging review
- The AI judge is optional and can be disabled.
- It receives the content under review and only the relevant retrieved guideline rules.
- Email addresses, links, money amounts, phone numbers, and handles are masked by default.
- AI output must cite a real rule quote and an exact content span. Invalid output is discarded.
- AI findings are labelled, capped at medium confidence, and never applied automatically.

### Quality and learning loop (admin)
- A labelled benchmark (`seed/benchmark.json`) gives precision and recall per rule on the Quality page.
- Suggestions built from real decisions and the benchmark (retire a term, allow an acronym, add a rule note) can be applied in one click, are versioned, re-run the benchmark before and after, and can be undone.

### Operations and accessibility
- Printable approval records with cited sources and audit history.
- Guideline insights for managers, reviewers, and admins.
- A public landing page and a separate sign-in page (`/login`) for real accounts.
- A separate **Try demo** path can prefill the configured demo credentials; demo role switching happens inside the demo session, from the account menu, without another email/password login.
- A compact header: signed in, one account menu holds Change password, Two-step sign-in, Sign out and (on demo accounts) the role switch. Password and two-step changes use in-page dialogs, not browser pop-ups.
- Optional two-step sign-in (TOTP) and proxy-based single sign-on.
- Guided demo tour, keyboard support, responsive layouts, and contrast checks.
- Health endpoint, structured JSON logs with request IDs, AI request telemetry, admin operational metrics, migrations, backup/restore tooling, Docker support, and CI checks.

### What changed in Round 3

- **Checked rewrites.** Each finding offers minimal, balanced and full rewrite options (span, sentence or paragraph). Every option is re-checked: no new rule violation, the flagged problem is gone, facts (prices, dates, numbers) are identical and structure is kept. A word diff is shown and nothing is applied until you click. AI wording is used only on masked text and only when asked for.
- **Measured image checks.** Uploading an image file reads real pixels (Pillow and numpy): palette share outside the brand colours (G-08), logo presence, width and clear space (G-09), and text contrast against the background actually around the text (G-06). Try the two sample banners in the new-review form. Limits: the logo is found by its shape in the brand inks, so a heavily altered or recoloured logo may not be found; the text colour must be supplied or estimated.
- **Quality page and learning loop (admin).** See above and [Quality](docs/QUALITY.md).

An existing deployed database needs a knowledge-base re-import (or "Load demo knowledge base") to get rules G-08/G-09 and the new settings.

## Tech stack

| Area | Technology |
|---|---|
| Language | Python 3.11–3.13 (Docker image: Python 3.12) |
| Web framework | Flask 3, served by Gunicorn in production |
| Data | SQLite (WAL mode) with built-in migrations; Pydantic 2 models |
| Document import | `pypdf`, `python-docx` |
| Image checks | Pillow, numpy |
| Security | `cryptography` (encrypted authenticator secrets and backups), scrypt password hashing |
| AI (optional) | Anthropic Messages API or any OpenAI-compatible endpoint, via `requests` |
| Frontend | Static HTML, CSS and plain JavaScript modules in `static/` |
| Testing | pytest, Playwright (browser tests), `pip-audit` |

## Architecture

<div align="center">
  <img src="assets/brandguard-flow.svg" alt="BrandGuard review pipeline: content is parsed, checked against deterministic rules and retrieved guidance, optionally reviewed by an AI judge, verified, and passed to human approval." width="100%">
</div>

The review pipeline keeps deterministic checks and evidence verification authoritative:

```text
Submitted content
      |
      v
Parse text and attached assets
      |
      v
Deterministic rules ------ Knowledge base retrieval
      |                              |
      +--------------+---------------+
                     v
              Optional AI judge
                     |
                     v
           Verify rule quote and span
                     |
                     v
               Store findings
                     |
                     v
          Human review and decision
                     |
                     v
          Manager / reviewer approval
                     |
                     v
          Versioned approval record
```

With a real AI provider the tone check runs in an in-process background pool: the author sees rule findings at once and
the page refreshes when the AI finishes (`BRANDGUARD_AI_ASYNC=0` makes it synchronous).

### Main design decisions

| Decision | Reason |
|---|---|
| Rules first, AI second | Deterministic checks remain fast and explainable |
| One validated finding model | Findings require source evidence, severity, and confidence |
| Verified AI output | Fabricated rules, quotes, or text spans are discarded |
| Human approval | Suggestions never publish content or replace reviewer decisions |
| Server-side permissions | Access and approval rules are enforced beyond the interface |
| Source-aware redaction | Users cannot infer restricted values through findings or suggested fixes |
| SQLite for the current deployment shape | Simple operation and backup for a single-instance team deployment |

## Quick start

### Requirements
- Python 3.11–3.13
- pip
- Optional: Node.js, to run the JavaScript syntax check
- Optional: Playwright and Chromium for browser tests
- Optional: an API key for the AI tone and messaging judge

### 1. Clone and install

```bash
git clone https://github.com/aayush-as69/BrandGuard.git
cd BrandGuard
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install development dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements-dev.txt
```

### 2. Start the application

```bash
python run.py
```

Open **http://127.0.0.1:5000** (`HOST` and `PORT` override the defaults).

With no environment variables set, BrandGuard runs in development mode with built-in demo identities and a SQLite
file (`brandguard.db`) in the repository root. Start the guided tour from the **Tour** button, or load the synthetic
Brewline Coffee knowledge base from the Knowledge base tab.

### 3. Production-like configuration (optional)

The app reads its configuration from environment variables; it does not load a `.env` file by itself. Copy the
template, edit it, and export it before starting:

```bash
cp .env.example .env          # Windows PowerShell: Copy-Item .env.example .env
# edit .env: set a long, unique BRANDGUARD_SECRET, the first admin account and BRANDGUARD_DB
set -a; . ./.env; set +a      # macOS / Linux
python run.py
```

Never commit the real `.env` file or share production credentials. See the [environment template](.env.example) and
the [deployment guide](docs/DEPLOYMENT.md).

For a seeded, account-based demo deployment, set `BRANDGUARD_SEED_DEMO=1` and `BRANDGUARD_DEMO_PASSWORD`; the landing
page then exposes **Try demo**, which opens the real sign-in screen with the demo credentials prefilled. After the demo
sign-in, use **Switch demo role** in the account menu to move between demo roles without signing in again.

### 4. Run the tests

```bash
python -m pytest -q
```

Browser tests in `tests/e2e` skip when Playwright and Chromium are not installed. See [Testing](docs/TESTING.md) for
the full test and manual verification guide.

## Configuration

All configuration is through environment variables. [`.env.example`](.env.example) is the annotated template.

| Variable | Purpose | Default |
|---|---|---|
| `BRANDGUARD_ENV` | `production` requires a configured secret, defaults to real accounts and sets secure cookies; any other value (for example `staging`) behaves like development | development |
| `BRANDGUARD_AUTH` | `accounts` or `demo` | `accounts` in production, otherwise `demo` |
| `BRANDGUARD_SECRET` | Session signing key; required in production | auto-generated beside the database |
| `BRANDGUARD_DATA_KEY` | Encrypts authenticator secrets | derived from `BRANDGUARD_SECRET` |
| `BRANDGUARD_ADMIN_EMAIL`, `BRANDGUARD_ADMIN_PASSWORD` | Create the first admin on start when none exists (10+ character password); remove afterwards | — |
| `BRANDGUARD_PASSCODE`, `BRANDGUARD_ADMIN_PASSCODE` | Demo-auth passcodes (required for demo auth in production) | — |
| `BRANDGUARD_DB` | SQLite database path | `brandguard.db` in the repository root (`/data/brandguard.db` in Docker) |
| `BRANDGUARD_TRUSTED_PROXIES` | Number of reverse proxies in front of the app (`0` if reachable directly) | `0` (`1` in Docker and on Render) |
| `BRANDGUARD_ALLOWED_ORIGINS` | Extra origins allowed to make state-changing requests | — |
| `BRANDGUARD_SSO_EMAIL_HEADER`, `BRANDGUARD_SSO_SECRET` | Proxy-based single sign-on (secret must be 16+ characters) | — |
| `ANTHROPIC_API_KEY` | Enables the AI judge with Anthropic | — |
| `BRANDGUARD_LLM_BASE_URL`, `BRANDGUARD_LLM_API_KEY` | Enables the AI judge with an OpenAI-compatible provider (takes precedence over Anthropic) | — |
| `BRANDGUARD_MODEL` | Model name (required for OpenAI-compatible providers) | `claude-sonnet-5-5` for Anthropic |
| `BRANDGUARD_LLM_REASONING` | `none`, `low`, `medium`, `high`, or `omit` | `none` |
| `BRANDGUARD_LLM_MAX_TOKENS` | Output token limit, up to 32000 | `4000` |
| `BRANDGUARD_LLM` | `off` forces rules-only reviews | `on` |
| `BRANDGUARD_AI_TIMEOUT` | Seconds a review waits for the AI before finishing with rules only | `20` |
| `BRANDGUARD_AI_ASYNC` | `0` runs the AI check synchronously | `1` |
| `BRANDGUARD_AI_REDACT` | `off` disables masking of emails, links, amounts, phone numbers and handles | `on` |
| `BRANDGUARD_AI_LOG` | `metadata` or `full` AI request logging | `metadata` |
| `BRANDGUARD_AI_RETENTION_DAYS` | Days AI request records are kept (`0` keeps nothing) | `30` |
| `BRANDGUARD_AI_RATE_LIMIT` | AI-provider requests one signed-in user can trigger in 5 minutes (`0` = no cap) | `30` |
| `BRANDGUARD_LOG_JSON` | `1` = one JSON access-log line per request, never any content | off (`1` in Docker) |
| `BRANDGUARD_SEED_DEMO` | `1` loads the Brewline demo knowledge base into an empty workspace on start | — |
| `BRANDGUARD_DEMO_PASSWORD` | With seeding on, creates the four synthetic demo accounts and one sample draft. Demo sites only | — |
| `BRANDGUARD_BACKUP_KEY` | Fernet key used by `scripts/backup.py` to encrypt backups | — |
| `HOST`, `PORT` | Development server bind address (`run.py`); `PORT` is also used by the Docker image | `127.0.0.1`, `5000` (`8000` in Docker) |

## Optional AI provider

The deterministic review works without an AI key. To enable the optional tone and messaging judge, configure one of
the supported providers.

**Anthropic**

```bash
export ANTHROPIC_API_KEY="your-api-key"
```

**OpenAI-compatible provider**

```bash
export BRANDGUARD_LLM_BASE_URL=https://your-provider.example/v1
export BRANDGUARD_LLM_API_KEY=your-api-key
export BRANDGUARD_MODEL=your-model-name
```

**BharatCode** (OpenAI-compatible; the Render blueprint's default): base URL `https://bharatcode.ai/api/model/v1`,
model `qwen-3.8-27b`, key from your BharatCode account. Output limits include reasoning, so these settings matter:

| Variable | Default | Note |
|---|---|---|
| `BRANDGUARD_LLM_REASONING` | `none` (blueprint: `medium`) | `none`, `low`, `medium`, `high`, or `omit` to send nothing |
| `BRANDGUARD_LLM_MAX_TOKENS` | `4000` (blueprint: `8000`) | Up to 32000. Raise it when reasoning is on |
| `BRANDGUARD_AI_TIMEOUT` | `20` (blueprint: `60`) | Seconds a review waits for the AI before finishing with rules only |

An answer cut off by the token limit is discarded, not used and not retried. If both `BRANDGUARD_LLM_BASE_URL` and
`ANTHROPIC_API_KEY` are set, the OpenAI-compatible provider is used. Keep API keys in environment variables or your
deployment platform's secret manager. Do not put credentials in source files, screenshots, or issue reports.

The AI judge only runs when it is enabled for a review. Authors see an AI-use notice and can opt out for an individual
review. See [AI privacy](docs/PRIVACY.md) for exactly what is sent, masked, logged, and retained. To check a live
provider end to end with synthetic data, run `python scripts/check_live_ai.py`.

## Demo walkthrough

The included demo uses **Brewline Coffee**, a fictional brand. All seeded content is synthetic.

1. Select **Try demo** on the landing page when demo seeding is enabled.
2. Sign in once with the prefilled demo credentials.
3. Open the account menu (your name, top right) and use **Switch demo role** to explore Manager, Reviewer, Creator and Agency writer without another login. The real admin signs in separately.
4. Open **Knowledge base** and select *Load Brewline demo knowledge base* if the seeded workspace is empty.
5. Open **New**, load the demo email, and select **Review now**.
6. Inspect the source-backed findings. Accept or edit a suggestion, or dismiss it with a reason.
7. Submit the content for approval.
8. Switch to the required manager or reviewer demo role and complete the approval flow.

## API overview

The browser UI talks to a JSON API served by the same Flask app (`brandguard/app.py`). All state-changing requests
are origin-checked; everything except the endpoints marked public needs a signed-in session.

| Area | Endpoints |
|---|---|
| Health and pages (public) | `GET /healthz`, `GET /`, `GET /login`, `GET /api/config` |
| Sign-in and account | `POST /api/login`, `POST /api/logout`, `GET /api/me`, `POST /api/password`, `POST /api/sso/login`, `POST /api/mfa/setup`, `POST /api/mfa/enable`, `POST /api/mfa/disable`, `POST /api/demo/switch-role` |
| Users (admin) | `GET /api/users`, `POST /api/users`, `PATCH /api/users/<id>` |
| Knowledge base | `GET /api/kb`, `PATCH`/`DELETE /api/kb/<kind>/<key>`, `POST /api/kb/import`, `POST /api/kb/seed`, `GET /api/search` |
| Content and review | `GET`/`POST /api/content`, `GET /api/content/<id>`, `POST /api/content/<id>/revise`, `POST /api/content/<id>/review`, `POST /api/content/<id>/comments`, `GET /api/demo` |
| Findings | `POST /api/findings/<id>/decide`, `POST /api/findings/<id>/rewrites` |
| Approval | `POST /api/content/<id>/submit`, `POST /api/content/<id>/approve`, `POST /api/content/<id>/request-changes`, `GET /api/content/<id>/record` |
| Images | `POST /api/image/analyze`, `GET /api/image/sample/<name>` |
| Insights and quality | `GET /api/insights`, `GET /api/quality`, `POST /api/benchmark/run`, `POST /api/learning/apply`, `POST /api/learning/undo` |
| Operations | `GET /api/ops/metrics`, `GET /api/llm-log` |

`GET /api/users` lists users without sign-in only in local demo auth; see [Security](docs/SECURITY.md).

## Testing and CI

```bash
python -m pytest -q                       # everything automated; browser tests skip without Chromium
python -m pytest -q tests/e2e             # browser tests (needs: pip install playwright && python -m playwright install chromium)
python -m pytest -q -m live               # live AI provider tests, synthetic data only (needs ANTHROPIC_API_KEY)
for f in static/js/*.js; do node --check "$f"; done
```

GitHub Actions:

- [`ci.yml`](.github/workflows/ci.yml) — on pushes to `main` and pull requests: the pytest suite on Python 3.11, 3.12
  and 3.13 plus the JavaScript syntax check; browser tests (`tests/e2e`) with Playwright Chromium; and `pip-audit`
  against `requirements.txt`.
- [`live-ai.yml`](.github/workflows/live-ai.yml) — manual: runs the `live` tests with the repository's
  `ANTHROPIC_API_KEY` secret.
- [`dependabot.yml`](.github/dependabot.yml) keeps dependencies up to date.

After every deploy, run the smoke test through the public URL:

```bash
python scripts/smoke_test.py https://your-host --email you@example.com --password '...'
```

## Deployment

### Render (free-tier demo)

[`render.yaml`](render.yaml) is a **free-tier demo blueprint**: Docker, no persistent disk, so the database resets
whenever the service restarts or sleeps. For real content, use a paid instance with a disk (see
[Deployment](docs/DEPLOYMENT.md)).

1. In Render choose **New → Blueprint** and select this repository.
2. Fill in the secret values it asks for (below) and apply. The first build takes a few minutes.
3. Open `/healthz` (should say OK), then **Sign in**.

| Variable | Purpose |
|---|---|
| `BRANDGUARD_ADMIN_EMAIL`, `BRANDGUARD_ADMIN_PASSWORD` | First admin account. The password needs 10+ characters. Created only when no admin exists yet |
| `BRANDGUARD_SECRET` | Session signing key (generated by the blueprint) |
| `BRANDGUARD_SEED_DEMO=1` | Load the Brewline demo knowledge base into an empty workspace on start (set by the blueprint) |
| `BRANDGUARD_DEMO_PASSWORD` | With seeding on, creates the four synthetic demo accounts and one sample draft. The landing-page **Try demo** button uses this configured credential pair. Demo sites only |
| `BRANDGUARD_LLM_API_KEY` | Key for the optional AI check (see [Optional AI provider](#optional-ai-provider)) |
| `BRANDGUARD_AI_RATE_LIMIT` | Most AI-provider requests one signed-in user can trigger in 5 minutes (default 30; `0` = no cap) |

The blueprint also sets `BRANDGUARD_ENV=production`, `BRANDGUARD_AUTH=accounts`, `BRANDGUARD_TRUSTED_PROXIES=1` and the
BharatCode AI settings, and uses `/healthz` as the health check. It does not set `autoDeploy`, so Render's default
applies.

**Signing in.** Visitors see a landing page; **Sign in** opens `/login`. Use the admin email and password above, or a
demo account when seeding is on. After a wipe on the free tier, the admin account and (if enabled) the demo data are
recreated on the next start.

### Docker

```bash
docker build -t brandguard .
docker run -p 8000:8000 -v bg-data:/data --env-file .env brandguard
```

The image runs Gunicorn on `$PORT` (default 8000) with `WEB_CONCURRENCY` workers (default 2) as a non-root user, keeps
the database on the `/data` volume and has a `/healthz` health check. Proxy settings, migrations, monitoring, SSO,
backups and a production checklist are in [Deployment](docs/DEPLOYMENT.md).

## Operations scripts

| Script | Purpose |
|---|---|
| `scripts/smoke_test.py <base-url> --email … --password …` | Post-deploy checks: health, HTTPS/HSTS, headers, CSP, cross-site refusal, real sign-in and sign-out |
| `scripts/backup.py backup <db> <out>` / `restore <in> <db>` | Consistent, optionally encrypted backup (`BRANDGUARD_BACKUP_KEY`) and verified restore |
| `scripts/delete_content.py <db> <content-id> <reason> <actor>` | Delete one piece of content and everything attached to it |
| `scripts/check_live_ai.py` | End-to-end check of the configured AI provider with synthetic content |
| `scripts/make_brand_assets.py` | Regenerate the sample brand assets and banners in `seed/` |

## Project structure

```text
BrandGuard/
├── brandguard/          # Flask app, review engine, workflow, retrieval, AI, imaging, and data layer
├── static/              # index.html, js/ modules, CSS, print support and printable record styles
├── seed/                # Synthetic Brewline Coffee demo knowledge base, benchmark and sample images
├── docs/                # Deployment, testing, quality, privacy, and security guides
├── scripts/             # Backup, restore, deletion, smoke test, live AI check, asset generation
├── tests/               # Unit, integration and security tests; tests/e2e for browser tests
├── assets/              # BrandGuard logo and architecture diagram
├── .github/             # CI and live-AI workflows, Dependabot, issue templates
├── Dockerfile           # Production image (Gunicorn)
├── render.yaml          # Render free-tier demo blueprint
├── run.py               # Local development entry point and WSGI app
├── requirements.txt     # Runtime dependencies (constraints.txt pins versions for Docker)
└── requirements-dev.txt # Runtime and test dependencies
```

## Documentation

| Guide | Description |
|---|---|
| [Documentation index](docs/README.md) | Overview and checklist before using real brand data |
| [Deployment](docs/DEPLOYMENT.md) | Local and production setup, proxy configuration, health checks, migrations, monitoring, backups, and restore |
| [Testing](docs/TESTING.md) | Automated tests, live-provider tests, deployment smoke test, accessibility checks, and restore drill |
| [Quality](docs/QUALITY.md) | Checked rewrites, measured image checks, the benchmark and the learning loop |
| [Security](docs/SECURITY.md) | Accounts, sessions, roles, source access, request safety, uploads, and known security boundaries |
| [Privacy](docs/PRIVACY.md) | Data storage, AI disclosure, masking, request logs, retention, and deletion |
| [Screenshots](docs/screenshots/README.md) | Which application screenshots to capture and how |
| [Contributing](CONTRIBUTING.md) | Local setup, checks before a pull request, contribution guidelines |
| [Environment template](.env.example) | Available configuration variables and safe defaults |

There are no application screenshots in the repository yet; [docs/screenshots/README.md](docs/screenshots/README.md)
lists the recommended captures. Use synthetic demo content only.

## Security and privacy notes

BrandGuard makes its security boundaries visible; this does not mean every deployment is automatically production-ready.

- Production mode requires real accounts and a configured secret.
- Passwords are hashed; sessions are signed and can be revoked through account changes.
- Cross-site state-changing requests are rejected, and the UI is served with a restrictive Content Security Policy.
- The database is not encrypted by the application. Use encrypted storage and protect backups.
- Two-step sign-in and proxy-based SSO are available but optional.
- The current data model serves one organisation per database; tenant isolation is not implemented.
- The AI masking layer covers common identifiers and contact patterns, not every possible secret or unreleased project name.
- The demo password is handed to every visitor of a seeded demo site; never enable demo seeding where real content lives.

Read the complete [Security](docs/SECURITY.md), [Privacy](docs/PRIVACY.md), and [Deployment](docs/DEPLOYMENT.md) guides before using real brand or customer data.

## Known limitations

- The current deployment model is a single organisation and SQLite database. Heavy concurrent writes or multiple application instances call for a PostgreSQL-backed deployment.
- AI checks use an in-process background thread rather than an external job queue.
- TOTP and proxy-based SSO are optional rather than mandatory.
- The application does not encrypt the live database at the application layer.
- Sentence and claim extraction is English-oriented and may miss unusual phrasing.
- Rule-based rewrites are conservative; an isolated finding without AI may have only one distinct option.
- Image checks measure pixels (palette, logo shape, clear space, contrast). Logo detection is shape matching and can miss an altered logo; there is no vision model to identify what a picture shows.
- The benchmark is small and synthetic; its figures show direction, not production accuracy.
- BrandGuard supports review workflows; it is not legal advice or a substitute for a brand owner's final judgement.

## Contributing

Before opening a pull request:

1. Install development dependencies with `pip install -r requirements-dev.txt`.
2. Run `python -m pytest -q`.
3. Check JavaScript syntax: `for f in static/js/*.js; do node --check "$f"; done`.
4. Keep demo fixtures synthetic and do not add secrets, customer material, or unapproved brand assets.
5. Update the relevant documentation when behavior, configuration, or security boundaries change.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guidelines.

## Project context

Built for **CodeTitan Hackathon · Team STARTEND · Round 2: The Build**.

The project was developed by **Aayush Singh**. AI tools assisted with planning and implementation; the code and project decisions were reviewed by the author. BrandGuard's optional AI judge is a separate product feature and its findings are explicitly labelled.

---

<div align="center">

<img src="assets/brandguard-mark.svg" width="38" alt="BrandGuard mark">

**BrandGuard — clear evidence. Human decisions. Consistent brands.**

[Repository](https://github.com/aayush-as69/BrandGuard) · [Issues](https://github.com/aayush-as69/BrandGuard/issues)

</div>
