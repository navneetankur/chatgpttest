# Matrix (Element X)

Back to [tool_list.md](../tool_list.md) · Docs checked: Dec 2026 (Element X Android 26.x, `matrix-commander-rs`)

## Verdict against requirements

| Requirement | Fit | Notes |
| :--- | :--- | :--- |
| **Primary:** desktop → Android notification | ✅ Good | Desktop bot account posts into an encrypted DM; Element X (Play Store) gets an FCM wake-up, syncs, decrypts and shows the notification. More moving parts than ntfy/Telegram. |
| **Secondary:** reply from Android | ✅ Best so far | It's a real chat: type free text in the room (or reply from the notification). Buttons aren't native, but text commands work fine. |
| **Secondary:** connect any two devices | ✅ Good | A room can hold any number of accounts and devices. Each extra desktop is one more bot login, and it **must be cross-signed** (see below). |
| **Secondary:** Tasker integration | ⚠️ Partial, no plugin | No Tasker plugin or intents. **Desktop → phone:** Tasker reacts to Element X's **notification** (decrypted on the phone, so the text is there). **Phone → desktop:** only AutoNotification *Reply* keeps E2EE, and only if Element X's inline reply works (open question). A Tasker *HTTP Request* to the Matrix API can't encrypt or cross-sign, so it defeats the point of Matrix. See [Tasker](#tasker). |
| **Tertiary:** encryption | ✅ Yes — first tool that passes | Olm/Megolm E2EE. The homeserver and Google only see metadata (who, which room, when), never the text. |

## Which Android app
- **Element X** (Play Store). Element Classic is being sunset at the **end of December 2026** — don't start on it.
- The Play Store build uses **Firebase (FCM)** by default → passes the battery rule. Leave the push provider on Firebase (not UnifiedPush) and don't enable any background sync.
- The F-Droid build has no Firebase → fails the battery rule.
- What reaches Google: a push for an event in an encrypted room. Even in the worst case it's ciphertext + room/event IDs; Element's push gateway (Sygnal) supports an `event_id_only` mode where only IDs are sent and the app fetches the rest itself.

## The catch: device verification is now mandatory
Since **April 2026** Element follows MSC4153: devices that aren't cross-signed **can't send, and their messages show up without content**. A bot that just logs in and posts will look broken on the phone.

So the desktop tool must be able to create cross-signing keys for the bot account and sign its own device. That rules out the old Python route:
- `matrix-nio` / `matrix-commander` (Python): no cross-signing bootstrap, and they depend on `libolm`, which is deprecated (`python-olm` wheels stop at Python 3.12).
- **Use `matrix-commander-rs`** instead: built on `matrix-rust-sdk` (same crypto as Element X), has `--bootstrap` for cross-signing and emoji verification.

## Setup
1. **Phone:** install Element X, sign in with your normal account (e.g. on `matrix.org`). Set up the recovery key when asked.
2. **Bot account:** register a second account (e.g. `@mydesk-bot:matrix.org`) — easiest via Element Web in a browser. Use a long random password.
3. **Desktop tool:**
   ```bash
   cargo install matrix-commander      # binary: matrix-commander-rs
   ```
4. **Log the bot in once** (stores credentials + crypto store under `~/.local/share/matrix-commander-rs/`, keep it `chmod 700`):
   ```bash
   matrix-commander-rs --login password \
     --homeserver https://matrix.org \
     --user-login @mydesk-bot:matrix.org \
     --device desktop-notifier
   ```
5. **Cross-sign the bot's device** (this is the step that makes the phone show its messages):
   ```bash
   matrix-commander-rs --bootstrap     # prompts for the bot's password
   ```
6. **Room:** on the phone, start a DM with `@mydesk-bot:matrix.org` (encryption is on by default). Then have the bot join it:
   ```bash
   matrix-commander-rs --room-join '!roomid:matrix.org'
   ```
   (Room ID is in Element X → room → Settings → Advanced.)
7. **(Recommended) Verify the bot user from the phone** so there are no identity warnings: open the bot's profile → Verify, and on the desktop run `matrix-commander-rs --verify emoji` and compare emojis.

## Send
```bash
matrix-commander-rs -r '!roomid:matrix.org' -m "Build finished: 100% & no errors"
echo "long output…" | matrix-commander-rs -r '!roomid:matrix.org' -m -
```
No URL-encoding issues; Markdown is supported. Messages persist in the room history (no expiry by default, see [Limits](#limits--gotchas)), so nothing is lost if the phone or desktop is offline.

## Receive replies
```bash
matrix-commander-rs -r '!roomid:matrix.org' --listen forever --output json-spec |
while read -r ev; do
  [ "$(echo "$ev" | jq -r .sender)" = "@you:matrix.org" ] || continue   # only your replies
  text=$(echo "$ev" | jq -r .content.body)
  notify-send "Phone" "$text"
done
```
The always-open sync connection lives on the desktop, so it costs the phone nothing. Unlike ntfy/Telegram, the **sender is authenticated** (cryptographically, once verified), so filtering on `.sender` is meaningful. Still match exact words — never `eval` the text.

## Tasker
No Tasker plugin; the encryption is what makes Tasker awkward here.

### Desktop → phone: run a Tasker task
- **Profile:** *Event → UI → Notification*, Owner Application = Element X, Title = the bot's name, text prefix such as `TASK:`. (Or AutoNotification *Intercept*.)
- Element X decrypts before notifying, so Tasker sees plain text — locally only; the server still sees ciphertext.
- ⚠️ Same fragility as Telegram/Discord: visible text only, grouped notifications, silent failure if the room is muted. Needs *Notification access*.

### Phone → desktop: send from Tasker
- **AutoNotification *Reply*** into the bot DM's notification: the message is sent by Element X, so it's E2EE and from your verified device. Needs a notification to reply to, and depends on Element X's inline reply working (see open questions).
- ❌ **HTTP Request to `/_matrix/client/v3/rooms/…/send`:** Tasker can't do Olm/Megolm, so the message would be plaintext in an encrypted room, from an unverified session — Element hides those since MSC4153 and it throws away the reason to use Matrix.
- To *start* a conversation from the phone there's no clean route (AutoInput driving the app UI works but is fragile).

## Limits & gotchas
- **Setup effort:** highest so far — two accounts, a crypto store to keep safe, cross-signing, a room ID. Lose `~/.local/share/matrix-commander-rs/store/` and the bot needs a new device + re-bootstrap.
- **Event size:** 64 KiB per event (spec limit). In an encrypted room the ciphertext is base64 inside a JSON wrapper, so usable plain text is roughly **45 KB** per message — about 10× ntfy's 4,096 bytes (where longer bodies turn into a ~3 h attachment). Bigger payloads go via the media repo as a file (encrypted too).
- **History retention:** messages stay **indefinitely** by default. Retention policies (`m.room.retention`, MSC1763) are optional and only apply if the server admin enables them; Synapse purges nothing in a room with no policy and no server default. No automatic message deletion found for matrix.org; some community servers set one (e.g. Systemli: 30 days). So a desktop that's been off for days or weeks catches up on every reply when the listener restarts.
- **matrix.org fair-usage cap (free accounts):** 500 MB per 24 h, 2 GB per 28 days, counting message content as well as media ([pricing page](https://matrix.org/homeserver/pricing/)). Irrelevant for notifications; matters only if you stream large logs.
- **Delivery delay:** FCM wake → app sync → decrypt. Usually seconds, can be slower in deep doze.
- **matrix.org rate limits:** a chatty bot can get HTTP 429; fine for notifications, not for log streaming.
- **Metadata isn't hidden:** the homeserver knows the bot talks to you and when. Self-hosting (Synapse/Conduit/Tuwunel) fixes that and still uses FCM, since push goes through Element's gateway, not your server.

## Open questions
- [ ] Confirm `--bootstrap` alone is enough for Element X to show the bot's messages (no extra `--verify manual-device` needed).
- [ ] Confirm the `json-spec` output fields (`.sender`, `.content.body`) on a real run.
- [ ] Run the listener as a `systemd --user` service; check it resumes cleanly after sleep.
- [ ] Does Element X's inline notification reply work for the bot DM (vs. opening the app)?
