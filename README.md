# OpsAcademy: Interactive DevOps & Cloud Engineering Learning Platform

Learn DevOps by doing it. OpsAcademy gives each learner a real Linux shell in the browser, checks their lab work automatically inside that sandbox, and has an AI mentor that looks at what they actually typed and created before giving a hint.

Every unit has three modes:

1. **Learn**: theory with diagrams and concept-check quizzes.
2. **Practice**: a step-by-step lab in a live sandbox, verified by running checks inside it.
3. **Prepare**: spaced-repetition flashcards and a mock interview scored against a rubric.

---

## Table of Contents
- [What it does](#what-it-does)
- [Screenshots & Demo](#screenshots--demo)
- [System Architecture](#system-architecture)
- [How a hint is produced](#how-a-hint-is-produced)
- [Measured numbers](#measured-numbers)
- [Sandbox security](#sandbox-security)
- [Course catalogue](#course-catalogue)
- [Technology stack](#technology-stack)
- [Running it](#running-it)
- [Production EC2 Deployment](#production-ec2-deployment)
- [Tests and checks](#tests-and-checks)
- [Deploying](#deploying)
- [Limitations](#limitations)
- [License & Authorship](#license--authorship)

---

## What it does

- **Live terminal.** xterm.js in the browser, streamed over WebSocket to a per-learner sandbox. Sandboxes are pre-warmed so starting a lab does not wait for a container to boot.
- **Two sandbox engines behind one interface.** Docker containers for real isolation, or a local PTY shell for development.
- **Auto-verified labs.** 89 lab steps across 19 units. Each step has a check that runs inside the learner's sandbox; the check itself never reaches the browser.
- **A mentor that reads the sandbox.** Hints come in three tiers (nudge, diagnostic, syntax). The diagnostic tier names the files that are missing and the typo in the last command, because the gateway sends the hub the real file tree and command history.
- **Progress that is earned.** XP, streaks, per-unit progress and "focus areas" (units where checks failed or hints were needed) are recorded on the server from verified work.
- **Spaced repetition and mock interviews.** Flashcards are scheduled with SM-2. Written interview answers are scored against each question's key points, with the missed points listed.
- **Verifiable certificates.** Issued only for a unit completed through sandbox checks, signed with HMAC-SHA256, and checkable by anyone at `/verify/<certificate id>`.
- **Typing that stays instant on a slow link.** When the round trip to the sandbox is slow, typed characters are shown at once and corrected by the server's echo; the screen always ends up exactly as the server sent it. A dropped connection reconnects to the same sandbox.
- **Simulated Docker, Kubernetes and AWS labs.** The sandbox has no network and no container runtime, so these labs run against small simulators that say what they are; see [Measured numbers](#lab-content-npm-run-labsaudit-docker-sandbox).
- **Accounts that hold up.** Sign-in is Supabase Auth only. A visitor starts as an anonymous guest and keeps their progress on sign-up; password reset and email confirmation are Supabase's emails; an optional public profile page; a lab of the day with a small XP bonus.
- **Works on a phone.** The lab switches between instructions and terminal on narrow screens.
- **Operations built in.** Prometheus metrics, a Grafana dashboard, alert rules, liveness and readiness probes, structured logs, graceful shutdown.
- **Scales past one server.** Student sessions live in Postgres, not in one process, so any number of gateway instances can serve them. Sandboxes run on *lab nodes*: small agents that are the only processes holding the Docker socket, found by heartbeat and filled least-loaded first. Terminals connect with single-use tickets and are routed to the node that owns the session ([ADR 0005](docs/adr/0005-lab-nodes-session-registry-terminal-routing.md), [runbook](docs/runbooks/lab-nodes.md)).
- **Theory and Lab Studio.** Lessons and interview practice are the theory side; labs live in Lab Studio (`/lab`). A switch in the top bar moves between them.
- **Lab IDs.** A platform admin issues IDs such as `srm-cse-0001` with passwords that are shown once (CSV download), and can reset or disable them. Students use the Lab login tab; no email is needed.
- **Lab access policy.** `LAB_POLICY=open` (default) lets anyone signed in start a lab; `accounts` requires a Lab ID and queues students when seats are full; `slots` also requires an assigned time slot.
- **Lab time slots and queue.** College staff set weekly patterns in the college's time zone with blackout dates, generate a semester of slots, adjust who attends and offer makeup slots. Waiting students see their position and an estimated wait. The lab page counts down to the end of a slot.
- **Admin dashboard.** `/admin` has three tabs: **Overview** (running sandboxes, warm pool, accounts, service health, stop a sandbox), **Lab accounts**, and **Capacity and funnel** (lab servers needed per day from the slot plan, and where students drop off entering a lab). Only a platform admin can use it (role in the database; first admin via `PLATFORM_ADMIN_EMAILS` or `npm run grant-role`).
- **Colleges and roles.** Roles (student, trainer, placement officer, college admin, platform admin) come from the database, never the token. A college admin imports a roster from CSV (dry run first); invites turn into memberships when the confirmed email signs in. Every `/api/colleges/:id/*` route is limited to that college's members, and admin actions are written to an append-only audit log.

---

## Screenshots & Demo

Taken from a local run with made-up accounts and PTY sandboxes.

**Landing page**

![Landing page](docs/images/landing.png)

**Dashboard**

![Learner dashboard with XP, lab of the day and the course library](docs/images/dashboard.png)

**Practice lab**

![Lab page with verified steps, the terminal and the system inspector](docs/images/web-terminal.png)

**Admin dashboard: overview and Lab accounts**

![Admin overview with sandbox, account and service numbers](docs/images/admin-overview.png)

![Admin Lab accounts tab](docs/images/admin-lab-accounts.png)

---

## System Architecture

```mermaid
graph TB
    subgraph Client["Client Tier (React 19 SPA)"]
        UI["React 19 SPA (Vite + Nginx)"]
        TERM["xterm.js (Local Echo Predictor)"]
    end

    subgraph Ingress["Edge Ingress (Caddy / Auto-TLS)"]
        CADDY["Caddy Reverse Proxy (Ports 80 & 443)<br/>Let's Encrypt TLS + WebSocket Stream Handler"]
    end

    subgraph Gateway["API Gateway (Node.js 22 / Express)"]
        AUTH["Auth & Security (Supabase token check, Roles, Rate Limits, Helmet)"]
        LAB["Lab Access (Policy, Time Slots, Queue)"]
        MGR["Sandbox Manager (Lifecycle, Reconciliation, Limits, Reaper)"]
        POOL["Pre-Warmed Sandbox Pool (Standby Containers)"]
        GUARD["Terminal Tripwire (Command Guard)"]
        REPO["Repository layer (async): users, progress, certificates, sessions"]
        STREAM["SSE / Stream Relay"]
        METRICS["/metrics (Prometheus Exporter)"]
    end

    subgraph Worker["Worker (separate process)"]
        JOBS["Pruning, Leaderboard refresh, Lab queue admission"]
    end

    subgraph Supa["Supabase"]
        SAUTH["Supabase Auth (JWKS-verified access tokens)"]
        SPG[("Postgres: versioned SQL migrations, RLS on every table")]
    end

    subgraph Engines["Sandbox Engines"]
        DOCKER["Docker Engine (Isolated Containers, Network: none)"]
        SIMS["Simulated CLIs (Docker, K8s, AWS)"]
        PTY["PTY Engine (Local Shell, Development)"]
        NODE["Lab Nodes (remote agents holding the Docker socket)"]
    end

    subgraph Hub["AI Hub (Python 3.11 / Flask / Gunicorn)"]
        A0["Abuse & Injection Scanner"]
        A1["Lab Assessor & Diagnostician"]
        A15["Container Filesystem Inspector"]
        A2["Hybrid Retriever (BM25 + TF-IDF + Dense Embeddings)"]
        CACHE["In-Memory LRU Hint Cache"]
        A3["AI Mentor (Rules + Claude / Groq LLMs)"]
        A4["Interview Scorer (Rubric + Semantic Judge)"]
    end

    subgraph Monitoring["Observability & Cloud"]
        PROM["Prometheus + Alertmanager"]
        GRAF["Grafana Dashboards"]
        LLM_EXT["LLM Providers (Anthropic Claude / Groq)"]
    end

    Client -->|"HTTPS + WSS"| CADDY
    CADDY -->|"HTTP /assets, /*"| UI
    CADDY -->|"/api/terminal (WSS)"| Gateway
    CADDY -->|"/api/* (REST)"| Gateway
    UI -.->|"sign-in (Supabase JS)"| SAUTH
    AUTH -.->|"verify JWT locally via JWKS"| SAUTH
    REPO -->|"pg pool (transaction pooler)"| SPG
    JOBS -->|"advisory-locked jobs"| SPG
    MIGRATE["migrate (one-shot, before each deploy)"] -->|"direct connection"| SPG
    MGR --> POOL
    POOL --> DOCKER
    DOCKER --> SIMS
    POOL --> PTY
    MGR -->|"SANDBOX_MODE=remote"| NODE
    LAB --> REPO
    Gateway -->|"Internal Network (REST + SSE)"| Hub
    A3 -.-> LLM_EXT
    METRICS -.-> PROM
    PROM --> GRAF

    style Client fill:#0f172a,stroke:#0284c7,color:#f8fafc
    style Ingress fill:#0f172a,stroke:#38bdf8,color:#f8fafc
    style Gateway fill:#0f172a,stroke:#6366f1,color:#f8fafc
    style Hub fill:#0f172a,stroke:#d97706,color:#f8fafc
    style Worker fill:#0f172a,stroke:#a78bfa,color:#f8fafc
    style Supa fill:#0f172a,stroke:#3ecf8e,color:#f8fafc
    style Engines fill:#0f172a,stroke:#059669,color:#f8fafc
    style Monitoring fill:#0f172a,stroke:#10b981,color:#f8fafc
```

Supabase Auth signs users in (anonymous guests included); the gateway issues no tokens of its own. It verifies the Supabase access token on each request, and the browser's refresh token is kept in an HttpOnly cookie ([ADR 0003](docs/adr/0003-single-identity-supabase-auth.md)). Each sandbox, terminal connection and hint request is tied to that one identity. All learner data lives in Postgres (Supabase); session records are persisted there too. A normal restart or redeploy of a gateway that runs its own sandboxes ends the running labs. With lab nodes (`SANDBOX_MODE=remote`) they stay up through a gateway restart; after a crash, containers that are still alive and within their time limits are re-attached. The schema is plain SQL migrations (`supabase/migrations/`) applied by a small runner with checksums and an advisory lock; every table has row-level security with the browser roles locked out (proved in CI). See [ADR 0001](docs/adr/0001-postgres-schema-and-migrations.md).

---

## How a hint is produced

```mermaid
sequenceDiagram
    autonumber
    actor Student
    participant Web as React client
    participant API as Gateway
    participant Sbx as Sandbox
    participant AI as AI Hub

    Student->>Web: "verify keeps failing"
    Web->>API: POST /api/agent/hint (step, session)
    API->>API: Which tier has this student unlocked for this step?
    API->>Sbx: List files, read recorded command history
    API->>AI: question + step + history + file tree + tier
    AI->>AI: Assessor: typo? error message? tools not used yet?
    AI->>AI: Inspector: which paths the check needs are missing?
    AI->>AI: Retriever: relevant course notes
    AI->>AI: Mentor writes the hint, then the leak guard checks it
    AI-->>API: hint + diagnostics
    API-->>Web: "Your sandbox does not have webapp/public yet."
```

A student cannot jump to the strongest hint: each request unlocks one more tier for that step, and the number of hints used feeds the "focus areas" on the dashboard. If the hub is down, the gateway answers from the step's own instructions and says so.

The mentor works without any LLM. Setting `ANTHROPIC_API_KEY` (Claude) or `GROQ_API_KEY` (Groq) on the hub switches hint writing to the LLM backend; the rule-based hint remains the fallback when the call fails, is refused, or gives too much away for the tier.

The chat window receives the hint while it is being written (`POST /api/agent/hint/stream`, one JSON event per line, passed through the gateway). Streaming does not weaken the leak guard: the hub holds text back until the end of a sentence, and the whole hint so far must pass the guard before that sentence is released. If the model gives too much away, fails or stops early, the client is told to discard what it showed and gets the rule-based hint instead. If streaming is not available at all, the client falls back to the plain request above.

---

## Measured numbers

Everything here was measured by a script in this repository, on an Apple-silicon MacBook with Docker Desktop, over localhost. There is no network latency in these figures, and they will differ on other machines. Rerun the scripts to get your own.

### Page weight (`npm run build` in `client/`)

Each page is loaded on demand, so the terminal and diagram libraries are only downloaded by the pages that use them.

| What the browser downloads | Minified | Gzipped |
| :--- | ---: | ---: |
| App shell, needed by every page (React, router, API client, navbar) | 297 kB | 98 kB |
| Landing page | 112 kB | 34 kB |
| Dashboard | 26 kB | 9 kB |
| Lesson page (the diagram library is fetched only if the lesson has a diagram) | 15 kB | 5 kB |
| Practice lab (includes xterm.js) | 374 kB | 97 kB |
| All styles | 144 kB | 28 kB |

Before pages were split, every visitor downloaded one 902 kB script (264 kB gzipped) whichever page they opened.

### Sandbox and terminal (`server/scripts/benchmark.js`, 15 sandboxes)

| What the learner waits for | Docker mode | PTY mode |
| :--- | :--- | :--- |
| Start a sandbox, pool hit | p50 2.1 ms, p95 3.7 ms | p50 2.4 ms, p95 3.6 ms |
| Start a sandbox, cold (pool off) | p50 164 ms, p95 662 ms | p50 3.3 ms, p95 4.7 ms |
| Connect until the shell prints | p50 52 ms, p95 67 ms | p50 2.8 ms, p95 10 ms |
| Keystroke until its echo | p50 0.4 ms, p95 1.3 ms | p50 0.2 ms, p95 0.4 ms |

The pool is what removes the container cold start: 164 ms down to 2 ms at the median.

### AI hub (`ai-hub/evals/run_eval.py`)

| Measure | Result |
| :--- | :--- |
| Hints that give away more than their tier allows | 0 of 2,403 (every step, every tier, three sandbox states) |
| Stuck-student scenarios handled as expected | 36 of 36 |
| Hostile commands blocked by the rules | 31 of 31, including base64-wrapped ones |
| Course commands wrongly blocked | 0 of 350 |
| Anomaly model: held-out course commands flagged | 1.7% |
| Anomaly model: hostile commands no rule covers | 3 of 10 flagged |
| Interview scorer (rules): model answer / half of it / off-topic | 92 / 64 / 6 out of 100, in that order for all 45 questions |

Retrieval, on 53 labelled questions with no unit hint given, using the lexical rankers (BM25 + character n-grams):

| Measure | Result |
| :--- | ---: |
| Right unit ranked first | 84.9% |
| Right unit in the top 3 | 96.2% |
| Right section ranked first | 54.9% |
| Right section in the top 3 | 78.4% |
| Time to produce a hint (rule-based, uncached) | p50 1.3 ms |
| Hub memory | about 125 MB (about 580 MB in a container with the embedding ranker) |

An optional embedding ranker, a small local model (`all-MiniLM-L6-v2` through ONNX, no API key), can be added with `pip install -r ai-hub/requirements-semantic.txt`, and the hub's Docker image includes it. Its scores have not been re-measured since the lessons were expanded, so none are quoted here. The Render blueprint turns it off because the free plan does not have the memory.

Interview answers phrased differently from the rubric (`evals/interview_paraphrases.json`: 12 questions, each with a correct answer in other words and a confident answer that is wrong):

| Scorer | Correct, reworded | Confident and wrong | Correct scores higher |
| :--- | ---: | ---: | ---: |
| Rules (word matching), the default | 21 / 100 | 13 / 100 | 11 of 12 pairs |
| Sentence embeddings, tried and **not shipped** | similarity 0.55 | similarity 0.53 | 7 of 12 pairs |
| LLM judge (when the hub has an API key) | not measured | not measured | not measured |

The rules never pass a wrong answer, but they also fail every correct answer that avoids the rubric's wording. Embeddings were the obvious fix and the measurement rules them out: they score a wrong answer about the right topic almost as close to the model answer as a correct one, so they would give marks for mistakes. Judging correctness needs a language model, so with an LLM configured the hub asks it which rubric points the answer conveys and which statements are wrong, and computes the score from that verdict. `python evals/run_eval.py --llm` fills in the last row; it has not been run because this machine has no API key.

How to read these: the scenarios, retrieval questions and paraphrases were written alongside the code, so they are a regression suite, not an independent benchmark. The anomaly model is weak, which is why it only flags and never blocks. The LLM paths (mentor and answer judge) have unit tests with a stub client but have not been scored against a live model.

### Under load (`server/scripts/loadtest.js`, 25 students for 60 seconds)

Each simulated student starts a sandbox, types at about 8 characters a second, runs commands, verifies a lab step, asks for a hint, and keeps the page's background polling going. 25 is the gateway's default limit on sandboxes.

| What a student waits for | PTY sandboxes (p50 / p95 / p99) | Docker sandboxes (p50 / p95 / p99) |
| :--- | ---: | ---: |
| Keystroke to echo | 1.4 / 2 / 5 ms | 2.1 / 10 / 32 ms |
| Enter to command output | 2.6 / 9 / 19 ms | 2.5 / 12 / 27 ms |
| Verify a lab step | 7 / 13 / 40 ms | 49 / 77 / 111 ms |
| Mentor hint (rule-based) | 49 / 111 / 111 ms | 65 / 98 / 140 ms |
| Inspector refresh | 50 / 62 / 118 ms | 59 / 124 / 339 ms |
| Start a sandbox | 3.5 / 7 / 9 ms | 3.8 / 19 / 288 ms |

Both runs: about 10,000 keystrokes, 300 commands and 830 HTTP requests, 0 errors, 0 sandboxes left behind. The gateway used 6% (PTY) and 10% (Docker) of one CPU core and 75 to 90 MB of memory.

An earlier Docker run was much worse at the tail (inspector refresh p95 10.5 s, keystroke p99 1 s). Two things changed before the run above: the inspector now gathers its snapshot with one command per poll instead of three, and a Docker image build that was running in the background had finished. The two were not measured separately, so do not read the improvement as coming from the code change alone.

How to read these: everything is on one laptop over localhost, so there is no network latency, and the load generator shares the CPU with the gateway and the sandboxes. It shows the gateway is not the bottleneck at its own limit of 25. It says nothing about more than 25 students, a small cloud instance, or hours of use.

### Lab content (`npm run labs:audit`, Docker sandbox)

| | Steps |
| :--- | :--- |
| Can be done in the sandbox, with a check that fails until the work is done | 89 of 89 |
| Need a tool the sandbox does not have | 0 |
| Have a check that already passes on an empty sandbox | 0 |

The sandbox has no network and cannot run a container runtime, a cluster or a cloud account. So the Docker, Kubernetes and AWS labs run against **simulators** (`sandbox-image/bin/docker`, `kubectl`, `aws`): small Python programs that keep state per student, print output shaped like the real tools, and say they are simulators in `docker info`, `kubectl cluster-info` and `aws --version`. `docker run -d -p $WEB_PORT:80 nginx` starts a real local web server, so `curl localhost:$WEB_PORT` answers. Every sandbox has `$WEB_PORT`, `$APP_PORT` and `$SITE_PORT` set: 8080, 9090 and 8000 in a container, and a private block of ports per shell in PTY mode, where all shells share one machine. The networking lab uses loopback only. Each rewritten check is tested both ways, failing on an empty sandbox and passing after the tasks are done, on macOS and inside the hardened container (`python -m pytest sandbox-image/tests`).

---

## Sandbox security

In Docker mode each learner gets a container that runs as an unprivileged user with every capability dropped, a read-only root filesystem, no network, and caps on memory (256 MB), CPU (0.5), processes (128) and disk (64 MB of tmpfs). `server/scripts/docker-check.js` tries to break each of these from inside a real container (24 checks) and runs in CI.

Sandboxes are bound to the identity that started them: the terminal WebSocket is refused before upgrade unless the token owns the session, and every REST route answers 404 for someone else's sandbox. A reaper destroys sandboxes after 15 idle minutes or 30 minutes in total.

A tripwire at the terminal blocks fork bombs, `rm -rf /`, miners, reverse shells and escape attempts, and ends the session after three strikes. It is a courtesy and an audit trail, not the boundary: the container limits are.

**PTY mode has no isolation.** It is a shell as the gateway's own user and is meant for local development.

The full list of attacks, controls, how each is checked, and the gaps that remain is in [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md).

---

## Course catalogue

19 units, 89 lab steps. Each unit has Learn, Practice and Prepare content.

| Unit | Level | Lab steps |
| :--- | :--- | :--- |
| Linux Fundamentals | beginner | 7 |
| Git & GitHub Workflow | beginner | 6 |
| Advanced Shell & Bash Automation | beginner | 6 |
| Networking Fundamentals | beginner | 4 |
| Docker Fundamentals | intermediate | 6 |
| CI/CD Pipelines | intermediate | 3 |
| Cloud Computing (AWS) | intermediate | 3 |
| Terraform & Infrastructure as Code | intermediate | 5 |
| Python for Cloud & DevOps Automation | intermediate | 5 |
| DevSecOps & Cloud Security | intermediate | 6 |
| Kubernetes Orchestration | advanced | 6 |
| Monitoring & Observability | advanced | 5 |
| System Design & Scalability | advanced | 5 |
| GitOps & Progressive Delivery (ArgoCD) | advanced | 5 |
| SRE Incident Response & Chaos Engineering | advanced | 4 |
| Cloud-Native Container & Linux Kernel Hardening | advanced | 4 |
| Digital Forensics & Incident Response | advanced | 3 |
| Enterprise Endpoint Security: EPP, EDR & XDR | advanced | 3 |
| Enterprise DevOps case study: GitOps, CI/CD & K8s post-mortem | advanced | 3 |

Units are plain JSON under `server/data/units/`. Adding one needs no code: see [docs/LAB_AUTHORING.md](docs/LAB_AUTHORING.md).

---

## Technology stack

- **Frontend**: React 19, Vite, xterm.js, React Router, plain CSS
- **API gateway**: Node.js 22, Express, `ws`, `node-pty`, `dockerode`, `jsonwebtoken` (verifying Supabase tokens), helmet, express-rate-limit, pino, prom-client
- **AI hub**: Python 3.11, Flask, gunicorn, scikit-learn (TF-IDF, Isolation Forest), a small BM25 implementation, optional sentence embeddings (fastembed, ONNX), optional Anthropic SDK
- **Storage**: Postgres (Supabase) through an async repository layer (a Postgres implementation and an in-memory one sharing one contract test suite), versioned SQL migrations, a background worker for housekeeping, Supabase Auth for sign-in. Without `DATABASE_URL` the gateway keeps data in memory (development only; production refuses to start without it).
- **Testing**: Jest and supertest (572 tests, 19 of which need Postgres and are skipped without it; CI also runs the suite against real Postgres), Node's test runner for the client (34), pytest (346 for the AI hub, 97 for the lab simulators), an end-to-end script that plays a learner over HTTP and WebSocket (57 checks), and Playwright browser tests (128 checks, including typing on a slow connection and a phone-sized screen)
- **Operations**: Docker Compose, Kubernetes manifests, Prometheus, Grafana, GitHub Actions

There is no MongoDB, vector database or agent framework in this project. Retrieval is lexical with an optional embedding ranker held in memory, and the "agents" are plain Python classes called in order.

---

## Running it

### Local development (PTY sandboxes)

Three terminals. Node 22 and Python 3.10 or newer.

```bash
# 1. AI hub (port 5005)
cd ai-hub
pip install -r requirements.txt
python app.py

# 2. Sign-in stand-in for Supabase Auth (port 54321), so no real project is needed
cd server
npm install
npm run auth                # leave it running

# 3. API gateway (port 4000), in another terminal
cd server
cp .env.example .env        # then uncomment the three local SUPABASE_ lines
npm run dev

# 4. Client (port 5173)
cd client
npm install
npm run dev
```

Open `http://localhost:5173`. In this mode the "sandbox" is a shell on your own machine in a scratch folder.

### Full stack with Docker sandboxes

```bash
export AI_HUB_TOKEN=$(openssl rand -hex 24)
docker compose build
docker compose up -d
# with Prometheus (:9090) and Grafana (:3000):
docker compose --profile observability up -d
```

Open `http://localhost:5173`. The gateway starts one locked-down container per learner through the host's Docker socket.

### Optional LLM mentor

Set `ANTHROPIC_API_KEY` (Claude) or `GROQ_API_KEY` (Groq) for the hub and raise `AI_HUB_TIMEOUT_MS` on the gateway to about 15000. `LLM_PROVIDER`, `LLM_MODEL`, and `LLM_EFFORT` are in `ai-hub/.env.example`.

---

## Production EC2 Deployment

OpsAcademy includes a production-ready automated deployment pipeline tuned for AWS EC2 instances (Ubuntu 22.04 / 24.04 LTS) with full container isolation:

```bash
git clone https://github.com/yashsrivastava1408/OpsAcademy.git
cd OpsAcademy
sudo ./scripts/deploy-ec2.sh
```

This single command provisions:
- **Automatic TLS**: Caddy edge proxy issuing and renewing free Let's Encrypt certificates on ports 80/443.
- **WebSocket Streaming**: Long-lived terminal tunnels with zero timeouts and low-latency keystroke echoes.
- **Session Reconciliation**: After a crash, the gateway re-attaches to containers that are still alive and within their time limits, using the session records in Postgres. A planned restart or redeploy ends running labs in this single-host setup, so deploy outside lab hours.
- **Network Isolation**: The AI Hub runs on an internal Docker network with zero public port exposure.
- **Zero-Touch Boot**: Configures `opsacademy.service` in systemd for automatic startup on EC2 reboot.

See the complete AWS instance sizing, security group configurations, and runbook in [docs/PRODUCTION_DEPLOYMENT.md](docs/PRODUCTION_DEPLOYMENT.md).

---

## Tests and checks

```bash
cd server
npm run lint                              # oxlint
npm test                                  # includes real shells over node-pty
npm run test:coverage                     # the same, and fails under the coverage floor in package.json
npm audit --omit=dev --audit-level=high   # known vulnerabilities in what ships
npm run labs:validate                     # structure of every unit
npm run labs:audit                        # every check against an empty Docker sandbox (labs:audit:check exits 1 on a finding)
node scripts/docker-check.js              # try to break out of a real sandbox container
node scripts/e2e.js http://localhost:4000 # a learner's whole journey, against a running stack
node scripts/benchmark.js http://localhost:4000
node scripts/loadtest.js http://localhost:4000 --students 25 --seconds 60

cd ../ai-hub
pip install -r requirements-dev.txt
ruff check . ../sandbox-image             # lint (rules in ruff.toml at the repository root)
python -m pytest tests -q                 # the hub (add --cov=agents --cov=app --cov=pipeline for coverage)
python evals/run_eval.py --check          # quality gates, also run in CI
pip-audit -r requirements.txt             # known vulnerabilities in the hub's packages

cd ..
python -m pytest sandbox-image/tests -q   # the lab simulators and every rewritten lab check

cd client
npm run lint && npm test && npm run build
npm run e2e                               # real browser against a throwaway stack (needs: npx playwright install chromium)
```

### Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request to `main`:

| Job | What fails the build |
| :--- | :--- |
| Gateway | lint (oxlint), any of the backend tests, coverage under the floor (85% statements, 77% branches; today about 90% and 80%), malformed lab content |
| AI hub | lint (ruff), any test, coverage under 90% (today 97%), the course index out of date, the lab simulator tests, or a quality gate: an answer leak in any of 2,403 hints, a retrieval or scanner regression, a stuck-student case |
| Client | lint, the client unit tests, the production build |
| Database | a migration or row-level security check, the backend tests against real Postgres, an invalid Compose file, the backup and restore drill |
| Security | a high or critical vulnerability in what ships (`npm audit`, `pip-audit`), a secret anywhere in the history (gitleaks). Infrastructure files are scanned for risky settings and reported, not gated |
| Browser | any of the 128 browser checks; screenshots and server logs are kept for a week when it fails |
| Docker | a critical, fixable vulnerability in any of the four images (Trivy), a sandbox break-out check, a lab step that cannot be done or passes without work (all 89, in a real container), the simulator tests inside the hardened container, the end-to-end journey |
| Deploy | runs only on `main`, only after every job above passed |

`codeql.yml` adds weekly and per-change code scanning for the JavaScript and Python source. Every third-party action is pinned to a commit hash.

One honest note: the deploy job does nothing until you give it deploy hooks (see [Deploying](#deploying)); until then Render and Vercel still deploy every push on their own.

---

## Deploying

- **Client (Vercel or any static host).** Set `VITE_API_URL` to the gateway's public URL at build time. It is compiled into the bundle and into the page's Content-Security-Policy; without it the browser will only talk to `localhost:4000`. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` (the publishable key) too; sign-in needs them.
- **Gateway.** Needs `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` and `CERT_SECRET` (it refuses to start in production without them), plus `SUPABASE_SECRET_KEY` to make Lab IDs. Set `CORS_ORIGINS` to the client's URL and `DATABASE_URL` to a Postgres (required in production; see `docs/BACKUP_AND_RESTORE.md`).
- **Put the gateway near its students.** Every terminal keystroke is a round trip to it. Measured from India, a gateway in Render's Oregon region took 0.3 to 1.1 s to answer a trivial request. Local echo hides that for typing, but command output still waits for the network.
- **Render (`render.yaml`).** A demo deployment: sandboxes are PTY shells inside the gateway's container, and without `DATABASE_URL` accounts live only in memory. The blueprint asks for the Singapore region. Render cannot move an existing service, so changing region means creating new services from the blueprint and pointing `VITE_API_URL` at the new URL.
- **Deploying only what passed CI.** By default Render and Vercel deploy every push to `main`, whether or not the checks passed. To gate it: create a Deploy Hook for each service (Render: service Settings, Deploy Hook; Vercel: project Settings, Git, Deploy Hooks), save the three URLs as repository secrets named `RENDER_HUB_DEPLOY_HOOK`, `RENDER_GATEWAY_DEPLOY_HOOK` and `VERCEL_DEPLOY_HOOK`, then switch off auto-deploy in Render and Vercel. The `deploy` job in CI then triggers them after every other job is green.
- **A VM with Docker (`docker-compose.yml` or `docker-compose.prod.yml`).** The setup to use for real learners. For production on an AWS EC2 instance (Ubuntu 22.04 / 24.04 LTS), use the automated setup script:
  ```bash
  sudo ./scripts/deploy-ec2.sh
  ```
  This provisions the complete production stack with automatic Let's Encrypt TLS (Caddy), Supabase Postgres persistence with migrations and pre-deploy backups, a background worker, session reconciliation after a crash, and zero-exposure internal network isolation for the AI Hub. See full details in [docs/PRODUCTION_DEPLOYMENT.md](docs/PRODUCTION_DEPLOYMENT.md).
- **Kubernetes (`k8s/`).** Runs the gateway unprivileged with PTY sandboxes inside the pod; a demo, for the same reason as Render. Create the secret from `k8s/secret.example.yaml` first.

Gateway settings (most are listed in `server/.env.example`):

| Variable | What it turns on | Without it |
| :--- | :--- | :--- |
| `DATABASE_URL` (+ optional `MIGRATION_DATABASE_URL`, `DATABASE_POOL_SIZE`) | Data lives in Postgres: use the transaction-pooler string for the gateway and the direct string for migrations. Apply the schema with `npm run migrate`. | In-memory store (development only); production refuses to start |
| `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` | Required. The gateway accepts Supabase Auth access tokens (verified locally against the project's signing keys). Locally, `npm run auth` provides a stand-in. | The gateway refuses to start in production |
| `SUPABASE_SECRET_KEY` | Server-only. Lets the gateway make, reset and ban Lab ID accounts in Supabase Auth | Lab IDs cannot be made |
| `CERT_SECRET` | Signs certificates. Required in production | A fixed development key |
| `APP_URL` | The web app's address | `CLIENT_URL`, else `http://localhost:5173` |
| `PLATFORM_ADMIN_EMAILS` | Comma-separated confirmed emails that are platform admins (the first operator) | Admins are only those granted with `npm run grant-role` |
| `SANDBOX_MODE` | `pty`, `docker`, or `remote` (sandboxes on lab nodes; the gateway needs no Docker socket) | `pty` |
| `LAB_POLICY` | `accounts` or `slots` restricts who may start a lab (see [What it does](#what-it-does)) | `open` |
| `NODE_TOKEN` | Shared secret between the gateway and lab node agents (32+ characters; required with `remote`) | none |
| `NODE_ID`, `NODE_CAPACITY`, `NODE_BASE_URL`, `GATEWAY_URL` | On a lab node: its name, how many sandboxes it runs, where the gateway reaches it, where it sends heartbeats | `local`, 50, `http://localhost:7000`, none |
| `SANDBOX_RUNTIME` | Docker runtime for sandboxes, e.g. `runsc` for gVisor (the agent refuses to start if it is not installed) | Docker default (`runc`) |
| `TERMINAL_TOKEN_AUTH` | `off` allows only single-use tickets for the terminal WebSocket | `on` |
| `AUTH_COOKIE_SAMESITE` | `lax`, `strict` or `none` for the refresh-token cookie (`none` for a web app on a different site; needs HTTPS) | `lax` |
| `METRICS_TOKEN` | A bearer token on `/metrics` | `/metrics` is open |
| `DAILY_CHALLENGE=off` | Removes the lab of the day | It is on |

On the AI hub, `ANTHROPIC_API_KEY` or `GROQ_API_KEY` switches hint writing and interview scoring to an LLM; raise `AI_HUB_TIMEOUT_MS` on the gateway to about 15000 when you set it. `SEMANTIC_SEARCH=off` keeps the hub on lexical retrieval even when the embedding package is installed.

---

## Limitations

- **The Docker, Kubernetes and AWS labs use simulators, not the real tools.** They cover the commands the labs teach and refuse anything else with a clear message. They teach the workflow and the output; they are not a cluster.
- **PTY mode is not a sandbox.** Do not expose it to people you do not trust. (Each PTY shell does get its own block of ports for the labs, so students no longer collide on `-p 8080:80`; that is convenience, not isolation.)
- **Multi-server is tested, not measured.** Lab nodes and two gateways sharing one database are covered by automated tests, but the load figures above are for one machine and the default Compose files run one host.
- **A disabled Lab ID keeps read access briefly.** It cannot sign in again or start a lab, but an access token it already holds still reads pages until it expires (15 minutes).
- **Sign-in emails come from Supabase.** Confirmation and password-reset emails are sent by Supabase Auth, so its email settings (a custom SMTP sender for real volume) are configured in the Supabase dashboard, not here.
- **Typing lag depends on where the gateway runs.** Every keystroke is a round trip. Local echo hides it when the round trip is over 50 ms, but output still arrives at network speed; deploy the gateway near its students.
- **Section-level retrieval is still imperfect.** With the lexical rankers the right section is ranked first only 55% of the time (in the top 3: 78%).
- **The default interview scorer matches words, not meaning.** A correct answer phrased differently from the key points scores about 21 out of 100. The fix that works is the LLM judge, which needs an API key and has not been measured against a live model. Embeddings were measured and do not fix it.
- **The LLM mentor is untested against a live model**, including streamed answers. Its request shape, the leak check on streamed text and every failure path are tested with stand-ins.
- **Load tested only up to its own limit, on one laptop.** 25 students for a minute, over localhost. More students, a small cloud instance and long runs are unmeasured.

---

## License & Authorship

- **Author**: Yash Srivastava
- **Live Platform**: [https://ops-academy-chi.vercel.app](https://ops-academy-chi.vercel.app)
- **License**: MIT
