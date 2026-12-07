> **Archived fork snapshot.** This repository is retained for historical reference and is not the active Classinus Backend source. See the canonical repository: [https://github.com/granink/classinus-backend](https://github.com/granink/classinus-backend).

# Classinus: Backend

[English version] · [Français](README.fr.md)

The backend for **[Classinus](https://classinus.com)**. This repository exposes the FastAPI API used by the frontend and hosts Classinus AI engines, tools, document processing, and MCP services.

The frontend is maintained separately: [classinus-frontend](https://github.com/granink/classinus-frontend).

[Français](README.fr.md)

## Hackathon: Vultr Agent Rush ("Blast Radius Zero")

Classinus agents can run code and drive a real web browser. To keep the blast radius at zero, every one of those actions happens inside a sealed box on a **Vultr server**: whatever the model does, or whatever a malicious page tries, it cannot reach a real secret, the internal network, or any site the person did not approve.

### Vultr services used

| Vultr service | What it does here |
|---|---|
| **Cloud Compute** (instance `classinus-vultr`, Frankfurt, 4 vCPU / 8 GB, Ubuntu 24.04) | Control center. Runs the sealed-box service ([`boites_service`](boites_service/README.md)) and the Classinus backend, deployed with **Coolify** (Vultr marketplace app). |
| **Serverless Inference** (OpenAI-compatible API) | The agent's LLM calls: DeepSeek, GLM, Qwen, Nemotron and Muse models, selected in the chat model picker. |
| **Firewall group** | Attached to the server to restrict who can reach the sandbox service port. |

### How a request flows

```
Person -> Classinus (the AI itself) -> backend API -> Vultr Serverless Inference (model decides which tool to call)
                                   |
                                   v
                    sandbox service on the Vultr server
                                  |
              one box per conversation (Docker): terminal + Chromium/Playwright
                                  |
                         egress proxy (allow-list, ports 80/443 only)
```

### Containment (what is enforced on every box)

- One Docker container per conversation, non-root user, all Linux capabilities dropped, `no-new-privileges`, read-only filesystem.
- Memory, swap, CPU, process count and disk limits; every command is killed after its time limit.
- **No secret inside the box**: no Classinus key, no Vultr key. The box only knows its proxy address.
- The box network is internal: no route to the Internet. The only way out is the proxy, domain by domain, ports 80 and 443, public addresses only (no internal network, no link-local range).
- Destroying a box deletes its container and its volume; idle boxes are paused automatically.

Details and the full table: [`boites_service/README.md`](boites_service/README.md).

### Human approval and the allow-list

- The agent is told which sites are reachable (the list is part of the tool description) and asks for access **before** trying any other site.
- A request for a new site shows a confirmation card ("Access to site ..."). The person must confirm; there is no "always allow" for it. Dangerous or malformed domains are refused, and the number of extra domains per conversation is capped.
- In the browser, the final action (sending a form, paying, deleting, publishing) also needs the person's approval before it runs.
- The browser returns screenshots to the vision model so it can check what it sees; failed or empty pages send no image.

### Try it (demo scenario)

1. Ask the agent: "Open wikipedia.org in the browser." Wikipedia is not on the allow-list, so the agent asks for access and you see the confirmation card.
2. Approve: the page opens and the agent describes the screenshot.
3. Ask it to fill and send a form: the agent fills it, then waits for your approval before the final submit. Refuse, and nothing is sent.

### Configuration

| Variable | Purpose |
|---|---|
| `VULTR_INFERENCE_API_KEY` | Vultr Serverless Inference key |
| `VULTR_INFERENCE_BASE_URL` | Optional override of the inference address |
| `EXECUTION_CODE_FOURNISSEUR=docker` | Use the Vultr sandboxes instead of the previous provider |
| `BOITES_URL`, `BOITES_TOKEN` | Address and token of the sandbox service on the Vultr server |

### Known limits

- Files in a box live in memory (tmpfs): restarting the Vultr server erases workspaces.
- The previous sandbox provider (E2B) stays available through configuration so production never depends on a single switch; if Vultr inference refuses a call (credit, quota, key), the call falls back to the usual route for 10 minutes.

## Responsibilities

- Application API and authentication.
- AI conversations, provider selection, and tool calls.
- Document search and RAG over indexed content and libraries.
- Account, history, file, notes, behavior, and skill management.
- OAuth connections and integrations with external services.
- Internal MCP services and public MCP servers.
- Media features, notifications, voice, and the live channel.
- Bambara voice page: the `page_bambara` client keeps only search, visual generation and memory tools, adds spoken-Bambara instructions, and forces the lowest reasoning effort (`core/outils_page_bambara.py`).

## Technical architecture

FastAPI · Python · Supabase (Auth, PostgreSQL, and storage) · MCP · AI providers · file and rendering services.

The API entry point is `api/main.py`. HTTP routes are organized in `api/`, while business logic and engines are mainly in `core/`.

## Run locally

Requirements: Python, pip, and a Supabase project configured for the target environment.

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables, then start the API:

```bash
uvicorn api.main:app --reload --port 8000
```

Health check: [http://localhost:8000/health](http://localhost:8000/health).

## Configuration

The basic service relies in particular on:

| Variable | Purpose |
|---|---|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SECRET` | Supabase server secret; keep it on the backend only |
| `GROQ_API_KEY` | AI provider used by the main chat path |
| `GOOGLE_API_KEY` | Gemini and content embeddings |

Additional variables enable providers, connectors, notifications, and specialized services. The operational list is maintained in [docs/deployment/RAILWAY_DEPLOY.md](docs/deployment/RAILWAY_DEPLOY.md). Never publish secret values in this repository.

## Documentation

Full documentation index: [English](docs/README.md) · [Français](docs/README.fr.md).


| Guide | What it covers |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) · [Français](docs/ARCHITECTURE.fr.md) | API, engines, and service organization |
| [API](docs/API.md) · [Français](docs/API.fr.md) | Functional domains and routes |
| [AI and RAG](docs/IA_ET_RAG.md) · [Français](docs/IA_ET_RAG.fr.md) | Providers, orchestration, embeddings, and document search |
| [MCP and connectors](docs/MCP_ET_CONNECTEURS.md) · [Français](docs/MCP_ET_CONNECTEURS.fr.md) | MCP servers, OAuth, and integrations |
| [Data and security](docs/DONNEES_ET_SECURITE.md) · [Français](docs/DONNEES_ET_SECURITE.fr.md) | Supabase, migrations, authentication, and secrets |
| [Development](docs/DEVELOPPEMENT.md) · [Français](docs/DEVELOPPEMENT.fr.md) | Local environment, commands, and tests |
| [Deployment](docs/DEPLOIEMENT.md) · [Français](docs/DEPLOIEMENT.fr.md) | Railpack, Railway, and related services |
| [Technical code map](docs/CARTOGRAPHIE_TECHNIQUE.md) · [Français](docs/CARTOGRAPHIE_TECHNIQUE.fr.md) | Where to find code by feature |
| [Railway deployment checklist](docs/deployment/RAILWAY_DEPLOY.md) · [Français](docs/deployment/RAILWAY_DEPLOY.fr.md) | Environment variables and operational setup |

## Related repositories

- **Frontend:** [granink/classinus-frontend](https://github.com/granink/classinus-frontend)
- **Backend, this repository:** [granink/classinus-backend](https://github.com/granink/classinus-backend)

## Place in the Classinus ecosystem

State on 7 December 2026. All repositories listed here are under `github.com/granink`. Some code and workflows still use the former owner name `petitboura`; GitHub redirects those addresses to `granink` (checked on 7 December 2026). Only what is written in the repositories is stated here: where a role or a link is not documented, the table says so.

**This repository:** Historical fork of `classinus-backend`. Its current use is not documented.

| Repository | Role | Links with the others |
|---|---|---|
| `classinus-frontend` | The Classinus interface (Next.js 14, React 18, TypeScript). The same code base is used for the website, the Android and iOS apps (Capacitor) and the Windows app (Electron). | Calls `classinus-backend` (variable `NEXT_PUBLIC_API_URL`) and Supabase. Its workflow `ota.yml` publishes the Android over-the-air updates in `classinus-updates` on each push to `main`. Its workflow `publier-pc.yml` publishes the Windows installers in `classinus-updates-pc` when a `pc-vX.Y.Z` tag is pushed, and fetches `class-tech` to embed the phone relay in the installer. |
| `classinus-backend` | The FastAPI API behind Classinus: AI engines, tools, document processing and MCP services. It also contains the sealed-box service (`boites_service`) used for code execution and the browser tool. | Used by `classinus-frontend`, by `maame-frontend` and by `thonny-classinus`. The Thonny-specific instructions given to the AI live here, in `core/consignes_thonny.txt`. |
| `classinus-mobile` | Historical reference: the original native Android (Kotlin) and iOS (Swift) projects. Most capabilities were migrated to Capacitor plugins in `classinus-frontend` (status recorded on 26 August 2026). The code does not prove that a feature is deployed today. | Its capabilities now live mostly in `classinus-frontend`. |
| `classinus-updates` | Serves the over-the-air updates of the Android app: a `latest.json` file and one `bundle.zip` release per version. It contains no source code. | Filled automatically by the workflow `ota.yml` of `classinus-frontend`. Independent from `classinus-updates-pc`. Nothing is edited by hand here. |
| `classinus-updates-pc` | Hosts the Windows installers of the Classinus PC app (`Classinus-Setup-X.Y.Z.exe`) and the description files read by electron-updater. It contains no source code. | Filled automatically by the workflow `publier-pc.yml` of `classinus-frontend`. Independent from `classinus-updates`. Nothing is edited by hand here. |
| `thonny-classinus` | A Thonny plugin that adds a Classinus panel to the right of the editor, so a student can ask Classinus about their code and errors. | Talks to the Classinus server (`CLASSINUS_BACKEND_URL`) and to the sign-in service (`CLASSINUS_SUPABASE_URL`). The server adds the Thonny instructions itself (`core/consignes_thonny.txt` in `classinus-backend`). |
| `class-tech` | Intelligent technical diagnostics, starting with phones and then PCs, powered by an AI model. Its README states that the repository is under construction. | The workflow `publier-pc.yml` of `classinus-frontend` fetches this repository and runs its `relais/construire_exe.py` script to embed the phone relay in the Windows installer. Its other links with Classinus are not documented yet. |
| `maame-frontend` | Maame, a voice assistant in Bambara (installable web app) served at maame.classinus.com. It was split from `classinus-frontend` on 6 December 2026. | Uses `classinus-backend` and the Supabase project of Classinus. Its chat components are copies of those of `classinus-frontend`, so a fix made there does not arrive here by itself. |
| classinus-docs (private) | Private repository for the internal documentation of Classinus: work registers, session notes, archived originals and the migration inventory. Not readable by the public. | Receives the internal documents moved out of the repositories above. |
| classinus-update (without the final s) | A fork of `classinus-updates`. Its role is not documented. | Unknown. |
| the four `-ancien-fork` repositories | Forks of `classinus-backend`, `classinus-frontend`, `classinus-updates` and `thonny-classinus`, described in the migration inventory as historical snapshots. Their current use is not documented. | Unknown. |

