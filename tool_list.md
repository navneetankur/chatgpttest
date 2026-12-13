# Linux-to-Android Notification & Two-Way Messaging Tools

A reference list of tools for sending notifications from Linux to Android and reading replies back, organized by setup effort, network requirements, and privacy model. Created my gemini hydrogen (low).

**Filter:** notifications must reach the phone through Google's push service (Firebase Cloud Messaging, FCM), so no app keeps its own always-on connection and drains battery. Tools that fail this rule are kept in [archived_tools.md](archived_tools.md).

---

## Quick Comparison Matrix

| Tool | Direction | FCM delivery | Network Required | Storage & Privacy | Setup Effort |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Telegram Bot** | Two-way (Send + Poll) | Yes (Play Store app) | Internet | Telegram Cloud (Client-Server encrypted, **not** E2EE) | Low (2-min `@BotFather` setup) |
| **ntfy (public `ntfy.sh`)** | Two-way (Send + Stream/Buttons) | Yes, only on `ntfy.sh` with *instant delivery* off (Play Store app) | Internet | Ephemeral cache (~12h on `ntfy.sh`) | Minimal (No account needed) |
| **Matrix (Element X)** | Two-way (Chat + Bots) | Yes (Element X, Play Store) | Internet or Self-Hosted | Federated or Self-Hosted; **Full E2EE supported** | Medium–High (bot account + cross-signing) |
| **Signal (`signal-cli`)** | Two-way (CLI Daemon) | Yes (Play Store app) | Internet | **Full E2EE**; no server-side message history | High (Requires dedicated phone number) |
| **Discord Bot** | Two-way (WebSockets) | Yes | Internet | Discord Cloud (Client-Server encrypted, **not** E2EE) | Low–Medium (Developer portal + WebSocket) |
| **Pushover** | One-way (+ acknowledge / Tasker send-back) | Yes (Play Store app) | Internet | Pushover Cloud; **optional E2EE** (desktop → phone) | Low ($4.99 per receiving platform) |
| **Join (joaoapps)** | Two-way (Push + Tasker commands) | Yes (device IDs are FCM registrations) | Internet | Join servers (Google App Engine); **optional** client-side AES (password), raw API calls plaintext | Low (App + API key) |
| **Pushbullet** | Two-way (Push + Stream API) | Yes | Internet | Pushbullet Cloud; E2EE only for mirrored notifications/clipboard/SMS, **not** pushes | Low (Account + access token; free tier 500 pushes/month) |
| **Home Assistant Companion** | Two-way (Actionable notifications) | Yes (full Play Store flavor, default) | Internet (via Nabu Casa relay) | Your HA server + Firebase relay | High (Requires running Home Assistant) |

---

## Detailed Breakdown & Quick-Start Snippets

### 1. Telegram Bot API
* **Best for:** Reliable remote alerts, rich formatting, file attachments, and simple two-way command execution without port forwarding.
* **Verdict:** ✅ primary, ✅ reply from phone, ⚠️ connecting any two devices (one bot per device; bot-to-bot DMs since May 2026), ⚠️ Tasker (no plugin: react to the notification; phone→desktop via a separate phone bot or notification reply), ❌ encryption (not E2EE).
* **Full details:** setup, working send/receive scripts and limits are in [tools/telegram.md](tools/telegram.md).

---

### 2. ntfy (public `ntfy.sh`)
* **Best for:** Zero-config CLI scripts, servers, and interactive notification buttons without creating accounts.
* **Verdict:** ✅ primary (public server, instant delivery off), ⚠️ reply from phone (buttons yes, inline free text no), ✅ connecting any two devices, ✅ Tasker (best so far: official `MESSAGE_RECEIVED` / `SEND_MESSAGE` intents and `broadcast` buttons), ❌ encryption (not E2EE; passes through ntfy.sh and Firebase).
* **Full details:** FCM setup rules, working send/receive scripts and limits are in [tools/ntfy.md](tools/ntfy.md).

---

### 3. Matrix (via Element Android App)
* **Best for:** Open-source federated messaging with **true end-to-end encryption (E2EE)** between your Linux scripts and your phone.
* **Verdict:** ✅ primary (Element X from Play Store, FCM), ✅ reply from phone (free text), ✅ connecting any two devices, ⚠️ Tasker (notification only; phone→desktop only by notification reply, since raw API calls can't encrypt), ✅ encryption (first tool to pass). ⚠️ Highest setup effort so far: the bot's device must be cross-signed (mandatory in Element since April 2026), so use `matrix-commander-rs`, not `matrix-nio`.
* **Full details:** app choice, verification, working send/receive commands and limits are in [tools/matrix.md](tools/matrix.md).

---

### 4. Signal (`signal-cli`)
* **Best for:** Maximum security and strict **end-to-end encryption** with zero cloud message retention.
* **Verdict:** ✅ primary (Play Store app, FCM wake-up with no payload), ✅ reply from phone (free text), ✅ connecting any two devices (groups; extra desktops as linked devices), ⚠️ Tasker (notification only; phone→desktop by notification reply, stays E2EE), ✅ encryption (strongest so far: E2EE + sealed sender). ⚠️ Needs a second phone number for the bot; linking to your own number avoids that but may not notify (unconfirmed). `signal-cli` must be kept updated (~3-month expiry).
* **Full details:** both setup routes, working send/receive commands and limits are in [tools/signal.md](tools/signal.md).

---

### 5. Discord Bot
* **Best for:** Rich embeds, organized channels/threads, and interactive buttons if you already keep Discord open on Android.
* **Verdict:** ✅ primary (Play Store app, FCM; DMs always notify), ✅ reply from phone (free text **and** buttons — first tool with both), ✅ connecting any two devices (private server, channel per device), ⚠️ Tasker (no plugin: phone→desktop via HTTP Request to a webhook; desktop→phone by reacting to the Discord notification), ❌ encryption (not E2EE; Discord's DAVE E2EE covers calls only, no plans for text).
* **Full details:** webhook vs bot setup, working send/receive scripts and limits are in [tools/discord.md](tools/discord.md).

---

### 6. Pushover
* **Best for:** Mission-critical alerts that must get through: priority levels, emergency repeat-until-acknowledged, Do Not Disturb bypass.
* **Verdict:** ✅ primary (Play Store app, FCM), ❌ reply from phone (no reply UI; only emergency *Acknowledge* or Tasker sending a message back), ⚠️ connecting any two devices (Linux receives via Open Client, needs $4.99 Desktop license), ✅ Tasker (built-in event plugin with message variables, best receive side so far), ✅ encryption desktop → phone (optional E2EE with your own AES key; shared key, phone → desktop unconfirmed).
* **Full details:** cost, encrypted send, reply workarounds, Tasker and limits are in [tools/pushover.md](tools/pushover.md).

---

### 7. Join (by joaoapps)
* **Best for:** Pushing notifications, URLs, clipboard and files to the phone, and triggering **Tasker** tasks on Android from a desktop script.
* **Verdict:** ✅ primary (FCM, rich notification fields), ⚠️ reply from phone (no reply box; buttons, Join Actions or Tasker push back), ✅ connecting any two devices (every phone/browser/desktop is a Join device; ⚠️ no headless Linux receiver: Join Desktop needs same LAN or an open browser), ✅ Tasker (best so far: same developer, built-in event/action plugin with `=:=` commands), ⚠️ encryption (optional AES password between Join clients; raw `curl` is plaintext unless you encrypt yourself).
* **Full details:** cost, setup, send/encrypt notes, reply routes, Tasker and limits are in [tools/join.md](tools/join.md).

---

### 8. Pushbullet
* **Best for:** The classic cross-device push service: notes, links and files to the phone, plus notification mirroring.
* **Verdict:** ✅ primary (one `POST /v2/pushes`; ⚠️ free tier capped at 500 pushes/month), ⚠️ reply from phone (no reply box; phone pushes to the desktop's device from the app or Tasker), ✅ connecting any two devices (a script registers as a device and listens on the WebSocket stream, so a **headless Linux receiver** works, unlike Join), ✅ Tasker (official action + event plugin, but from 2014; still working unconfirmed), ❌ encryption (E2EE covers mirroring/clipboard/SMS only, not ordinary pushes).
* **Full details:** cost, setup, send/receive scripts, Tasker and limits are in [tools/pushbullet.md](tools/pushbullet.md).

---

### 9. Home Assistant Companion App
* **Best for:** Anyone already running Home Assistant. Rich actionable notifications (buttons, text replies) that trigger automations back on the server.
* **Verdict:** ✅ primary (full Play Store flavor, persistent connection "Never"; ⚠️ 500/day per device, needs an always-on HA server), ✅ reply from phone (free-text `REPLY` + up to 3 buttons; ⚠️ phone must reach HA, so remote access when away), ✅ connecting any two devices (hub: every phone is a `notify.mobile_app_*`, desktops listen on HA's WebSocket), ✅ Tasker (best two-way so far: `command_broadcast_intent` → Tasker, exempt from rate limit; Tasker → HA REST API or intent events), ❌ encryption (FCM contents not encrypted, could be processed by Google).
* **Full details:** FCM rules, cost, send/receive scripts, Tasker and limits are in [tools/homeassistant.md](tools/homeassistant.md).

---

## Topics to Explore in Separate Chats
- [ ] **Telegram Bot:** Setting up two-way command execution safely (whitelisting `chat_id`, running as a `systemd` service).
- [ ] **ntfy:** Using interactive Android Action Buttons on `ntfy.sh` to send replies back to the desktop.
- [ ] **Matrix / Signal:** Setting up an end-to-end encrypted Linux-to-Android bridge.
- [ ] **Join:** Two-way automation with Tasker (desktop triggers a phone task, phone calls back the desktop).
