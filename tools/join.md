# Join (by joaoapps)

Back to [tool_list.md](../tool_list.md) · Docs checked: Dec 2026 (Join API page, Join FAQ, Join Desktop page). Several details below come from community scripts and are marked unconfirmed.

## Verdict against requirements

| Requirement | Fit | Notes |
| :--- | :--- | :--- |
| **Primary:** desktop → Android notification | ✅ Excellent | One HTTP `GET`/`POST` to `sendPush`. Android devices are FCM registrations, so no persistent connection on the phone. Rich notification fields: `title`, `icon`, `smallicon`, `image`, `priority`, `sound`, `vibration`, `group`, `notificationId`, `timeout`, `actions` (buttons). |
| **Secondary:** reply from Android | ⚠️ Workable, not chat-like | No reply box on our own pushes is documented. Ways back: Join **notification buttons** (`actions`) or a Join *Action* tile/shortcut on the phone; or **Tasker** pushing a command to the desktop device. Free-text replies only by typing into a Tasker dialog / Join's push screen. |
| **Secondary:** connect any two devices | ✅ Good (with a Linux caveat) | Every Android phone, Chrome/Firefox browser and desktop app is a Join device on one account; target by `deviceId`, `deviceIds`, `deviceNames` (partial match) or groups like `group.android`. ⚠️ **Linux has no headless receiver**: Join Desktop (Electron, `.deb`/AppImage) gets pushes directly only on the **same LAN**; off-LAN it needs a **browser kept open** to relay them. |
| **Secondary:** Tasker integration | ✅ Best so far | Same developer as Tasker. Join ships its own Tasker plugin: an **event** that fires on incoming pushes (filter on the command text, `=:=`-separated parts become variables) and an **action** to send pushes to any device. No notification scraping, no extra plugin. |
| **Tertiary:** encryption | ⚠️ Partial | Optional password: **AES** content encryption with a **PBKDF2**-derived key, done by Join clients, so the Join server only sees ciphertext for push text. Recipients and routing are not encrypted. ❌ A plain `curl` to the API sends **plaintext** unless the script encrypts the fields itself. ❌ Windows 10 app has no encryption. Files stored via Google Drive aren't encrypted by Join. |

**Summary:** the strongest Tasker story of all the tools (it is Tasker's sibling app), cheap one-time price and real "any device" addressing. Weak spots: no headless Linux receiver for phone → desktop, encryption that a bare `curl` doesn't get for free, and a single-developer service.

## Cost
- **30-day trial**, then a **one-time payment** to unlock the Android app (regional Play Store price). Chrome extension and Join Desktop are free; the Windows 10 Store app is a separate purchase.
- API sending is free; no published message quota (unconfirmed).

## Setup
1. Install **Join** from the Play Store, sign in with your Google account. The phone registers itself as a device.
2. Open <https://joinjoaomgcd.appspot.com>, pick a device, open *Join API* → copy the **API key** (one per account) and the phone's **device ID**.
3. (Optional) Install **Join Desktop** on Linux (`.deb`/AppImage from <https://github.com/joaomgcd/JoinDesktop/releases>, or AUR `joindesktop-bin`) so the desktop is a target too.
4. Store secrets in a `chmod 600` file, e.g. `~/.config/join/env`:
   ```bash
   JOIN_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   JOIN_PHONE=yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy
   ```
5. (Optional) Set the same **encryption password** in every Join client (Android *Settings → Encryption*, Chrome extension, Join Desktop).

## Send
```bash
. ~/.config/join/env
# List devices (names, IDs, types)
curl -s "https://joinjoaomgcd.appspot.com/_ah/api/registration/v1/listDevices?apikey=$JOIN_KEY" | jq '.records[] | {deviceName, deviceId}'

# Notification
curl -sG "https://joinjoaomgcd.appspot.com/_ah/api/messaging/v1/sendPush" \
  --data-urlencode "apikey=$JOIN_KEY" --data-urlencode "deviceId=$JOIN_PHONE" \
  --data-urlencode "title=Linux Alert" --data-urlencode "text=Build finished: 100% & no errors"

# Tasker command (no notification; fires the Join event in Tasker)
curl -sG "https://joinjoaomgcd.appspot.com/_ah/api/messaging/v1/sendPush" \
  --data-urlencode "apikey=$JOIN_KEY" --data-urlencode "deviceId=$JOIN_PHONE" \
  --data-urlencode "text=build=:=done=:=myproject"
```
- `deviceNames=Pixel,Laptop` sends to every device whose name contains those words; `deviceId=group.android` sends to all Android devices.
- Other useful fields: `url` (tap opens it), `clipboard`, `file` (public URL), `say` (TTS), `find` (ring), `priority`, `actions`.
- Community CLIs exist if you'd rather not hand-roll `curl`: `pip install joinpython` (`join.py`), and the official `JoinJavaScript` / Node-RED nodes.

### Encrypted send
With a password set, Join clients encrypt `text`, `title` etc. A script must do the same or the push travels in plaintext. Per the official Node-RED client, the key is PBKDF2 over the password with your **Join account email as salt** and **5000 iterations**, then AES. The exact cipher mode and wire format (IV handling, separator, base64) are not documented on the API page — copy them from [`node-red-contrib-join-joaoapps`](https://github.com/joaomgcd/node-red-contrib-join-joaoapps) (`js/encryption.js`) before relying on it. Untested here.

## Receive replies (phone → desktop)
### A — Join Desktop on the Linux box
Tasker (or the Join app's push screen) sends a push to the desktop device. Join Desktop receives it **directly when both are on the same LAN**; otherwise a browser with the Join extension/page must stay open to relay it. Clipboard, notifications and files work out of the box; acting on a command in a script needs a hook in the app (unconfirmed what Join Desktop exposes — no CLI or command hook is documented).

### B — Skip Join for this direction
Have Tasker *HTTP Request* go to something the desktop can listen on headlessly: an ntfy topic the desktop subscribes to, a Discord webhook, or a LAN-only HTTP endpoint. Join stays the desktop → phone channel.

### C — Notification buttons
Add `actions` to a push to give the notification buttons; the Join app can map buttons to Join Actions that push a command to another device (e.g. the desktop). Delivery back still needs route A or B. Exact `actions` format is on the "Custom Notifications" docs page (couldn't be fetched this time).

## Tasker
### Desktop → phone: run a task
- **Profile:** *Event → Plugin → Join → Join Message* (name may differ slightly by version); set the command filter to e.g. `build=:=`.
- **Task:** the text after `=:=` is split into parts and exposed as Tasker variables (check the plugin's variable list for the exact names).
- Works with no visible notification, so it's a clean silent command channel. With encryption on, the Android app decrypts before Tasker sees the text.

### Phone → desktop: send from Tasker
*Plugin → Join → Send Push* (or *Net → HTTP Request* to `sendPush`), target the desktop device, text like `reply=:=%par1`. Needs route A on the desktop, or use route B.

## Limits & gotchas
- **No headless Linux receiver.** Join Desktop is a GUI Electron app, and off-LAN it depends on an open browser. The FAQ says Linux lacks native push support.
- **Encryption is client-side only**: raw API calls are plaintext unless you replicate Join's AES scheme. Recipients/metadata are always visible to the server.
- **One API key for the whole account** — a leaked key lets anyone push to (and ring, set clipboard on, send SMS from) all your devices. Keep it out of shell history.
- **Single developer** (João Dias), proprietary server on Google App Engine. The Android app and Chrome extension are long-lived (since 2015) but update slowly.
- Docs are spread across blog posts and FAQ pages; several pages failed to load during this check.

## Open questions
- [ ] Exact AES mode and wire format for encrypting API fields from a script.
- [ ] Does Join Desktop on Linux expose any hook (CLI, local HTTP, script) to run a command when a push arrives?
- [ ] Format and behaviour of the `actions` field: can a button send a push back to the sending device by itself?
- [ ] Exact Tasker variable names for `=:=` command parts.
- [ ] Any rate limit or quota on `sendPush`.
