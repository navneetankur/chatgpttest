# Android and linux desktop connection
Comparing solutions to connect android and linux desktop.

## Primary requirement
Send notification from desktop to android
No subscription, and no self-hosted public endpoint (server, port forward, tunnel or VPN). If I host my own server I can write my own app. One-time purchases are fine.

## Secondary requirement
Send back message from android
Connect any two devices
Tasker integration: Tasker on the phone can react to incoming messages (run a task) and send messages back to the desktop.

## Tertiary requirement
Encryption: message contents should be end-to-end encrypted, so the relay server can't read them.

Let's discuss them one by one. Add a tracker with tickbox below to mark the one which is done discussing.

## Discussion tracker
Tick a box once that tool has been discussed. Details for each are in [tool_list.md](tool_list.md).

Only tools whose notifications arrive through Google's push service (FCM), to save battery, and that need no subscription or self-hosted endpoint are tracked. The rest are in [archived_tools.md](archived_tools.md).

- [x] Telegram Bot
- [x] ntfy (public `ntfy.sh`)
- [x] Matrix (Element)
- [x] Signal (`signal-cli`)
- [x] Discord Bot
- [x] Pushover
- [x] Join (joaoapps)
- [x] Pushbullet

## Decision (Dec 2026)
**ntfy (public `ntfy.sh`) for everything.** It meets the primary and both secondary requirements, has the best Tasker support (official intents), and has almost nothing to maintain: a `curl` and a topic name.

- **Alerts:** send with `Priority: high` so FCM delivers them immediately even in Doze.
- **Tasker commands:** separate topic. Silent (muted) commands stay at default priority and may be late; for prompt commands use high priority on an unmuted topic and have Tasker dismiss the notification.
- **Replies:** action buttons, typing in the app, or a Tasker input box (`broadcast` button).
- **Encryption accepted as missing** (tertiary requirement). Never send secrets; see the security notes in [tools/ntfy.md](tools/ntfy.md#privacy--storage). If it's ever needed, a small app of your own can add it via ntfy's intent: [DIY encryption via intents](tools/ntfy.md#diy-encryption-via-intents).
- **Never commit topic names to this repo: it is public.**

**Parked:** Matrix (see [tools/matrix.md](tools/matrix.md)), for if encryption ever matters. Its cost is upkeep: crypto store, device verification, rule changes and silent decryption failures. If revived, back up the crypto store and have the desktop send itself a daily Matrix heartbeat, with an ntfy alert when it doesn't arrive.
