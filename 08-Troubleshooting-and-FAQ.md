# 08. Troubleshooting & FAQ

Answers to common questions and troubleshooting steps for Sink.

---

## Pairing Issues

### Pairing code says "Expired or Not Found"
- **Cause**: Pairing sessions expire after 10 minutes for security.
- **Solution**: On your e-reader, dismiss the dialog and tap **Tools &rarr; Sink &rarr; Pair Device (Phone/PC)** again to generate a fresh 6-character code.
- Ensure the code entered in your phone/PC browser matches exactly. (Note: Ambiguous characters `0`, `O`, `1`, and `I` are never used).

### Pairing dialog hangs on "Connecting to server..."
- **Check Wi-Fi**: Confirm your e-reader is actively connected to Wi-Fi and can reach the internet.
- **Check Server URL**: Ensure the URL begins with `https://` (e.g. `https://sink.<your-subdomain>.workers.dev`). Cloudflare Workers require HTTPS.
- **Test in Browser**: Open the Worker URL on your smartphone. If the Sink web dashboard appears, the backend is running correctly.

---

## Synchronization Issues

### Progress is not syncing between two devices
1. **Verify Username**: On both devices, open **Tools &rarr; Sink &rarr; Account Settings**. Verify that the **Username** and **Server URL** are identical.
2. **Perform Manual Sync**: Tap **Tools &rarr; Sink &rarr; Sync Now** on Device A, wait 2 seconds, then tap **Sync Now** on Device B.
3. **File Format & Matching**:
   - If Device A is reading an `.epub` and Device B is reading a `.mobi` or `.kepub`, ensure the book's metadata (Title and Authors) matches.
   - Alternatively, open **Tools &rarr; Sink &rarr; Settings** and verify the checksum method.

### KOReader doesn't sync when reading offline
- This is intentional by design. Sink detects when the device is disconnected and avoids interrupting your reading with error prompts. As soon as you reconnect to Wi-Fi and open, close, or suspend a book, your progress will synchronize automatically.

---

## Backend & Database Questions

### How do I update my Cloudflare Worker backend?
- If you deployed via the 1-click button and GitHub, push updates to your repository fork, or re-deploy from Cloudflare Workers dashboard.
- If you configured `DEPLOY_HOOK_URL`, click the **Update Backend** button on your web dashboard.
- If deploying via CLI:
  ```bash
  cd sink/backend
  git pull origin main
  npm install
  npm run deploy
  ```

### What happens if Cloudflare D1 schema changes?
Sink includes automatic schema bootstrapping. Every request verifies that tables and required columns exist via `ensureDatabase()`, preventing database mismatch errors across updates.

### Is Sink free to run?
**Yes.** Sink easily stays within Cloudflare's generous free tier:
- **Cloudflare Workers**: 100,000 free requests per day (an active reader uses ~30–100 requests/day).
- **Cloudflare D1**: 5,000,000 read units and 100,000 write units per day.
- **Egress & Storage**: Free for standard usage.

---

## Privacy & Security

### Is my reading data private?
Yes. Your reading progress, book titles, device names, and account credentials reside exclusively within your private Cloudflare account and D1 edge database. No third party or public service has access to your library.

### Can I delete my data?
Yes:
- To delete an individual book's progress, use the web dashboard or call `DELETE /syncs/books/:document_hash`.
- To delete all data, go to Cloudflare Dashboard &rarr; **Workers & Pages** &rarr; **D1** &rarr; select `sink_db` &rarr; delete the database or truncate tables.

---

[&larr; 07. REST API Reference](07-REST-API-Reference) | [Back to Home &rarr;](Home)
