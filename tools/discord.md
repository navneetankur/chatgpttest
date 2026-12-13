# Discord Bot

Back to [tool_list.md](../tool_list.md) · Docs checked: Dec 2026 (API v10, `discord.py` 2.x)

## Verdict against requirements

| Requirement | Fit | Notes |
| :--- | :--- | :--- |
| **Primary:** desktop → Android notification | ✅ Good | Bot sends you a **DM** (always notifies) or posts in a private server channel. Discord Android (Play Store) is woken by FCM. |
| **Secondary:** reply from Android | ✅ Good | Free text in the DM, plus **buttons** (message components) — the only tool so far with both. Desktop reads replies over the Gateway or by polling REST. |
| **Secondary:** connect any two devices | ✅ Good | One private server, a channel per device; every desktop runs a bot or posts via webhook, every phone/PC with Discord reads it. |
| **Secondary:** Tasker integration | ⚠️ Works, no plugin | No official Tasker plugin or intents. **Phone → desktop:** Tasker *HTTP Request* to a webhook or the bot API (easy). **Desktop → phone:** Tasker reacts to the Discord **notification** (built-in *Notification* event or AutoNotification Intercept) — no extra battery, but depends on the notification text. See [Tasker](#tasker) below. |
| **Tertiary:** encryption | ❌ No | Text is only client↔server (TLS). Discord's E2EE (DAVE, finished March 2026) covers **voice/video calls only**, and Discord says it has no plans to extend it to text. Discord can read everything; content may also pass through FCM. |

**Summary:** same class as Telegram — easy, reliable, nice UI, but fails encryption. Beats Telegram on reply options (buttons + free text); Telegram is simpler to script (plain HTTP long-polling, no Gateway).

## Which Android app
- **Discord from the Play Store** uses FCM → passes the battery rule.
- Without Google Play Services, Discord has no fallback push channel → you just don't get notifications (the app doesn't keep its own socket open in the background).
- **Notify settings:** DMs notify by default. A server channel only notifies if you set that server/channel to *All Messages* (servers you join often default to *@mentions only*) — or have the bot mention you (`<@YOUR_USER_ID>`).

## Two ways to send

### A — Webhook (send only, simplest)
Server → channel settings → *Integrations* → *Webhooks* → *New Webhook* → copy the URL. No bot, no token, no code. Posts to a channel, **cannot DM** and **cannot read replies**.

### B — Bot (send + receive) — recommended
1. <https://discord.com/developers/applications> → *New Application* → *Bot* → *Reset Token*, copy the token. Leave **Public Bot** off.
2. **Message Content intent: not needed** — bots always get the text of DMs sent to them and of messages that @mention them. Only turn it on if the bot must read ordinary channel messages.
3. Create a private server (just you), invite the bot: *OAuth2 → URL Generator* → scope `bot`, permissions *Send Messages*, *Read Message History* → open the URL. A bot can only DM users it shares a server with.
4. Turn on *Developer Mode* in your Discord settings, long-press your name → *Copy User ID*.
5. Store the token in a file readable only by you (`chmod 600`); it gives full control of the bot.

## Send
```bash
# Webhook
msg='Build finished: 100% & no errors'
curl -s -H 'Content-Type: application/json' \
  -d "$(jq -nc --arg m "$msg" '{content:$m}')" "$WEBHOOK_URL"

# Bot → DM (open the DM channel once, then reuse its id)
TOKEN=$(cat ~/.config/discord-bot/token)
api() { curl -s -H "Authorization: Bot $TOKEN" -H 'Content-Type: application/json' "$@"; }

DM=$(api -d '{"recipient_id":"YOUR_USER_ID"}' https://discord.com/api/v10/users/@me/channels | jq -r .id)
api -d "$(jq -nc --arg m "$msg" '{content:$m}')" "https://discord.com/api/v10/channels/$DM/messages"
```
- Limit: 2000 characters per message (use an embed or a file attachment for more).
- **Buttons:** add `components` to the payload, e.g. `{content:$m, components:[{type:1, components:[{type:2, style:3, label:"Approve", custom_id:"approve"}]}]}`. Clicks arrive as interactions on the Gateway — they need the Gateway receiver below, not REST polling.
- Gotcha: a brand-new bot must have connected to the Gateway **at least once** before it may send messages over REST. Running the receiver once is enough.

## Receive replies

### Gateway (`discord.py`) — handles text and buttons
```python
# pip install discord.py   (run as a systemd --user service)
import discord, subprocess, pathlib
ME = 123456789012345678                      # your user id
intents = discord.Intents.none(); intents.dm_messages = True
client = discord.Client(intents=intents)

@client.event
async def on_message(m):
    if m.author.id == ME and m.guild is None:          # only your DMs
        subprocess.run(["notify-send", "Phone", m.content])

@client.event
async def on_interaction(i):                           # button clicks
    if i.user.id == ME and i.data.get("custom_id") == "approve":
        await i.response.send_message("Approved ✔")
        subprocess.run(["notify-send", "Phone", "approve"])

client.run(pathlib.Path("~/.config/discord-bot/token").expanduser().read_text().strip())
```
The always-open WebSocket is on the desktop, so it costs the phone nothing. The sender is authenticated by Discord, so filtering on `author.id` is meaningful (as long as you trust Discord). Match exact words — never `eval` the text.

### REST polling — text only, no library
```bash
last=$(api "https://discord.com/api/v10/channels/$DM/messages?limit=1" | jq -r '.[0].id')
while sleep 5; do
  api "https://discord.com/api/v10/channels/$DM/messages?after=$last" |
  jq -c 'reverse[] | select(.author.id=="YOUR_USER_ID")' |
  while read -r m; do notify-send "Phone" "$(jq -r .content <<<"$m")"; done
  last=$(api "https://discord.com/api/v10/channels/$DM/messages?limit=1" | jq -r '.[0].id')
done
```
Fine at a few seconds' interval within rate limits, but the Gateway is the intended way.

## Tasker
Discord has no Tasker plugin, so both directions go around the app.

### Desktop → phone: run a Tasker task
Have Tasker trigger on the Discord notification that FCM already delivers — nothing extra stays awake.
- **Profile:** *Event → UI → Notification*, Owner Application = Discord, Title/Text filter = your bot's name or a prefix such as `TASK:`. (Or AutoNotification *Intercept*, which exposes more fields: `%antitle`, `%antext`, the buttons.)
- **Task:** parse the text, e.g. desktop sends `TASK:torch_on` → Tasker matches `torch_on` and runs it.
- Use a **dedicated private channel** (or the bot DM) with notifications set to *All Messages*, so every command produces a notification. Optionally cancel it in the task so the shade stays clean.
- ⚠️ Fragile points: only the visible notification text is available (long messages truncated, several messages may be grouped into one notification), and it fails silently if Discord notifications are muted or Do Not Disturb hides them. Tasker / AutoNotification need *Notification access*.
- Anyone who can post in that channel can trigger tasks → keep the server private and filter on the bot's name in the title.

### Phone → desktop: send from Tasker
Tasker's built-in *Net → HTTP Request* action, no plugin:
- **Easiest:** POST to a **webhook** of a `phone-to-desktop` channel. Method `POST`, URL = webhook URL, Headers `Content-Type:application/json`, Body `{"content":"%par1"}`. The desktop bot reads that channel (for webhook posts in a server channel it needs the **Message Content intent** turned on in the portal — free and unreviewed for a private bot under 100 servers).
- **Alternative:** call the bot API with the bot token (`Authorization: Bot …`) — but then the token lives on the phone; a webhook URL only allows posting to one channel, so it's the safer secret to store.
- **Reply to a notification:** AutoNotification's *Reply* action can type into Discord's inline-reply field, so a task can answer the bot's DM as you (sent as a normal DM, which the desktop bot already receives).

## Limits & gotchas
- **Not E2EE**, and Discord scans message content for moderation. Don't send secrets.
- **Gateway is more work than Telegram's** HTTP long-poll: needs a library (heartbeat, reconnect, resume) and a long-running process.
- **Rate limits:** ~5 messages / 5 s per channel; webhooks ~30 / min per channel. Plenty for notifications.
- **Account risk:** Discord ToS forbids self-bots (automating your own user account) — always use a real bot account.
- **Token = full bot control.** If leaked, reset it in the developer portal.
- **Privileged-intent review** only matters for bots in 100+ servers; irrelevant for a private bot.

## Open questions
- [ ] Do button clicks / inline replies from the **notification shade** work on Android, or must the app be opened? (Likely must open the app.)
- [ ] Confirm the "connect to Gateway once before REST send" requirement still applies to new bots.
- [ ] Does the FCM payload carry the message text (visible to Google) or only a wake-up?
