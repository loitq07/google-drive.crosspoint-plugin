# Google Drive Plugin for CrossNext

Official repository for the Google Drive plugin for e-readers running **CrossNext** firmware (such as the Seeed reTerminal Sticky).

> [!IMPORTANT]
> **Stock CrossPoint and CrossFade are not supported yet.** This plugin needs folder navigation, cursor paging and OAuth token refresh, which those firmwares do not provide. On them (for example on an Xteink X3 or X4) it stops with **"Failed to fetch feed"**, even when your app keys and tokens are correct.

## Overview
Browse folders and download ebooks and documents directly from your Google Drive account to your e-reader using OAuth 2.0 Device Authorization Flow (QR code login).

- **Author:** [loitq07](https://github.com/loitq07)
- **Compatibility:** CrossNext firmware only (not stock CrossPoint or CrossFade)
- **Supported Formats:** `.epub`, `.pdf`, `.txt`, `.mobi`, `.cbz`
- **Download Folder:** `/books/GoogleDrive/` (customizable via `dest_dir` in `config.json`)
- **Silent Session Refresh:** Automatically refreshes tokens after the initial QR code sign-in.

---

## Installation

### Option 1: Via Plugin Hub (Recommended)
1. On your CrossNext device, go to **Settings → Plugins** (to enable plugins if not already enabled).
2. From Home, open **Plugins → Plugin Hub**.
3. Locate **Google Drive** and tap **Install**. If it is not listed on CrossNext, update the firmware or use Option 2.

### Option 2: Manual Installation
Copy the `google-drive.crosspoint-plugin` folder (renamed to `google-drive`) into one of these locations on your SD card:
- `/plugins/google-drive/` *(recommended for manual copy — not hidden on PC/Mac)*
- `/.crosspoint/plugins/google-drive/`

---

## Quick Setup Guide (English)

1. **Set up Google Cloud OAuth Credentials (one-time, free):**
   - Go to [Google Cloud Console](https://console.cloud.google.com/) and create a **New Project** (e.g., `CrossPoint Reader`).
   - Go to **APIs & Services → Library**, search for **Google Drive API**, and click **Enable**.
   - Configure **Google Auth Platform / OAuth consent screen**:
     - Choose **External** (keep it in **Testing** mode — no Google verification needed).
     - Under **Audience / Test users**, click **+ Add users** and add **your own Gmail address** *(required, otherwise login fails with `403: access_denied`)*.
     - Under **Data Access / Scopes**, add `https://www.googleapis.com/auth/drive.readonly`.
   - Go to **Clients / Credentials → Create Credentials → OAuth client ID**:
     - Application type: MUST choose **TVs and Limited Input devices**.
     - Copy your **Client ID** and **Client Secret**.
2. **Add credentials to `config.json`:**
   Save them in `/.crosspoint/plugins/google-drive/config.json` (or `/plugins/google-drive/config.json`):
   ```json
   {
     "client_id": "YOUR_CLIENT_ID.apps.googleusercontent.com",
     "client_secret": "YOUR_CLIENT_SECRET"
   }
   ```
   *(You do not need to create `token.json` manually — the device generates it automatically when you scan the QR code.)*
   - **Tip (Wi-Fi upload without removing SD card):** Start **File Transfer** on the reader and open `http://crosspoint.local/files?path=/.crosspoint/plugins/google-drive` (or your device's IP) in your browser to upload `config.json`.
3. **Sign in via QR Code on Device:**
   - Turn on Wi-Fi → open **Plugins → Google Drive** → tap **Sign in**.
   - Scan the QR code with your phone (or open `google.com/device`), enter the displayed code, sign in with your test-user Gmail, click **Continue** if warned the app is unverified, and click **Allow**.
   - Your Drive folders and books load automatically!

---

## Hướng dẫn cài đặt chi tiết (Tiếng Việt)
Xem hướng dẫn tiếng Việt đầy đủ (từng bước chi tiết trên giao diện Google Cloud mới, mẹo upload qua Wi-Fi và bảng xử lý lỗi thường gặp) tại [`google-drive.crosspoint-plugin/README.md`](google-drive.crosspoint-plugin/README.md).
