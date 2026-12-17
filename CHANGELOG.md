# Changelog

Versions follow the APK's `versionName`. Every release has one APK per CPU architecture and a
`SHA256SUMS.txt`.

## 1.0.0

First public release.

- Browser on GeckoView 155, with uBlock Origin 1.75.0 and Gecko's tracking protection
- Tabs kept across restarts, with each tab's back and forward history
- Media detection on the current page, covering video, audio, HLS and DASH
- Downloads through yt-dlp and gallery-dl, fetched at runtime rather than frozen into the APK
- Paired video and audio muxed into one file
- Download queue with a concurrency limit, an optional speed limit, and pause and resume
- Links shared from other apps download without opening the browser
- Dark Reader, page translation, find in page, desktop site
- History in SQLite, bookmarks, and a pause switch for each
- Settings for homepage, new tab, download location, default browser, app links, background and
  battery, exportable error log

Tested against Instagram, TikTok, YouTube, X (Twitter), Telegram Web (the K version) and ordinary
sites that serve video directly, on an Asus Zenfone 10 (Android 15) and a Huawei MatePad
(Android 10 / HarmonyOS 2.0).

The `armeabi-v7a` and `x86_64` builds are published but have not been run on real hardware. Both
test devices are arm64.
