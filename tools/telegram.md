# Telegram Bot API

Back to [tool_list.md](../tool_list.md) · Bot API version checked: 10.3 (24 Aug 2026)

## Verdict against requirements

| Requirement | Fit | Notes |
| :--- | :--- | :--- |
| **Primary:** desktop → Android notification | ✅ Good | Delivered via FCM by the Play Store app. Use `disable_notification=true` for silent messages. |
| **Secondary:** reply from Android | ✅ Good | Direct reply from the Android notification, or tap inline keyboard buttons (arrive as `callback_query`). `force_reply` prompts the user for an answer. |
| **Secondary:** connect any two devices | ⚠️ Workable (since May 2026) | Only one process can poll a bot token, so each device needs its own bot. Since **Bot-to-Bot Communication Mode** (May 2026) bots can DM each other by `@username` if **both** have the mode on in @BotFather, or talk in a shared group. Guard against reply loops (dedupe, rate-limit). |
| **Secondary:** Tasker integration | ⚠️ Works, no plugin | No Tasker plugin or intents. **Desktop → phone:** Tasker reacts to the Telegram **notification**. **Phone → desktop:** Tasker *HTTP Request* from a separate "phone bot" that DMs the desktop bot (bot-to-bot mode), or AutoNotification *Reply* to the bot's notification. See [Tasker](#tasker). |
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

## Tasker
Telegram has no Tasker plugin, so both directions go around the app (same pattern as [Discord](discord.md#tasker)).

### Desktop → phone: run a Tasker task
- **Profile:** *Event → UI → Notification*, Owner Application = Telegram, Title = the bot's name, text starting with a prefix such as `TASK:`. (Or AutoNotification *Intercept* for more fields.)
- **Task:** parse the text, e.g. desktop sends `TASK:torch_on` → Tasker runs `torch_on`.
- ⚠️ Only the visible notification text is available, several messages can be grouped into one notification, and it fails silently if the bot chat is muted or Do Not Disturb hides it. Tasker / AutoNotification need *Notification access*.
- Don't have Tasker poll `getUpdates` itself: it breaks the battery rule and conflicts with the desktop's poller.

### Phone → desktop: send from Tasker
- **Option 1 — phone bot (bot-to-bot):** create a second bot just for the phone and turn on *Bot-to-Bot Communication Mode* for **both** bots in @BotFather. Tasker *Net → HTTP Request*: Method `POST`, URL `https://api.telegram.org/bot<PHONE_BOT_TOKEN>/sendMessage`, Body `chat_id=@your_desktop_bot&text=%par1`, Content type `application/x-www-form-urlencoded`. The desktop loop must accept messages whose `.message.from.username` is the phone bot (the `chat_id` filter above only matches you). Only the phone bot's token lives on the phone.
- **Option 2 — reply as you:** AutoNotification *Reply* types into the bot's notification inline-reply field. The desktop loop already accepts it. Needs a notification to reply to, so it can't start a conversation.
- ❌ Don't send with the **desktop** bot's token: bots don't receive their own messages, so the desktop never sees it.

## Limits & gotchas
- **One reader per token:** two processes calling `getUpdates` get a conflict error. Polling and webhooks are mutually exclusive.
- **Message length:** about 4096 characters per message (unverified against current docs).
- **Files:** the cloud API caps file sizes; a self-hosted local Bot API server allows uploads up to 2000 MB.
- **Formatting:** `parse_mode=MarkdownV2` requires escaping many characters; `HTML` is less painful.

## Open questions
- [ ] Run the poll loop as a `systemd --user` service.
- [ ] Inline buttons → `callback_query` handling for one-tap replies.
