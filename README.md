# Our Abacus — AI-Native Accounting System

> **Ontology-powered.** Not another AI wrapper — Our Abacus unifies *"what exists"* and *"what's allowed to change"* into a shared Ontology layer. **AI proposes, humans decide.**

**Our Abacus** is the world's first AI-native agentic accounting system. One portable EXE delivers a complete accounting platform with embedded PostgreSQL, Gemini AI, and a full-stack web interface.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-abacus.mengmaailabs.com-indigo)](https://abacus.mengmaailabs.com) [![Website](https://img.shields.io/badge/Website-mengmaailabs.com-0ea5e9)](https://www.mengmaailabs.com) [![Ontology](https://img.shields.io/badge/Ontology-10%20Objects%20%7C%2013%20Actions-violet)](https://www.mengmaailabs.com#ontology)

[English](#english) · [中文](#中文) · [Live Demo — Free & Anonymous](https://abacus.mengmaailabs.com)

> **Pricing:** $200 NZD / year for up to 40 clients (self-hosted). See **[www.mengmaailabs.com#pricing](https://www.mengmaailabs.com#pricing)** and **[MYOB vs Xero comparison](https://www.mengmaailabs.com/compare)** for the full breakdown. *This repo does not list pricing separately — website is the source of truth.*

---

## English

### About

A single Windows executable contains everything needed for professional accounting:

- **Embedded PostgreSQL 13** — zero-setup database, portable and self-contained
- **Gemini AI Engine** — auto-classifies transactions, extracts trading partners, generates vouchers
- **Web Interface** (FastAPI + React) — accessible at `http://localhost:8000`
- **CLI Tool** (`ourcli.exe`) — scripted and AI-agent operations via command line
- **100% Portable** — no Python, PostgreSQL, or runtime installation required

### Downloads

> **Important**: Run `get_id.exe` first to get your machine code, then contact us to obtain a license file.
> **⚠️ Do NOT download the single `OurAbacus_Server.exe` alone** — it will fail with `libintl-9.dll` missing. You must download the **full Server.zip** below (includes `pgsql/` + `static/`).

| File | Size | Description |
|------|------|-------------|
| [OurAbacus_v1.2.0_Server.zip](https://github.com/Sigebolo/AI_Accounting/releases/download/v1.2.0/OurAbacus_v1.2.0_Server.zip) | 232 MB (2881 entries) | **Full distribution — Recommended** · OurAbacus_Server.exe (1.16 GB) + pgsql/bin\|lib\|share + static/ · zipfile verified |
| [OurAbacus_v1.2.0_CLI.zip](https://github.com/Sigebolo/AI_Accounting/releases/tag/v1.2.0) | — | CLI tools (`ourcli.exe` + `get_id.exe`) — see Release assets |

> **Legacy:** [v1.1.1 Server.zip (304 MB, Agentic-Accounting)](https://github.com/Sigebolo/Agentic-Accounting/releases/download/v1.1.1/OurAbacus_v1.1.1_Server.zip)

### Quick Start

1. **Download & Extract** — Download `OurAbacus_v1.2.0_Server.zip` and extract to any folder (e.g. `C:\OurAbacus`)
2. **Get Machine Code** — Double-click `get_id.exe`. A window shows your Machine ID — copy it.
3. **Request License** — Send an email with your Machine ID to [office@mengmaailabs.com](mailto:office@mengmaailabs.com?subject=License%20Request%20-%20OurAbacus). We'll reply within 24 hours with your `license.key`.
4. **Activate** — Place the received `license.key` in the same folder as `OurAbacus_Server.exe`
5. **Start** — Double-click `run.bat`. Your browser opens automatically at `http://localhost:8000`.
6. **Create Admin** — On first launch, create your admin account (name, email, password).

> **Email template** (copy & paste):
> ```
> Subject: License Request - OurAbacus
> 
> Hi,
> 
> Please send me a license key for OurAbacus.
> 
> Machine ID: [paste your Machine ID here]
> 
> Thanks!
> ```

> **Tip**: If port 8000 is occupied, edit `config.ini` and change `port = 8000` to another number, then restart.

### Features

| Feature | Description |
|---------|-------------|
| Bank Statement Processing | Upload CSV or PDF bank statements; AI auto-matches transactions to Chart of Accounts |
| Fixed Assets | Full depreciation tracking (straight-line, declining balance, sum-of-years) |
| Trading Partner Intelligence | AI-learned pattern matching for 300+ NZ company names |
| IR10 / IR4 Tax Returns | Auto-generated New Zealand tax forms |
| AI Chatbot | Gemini-powered accounting assistant |
| Encrypted Backups | 7-Zip AES-256 encrypted backups via `backup.bat` |

### Ontology — The Intelligence Architecture Behind Our Abacus

> **One-liner:** Our Abacus isn't another AI wrapper — it uses an Ontology layer to unify *"what exists"* and *"what's allowed to change"* into a shared semantic model. **AI can only propose; humans always decide.**

| Feature | Description |
|---------|-------------|
| **Object Catalog** | 10 core business objects (Client, GstPeriod, EmailInbound, GstReminder, ClientDocument, BankStatement, Transaction, ChartAccount, Proposal, WorkflowExecution) with stable API names, primary keys, field whitelists, and link relationships. n8n / MCP / frontend / workflows all share the same vocabulary |
| **Action System** | 13 validated, risk-rated "verbs". AI can only call `Propose*` (proposal-level) — never write directly to the database. Real execution triggers only through workflows or human approval |
| **Four-Tier Risk Gates** | `auto` (execute immediately) → `followup` (execute + track) → `proposal` (AI proposes, human approves) → `human_only` (human-only). Posting, GST filing sign-off = `human_only` |
| **DecisionExecutor** | Inbound emails flow through 5 automated decision nodes: parse/classify → client match → completeness check → deduplication → completeness validation. AI proposes, human approves |
| **Config-Driven Workflows** | Workflow step order loaded from database — no code changes needed. Change due dates? Edit a Rule. Change step order? Edit Template JSON. LLMs never touch business tables directly |
| **PolicyEnforcer** | LUI layer enforces `READ + CREATE` only. Any instruction containing `delete/update/modify` is rejected outright. All `CREATE` operations are audit-logged |

**Design Philosophy (Palantir AIP-inspired):** *"Semantics must be paired with kinetics"*

Our Abacus adopts Palantir AIP's core philosophy with three key simplifications:
1. **No RDF/SPARQL/OWL** — No inference needs; a YAML catalog (`catalog.yaml`) suffices
2. **No new database** — The Object Catalog is a stable-naming layer over existing PostgreSQL tables
3. **No n8n drag-and-drop** — Conditional logic stays in Python step functions; templates only orchestrate order

**By the Numbers:**
- 10 Objects registered in `catalog.yaml` with automatic Schema consistency validation
- 13 Actions wired into workflow steps — GST reminders + inbound email pipeline fully closed-loop
- 5 Capability gaps (receiving / deduplication / completeness / import review / filing sign-off) all ✅

> **Live Demo (Free, Anonymous):** Try the ontology in action — no signup required: **[https://abacus.mengmaailabs.com](https://abacus.mengmaailabs.com)** · Watch intro: [`docs/assets/videos/abacus_demo.mp4`](docs/assets/videos/abacus_demo.mp4) (also embedded on [www.mengmaailabs.com](https://www.mengmaailabs.com))
>
> <video src="docs/assets/videos/abacus_demo.mp4" controls width="100%" poster="https://www.mengmaailabs.com/og.jpg"></video>

### Documentation

- [User Manual (Chinese)](docs/USER_GUIDE.md) — 完整中文使用说明
- [Server Installation Guide](docs/INSTALLATION.md) — English server installation & configuration

### Upgrading

> **Important**: When upgrading, **do NOT delete or overwrite** the following — they contain your data:
> - `pgsql/data/` — PostgreSQL database files
> - `config.ini` — your database connection settings
> - `license.key` — your activation key
> - `Data/` — uploaded bank statements and documents

**Option A — Use `update.bat` (recommended):**
1. Double-click `update.bat`
2. Drag the new `OurAbacus_v1.2.0_Server.zip` onto the window and press Enter
3. The script backs up your data, extracts the new version, and restores your data automatically

**Option B — Manual upgrade:**
1. Back up the 4 items above to a safe location
2. Extract the new release zip over your existing installation
3. Copy back `config.ini`, `license.key`, and `pgsql/data/` if they were overwritten
4. Run `run.bat` — the database schema upgrades automatically on first start

### System Requirements

| Item | Requirement |
|------|-------------|
| OS | Windows 10 / 11 (64-bit) |
| Database | PostgreSQL 13 (bundled portable); optionally use external PostgreSQL 15+ |
| RAM | 4 GB minimum, 8 GB recommended |
| Disk | 2 GB free space |
| AI Features | A free Google Gemini API key ([get one here](https://aistudio.google.com/apikey)) |

### Contact

| | |
|---|---|
| Email | [office@mengmaailabs.com](mailto:office@mengmaailabs.com) |
| Website | [www.mengmaailabs.com](https://www.mengmaailabs.com) |
| GitHub | [github.com/Sigebolo/AI_Accounting](https://github.com/Sigebolo/AI_Accounting) |
| Live Demo | [abacus.mengmaailabs.com](https://abacus.mengmaailabs.com) — Free, Anonymous, No Signup |

---

## 中文

### 产品介绍

**Our Abacus**（AI 小算盘）是全球首个 AI 原生 agentic 会计系统。单个 Windows 可执行文件包含：

- **内嵌 PostgreSQL 13** — 开箱即用的便携式数据库
- **Gemini AI 引擎** — 自动分类交易、提取交易对手、生成记账凭证
- **Web 界面** (FastAPI + React) — 浏览器访问 `http://localhost:8000`
- **CLI 工具** (`ourcli.exe`) — 命令行及 AI agent 自动化操作
- **100% 便携** — 无需安装 Python、PostgreSQL 或任何运行时

### 下载

> **重要提示**：请先运行 `get_id.exe` 获取机器码，联系我们获取授权文件。
> **⚠️ 切勿只下载单文件 `OurAbacus_Server.exe`** — 缺少 `pgsql` 运行时会报 `libintl-9.dll` 丢失。必须下载下方**完整 Server.zip**（含 `pgsql/` + `static/`）。

| 文件 | 大小 | 说明 |
|------|------|------|
| [OurAbacus_v1.2.0_Server.zip](https://github.com/Sigebolo/AI_Accounting/releases/download/v1.2.0/OurAbacus_v1.2.0_Server.zip) | 232 MB（2881 条目） | **完整分发包 — 推荐** · OurAbacus_Server.exe (1.16 GB) + pgsql/bin\|lib\|share + static/ · 已 zipfile 校验 |
| [OurAbacus_v1.2.0_CLI.zip](https://github.com/Sigebolo/AI_Accounting/releases/tag/v1.2.0) | — | CLI 工具（ourcli.exe + get_id.exe）— 见 Release 附件 |

> **旧版：** [v1.1.1 Server.zip (304 MB, Agentic-Accounting)](https://github.com/Sigebolo/Agentic-Accounting/releases/download/v1.1.1/OurAbacus_v1.1.1_Server.zip)

### 快速开始

1. **下载并解压** — 下载 `OurAbacus_v1.2.0_Server.zip`，解压到任意目录（如 `C:\OurAbacus`）
2. **获取机器码** — 双击运行 `get_id.exe`，弹窗显示你的唯一机器码，复制它。
3. **申请授权** — 将机器码发送至 [office@mengmaailabs.com](mailto:office@mengmaailabs.com?subject=OurAbacus%20%E6%8E%88%E6%9D%83%E7%94%B3%E8%AF%B7)，我们会在 24 小时内回复 `license.key` 授权文件。
4. **激活** — 将收到的 `license.key` 放入 `OurAbacus_Server.exe` 同一目录
5. **启动** — 双击 `run.bat`，浏览器自动打开 `http://localhost:8000`
6. **创建管理员** — 首次启动时，创建管理员账号（姓名、邮箱、密码）。

> **邮件模板**（复制粘贴即可）：
> ```
> 主题：OurAbacus 授权申请
> 
> 您好，
> 
> 请为我发送 OurAbacus 的授权文件。
> 
> 机器码：[在此粘贴你的机器码]
> 
> 谢谢！
> ```

> **提示**：如果 8000 端口被占用，编辑 `config.ini` 将 `port = 8000` 改为其他端口号，然后重启。

### 功能

| 功能 | 说明 |
|------|------|
| 银行对账单处理 | 上传 CSV 或 PDF 银行对账单；AI 自动匹配至科目表 |
| 固定资产 | 全面折旧跟踪（直线法、余额递减法、年数总和法） |
| 交易对手智能识别 | AI 学习 300+ 新西兰公司名称的匹配模式 |
| IR10 / IR4 税务申报 | 自动生成新西兰税务报表 |
| AI 聊天助手 | Gemini 驱动的会计助手 |
| 加密备份 | 通过 `backup.bat` 创建 7-Zip AES-256 加密备份 |

### 本体论 (Ontology) — 小算盘的「大脑架构」

> **一句话：** 小算盘不是又一个 AI 壳子——它用本体论把「世界有什么」和「允许怎么改」统一成一个共享语义层，**AI 只能「提议」，人类永远「拍板」**。

| 特性 | 说明 |
|------|------|
| **对象目录 (Object Catalog)** | 10 个核心业务对象（客户、GST期间、邮件、提醒、文档、银行账单、交易、科目表、提案、工作流执行），每个对象有稳定的 API 名称、主键、字段白名单和关联关系。n8n / MCP / 前端 / 工作流 共用同一套名字 |
| **动作系统 (Action System)** | 13 个经过校验、带风险级别的「动词」。AI 只能调用 `Propose*`（提案级），不能直接写库。真正执行由工作流或人工审批触发 |
| **四层风险门控** | `auto`（立即执行）→ `followup`（执行+跟进）→ `proposal`（AI 提案，人工批准）→ `human_only`（仅限人类）。过账、申报签字 = 人类专属 |
| **决策执行器 (DecisionExecutor)** | 入站邮件自动走 5 个决策节点：解析/分类 → 客户匹配 → 完整性校验 → 去重 → 完整性检查。AI 提方案，人类审批 |
| **配置化工作流** | 工作流步骤顺序从数据库加载，不改代码。改到期日？改 Rule。改步骤顺序？改 Template JSON。LLM 永远不直接触碰业务表 |
| **安全架构 (PolicyEnforcer)** | LUI 层只允许 `READ + CREATE` 操作。任何包含 `delete/update/modify` 的指令直接拒绝。所有 `CREATE` 操作强制审计 |

**设计哲学（对标 Palantir AIP）：** *“语义必须配对动能”*

小算盘的本体论借鉴 Palantir AIP 的核心理念，但做了三个关键简化：
1. **不做 RDF/SPARQL/OWL** — 无推理需求，用 YAML 目录即可
2. **不建新数据库** — 对象目录是现有 PostgreSQL 表的稳定命名层
3. **不搞 n8n 拖拽** — 条件逻辑留在 Python step 函数里，模板只管顺序

**落地数据：**
- 10 个 Object 已注册到 `catalog.yaml`，自动校验与真实 Schema 的一致性
- 13 个 Action 已接线到工作流 step，GST 催报 + 入站邮件主路径已闭环
- 5 个缺口（收件/去重/完整性/导入审/申报签字）全部 ✅

> **免费在线体验（匿名，无需注册）：** **[https://abacus.mengmaailabs.com](https://abacus.mengmaailabs.com)** · 视频简介：[`docs/assets/videos/abacus_demo.mp4`](docs/assets/videos/abacus_demo.mp4)（已嵌入官网 [www.mengmaailabs.com](https://www.mengmaailabs.com)）
>
> <video src="docs/assets/videos/abacus_demo.mp4" controls width="100%" poster="https://www.mengmaailabs.com/og.jpg"></video>

### 升级方法

> **重要提示**：升级时 **请勿删除或覆盖** 以下文件——它们包含你的数据：
> - `pgsql/data/` — PostgreSQL 数据库文件
> - `config.ini` — 数据库连接配置
> - `license.key` — 授权文件
> - `Data/` — 已上传的银行流水和单据

**方式 A — 使用 `update.bat`（推荐）：**
1. 双击 `update.bat`
2. 将新的 `OurAbacus_v1.2.0_Server.zip` 拖入窗口，按回车
3. 脚本会自动备份数据、解压新版本、恢复数据

**方式 B — 手动升级：**
1. 将上述 4 项备份到安全位置
2. 将新版 zip 解压覆盖到现有安装目录
3. 如被覆盖，手动恢复 `config.ini`、`license.key`、`pgsql/data/`
4. 运行 `run.bat` — 数据库会在首次启动时自动升级

### 系统要求

| 项目 | 要求 |
|------|------|
| 操作系统 | Windows 10 / 11（64位） |
| 数据库 | PostgreSQL 13（已内嵌便携版）；可选外接 PostgreSQL 15+ |
| 内存 | 最低 4GB，推荐 8GB |
| 硬盘 | 可用空间 2GB |
| AI 功能 | 免费 Google Gemini API Key（[点此获取](https://aistudio.google.com/apikey)） |

### 联系我们

| | |
|---|---|
| 邮箱 | [office@mengmaailabs.com](mailto:office@mengmaailabs.com) |
| 官网 | [www.mengmaailabs.com](https://www.mengmaailabs.com) |
| GitHub | [github.com/Sigebolo/AI_Accounting](https://github.com/Sigebolo/AI_Accounting) |
| 在线体验 | [abacus.mengmaailabs.com](https://abacus.mengmaailabs.com) — 免费、匿名、免注册 |

---

## License | 许可证

This software requires a valid `license.key` to operate. Contact **office@mengmaailabs.com** for licensing.

本软件需要有效的 `license.key` 方可运行。请联系 **office@mengmaailabs.com** 获取授权。
