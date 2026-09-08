# 5. Device Pairing

Sink's **Zero-Password Device Pairing** mechanism allows you to connect an e-reader to your private sync server in seconds, completely avoiding the frustration of typing complex passwords or URLs on slow e-ink keyboards.

---

## How It Works: The 3-Step User Flow

```
[ E-Reader Screen ]                      [ Phone / PC Browser ]
      |                                           |
 1. Tap "Pair Device"                             |
    Displays: K9X 2P4                             |
      |                                           |
      |                              2. Open Worker URL
      |                                 Enter: K9X 2P4
      |                                 Tap "Connect E-Reader"
      |                                           |
 3. Auto-detected!                                |
    Credentials saved & activated <---------------+
```

1. **On your E-Reader**: Tap **Tools &rarr; Sink &rarr; Pair Device (Phone/PC)**. A clear, large-font screen displays a 6-character code (such as `K9X 2P4`).
2. **On your Phone or PC**: Open your Sink Worker URL in any browser. Type the 6-character code and tap **Connect E-Reader**.
3. **Done**: The e-reader receives confirmation over the air, saves credentials, and activates synchronization immediately.

---

## Technical Protocol Details

Sink implements a secure, ephemeral session broker between the e-reader and the mobile/PC browser:

### 1. Session Creation (`POST /api/session/create`)
- When the e-reader opens the pairing screen, it sends a request to the backend worker.
- The worker generates a cryptographically random 6-character uppercase code using a base-32 character set (`23456789ABCDEFGHJKLMNPQRSTUVWXYZ`).
  > **Note**: Ambiguous characters (`0`, `O`, `1`, `I`) are omitted to eliminate any potential reading ambiguity on e-ink displays.
- The session is saved in Cloudflare D1 with an ephemeral 10-minute Time-To-Live (TTL).

### 2. Long-Polling Loop (`GET /api/session/:id/poll`)
- The e-reader enters a lightweight background polling loop, pinging the backend periodically.
- While awaiting confirmation, the server responds with `HTTP 204 No Content`.
- If the session expires without being claimed, the server returns `HTTP 404 Not Found`.

### 3. Browser Confirmation (`POST /api/session/:id/submit`)
- When the user visits the Worker's root URL (`/`), the server serves a clean mobile-friendly web dashboard.
- The user only inputs the 6-character code. No username, password, or account configuration is required.
- The backend automatically assigns the device to the server's primary sync library and marks the session as `ready`.

### 4. Credential Delivery & Handshake Completion
- On the next poll tick, the backend delivers:
  ```json
  {
    "success": true,
    "status": "ready",
    "userkey": "sink_key_xxxxxxxx",
    "server_url": "https://sink.<your-subdomain>.workers.dev"
  }
  ```
- `sink.koplugin` receives the payload, writes the credentials to `sink_settings.lua`, updates its memory state, displays a confirmation dialog, and triggers an initial test sync.

---

## Multi-Device Synchronization

Sink is designed to synchronize any number of e-readers and mobile devices seamlessly under your private server:

- Simply repeat the 6-character pairing process for each device you want to connect.
- Every device paired through your Worker automatically joins the same shared reading library.
- There are no usernames to create, remember, or coordinate across devices.

---

## Manual Configuration (Optional)

If your e-reader is on an isolated network or you prefer manual setup:
1. On the e-reader, go to **Tools &rarr; Sink &rarr; Account Settings**.
2. Configure:
   - **Server URL**: `https://sink.<your-subdomain>.workers.dev`
   - **Userkey / Key**: Your private server sync key

---

[&larr; 4. KOReader Plugin Installation](4-KOReader-Plugin-Installation) | [Next: 6. Sync Features & Lifecycle &rarr;](6-Sync-Features-and-Lifecycle)
