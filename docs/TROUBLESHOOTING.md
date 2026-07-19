# Troubleshooting · 常见问题

---

## English

**The browser doesn't open / can't reach `http://localhost:8000`**
- Make sure no other program is using **port 8000**.
- Wait ~10–20 seconds after starting; first launch initializes the database.
- Open `http://localhost:8000` manually in your browser.

**"config.ini not found"**
- Copy `config.ini.template` to `config.ini` and fill in your database settings.

**"Database connection failed"**
1. Make sure PostgreSQL is installed and running.
2. Check the `password` in `config.ini` matches your `postgres` password.
3. Confirm `host`/`port` (default `localhost:5432`).

**License / trial not active**
- Confirm `license.key` is in the same folder as `run.bat`.
- The key is tied to your machine. If you changed computers, request a new key (see [Trial & License](TRIAL_AND_LICENSE.md)).

**AI features don't work**
- Add your own Gemini key under `[llm] gemini_api_key=` in `config.ini` and restart.
- Get a free key at <https://aistudio.google.com/apikey>.

**Antivirus flags the `.exe`**
- The executables are custom-built and unsigned; some antivirus may warn. Add an exclusion / "Allow".

**The Initial Setup page doesn't appear**
- It only shows when no users exist. To reset, drop and recreate the `ourabacus` database (this erases data — back up first).

**Leftover process / port stuck after closing**
- This is fixed in the current version: closing the tray (Quit) or the window shuts the server down cleanly. If you ever see a stuck process, end `SmartAbacus_Server.exe` in Task Manager.

---

## 中文

**浏览器没打开 / 打不开 `http://localhost:8000`**
- 确认没有其他程序占用 **8000 端口**。
- 启动后等约 10–20 秒；首次启动需要初始化数据库。
- 手动在浏览器打开 `http://localhost:8000`。

**提示 "config.ini not found"**
- 把 `config.ini.template` 复制为 `config.ini` 并填好数据库设置。

**提示 "Database connection failed"（数据库连接失败）**
1. 确认 PostgreSQL 已安装并正在运行。
2. 检查 `config.ini` 里的 `password` 与 `postgres` 密码一致。
3. 确认 `host`/`port`（默认 `localhost:5432`）。

**授权 / 试用未激活**
- 确认 `license.key` 与 `run.bat` 在同一文件夹。
- key 与机器绑定。换电脑请重新申请（见 [试用与授权](TRIAL_AND_LICENSE.md)）。

**AI 功能不可用**
- 在 `config.ini` 的 `[llm] gemini_api_key=` 填入你自己的 Gemini Key 并重启。
- 免费获取：<https://aistudio.google.com/apikey>。

**杀毒软件拦截 `.exe`**
- 可执行文件是定制编译且未签名，部分杀毒软件会告警。请添加信任 / 放行。

**初始化设置页面不出现**
- 该页面仅在没有任何用户时显示。如需重置，可删除并重建 `ourabacus` 数据库（会清空数据，请先备份）。

**关闭后进程残留 / 端口被占用**
- 当前版本已修复：通过托盘 Quit 或关闭窗口都会干净关闭服务。若仍遇到卡住的进程，可在任务管理器结束 `SmartAbacus_Server.exe`。
