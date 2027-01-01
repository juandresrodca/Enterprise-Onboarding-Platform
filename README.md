# Enterprise Identity Onboarding Automation

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Stand up an end-to-end Active Directory / Entra ID onboarding pipeline in an
afternoon (validate, preview, provision, audit and roll back a new hire)
against a fictional tenant, with no directory required.**
→ [Start the lab](docs/lab.md)

A web platform for onboarding one or many users into **Active Directory /
Microsoft Entra ID** environments (hybrid, Exchange Online, Microsoft 365),
with validation, preview/approval, live execution progress and a full audit
trail. Its production provider drives PowerShell 7 against real directories;
that layer passes its contract tests but has not yet been run against a real
domain controller
([#3](https://github.com/juandresrodca/Enterprise-Onboarding-Platform/issues/3)).

## The main flow

![One onboarding in the demo: fill in a new hire, validate, read the plan, approve, watch the job run, then find it in the audit log](docs/assets/onboarding-demo.gif)

One onboarding from form to audit trail, recorded in demo mode against the
fictional Northwind tenant. Clone, bulk import and offboarding go through the
same validate, preview and approve steps.

## Architecture

```
Astro + Tailwind + TypeScript          FastAPI (async, Pydantic)        PowerShell 7+
┌────────────────────────┐   REST    ┌──────────────────────────┐   JSON   ┌──────────────────────┐
│  Dashboard · Create    │ ───────►  │  Auth (Entra ID / RBAC)  │ ───────► │  ActiveDirectory     │
│  Bulk · Clone · Logs   │  ◄─SSE──  │  Validation · Preview    │  stdin/  │  Microsoft.Graph     │
│  Settings              │           │  Job queue · Audit       │  stdout  │  ExchangeOnlineMgmt  │
└────────────────────────┘           └──────────────────────────┘          └──────────────────────┘
                                                 │
                                     IdentityProvider interface
                                     ├── PowerShellProvider (production: AD / Entra ID)
                                     └── MockProvider      (demo mode: seeded fantasy tenant)
```

## Feature highlights

- **Create 1–50 users** with dynamically generated forms covering the full
  attribute set (identity, organization, contact, address, groups, licenses,
  mailboxes, password policy, home folder, roaming profile, logon script)
- **Copy existing user (clone)**: pick a template employee and copy OU,
  organization, manager, address, groups(security/distribution/M365),
  licenses, shared mailboxes, proxy-address patterns, extension attributes,
  home folder and logon script. Identity attributes (SID, GUID, password,
  username, email, employee ID, display name, personal data) are **never**
  copied; the administrator chooses which families to copy.
- **Offboard users**: disable one or many departing employees: revoke
  licenses, remove group memberships (distribution lists optionally kept for
  handover continuity), convert the mailbox to shared with optional manager
  access grant, randomize the password, and optionally relocate to a
  disabled-users OU. Same preview-and-approve gate and live progress as
  onboarding.
- **Bulk import** from CSV, Excel (.xlsx) or JSON with automatic header
  mapping for common HR-system exports.
- **Validation engine**: duplicate usernames/UPNs/emails (batch + directory),
  invalid OU/manager/group, license availability, password policy, naming
  convention, required fields, with automatic `first.last` identity
  derivation and collision suffixes.
- **Preview & approve**: a faithful execution plan of every action, per user.
  Nothing runs without explicit approval.
- **Live execution**: queued job engine with progress bar, streaming logs
  (Server-Sent Events), per-user results and one-time display of generated
  passwords (never persisted).
- **Audit**: who/what/when/where for every side effect, queryable and
  exportable as CSV, JSON or PDF.
- **Security**: Microsoft Entra ID sign-in (OIDC + app roles) or demo-local
  accounts, 4-tier RBAC (Helpdesk / HR / Administrator / Global Admin),
  httpOnly JWT session cookies with timeout, CSRF double-submit protection,
  login lockout, PBKDF2 password hashing, secrets via environment/stdin only.
  The shipped defaults are demo defaults. [SECURITY.md](SECURITY.md) lists the
  four to change before this touches a real directory.

## Quickstart (demo mode, no AD required)

The demo ships a seeded fantasy tenant (**Northwind Dynamics**: 23 users,
19 groups, 5 license SKUs, OU tree, shared mailboxes) behind the same
provider interface used in production.

```bash
# Backend (Python 3.11+)
cd backend
python -m venv .venv

# Call the environment's own interpreter by path: no activation, every platform
VPY="$PWD/.venv/bin/python"
[ -x "$PWD/.venv/Scripts/python.exe" ] && VPY="$PWD/.venv/Scripts/python.exe"

"$VPY" -m pip install -r requirements-dev.txt
"$VPY" -m uvicorn app.main:app --port 8000

# Frontend (Node 22.23.4+), second terminal
cd frontend
npm install
npm run dev                                           # http://localhost:4321
```

> [!NOTE]
> **Why the `VPY` line instead of `activate`?** Run as a command rather than with
> `source`, the activate script executes in a child process and its environment
> changes vanish when that process exits, so the next `pip install` goes to
> whichever `python` is first on `PATH`, which on a machine defaulting to 3.9 is
> the wrong one, silently
> ([#14](https://github.com/juandresrodca/Enterprise-Onboarding-Platform/issues/14)).
> Calling the interpreter by path cannot go wrong that way and needs no per-shell
> variant. In PowerShell, activate with `.venv\Scripts\Activate.ps1` if you prefer
> an activated shell; `.venv\Scripts\python.exe -m pip …` works there too.
> [`docs/lab.md`](docs/lab.md) uses the same convention throughout.

> [!IMPORTANT]
> **If the live demo sends you back to the login screen**, the browser dropped the
> session cookie: the Pages frontend and the Render API are on different origins,
> so it is a third-party cookie. It fails in Chrome Incognito, in Safari, and
> wherever third-party cookies are switched off. A normal Chrome, Edge or Firefox
> window works, as does `docker compose up` locally. Full explanation, the
> per-browser matrix and the three possible fixes:
> [docs/demo-login.md](docs/demo-login.md). The proper fix is open as
> [issue #1](https://github.com/juandresrodca/Enterprise-Onboarding-Platform/issues/1)
> if you want to take it.



https://github.com/user-attachments/assets/9fd2102b-c6e1-4bf6-a911-94c18cc95191


**Demo accounts** (password `Demo!Pass123`):

| Username   | Role          | Can do |
|------------|---------------|--------|
| `gadmin`   | Global Admin  | everything, incl. settings & policy |
| `admin`    | Administrator | create, bulk, clone, exports |
| `hr`       | HR            | create, bulk import |
| `helpdesk` | Helpdesk      | read-only (dashboard, users, logs) |

Try it: sign in as `gadmin` → **Create users** → onboard *John Doe* into
Finance → watch the live job → then **Clone user** with *John Smith* as the
template → then **Offboard users** to deactivate someone and hand off their
mailbox.

## Tests

```bash
cd backend
VPY="$PWD/.venv/bin/python"
[ -x "$PWD/.venv/Scripts/python.exe" ] && VPY="$PWD/.venv/Scripts/python.exe"
"$VPY" -m pytest                                     # API/unit/integration tests
powershell -File powershell/tests/Invoke-SmokeTest.ps1 # module contract smoke test
Invoke-Pester powershell/tests                         # Pester 5 suite
```

## Repository layout

```
enterprise-onboarding/
├── frontend/        Astro 7 + Tailwind 4 + TypeScript SPA-style pages
├── backend/         FastAPI app (api/ services/ models/ core/) + pytest suite
├── powershell/      OnboardingCommon module + production scripts + tests
├── docker/          Dockerfiles + nginx config; docker-compose.yml at root
├── docs/            Architecture, setup, operations and API reference; see Documentation below
└── logs/            Structured JSONL logs (backend + PowerShell)
```

## Documentation

| Document | Contents |
|---|---|
| [docs/lab.md](docs/lab.md) | The afternoon lab: stand up the stack, onboard a user, roll it back, reset the tenant; every command copy-pasteable, with measured timings |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System design, diagrams, provider abstraction, job engine, security model |
| [docs/IMPLEMENTATION-PLAN.md](docs/IMPLEMENTATION-PLAN.md) | The phased build: what shipped in each of the eight phases and how each one was verified, plus the roadmap of anticipated integrations and the attach point each would use |
| [docs/INSTALLATION.md](docs/INSTALLATION.md) | Local setup, demo mode, prerequisites |
| [docs/DEVELOPER-GUIDE.md](docs/DEVELOPER-GUIDE.md) | Code layout, the principles in force, common tasks, naming and commit conventions, how to run the tests |
| [docs/ADMINISTRATOR-GUIDE.md](docs/ADMINISTRATOR-GUIDE.md) | Using every feature, roles, bulk template reference |
| [docs/API.md](docs/API.md) | REST endpoints, permissions, payloads |
| [docs/api-pagination.md](docs/api-pagination.md) | Why `GET /api/users` cannot copy the audit-log pagination, and the cursor contract proposed instead |
| [docs/POWERSHELL.md](docs/POWERSHELL.md) | Script contract, per-script reference, AD attribute conventions |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Production topology, Entra app registration, HTTPS, hardening |
| [docs/demo-login.md](docs/demo-login.md) | Why the Pages demo login bounces in some browsers, what to do about it, and the three fixes |
| [SECURITY.md](SECURITY.md) | Reporting a vulnerability, which demo defaults to change before production, least-privilege service accounts |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each release, and the open issues shaping the next one |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Demo-mode setup, which issues are good entry points, what a pull request should show, and the rule about never committing directory data |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Contributor Covenant 2.1: the standards participation is held to, how to report a problem, and what follows a report |

## License

[MIT](LICENSE) (c) 2026 Juan Andres Rodriguez.

You may run, modify and deploy this platform inside your own organisation,
including commercially, provided the copyright notice and licence text travel
with it. It is provided as is and with no warranty. Read the licence before
you point it at a production directory.

### Data note

All names, companies and identifiers in the demo dataset are fictional. The
seeded Northwind Dynamics tenant exists only in `MockProvider`; nothing in this
repository contains, or has ever contained, data from a real directory.
