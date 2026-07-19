# Trial & License · 试用与授权

---

## English

Our Abacus is **free to try**. The trial is unlocked with a `license.key` file that is tied to your computer.

### How to activate your trial
1. Extract the release and open the folder.
2. Double-click **`get_id.exe`**. A window shows your unique **Machine ID** (a 16-character code).
3. Copy that Machine ID and **send it to us** (see contact below).
4. We send you back a **`license.key`** file.
5. Place `license.key` in the main folder — the same folder as `run.bat`.
6. Start `run.bat`. The trial is now active.

> The license is locked to the machine that generated the Machine ID. If you move to a new computer, request a new key.

### Enabling AI features (your own free Gemini key)
AI categorization, OCR and the assistant use Google Gemini. For the trial you provide **your own free key** — your usage stays on your own Google account.

1. Go to <https://aistudio.google.com/apikey> and sign in with a Google account.
2. Click **Create API key** and copy it.
3. Paste it into `config.ini` under `[llm] gemini_api_key=...` and save.
4. Restart `run.bat`.

> You can use the app without a Gemini key — AI features will simply be disabled.

### Contact / getting a key
- **Email:** Info@mengmaailabs.com
- Please include your **Machine ID** from `get_id.exe`.

---

## 中文

Our Abacus **可免费试用**。试用通过一个与你电脑绑定的 `license.key` 文件解锁。

### 如何激活试用
1. 解压发行包并打开文件夹。
2. 双击 **`get_id.exe`**，窗口会显示你的专属 **机器码**（16 位字符）。
3. 复制该机器码并**发送给我们**（见下方联系方式）。
4. 我们会回复你一个 **`license.key`** 文件。
5. 把 `license.key` 放到主目录 —— 即 `run.bat` 所在的文件夹。
6. 启动 `run.bat`，试用即激活。

> 授权与生成机器码的那台电脑绑定。换电脑请重新申请新的 key。

### 启用 AI 功能（使用你自己的免费 Gemini Key）
AI 分类、OCR 和助手功能使用 Google Gemini。试用阶段请使用**你自己的免费 Key**，用量计入你自己的 Google 账号。

1. 打开 <https://aistudio.google.com/apikey>，用 Google 账号登录。
2. 点击 **Create API key（创建 API 密钥）** 并复制。
3. 粘贴到 `config.ini` 的 `[llm] gemini_api_key=...` 并保存。
4. 重新运行 `run.bat`。

> 不填 Gemini Key 也能使用本软件，只是 AI 功能会被禁用。

### 联系方式 / 获取 Key
- **邮箱：** Info@mengmaailabs.com
- 请附上 `get_id.exe` 显示的**机器码**。
