# Linux-to-Android Notification & Two-Way Messaging Tools

A reference list of tools for sending notifications from Linux to Android and reading replies back, organized by setup effort, network requirements, and privacy model. Created my gemini hydrogen (low).

**Filter:** notifications must reach the phone through Google's push service (Firebase Cloud Messaging, FCM), so no app keeps its own always-on connection and drains battery. Tools that fail this rule are kept in [archived_tools.md](archived_tools.md).

---

## Quick Comparison Matrix

| Tool | Direction | FCM delivery | Network Required | Storage & Privacy | Setup Effort |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Telegram Bot** | Two-way (Send + Poll) | Yes (Play Store app) | Internet | Telegram Cloud (Client-Server encrypted, **not** E2EE) | Low (2-min `@BotFather` setup) |
| **ntfy (public `ntfy.sh`)** | Two-way (Send + Stream/Buttons) | Yes, only on `ntfy.sh` with *instant delivery* off (Play Store app) | Internet | Ephemeral cache (~12h on `ntfy.sh`) | Minimal (No account needed) |
| **Matrix (Element)** | Two-way (Chat + Bots) | Yes (Play Store app) | Internet or Self-Hosted | Federated or Self-Hosted; **Full E2EE supported** | Medium (Account + sync client) |
| **Signal (`signal-cli`)** | Two-way (CLI Daemon) | Yes (Play Store app) | Internet | **Full E2EE**; no server-side message history | High (Requires dedicated phone number) |
| **Discord Bot** | Two-way (WebSockets) | Yes | Internet | Discord Cloud (Client-Server encrypted, **not** E2EE) | Low–Medium (Developer portal + WebSocket) |
| **Pushover** | One-way (Critical alerts) | Yes | Internet | Pushover Cloud | Low (~$5 one-time app purchase) |
| **Join (joaoapps)** | Two-way (Push + Tasker commands) | Yes (device IDs are FCM registrations) | Internet | Join servers (Google App Engine); **not** E2EE | Low (App + API key) |
| **Pushbullet** | Two-way (Push + Stream API) | Yes | Internet | Pushbullet Cloud; optional E2EE for mirrored notifications | Low (Account + access token) |
| **Home Assistant Companion** | Two-way (Actionable notifications) | Yes (full Play Store flavor, default) | Internet (via Nabu Casa relay) | Your HA server + Firebase relay | High (Requires running Home Assistant) |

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

### 2. ntfy (public `ntfy.sh`)
* **Best for:** Zero-config CLI scripts, servers, and interactive notification buttons without creating accounts.
* **FCM caveat:** Only the Play Store app subscribed to `ntfy.sh` uses FCM, and only with *instant delivery* turned off. A self-hosted server, instant delivery, or the F-Droid build all keep a constant connection open, which fails the battery rule.
* **Privacy & Storage:** Public `ntfy.sh` topics are unauthenticated by default (anyone who guesses the topic name can read/write) and cached briefly (~12h). Use a long random topic name, or an `ntfy.sh` account with access control.
* **How it works:**
  * **Send:** HTTP `POST` to a topic URL.
  * **Receive (desktop side):** Persistent HTTP JSON stream (no polling loop needed), or interactive Action Buttons on Android notifications that call back an HTTP endpoint.
* **Quick Command:**
  ```bash
  # Send
  curl -d "Backup finished" ntfy.sh/my_secret_topic_98234

  # Read (Real-time stream)
  curl -s "https://ntfy.sh/my_secret_topic_98234/json"
  ```

---

### 3. Matrix (via Element Android App)
* **Best for:** Open-source federated messaging with **true end-to-end encryption (E2EE)** between your Linux scripts and your phone.
* **Privacy & Storage:** You can use a public homeserver (like `matrix.org`) or self-host Synapse/Conduit. Supports full E2EE so the server cannot read message contents.
* **How it works:** Create a dedicated bot account and use Matrix's client-server `/sync` long-polling API (or libraries like `matrix-nio` in Python).

---

### 4. Signal (`signal-cli`)
* **Best for:** Maximum security and strict **end-to-end encryption** with zero cloud message retention.
* **Privacy & Storage:** Full Signal Protocol E2EE; messages are only stored locally on your devices.
* **How it works:** Run `signal-cli` in daemon mode (`JSON-RPC` or `D-Bus`) on Linux. *Caveat:* Requires registering a separate phone number for the Linux bot/account.

---

### 5. Discord Bot
* **Best for:** Rich embeds, organized channels/threads, and interactive buttons if you already keep Discord open on Android.
* **Privacy & Storage:** Stored on Discord's cloud servers (not E2EE).
* **How it works:** Send messages via simple Webhook URLs, or connect a bot over a persistent WebSocket Gateway to listen for commands.

---

### 6. Pushover
* **Best for:** Mission-critical server alerts that need to bypass Android Do Not Disturb with repeating high-priority alarms.
* **Privacy & Storage:** Stored on Pushover's cloud servers.
* **How it works:** Simple HTTP `POST` API with priority levels (`-2` to `2`). Requires a one-time ~$5 app license on Android.

---

### 7. Join (by joaoapps)
* **Best for:** Pushing notifications, URLs, clipboard and files to the phone, and triggering **Tasker** tasks on Android from a desktop script.
* **Privacy & Storage:** Goes through Join's servers on Google App Engine and FCM; not E2EE.
* **How it works:**
  * **Send:** HTTP `GET`/`POST` to `sendPush` with your API key and a device ID (list them with `listDevices`).
  * **Reply back:** From Android, push to the desktop's Join device (browser extension or desktop app), or have Tasker call any HTTP endpoint on the desktop.
* **Quick Command:**
  ```bash
  # List devices
  curl -s "https://joinjoaomgcd.appspot.com/_ah/api/registration/v1/listDevices?apikey=<APIKEY>"

  # Send
  curl -s "https://joinjoaomgcd.appspot.com/_ah/api/messaging/v1/sendPush" \
    --data-urlencode "apikey=<APIKEY>" --data-urlencode "deviceId=<DEVICE_ID>" \
    --data-urlencode "title=Linux Alert" --data-urlencode "text=Build finished"
  ```

---

### 8. Pushbullet
* **Best for:** The classic cross-device push service: notes, links and files to the phone, plus notification mirroring.
* **Privacy & Storage:** Stored on Pushbullet's cloud. Optional end-to-end encryption covers mirrored notifications and SMS, not ordinary pushes.
* **Pricing caveat:** Free tier has limits (e.g. monthly SMS replies); some features need a Pro subscription.
* **How it works:**
  * **Send:** HTTP `POST` to `/v2/pushes` with an access token.
  * **Reply back:** The desktop listens on Pushbullet's real-time stream (WebSocket) and reacts to pushes sent from the phone. The always-on connection is on the desktop, so it costs the phone nothing.
* **Quick Command:**
  ```bash
  curl -s -u "<ACCESS_TOKEN>:" -X POST https://api.pushbullet.com/v2/pushes \
    -H "Content-Type: application/json" \
    -d '{"type":"note","title":"Linux Alert","body":"Build finished"}'
  ```

---

### 9. Home Assistant Companion App
* **Best for:** Anyone already running Home Assistant. Rich actionable notifications (buttons, text replies) that trigger automations back on the server.
* **FCM caveat:** Only the full Play Store flavor uses FCM, with the persistent connection setting left at "Never". The minimal (no-Google) flavor and "local push" keep a WebSocket open, which fails the battery rule. FCM delivery is relayed by Nabu Casa and is rate-limited per day.
* **How it works:** A desktop script calls the HA REST API (or a webhook) to run `notify.mobile_app_<phone>`; tapping an action or typing a reply fires an event back in Home Assistant.

---

## Topics to Explore in Separate Chats
- [ ] **Telegram Bot:** Setting up two-way command execution safely (whitelisting `chat_id`, running as a `systemd` service).
- [ ] **ntfy:** Using interactive Android Action Buttons on `ntfy.sh` to send replies back to the desktop.
- [ ] **Matrix / Signal:** Setting up an end-to-end encrypted Linux-to-Android bridge.
- [ ] **Join:** Two-way automation with Tasker (desktop triggers a phone task, phone calls back the desktop).
