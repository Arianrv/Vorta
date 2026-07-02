<h1 align="center">Vorta</h1>

<p align="center">
  Private, invite-only voice &amp; video calling for Android.
</p>

<p align="center">
  <a href="https://github.com/Arianrv/vorta/releases/latest">
    <img alt="Latest release" src="https://img.shields.io/github/v/release/Arianrv/vorta?label=latest&sort=semver">
  </a>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-brightgreen">
</p>

---

## Download

**➡️ [Download the latest version](https://github.com/Arianrv/vorta/releases/latest)**

On the release page, under **Assets**, tap the file that ends in **`.apk`**
(for example `Vorta-v1.0.0.apk`) to download it to your phone.

> Vorta isn't on the Play Store — you install it directly from the APK here.
> It's an invite-only app: you'll need an **invite code** from an existing
> member to create your account.

---

## Install on Android

1. **Download the `.apk`** from the [latest release](https://github.com/Arianrv/vorta/releases/latest) (tap it in your phone's browser).
2. Open it from your **Downloads** / notification shade. Android will ask to
   **"Allow from this source"** — tap **Settings**, enable **Allow from this source**,
   then go back.
3. Tap **Install**, then **Open**.
4. Sign in with your **invite code**, username and password — or, if you already
   have an account, use **recovery words**.

That's it. No root, no extra permissions beyond the microphone/camera the app
asks for when you place a call.

---

## Updating

Vorta updates itself. Open **Settings → About → Check for updates** and it will
find the newest release here, download it, and install it for you — you don't
need to come back to this page.

You can always update manually too: just download the newest `.apk` above and
install it over your existing app (your account and settings are kept).

---

## Verify your download (optional)

Each release ships a `…​.apk.sha256` file next to the APK. To confirm your
download wasn't tampered with, compare its checksum:

```bash
# macOS / Linux
shasum -a 256 Vorta-v1.0.0.apk
```

```powershell
# Windows (PowerShell)
Get-FileHash Vorta-v1.0.0.apk -Algorithm SHA256
```

The value must match the contents of the `.sha256` file. The app also verifies
this automatically, and only installs APKs signed with Vorta's official key.

---

## Requirements

- Android **8.0 (Oreo)** or newer
- An **invite code** to create an account (Vorta is private &amp; invite-only)
- Microphone permission for voice calls, camera permission for video calls

---

## Trouble installing?

- **"App not installed"** — you may have a different build already installed;
  remove it first, then install again.
- **Can't enable "unknown sources"** — go to **Settings → Apps → (your browser) →
  Install unknown apps** and allow it, then reopen the APK.
- **Update won't install over the current app** — that means the two builds are
  signed with different keys; install the release build fresh.

---

<p align="center"><sub>© Vorta — private calling.</sub></p>
