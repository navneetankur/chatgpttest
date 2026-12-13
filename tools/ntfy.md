# ntfy (public `ntfy.sh`)

Back to [tool_list.md](../tool_list.md) · Docs checked: Dec 2026 (server v2.38.0, Android app v1.25.2)

## Verdict against requirements

| Requirement | Fit | Notes |
| :--- | :--- | :--- |
| **Primary:** desktop → Android notification | ✅ Good | One `curl` POST, no account. FCM delivery only with the Google Play app, subscribed to `ntfy.sh`, with *instant delivery* **off**. Send with `Priority: high` (4) or the phone may get it minutes late in Doze (see [Delivery speed](#delivery-speed-priority-matters)). |
| **Secondary:** reply from Android | ⚠️ Partial | Fixed replies: up to 3 action buttons per notification; an `http` button can POST straight back to a reply topic on `ntfy.sh`. Free text: no inline reply in the notification — open the app and type in the topic's message bar (or use the Share menu). |
| **Secondary:** connect any two devices | ✅ Best so far | A topic is just a shared channel. Any number of devices can publish and subscribe; no "one reader per token" limit like Telegram. Desktops subscribe with a JSON stream, phones via FCM. |
| **Secondary:** Tasker integration | ✅ Best so far | **Official intents.** **Desktop → phone:** the app broadcasts `io.heckel.ntfy.MESSAGE_RECEIVED` for every message → Tasker *Intent Received*, no notification-scraping. **Phone → desktop:** Tasker *HTTP Request* POST to a topic (or broadcast `io.heckel.ntfy.SEND_MESSAGE`). `broadcast` action buttons hand a tap straight to Tasker. All of it rides the existing FCM delivery. See [Tasker](#tasker). |
| **Tertiary:** encryption | ❌ No | No built-in E2EE (issue [#69](https://github.com/binwiederhier/ntfy/issues/69) has been open since 2021). On `ntfy.sh` the message passes through the ntfy server **and** Google's Firebase. |

## Privacy & storage
- **The topic name is the password.** Anyone who guesses it can read and post. Use a long random name. Reserved topics with access tokens exist, but only on paid `ntfy.sh` plans (a subscription), so they're out for this project.
- **Transport is encrypted:** HTTPS to `ntfy.sh` (always use `https://` URLs) and TLS from Google to the phone. Nobody on the network path can read messages.
- **Who can read the content:** the `ntfy.sh` operator, Google (the FCM push carries the message), and anyone who knows the topic name. Nobody else.
- **Topics aren't listed publicly.** There's no directory or search; a topic is only found by knowing its name. It leaks through you: shell history, scripts, screenshots, a public repo (**this repo is public, never commit topic names**). Keep names in `~/.config/ntfy/env` (`chmod 600`).
- **A leaked name exposes the cache too:** `GET https://ntfy.sh/<topic>/json?poll=1&since=all` returns everything still cached (~12 h). If a name leaks, switch to a new one.
- Messages are cached on the server (default 12 h), attachments for about 3 h. If the desktop is off longer than that, replies from the phone are lost (same problem as Telegram's 24 h, but shorter).
- **Encrypting it yourself:** same catch as Telegram — the ntfy app would show ciphertext. Workable only if the content is something like "check the desktop" and the real payload is fetched/decrypted elsewhere.

## Battery rule (FCM) — read this before installing
| Setup | Uses FCM? |
| :--- | :--- |
| Play Store app, topic on `ntfy.sh`, instant delivery **off** | ✅ Yes |
| Same, instant delivery **on** | ❌ Foreground service + open connection |
| F-Droid build | ❌ No Firebase at all |
| Self-hosted server | ❌ Not for Android (FCM is only used for `ntfy.sh`) |

So for this project ntfy means **the public server only**. Self-hosting is ruled out by the battery rule.

## Delivery speed: priority matters
The Doze delay is an FCM thing, not an ntfy thing, and the sender controls it:
- **Normal FCM priority:** while the phone dozes (screen off), messages are batched and delivered opportunistically, so they can arrive minutes late.
- **High FCM priority:** FCM wakes the phone and delivers immediately, even in Doze. Google recommends it for chat-style, user-visible notifications, which is why Telegram/Signal/Discord/Element don't show this delay.

`ntfy.sh` only asks FCM for high priority when the ntfy message priority is **4 (`high`) or 5 (`urgent`)**. Anything lower, including the default 3, goes out at normal priority. ([server_firebase.go](https://github.com/binwiederhier/ntfy/blob/main/server/server_firebase.go): `if m.Priority >= 4 { androidConfig = &messaging.AndroidConfig{Priority: "high"} }`)

- **Use `Priority: high` for anything you want promptly.** The app plays priority 4 louder (long vibration, pop-over); tone it down in Android's notification settings, since ntfy uses a separate channel per priority.
- **Don't mark silent messages high** (e.g. commands to a muted Tasker topic). If FCM sees high-priority messages that don't produce a visible notification, it may downgrade the app's messages to normal priority. Keep silent commands at default priority and accept that they can be late in Doze.

## Setup
1. Install **ntfy** from the Play Store.
2. Pick topic names and keep them out of scripts and shell history, e.g. `~/.config/ntfy/env` with `chmod 600`:
   ```bash
   NTFY_TO_PHONE=desk2phone_$(openssl rand -hex 12)   # generate once, paste the result
   NTFY_TO_DESK=phone2desk_$(openssl rand -hex 12)
   ```
   Two topics, so the desktop doesn't read back its own messages.
3. In the app: **+** → subscribe to `NTFY_TO_PHONE` on `ntfy.sh`, leave *Use another server* and *Instant delivery* **unticked**.
4. (Optional) Subscribe to `NTFY_TO_DESK` too, so you can type replies from that topic's message bar.

## Send
```bash
source ~/.config/ntfy/env
curl -s \
  -H "Title: Build finished" \
  -H "Priority: high" \
  -H "Actions: http, Deploy, https://ntfy.sh/$NTFY_TO_DESK, body=deploy, clear=true; \
              http, Skip, https://ntfy.sh/$NTFY_TO_DESK, body=skip, clear=true" \
  -d "100% & no errors" \
  "https://ntfy.sh/$NTFY_TO_PHONE"
```
`Priority: high` makes FCM deliver it immediately even in Doze. Tapping **Deploy** posts `deploy` to the reply topic — no open port on the desktop needed. Plain body text is fine with `-d`; no URL-encoding trap like Telegram's `sendMessage`.

## Receive replies (stream, no polling loop)
```bash
source ~/.config/ntfy/env
curl -sN "https://ntfy.sh/$NTFY_TO_DESK/json" | while read -r line; do
  [ "$(echo "$line" | jq -r .event)" = "message" ] || continue   # skip open/keepalive
  text=$(echo "$line" | jq -r .message)
  notify-send "Phone" "$text"
done
```
The always-open connection lives on the desktop, so it costs the phone nothing. Add `?since=12h` on (re)start to pick up replies sent while the desktop was offline (within the cache window). Anyone who knows the topic can post here, so treat the reply text as untrusted — match exact words, never `eval` it.

## Tasker
ntfy is the only tool so far with **documented Android intents** in both directions.

### Desktop → phone: run a Tasker task
- **Profile:** *Event → System → Intent Received*, Action `io.heckel.ntfy.MESSAGE_RECEIVED`.
- **Task:** `If %topic eq <commands_topic>` → act on `%message`. Tasker turns intent extras into local variables (`%topic`, `%message`, `%title`, `%priority`, `%tags`, …).
- Use a **separate commands topic** and **mute it** in the app, so commands don't pop a notification; the broadcast still fires (the `muted` extra tells you). Send these at default priority, not `high`: silent high-priority pushes can get the app downgraded by FCM (see [Delivery speed](#delivery-speed-priority-matters)), so muted commands may be late in Doze.
- Anyone who knows the topic can trigger tasks → long random name, and match exact command words (a fixed whitelist, never run text from the message).
- **Tasks that act on the outside world** (send an email or SMS, unlock something, delete files) should ask first: Tasker shows a dialog and only acts on your tap. A leaked topic can then only nag you, not act as you. Never let message text choose a recipient or address.

### Phone → desktop: send from Tasker
- **HTTP Request (simplest):** Method `POST`, URL `https://ntfy.sh/<reply_topic>`, Body `%par1`. Works even without the ntfy app installed.
- **Intent alternative:** *Send Intent*, Action `io.heckel.ntfy.SEND_MESSAGE`, Extras `topic:<reply_topic>` and `message:%par1`, Package `io.heckel.ntfy`, Target *Broadcast Receiver*.
- **Free-text reply from a notification:** desktop publishes with a `broadcast` button, e.g. header `Actions: broadcast, Reply, extras.cmd=reply`. Tapping sends `io.heckel.ntfy.USER_ACTION` (string extras only) → a Tasker profile on that intent shows an *Input Dialog* → HTTP POST to the reply topic. This closes the "no inline free text" gap.

## Limits & gotchas
- **Message size:** 4,096 bytes; larger bodies become an attachment.
- **Attachments on `ntfy.sh`:** up to 15 MB each, 100 MB per visitor, gone after ~3 h.
- **Rate limit (server defaults):** burst of 60 requests, then 1 every 5 s. Firebase has its own stricter limit; a 429 from Firebase blocks your IP from FCM for 10 min.
- **Action buttons:** max 3; types `view`, `http`, `broadcast` (Android intent, e.g. for Tasker), `copy`.
- **Delay without instant delivery:** the docs warn of "significant delay" in some cases. That's the normal-priority FCM batching in Doze; sending with `Priority: high` (4) or `urgent` (5) avoids it. Default-priority and muted messages can still be minutes late.
- **Unverified:** whether FCM carries the full message for access-controlled topics or only a "poll" ping that makes the app fetch it. Worth testing if you reserve topics.

## Open questions
- [ ] Reserved topics + access token: does FCM delivery still work, and does the token belong in the action button URL?
- [ ] Run the stream reader as a `systemd --user` service with reconnect and `since=`.
- [ ] `broadcast` action → Tasker for richer replies (free text via a Tasker dialog).
