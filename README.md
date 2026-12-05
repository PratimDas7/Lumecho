# Lumecho

<img src="logo.svg" alt="Lumecho logo" width="96">

**Talk with light. No internet needed.**

Lumecho is a free web app that sends short messages between two phones using light. One phone flashes its screen or torch, and the other phone's camera reads the flashes and shows the message. It runs in the browser, works offline after the first load, has no server and no account, and needs no extra hardware.

Live app: `https://YOURNAME.github.io/lumecho/` (replace YOURNAME with your GitHub username)

## How it works

1. Type a short message (up to 40 letters), or tap a quick message like "Need help".
2. The app turns it into 1s and 0s and adds a start signal, a length and a check code.
3. The screen, the torch, or both flash: bright is 1, dark is 0.
4. The other phone's camera watches the whole view and finds the flashing light by itself. Other lights, like lamps or blinking LEDs, are followed in parallel and ignored if they do not form a valid message.
5. Letters appear live as they arrive. The check code (CRC-8) confirms nothing was damaged.
6. **Decode video** reads a video you recorded earlier and finds the speed by itself.

## Features

- Send with screen, torch, or both, at Slow, Normal or Fast speed.
- Live reading with automatic light finding, a signal meter, a live brightness graph and the received bits.
- Camera exposure lock where the phone allows it, so brightness changes do not confuse the reader.
- Stops at once when you leave the app, with a Stop button in torch mode and tap-to-stop in screen mode.
- Message history on the phone only, copy button, light and dark themes, vibration feedback.
- Installable as an app, and fully offline after the first load.

## Install as an app

- **Easiest:** open the live link in Chrome on Android and tap the menu, then **Install app** (or use the Install button in Settings). It gets its own icon, opens full screen and works offline.
- **Android APK:** this repository includes a GitHub Actions workflow (`.github/workflows/android.yml`). Open the **Actions** tab, run **Build Android app**, then download the `Lumecho-apk` file from the finished run. Install it on an Android phone (allow "install unknown apps" when asked). The camera and screen sending work. Torch sending may not work inside an APK, so use the installed web app for the torch.

## Message format

Any device that follows this format can send a message the app can decode.

| Field | Value |
|---|---|
| Symbols | Bright = 1, dark = 0. One symbol lasts 100, 133 or 200 ms |
| Before sending | Dark for about 2 seconds |
| Start | Symbol 1 (bright), then symbol 0 (dark) |
| Length | 1 byte: number of message bytes (0 to 60) |
| Message | Text bytes in UTF-8, most significant bit first |
| Check | 1 byte CRC-8 (polynomial 0x07, start value 0) over the message bytes |

## Limits

- Speed is about 5 to 10 bits per second, so it is for short messages, not files.
- The phones must see each other. The torch reaches farther than the screen.
- Torch sending works only in Android Chrome with a rear camera.
- Phones switch off the camera and torch when an app is in the background, so light stops when you leave the app.
- Exposure lock depends on the phone. Use a dim room if it is not available.

## Safety

Rapid flashing can affect people with photosensitive epilepsy. Never point the flashing light at anyone's face.

## Hosting

GitHub only: the code is in this repository and it is hosted with GitHub Pages. Files: `index.html` (the app), `sw.js` and `manifest.webmanifest` (offline and install), `icon-192.png`, `icon-512.png` and `logo.svg`.

Made for the Rastriya Bal Bigyanik exhibition.
