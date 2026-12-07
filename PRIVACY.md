# Readondo Privacy Policy

Last updated December 7, 2026

This policy applies to the Readondo browser extension distributed through the Chrome Web Store. Readondo brings posts from public Telegram channels you choose into a single feed. You can use it without signing in to Telegram.

## Information Readondo handles

- **Subscriptions and preferences.** Readondo stores the channels you follow, your display and notification settings, and feed state such as unread counts and the result of the last refresh.
- **Public Telegram content.** Readondo retrieves public channel names, descriptions, avatars, posts, and related media to build the feed. It stores copies of posts, including bookmarks and earlier versions of edited posts, so you can read and search them locally. If you enable notifications, Chrome may display a channel name and a short excerpt from a new public post.
- **Media and downloads.** Readondo caches images and videos to display them again without downloading them each time. When you save a video to disk, Readondo can store its Chrome download ID and file path so it can find that copy later.
- **Import and export.** Readondo reads a file when you choose to import it. When you export your data, Chrome saves a file containing your subscriptions, settings, and bookmarked posts to your device.

Readondo keeps its subscriptions, preferences, feed data, and cache in Chrome's local extension storage and IndexedDB. The extension has no developer-operated backend, cloud sync, advertising, or analytics. The developer does not receive your subscriptions, settings, bookmarks, downloads, or usage data from the extension. Readondo does not sell user data or use it for advertising or credit decisions.

## Requests to Telegram and other sites

Readondo sends HTTPS requests directly from your browser to `t.me` to retrieve public channel pages and individual posts, including during background refreshes of followed channels. It loads media from Telegram's content delivery network at `telesco.pe`. Telegram can receive the requested channel, post, or media URL and standard connection information such as your IP address. Readondo fetches public channel and post pages without Telegram login credentials. [Telegram Privacy Policy](https://telegram.org/privacy)

Media linked from public posts may also be loaded from the host that serves it. When your browser loads that media or you open an external link, the destination can receive standard request information such as your IP address. The destination's privacy policy applies to those requests.

## Retention and your controls

- Readondo limits the number of ordinary posts it keeps per channel. Bookmarks are kept until you remove them, and local copies of posts may remain available after the original is edited or removed from Telegram.
- When you unfollow a channel, Readondo stops checking it in the background and removes its subscription, unbookmarked posts, and cached videos. Any bookmarked posts from the channel remain available until you remove those bookmarks.
- You can change cache size limits and clear cached images and videos in Readondo's settings. You can also turn off notifications globally or for individual channels.
- Uninstalling Readondo removes its local extension data. To remove files you have exported or saved to disk, delete them using your operating system.

## Chrome Web Store Limited Use

Readondo's use of user data complies with the Chrome Web Store User Data Policy, including its Limited Use requirements. Readondo uses the data it handles to provide and maintain the public Telegram channel feed and its related features. [Chrome Web Store Limited Use policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use)

## Contact

For questions about this policy or how Readondo handles data, use the developer contact information on the Readondo listing in the Chrome Web Store.
