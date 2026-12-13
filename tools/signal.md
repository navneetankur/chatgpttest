# Signal (`signal-cli`)

Back to [tool_list.md](../tool_list.md) · Docs checked: Dec 2026 (`signal-cli` 0.14.x, needs Java 25 or the native build)

## Verdict against requirements

| Requirement | Fit | Notes |
| :--- | :--- | :--- |
| **Primary:** desktop → Android notification | ✅ Good | Desktop sends a normal Signal message; Signal Android (Play Store) gets an empty FCM wake-up, fetches, decrypts and notifies. |
| **Secondary:** reply from Android | ✅ Good | A real chat: free text, from the app or the notification's inline reply. Desktop reads it from the `signal-cli` daemon. |
| **Secondary:** connect any two devices | ✅ Good | Put everyone in a Signal group. Extra desktops can be **linked devices** of the bot number (up to 5), so one number serves several machines. |
| **Secondary:** Tasker integration | ⚠️ Partial, no plugin | Signal has no Tasker plugin, intents or phone-side API. **Desktop → phone:** Tasker reacts to Signal's **notification** (needs *Show: Name and message*). **Phone → desktop:** AutoNotification *Reply* to the bot's notification — still E2EE. No HTTP route from the phone. See [Tasker](#tasker). |
| **Tertiary:** encryption | ✅ Yes — strongest so far | Signal Protocol E2EE, plus *sealed sender* hides who sent a message from the server. The FCM push carries no content at all. Better metadata privacy than Matrix. |

**Main cost:** a second phone number (Route A below), but only for the one-time verification SMS/call. The SIM can lapse afterwards; see [Letting the bot's SIM lapse](#letting-the-bots-sim-lapse). Route B avoids it but is unconfirmed.

## Which Android app
- **Signal from the Play Store** uses FCM → passes the battery rule.
- If Google Play Services is missing, Signal falls back to its own always-on WebSocket → fails the battery rule. Same for the APK-from-website build on a de-Googled phone.
- What Google sees: a wake-up ping with no payload. Content and sender never go through FCM.

## Two ways to set up the desktop side

### Route A — dedicated bot number (recommended)
`signal-cli` registers its **own** Signal account on a second number. Messages from it look like messages from any contact, so they always notify.
- Needs a number that can receive one SMS or voice call: a cheap prepaid SIM or a landline (voice). Many VoIP numbers are refused.
- Set a **registration-lock PIN** afterwards. It slows a takeover but doesn't stop one for good once the number is recycled; see below.

### Letting the bot's SIM lapse
The SIM is only needed to receive the verification code. After that `signal-cli` runs on its saved keys, so a prepaid SIM can be left to expire. What can go wrong:
- **Number recycled:** if the carrier reassigns it and the new owner verifies it on Signal by SMS, the bot is kicked off. Re-registering needs an SMS to that number plus the PIN, which you can't get, and the registration lock lapses after 7 days. The new owner then gets a **fresh, empty account**: no contacts, profile or groups. Your phone shows a *safety number changed* warning on that chat, so treat that warning as "bot is gone". Fix: register the bot again on a new cheap SIM.
- **Data folder lost:** wiping `~/.local/share/signal-cli/` (reinstall, disk failure) means registering again, which needs the SIM. **Back the folder up** (encrypted; it holds the private keys).
- **Inactivity:** the registration lock expires after 7 days without the account connecting. An unofficial source says Signal treats accounts as dormant after ~120–180 days offline and may deactivate them. The always-running daemon keeps it active.

Checklist: register → `setPin` (registration lock) → back up the data folder → let the SIM lapse.

### Route B — link to your own number (no second number, unconfirmed)
`signal-cli link` makes the desktop a linked device of **your** account (like Signal Desktop). The desktop then messages *you* = Note to Self.
- Normal Note to Self messages from a linked device are sync messages → **no notification** on the phone.
- `signal-cli` has `--notify-self` (since 0.13.0), which sends a non-sync copy meant to trigger a notification. Whether Signal Android actually notifies for it is the open question below.
- ⚠️ **Security trade-off:** a linked device is a full copy of your account — the desktop receives **all** your chats and can send as you anywhere. A compromised desktop exposes your whole Signal account, not just one chat (Route A and Matrix only expose the bot's chat).
- Linked devices are dropped after 45 days of inactivity, and the phone must come online every 30 days (both fine in practice with the daemon running).
- Replies: anything you type in Note to Self reaches the desktop as a `syncMessage.sentMessage`, not a `dataMessage`.

## Setup (Route A)
1. **Install** (native binary avoids Java; otherwise install JRE 25 and use the plain tarball):
   ```bash
   VERSION=0.14.2   # check https://github.com/AsamK/signal-cli/releases for the newest
   wget https://github.com/AsamK/signal-cli/releases/download/v$VERSION/signal-cli-$VERSION-Linux-native.tar.gz
   sudo tar xf signal-cli-$VERSION-Linux-native.tar.gz -C /usr/local/bin
   ```
2. **Get a captcha token:** open `https://signalcaptchas.org/registration/generate.html` in a browser, solve it, copy the `signalcaptcha://…` link it opens.
3. **Register and verify** the bot number:
   ```bash
   signal-cli -a +BOTNUMBER register --captcha 'signalcaptcha://…'       # SMS
   # or: register --voice --captcha '…'                                   # landline
   signal-cli -a +BOTNUMBER verify 123-456
   signal-cli -a +BOTNUMBER setPin 'long-random-pin'                      # registration lock
   signal-cli -a +BOTNUMBER updateProfile --given-name "Desktop"
   ```
   Account data lives in `~/.local/share/signal-cli/` — keep it `chmod 700`; it holds the private keys.
4. **Phone:** save the bot number as a contact, send it any message once (accept the message request on both sides if asked). Optionally compare safety numbers.
5. **Run the daemon** as a `systemd --user` service (only one process may use the account at a time, so everything else talks to the daemon):
   ```bash
   signal-cli -a +BOTNUMBER daemon --http 127.0.0.1:8080
   ```

## Send
```bash
rpc() { curl -s http://127.0.0.1:8080/api/v1/rpc -H 'Content-Type: application/json' -d "$1"; }

msg='Build finished: 100% & no errors'
rpc "$(jq -nc --arg m "$msg" '{jsonrpc:"2.0",id:1,method:"send",params:{recipient:["+YOURNUMBER"],message:$m}}')"
```
`jq` does the escaping, so any text is safe. Attachments: add `attachments:["/path/file"]`. Messages queue on Signal's server (up to ~30 days) if the phone is offline.

Without a daemon (one-off scripts): `signal-cli -a +BOTNUMBER send -m "text" +YOURNUMBER` — but this fails while the daemon is running.

## Receive replies
```bash
curl -sN http://127.0.0.1:8080/api/v1/events |
sed -un 's/^data://p' |
while read -r ev; do
  env=$(echo "$ev" | jq -c '.envelope // .params.envelope')
  [ "$(echo "$env" | jq -r .sourceNumber)" = "+YOURNUMBER" ] || continue   # only you
  text=$(echo "$env" | jq -r '.dataMessage.message // empty')
  [ -n "$text" ] && notify-send "Phone" "$text"
done
```
The always-open connection is on the desktop, so it costs the phone nothing. The **sender is authenticated** by the Signal Protocol, so filtering on the sender is meaningful. Still match exact words — never `eval` the text.

## Tasker
Signal deliberately exposes nothing to automation apps, so Tasker only works through notifications.

### Desktop → phone: run a Tasker task
- In Signal: *Settings → Notifications → Show* = **Name and message** (otherwise Tasker only sees "New message").
- **Profile:** *Event → UI → Notification*, Owner Application = Signal, Title = the bot's contact name, text prefix such as `TASK:`. (Or AutoNotification *Intercept*.)
- Tasker sees the decrypted text locally; nothing leaves the phone unencrypted.
- ⚠️ Same fragility as the others: visible text only, grouped notifications, silent failure if the chat is muted. Needs *Notification access*.

### Phone → desktop: send from Tasker
- **AutoNotification *Reply*** to the bot's notification: Signal sends it, E2EE as usual, and the desktop daemon receives it like any reply. Needs a notification to reply to.
- No way to send from Tasker without the Signal app: an HTTP request would need the desktop to be reachable (e.g. the `signal-cli-rest-api` on your LAN or VPN), which is outside this repo's "through a relay" setup.
- To *start* a conversation from the phone there's no clean route (AutoInput driving the app UI works but is fragile).

## Limits & gotchas
- **Phone number:** Route A needs one, but only at registration (SIM can lapse; recycled-number risk above); Route B is unproven. Signal usernames don't remove the need to register with a number.
- **Keep it updated:** Signal clients expire after ~3 months and the server can change underneath; a `signal-cli` older than that may stop working. Update with the system, or use the `bbernhard/signal-cli-rest-api` Docker image, which tracks releases.
- **Captcha + rate limits** on registration; registering repeatedly from one IP gets blocked for a while.
- **No buttons:** replies are free text only (same as Matrix).
- **Unofficial client:** Signal tolerates `signal-cli` but doesn't support it; bulk/spam-like sending can get the bot number flagged.
- **Single process per account:** CLI calls and the daemon can't run at the same time; route everything through the daemon.

## Open questions
- [ ] Route B: does `send --notify-self` from a linked `signal-cli` produce a real notification on Signal Android?
- [ ] Confirm the `/api/v1/events` SSE format (`data:` lines, envelope path) on a real run.
- [ ] Does a cheap VoIP number (e.g. Google Voice/Twilio) pass registration today, or is a prepaid SIM needed?
- [ ] Group setup for "any two devices": create the group from the phone, add the bot, send with `groupId`.
