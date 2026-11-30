# EchoCanvas 部署指南（基础设施与全栈容器化）

本目录提供两套 Docker Compose 编排：
1. **`deploy/docker-compose.yml`**（仅基础设施，适合本地热重载开发）：
   * **PostgreSQL 16（`pgvector/pgvector:pg16`）**：业务状态表、向量索引与 LangGraph Checkpointer 持久化（首次启动自动执行 `deploy/sql/001_init.sql` 初始化 8 张业务表）。
   * **Redis 7（`redis:7-alpine`）**：Asynq 异步任务队列、限流计数与 SSE Streams 通道。
   * **RustFS（`rustfs/rustfs:latest`，Apache-2.0 S3 兼容对象存储）**：本地 S3 兼容存储与控制台（`9000` API / `9001` Console），由 `s3-init` 自动创建默认 Bucket（`S3_BUCKET=echocanvas-media`）。
2. **`deploy/docker-compose.full.yml`**（生产级全栈一键编排）：
   * 自动复用 `docker-compose.yml`，并额外构建与编排 **`py-agent`（FastAPI + LangGraph）**、**`go-gateway`（Go 控制面与 AIGC 网关）**、**`web`（Next.js Standalone 创作工作台）**，所有服务均配置非 root 用户与容器级 `HEALTHCHECK`。

---

## 1. 准备环境变量

在仓库根目录复制示例配置（`.env` 已被 `.gitignore` 忽略，不会误提交）：

```bash
cp .env.example .env
```

> **端口冲突提示**：如果本机默认端口（例如 `6379`、`5432` 或 `9000`）已被本地服务占用，可在 `.env` 中覆盖宿主机映射端口，例如：
> `REDIS_PORT=16379` 并同步更新 `REDIS_ADDR=localhost:16379`。

---

## 2. 一键启动全栈服务（生产/演示推荐）

```bash
# 构建并启动全部 7 个容器并等待全部健康检查通过
docker compose -f deploy/docker-compose.full.yml --env-file .env up -d --build --wait

# 查看全栈容器健康状态
docker compose -f deploy/docker-compose.full.yml ps -a
```

> **云服务器公网部署提示**：
> 1. 在 `.env` 中配置公网可达地址：`NEXT_PUBLIC_API_BASE_URL=https://api.yourdomain.com`、`CORS_ALLOW_ORIGINS=https://studio.yourdomain.com`、`S3_PUBLIC_ENDPOINT=https://s3.yourdomain.com`；
> 2. 容器内部通信已通过 Docker DNS（`postgres:5432`、`redis:6379`、`rustfs:9000`、`py-agent:8001`、`go-gateway:8080`）自动隔离，无需暴露内部服务至公网。

---

## 3. 仅启动基础设施（本地开发模式）

```bash
docker compose -f deploy/docker-compose.yml --env-file .env up -d --wait
```

---

## 4. 验证建库、8 张物理表与服务健康

```bash
# 查看容器健康状态（postgres/redis/rustfs 均为 healthy，s3-init 为 Exited 0）
docker compose -f deploy/docker-compose.yml ps -a

# 验证 uuid-ossp 与 vector 扩展
docker compose -f deploy/docker-compose.yml exec -T postgres psql -U echocanvas -d echocanvas -c "\dx"

# 验证 8 张核心业务表是否全部初始化成功
docker compose -f deploy/docker-compose.yml exec -T postgres psql -U echocanvas -d echocanvas -c "\dt"
```

---

## 5. 常用维护命令

```bash
# 仅停止全栈容器（保留持久化数据卷）
docker compose -f deploy/docker-compose.full.yml down

# 仅停止基础设施容器（保留持久化数据卷）
docker compose -f deploy/docker-compose.yml down

# 彻底清理容器与本地数据卷（用于重新验证 001_init.sql 初始化）
docker compose -f deploy/docker-compose.full.yml down -v
```
