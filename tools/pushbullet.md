# Pushbullet

Back to [tool_list.md](../tool_list.md) · Docs checked: Dec 2026 (Pushbullet API docs at docs.pushbullet.com, Pushbullet blog posts on Tasker and Pro, community client libraries). Items marked unconfirmed were not verified against current docs or a live test.

## Verdict against requirements

| Requirement | Fit | Notes |
| :--- | :--- | :--- |
| **Primary:** desktop → Android notification | ✅ Good | One `POST /v2/pushes` with an access token. Target one device with `device_iden`, or leave the target out to hit every device. Push types: `note`, `link`, `file`. The Android app is a Play Store app that wakes via Google push (FCM detail not in the API docs; unconfirmed). ⚠️ **Free tier: 500 pushes per month**, after which sends fail. |
| **Secondary:** reply from Android | ⚠️ Workable, not chat-like | No reply box on a received push. The phone answers by **sending a push to the desktop's device** (Pushbullet app's push screen, share sheet, or Tasker). Actionable mirrored notifications need **Pro**. |
| **Secondary:** connect any two devices | ✅ Good, best Linux story so far | Any script can register itself as a device (`POST /v2/devices`), then listen on the real-time stream (`wss://stream.pushbullet.com/websocket/<token>`). That makes a **headless Linux receiver** possible (unlike Join). Every phone, browser and script on the account is addressable by `device_iden`. |
| **Secondary:** Tasker integration | ✅ Good (age caveat) | Official plugin since 2014: an **action** to send a push and an **event** that fires when a push arrives, so Tasker can react without scraping notifications. ⚠️ Plugin is old; that it still works on current Android/Tasker is unconfirmed. |
| **Tertiary:** encryption | ❌ Not for pushes | Pushbullet E2EE (AES-256-GCM, key from PBKDF2-HMAC-SHA256, 30,000 iterations, salt = user iden) covers only **ephemerals**: notification mirroring, universal copy/paste, SMS. Ordinary pushes, which is what we'd send, are stored readable on Pushbullet's servers. |

**Summary:** the cleanest "any device, headless Linux listener" setup so far, plus a real Tasker event plugin. Weak spots: no E2EE for ordinary pushes, a 500 pushes/month free cap that counts both directions, and a service that ships few updates.

## Cost
- **Free:** 500 pushes/month (API limit), 25 MB files, 2 GB storage, 100 messages/month for SMS/WhatsApp replies from the computer, no actionable mirrored notifications.
- **Pro:** $4.99/month or $39.99/year (prices from the 2015 launch; a 2026 comparison site still lists $4.99/month). Lifts the message cap, adds universal copy/paste and actionable mirrored notifications. Whether Pro raises the 500-push API cap isn't stated in the docs (unconfirmed).

## Setup
1. Install **Pushbullet** from the Play Store, sign in with Google (or Facebook).
2. On <https://www.pushbullet.com/#settings/account> create an **Access Token**.
3. Store it in a `chmod 600` file, e.g. `~/.config/pushbullet/env`:
   ```bash
   PB_TOKEN=o.xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```
4. Register the desktop as a device (once) and save its iden as `PB_DESKTOP`:
   ```bash
   . ~/.config/pushbullet/env
   curl -s -H "Access-Token: $PB_TOKEN" -H 'Content-Type: application/json' \
     -d '{"nickname":"Linux Desktop","model":"script","icon":"desktop"}' \
     https://api.pushbullet.com/v2/devices | jq -r .iden
   ```
5. Find the phone's iden and save it as `PB_PHONE`:
   ```bash
   curl -s -H "Access-Token: $PB_TOKEN" https://api.pushbullet.com/v2/devices \
     | jq -r '.devices[] | select(.active) | "\(.iden)  \(.nickname)"'
   ```

## Send
```bash
. ~/.config/pushbullet/env
jq -n --arg d "$PB_PHONE" --arg t "Linux Alert" --arg b "Build finished: 100% & no errors" \
  '{type:"note", device_iden:$d, title:$t, body:$b}' \
| curl -s -H "Access-Token: $PB_TOKEN" -H 'Content-Type: application/json' \
    --data-binary @- https://api.pushbullet.com/v2/pushes
```
- Use `type:"link"` with `url` for a tap-to-open link.
- Add a `guid` to make retries idempotent.
- Leave out `device_iden` to send to every device on the account.
- Ready-made clients: `pip install asyncpushbullet` (`pbpush`, `pblisten`), `pip install pushbullet.py`, npm `pushbullet`.

## Receive replies (phone → desktop)
The stream carries no push content. A `tickle` with subtype `push` means "something changed". The listener then fetches `/v2/pushes?modified_after=<last>` and keeps the ones aimed at the desktop's iden. The connection stays open on the **desktop**, so it costs the phone nothing.

### A — `asyncpushbullet` (simplest)
```bash
pip install asyncpushbullet
pblisten --key "$PB_TOKEN" --device "Linux Desktop" --exec ~/bin/on-push.sh
```
`on-push.sh` gets each push as JSON on stdin, and anything it prints back as JSON is sent as a push. Flag names are from the PyPI page; untested here.

### B — Plain shell (`websocat` + `curl` + `jq`), untested
```bash
#!/usr/bin/env bash
. ~/.config/pushbullet/env
last=$(date +%s)
websocat -t "wss://stream.pushbullet.com/websocket/$PB_TOKEN" | while read -r msg; do
  [ "$(jq -r '.type + "/" + (.subtype // "")' <<<"$msg")" = "tickle/push" ] || continue
  curl -s -H "Access-Token: $PB_TOKEN" \
    "https://api.pushbullet.com/v2/pushes?active=true&modified_after=$last" \
  | jq -c --arg me "$PB_DESKTOP" '.pushes[] | select(.target_device_iden == $me)' \
  | while read -r p; do
      notify-send "$(jq -r '.title // "Pushbullet"' <<<"$p")" "$(jq -r '.body // ""' <<<"$p")"
    done
  last=$(date +%s)
done
```
Run it as a `systemd --user` service with `Restart=always`. A `nop` arrives every 30 s, so a long silence means the connection dropped.

## Tasker
### Desktop → phone: run a task
- **Profile:** *Event → Plugin → Pushbullet*. Filter on the push's title or body, e.g. pushes titled `cmd`.
- **Task:** use the plugin's variables (title, body, etc.; check the plugin's variable list for exact names) to decide what to run.
- Each command counts toward the 500/month free cap.

### Phone → desktop: send from Tasker
*Plugin → Pushbullet → Send Push*, target **Linux Desktop**. Or use *Net → HTTP Request* `POST https://api.pushbullet.com/v2/pushes` with the token header and `device_iden` of the desktop. Route A or B on the desktop picks it up.

## Limits & gotchas
- **No E2EE for pushes.** Do not send secrets. Encrypting the body yourself works for script ↔ script, but the Android app would show ciphertext.
- **500 pushes/month free**, counting every desktop → phone alert *and* every reply. Responses carry `X-Ratelimit-*` headers; going over returns an error.
- **The access token grants full account access**: read every push, send SMS through the phone, delete devices. Keep it out of shell history and repos.
- **Slow development.** The service is alive (Play Store update March 2026, API still up), but features have barely changed since ~2016. Some 2026 blogs wrongly call it discontinued, which says something about its momentum.
- Stream needs a re-fetch after each `tickle`; ephemerals arrive inline but carry no notification on the phone.

## Open questions
- [ ] Does the current Android app still use FCM only, with no persistent connection of its own?
- [ ] Does the 2014 Tasker event plugin still fire on current Android and Tasker versions, and what are its variable names?
- [ ] Does Pro raise the 500 pushes/month API cap?
- [ ] Can an encrypted *mirror ephemeral* sent from Linux be shown as a notification on the phone? That would be an E2EE route desktop → phone.
