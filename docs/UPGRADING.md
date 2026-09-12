# Upgrading · 升级指南

---

## English

> **⚠ CRITICAL: NEVER delete or overwrite the `pgsql/data/` folder.**
> This folder contains your entire database. If you delete or overwrite it, **ALL your accounting data will be permanently lost** and cannot be recovered.
> You are responsible for backing up your data before any upgrade.

### Your data is safe
All your accounting data is stored in:
- **`pgsql/data/`** — database (automatically preserved)
- **`Data/`** — uploaded bank statements, PDFs, etc.
- **`config.ini`** — your connection settings
- **`license.key`** — your trial license

New versions only replace the program files. Your data is never touched.

---

### Step 1 — Back up (2 minutes)

1. Make sure the server is running (you see the console window).
2. Double-click **`backup.bat`**.
3. Wait for the green message: `[SUCCESS] Encrypted backup: Backups\FullBackup_xxxx.7z`
4. Your data is now backed up.

---

### Step 2 — Download the new version

1. Go to: https://github.com/Sigebolo/AI_Accounting/releases
2. Click the latest **`OurAbacus_vX.X.X_Server.zip`** (e.g. `OurAbacus_v1.2.0_Server.zip`) to download.
3. Remember where it saved (usually `Downloads` folder).

---

### Step 3 — Upgrade

**Option A: Automatic (recommended)**

1. Open your Our Abacus install folder (where `run.bat` is).
2. Double-click **`update.bat`**.
3. A black window opens asking for the zip file path.
4. **Drag the new zip file** from your Downloads folder into the black window.
5. Press **Enter** on your keyboard.
6. Wait for "Starting the app..." — done!

**Option B: Manual (if update.bat doesn't work)**

1. Right-click the system tray icon (bottom-right of screen) → **Quit**.
2. Open your Our Abacus install folder.
3. Extract the new zip file **into this folder** → choose "Replace all files".
4. **DO NOT delete or replace the `pgsql/data/` folder.**
5. Double-click `run.bat` to start.

---

### What happens after upgrade?

- First start takes ~30 seconds (database migration runs automatically).
- Your browser opens at `http://localhost:8000` as usual.
- All your data, settings, and license are exactly where you left them.

---

## 中文

> **⚠ 重要：绝对不要删除或覆盖 `pgsql/data/` 文件夹。**
> 这个文件夹包含你的全部数据库。如果删除或覆盖，**所有会计数据将永久丢失，无法恢复**。
> 升级前备份数据是你的责任。

### 你的数据是安全的
所有会计数据保存在：
- **`pgsql/data/`** — 数据库（自动保留）
- **`Data/`** — 上传的银行流水、PDF 等
- **`license.key`** — 你的试用授权

新版本只替换程序文件，你的数据不会被动。

---

### 第 1 步 — 备份（2 分钟）

1. 确保服务正在运行（能看到黑色控制台窗口）。
2. 双击 **`backup.bat`**。
3. 等待绿色提示：`[SUCCESS] Encrypted backup: Backups\FullBackup_xxxx.7z`
4. 备份完成。

---

### 第 2 步 — 下载新版本

1. 打开：https://github.com/Sigebolo/AI_Accounting/releases
2. 点击最新的 **`OurAbacus_vX.X.X_Server.zip`**（如 `OurAbacus_v1.2.0_Server.zip`）下载。
3. 记住保存位置（通常是"下载"文件夹）。

---

### 第 3 步 — 升级

**方式 A：自动升级（推荐）**

1. 打开 Our Abacus 的安装文件夹（就是有 `run.bat` 的那个文件夹）。
2. 双击 **`update.bat`**。
3. 黑色窗口会问你新 zip 文件的路径。
4. 把下载好的新 zip 文件从"下载"文件夹**拖进**黑色窗口。
5. 按键盘上的 **Enter** 键。
6. 等待出现 "Starting the app..." —— 升级完成！

**方式 B：手动升级（如果自动升级不行）**

1. 右键点击屏幕右下角的系统托盘图标 → **Quit**。
2. 打开 Our Abacus 安装文件夹。
3. 把新 zip 文件解压**到这个文件夹** → 选择"替换所有文件"。
4. **绝对不要删除或覆盖 `pgsql/data/` 文件夹。**
5. 双击 `run.bat` 启动。

---

### 升级后会发生什么？

- 首次启动约需 30 秒（数据库自动迁移）。
- 浏览器照常打开 `http://localhost:8000`。
- 你的所有数据、设置、授权都在原来的位置。
