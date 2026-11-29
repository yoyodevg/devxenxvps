<div align="center">

# ☁️ DevXenX VPS

### 🚀 Your Telegram-Powered Script Hosting Platform

**Deploy • Manage • Monitor • Control**

[![Telegram Channel](https://img.shields.io/badge/Telegram-Updates-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Dev_Exploits)
[![Telegram Bot](https://img.shields.io/badge/Launch-Bot-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/devxenxdeploybot)

</div>

---

## 🌟 About DevXenX VPS

**DevXenX VPS** is a Telegram-based script hosting bot designed to help users upload, deploy, and manage supported projects directly through Telegram.

Whether you're working with Python scripts, JavaScript files, or ZIP-based projects, DevXenX VPS provides a convenient Telegram interface for managing your deployments.

## ✨ Key Features

- 🐍 Python script support (`.py`)
- 🟨 JavaScript file support (`.js`)
- 📦 ZIP project uploads
- ▶️ Start and run supported projects
- ⏹️ Stop and restart processes
- 📋 View logs and deployment information
- 🛠️ Admin controls and user management
- 📢 Configurable Telegram updates channel
- 🌐 Render deployment configuration included

> Feature availability depends on the project configuration and hosting environment.

## 🧰 Tech Stack

- **Language:** Python
- **Interface:** Telegram Bot
- **Project formats:** `.py`, `.js`, `.zip`
- **Deployment template:** Render Blueprint (`render.yaml`)

## ⚙️ Environment Configuration

Create a `.env` file in the project root, or add these values under your Render service's Environment settings.

```env
# Required
BOT_TOKEN=YOUR_NEW_TELEGRAM_BOT_TOKEN
ADMIN_ID=YOUR_NUMERIC_TELEGRAM_USER_ID

# Optional
OWNER_USERNAME=devxenx
CHANNEL_LINK=https://t.me/Dev_Exploits
```

| Variable | Required | Description |
|---|---:|---|
| `BOT_TOKEN` | ✅ Yes | Telegram bot token from [@BotFather](https://t.me/BotFather) |
| `ADMIN_ID` | ✅ Yes | Numeric Telegram user ID of the administrator |
| `OWNER_USERNAME` | No | Owner username without `@` |
| `CHANNEL_LINK` | No | Telegram updates channel URL |

🔐 **Security:** Never publish your real `.env` file, bot token, or private credentials. If a token is exposed, revoke it through @BotFather and generate a new one.

## 📱 Run Locally / Termux

```bash
pip install -r requirements.txt
cp .env.example .env
# Edit .env and add your credentials, then run:
python main.py
```

## ☁️ Deploy on Render

1. 📤 Upload the project to a GitHub repository.
2. 🔗 Sign in to [Render](https://render.com/).
3. ➕ Select **New + → Blueprint**.
4. 📁 Connect the GitHub repository containing `render.yaml`.
5. 🔐 Add your `BOT_TOKEN` and `ADMIN_ID` in the service Environment settings.
6. 📢 Set `CHANNEL_LINK` to your Telegram channel URL, if different from the default.
7. 🚀 Start the deployment and review the Render logs.

The included `render.yaml` provides the deployment configuration. Check the Render logs to confirm that the application starts correctly.

## 📁 Project Structure

```text
DevXenX_VPS/
├── main.py           # Main Telegram bot application
├── requirements.txt  # Python dependencies
├── render.yaml       # Render deployment blueprint
├── .env.example      # Environment variable template
├── .gitignore        # Keeps secrets and runtime files out of Git
└── README.md         # Project documentation
```

## ⚠️ Important Hosting & Security Notes

- 🚨 This bot can run scripts uploaded by users. Only allow trusted users and review the code-execution design before making the bot public.
- 🔒 Uploaded scripts may be able to access files, network resources, and environment variables available to the hosting process. Do not store valuable secrets in an environment where untrusted scripts can run.
- 💾 Render's default filesystem may be ephemeral. Uploaded files and SQLite data can be lost after restarts or redeployments unless persistent storage and backups are configured.
- 💤 Free hosting services may sleep or have usage limits. Check the current hosting provider plan and limitations.
- 🧪 Test deployments with non-sensitive sample projects before using important data.

## 🤝 Connect With DevXenX

Stay connected for updates, announcements, support, and new projects.

| Platform | Official Link |
|---|---|
| ✈️ Telegram Updates Channel | [t.me/Dev_Exploits](https://t.me/Dev_Exploits) |
| 🤖 DevXenX VPS Bot | [t.me/devxenxdeploybot](https://t.me/devxenxdeploybot) |
| 👨‍💻 Telegram Owner | [@devxenx](https://t.me/devxenx) |
| 📢 WhatsApp Channel | [Follow on WhatsApp](https://whatsapp.com/channel/0029VbDpg0e7j6g0DZrTLh2X) |
| ▶️ YouTube | [youtube.com/@devxenx](https://youtube.com/@devxenx) |
| 📸 Instagram | [@devxenx](https://instagram.com/devxenx) |
| 💬 Discord | [Open Discord](https://discord.com/app) |
| 𝕏 X (Twitter) | [@devxenx](https://x.com/devxenx) |

## 💙 Support the Project

If you find **DevXenX VPS** useful:

- ⭐ Star the repository on GitHub.
- 📢 Share the project with your community.
- 🔔 Join the Telegram channel for updates.
- 🛠️ Report bugs with clear steps to reproduce them.

---

<div align="center">

### ☁️ DevXenX VPS

**FAST • SECURE • RELIABLE • POWERFUL**

Made for builders. Powered by DevXenX.

[Telegram](https://t.me/Dev_Exploits) • [YouTube](https://youtube.com/@devxenx) • [Instagram](https://instagram.com/devxenx)

</div>
