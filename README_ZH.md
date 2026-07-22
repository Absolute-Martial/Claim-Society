![cover](img/img.png)

<h1 align="center">Claim Society</h1>

<p align="center">
    <a href="https://github.com/Absolute-Martial/Claim-Society/graphs/commit-activity" target="_blank">
        <img alt="Commits last month" src="https://img.shields.io/github/commit-activity/m/Absolute-Martial/Claim-Society?labelColor=%20%2332b583&color=%20%2312b76a"></a>
    <a href="https://github.com/Absolute-Martial/Claim-Society/" target="_blank">
        <img alt="Issues closed" src="https://img.shields.io/github/issues-search?query=repo%3AAbsolute-Martial%2FClaim-Society%20is%3Aclosed&label=issues%20closed&labelColor=%20%237d89b0&color=%20%235d6b98"></a>
    <a href="https://github.com/Absolute-Martial/Claim-Society/releases" target="_blank">
        <img alt="Release" src="https://img.shields.io/github/v/release/Absolute-Martial/Claim-Society?style=flat&label=Release&color=limegreen"></a>
    <a href="https://openai.com/codex" target="_blank">
        <img alt="Built with Codex" src="https://img.shields.io/badge/Built_with-OpenAI_Codex-412991?style=flat&logo=openai&logoColor=white"></a>
</p>

**Claim Society** 是一个开源的安全调查平台，旨在帮助安全团队进行事件分类、调查、丰富和协作，通过 AI 辅助决策提升效率。

---

## 快速开始

5 分钟内启动平台：

```bash
# 1. 克隆仓库
git clone https://github.com/Absolute-Martial/Claim-Society.git
cd Claim-Society

# 2. 使用 Docker Compose 启动所有服务
docker compose -f development/docker/compose.yaml up -d

# 3. 运行数据库迁移
docker compose -f development/docker/compose.yaml exec backend python manage.py migrate

# 4. 创建管理员账号
docker compose -f development/docker/compose.yaml exec backend bash -c "DJANGO_SUPERUSER_PASSWORD=admin123 python manage.py createsuperuser --noinput --username admin --email admin@example.com"

# 5. 在浏览器中打开应用
访问 http://localhost:5173

> **默认凭据：** `admin` / `admin123` — 首次登录后请修改密码。
```

---

## 环境要求

| 组件 | 最低版本 | 用途 |
|-----------|----------------|------|
| Docker & Docker Compose | Docker 24+, Compose 2.24+ | **推荐** — 一键启动全部服务 |
| Python | >= 3.14 | 后端（手动部署） |
| Node.js | >= 24 | 前端（手动部署） |
| pnpm | 10.16.1 | 前端依赖管理 |
| PostgreSQL | 16+ | 数据库 |
| Redis | 7+ | 缓存、WebSocket 通道、异步任务 |

> **提示：** 如果没有 Docker，请参考下方的[手动开发部署](#手动开发部署)。

---

## 安装指南

### 方式一：Docker Compose（推荐）

快速启动完整服务栈：

```bash
# 启动所有服务（PostgreSQL、Redis、RustFS S3、后端、前端）
docker compose -f development/docker/compose.yaml up -d

# 查看日志
docker compose -f development/docker/compose.yaml logs -f
```

服务清单：
- `postgres` — 数据库（端口 5432）
- `redis-stack` — 缓存 + 队列（端口 6379、8001）
- `rustfs` — S3 兼容文件存储（端口 9000）
- `backend` — Django API（端口 8000）
- `frontend` — Vite 开发服务器，带 API 代理（端口 5173）

### 方式二：手动开发部署

#### 后端

```bash
cd backend

# 创建虚拟环境并安装依赖
uv sync

# 配置环境变量
# 编辑 .env 文件或导出环境变量（参见下方配置表）

# 运行数据库迁移
uv run python manage.py migrate

# 启动开发服务器
uv run python manage.py runserver 0.0.0.0:8000

# （可选）启动 WebSocket 服务器
uv run python -m uvicorn asp.asgi:application --host 0.0.0.0 --port 8001
```

**最小环境变量配置：**

```bash
export POSTGRES_HOST=localhost
export POSTGRES_PORT=5432
export POSTGRES_DB=asp
export POSTGRES_USER=postgres
export POSTGRES_PASSWORD=your_password
export DJANGO_SECRET_KEY=generate-a-random-secret-key
export DJANGO_DEBUG=true
```

#### 前端

```bash
cd frontend

# 安装依赖
pnpm install

# 启动开发服务器（自动代理 /api 到 localhost:8000）
pnpm dev
```

前端运行在 `http://localhost:5173`，自动将 API 请求代理到后端。

### 方式三：生产部署

使用 ASP Compose 进行生产部署：

```bash
cd deploy/asp-compose
bash scripts/init.sh
# 按照提示配置 HTTPS、密钥和自定义模块
docker compose up -d
```

详细配置请参考[部署文档](./deploy/asp-compose/README.zh.md)。

---

## 支持平台

### 操作系统

| 操作系统 | 支持状态 | 备注 |
|----------|---------|------|
| **Linux** (Ubuntu 22.04+, Debian 12+, RHEL 9+) | ✅ 完全支持 | 主要开发和部署目标 |
| **macOS** (Sonoma 14+) | ✅ 完全支持 | Intel 和 Apple Silicon |
| **Windows** (通过 WSL2) | ✅ 完全支持 | 建议使用 WSL2 + Ubuntu 或 Debian |
| **Windows** (原生) | ⚠️ 部分支持 | 后端可运行；部分脚本假设 Unix 路径 |

### 浏览器

| 浏览器 | 最低版本 |
|---------|----------|
| Google Chrome | 120+ |
| Mozilla Firefox | 120+ |
| Apple Safari | 17+ |
| Microsoft Edge | 120+ |

### 部署目标

- **Docker** — 主要部署方式（推荐用于所有环境）
- **裸机 / 虚拟机** — Linux 服务器 + Python 3.14+ + PostgreSQL + Redis + Nginx
- **Kubernetes** — 支持容器化部署（Helm chart 待推出）

---

## 配置项

核心配置通过环境变量管理：

| 变量 | 默认值 | 说明 |
|----------|--------|------|
| `POSTGRES_HOST` | `localhost` | 数据库主机 |
| `POSTGRES_PORT` | `5432` | 数据库端口 |
| `POSTGRES_DB` | `asp` | 数据库名称 |
| `POSTGRES_USER` | `postgres` | 数据库用户 |
| `POSTGRES_PASSWORD` | (空) | 数据库密码 |
| `DJANGO_SECRET_KEY` | (开发默认) | 密钥签名密钥 |
| `DJANGO_DEBUG` | `false` | 调试模式 (`true`/`false`) |
| `DJANGO_ALLOWED_HOSTS` | `*` | 逗号分隔的允许主机名 |
| `REDIS_HOST` | `localhost` | Redis 主机 |
| `REDIS_PORT` | `6379` | Redis 端口 |
| `REDIS_PASSWORD` | (空) | Redis 密码 |

---

## 测试

### 后端测试

```bash
cd backend

# 运行全部测试
uv run python manage.py test

# 运行指定应用的测试
uv run python manage.py test apps.accounts
uv run python manage.py test apps.alerts
uv run python manage.py test apps.cases

# 运行带覆盖率报告的测试
uv run coverage run --source='.' manage.py test
uv run coverage report
```

测试文件位于对应应用目录下：
```
backend/apps/accounts/tests.py
backend/apps/alerts/tests.py
backend/apps/attachments/tests.py
backend/apps/audit/tests.py
backend/apps/common/tests.py
backend/apps/inbox/tests.py
backend/apps/settings/tests.py
backend/apps/webhook/tests.py
backend/integrations/threat_intel/tests.py
```

### 前端检查

```bash
cd frontend

# 代码检查
pnpm exec eslint .

# 类型检查
pnpm exec tsc -b

# 构建（包含类型检查和生产构建）
pnpm build
```

> **注意：** 前端单元测试正在完善中。当前请运行代码检查和类型检查以确保代码质量。

### Docker 环境测试

```bash
# 在 Docker 容器内运行后端测试
docker compose -f development/docker/compose.yaml exec backend python manage.py test
```

---

## 架构特性

### 告警洪水,收敛成可处置案件

Module 流式消费 SIEM / Webhook 告警,提取 IOC、关联聚合并生成 Case、Alert、Artifact,让千万级日志最终收敛到可处置的少量案件.

![告警洪水,收敛成可处置案件](img/img_1.png)

### AI 秒级生成调查报告

把数小时的人工梳理压缩成秒级输出,自动给出严重性、置信度、影响、优先级、判定和结构化调查报告.

![AI 秒级生成调查报告](img/img_2.png)

### 一键触发,复杂调查自动推进

围绕 Case 启动 LLM 调查、知识提取、威胁情报富化和 CMDB 富化,把传统 SOAR 流程和 AI 分析编排到同一套 Playbook 中.

![一键触发,复杂调查自动推进](img/img_3.png)

### Harness Agent 深度进入安全运营

通过 CLI 和插件向 ClaudeCode / Codex / OpenCode 等 Harness Agent 暴露 ASP 能力,让 Agent 能直接操作 Case、搜索日志、查询威胁情报、编写模块和剧本.

![Harness Agent 深度进入安全运营](img/img_6.png)

### 多 SIEM 接入,统一调查入口

支持 Splunk、ELK 配置、统一日志检索和 Webhook 告警接入,让 LLM、Agent 和分析师使用同一套安全上下文.

![多 SIEM 接入,统一调查入口](img/img_4.png)

### 威胁情报自动富化

围绕 IOC 和 Artifact 自动补全声誉、脉冲、资产、身份和历史上下文,让每个可疑实体都带着判断依据出现.

![威胁情报自动富化](img/img_5.png)

### 知识持续积累,越用越智能

从已关闭 Case 的调查记录、处置过程和讨论中提取可复用知识,让组织经验随每一次响应持续增长.

![知识持续积累](img/img_7.png)

### 协作、审计和访问控制内置

本地/LDAP 登录、用户角色、API Key、Inbox 通知和 Audit Log 形成基础治理能力,安全运营不再依赖零散工具.

![协作、审计和访问控制内置](img/img_9.png)

### 低成本适配,高灵活定制

用 Python 自定义 Module 适配新的 SIEM 规则和告警源,用 Playbook 编排 LLM 分析与自动化动作,让平台按你的安全场景生长.

![低成本适配,高灵活定制](img/img_10.png)

### 开源、私有化、Python & Typescript

MIT 开源许可证,支持完全本地化部署,安全数据不出内网,后端、前端和扩展脚本都清晰可控.

![开源私有化](img/img_8.png)

---

## 许可证

MIT
