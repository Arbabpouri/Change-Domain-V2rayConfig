🌐 **English** · [فارسی](README.fa.md)

# V2Ray Domain Changer Telegram Bot

A Telegram bot built with Telethon that replaces domains in `vmess://` and `vless://` V2Ray configuration links based on preconfigured domain pairs and checks server latency via ICMP ping.

![Python](https://img.shields.io/badge/Python-3-blue?logo=python&logoColor=white)
![Telethon](https://img.shields.io/badge/Telethon-Telegram%20Bot-26A5E4?logo=telegram&logoColor=white)

## Features

- **VMess (`vmess://`) Domain Swapping**: Decodes Base64-encoded `vmess://` configs, looks up the `host` field in configured domain pairs, swaps it with the paired domain, and re-encodes the config.
- **VLESS (`vless://`) Domain Swapping**: Parses the `host=` parameter from `vless://` URLs, swaps it with the paired domain from `config/config.json`, and returns the updated link.
- **Latency Check**: Pings the target host using `pythonping` and reports the average round-trip time (ms) or `❗️ OFF` if unreachable.
- **Interactive Telegram Menu**: Private-chat keyboard menu with **Receive Server** (`💢 دریافت سرور 💢`), **Cancel** (`❌ کنسل کردن ❌`), and **Support** (`👨‍💻 پشتیبانی 👨‍💻`) buttons (Persian UI).
- **Logging**: Appends runtime logs to `log.txt`.

## Tech Stack

- **Language**: Python 3
- **Telegram Client**: [Telethon](https://docs.telethon.dev/)
- **Network Diagnostics**: [pythonping](https://pypi.org/project/pythonping/)

## Project Structure

```text
Change-Domain-V2rayConfig/
├── config/
│   └── config.json      # Bot credentials, admin username, and domain pairs
├── main.py              # Telethon bot, config parsers, and ping logic
├── README.md            # English documentation
└── README.fa.md         # Persian documentation
```

## Getting Started

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Arbabpouri/Change-Domain-V2rayConfig.git
   cd Change-Domain-V2rayConfig
   ```

2. **Install dependencies**:
   ```bash
   pip3 install telethon pythonping
   ```
   > **Note:** If `telethon` or `pythonping` is missing at startup, `main.py` also attempts to install them automatically via `pip3`.

3. **Configure the bot** by editing `config/config.json` (see [Configuration](#configuration)).

## Configuration

Edit `config/config.json` before running the bot:

| Key | Type | Description |
| --- | --- | --- |
| `ApiID` | `integer` | Telegram API ID from [my.telegram.org](https://my.telegram.org) |
| `ApiHash` | `string` | Telegram API Hash from [my.telegram.org](https://my.telegram.org) |
| `Token` | `string` | Telegram Bot Token from `@BotFather` |
| `AdminUsername` | `string` | Telegram username (without `@`) linked by the Support button |
| `server_start_with` | `array[string]` | Config prefix list defined in `config/config.json` |
| `hosts` | `array[[string, string]]` | Pairs of domains to swap between when a config's `host` matches either entry |

Example `config/config.json`:

```json
{
    "ApiID": 123456,
    "ApiHash": "your_api_hash",
    "Token": "your_bot_token",
    "AdminUsername": "your_support_username",
    "server_start_with": ["vmess://"],
    "hosts": [
        ["old.example.com", "new.example.com"]
    ]
}
```

## Usage

Start the bot:

```bash
python3 main.py
```

In a private chat with the bot on Telegram:

- `/start` — Opens the main menu.
- **💢 دریافت سرور 💢** — Prompts you to send a `vmess://` or `vless://` config link; replies with the updated config in a tap-to-copy block and its ping status.
- **❌ کنسل کردن ❌** — Exits the server input state and returns to the main menu.
- **👨‍💻 پشتیبانی 👨‍💻** — Sends a button linking directly to `https://t.me/<AdminUsername>`.
