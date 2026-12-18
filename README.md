# Fill Video

A small Android browser for watching web videos full screen with no black bars. It uses Android's built-in WebView, so the app stays small, and it has Material You colours on Android 12 and newer.

> **Status:** built with GitHub Actions and tested only lightly. It has not been audited. Use Chrome or Firefox for banking, shopping and other important logins.

## Features

**Video**
- Fullscreen video size: **Stretch**, **Crop** or **Fit**
- Playback speed setting
- The site's own player controls stay usable (speed, quality and so on)
- Background play with a notification (Play and Pause)
- Pop-up window (picture-in-picture) when you leave a fullscreen video, on Android 8 or newer

**Browsing**
- Address bar with search (DuckDuckGo, Google or Bing)
- Bookmarks on the home screen: tap ☆ to save, press and hold to rename or delete
- Home screen shortcuts for a site (⋮ → Add to home screen)
- Desktop site and text size options

**Privacy and security**
- HTTPS only, and bad certificates are blocked
- Pop-ups are blocked. Links that open in a new tab open in the same window
- On pages with video, the app asks before sending you to a different site (Ask, Block or Allow)
- Third-party cookies are off by default
- 🛡 in the address bar lists third-party requests on the current page. Tap a domain to allow or block it
- Optional blocking of all third-party requests, and per-site settings (Settings → Sites), including clearing one site's data
- Websites get no camera, microphone, location or file access
- No analytics, ads or accounts in the app. Cloud backup is off

## What it is not

- Not a full ad blocker
- Not a privacy browser: it does not hide your IP address or stop fingerprinting
- No private mode or tracker block lists
- Some DRM-protected sites may not play
- Security fixes for the web engine come from **Android System WebView**, so keep it updated in the Play Store

## Build it (phone only)

1. Create a GitHub repository.
2. Upload `project.zip` to the repository root. Do not extract it.
3. Create the file `.github/workflows/build.yml` and paste in the contents of the provided `build.yml`.
4. Open **Actions → Build APK**. When it finishes, download **FillVideo** from Artifacts, extract it and install the APK.
5. To update, upload the new `project.zip` over the old one with the same name.

### Signing key (recommended)

Without a key, builds are signed with a debug key, and Android may refuse to update an app signed differently. In Termux:

```
pkg install openjdk-17
keytool -genkeypair -keystore key.p12 -storetype PKCS12 -alias app -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 key.p12
```

Then in your repository go to **Settings → Secrets and variables → Actions** and add:

- `KEYSTORE_B64`: the long text printed by the last command
- `KEYSTORE_PASSWORD`: the password you chose

Keep a private backup of `key.p12`. Never put it in the repository.

## Using it

- **⋮** has Settings, Reload, Add to home screen and the third-party cookie switch for the current site.
- **Settings** has video, privacy, search and per-site options.
- Changes to cookie and request settings apply after the page reloads.

## Project layout

```
app/src/main/
  java/app/fillvideo/
    MainActivity.java      browser, bookmarks, redirect guard, request list
    SettingsActivity.java  settings page and per-site options
    PlayService.java       background play notification
  assets/video.js          script that resizes fullscreen video
  AndroidManifest.xml
```

Requires Android 8.0 (API 26) or newer.

## Known limits

- Blocking third-party requests can break players, logins and images
- Fill modes depend on the site's player and may not work everywhere
- Background play depends on the site, and some sites restrict it. Check each site's terms
- Per-site data clearing needs a recent Android System WebView
