# User Guide · 使用手册

---

## English

### First launch
On first start, Our Abacus opens the **Initial Setup** page. Create your admin account (username + password). You'll land on the dashboard.

### Main areas
| Section | What it does |
|---|---|
| **Onboarding** | Guided setup for a new client / company |
| **COA** | Chart of Accounts — NZ/AU account types with IR10 mapping |
| **Transactions** | Import, review and AI-categorize transactions |
| **General Ledger** | Full ledger view by account and period |
| **Fixed Assets** | Asset register, depreciation methods and schedules |
| **Period End** | Period-end close and adjustments |
| **Reports** | Financial reports and exports |
| **Settings** | LLM config, clients, users, system maintenance |
| **Client selector** (top right) | Switch between clients |

### Typical workflow
1. **Add a client** via Onboarding (or use the default client).
2. **Import bank statements / transactions** (CSV, PDF, or scanned via OCR).
3. **Let AI categorize** — review the suggestions; corrections train the system.
4. **Reconcile** against bank balances.
5. **Run period end** and generate **Reports**.

### Backups
- `backup.bat` creates an encrypted backup in `Backups/` (install 7-Zip for encryption).
- `restore.bat` restores from a backup (it auto-saves your current data first).
- You can also copy the whole `Data/` folder manually.

### Upgrading to a new version
1. **Keep your `Data/` folder** and your PostgreSQL database.
2. Replace the application files with the new release (keep `config.ini` and `license.key`).
3. Run `run.bat` — schema migrations run automatically.

### Stopping the app
Use the **system tray icon → Quit**. This shuts everything down cleanly with no leftover processes. (Closing the console window also stops it safely.)

---

## 中文

### 首次启动
首次启动会打开**初始化设置**页面。创建你的管理员账号（用户名 + 密码），然后进入仪表盘。

### 主要模块
| 模块 | 作用 |
|---|---|
| **Onboarding（引导）** | 新客户/公司的引导式设置 |
| **COA（科目表）** | 科目表 —— 新西兰/澳大利亚科目类型，含 IR10 映射 |
| **Transactions（交易）** | 导入、复核并用 AI 自动分类交易 |
| **General Ledger（总账）** | 按科目和期间查看完整总账 |
| **Fixed Assets（固定资产）** | 资产台账、折旧方法与折旧计划 |
| **Period End（期末）** | 期末结转与调整 |
| **Reports（报表）** | 财务报表与导出 |
| **Settings（设置）** | LLM 配置、客户、用户、系统维护 |
| **客户选择器**（右上角） | 在多个客户之间切换 |

### 典型流程
1. 通过 Onboarding **新增客户**（或使用默认客户）。
2. **导入银行流水/交易**（CSV、PDF，或扫描件经 OCR）。
3. **让 AI 分类** —— 复核建议；你的修正会训练系统。
4. 与银行余额**对账**。
5. **执行期末结转** 并生成 **报表**。

### 备份
- `backup.bat` 在 `Backups/` 生成加密备份（安装 7-Zip 可加密）。
- `restore.bat` 从备份还原（会先自动保存当前数据）。
- 你也可以手动复制整个 `Data/` 文件夹。

### 升级到新版本
1. **保留 `Data/` 文件夹** 和 PostgreSQL 数据库。
2. 用新版本替换程序文件（保留 `config.ini` 和 `license.key`）。
3. 运行 `run.bat` —— 数据库结构会自动迁移。

### 退出软件
点击**系统托盘图标 → Quit**，会干净地关闭所有进程，不留残留。（关闭控制台窗口也会安全停止。）
