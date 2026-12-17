# Third-party notices

BD's own code is not open source and is not published. No licence is granted to it.

To make BD install and run in one step, the APK also **redistributes the components below,
unmodified**. They are not BD's work. They keep their own licences and copyright, and nothing here
alters them.

Where a licence requires the corresponding source, this file is where it is pointed to, and the
same list is in the app under **⋮ → Open source licences**.

---

## uBlock Origin 1.75.0

- **Copyright** © Raymond Hill (gorhill)
- **Licence:** GNU General Public License v3.0
- **Source:** https://github.com/gorhill/uBlock/tree/1.75.0
- **Licence text:** `LICENSE.txt`, shipped inside the extension in the APK

Redistributed as an unmodified extension, loaded into GeckoView at startup. The complete
corresponding source for this exact version is available at the URL above.

BD does not patch uBlock Origin, change its defaults, or alter its filter lists. It is the signed
release from [addons.mozilla.org](https://addons.mozilla.org/firefox/addon/ublock-origin/),
unpacked only because GeckoView installs extensions from a directory rather than an archive.

## GeckoView 155.0.20260903215306

- **Copyright** © Mozilla and contributors
- **Licence:** Mozilla Public License 2.0
- **Licence text:** https://www.mozilla.org/MPL/2.0/
- **Source:** https://hg.mozilla.org/mozilla-central/ (the `mobile/android/geckoview` tree), and
  the published artifact at https://maven.mozilla.org/maven2/org/mozilla/geckoview/geckoview/

Redistributed as an unmodified binary artifact from Mozilla's Maven repository.

## Dark Reader 4.9.131

- **Copyright** © Alexander Shutau and contributors
- **Licence:** MIT
- **Source:** https://github.com/darkreader/darkreader

Redistributed as an unmodified extension, installed the same way uBlock Origin is.

## Chaquopy 17.1.0

- **Copyright** © Malcolm Smith / Chaquo Ltd
- **Licence:** MIT
- **Source:** https://github.com/chaquo/chaquopy

The Python runtime that BD's extractors run on. Free for use in closed-source applications since
version 12.0.1, which removed the earlier licence restrictions.

## CPython 3.11

- **Copyright** © Python Software Foundation
- **Licence:** Python Software Foundation License
- **Licence text:** https://docs.python.org/3/license.html
- **Source:** https://github.com/python/cpython

Packaged by Chaquopy and redistributed unmodified.

## AndroidX, Jetpack Compose, Kotlin coroutines

- **Copyright** © The Android Open Source Project, and © JetBrains for the Kotlin libraries
- **Licence:** Apache License 2.0
- **Licence text:** https://www.apache.org/licenses/LICENSE-2.0

Includes AndroidX Core, Lifecycle, Activity Compose, Compose UI, Material 3 and
`kotlinx-coroutines-android` 1.10.2.

## OkHttp 5.5.0

- **Copyright** © Square, Inc.
- **Licence:** Apache License 2.0
- **Source:** https://github.com/square/okhttp

---

## Fetched at runtime, not bundled

The two extractors are **not** in the APK. BD downloads them onto its own Python path the first
time it needs them, and updates them from the same place afterwards. That is deliberate, because both
break when a site changes its player, often within weeks, so a copy frozen into an APK would be
out of date before the APK was.

BD does not redistribute either one, so neither is covered by the notices above. They are listed
here because they do the extraction and you should know what is doing it.

- **yt-dlp** is released into the public domain under the [Unlicense](https://unlicense.org/).
  Source: https://github.com/yt-dlp/yt-dlp
- **gallery-dl** © Mike Fährmann, GNU General Public License v2.0.
  Source: https://github.com/mikf/gallery-dl

---

## Fonts

None are bundled. BD uses the system font through the Material 3 defaults, which is Roboto on most
phones and the manufacturer's own face on phones that ship one. Nothing is added to the APK and
nothing is loaded at runtime, so BD follows your own font-size setting.

## Trademarks

Not affiliated with or endorsed by Mozilla, or by the uBlock Origin, yt-dlp, gallery-dl, Dark
Reader or Chaquopy projects. Their names appear here to identify the software BD uses, and for no
other reason.

If you maintain one of these projects and would prefer it not be redistributed in BD's APK, open
an issue and it will be removed from the bundle and fetched at runtime instead.
