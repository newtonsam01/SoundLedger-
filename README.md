# SoundLedger — Android Install Guide

This folder contains everything needed to install **SoundLedger** on your Android phone as a standalone app (with app icon, fullscreen launch, and offline shell caching).

## Option 1: Install via Chrome (Fastest — 2 minutes, no Android Studio needed)
1. Unzip this folder.
2. Upload the folder to a free HTTPS host such as **Netlify Drop** (https://app.netlify.com/drop) or **GitHub Pages**.
3. Open your live `https://...` link in **Chrome on Android**.
4. Tap the **⋮ menu** → **Install app** (or **Add to Home screen**).
5. SoundLedger appears in your app drawer and opens fullscreen like a native app. All data stays saved locally on your phone (use the **Database icon → Export Backup (JSON)** anytime).

## Option 2: Build an APK in Android Studio (WebView)
1. Create a new **Empty Views Activity** project in Android Studio.
2. Copy `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, and `icon-512.png` into `app/src/main/assets/`.
3. Add a `WebView` to your `activity_main.xml` and enable JavaScript + DOM storage in `MainActivity`:
   ```kotlin
   webView.settings.javaScriptEnabled = true
   webView.settings.domStorageEnabled = true
   webView.loadUrl("file:///android_asset/index.html")
   ```
4. Add `<uses-permission android:name="android.permission.INTERNET" />` in `AndroidManifest.xml` (so Tailwind/Chart.js/Lucide CDN scripts load cleanly).
5. Go to **Build → Build Bundle(s) / APK(s) → Build APK(s)** and install the APK on your phone.

## Option 3: Convert Hosted URL to APK (PWABuilder)
After hosting via Option 1, paste your HTTPS URL into **https://www.pwabuilder.com/** to generate a signed Android `.apk` / `.aab` package automatically.
