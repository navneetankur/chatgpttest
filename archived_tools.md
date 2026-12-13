# Archived Tools

Tools moved out of [tool_list.md](tool_list.md) because they fail a filter: notifications don't come through Google's push service (FCM), so the app keeps its own always-on connection and costs battery; or they need a subscription or a self-hosted public endpoint. Kept here for reference.

---

## Quick Comparison Matrix

| Tool | Direction | Why archived | Network Required | Storage & Privacy | Setup Effort |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ntfy (self-hosted)** | Two-way (Send + Stream/Buttons) | Android app keeps a constant connection to any server other than `ntfy.sh` | Self-Hosted LAN / Internet | Zero third-party storage; full authentication | Medium (Docker + config) |
| **KDE Connect / GSConnect** | Two-way (Desktop integration) | Keeps a persistent local-network connection | Same Local Wi-Fi / LAN | Direct local encrypted P2P (No external servers) | Low (App + local pairing) |
| **Gotify** | One-way (Server-to-Phone) | Android app holds a WebSocket open to the server | Internet or Self-Hosted LAN | 100% Self-Hosted (Docker / Binary) | Medium (Requires hosting server) |
| **Home Assistant Companion** | Two-way (Actionable notifications) | Needs a self-hosted HA server; replies away from home need Nabu Casa (subscription) or your own endpoint/VPN | Self-Hosted + remote access | Your HA server + Firebase relay (not E2EE) | High (Requires running Home Assistant) |
| **XMPP / Jabber** | Two-way (Chat + Bots) | Not verified to use FCM; Conversations relies on its own persistent connection | Internet or Self-Hosted | Federated or Self-Hosted; **OMEMO E2EE** | Medium (Prosody/ejabberd or public server) |

Also ruled out during discussion: **UnifiedPush** (the distributor app keeps its own connection, and few mainstream apps support it), and **Tailscale / ZeroTier**, **Syncthing**, **MQTT**, **SSH + Termux** (all need always-on connections).

---

## Details

### ntfy (self-hosted)
* **Privacy & Storage:** Self-hosting gives full authentication and zero third-party storage.
* **Why archived:** Only `ntfy.sh` is delivered through FCM in the Play Store app; other hosts use *instant delivery* (a constant connection). FCM for a self-hosted server requires building your own Android app.
* **Quick Command:**
  ```bash
  curl -d "Backup finished" https://ntfy.example.com/my_topic
  ```

### KDE Connect / GSConnect
* **Best for:** Local desktop-to-phone integration (notifications, clipboard sync, file sharing, remote input) over home/office Wi-Fi.
* **Privacy & Storage:** 100% local network traffic encrypted via TLS. Nothing touches the cloud.
* **How it works:** Pair devices on the same LAN and trigger pings/notifications via CLI.
* **Quick Command:**
  ```bash
  kdeconnect-cli -l
  kdeconnect-cli --device <DEVICE_ID> --ping-msg "Build finished"
  ```

### Gotify
* **Best for:** Homelab users who want a clean, dedicated, self-hosted push notification server and Android app.
* **Privacy & Storage:** 100% self-hosted on your own infrastructure.
* **How it works:** Run the Gotify server via Docker, generate an App Token, and push messages via REST API.
* **Quick Command:**
  ```bash
  curl "http://your-server:8080/message?token=<APP_TOKEN>" \
    -F "title=Linux Alert" -F "message=Cron job done" -F "priority=5"
  ```

### XMPP / Jabber (via Conversations Android App)
* **Best for:** Lightweight, decentralized two-way messaging with **OMEMO end-to-end encryption**.
* **Privacy & Storage:** Federated or self-hosted (`Prosody`, `ejabberd`). Supports OMEMO E2EE.
* **How it works:** Connect a lightweight Python script (`slixmpp`) or CLI tool (`sendxmpp`) over a persistent TCP stream.
* **To recheck:** whether the Play Store build of Conversations can wake via FCM. If it can, move it back to tool_list.md.

### Home Assistant Companion
* **Why archived:** Delivery itself passes (FCM, free relay), but it needs your own always-on HA server, and buttons/replies only work away from home through a Nabu Casa subscription or your own public endpoint/VPN. Fails the no-subscription, no-own-endpoint rule.
* **Discussed:** full write-up (verdict, scripts, Tasker) kept in [tools/homeassistant.md](tools/homeassistant.md).

---

## Archived Topics
- [ ] **ntfy:** Self-hosting `ntfy` with Docker + authentication.
- [ ] **KDE Connect:** Automating local desktop scripts and custom commands from Android.
