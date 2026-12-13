# Telegram Bot API

Back to [tool_list.md](../tool_list.md) · Bot API version checked: 10.3 (24 Aug 2026)

## Verdict against requirements

| Requirement | Fit | Notes |
| :--- | :--- | :--- |
| **Primary:** desktop → Android notification | ✅ Good | Delivered via FCM by the Play Store app. Use `disable_notification=true` for silent messages. |
| **Secondary:** reply from Android | ✅ Good | Direct reply from the Android notification, or tap inline keyboard buttons (arrive as `callback_query`). `force_reply` prompts the user for an answer. |
| **Secondary:** connect any two devices | ⚠️ Awkward | Only one process can poll a bot token, and bots don't see other bots' messages. Needs one bot per device, or a shared group with privacy mode off — and even then bot-to-bot messages are invisible. |
| **Tertiary:** encryption | ❌ No | Client-server encryption only; Telegram holds the keys. Secret Chats are not available to bots. |

## Privacy & storage
- Messages are stored on Telegram's cloud (MTProto client-server encryption). Telegram can read them.
- Unfetched updates are kept until the bot reads them, but **no longer than 24 hours**. If the desktop is off for a day, replies from the phone are lost.
- **Encrypting it yourself doesn't help much:** you could encrypt the text (e.g. with `age` or `gpg`) before sending, but the Telegram app would show ciphertext in the notification. That only works if something on the phone (Termux, Tasker plugin) decrypts it, which defeats the point of using the app.

## Setup
1. Create a bot with `@BotFather` (`/newbot`) and copy the token.
2. Store the token outside scripts and shell history, e.g. `~/.config/tgbot/env` with `chmod 600`:
   ```bash
   TG_TOKEN=123456:ABC...
   TG_CHAT_ID=
   ```
3. On the phone, open the bot and press **Start**. A bot cannot message you until you do this.
4. Find your `chat_id`:
   ```bash
   source ~/.config/tgbot/env
   curl -s "https://api.telegram.org/bot$TG_TOKEN/getUpdates" | jq '.result[].message.chat.id'
   ```
   Put it in `TG_CHAT_ID`.

## Send
```bash
source ~/.config/tgbot/env
curl -s -X POST "https://api.telegram.org/bot$TG_TOKEN/sendMessage" \
  --data-urlencode chat_id="$TG_CHAT_ID" \
  --data-urlencode text="Build finished: 100% & no errors"
```
`--data-urlencode` matters: plain `-d` breaks on `&`, `+` and `%`.

## Receive replies (long-poll loop)
```bash
source ~/.config/tgbot/env
offset=0
while true; do
  resp=$(curl -s "https://api.telegram.org/bot$TG_TOKEN/getUpdates?timeout=30&offset=$offset")
  echo "$resp" | jq -c '.result[]' | while read -r upd; do
    from=$(echo "$upd" | jq -r '.message.chat.id // empty')
    text=$(echo "$upd" | jq -r '.message.text // empty')
    [ "$from" = "$TG_CHAT_ID" ] && notify-send "Phone" "$text"   # ignore strangers
  done
  last=$(echo "$resp" | jq '.result[-1].update_id // empty')
  [ -n "$last" ] && offset=$((last + 1))
done
```
Without `offset`, every call returns the same updates again. Checking `chat_id` matters because anyone who finds the bot can message it.

## Limits & gotchas
- **One reader per token:** two processes calling `getUpdates` get a conflict error. Polling and webhooks are mutually exclusive.
- **Message length:** about 4096 characters per message (unverified against current docs).
- **Files:** the cloud API caps file sizes; a self-hosted local Bot API server allows uploads up to 2000 MB.
- **Formatting:** `parse_mode=MarkdownV2` requires escaping many characters; `HTML` is less painful.

## Open questions
- [ ] Run the poll loop as a `systemd --user` service.
- [ ] Inline buttons → `callback_query` handling for one-tap replies.
