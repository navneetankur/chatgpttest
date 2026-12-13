# Home Assistant Companion

Back to [archived_tools.md](../archived_tools.md) · **Archived:** fails the no-subscription / no-own-endpoint rule. · Docs checked: Dec 2026 (companion.home-assistant.io: actionable notifications, notification commands, notification details; developers.home-assistant.io push docs; HA community forum). Items marked unconfirmed were not verified against current docs or a live test.

## Verdict against requirements

| Requirement | Fit | Notes |
| :--- | :--- | :--- |
| **Primary:** desktop → Android notification | ✅ Good (if you run HA) | Desktop script calls the HA REST API service `notify.mobile_app_<phone>`. HA hands it to the Nabu Casa push relay → FCM → the Play Store ("full") app. No port forwarding needed for delivery. ⚠️ **500 notifications per day per device**, reset at midnight UTC. ⚠️ Needs a Home Assistant server running 24/7. |
| **Secondary:** reply from Android | ✅ Good (needs remote access) | Up to **3 action buttons** plus a `REPLY` action (or `behavior: textInput`) that gives a **free-text box** in the notification. The answer arrives as a `mobile_app_notification_action` event with `reply_text`. ⚠️ The tap/reply travels **phone → your HA URL**, so away from home the phone needs remote access (Nabu Casa Cloud, Tailscale/WireGuard, or an exposed URL). Delivery itself works without it. |
| **Secondary:** connect any two devices | ✅ Good, hub-shaped | Every phone with the app gets its own `notify.mobile_app_*` service; any desktop with a token can send to any of them and listen to HA's WebSocket event bus. Desktop ↔ desktop works via fired events. Everything routes through the HA server. |
| **Secondary:** Tasker integration | ✅ Good (both directions) | **Desktop → phone:** `message: command_broadcast_intent` sends a broadcast intent that Tasker's *Intent Received* event catches. Notification commands **don't count** toward the 500/day limit. **Phone → desktop:** Tasker *HTTP Request* to the HA REST API (fire an event), or a broadcast intent registered in the app's *Last Update* sensor, which shows up as an `android.intent_received` event. |
| **Tertiary:** encryption | ❌ Not E2EE | Docs: traffic is SSL-encrypted hop by hop, but notification contents are **not encrypted on FCM** and could be processed by Google. The relay says it stores no content, only push registration data and a daily counter. Replies go phone → your own server (TLS), which is fine if HA is yours. |

**Summary:** the richest notification feature set so far (free-text reply, buttons, best Tasker story with intents both ways, commands outside the rate limit), and the content lives on your own server. The cost is running Home Assistant (plus remote access for replies away from home), and no E2EE on the FCM leg. Overkill unless HA is already running, or you'd use it anyway.

## FCM / battery rule
- Use the **full** flavor from the Play Store. The **minimal** (F-Droid / no Google) flavor has no FCM.
- In the app: *Settings → Companion app → (server) → Persistent connection* → **Never**. Any other value turns on **local push**, which keeps a WebSocket open with a persistent notification; that fails the battery rule (though it skips the rate limit).
- A custom FCM project (your own Firebase + relay) is possible but means building the app yourself; not worth it here.

## Cost
- **Home Assistant:** free, self-hosted. It can run on the Linux desktop itself (`docker run ... ghcr.io/home-assistant/home-assistant:stable`), but then notifications only flow while the desktop is on.
- **Push relay:** free, no Nabu Casa subscription needed for FCM delivery.
- **Remote access** (for replies/buttons away from home): Nabu Casa Cloud (paid subscription, ~$6.50/month, price unconfirmed for 2026) or free alternatives: Tailscale/WireGuard on the phone, or your own reverse proxy / Cloudflare tunnel.

## Setup
1. Run Home Assistant somewhere always-on (Pi, NAS, server, or Docker on the desktop).
2. Install **Home Assistant** from the Play Store on the phone, log in, keep *Persistent connection* = Never. The phone appears as `notify.mobile_app_<device_name>` (check in *Developer tools → Actions*).
3. In HA, *Profile → Security → Long-lived access tokens* → create one for the desktop. Store it in a `chmod 600` file, e.g. `~/.config/hass/env`:
   ```bash
   HA_URL=http://homeassistant.local:8123
   HA_TOKEN=eyJhbGciOi...
   HA_PHONE=mobile_app_pixel_8
   ```
4. Set up remote access (Nabu Casa or VPN) if replies must work away from home.

## Send (desktop → phone)
```bash
. ~/.config/hass/env
jq -n --arg t "Linux Alert" --arg m "Build finished: 100% & no errors" \
  '{title:$t, message:$m, data:{tag:"build", actions:[
      {action:"REPLY", title:"Reply"},
      {action:"RERUN", title:"Re-run"}]}}' \
| curl -s -H "Authorization: Bearer $HA_TOKEN" -H 'Content-Type: application/json' \
    --data-binary @- "$HA_URL/api/services/notify/$HA_PHONE"
```
- Max 3 actions on Android. `action: URI` with `uri:` opens a link or HA view.
- Extra keys in `data` (e.g. `tag`, a custom `id`) come back in the action event, so the desktop can tell which alert was answered.
- `data: {priority: high, ttl: 0}` delivers faster on Doze (critical-style), per the docs.

## Receive replies (phone → desktop)
Listen on HA's WebSocket API for `mobile_app_notification_action`. The connection stays open on the **desktop**, costing the phone nothing. Untested sketch with `websocat` + `jq`:
```bash
#!/usr/bin/env bash
. ~/.config/hass/env
ws="${HA_URL/http/ws}/api/websocket"
{ printf '{"type":"auth","access_token":"%s"}\n' "$HA_TOKEN"
  echo '{"id":1,"type":"subscribe_events","event_type":"mobile_app_notification_action"}'
  sleep infinity; } \
| websocat -t "$ws" \
| jq --unbuffered -c 'select(.type=="event") | .event.data | {action, reply_text, tag}' \
| while read -r ev; do
    notify-send "Phone: $(jq -r .action <<<"$ev")" "$(jq -r '.reply_text // ""' <<<"$ev")"
  done
```
Run it as a `systemd --user` service with `Restart=always`. Alternative without a listener: an HA automation on that event that calls `shell_command` / `rest_command` toward the desktop.

## Tasker
### Desktop → phone: run a task
```bash
jq -n '{message:"command_broadcast_intent", data:{
  intent_package_name:"net.dinglisch.android.taskerm",
  intent_action:"linux.desktop.CMD",
  intent_extras:"cmd:backup,arg:now"}}' \
| curl -s -H "Authorization: Bearer $HA_TOKEN" -H 'Content-Type: application/json' \
    --data-binary @- "$HA_URL/api/services/notify/$HA_PHONE"
```
Tasker profile: *Event → System → Intent Received*, action `linux.desktop.CMD`; extras show up as `%cmd`, `%arg`. No visible notification, and it doesn't count toward the daily limit. Exact extras syntax: see the docs' *Broadcast Intent* section.

### Phone → desktop: send from Tasker
*Net → HTTP Request*: `POST $HA_URL/api/events/phone_message`, header `Authorization: Bearer <token>`, body `{"text":"%par1"}`. The desktop listener subscribes to `phone_message` as well. Needs the token on the phone (Tasker variable) and remote access when away from home.

## Limits & gotchas
- **Not E2EE**: FCM leg is readable by Google. Don't send secrets.
- **500 per day per device**; failed sends, critical alerts and notification commands are exempt.
- **Replies need the phone to reach HA.** Users report buttons silently failing away from home without remote access.
- **Running a server** is the real cost: updates, backups, uptime. Easy if HA already exists, heavy otherwise.
- Forum reports in 2025–26 of FCM notifications occasionally not arriving with the rate-limit screen showing 0/0; check *Settings → Companion app → Troubleshooting*.
- The long-lived token has full HA access; keep it out of shell history and repos.

## Open questions
- [ ] Does a reply typed with no network (or no remote access) get queued and sent later, or is it lost?
- [ ] Exact `intent_extras` format for multiple string extras reaching Tasker variables.
- [ ] Current Nabu Casa price in 2026.
