# Changelog

Versions follow the APK's `versionName`. Every release has one APK per CPU architecture and a
`SHA256SUMS.txt`.

## Unreleased

First public release. Nothing has shipped yet, so there is no history below this line.

Planned for `0.1.0`:

- Browser on GeckoView 155, with uBlock Origin 1.75.0 and Gecko's tracking protection
- Tabs kept across restarts, with each tab's back and forward history
- Media detection on the current page: video, audio, HLS, DASH
- Downloads through yt-dlp and gallery-dl, fetched at runtime
- Paired video and audio muxed into one file
- Download queue with a concurrency limit, an optional speed limit, and pause and resume
- Links shared from other apps download without opening the browser
- Dark Reader, page translation, find in page, desktop site
- History in SQLite, bookmarks, and a pause switch for each
- Settings: homepage, new tab, download location, default browser, app links, background and
  battery, exportable error log
