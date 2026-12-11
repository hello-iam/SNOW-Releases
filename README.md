# SNOW Releases

Official signed universal Android APK releases (`com.snow.app` · Android 8–16) and in-app update channel for **SNOW**.

---

## Step-by-Step First-Time Install Guide (Play Protect & Android 13–16)

Because SNOW is downloaded directly from GitHub (outside Google Play) and uses Accessibility to stop distraction feeds and protect Focus Mode, Android / Google Play Protect shows extra verification screens on first install. Follow these steps in order:

### 1. Download the APK
1. Open [**Latest Release**](https://github.com/hello-iam/SNOW-Releases/releases/latest).
2. Download **`SNOW-universal-release.apk`** (optional: verify integrity against the attached `.sha256` file).
3. Tap the downloaded APK in your browser or Files app. If prompted for **"Install unknown apps"**, toggle **Allow from this source** ON for your browser / Files app.

### 2. Clear Google Play Protect Warning
When Android displays **"Blocked by Play Protect"** / **"Unsafe app blocked"**:
- **Standard prompt:** Tap **More details** → **Install anyway**.
- **If "Install anyway" is hidden (Android 14–16 Enhanced Fraud Protection / Samsung / Pixel):**
  1. Open **Google Play Store** → tap your **Profile icon** (top-right) → **Play Protect**.
  2. Tap the **Settings (`⚙`)** icon in the top-right corner.
  3. Toggle **Scan apps with Play Protect** **OFF** (or disable **Enhanced Fraud Protection** in Android Settings → Security & Privacy if shown).
  4. Return to your Downloads / Files app and install **`SNOW-universal-release.apk`**.
  5. Go straight back into Google Play → **Play Protect → Settings (`⚙`)** and turn **Play Protect ON** again.

### 3. Enable Accessibility Service (Android 13–16 Restricted Settings)
1. Open **SNOW → Vault → Study & Access → Permissions** and tap **Accessibility** → tap **SNOW** once.
   - Android will show *"Restricted setting · For your security, this setting is currently unavailable."*
2. Now open **Android Settings → Apps → SNOW** (or tap **App Info** inside SNOW).
3. Tap the **three dots (`⋮`)** in the top-right corner → tap **Allow restricted settings** (confirm fingerprint/PIN).
4. Go back to **Accessibility → Installed apps → SNOW** and switch **Use SNOW** **ON**.

### 4. Grant Recommended Permissions (All Phones)
Inside **SNOW → Vault → Study & Access → Permissions**:
1. **Usage Access:** Required for accurate Digital Wellbeing-synced screen time & Focus comparisons.
2. **Display Over Other Apps:** Ensures instant block-screen protection over YouTube/Instagram/browsers.
3. **Unrestricted Battery / Autostart:**
   - **Samsung (One UI):** Battery → *Unrestricted*.
   - **Xiaomi / Redmi / POCO (HyperOS / MIUI):** App Info → enable *Autostart* + Battery saver → *No restrictions*.
   - **OnePlus / Oppo / Realme (ColorOS / OxygenOS):** App Info → Battery usage → enable *Allow foreground activity* + *Allow background activity*.
   - **Vivo / iQOO (FuntouchOS / OriginOS):** Settings → Battery → *High background power consumption* ON for SNOW.

### 5. Anti-Uninstall Commit Lock (Default ON)
- SNOW enables **Anti-Uninstall Lock by default on install** once Accessibility is granted, preventing impulsive uninstall, Clear Data, Force Stop, or disabling Accessibility.
- To unlock Uninstall: tap **Email Developer** on the lock screen (or **Vault → Study & Access → Anti-Uninstall Lock**) to send your unique **Device Lock ID (`SNW-XXXX-XXXX`)** to **`mukeshsahoo0e0e@gmail.com`** and enter your 8-character unlock code.

---

## Automatic Updates (In-App & Obtainium)

- **Built-in Updater:** SNOW checks `releases/latest` automatically every 24h (or anytime via **Settings → About → Check for Updates**), verifies both the **SHA-256 checksum** and **APK signing certificate**, and installs updates cleanly in-place.
- **Obtainium Support:**
  - Source URL: `https://github.com/hello-iam/SNOW-Releases`
  - Asset Regex: `SNOW-universal-release\.apk`
