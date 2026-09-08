# 2. Quick Start Guide

Get Sink running and syncing your reading progress across all your devices in 5 minutes.

---

## Prerequisites

- A free [Cloudflare Account](https://dash.cloudflare.com/sign-up)
- An e-reader or device running [KOReader](https://koreader.rocks/) (Kindle, Kobo, Android, Tolino, etc.) connected to Wi-Fi
- A smartphone, tablet, or PC to authorize pairing

---

## Step 1: Deploy the Backend (1 Click)

1. Click the **Deploy to Cloudflare Workers** button below (or on the main repository page):

   [<img src="https://deploy.workers.cloudflare.com/button" alt="Deploy to Cloudflare Workers" height="36" />](https://deploy.workers.cloudflare.com/?url=https://github.com/ultimatejimmy/sink)

2. Sign in to your Cloudflare account and follow the on-screen prompts to authorize the deployment.
3. Cloudflare will provision the Worker and bind a serverless **Cloudflare D1** SQLite database automatically.
4. Once deployment finishes, copy your live Worker URL (e.g., `https://sink.<your-subdomain>.workers.dev`).

---

## Step 2: Install the KOReader Plugin

- **Via Storefront (Easiest)**: If you have [Storefront](https://github.com/ultimatejimmy/storefront.koplugin) installed, open **Tools &rarr; Storefront**, search for **Sink**, and tap **Install**.
- **Manual Installation**: Copy the `sink.koplugin` folder from the repository to your device:
  - **Kindle**: `/mnt/us/koreader/plugins/sink.koplugin/`
  - **Kobo**: `.kobo/koreader/plugins/sink.koplugin/`
  - **Android**: `/sdcard/koreader/plugins/sink.koplugin/`
  - **Desktop (Linux/macOS/Windows)**: `<koreader-dir>/plugins/sink.koplugin/`

Restart KOReader once the plugin is in place.

---

## Step 3: Pair Your E-Reader

1. On your e-reader, open the top menu.
2. Tap **Tools** (wrench icon) &rarr; **Sink** &rarr; **Pair Device (Phone/PC)**.
3. If this is your first time, enter your Cloudflare Worker URL (e.g., `https://sink.example.workers.dev`).
4. An e-ink friendly screen will show a **6-character pairing code** (e.g., `K9X 2P4`) with an expiration timer.

---

## Step 4: Confirm from Your Phone or Computer

1. Open your Worker URL in a web browser on your phone or PC.
2. Enter the **6-character code** shown on your e-reader.
3. *(Optional)* Enter an account username (defaults to `primary_reader`).
4. Tap **Connect E-Reader**.
5. Your e-reader screen will automatically update, confirm pairing, save authentication credentials, and activate synchronization!

---

## Step 5: Pair Additional Devices

To sync multiple devices (e.g., Kindle Paperwhite and Android phone):
1. Install `sink.koplugin` on the second device.
2. Open **Tools** &rarr; **Sink** &rarr; **Pair Device (Phone/PC)**.
3. On your phone/PC browser, enter the code from the second device using the **same username**.
4. Both devices are now linked to the same cloud library!

---

## Verification

To verify that sync is working:
1. Open a book on Device A and advance a few pages.
2. Close the book or tap **Tools** &rarr; **Sink** &rarr; **Sync Now**.
3. Open the same book on Device B. KOReader will automatically detect the newer position and offer to jump to it.

---

[&larr; 1. Project Overview](1-Project-Overview) | [Next: 3. Backend Deployment &rarr;](3-Backend-Deployment)
