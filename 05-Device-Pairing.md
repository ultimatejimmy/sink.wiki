# 05. Device Pairing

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
- When the user visits the Worker's root URL (`/`), the server serves a responsive mobile-friendly web dashboard.
- The user inputs the 6-character code and optional username (defaults to `primary_reader`).
- The backend verifies the session, creates or retrieves the user in Cloudflare D1, and stores the session state as `ready`.

### 4. Credential Delivery & Handshake Completion
- On the next poll tick, the backend delivers:
  ```json
  {
    "success": true,
    "status": "ready",
    "username": "primary_reader",
    "userkey": "sink_key_xxxxxxxx",
    "server_url": "https://sink.<your-subdomain>.workers.dev"
  }
  ```
- `sink.koplugin` receives the payload, writes the credentials to `sink_settings.lua`, updates its memory state, displays a confirmation dialog, and triggers an initial test sync.

---

## Multi-Device Synchronization

Sink is designed to synchronize any number of e-readers and mobile devices under the same reading library:

- When pairing your second, third, or subsequent device, use the **same username** in the browser pairing portal.
- Sink will automatically assign the persistent account `sync_key` to each new device.
- All devices associated with that username share the same reading progress records, book library, and X-Ray annotations.

---

## Manual Pairing (Optional)

If your e-reader is on an isolated network or you prefer manual configuration:
1. Navigate to your Worker URL in a browser.
2. Under the pairing card, use the **Account Management** tab to register or view your credentials.
3. On the e-reader, go to **Tools &rarr; Sink &rarr; Account Settings**.
4. Manually fill in:
   - **Server URL**: `https://sink.<your-subdomain>.workers.dev`
   - **Username**: Your chosen username
   - **Userkey**: Your account key/password

---

[&larr; 04. KOReader Plugin Installation](04-KOReader-Plugin-Installation) | [Next: 06. Sync Features & Lifecycle &rarr;](06-Sync-Features-and-Lifecycle)
