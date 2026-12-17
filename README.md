<div align="center">

# BD Browser

### An Android browser that saves the video and photos it finds, with real uBlock Origin

[![Release](https://img.shields.io/github/v/release/superziper/bd-browser?color=4CC2FF&label=release&cacheSeconds=3600)](https://github.com/superziper/bd-browser/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/superziper/bd-browser/total?color=4CC2FF&cacheSeconds=3600)](https://github.com/superziper/bd-browser/releases)

<table>
<tr>
<td width="50%"><img src="docs/images/media-found.gif" alt="BD finding the video playing on a page and saving it"><br><sub><b>Finds what the page is playing</b></sub></td>
<td width="50%"><img src="docs/images/share-to-bd.gif" alt="A link shared to BD from another app, downloading without opening the browser"><br><sub><b>Share a link from any app</b></sub></td>
</tr>
</table>

</div>

---

## Features

- **It finds the video a page is playing.** The page having no download button does not matter.
  BD watches what the page loads and counts it on the toolbar, including the streamed kind that
  has no single file sitting behind it.
- **Ad blocking of the desktop kind.** BD runs the genuine uBlock Origin inside the browser
  engine, so pages come out as clean as they do on a computer.
- **Downloads arrive complete, with sound.** Sites hand out video and audio as two separate
  streams, so saving one of them gets you a silent picture or a soundtrack. BD takes both and
  joins them into a single file.
- **It keeps working when a site changes.** Sites rework their players constantly, and that is
  what breaks downloading. BD updates the part that does the extracting by itself, so a site
  fixed this week is fixed for you without a new version of the app.
- **Send it a link from anywhere.** Share a post to BD from whichever app you found it in and it
  downloads without you opening the browser. For sites that want an account, BD holds its own
  sign-in for sharing, kept apart from your ordinary browsing.
- **A download manager, and a fast one.** Every download is split into 8 to 16 parallel
  connections, picked from how much memory your phone has. Queue as many as you like, cap how
  many run at once, limit the speed, pause and resume, and keep downloading after you leave the
  app.
- **And it is an ordinary browser.** Tabs that survive a restart with their history intact,
  bookmarks, history grouped by day, dark mode on any site, page translation, find in page and
  desktop site.

---

## Privacy

BD has no analytics and no crash reporting. Nothing about your browsing is collected, and nothing
about you leaves the device.

Besides the sites you visit, BD contacts these and nothing else.

| Host                                  | When                                             | Why                                             |
| ------------------------------------- | ------------------------------------------------ | ----------------------------------------------- |
| each site's own `/favicon.ico`        | per site in history and bookmarks                | site icons                                      |
| `pypi.org`                            | first download, then when updating               | fetches yt-dlp and gallery-dl                   |
| `translate.googleapis.com`            | only when you translate a page                   | the translation itself                          |
| `google.com`                          | only if you keep the default homepage and search | homepage and search                             |
| `1.1.1.1`, `gstatic.com/generate_204` | when a download stalls                           | whether your connection or the site is at fault |

**Translating a page sends that page's text to Google,** because that is what performs the
translation. Nothing is sent unless you ask for a translation.

Tabs, bookmarks and history stay in app-private storage. Downloaded files are ordinary files in
your own Downloads folder, so uninstalling BD leaves them where they are. The error log is the one
thing that can leave the device, and only because you send it.

---

## Requirements

- **Android 8.0 or newer** (API 26)
- **arm64-v8a**, armeabi-v7a or x86_64
- **220 MB** in storage on most phones, nearly all of it the browser engine
  (176 MB for `armeabi-v7a`, 240 MB for `x86_64`)

Developed and tested on an **Asus Zenfone 10** (Android 15) and a **Huawei MatePad**
(Android 10 / HarmonyOS 2.0).

Tested against Instagram, TikTok, YouTube, X (Twitter), Telegram Web (the K version) and ordinary
sites that serve video directly.

---

## FAQ

**What can it save?** Pretty much anything playing or sitting on the page in front of you.
Instagram posts, reels, stories and every photo in a carousel. TikTok and X (Twitter) videos, the
GIFs, and photos at full size instead of the shrunk copy the page hands you. YouTube videos. Files out of a Telegram Web chat. Everywhere else it leans on yt-dlp and gallery-dl, which cover thousands of sites between them, so blogs and news articles and random galleries work fine too. If something needs you logged in, BD keeps its own sign-in for sharing, so it sees what your account sees.

**How is this different from other download managers?** Most of them are a separate app you paste
links into. BD is the browser, so there is nothing to paste in the first place. The other thing
is that it does not rot. The bit doing the actual extracting updates itself, so when a site
changes something you are not stuck waiting for me to push a new version. The ad blocking is a
real extension too, not a filter list bolted on, which a download-only app simply cannot do. And
there are no ads anywhere in it, no tiers and nothing locked behind one.

**Which APK do I download?** **`arm64-v8a`** unless you know otherwise. `armeabi-v7a` is for
older 32-bit devices, `x86_64` for emulators.

**Why three APKs instead of one?** GeckoView ships a complete browser engine compiled for every
CPU architecture, so an APK carrying all three would be several times the size of one. Each build
holds only the architecture your phone actually runs.

**Why is it so large?** Because it really does contain a whole browser engine. Gecko's own
`libxul` is 152 MB of compiled code on its own, and it ships already stripped of debug symbols,
so there is nothing sitting in there going unused.

**Android warns me about an unknown source, or Play Protect does.** Expected. Android shows that
for any app it has not seen on the Play Store, which includes this one. Install anyway, or check
the file first against the `SHA256SUMS.txt` in the release.

**Why isn't this app listed on the Play Store?** Because of what the app does, it probably runs
against the Play Store's rules, so I publish it here instead.

**Why should I trust this app?** You shouldn't, and that is the right instinct. There are plenty
of scam apps out there, adware or worse, that quietly pull personal information off your phone.
BD Browser does none of that. I built this for myself. I am a digital hoarder who wanted to save media from the internet, and I am publishing it because I want to help other people who want the same thing. Since the source is closed, do not take my word for any of it. Reverse engineer the APK, or watch its traffic. You will see it reach the handful of hosts listed above and nothing else.

**Where do downloads go?** `Internal storage/Download/BD`, or an SD card if you pick one in
Settings.

**Got a feature suggestion or bug report?** Send it to me as a
[new issue](https://github.com/superziper/bd-browser/issues/new). For a bug report it helps a lot
if you attach the browser log, though that is entirely optional.

---

## Credits

Built by **[superziper](https://github.com/superziper)**.

Standing on: [GeckoView](https://mozilla.github.io/geckoview/) by Mozilla,
[uBlock Origin](https://github.com/gorhill/uBlock) by Raymond Hill,
[yt-dlp](https://github.com/yt-dlp/yt-dlp), [gallery-dl](https://github.com/mikf/gallery-dl) by
Mike Fährmann, [Dark Reader](https://github.com/darkreader/darkreader), and
[Chaquopy](https://chaquo.com/chaquopy/) by Malcolm Smith.

---

## Support

<div align="center">

[![Buy me a coffee on Ko-fi](https://img.shields.io/badge/Ko--fi-buy%20me%20a%20coffee-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/superziper)
&nbsp;
[![Support via Saweria](https://img.shields.io/badge/Saweria-QRIS%20·%20GoPay%20·%20DANA-FFB300?style=for-the-badge)](https://saweria.co/superziper)

</div>

## Licence

**BD's own code is not open source.** It is not published, and no licence is granted to it. The
APK is free to download and use.

The components bundled in the APK are not BD's work and keep their own licences. uBlock Origin is
GPL-3.0, GeckoView is MPL-2.0, and the rest are MIT, Apache-2.0 or PSF. Each is listed with its
source in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Not affiliated with or endorsed by Mozilla, or by the uBlock Origin, yt-dlp or gallery-dl
projects.
