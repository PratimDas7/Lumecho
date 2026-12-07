# Lumecho

<img src="logo.svg" alt="Lumecho logo" width="96">

**Talk with light. No internet needed.**

Lumecho sends messages between two phones using light. One phone flashes its screen or torch, and the other phone's camera reads the flashes and shows the message. No internet, no data, no Bluetooth, no account.

**Use it on the web or as an app:**

- **Web:** open https://pratimdas7.github.io/Lumecho/ in Chrome.
- **App:** install it from Chrome (menu, then **Install app**) for its own icon, full screen and offline use, or build the Android APK (see below).

It works fully offline after the first load.

## How it works

1. Type a message (up to 500 letters) or tap a quick message like "Need help".
2. The app turns it into 1s and 0s. Long messages are packed smaller first, so they send faster.
3. The screen, the torch, or both flash: bright is 1, dark is 0.
4. The other phone's camera watches the whole view and finds the flashing light by itself.
5. A smart filter, which runs on the phone with no internet, ignores other lights, glow, reflections and video on a screen. It follows several lights at once and keeps the one that forms a valid message.
6. Letters appear live as they arrive. A CRC-16 check proves nothing was damaged.
7. The speed is found automatically, in live mode and in recorded-video mode, so the two phones do not need the same speed setting.

## Features

- Live camera reading and recorded-video reading, switched at the top of the Receive tab.
- Send with screen, torch, or both, at Slow, Normal or Fast speed. Before sending it shows how many flashes it needs and how long it takes, then a 2-second countdown. While sending it shows the flash number and the time left, and afterwards a summary.
- Exposure control: lock exposure, adjust it with a slider where the phone allows it, and a software brightness correction where it does not.
- Signal meter, live brightness graph, and the text appearing live while receiving, with the number of flashes read and the time left. Long packed messages also appear live. A summary shows how many flashes were read and how long it took.
- Stops at once when you leave the app. Stop button in torch mode, tap-to-stop in screen mode.
- Message history on the phone only, copy button, light and dark themes, vibration feedback.
- Works offline.

## Install as an app

- **Installed web app:** open the link above in Chrome on Android, tap the menu, then **Install app**.
- **Android APK:** this repository has a GitHub Actions workflow (`.github/workflows/android.yml`). Open the **Actions** tab, run **Build Android app**, then download the `Lumecho-apk` file from the finished run and install it (allow "install unknown apps" when asked). The camera and screen sending work. Torch sending may not work inside an APK, so use the installed web app for the torch.

## Message format (version 2)

Any device that follows this format can send a message the app can decode.

| Field | Value |
|---|---|
| Symbols | Bright = 1, dark = 0. One symbol lasts 100, 133 or 200 ms |
| Before sending | Dark for about 2 seconds |
| Start | Symbol 1 (bright), then symbol 0 (dark) |
| Flags | 1 byte. High 4 bits = version (2). Lowest bit = 1 if the message is packed with deflate |
| Length | 2 bytes: number of payload bytes (0 to 3100) |
| Payload | The message bytes (UTF-8 text, or the packed bytes) |
| Check | 2 bytes CRC-16 (CCITT, polynomial 0x1021, start 0xFFFF) over flags, length and payload |

## Limits

- Speed is about 5 to 10 bits per second. A short message takes seconds. A 500-letter message takes about 2 to 9 minutes, depending on the speed and how well the text packs. Keep both phones steady.
- The phones must see each other. The torch reaches farther than the screen.
- Torch sending works only in Android Chrome with a rear camera.
- Phones switch off the camera and torch when an app is in the background, so light stops when you leave the app.
- Exposure lock depends on the phone. Use a dim room if it is not available.

## Safety

Rapid flashing can affect people with photosensitive epilepsy. Never point the flashing light at anyone's face.

## Hosting

GitHub only: the code is in this repository and it is hosted with GitHub Pages. Files: `index.html` (the app), `sw.js` and `manifest.webmanifest` (offline and install), `icon-192.png`, `icon-512.png` and `logo.svg`.

Made for the Rastriya Bal Bigyanik exhibition.
