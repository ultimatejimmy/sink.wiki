# 06. Sync Features & Lifecycle

`sink.koplugin` is architected to operate quietly in the background, minimizing e-ink battery consumption and eliminating interruptions while reading.

---

## Event-Driven Sync Lifecycle

Instead of running continuous timers that drain battery, Sink hooks directly into KOReader's event dispatcher:

| Event Hook | Trigger | Plugin Action |
|---|---|---|
| `onReaderReady` | When a book is opened | Checks network. If online, queries server for latest remote progress. If remote progress is ahead, prompts or navigates to the newer page. |
| `onCloseDocument` | When exiting back to file manager | Checks network. If online and document is dirty (progress changed), pushes updated progress to server. |
| `onSuspend` | When e-reader power button is pressed / cover closed | Pushes current progress to server before sleep state engages. |
| `onResume` | When device wakes up | Verifies state and checks Wi-Fi connectivity. |
| `onNetworkConnected` | When Wi-Fi reconnects | Automatically flushes any pending progress updates that occurred while offline. |
| `onPageUpdate` | During reading / page turns | Updates local progress tracking with debounce to avoid excessive network requests. |

---

## Non-Intrusive Offline Safety

A frequent issue with third-party sync plugins is that they trigger modal network alerts or prompt the OS to open Wi-Fi connection menus when an e-reader is offline.

Sink guarantees offline safety by wrapping all network operations in explicit online checks:
```lua
if not NetworkMgr:isOnline() then
    -- Silently bail out. Never trigger network prompts or block reader UI.
    return
end
```
If your device is in Airplane Mode, disconnected from Wi-Fi, or reading on public transit:
- Reading continues with zero lag.
- No network popups, toasts, or error banners appear.
- Progress updates are recorded locally and synchronized automatically the next time Wi-Fi connects.

---

## Conflict Resolution & Multi-Device Merging

When reading the same book across multiple devices (e.g., Kindle at home and Android on the commute):

1. **Timestamp-Based Verification**: Every sync payload includes a Unix epoch timestamp recorded when the reading position was saved.
2. **Furthest Position Protection**: If both devices have unsynchronized reads, Sink compares percentage and progress markers. Newer timestamps take precedence, with safeguards to prevent accidentally winding progress backwards.
3. **Prompt Confirmation Option**: When a significantly different remote progress is detected upon opening a book, KOReader prompts:
   > *"Remote progress found at page X (72%). Would you like to jump to this page?"*

---

## Smart Book Matching: Title, Authors & Alt-Hashes

Standard Kosync identifies books purely by a single MD5 checksum of the file. However, users often have slightly different versions of the same book across devices (e.g. an EPUB on Android and a converted MOBI on Kindle, or different metadata embedded in the file).

Sink overcomes this with **Smart Book Matching**:
- **Canonical Book Key**: The server normalizes book titles and authors into a canonical key (e.g. `title_normalized::authors_normalized`).
- **Alternative Hashes (`alt_hashes`)**: The plugin sends both the filename hash and content checksum.
- If an exact document hash does not match, the server falls back to matching by the canonical book key. Your reading percentage synchronizes accurately even if the file formats differ across devices!

---

## Cross-Device X-Ray Cache

Sink includes edge storage for book metadata and X-Ray annotations:
- When a book's terms, characters, or summaries are parsed on one device, the cache is uploaded via `/syncs/xray`.
- Secondary devices retrieve the cached X-Ray dataset upon opening the book, eliminating the need to re-parse large EPUBs or PDFs locally on slower e-ink processors.

---

[&larr; 05. Device Pairing](05-Device-Pairing) | [Next: 07. REST API Reference &rarr;](07-REST-API-Reference)
