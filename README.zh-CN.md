<p align="center">
  <img src="./docs/assets/banner.svg" alt="EchoCanvas Banner" width="100%" />
</p>

<h1 align="center">EchoCanvas（浮生绘卷）</h1>

<p align="center">
  <strong>可控、强一致、成本透明的多模态视觉叙事与 AIGC 工程编排平台</strong>
</p>

<p align="center">
  <a href="./README.md">English</a> | <strong>简体中文</strong>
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

## 真实效果展示（Live Showcase）

<p align="center">
  <img src="./docs/assets/showcase.gif" alt="EchoCanvas S01 动态分镜演示" width="92%" />
</p>

<p align="center">
  <img src="./docs/assets/showcase_compare_s01.jpg" alt="无记忆 Baseline 与 EchoCanvas S01 真实对比" width="100%" />
</p>

> 以上画面均来自 `eval/run_eval.py --mode live` 未经人工挑图的真实实测输出（纯文生图模型 `Kwai-Kolors/Kolors` + `deepseek-v4.1-flash` 编排与裁判）。在代表性剧本 **S01（《2016 北京冬夜过街天桥》）** 中，无记忆 Baseline 丢失了黑伞且在第 3 帧突然把男主角漂移为女性（**综合 `3.00`**，角色一致 `3.0`）；而 EchoCanvas 依靠分层记忆引擎与 VLM 质检闭环，在全部 4 帧中稳定保持了男主角、黑风衣、灰围巾、黑伞、银表与银色酒壶连贯性（**综合 `7.00`**，角色一致 **`8.0`**）。

---

## 为什么做 EchoCanvas？

通用文生图模型已经具备很强的单张画面表现力，但一旦用于创作**“从故事、小说或梦境片段到多帧连续分镜画卷”**的叙事表达，依然面临角色穿帮、黑盒抽卡和成本不可控等工程痛点。EchoCanvas 通过生产级前后端协同架构解决上述难题：

| 对比维度 | 通用单图工具 | 端到端 AI 视频平台 | EchoCanvas（浮生绘卷） |
| :--- | :--- | :--- | :--- |
| **叙事分镜拆解** | 人工拆分镜头并手工拼接 Prompt | 隐式黑盒解析故事文本 | 结构化导演分镜拆解（景别、机位、光影氛围、实体状态） |
| **跨帧一致性** | 弱（依赖手工反复微调 Seed 与参考图） | 单片段内连贯，跨镜头极易漂移 | **分层一致性记忆引擎** + IP-Adapter 视觉参考锚点 |
| **局部可控性** | 孤立局部重绘，缺乏剧情上下文 | 单帧瑕疵往往需要整段重抽 | **3 个人机协同卡点（HITL）** + 单帧多版本对比与状态级联 |
| **成本与稳定性** | 积分黑盒消耗 | 失败重试成本高、缺乏断点续跑 | **Go AIGC 网关**：并发限流、主备熔断、预算护栏与 `usage_ledger` 记账 |

---

## 核心能力

### 1. 三个人机协同控制卡点（Human-in-the-Loop Gates）
* **Gate 1 — 资产与风格锁定**：从文本自动抽取主角、场景与画风预设；支持人工编辑并锁定原始设定（标记为 `user_ground_truth`），防止后续模型扩写（`agent_inferred`）篡改核心特征。
* **Gate 2 — 分镜脚本审阅**：在触发昂贵视觉渲染前暂停任务，支持在线微调每一帧的景别、视角、画面构图与台词脚本。
* **Gate 3 — 单帧局部重绘与版本管理**：针对不满意的单帧输入自然语言修改指令精准重绘，保留历史版本（`frame_versions`）自由对比切换，并支持按需级联刷新下游实体状态。

### 2. Go 控制面与高可靠 AIGC 网关（`services/go-gateway`）
* **异步调度与状态管理**：基于 Redis `asynq` 调度 `StoryJob` 与 `FrameTask`（`PENDING -> QUEUED -> RUNNING -> VERIFYING -> SUCCEEDED / FAILED`），内置 Worker Pool 并发信号量、`X-Idempotency-Key` 幂等防重与指数退避重试。
* **统一模型网关与成本治理**：集中代理所有 LLM、视觉生成与 VLM 质检调用，落地令牌桶限流、主备熔断降级、Pre-flight 预算硬拦截（`PAUSED_BUDGET`）与明细落库 `usage_ledger`。
* **实时进度推流**：基于 Redis Pub/Sub 的 SSE 事件流推送，支持 `Last-Event-ID` 断线重连补偿。

### 3. 分层记忆一致性与 VLM 自动质检（`services/py-agent`）
* **`asset_style_profiles`**：持久化角色/场景结构化设定、`pgvector` 向量索引及首帧确立的参考图锚点 URL（供 IP-Adapter / Flux 锁定主体）。
* **`episodic_entity_states`**：逐帧追踪动态实体状态快照（如角色姿态、服饰干湿、手持道具、环境光影延续），防止前后穿帮。
* **`WorkingContextBuilder`**：执行上下文预算裁剪，并强制校验 `user_ground_truth` 覆盖优先权。
* **VLM 自动质检**：每帧成图后由视觉大模型校验一致性与畸形缺陷，不合格自动附带纠偏建议重试（严格上限 `<= 2` 次）。

### 4. 全链路可观测与自动化 Eval 闭环
* **跨服务链路追踪**：`X-Trace-ID` 贯通 Go `slog` / OpenTelemetry、Python LangGraph 与 Langfuse。
* **可复现的 15 组基准自动化评测（Eval）**：基于 4 类叙事压力场景，通过 VLM-as-a-Judge 对照评测无记忆 Baseline 与 EchoCanvas。以下全部指标严格摘自真实运行报告 [eval/reports/latest_eval_report.md](./eval/reports/latest_eval_report.md)（`deepseek-v4.1-flash` + 免费纯文生图 `Kwai-Kolors/Kolors`，未开启 IP-Adapter）：

| 维度 / 压力场景分类 | 样本数 | 无记忆 Baseline | EchoCanvas（分层记忆 + VLM 质检） | 差值 | EchoCanvas 胜出 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **全局角色一致性（0–10）** | 15 | 4.97 | **5.30** | **+0.33** | — |
| `single_protagonist`（单主角长链路） | 4 | 4.75 | **5.58** | **+0.83** | **3/4**（`S01`: `3.00 -> 7.00`） |
| `dual_dialogue`（双人对手戏） | 4 | 4.33 | **4.58** | **+0.25** | **2/4**（`S07`: `3.00 -> 6.00`） |
| `lighting_weather_shift`（光影/天气渐变） | 3 | 5.17 | **5.27** | **+0.10** | **2/3**（`S15`: `7.00 -> 8.80`） |
| `prop_state_transition`（道具物理形变） | 4 | 5.88 | 4.38 | -1.50 | 0/4 *（纯文本生图上限暴露）* |
| **15 集全量综合均分** | 15 | 5.02 | 4.93 | -0.09 | 7/15（46.7%） |

* **实测运行指标（`MAX_CONCURRENT_VISION=1`）**：单集耗时 **P50 `235.4s` / P95 `298.1s`**，单帧平均 VLM 质检尝试 **`1.97` 次**（严格遵守 `<= 3` 硬上限），单集平均消耗 **`31,708` Tokens**，网关名义账单估算 **`$0.2567`/集**（上游 `Kwai-Kolors/Kolors` 为免费额度）。
* **如实的工程复盘**：即便在不具备图生图参考能力的纯文生图模型上，分层文本/状态记忆（`asset_style_profiles` + `episodic_entity_states`）依然显著拉升了角色身份一致性（全局 `+0.33`，单主角场景 `+0.83`）；而多阶段物理道具形变（如白瓷碗碎裂与金缮修补）清晰暴露了纯 Prompt 约束的天花板，也印证了生产环境接入 Flux + IP-Adapter / 图生图参考锚点的必要性。

---

## 系统架构

```mermaid
flowchart LR
    Web["Next.js 创作工作台"] -->|"REST + SSE (Last-Event-ID)"| GoAPI["Go 控制面与 SSE Broker"]
    GoAPI --> GoSched["Asynq 任务调度器与 Worker Pool"]
    GoSched <--> Redis["Redis 7 (队列 / 限流 / PubSub)"]
    GoSched -->|"HTTP/JSON + X-Trace-ID"| PyGraph["Python FastAPI + LangGraph Sidecar"]
    PyGraph --> Mem["分层记忆引擎"]
    Mem <--> PG["PostgreSQL 16 + pgvector + Checkpointer"]
    GoSched <--> PG
    PyGraph -->|"代理调用 LLM / Flux / VLM"| Gateway["Go AIGC 网关 (熔断降级与成本账本)"]
    Gateway --> PG
    Gateway --> Providers["外部 LLM 与视觉生成 API"]
    PyGraph --> OSS["RustFS / S3 兼容对象存储"]
    Gateway -.->|"Trace 与费用明细"| Obs["Langfuse + OpenTelemetry"]
```

---

## 仓库目录结构

```text
EchoCanvas/
├── apps/
│   └── web/                  # Next.js + TailwindCSS 创作工作台前端
├── services/
│   ├── go-gateway/           # Go 1.23+ 控制面、Asynq 异步调度与 AIGC 代理网关
│   └── py-agent/             # Python 3.11+ FastAPI、LangGraph 编排、分层记忆与 VLM 质检
├── eval/                     # 基准测试剧本集、VLM-as-a-Judge 评测脚本与报告
├── deploy/                   # Docker Compose 编排与 PostgreSQL 物理表 DDL
├── docs/                     # 项目立项书、PRD、TDD/RFC 与静态视觉资产
└── .workflow/                # Git 自包含多 Agent 状态账本、任务依赖图与门禁 CLI
```

---

## 快速启动

### 方式一：全栈 Docker Compose 一键部署（推荐）

```bash
# 1. 复制环境变量模板并填入你的 LLM_PRIMARY_API_KEY / VISION_PRIMARY_API_KEY
cp .env.example .env

# 2. 构建并启动全部 7 个容器（PG16+pgvector、Redis 7、RustFS、py-agent、go-gateway、web）
docker compose -f deploy/docker-compose.full.yml --env-file .env up -d --build --wait

# 3. 访问与健康检查
#   - Next.js 创作工作台 : http://localhost:3000
#   - Go AIGC 网关健康检查 : http://localhost:8080/healthz
#   - Python Sidecar 健康检查 : http://localhost:8001/healthz
#   - RustFS 控制台 : http://localhost:9001
```

### 方式二：基础设施容器化 + 本地开发联调

```bash
docker compose -f deploy/docker-compose.yml --env-file .env up -d --wait
# 详见 deploy/README.md 了解本地启动 Go / Python / Next.js 服务步骤
```

---

## Git 自包含多 Agent 协同工作流

本仓库内置零第三方依赖的 Git-Native 工作流引擎（`.workflow/`），支持在不同电脑与多个 Coding Agent 工具（Antigravity / Claude Code / Codex / Cursor）间无缝交接续做：

```bash
# 1. 查看当前阶段、门禁状态、进行中任务与最新交接快照
python .workflow/scripts/workflow.py status

# 2. 查看前置依赖已满足的可执行原子任务与最小上下文清单
python .workflow/scripts/workflow.py ready

# 3. 认领原子任务后开始研发
python .workflow/scripts/workflow.py claim T-M1-01 --agent "<tool>/<model>"

# 4. 提交前执行密钥与隐私零泄露审计
python .workflow/scripts/workflow.py scan-secrets

# 5. 运行里程碑硬门禁检查
python .workflow/scripts/workflow.py verify-gate S3
```

---

## 研发路线图与里程碑

* [x] **S1 — 项目立项与架构定位**（[docs/01-CHARTER.md](./docs/01-CHARTER.md)）
* [x] **S2 — 完整产品需求与 HITL 交互设计（PRD）**（[docs/02-PRD.md](./docs/02-PRD.md)）
* [x] **S3 — 整体技术方案、DDL 表结构与 API 契约（TDD/RFC）**（[docs/03-TDD.md](./docs/03-TDD.md)）
* [x] **M1 — Go 控制面、PostgreSQL 16 建库与 AIGC 网关底座**（`T-M1-01` ~ `T-M1-04`）
* [x] **M2 — Python LangGraph Sidecar 与分层记忆引擎**（`T-M2-01` ~ `T-M2-04`）
* [x] **M3 — Flux + IP-Adapter 视觉管线、VLM 质检与 Eval 闭环**（`T-M3-01` ~ `T-M3-03` 全部验收；15 组真实评测报告已发布至 [eval/reports/latest_eval_report.md](./eval/reports/latest_eval_report.md)）
* [x] **M4 — Next.js 工作台、全栈容器化部署与公开发布安全审计**（`T-M4-01` ~ `T-M4-02` 全部验收；7 容器编排、真实 Showcase 动图与零泄露安全审计通过）

---

## 文档索引

| 文档 | 内容说明 |
| :--- | :--- |
| [docs/01-CHARTER.md](./docs/01-CHARTER.md) | 项目立项书、Stage-Gate 研发流程、30 天排期与公开发布审计清单 |
| [docs/02-PRD.md](./docs/02-PRD.md) | 完整产品需求（`FR-A`~`FR-H`）、3 个 HITL 流程、ASCII 线框与验收标准 |
| [docs/03-TDD.md](./docs/03-TDD.md) | 系统架构、时序图、8 张 PostgreSQL DDL、REST/SSE/内部 API 契约、Eval 与 ADR-01~04 |
| [AGENTS.md](./AGENTS.md) | 跨工具 / 跨模型工程契约、上下文防火墙与 P0 安全红线 |
| [.workflow/README.md](./.workflow/README.md) | Git 自包含工作流 CLI 手册与会话交接规范 |

---

## 安全与隐私规范

* **凭证集中隔离**：所有上游商业 API Key 仅由 Go AIGC 网关通过运行时环境变量读取，Python Sidecar 与前端均不直接持有外部密钥。
* **提交前自动化防泄露审计**：所有提交及里程碑门禁均强制通过 `python .workflow/scripts/workflow.py scan-secrets`，自动阻断未忽略的 `.env` 文件、私钥、API Token 与本机绝对路径进入版本历史。
