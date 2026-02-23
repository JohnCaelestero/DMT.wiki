# DMT wiki

A Discord bot that automatically embeds media from messages and supported links, with options to refresh previously missed messages.

---

## ⚙️ Requirements

* Python **3.10+**
* A Discord bot application

**Python dependencies:**

```bash
pip install discord.py aiohttp beautifulsoup4
```

---

## 📁 Project Structure

```
project/
├── main.py            # Main bot script (includes lock/unlock commands)
├── commands/          # Command modules
│   └── refresh_server.py
│   └── lock.py
│   └── unlock.py
├── embed/             # Embed handler modules
│   ├── Attachments.py
│   ├── Instagram.py
│   ├── Pornhub.py
│   ├── Tenor.py
│   └── XV.py
├── token.txt          # Bot token (keep secret, not committed)
├── serverID.txt       # Server (guild) ID (keep secret)
└── README.md          # Project description & usage
```

---

## 🔐 Setup

### 1. Create a Discord bot

1. Go to [[Discord Developer Portal](https://discord.com/developers/applications)](https://discord.com/developers/applications)
2. Create a new application
3. Add a **Bot** user
4. Enable **Message Content Intent**
5. Copy the bot token

---

### 2. Configure secrets

Create the following files **next to `main.py`**:

**`token.txt`**

```
YOUR_BOT_TOKEN_HERE
```

**`serverID.txt`**

```
YOUR_SERVER_ID_HERE
```

---

### 3. Configure channel IDs

Inside `Pornhub.py`, update:

```python
ARCHIVE_CHANNEL_ID = YOUR_ARCHIVE_CHANNEL_ID
```

> This channel stores thumbnails permanently. Make sure it is muted as it is not meant for general consumption.

---

## ▶️ Running the bot

```bash
python main.py
```

On startup, the bot will:

* Connect to Discord
* Sync slash commands to your server
* Begin monitoring messages for media

---

## 🧠 How it works

### Attachments

* If a message contains **text + media**, the text becomes the embed title
* If a message contains **only media**, the embed has **no title**
* Multiple attachments → multiple embeds (same title if text is provided)

### Links

* Supported links are detected via regex
* Metadata (title + thumbnail) is fetched and embedded

---

## 🔁 Slash Commands

Current commands:

`/refresh_server` - Refreshes the entire server for unembedded media. \n
`/lock channel: ` - Locks a channel. \n
`/unlock channel: ` - Unlocks a channel. \n
Scans all text channels and embeds any previously missed messages.

> Requires permissions to read message history and manage messages.

---

## 🔒 Permissions Required

The bot requires:

* View Channels
* Read Message History
* Send Messages
* Embed Links
* Attach Files
* Manage Messages (optional, for cleanup)

---

## 📜 Compliance & Responsibility

* This bot **does not** host or distribute content
* All media originates from Discord users
* Server owners are responsible for:

  * Marking NSFW channels correctly
  * Moderating content
  * Complying with Discord ToS and local laws