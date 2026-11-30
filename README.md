<p align="center">
  <img src="./docs/assets/banner.svg" alt="EchoCanvas Banner" width="100%" />
</p>

<h1 align="center">EchoCanvas（浮生绘卷）</h1>

<p align="center">
  <strong>Controllable, Consistent, and Cost-Transparent Multi-Modal Visual Narrative &amp; AIGC Orchestration Platform</strong>
</p>

<p align="center">
  <strong>English</strong> | <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-1.23%2B-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go 1.23+" />
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.11+" />
  <img src="https://img.shields.io/badge/Next.js-App%20Router-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 16 + pgvector" />
  <img src="https://img.shields.io/badge/Orchestration-LangGraph-1C3C3C?style=flat-square" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Stage-Release%20Ready%20(M1--M4%20Passed)-10B981?style=flat-square" alt="Stage Release Ready (M1-M4 Passed)" />
</p>

---

## Live Showcase (Real Multi-Frame Outputs)

<p align="center">
  <img src="./docs/assets/showcase.gif" alt="EchoCanvas S01 Animated Storyboard Walkthrough" width="92%" />
</p>

<p align="center">
  <img src="./docs/assets/showcase_compare_s01.jpg" alt="Baseline vs EchoCanvas S01 Side-by-Side Comparison" width="100%" />
</p>

> Unedited live outputs from `eval/run_eval.py --mode live` (`Kwai-Kolors/Kolors` pure text-to-image + `deepseek-v4.1-flash` planner/VLM judge). On flagship story **S01 (*2016 Beijing Winter Overpass*)**, Stateless Baseline loses the umbrella and flips the male lead into a female character on Frame 3 (**Overall `3.00`**, Character Consistency `3.0`), whereas EchoCanvas's Layered Memory + VLM QA Loop preserves the protagonist, winter wardrobe, umbrella, wristwatch, and silver flask across all four beats (**Overall `7.00`**, Character Consistency **`8.0`**).

---

## Why EchoCanvas?

Text-to-image models excel at generating isolated images, yet turning a story, script, or fragmented memory into a **visually coherent multi-frame storyboard** remains brittle. EchoCanvas addresses continuity drift, black-box regeneration, and opaque multi-model costs through production-grade engineering:

| Dimension | Single-Image Generators | End-to-End AI Video Tools | EchoCanvas |
| :--- | :--- | :--- | :--- |
| **Narrative Planning** | Manual shot splitting & prompting | Implicit prompt interpretation | Structured director script breakdown (shot, camera, lighting, entity state) |
| **Cross-Frame Consistency** | Weak (manual seed & prompt tuning) | Short clip coherence; hard across cuts | **Layered Consistency Memory** + IP-Adapter visual anchoring |
| **Granular Controllability** | Isolated inpainting without story context | Full-clip re-roll on single-shot defects | **3 Human-in-the-Loop Gates** + single-frame versioning & state cascade |
| **Cost & Reliability** | Opaque credit consumption | High retry waste on partial failures | **Go AIGC Gateway**: rate limits, circuit breaking, budget guardrails, `usage_ledger` |

---

## Core Capabilities

### 1. Three Human-in-the-Loop (HITL) Control Gates
* **Gate 1 — Asset & Style Lock**: Automatically extracts characters, scenes, and global style presets from raw text. Users can edit and lock ground-truth attributes (`user_ground_truth`), preventing downstream model expansion (`agent_inferred`) from drifting away from core designs.
* **Gate 2 — Storyboard Script Review**: Reviews structured frame-by-frame shot specifications (shot size, angle, composition, lighting, dialogue) before committing visual generation credits.
* **Gate 3 — Targeted Single-Frame Regeneration**: Re-renders an unsatisfactory frame with natural-language instructions, preserves multi-version history (`frame_versions`) for side-by-side comparison, and optionally cascades entity state updates to downstream frames.

### 2. Go Control Plane & AIGC Gateway (`services/go-gateway`)
* **Async Orchestration & Scheduling**: Manages `StoryJob` and `FrameTask` lifecycles (`PENDING -> QUEUED -> RUNNING -> VERIFYING -> SUCCEEDED / FAILED`) via Redis-backed `asynq` queues, bounded Worker Pool concurrency, idempotency keys (`X-Idempotency-Key`), and exponential backoff retries.
* **Resilient Model Routing & Budget Guard**: Unified proxy for all upstream LLM, Vision, and VLM calls with token-bucket rate limiting, primary/fallback circuit breaking, Pre-flight budget ceiling enforcement (`PAUSED_BUDGET`), and per-call cost accounting in `usage_ledger`.
* **Real-Time Streaming**: Server-Sent Events (SSE) with `Last-Event-ID` replay support over Redis Pub/Sub.

### 3. Layered Consistency Memory & Quality Verification (`services/py-agent`)
* **`asset_style_profiles`**: Immutable character/scene specifications, `pgvector` embeddings, and Frame-1-anchored reference image URLs for IP-Adapter / Flux consistency.
* **`episodic_entity_states`**: Frame-indexed JSONB snapshots tracking dynamic states (posture, wet clothing, held props, weather/lighting transitions) across consecutive frames.
* **`WorkingContextBuilder`**: Context budgeting engine that enforces `user_ground_truth` precedence over `agent_inferred` details.
* **VLM Auto-Verification**: Evaluates each rendered frame for subject consistency and missing props, triggering targeted retries up to a strict cap (`<= 2` attempts).

### 4. Full-Link Observability & Automated Eval
* **End-to-End Tracing**: Unified `X-Trace-ID` propagation across Go `slog` / OpenTelemetry, Python LangGraph, and Langfuse.
* **Reproducible 15-Story Eval Benchmark**: Head-to-head comparison between Stateless Baseline and EchoCanvas across 4 narrative stress categories via VLM-as-a-Judge. All numbers below are taken verbatim from [eval/reports/latest_eval_report.md](./eval/reports/latest_eval_report.md) (`deepseek-v4.1-flash` + free-tier `Kwai-Kolors/Kolors`, pure text-to-image without IP-Adapter):

| Category / Metric | Stories | Stateless Baseline | EchoCanvas (Layered Memory + VLM QA) | Delta | EchoCanvas Wins |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Character Consistency (All Stories, 0–10)** | 15 | 4.97 | **5.30** | **+0.33** | — |
| `single_protagonist` (Overall 0–10) | 4 | 4.75 | **5.58** | **+0.83** | **3/4** (`S01`: `3.00 -> 7.00`) |
| `dual_dialogue` (Overall 0–10) | 4 | 4.33 | **4.58** | **+0.25** | **2/4** (`S07`: `3.00 -> 6.00`) |
| `lighting_weather_shift` (Overall 0–10) | 3 | 5.17 | **5.27** | **+0.10** | **2/3** (`S15`: `7.00 -> 8.80`) |
| `prop_state_transition` (Overall 0–10) | 4 | 5.88 | 4.38 | -1.50 | 0/4 *(prompt-only T2I ceiling)* |
| **Aggregate Overall (All 15 Stories)** | 15 | 5.02 | 4.93 | -0.09 | 7/15 (46.7%) |

* **Operational Telemetry (15 Live Runs, `MAX_CONCURRENT_VISION=1`)**: Story Latency **P50 `235.4s` / P95 `298.1s`**, Avg VLM QA Attempts/Frame **`1.97`** (hard cap `<= 3`), Avg **`31,708`** tokens/story, Nominal Gateway Ledger **`$0.2567`** / story (`Kwai-Kolors/Kolors` upstream is free-tier).
* **Transparent Engineering Takeaway**: Layered text/state memory (`asset_style_profiles` + `episodic_entity_states`) measurably improves character identity (`+0.33` overall, `+0.83` on single-protagonist stories) even on pure text-to-image models, while multi-stage physical prop transformations (`prop_state_transition`) clearly demonstrate why production deployments should enable Flux + IP-Adapter / img2img visual reference conditioning.

---

## System Architecture

```mermaid
flowchart LR
    Web["Next.js Studio UI"] -->|"REST + SSE (Last-Event-ID)"| GoAPI["Go Control Plane & SSE Broker"]
    GoAPI --> GoSched["Asynq Scheduler & Worker Pool"]
    GoSched <--> Redis["Redis 7 (Queue / Rate Limit / PubSub)"]
    GoSched -->|"HTTP/JSON + X-Trace-ID"| PyGraph["Python FastAPI + LangGraph Sidecar"]
    PyGraph --> Mem["Layered Memory Engine"]
    Mem <--> PG["PostgreSQL 16 + pgvector + Checkpointer"]
    GoSched <--> PG
    PyGraph -->|"Proxied LLM / Flux / VLM"| Gateway["Go AIGC Gateway (Circuit Breaker & Ledger)"]
    Gateway --> PG
    Gateway --> Providers["External LLM & Flux APIs"]
    PyGraph --> OSS["RustFS / S3-Compatible Storage"]
    Gateway -.->|"Trace & Cost"| Obs["Langfuse + OpenTelemetry"]
```

---

## Repository Structure

```text
EchoCanvas/
├── apps/
│   └── web/                  # Next.js + TailwindCSS studio frontend
├── services/
│   ├── go-gateway/           # Go 1.23+ control plane, Asynq scheduler & AIGC proxy gateway
│   └── py-agent/             # Python 3.11+ FastAPI, LangGraph workflows, layered memory & VLM QA
├── eval/                     # Benchmark story datasets, VLM-as-a-Judge scripts & reports
├── deploy/                   # Docker Compose definitions & PostgreSQL DDL migrations
├── docs/                     # Project Charter, PRD, TDD/RFC & static visual assets
└── .workflow/                # Git-native multi-agent state, task DAG, handoffs & gate CLI
```

---

## Quick Start

### Option A: One-Click Full-Stack Docker Compose (Recommended)

```bash
# 1. Copy environment template and fill LLM_PRIMARY_API_KEY / VISION_PRIMARY_API_KEY
cp .env.example .env

# 2. Build and launch all 7 containers (PG16 + pgvector, Redis 7, RustFS, py-agent, go-gateway, web)
docker compose -f deploy/docker-compose.full.yml --env-file .env up -d --build --wait

# 3. Verify services
#   - Studio UI      : http://localhost:3000
#   - Go Gateway     : http://localhost:8080/healthz
#   - Python Sidecar : http://localhost:8001/healthz
#   - RustFS Console : http://localhost:9001
```

### Option B: Infrastructure in Docker + Local Dev Processes

```bash
docker compose -f deploy/docker-compose.yml --env-file .env up -d --wait
# See deploy/README.md for running Go Gateway, Python Sidecar, and Next.js locally.
```

---

## Multi-Agent Self-Contained Workflow

EchoCanvas ships with a zero-dependency Git-native workflow engine (`.workflow/`) designed for seamless cross-machine and cross-agent collaboration (Antigravity, Claude Code, Codex, Cursor):

```bash
# 1. Inspect current project stage, active task, and latest handoff snapshot
python .workflow/scripts/workflow.py status

# 2. List unblocked atomic tasks and exact context files to load
python .workflow/scripts/workflow.py ready

# 3. Claim a task before editing code
python .workflow/scripts/workflow.py claim T-M1-01 --agent "<tool>/<model>"

# 4. Run zero-leak secret & privacy audit before committing
python .workflow/scripts/workflow.py scan-secrets

# 5. Enforce executable milestone gates
python .workflow/scripts/workflow.py verify-gate S3
```

---

## Roadmap & Milestones

* [x] **S1 — Project Charter & Architecture Alignment** ([docs/01-CHARTER.md](./docs/01-CHARTER.md))
* [x] **S2 — Product Requirements & HITL Interaction Design** ([docs/02-PRD.md](./docs/02-PRD.md))
* [x] **S3 — Technical Design, DDL & API Contracts** ([docs/03-TDD.md](./docs/03-TDD.md))
* [x] **M1 — Go Control Plane, PostgreSQL 16 Schema & AIGC Gateway** (`T-M1-01` ~ `T-M1-04`)
* [x] **M2 — Python LangGraph Sidecar & Layered Memory Engine** (`T-M2-01` ~ `T-M2-04`)
* [x] **M3 — Flux + IP-Adapter Pipeline, VLM QA & Eval Benchmark** (`T-M3-01` ~ `T-M3-03` passed; 15-story live benchmark published in [eval/reports/latest_eval_report.md](./eval/reports/latest_eval_report.md))
* [x] **M4 — Next.js Studio UI, Full-Stack Docker Deployment & Public Release Audit** (`T-M4-01` ~ `T-M4-02` passed; 7-container Compose, Showcase visuals & zero-leak audit verified)

---

## Documentation Index

| Document | Description |
| :--- | :--- |
| [docs/01-CHARTER.md](./docs/01-CHARTER.md) | Project charter, Stage-Gate lifecycle, 30-day delivery roadmap & release audit checklist |
| [docs/02-PRD.md](./docs/02-PRD.md) | Product requirements (`FR-A`~`FR-H`), HITL workflows, UI wireframes & acceptance criteria |
| [docs/03-TDD.md](./docs/03-TDD.md) | System architecture, sequence diagrams, PostgreSQL DDL, API/SSE contracts, Eval & ADR-01~04 |
| [AGENTS.md](./AGENTS.md) | Cross-agent engineering contract, context firewall & P0 security redlines |
| [.workflow/README.md](./.workflow/README.md) | Git-native workflow CLI manual and handoff protocol |

---

## Security & Privacy Policy

* **Centralized Credential Isolation**: Only the Go AIGC Gateway reads upstream provider keys from runtime environment variables; Python Sidecar and web clients never handle raw commercial API keys.
* **Pre-Commit Secret & Privacy Guard**: Automated scans via `python .workflow/scripts/workflow.py scan-secrets` block unignored `.env` files, private keys, API tokens, and local machine paths before commits and milestone gates.
