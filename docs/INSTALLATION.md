# Installation Guide · 安装指南

---

## English

### 1. System requirements
- Windows 10 / 11 (64-bit)
- PostgreSQL 13 (bundled portable — no install needed; external PostgreSQL 15+ also supported)
- 4 GB RAM (8 GB recommended), 2 GB free disk
- (For AI features) a free Google Gemini API key

### 2. Download & extract
1. Download the latest `OurAbacus_vX.X.X_Server.zip` (e.g. `OurAbacus_v1.2.0_Server.zip`) from the [Releases page](../../releases/latest).
2. Right-click → **Extract All** to a simple path, e.g. `D:\OurAbacus`.
   > Extract everything — not just the `.exe`. Keep all files together.

### 3. Install PostgreSQL
- **If the release includes a `pgsql/` folder**: no installation needed — the app uses the bundled portable PostgreSQL automatically. Skip to step 4.
- **Otherwise**: double-click **`install_postgresql.bat`** and follow the prompts, **or**
- Manual: install PostgreSQL 15+ from <https://www.postgresql.org/download/windows/>.
- During setup, set a password for the `postgres` user and **remember it**.

### 4. Configure the database
1. In the extracted folder, copy **`config.ini.template`** and rename the copy to **`config.ini`**.
2. Open `config.ini` in Notepad and fill in your settings:
   ```ini
   [database]
   type=postgresql
   host=localhost
   port=5432
   user=postgres
   password=YOUR_POSTGRES_PASSWORD
   database=aica_db

   [server]
   host=0.0.0.0
   port=8000

   [llm]
   # Optional — paste your own free Gemini key to enable AI features.
   gemini_api_key=YOUR_GEMINI_API_KEY
   ```
   - Leave `gemini_api_key` blank to run without AI features.
   - The `aica_db` database is created automatically on first run.
   - **Using bundled PostgreSQL?** You can skip creating `config.ini` entirely — the app auto-generates one on first start.

### 5. Activate your free trial
See **[Trial & License](TRIAL_AND_LICENSE.md)** — in short: run `get_id.exe`, send us the Machine ID, and drop the `license.key` we send into the same folder as `run.bat`.

### 6. Start the app
- Double-click **`run.bat`**.
- A console window opens, services start, and your browser opens at **`http://localhost:8000`**.
- On first launch you'll see the **Initial Setup** page — create your admin username and password.

### 7. Everyday use
- To start: `run.bat`. To stop: use the **system tray icon → Quit** (no leftover processes).
- Your data lives in the `Data/` folder and your PostgreSQL `aica_db` database.
- Back up with `backup.bat`, restore with `restore.bat`.

---

## 中文

### 1. 系统要求
- Windows 10 / 11（64 位）
- PostgreSQL 13（内置便携版，无需安装；也支持外接 PostgreSQL 15+）
- 4 GB 内存（建议 8 GB），2 GB 可用硬盘
- （AI 功能需要）一个免费的 Google Gemini API Key

### 2. 下载与解压
1. 从 [Releases 页面](../../releases/latest) 下载最新的 `OurAbacus_vX.X.X_Server.zip`（如 `OurAbacus_v1.2.0_Server.zip`）。
2. 右键 → **全部解压** 到一个简单路径，例如 `D:\OurAbacus`。
   > 要解压全部文件，不要只解压 `.exe`，所有文件需放在一起。

### 3. 安装 PostgreSQL
- **如果发布包包含 `pgsql/` 文件夹**：无需安装，软件会自动使用内置的便携式 PostgreSQL。直接跳到第 4 步。
- **否则**：双击 **`install_postgresql.bat`** 按提示安装；**或**
- 手动：从 <https://www.postgresql.org/download/windows/> 安装 PostgreSQL 15+。
- 安装时为 `postgres` 用户设置密码，并**牢记该密码**。

### 4. 配置数据库
1. 在解压后的文件夹里，把 **`config.ini.template`** 复制一份并改名为 **`config.ini`**。
2. 用记事本打开 `config.ini`，填写你的设置：
   ```ini
   [database]
   type=postgresql
   host=localhost
   port=5432
   user=postgres
   password=你的PostgreSQL密码
   database=aica_db

   [server]
   host=0.0.0.0
   port=8000

   [llm]
   # 可选 —— 填入你自己的免费 Gemini Key 以启用 AI 功能。
   gemini_api_key=你的GeminiKey
   ```
   - `gemini_api_key` 留空则不启用 AI 功能。
   - `aica_db` 数据库会在首次启动时自动创建。
   - **使用内置 PostgreSQL？** 可以跳过创建 `config.ini`，软件首次启动时会自动生成。

### 5. 激活免费试用
详见 **[试用与授权](TRIAL_AND_LICENSE.md)**：简单说就是运行 `get_id.exe`，把机器码发给我们，把我们回复的 `license.key` 放到 `run.bat` 同一目录。

### 6. 启动软件
- 双击 **`run.bat`**。
- 会弹出一个控制台窗口，服务启动后浏览器会自动打开 **`http://localhost:8000`**。
- 首次启动会看到**初始化设置**页面 —— 创建你的管理员用户名和密码。

### 7. 日常使用
- 启动：`run.bat`。退出：点击**系统托盘图标 → Quit**（不会残留进程）。
- 数据保存在 `Data/` 文件夹和 PostgreSQL 的 `aica_db` 数据库里。
- 用 `backup.bat` 备份，用 `restore.bat` 还原。
