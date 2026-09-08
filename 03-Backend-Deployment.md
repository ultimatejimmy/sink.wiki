# 03. Backend Deployment

The Sink backend runs as a serverless Cloudflare Worker powered by [Hono](https://hono.dev/) and [Cloudflare D1](https://developers.cloudflare.com/d1/). It requires no virtual machine, no container management, and no operating system maintenance.

---

## Deployment Options

### Method 1: 1-Click Deployment (Recommended)

1. Navigate to the repository page or click:
   [<img src="https://deploy.workers.cloudflare.com/button" alt="Deploy to Cloudflare Workers" height="32" />](https://deploy.workers.cloudflare.com/?url=https://github.com/ultimatejimmy/sink)
2. Authorize Cloudflare with your GitHub or Cloudflare account.
3. Cloudflare will automatically:
   - Fork or clone the backend repository.
   - Provision a new Worker.
   - Create and bind a **Cloudflare D1** database.
   - Deploy the Worker to a public `.workers.dev` subdomain.

---

### Method 2: Manual CLI Deployment with Wrangler

If you prefer to deploy from source or customize the backend code:

#### 1. Prerequisites
- Node.js 18 or higher
- Git
- Cloudflare Wrangler CLI (`npm install -g wrangler`)

#### 2. Clone & Install
```bash
git clone https://github.com/ultimatejimmy/sink.git
cd sink/backend
npm install
```

#### 3. Log in to Cloudflare
```bash
npx wrangler login
```

#### 4. Create Cloudflare D1 Database
Create a D1 database named `sink_db`:
```bash
npx wrangler d1 create sink_db
```
The command will print output similar to:
```text
[[d1_databases]]
binding = "DB"
database_name = "sink_db"
database_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

#### 5. Configure `wrangler.jsonc` (or `wrangler.toml`)
Ensure the `database_id` from step 4 matches your `wrangler.jsonc`:
```json
{
  "name": "sink",
  "main": "src/index.ts",
  "compatibility_date": "2024-04-01",
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "sink_db",
      "database_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
    }
  ]
}
```

#### 6. Deploy to Cloudflare
```bash
npm run deploy
```
Your backend will be published to `https://sink.<your-subdomain>.workers.dev`.

---

## Database Architecture & Auto-Initialization

Sink uses Cloudflare D1 (serverless SQLite at the edge). **No manual SQL migrations are required on initial deployment.** When the backend worker boots or receives requests, `ensureDatabase()` automatically creates the necessary schema:

- `users`: Stores registered user accounts, bcrypt/PBKDF2-derived password hashes, and persistent multi-device sync keys.
- `progress`: Stores document reading progress, percentage, last updated timestamp, title, authors, and canonical book keys.
- `devices`: Tracks connected e-readers and client platforms associated with user accounts.
- `pairing_sessions`: Stores ephemeral 6-character pairing codes, expiration timestamps (10-minute TTL), and session state.
- `xray_cache`: Stores shared book metadata, character mentions, and reading highlights across devices.

---

## Environment Variables & Optional Settings

| Variable | Type | Description |
|---|---|---|
| `DB` | D1 Binding | **Required.** Binding to the Cloudflare D1 database instance. |
| `DEPLOY_HOOK_URL` | String | *Optional.* Cloudflare Deploy Hook URL to enable 1-click backend self-upgrades from the web portal. |

### Setting Up the 1-Click Upgrade Hook (Optional)
To enable the backend upgrade button:
1. In Cloudflare Dashboard, navigate to **Workers & Pages** &rarr; select your `sink` worker.
2. Go to **Settings** &rarr; **Deployments** &rarr; **Deploy Hooks**.
3. Create a new hook (e.g. `Sink Auto Upgrade`).
4. Copy the webhook URL.
5. In **Settings** &rarr; **Variables and Secrets**, add `DEPLOY_HOOK_URL` with your hook URL.

---

## Local Development & Testing

You can run the backend locally with full D1 emulation:

```bash
cd backend

# Run automated Vitest test suite
npm test

# Run local development server (http://localhost:8787)
npm run dev
```

The local development server creates an emulated local SQLite database under `.wrangler/state/v3/d1`.

---

## Custom Domain Setup (Optional)

If you own a custom domain on Cloudflare (e.g. `sync.yourdomain.com`):
1. In the Cloudflare Dashboard, go to **Workers & Pages** &rarr; **sink**.
2. Go to **Settings** &rarr; **Triggers** &rarr; **Custom Domains**.
3. Click **Add Custom Domain** and enter `sync.yourdomain.com`.
4. Cloudflare automatically generates SSL certificates and routes traffic to your worker.

---

[&larr; 02. Quick Start Guide](02-Quick-Start-Guide) | [Next: 04. KOReader Plugin Installation &rarr;](04-KOReader-Plugin-Installation)
