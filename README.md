<p align="center">
  <a href="https://github.com/Plutonomic/VaultReleases/releases/latest">
    <img src="logo.png" width="110" alt="TGVault logo">
  </a>
</p>

<h1 align="center">TGVault</h1>

<p align="center">
  <b>Your private, end-to-end encrypted file vault, built on your own Telegram channel.</b><br>
  Serverless · Lightweight · You stay in control
</p>

<p align="center">
  <a href="https://github.com/Plutonomic/VaultReleases/releases/latest"><b>⬇️ Download the latest APK</b></a>
</p>

---

## What is TGVault?

TGVault is an Android app that stores your photos, videos and documents in **a private Telegram channel that you own**. Every file is **encrypted on your phone before it's uploaded**, so Telegram only ever sees unreadable data.

There's **no TGVault server** and **no account to create**. The app talks directly to Telegram using a bot that you create. Your files, your channel, your keys.

## Features

| | |
|---|---|
| 🔒 **End-to-end encrypted** | AES-256 encryption on your phone. Only you hold the key |
| ☁️ **Serverless** | No middleman. The app talks straight to Telegram |
| 📁 **Real file manager** | Folders, rename, move, copy, sort by name, date or size |
| ✋ **Multi-select** | Hold one item and slide over others to select them all |
| ⬆️ **Smart uploads** | Auto-sorted into Images, Videos, Music, Documents and Other, with live progress |
| 🔁 **Duplicate detection** | Uploading a file you already have takes no time and no extra space |
| 🖼️ **Previews** | Encrypted thumbnails, plus in-app viewing for photos, videos, audio, PDF and text |
| 📤 **Share, download, open with** | Send files to any app, or save them to your phone |
| 🗑️ **Recycle Bin** | Deleted items are kept for 30 days |
| 👆 **Fingerprint or face unlock** | Plus a recovery key in case you forget your password |
| 💾 **Smart storage** | Encrypted cache that uses about 5% of your phone's storage and cleans up after itself |
| 📊 **Usage insights** | Charts of what you store, by type, folder and month |
| 🔄 **Safe updates** | Every update is signature-verified before it installs |

## How it works

```
 Your phone                                     Telegram
┌──────────────────────────┐                 ┌───────────────────────┐
│  TGVault                 │                 │  Your private channel │
│  1. Pick a file          │   encrypted     │  ┌─────────────────┐  │
│  2. Encrypt (AES-256)  ──┼──── parts ─────►│  │ a3f9c1e7.bin    │  │
│  3. Upload via your bot  │                 │  │ 7b2d90f4.bin    │  │
│                          │◄── download ────┼──│ ...             │  │
│  4. Decrypt on the phone │                 │  └─────────────────┘  │
└──────────────────────────┘                 └───────────────────────┘
   Keys never leave your phone                 Only unreadable data
```

- Large files are split into 16 MB encrypted parts.
- File names, folders and keys stay in the app on your phone, never in Telegram.
- In the channel you'll only see random-named `.bin` files. That's expected.

## Requirements

- An Android phone (Android 8.0 or newer)
- A Telegram account
- About 5 minutes for the one-time setup

---

## Installation

1. Go to [**Releases**](https://github.com/Plutonomic/VaultReleases/releases/latest) and download **`tgvault-x.y.z.apk`**.
2. Open the downloaded file on your phone.
3. If Android asks, allow **"Install unknown apps"** for your browser or file manager. You only need to do this once.
4. Tap **Install**, then **Open**.

> **Updating?** Just install the new APK over the old one. Your vault stays as it is.

---

## Setup guide

The app shows these same steps if you tap **Help** during setup.

### Step 1: Create your Telegram bot

1. In Telegram, open **[@BotFather](https://t.me/BotFather)** (look for the blue verified tick).
2. Send **`/newbot`**.
3. Choose a display name, for example `My Vault`.
4. Choose a username that ends in **`bot`**, for example `myvault_storage_bot`.
5. BotFather replies with a **token** like `123456789:AAH...`. **Copy it.**

> 🔐 **Keep the token secret.** Anyone who has it controls your bot. If it ever leaks, send `/revoke` to BotFather to get a new one.

### Step 2: Create your private channel

1. In Telegram, tap the ✏️ pencil icon → **New Channel**.
2. Give it any name, for example `My Vault Storage`.
3. Choose **Private**, and skip adding members.

### Step 3: Make your bot an admin

1. Open your channel → tap its name → **Administrators** → **Add Admin**.
2. Search for your bot's username and select it.
3. Turn on **Post messages**, **Edit messages** and **Delete messages**.
4. Tap **Save**.

### Step 4: Connect TGVault

1. Open TGVault and paste your **bot token**. Hold the 👁️ eye button to check it.
2. Tap **Find** next to Channel ID. Your channel appears in a list; tap it.
   - *Nothing found?* Post any message in your channel, then tap **Find** again.
3. Tap **Connect**.

### Step 5: Create your vault password

Choose a strong password (at least 8 characters).

> ⚠️ **Nobody can reset this password, not even the developer.** It's what encrypts your files.

### Step 6: Set up your profile

Enter your name (required) and add a photo if you like. If your phone supports it, leave **"Unlock with fingerprint or face"** turned on.

### Step 7: Save your recovery key

You'll see a key like `A1B2-C3D4-…`. **Write it down and keep it somewhere safe.** If you ever forget your password, this key is the only way back into your vault.

🎉 **Done!** Go to the **Uploads** tab and add your first files.

---

## Using TGVault

| To… | Do this |
|---|---|
| **Upload files** | **Uploads** tab → **Upload**. Choose "Save to" first if you want a specific folder |
| **Browse folders** | **Files** tab → **Cloud Storage**, or tap the Cloud Storage card on Home |
| **Create a folder** | Open a folder → tap the 📁+ button |
| **Select several items** | Hold an item, then slide your finger over others |
| **Move, copy, rename, delete** | Select items and use the bar at the bottom, or open a file and use the buttons |
| **Save to your phone** | Select → **Download**. Files go to `Download/<your name>/` |
| **Send to another app** | Select → **Share**, or open a file → **Open with…** |
| **Restore something deleted** | **Settings → Recycle Bin** → tap the item → **Restore** |
| **See what's using space** | Tap the blue storage card on **Home** |
| **Free up phone storage** | **Settings → Storage on this phone → Clear cache** |
| **Lock the app** | **Settings → Security → Lock vault now** |

**Going back:** the Android back gesture always steps back one level and ends on Home. Pressing back on Home closes the app.

---

## Updates

TGVault checks for updates **once a week on Wi-Fi**, or whenever you tap **Settings → Updates → Check for updates**.

- **Most updates** install in seconds without reinstalling. You'll see what's new and choose **Update** or **Later**.
- **Some updates** need a quick reinstall. The app gives you a download button; tap **Install** when Android asks.
- Want updates without being asked? Turn on **"Install updates automatically on Wi-Fi."**
- Every update is **digitally signed** and verified before it's installed, so a tampered update is rejected.

---

## Security and privacy

- **Encryption:** AES-256-GCM. Your password is turned into a key with PBKDF2 (600,000 rounds). Every file gets its own random key.
- **What Telegram sees:** only random-named encrypted `.bin` files. No file names, no folders, no previews.
- **What stays on your phone:** your library (names, folders), your keys, and an encrypted cache.
- **Fingerprint unlock:** your vault key is kept in Android's secure hardware keystore and released only after a fingerprint or face check.
- **Temporary files:** when you use **Open with** or **Share**, a decrypted copy is made for the other app. TGVault deletes these copies when you lock the vault and after 5 minutes in the background.
- **No tracking, no analytics, no ads.** TGVault doesn't send data anywhere except your own Telegram channel and GitHub (to check for updates).

---

## ⚠️ Important limitations

- **Your library lives on this phone.** Backup and restore to a new phone is coming in a future update. Until then, **don't uninstall the app or clear its data** if you have files you need. Your files stay in Telegram, but without the library they can't be opened.
- **If you lose both your password and your recovery key, your files can't be recovered.** That's what makes the encryption real.
- **Upload speed:** Telegram limits how fast bots can post, so very large files (several GB) take a while.
- **Android only** for now.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| **"Chat not found"** | Make sure the bot is an **admin** of the channel. Use **Find** instead of typing the ID |
| **Find shows nothing** | Post any message in your channel, then tap **Find** again |
| **"Your bot token no longer works"** | You may have revoked it. Get the current token from @BotFather |
| **"The bot lost access to your channel"** | Make the bot an admin again, with Post, Edit and Delete messages turned on |
| **Uploads stop when I leave the app** | Keep TGVault open during big uploads. Android pauses apps in the background |
| **"App not installed" when updating** | You may have a build signed with a different key. Uninstall the old one first (this clears the vault on that phone) |
| **Fingerprint stopped working** | Unlock with your password, then turn fingerprint unlock off and on again in **Settings → Security** |
| **Forgot password** | On the unlock screen, tap **"Use recovery key"** |

---

## FAQ

**Is TGVault free?**
Yes. You only need a Telegram account.

**Can the developer see my files?**
No. Your files are encrypted on your phone, and the keys never leave it. There's no TGVault server.

**Can Telegram see my files?**
No. Telegram only stores encrypted data it can't read.

**What happens if I delete the app?**
Your encrypted files stay in your Telegram channel, but your library and keys are removed from the phone. Until backup and restore is released, you wouldn't be able to open them again.

**Can I use the same vault on two phones?**
Not yet. Multi-device support depends on the upcoming backup feature.

**Is there a file size limit?**
No fixed limit. Large files are split into 16 MB parts automatically.

---

## Roadmap

- [ ] Encrypted backup and restore (move your vault to a new phone)
- [ ] Background uploads that continue when the app is closed
- [ ] Video streaming without downloading the whole file
- [ ] Tags and smart folders
- [ ] Desktop companion app

---

## Disclaimer

TGVault is an independent project and is **not affiliated with or endorsed by Telegram**. Please use it in line with [Telegram's Terms of Service](https://telegram.org/tos). The software is provided as-is, without warranty. Always keep important files backed up elsewhere too.

## License

See [LICENSE](LICENSE).

---

<p align="center">Made with ❤️ by <a href="https://github.com/Plutonomic">Dann Berlin</a></p>
