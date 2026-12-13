# Linux-to-Android Notification & Two-Way Messaging Tools

A reference list of tools for sending notifications from Linux to Android and reading replies back, organized by setup effort, network requirements, and privacy model. Created my gemini hydrogen (low).

---

## Quick Comparison Matrix

| Tool | Direction | Network Required | Storage & Privacy | Setup Effort |
| :--- | :--- | :--- | :--- | :--- |
| **Telegram Bot** | Two-way (Send + Poll) | Internet | Telegram Cloud (Client-Server encrypted, **not** E2EE) | Low (2-min `@BotFather` setup) |
| **ntfy** | Two-way (Send + Stream/Buttons) | Internet or Self-Hosted LAN | Ephemeral cache (~12h on `ntfy.sh`, or 0 on self-hosted) | Minimal (No account needed) |
| **KDE Connect / GSConnect** | Two-way (Desktop integration) | Same Local Wi-Fi / LAN | Direct local encrypted P2P (No external servers) | Low (App + local pairing) |
| **Gotify** | One-way (Server-to-Phone) | Internet or Self-Hosted LAN | 100% Self-Hosted (Docker / Binary) | Medium (Requires hosting server) |
| **Matrix (Element)** | Two-way (Chat + Bots) | Internet or Self-Hosted | Federated or Self-Hosted; **Full E2EE supported** | Medium (Account + sync client) |
| **Signal (`signal-cli`)** | Two-way (CLI Daemon) | Internet | **Full E2EE**; no server-side message history | High (Requires dedicated phone number) |
| **XMPP / Jabber** | Two-way (Chat + Bots) | Internet or Self-Hosted | Federated or Self-Hosted; **OMEMO E2EE** | Medium (Prosody/ejabberd or public server) |
| **Discord Bot** | Two-way (WebSockets) | Internet | Discord Cloud (Client-Server encrypted, **not** E2EE) | Low–Medium (Developer portal + WebSocket) |
| **Pushover** | One-way (Critical alerts) | Internet | Pushover Cloud | Low (~$5 one-time app purchase) |

---

## Detailed Breakdown & Quick-Start Snippets

### 1. Telegram Bot API
* **Best for:** Reliable remote alerts, rich formatting, file attachments, and simple two-way command execution without port forwarding.
* **Privacy & Storage:** Messages are stored on Telegram's cloud servers using client-server encryption (MTProto). Telegram holds the keys (Secret Chats are not available for bots). Unpolled updates queue for up to 24 hours.
* **How it works:**
  * **Send:** HTTP `POST` to `sendMessage`.
  * **Receive:** HTTP Long Polling via `getUpdates?timeout=30&offset=<NEXT_ID>`.
* **Quick Command:**
  ```bash
  # Send
  curl -s -X POST "https://api.telegram.org/bot<TOKEN>/sendMessage" \
    -d chat_id="<CHAT_ID>" -d text="Alert from Linux"

  # Read (Long Poll)
  curl -s "https://api.telegram.org/bot<TOKEN>/getUpdates?timeout=30"
  ```

---

### 2. ntfy (Public `ntfy.sh` or Self-Hosted)
* **Best for:** Zero-config CLI scripts, servers, and interactive notification buttons without creating accounts.
* **Privacy & Storage:** Public `ntfy.sh` topics are unauthenticated by default (anyone who guesses the topic name can read/write) and cached briefly (~12h). Self-hosting gives full authentication and zero third-party storage.
* **How it works:**
  * **Send:** HTTP `POST` to a topic URL.
  * **Receive:** Persistent HTTP JSON stream (no polling loop needed) or interactive Action Buttons on Android notifications.
* **Quick Command:**
  ```bash
  # Send
  curl -d "Backup finished" ntfy.sh/my_secret_topic_98234

  # Read (Real-time stream)
  curl -s "https://ntfy.sh/my_secret_topic_98234/json"
  ```

---

### 3. KDE Connect / GSConnect
* **Best for:** Local desktop-to-phone integration (notifications, clipboard sync, file sharing, remote input) over home/office Wi-Fi.
* **Privacy & Storage:** 100% local network traffic encrypted via TLS. Nothing touches the cloud.
* **How it works:** Pair devices on the same LAN and trigger pings/notifications via CLI.
* **Quick Command:**
  ```bash
  kdeconnect-cli -l
  kdeconnect-cli --device <DEVICE_ID> --ping-msg "Build finished"
  ```

---

### 4. Gotify
* **Best for:** Homelab users who want a clean, dedicated, self-hosted push notification server and Android app.
* **Privacy & Storage:** 100% self-hosted on your own infrastructure.
* **How it works:** Run the Gotify server via Docker, generate an App Token, and push messages via REST API.
* **Quick Command:**
  ```bash
  curl "http://your-server:8080/message?token=<APP_TOKEN>" \
    -F "title=Linux Alert" -F "message=Cron job done" -F "priority=5"
  ```

---

### 5. Matrix (via Element Android App)
* **Best for:** Open-source federated messaging with **true end-to-end encryption (E2EE)** between your Linux scripts and your phone.
* **Privacy & Storage:** You can use a public homeserver (like `matrix.org`) or self-host Synapse/Conduit. Supports full E2EE so the server cannot read message contents.
* **How it works:** Create a dedicated bot account and use Matrix's client-server `/sync` long-polling API (or libraries like `matrix-nio` in Python).

---

### 6. Signal (`signal-cli`)
* **Best for:** Maximum security and strict **end-to-end encryption** with zero cloud message retention.
* **Privacy & Storage:** Full Signal Protocol E2EE; messages are only stored locally on your devices.
* **How it works:** Run `signal-cli` in daemon mode (`JSON-RPC` or `D-Bus`) on Linux. *Caveat:* Requires registering a separate phone number for the Linux bot/account.

---

### 7. XMPP / Jabber (via Conversations Android App)
* **Best for:** Lightweight, battery-friendly, decentralized two-way messaging with **OMEMO end-to-end encryption**.
* **Privacy & Storage:** Federated or self-hosted (`Prosody`, `ejabberd`). Supports OMEMO E2EE.
* **How it works:** Connect a lightweight Python script (`slixmpp`) or CLI tool (`sendxmpp`) over a persistent TCP stream.

---

### 8. Discord Bot
* **Best for:** Rich embeds, organized channels/threads, and interactive buttons if you already keep Discord open on Android.
* **Privacy & Storage:** Stored on Discord's cloud servers (not E2EE).
* **How it works:** Send messages via simple Webhook URLs, or connect a bot over a persistent WebSocket Gateway to listen for commands.

---

### 9. Pushover
* **Best for:** Mission-critical server alerts that need to bypass Android Do Not Disturb with repeating high-priority alarms.
* **Privacy & Storage:** Stored on Pushover's cloud servers.
* **How it works:** Simple HTTP `POST` API with priority levels (`-2` to `2`). Requires a one-time ~$5 app license on Android.

---

## Topics to Explore in Separate Chats
- [ ] **Telegram Bot:** Setting up two-way command execution safely (whitelisting `chat_id`, running as a `systemd` service).
- [ ] **ntfy:** Self-hosting `ntfy` with Docker + authentication, or using interactive Android Action Buttons.
- [ ] **Matrix / XMPP / Signal:** Setting up an end-to-end encrypted Linux-to-Android bridge.
- [ ] **KDE Connect:** Automating local desktop scripts and custom commands from Android.
