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
