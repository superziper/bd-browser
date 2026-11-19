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

[![Ko-fi](https://img.shields.io/badge/Ko--fi-buy%20me%20a%20coffee-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/superziper)
[![Saweria](https://img.shields.io/badge/Saweria-QRIS%20·%20GoPay%20·%20DANA-FFB300?logoColor=white)](https://saweria.co/superziper)

**One APK. No store, no account, and nothing to fetch before it works.**

<!-- HERO SCREENSHOT: capture at ~900px wide, then uncomment.
<img src="docs/images/browse.png" alt="BD browsing with uBlock Origin active" width="900">
-->

**[SCREENSHOT PLACEHOLDER: hero image, not captured yet]**

</div>

---

**BD** is an Android browser built on **GeckoView**, the same engine Firefox runs on. The ad
blocking is done by the genuine [uBlock Origin](https://github.com/gorhill/uBlock) extension
loaded into Gecko, not a filter list reimplemented in app code, so it behaves the way uBO behaves
on the desktop.

The other half is a download manager. BD watches the page you are on for video, audio, HLS and
DASH, counts what it finds on the toolbar, and saves any of it. The extraction is handled by
[yt-dlp](https://github.com/yt-dlp/yt-dlp) and [gallery-dl](https://github.com/mikf/gallery-dl)
running inside the app.

It does **not** break paywalls or DRM, and it reaches nothing your own signed-in session cannot
already reach. What you download, and whether you have the right to, is yours to answer.

---

## Screenshots

> **Not captured yet.** Planned at three across, roughly 260px each: browsing, tabs, media found,
> downloads, settings, a shared link.

---

## Features

- **It finds the video a page is playing.** The page having no download button does not matter.
  BD watches what the page loads and counts it on the toolbar, including the streamed kind that
  has no single file sitting behind it. Tap the icon to see what it found and save any of it.
- **Ad blocking of the desktop kind.** Most Android browsers cannot run extensions at all. BD runs
  the genuine uBlock Origin inside the browser engine, so pages come out as clean as they do on a
  computer. **Pause adblock** turns it off for the occasional site that needs it.
- **Downloads arrive complete, with sound.** Sites hand out video and audio as two separate
  streams, so saving one of them gets you a silent picture or a soundtrack. BD takes both and
  joins them into a single file.
- **It keeps working when a site changes.** Sites rework their players constantly, and that is
  what breaks downloading. BD updates the part that does the extracting by itself, so a site
  fixed this week is fixed for you without a new version of the app.
- **Send it a link from anywhere.** Share a post to BD from whichever app you found it in and it
  downloads without you opening the browser. For sites that want an account, BD holds its own
  sign-in for sharing, kept apart from your ordinary browsing.
- **Photos and whole galleries, at full size,** rather than the shrunk copy a page puts on screen.
- **A download manager, not just a save button.** Queue as many as you like, cap how many run at
  once, limit the speed, pause and resume, and keep downloading after you leave the app.
- **And it is an ordinary browser.** Tabs that survive a restart with their history intact,
  bookmarks, history grouped by day, dark mode on any site, page translation, find in page and
  desktop site.

> **A download that converts at the end has not stalled.** Joining the video and audio happens
> once both have arrived.

---

## Install

1. Download the APK from the
   **[latest release](https://github.com/superziper/bd-browser/releases/latest)**. Pick
   **`arm64-v8a`** unless you know otherwise: it is right for essentially every phone sold in the
   last several years. `armeabi-v7a` is for older 32-bit devices, `x86_64` for emulators.
2. Open the file. Android will ask you to allow installs from whichever app you downloaded with.
3. Install, open BD, and grant storage access when it asks.

Needs **Android 8.0 or newer**. The APK is roughly 70 to 90 MB, nearly all of it GeckoView, which
is the cost of running the real uBlock Origin instead of an approximation.

Downloads are written to **`Internal storage/Download/BD`**, or an SD card if you choose one in
Settings. Two settings are worth a look on a new install: **Background & battery**, because
Android ends downloads early for apps it has restricted, and **Default browser**, if you want BD
to take links from other apps.

> **Play Protect may warn you.** Android shows that for any app it has not seen on the Play Store,
> which includes this one. Install anyway, or check the file first against the `SHA256SUMS.txt` in
> the release.

---

## Privacy

BD has no analytics and no crash reporting. Nothing about your browsing is collected, and nothing
leaves the device on its own.

Besides the sites you visit, BD contacts these and nothing else:

| Host | When | Why |
|---|---|---|
| each site's own `/favicon.ico` | per site in history and bookmarks | site icons |
| `pypi.org` | first download, then when updating | fetches yt-dlp and gallery-dl |
| `translate.googleapis.com` | only when you translate a page | the translation itself |
| `google.com` | only if you keep the default homepage and search | homepage and search |
| `1.1.1.1`, `gstatic.com/generate_204` | when a download stalls | whether your connection or the site is at fault |

**Translating a page sends that page's text to Google,** because that is what performs the
translation. Nothing is sent unless you ask for a translation.

Tabs, bookmarks and history stay in app-private storage. Downloaded files are ordinary files in
your own Downloads folder, so uninstalling BD leaves them where they are. The error log is the one
thing that can leave the device, and only because you send it.

---

## FAQ

### Why should I trust an APK from a stranger?

- **Every release has a `SHA256SUMS.txt`.** Run `sha256sum -c SHA256SUMS.txt` against your
  download. If it matches, you have the build published here and not a repackaged copy from a
  mirror. Downloader apps are among the most repackaged apps on the internet, so this is worth
  doing.
- **The signing key never changes.** Android refuses an update signed by a different key, so a
  fake BD cannot replace a real one.
- **Everything bundled in the APK is listed** with its licence and source in
  [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), and [Privacy ↑](#privacy) lists every host BD
  contacts.

BD's own source is not published, so you cannot audit it yourself. That is a real limitation and
the three points above do not fully replace it.

### Why three APKs instead of one?

GeckoView ships native libraries for every CPU architecture, and one APK with all of them is about
250 MB. One per architecture keeps the download to a third of that.

### Something broke. How do I report it?

Settings has an error log. Export it and attach the text file to a
[new issue](https://github.com/superziper/bd-browser/issues/new), with the site and roughly when.
It records what BD was doing at the time, which is usually the difference between a report I can
act on and a guess.

### Is there a paid version?

No. One version, no ads, nothing held back. See [Support](#support).

---

<div align="center">

## Support

**BD is free and stays free.** No ads, no telemetry, no paid tier, and nothing held back.

[![Buy me a coffee on Ko-fi](https://img.shields.io/badge/Ko--fi-buy%20me%20a%20coffee-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/superziper)
&nbsp;
[![Support via Saweria](https://img.shields.io/badge/Saweria-QRIS%20·%20GoPay%20·%20DANA-FFB300?style=for-the-badge)](https://saweria.co/superziper)

</div>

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

The components bundled in the APK are **not** BD's work and keep their own licences and copyright.
uBlock Origin is GPL-3.0, GeckoView is MPL-2.0, and the rest are MIT, Apache-2.0 or PSF. Each is
listed with its source in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), and the same list is
in the app under **⋮ → Open source licences**.

Not affiliated with or endorsed by Mozilla, or by the uBlock Origin, yt-dlp or gallery-dl
projects.
