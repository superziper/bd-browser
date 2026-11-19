<div align="center">

# BD

### An Android browser that downloads what it finds

<img src="docs/logo.svg" width="96" alt="BD logo">

*Browse and download. A browser built on GeckoView, running the real uBlock Origin
extension, with a download manager behind the toolbar.*

[![Release](https://img.shields.io/github/v/release/superziper/bd-browser?color=4CC2FF&label=release&cacheSeconds=3600)](https://github.com/superziper/bd-browser/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/superziper/bd-browser/total?color=4CC2FF&cacheSeconds=3600)](https://github.com/superziper/bd-browser/releases)
![Android](https://img.shields.io/badge/Android-8.0%2B-4CC2FF)
![ABI](https://img.shields.io/badge/arm64%20·%20arm%20·%20x86__64-4CC2FF)

**One APK. No store, no account, and nothing to fetch before it works.**

<!-- HERO SCREENSHOT: capture at ~900px wide, then uncomment.
<img src="docs/images/browse.png" alt="BD browsing with uBlock Origin active" width="900">
-->

**[SCREENSHOT PLACEHOLDER: hero image, not captured yet]**

</div>

---

**BD** is an Android browser built on **GeckoView**, the same engine that runs Firefox. The ad
blocking is done by the genuine [uBlock Origin](https://github.com/gorhill/uBlock) extension
loaded into Gecko, not by a filter list reimplemented in app code, so it behaves the way uBO
behaves on the desktop.

The other half is a download manager. BD watches the page you are on for video, audio, HLS and
DASH streams, counts what it finds on the toolbar, and saves any of it. The extraction is handled
by [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [gallery-dl](https://github.com/mikf/gallery-dl)
running on a Python interpreter inside the app.

It does **not** break paywalls or DRM, and it reaches nothing your own signed-in session cannot
already reach. What you choose to download, and whether you have the right to, is yours to answer.

---

## Screenshots

> **Not captured yet.** This section is a placeholder. The images below are planned at three
> across, roughly 260px each.

<!-- Uncomment each as it is captured.
<table>
<tr>
<td width="33%"><img src="docs/images/browse.png" alt="Browsing"><br><sub><b>Browsing</b></sub></td>
<td width="33%"><img src="docs/images/tabs.png" alt="Tab list"><br><sub><b>Tabs</b></sub></td>
<td width="33%"><img src="docs/images/media.png" alt="Media found on the page"><br><sub><b>Media found</b></sub></td>
</tr>
<tr>
<td><img src="docs/images/downloads.png" alt="Downloads"><br><sub><b>Downloads</b></sub></td>
<td><img src="docs/images/settings.png" alt="Settings"><br><sub><b>Settings</b></sub></td>
<td><img src="docs/images/share.png" alt="Shared link"><br><sub><b>Shared link</b></sub></td>
</tr>
</table>
-->

---

## Features

- **The real uBlock Origin.** Version 1.75.0 of the actual extension, bundled in the APK and
  installed into Gecko at startup, alongside Gecko's own tracking protection. **Pause adblock** in
  the menu turns both off and reloads, for the occasional site that needs it.
- **Tabs that survive a restart.** Each tab keeps its address, title, desktop-site switch and
  Gecko's session state, so the back and forward history of every tab is still there after you
  close the app. The tab count sits left of the address bar and slides the list in from the left.
- **Media found as you browse.** The download icon counts the video, audio, HLS and DASH streams
  on the current page and lists them with name, format, size and site.
- **Extractors that update themselves.** yt-dlp and gallery-dl are not frozen into the APK. They
  are fetched at runtime and kept on the app's own Python path, so when a site changes its player
  you are not waiting for a new release of BD.
- **Video and audio joined into one file.** Most of the web's better qualities are served as
  separate streams. BD downloads both and muxes them. [How that works ↓](#how-downloads-work)
- **HLS and DASH.** Segment lists and manifests are read, fetched in parallel, and joined.
- **A real queue.** A limit on how many downloads run at once, an optional overall speed limit,
  pause and resume per download or across the queue, and a foreground service so a download
  survives you leaving the app.
- **Shared links download.** Send a link to BD from another app and it extracts and saves without
  you opening the browser. For sites that need an account, BD keeps its own sign-ins for sharing,
  separate from your browsing session.
- **Pictures, not just video.** gallery-dl covers the posts yt-dlp does not, and pulls the
  original file rather than the resized copy a page displays.
- **Dark mode on any site.** Dark Reader is bundled and installed the same way uBO is.
- **Page translation.** Translate the page you are reading, with language detection or a language
  you pick.
- **History and bookmarks.** History is kept in SQLite and grouped by day, with delete and clear
  all. **Pause history** stops new pages being recorded. Bookmarks toggle from the address bar.
- **Site icons that do not leak.** Each icon is fetched from that site's own `/favicon.ico`, never
  from a third-party icon service, so your browsing is not handed to one.
- **The same colours on every phone.** Material You dynamic colour is off by default, so BD looks
  the same on Android 8 as on Android 16 rather than taking on the wallpaper's palette.
- **It looks after its own disk.** BD watches what Gecko and its own caches are using and clears
  them before they grow large enough to stop pages loading.
- **Find in page, desktop site, and an error log** you can export or delete from Settings.

---

## Install

1. Download the APK for your phone from the
   **[latest release](https://github.com/superziper/bd-browser/releases/latest)**. Pick
   **`arm64-v8a`** unless you know otherwise: it is the right one for essentially every phone and
   tablet sold in the last several years. `armeabi-v7a` is for older 32-bit devices, and `x86_64`
   is for emulators.
2. Open the file. Android will say the app came from an unknown source and ask you to allow
   installs from whichever app you downloaded with. Allow it.
3. Install, then open BD.
4. Grant storage access when it asks, so downloads can be written.

> **Play Protect may warn you.** Android shows that warning for any app it has not seen on the
> Play Store, which includes this one. Choose to install anyway. If you would rather check the
> file first, every release ships a `SHA256SUMS.txt`; see
> [Why should I trust an APK from a stranger? ↓](#why-should-i-trust-an-apk-from-a-stranger)

### Uninstall

Uninstall it like any app. Files already saved to `Download/BD` stay where they are, since they
are ordinary files in your own Downloads folder.

---

## First run

Downloads are written to **`Internal storage/Download/BD`**. An SD card can be chosen instead in
Settings, on Android 10 and newer.

Two things in Settings are worth a look on a new install:

- **Background & battery.** Android stops background work for apps it has restricted, which ends
  downloads early. Settings offers to turn that restriction off.
- **Default browser** and **links from other apps.** BD can take over links from other apps, or
  leave them alone, or ask each time.

---

## How downloads work

Picking a download sounds like it should be one choice. It is two, and the second one is where
most of the work went.

**Most good video on the web has no sound in the file.**

Video and audio are served as separate streams, and the page muxes them as it plays. Measured on
one YouTube video, yt-dlp reported 53 formats, of which **zero** carried both video and audio: 22
were video-only, 10 were audio-only, and the rest were manifests and storyboards. A downloader
that saves a single stream from that page saves a soundtrack with no picture, or a picture with no
sound.

So BD downloads the video stream and the audio stream, then muxes them into one file. That is
separate from DASH, where a manifest ties the tracks together and the manifest is what gets read.
In the paired case there are simply two addresses, each a complete file, so the job is two
ordinary downloads and a join.

**The highest quality is not always the pair to take.**

Not every video codec can be placed in a container with every audio codec. Picking the best video
and the best audio independently can produce a file that plays with no sound, which looks exactly
like a successful download until you press play. BD prefers a pair that can actually be joined
over a pair that scores higher and cannot.

> **A download that converts at the end has not stalled.** Joining the two tracks happens after
> both have arrived, and it is the step labelled as converting.

---

## Requirements

| | |
|---|---|
| Android | 8.0 or newer (API 26) |
| Architecture | arm64-v8a, armeabi-v7a, or x86_64 |
| APK size | roughly 70 to 90 MB |

GeckoView carries a whole browser engine, which is where nearly all of that size goes. It is the
cost of running the real uBlock Origin rather than an approximation of it.

---

## Privacy

BD has no analytics and no crash reporting. Nothing about your browsing is collected, and nothing
is sent anywhere on its own.

Besides the sites you visit, BD contacts these and nothing else:

| Host | When | Why |
|---|---|---|
| each site's own `/favicon.ico` | per site in history and bookmarks | site icons |
| `pypi.org` | first download, then when updating | fetches yt-dlp and gallery-dl |
| `translate.googleapis.com` | only when you translate a page | the translation itself |
| `google.com` | only if you keep the default homepage and search | homepage and search |
| `1.1.1.1`, `gstatic.com/generate_204` | when a download stalls | checks whether your connection or the site is at fault |

Two of those deserve a plain word:

**Site icons come from each site.** Many browsers route favicons through a third-party icon
service, which hands that service a list of everywhere you go. BD asks the site itself, so no one
gets that list.

**Translation is Google's.** Translating a page sends that page's text to
`translate.googleapis.com`, because that is what performs the translation. Nothing is sent unless
you ask for a translation, so if a page should not go to Google, do not translate it.

### What stays on your device

| What | Where |
|---|---|
| Downloaded files | `Internal storage/Download/BD`, or the SD card if you pick one |
| Open tabs, bookmarks, history | app-private storage |
| Error log | app-private storage, until you export it |

Downloaded files are ordinary files in your own Downloads folder, so uninstalling BD leaves them
where they are.

The error log is the one thing that can leave the device, and only because you send it. Settings
shows how much space it is using, exports it as a text file, and deletes it. Nothing goes anywhere
automatically.

---

## FAQ

### Why isn't this on the Play Store?

Because it would not be allowed to stay there. Google Play's Device and Network Abuse policy
prohibits "apps that access or use a service or API in a manner that violates its terms of
service", and its Intellectual Property policy lists "streaming apps that allow users to download
a local copy of copyrighted content without authorization" as a common violation. An app whose
main feature is downloading media from sites that forbid it does not survive that review. Both
policies also apply to developer accounts, not only to apps.

So BD is distributed here instead.

### Why should I trust an APK from a stranger?

You have three things to go on, and you should use them.

- **Every release has a `SHA256SUMS.txt`.** Run `sha256sum -c SHA256SUMS.txt` against the file you
  downloaded. If it matches, you have the build published here and not a repackaged copy from a
  mirror. Downloader apps are among the most commonly repackaged apps on the internet, so this is
  worth doing.
- **The signing key never changes.** Android refuses an update signed by a different key, so once
  you have installed a real BD, a fake one cannot replace it.
- **Everything bundled in the APK is listed**, with its licence and a link to its source, in
  [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). [Privacy ↑](#privacy) lists every host BD
  contacts.

BD's own source is not published, so you cannot audit it yourself. That is a real limitation and
the three points above do not fully replace it.

### Why three APKs instead of one?

GeckoView ships native libraries for every CPU architecture, and a single APK containing all of
them is about 250 MB. One per architecture keeps the download to a third of that.

### Something broke. How do I report it?

Settings has an error log. Export it, then attach the text file to a
[new issue](https://github.com/superziper/bd-browser/issues/new). It records what BD was doing at
the time, which is usually the difference between a report I can act on and a guess.

Say which site it was and roughly when. BD sends nothing on its own, so a bug only reaches me if
you send it.

### Is there an ad-free or paid version?

No. There is one version, it has no ads, and nothing is held back. See [Support](#support).

---

## Support

BD is free and stays free. There is one version of it, it carries no ads or telemetry, and no
feature is held back for a paid tier.

If it is useful to you and you feel like it, you can buy me a coffee. It is entirely optional and
buys nothing: no features, no priority, no promises. Nothing in the app changes either way, and I
would rather you kept your money than felt obliged.

- **[Ko-fi](https://ko-fi.com/superziper)** for international cards
- **[Saweria](https://saweria.co/superziper)** for QRIS, GoPay and DANA

Bug reports are worth more than money. The thing most likely to break BD is a site changing its
player, and a report with the error log attached tells me which site, when, and what BD was doing.
[How to send one ↑](#something-broke-how-do-i-report-it)

---

## Credits

Built by **[superziper](https://github.com/superziper)**.

Standing on: [GeckoView](https://mozilla.github.io/geckoview/) by Mozilla,
[uBlock Origin](https://github.com/gorhill/uBlock) by Raymond Hill,
[yt-dlp](https://github.com/yt-dlp/yt-dlp), [gallery-dl](https://github.com/mikf/gallery-dl) by
Mike Fährmann, [Dark Reader](https://github.com/darkreader/darkreader), and
[Chaquopy](https://chaquo.com/chaquopy/) by Malcolm Smith.

## Licence

**BD's own code is not open source.** It is not published, and no licence is granted to it. The
APK is free to download and use.

The components bundled in the APK to make it work in one step are **not** BD's work and keep their
own licences and copyright. uBlock Origin is GPL-3.0, GeckoView is MPL-2.0, and the rest are MIT,
Apache-2.0 or PSF. Each one is listed with its source in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), and the same list is in the app under
**⋮ → Open source licences**.

Not affiliated with or endorsed by Mozilla, or by the uBlock Origin, yt-dlp or gallery-dl
projects.
