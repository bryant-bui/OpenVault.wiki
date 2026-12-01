# Self-Hosting

OpenVault needs a small server to sync your vault between devices. You run it yourself on Cloudflare Workers — free-tier friendly, and your data never touches anyone else's computers.

> **Coming soon:** a one-click **Deploy to Cloudflare** button that will create the Worker, database and storage for you. It is not ready yet — for now, follow the steps below (about 10 minutes, no coding, just copy-paste commands).

## What you need

- A **Cloudflare account** (free tier covers Workers + D1; R2's free 10 GB requires a payment method on file).
- A **GitHub account** (to get the code).
- **Node.js 22.18 or newer** on your computer.

## Steps

### 1. Install the Cloudflare CLI and log in

```bash
npm install --global cf
cf auth login
```

### 2. Get the code and enter the backend folder

```bash
git clone https://github.com/bryant-bui/OpenVault.git
cd OpenVault/backend
```

### 3. Create the database and storage buckets

```bash
# D1 database (replace apac with your closest region if you like)
cf d1 create --name openvault-db --primary-location-hint apac

# R2 buckets: one for encrypted backups, one for Personal Safe files
cf r2 buckets create --name openvault-backups --location-hint apac
cf r2 buckets create --name openvault-safe --location-hint apac
```

### 4. Apply the database migrations

Use the database UUID printed by the `cf d1 create` command:

```bash
cf d1 migrations apply <YOUR_D1_DATABASE_UUID> --dir ./migrations
```

### 5. Generate secrets and deploy

```bash
node -e "const c=require('node:crypto'),fs=require('node:fs'); fs.writeFileSync('.secrets.tmp.json', JSON.stringify({ JWT_SIGNING_SECRET: c.randomBytes(48).toString('base64url'), PASSWORD_PEPPER: c.randomBytes(48).toString('base64url') }), { mode: 0o600 });"
cf deploy --secrets-file .secrets.tmp.json
rm .secrets.tmp.json
```

The Worker **fails fast at startup** if a required secret is missing or too short, so a deploy that serves traffic has already proven the secrets are valid. Never paste secret values into chat, a file you share, or a log.

### 6. Point the app at your server — then lock it down

1. Enter your Worker URL (your `*.workers.dev` address) in the Android app or the Chrome extension.
2. Create your personal account.
3. **Lock down signups:** set `ALLOW_SIGNUP` to `"false"` in `backend/cloudflare.config.ts` and run `cf deploy` again. The server is also capped at one user (`MAX_USERS=1`) by default.

## What does the server store?

Only encrypted blobs it cannot read: your encrypted vault items in the D1 database (`openvault-db`), daily encrypted snapshots in R2 (`openvault-backups`), and Personal Safe files in R2 (`openvault-safe`). Your master password, master key and decrypted items never leave your device. Daily snapshots run at 03:00 UTC, are checksummed (SHA-256), kept for 30 days, and exclude password hashes and active refresh tokens.

## Keeping secrets safe

- `JWT_SIGNING_SECRET` and `PASSWORD_PEPPER` must each be at least 32 characters, random, and different from each other. Generate them with the command in step 5.
- To rotate the JWT secret, set `JWT_SIGNING_SECRET_PREVIOUS` to the *old* secret first, then deploy the new one. All existing sessions log out once when the signing secret changes.
- Rotate the pepper only together with a master-password change — changing it invalidates the stored server-side password hashes.
- Verify in the Cloudflare dashboard that your R2 buckets are **not public**.

See the [Security-Model](Security-Model) page for the full design, and the README's production secrets checklist for the complete list.