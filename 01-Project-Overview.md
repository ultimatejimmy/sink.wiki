# 01. Project Overview

## Introduction

**Sink** is an end-to-end, private reading progress synchronization system tailored for [KOReader](https://koreader.rocks/). KOReader is a versatile e-reader application supporting formats such as EPUB, PDF, MOBI, and CBZ across a wide range of platforms (Kindle, Kobo, Android, Tolino, PocketBook, and Linux/macOS/Windows).

While KOReader includes built-in support for the Kosync protocol, setting up and maintaining a traditional self-hosted sync server often involves running Docker containers, maintaining VPS instances, configuring SSL certificates, and typing complex passwords on laggy e-ink virtual keyboards.

Sink eliminates these friction points by providing:
1. **A Cloudflare Worker backend** powered by TypeScript, Hono, and Cloudflare D1 with instant 1-click edge deployment.
2. **A specialized KOReader plugin (`sink.koplugin`)** offering zero-password pairing, offline-aware silent background syncing, and enhanced library features.

---

## System Architecture

Sink is composed of two primary modules working in tandem:

```
+-------------------------------------------------------------+
|                     E-Reader Devices                        |
|  Kindle / Kobo / Android / E-Ink running KOReader          |
|                                                             |
|       +---------------------------------------------+       |
|       |         sink.koplugin (Lua Plugin)          |       |
|       | - NetworkMgr Offline Safety                 |       |
|       | - 6-Character Pairing Screen                |       |
|       | - Silent Event-Driven Sync                  |       |
|       | - Conflict & Timestamp Resolution           |       |
|       +---------------------------------------------+       |
+------------------------------+------------------------------+
                               | HTTPS (Kosync REST + JSON API)
                               v
+-------------------------------------------------------------+
|                 Cloudflare Edge Network                     |
|                                                             |
|       +---------------------------------------------+       |
|       |            Sink Cloudflare Worker           |       |
|       |               (Hono / TypeScript)           |       |
|       | - Kosync REST Protocol (/syncs, /users)     |       |
|       | - Pairing Session Broker (/api/session)     |       |
|       | - Interactive Web Dashboard (HTML)          |       |
|       +---------------------------------------------+       |
|                              |                              |
|       +---------------------------------------------+       |
|       |            Cloudflare D1 (SQLite)           |       |
|       | - Users & Password Hashes                   |       |
|       | - Reading Progress & Metadata               |       |
|       | - Ephemeral Pairing Sessions                |       |
|       | - Device Registry & X-Ray Cache             |       |
|       +---------------------------------------------+       |
+-------------------------------------------------------------+
                               ^
                               | HTTPS (Browser Pairing & Dashboard)
+------------------------------+------------------------------+
|                    Phone or PC Browser                      |
|       Enter 6-character code -> Confirm Device Link         |
+-------------------------------------------------------------+
```

---

## Comparison: Standard Kosync vs. Sink

| Feature | Standard Kosync (Docker/Python) | Sink Solution |
|---|---|---|
| **Hosting Model** | Requires 24/7 VPS, VM, or Home Server | 100% Serverless Edge (Cloudflare Workers) |
| **Cost** | VPS hosting fees ($4–$10/month) | Free tier on Cloudflare ($0/month) |
| **Maintenance** | OS updates, Docker updates, SSL renewal | Zero maintenance; auto-updated by Cloudflare |
| **Device Pairing** | Type username & password on e-ink screen | 6-character code confirmed via phone/PC |
| **Offline Handling** | Can hang or trigger KOReader network popups | Safe `NetworkMgr:isOnline()` checks |
| **Background Sync** | May disrupt reading flow with toasts | Completely silent background operations |
| **Multi-Device Tracking** | Minimal progress table | Explicit device tracking & library view |
| **X-Ray / Metadata Sync** | Unsupported | Supported via `/syncs/xray` and book keys |

---

## Core Design Principles

### 1. Zero Typing on E-Ink
E-ink keyboards are slow and error-prone. Sink generates a temporary 6-character uppercase alphanumeric code (omitting confusing characters like `0`, `1`, `I`, and `O`). The user completes account setup and device authorization from their mobile phone or desktop browser.

### 2. Never Interfere with Offline Reading
E-readers are frequently used on planes, subways, or without active Wi-Fi. Many sync plugins cause KOReader to freeze or prompt for Wi-Fi connection. Sink queries KOReader's network manager before every network call and skips synchronization cleanly if disconnected.

### 3. Serverless and Self-Contained
There are no Redis caches, external message queues, or standalone SQL servers to configure. Cloudflare D1 provides edge-replicated SQLite storage directly connected to the worker.

---

[Home](Home) | [Next: 02. Quick Start Guide &rarr;](02-Quick-Start-Guide)
