# Welcome to the Sink Wiki

**Sink** is a private, lightweight, and serverless reading progress synchronization solution designed specifically for [KOReader](https://koreader.rocks/) on e-ink devices (Kindle, Kobo, Android e-readers, and desktops).

Sink combines a **serverless Cloudflare Worker backend** (Hono + Cloudflare D1 edge database) with a **non-intrusive KOReader Lua plugin** to provide effortless, password-free multi-device synchronization.

---

## Wiki Contents

The documentation is organized sequentially. Use the built-in sidebar or browse through the numbered guides below:

1. **[1. Project Overview](1-Project-Overview)**  
   System architecture, core design principles, comparison with default Kosync servers, and technical components.

2. **[2. Quick Start Guide](2-Quick-Start-Guide)**  
   Get up and running in under 5 minutes with 1-click Cloudflare deployment and plugin setup.

3. **[3. Backend Deployment](3-Backend-Deployment)**  
   Detailed backend setup options: 1-click deployment, local development with Wrangler, environment variables, and D1 database configuration.

4. **[4. KOReader Plugin Installation](4-KOReader-Plugin-Installation)**  
   Step-by-step instructions for installing `sink.koplugin` on Kindle, Kobo, Android, and other supported platforms.

5. **[5. Device Pairing](5-Device-Pairing)**  
   How the zero-password 6-character code pairing protocol works from both the user and backend perspectives.

6. **[6. Sync Features & Lifecycle](6-Sync-Features-and-Lifecycle)**  
   Deep dive into offline safety (`NetworkMgr:isOnline()`), silent background synchronization, conflict resolution, and device tracking.

7. **[7. REST API Reference](7-REST-API-Reference)**  
   Complete API specification for pairing sessions, authentication, progress endpoints, device management, and health checks.

8. **[8. Troubleshooting & FAQ](8-Troubleshooting-and-FAQ)**  
   Solutions to common issues, connectivity checks, database migration tips, and frequently asked questions.

---

## Key Highlights

- **Zero-Password Code Pairing**: Pair any e-reader in seconds by entering an ephemeral 6-character code on your phone or computer.
- **True Edge Serverless**: Powered by Cloudflare Workers and Cloudflare D1 (SQLite at the edge). Zero infrastructure to manage, fast cold starts, and free tier friendly.
- **Non-Intrusive Offline Safety**: The plugin checks network status and will never trigger unwanted Wi-Fi connection prompts, battery drain, or popups when you are offline.
- **Silent Background Sync**: Background sync happens quietly in the background without modal interruptions.
- **Drop-in Kosync Protocol Compatibility**: Implements standard KOReader sync endpoints while adding multi-device tracking and cloud library viewing.

---

Next: [1. Project Overview &rarr;](1-Project-Overview)
