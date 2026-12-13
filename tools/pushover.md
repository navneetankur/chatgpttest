# Pushover

Back to [tool_list.md](../tool_list.md) · Docs checked: Dec 2026 (Message API v1, Open Client API)

## Verdict against requirements

| Requirement | Fit | Notes |
| :--- | :--- | :--- |
| **Primary:** desktop → Android notification | ✅ Excellent | One HTTP `POST`. Android app uses FCM (needs Google Play Services, Android 6+). Priority levels, incl. **emergency (2)** that repeats until acknowledged and can bypass Do Not Disturb. |
| **Secondary:** reply from Android | ❌ / ⚠️ | The app **cannot reply** — no buttons, no free text. Only workarounds: the emergency **Acknowledge** tap (a one-bit "yes", read back via receipts API or callback), a supplementary **URL** the phone can tap, or Tasker sending a Pushover message back (see below). |
| **Secondary:** connect any two devices | ⚠️ Paid per platform | All devices on one account; target one with `device=<name>`. Linux desktops can **receive** through the Open Client API (WebSocket), but that needs a **Desktop license** too. |
| **Secondary:** Tasker integration | ✅ Good | **Built-in Tasker event plugin** — no notification scraping. Exposes `%pushovermessage`, `%pushovertitle`, `%pushoverapplication`, `%pushoverurl`, `%pushoverurltitle`, `%pushoverpriority`. Phone → desktop: Tasker *HTTP Request* to the Pushover API, aimed at the desktop's device. |
| **Tertiary:** encryption | ✅ Desktop → phone | Optional **E2EE** (`encrypted=1`): AES-256-CBC + HMAC-SHA256 with a 256-bit key you put in the app; Pushover's servers never see it. Covers `title`, `message`, `url`, `url_title` — not attachments. ⚠️ One key per user shared by every sending app; phone → desktop direction unconfirmed (see open questions). |

**Summary:** the best *one-way* alerter so far (priorities, emergency repeat, DND bypass, E2EE, a real Tasker plugin), but the weakest at two-way messaging — there's no reply UI at all. Good fit if replies are rare and Tasker-driven; poor fit for chat-style back-and-forth.

## Cost
- **$4.99 one-time per platform** after a 30-day trial: Android license for the phone; **another $4.99 Desktop license** if a Linux machine should *receive* (Open Client). Sending is always free.
- **10,000 messages / month** free per account (shared across all your apps); HTTP 429 after that until the 1st of the month.

## Setup
1. Create an account at <https://pushover.net>, install **Pushover** from the Play Store, log in. Your **user key** is on the dashboard.
2. *Create an Application/API Token* → name it e.g. `linux-desktop` → copy the **app token**. One token per sending script/machine makes the Tasker `application` filter useful.
3. Store both in a `chmod 600` file, e.g. `~/.config/pushover/env`:
   ```bash
   PO_TOKEN=axxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   PO_USER=uxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```
4. **Notify settings:** emergency/high priority can override DND only if Android lets Pushover do so (*Settings → Notifications → Do Not Disturb → Apps*).

## Send
```bash
. ~/.config/pushover/env
curl -s https://api.pushover.net/1/messages.json \
  --form-string "token=$PO_TOKEN" --form-string "user=$PO_USER" \
  --form-string "title=Linux Alert" --form-string "message=Build finished: 100% & no errors" \
  --form-string "device=phone"            # optional: only this device
```
- Limits: message 1024 chars, title 250, URL 512, one image attachment ≤ 5 MB (`-F attachment=@shot.png`).
- Options: `html=1` or `monospace=1`, `sound=`, `ttl=<seconds>` (auto-delete), `url=` + `url_title=`.
- **Priority:** `-2` silent · `-1` quiet · `0` normal · `1` high (bypasses quiet hours) · `2` emergency (needs `retry` ≥ 30 s and `expire` ≤ 10800 s; max 50 repeats).

### Encrypted send
In the Android app, set an encryption key (64 hex chars = 256 bits) — generate one with `openssl rand -hex 32` and keep it in the env file as `PO_KEY`. Each field is encrypted on its own:
```bash
po_enc() {  # gzip → AES-256-CBC (PKCS7, random IV) → HMAC-SHA256(IV‖ct) → base64(IV‖ct‖HMAC)
  local iv ct mac
  iv=$(openssl rand -hex 16)
  ct=$(printf '%s' "$1" | gzip -c | openssl enc -aes-256-cbc -K "$PO_KEY" -iv "$iv" | xxd -p | tr -d '\n')
  mac=$(printf '%s%s' "$iv" "$ct" | xxd -r -p | openssl dgst -sha256 -mac HMAC -macopt hexkey:"$PO_KEY" | awk '{print $NF}')
  printf '%s%s%s' "$iv" "$ct" "$mac" | xxd -r -p | openssl base64 -A
}
curl -s https://api.pushover.net/1/messages.json \
  --form-string "token=$PO_TOKEN" --form-string "user=$PO_USER" --form-string "encrypted=1" \
  --form-string "title=$(po_enc 'Linux Alert')" --form-string "message=$(po_enc 'secret build log line')"
```
Untested here — check it against the official example on <https://pushover.net/api> before relying on it. Attachments, priority, sound etc. are **not** encrypted.

## Receive replies
Pushover has no reply box, so "replies" are one of these:

### A — Acknowledge an emergency message (yes/no, no extra license)
```bash
r=$(curl -s https://api.pushover.net/1/messages.json \
  --form-string "token=$PO_TOKEN" --form-string "user=$PO_USER" \
  --form-string "priority=2" --form-string "retry=60" --form-string "expire=3600" \
  --form-string "message=Deploy to prod? Acknowledge = yes" | jq -r .receipt)

until [ "$(curl -s "https://api.pushover.net/1/receipts/$r.json?token=$PO_TOKEN" | jq .acknowledged)" = 1 ]; do
  sleep 15
done
notify-send "Phone" "approved"
```
No public URL needed (polling). Alternatively pass `callback=<public URL>` and Pushover POSTs to it on acknowledge. "No" = let it expire, or cancel via `/1/receipts/$r/cancel.json`.

### B — Phone sends a real message to the desktop (Desktop license)
1. Register the Linux box as an **Open Client** device (Desktop license required). Community tools do the login/registration and WebSocket for you, e.g. [`pullaway`](https://github.com/donatj/pullaway) (Go) or `python-pushover-open-client`.
2. The client keeps a WebSocket to Pushover on the **desktop** (costs the phone nothing), downloads new messages, then deletes them server-side.
3. The phone sends with Tasker (below) using `device=<desktop-name>`.
4. Act only on messages whose `app` is your phone's token name — anyone with *any* Pushover token and your user key can message you. Match exact words; never `eval` the text.

### C — Supplementary URL
Add `url=` pointing to something the phone can open (an ntfy topic, a webhook form). Works, but it's just a link — the reply goes through some other tool.

## Tasker
### Desktop → phone: run a Tasker task
Built-in plugin, nothing to install besides Tasker:
- **Profile:** *Event → Plugin → Pushover*; filter on application = `linux-desktop` and message = e.g. `TASK:` (case-insensitive, partial match).
- **Task:** use `%pushovermessage` (full text, not a truncated notification), `%pushovertitle`, `%pushoverurl`, etc.
- More robust than the notification-scraping used for Telegram/Discord/Matrix/Signal, and works with priority `-2` (no visible notification) for silent commands.
- With E2EE on, the variables should hold the decrypted text (the app decrypts before showing) — unconfirmed.

### Phone → desktop: send from Tasker
*Net → HTTP Request*: `POST https://api.pushover.net/1/messages.json`, form body `token=<phone app token>&user=<user key>&device=<desktop-name>&message=%par1`. Uses a **separate app token** for the phone so the desktop can tell senders apart. Needs route **B** on the desktop. (Or skip Pushover for this direction and have Tasker hit ntfy / a webhook.)

## Limits & gotchas
- **No reply UI** — the core weakness for two-way use.
- **Every receiving platform is a paid license** ($4.99 each); a Linux receiver needs the Desktop license.
- **Open Client API is meant for client devices**: one WebSocket per device, don't poll aggressively.
- **API etiquette:** ≤ 2 concurrent connections, wait ≥ 5 s after a 5xx; repeated 4xx can temporarily block your IP.
- **E2EE key is shared** by all apps that send to you; a leaked key from one script exposes all encrypted messages. Pushover declined to add per-app/asymmetric keys.
- Not open source, single vendor (Pushover LLC, Chicago) — but has been running since 2012.

## Open questions
- [ ] Can the Linux **Open Client** decrypt `encrypted=1` messages (i.e. is phone → desktop E2EE possible), or only the iOS/Android apps?
- [ ] Do Tasker plugin variables carry decrypted text for E2EE messages?
- [ ] Is E2EE compatible with emergency priority / acknowledge receipts?
