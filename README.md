# <sub><img src="assets/readondo-icon.png" width="28" height="28" alt=""></sub>&ensp;Readondo

Read public Telegram channels in one feed without a Telegram account. Add channels by `@username` or `t.me` link, bookmark posts, and find them again with search.

[![Install from Chrome Web Store](assets/chrome-web-store-install.png)](https://chromewebstore.google.com/detail/readondo/iigdgbcdfeoloojkkojgfchkmadalkja)

**[Download the latest release](/../../releases/latest)** · [All releases and changelogs](/../../releases)

![Readondo in dark mode with an English interface and subscriptions to Pavel Durov and Telegram News](assets/readondo-feed.png)

*The Readondo browser extension with subscriptions to [Pavel Durov](https://t.me/s/durov) and [Telegram News](https://t.me/s/telegram).*

## Features

- **One feed for all your subscriptions.** Read posts in chronological order or open a channel on its own. You can also keep a subscription out of the main feed.
- **Search and saved posts.** Search post text and bookmark posts you want to revisit.
- **Media in the feed.** View photos and play videos inside posts. Readondo also displays polls, quotes, forwarded posts, and link previews.
- **Edit history.** When Readondo detects an edit, it keeps the previous version. A post it has already loaded can stay in the feed with a deletion label after its removal from the channel.
- **Background updates.** See new-post counts and turn on notifications in Settings.
- **Themes and data transfer.** Choose light, dark, or pure black. Export your subscriptions, favorites, and settings to move them between the app and the browser extension.

## Download and install

Open **Releases** on GitHub and choose the file for your platform under **Assets**. The Android app and the browser extension may ship on different dates. If your download is missing from the latest release, check the previous releases.

| Platform | Download |
| --- | --- |
| **Android 8.0 or later** | Readondo APK |
| **Chrome, Microsoft Edge, or Vivaldi on desktop** | `readondo-<version>.zip` |
| **Firefox 140 or later on desktop** | A signed `.xpi` for regular installation, or `readondo-firefox-<version>.zip` for temporary use |

On Windows, macOS, and Linux, use Readondo through one of the supported browsers. An iPhone or iPad app is not yet available.

### Android

Open the downloaded `.apk` on your device and confirm the installation. If Android prompts you for permission, open Settings from the prompt and allow installation from the app you used to open the file.

### Chrome, Edge, and Vivaldi

1. Extract the ZIP archive to a folder you can keep on your computer.
2. Open your browser's extensions page (`chrome://extensions`, `edge://extensions`, or `vivaldi://extensions`) and turn on **Developer mode**.
3. Select **Load unpacked** and choose the folder containing `manifest.json`.

### Firefox

Open `about:addons`, select the gear icon, choose **Install Add-on From File…**, and open the signed `.xpi`.

If the release only offers a ZIP, open `about:debugging#/runtime/this-firefox`, select **Load Temporary Add-on…**, and choose the ZIP file. The extension will stay installed until you restart Firefox.

## Get started

1. Open the Android app or click the Readondo icon in your browser toolbar.
2. Enter a public channel's `@username` or paste its link, then add it to your subscriptions.
3. Select **All channels** to browse the combined feed, or select a subscription to read that channel on its own.

Readondo supports channels with a public Telegram web preview (`t.me/s/…`). Private channels, personal chats, and groups are unavailable.
