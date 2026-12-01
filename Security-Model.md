# Security Model

OpenVault is **zero-knowledge**: your data is encrypted on your device before it ever leaves it. The server stores and relays encrypted blobs it cannot read. This page explains the design in plain English. The full wire specification lives in [`spec/crypto-spec.md`](https://github.com/bryant-bui/OpenVault/blob/main/spec/crypto-spec.md), with shared test vectors in [`spec/test-vectors.json`](https://github.com/bryant-bui/OpenVault/blob/main/spec/test-vectors.json).

## What is encrypted, and where

| Secret | Where it lives |
|---|---|
| Master password, master key, decrypted vault items | Only on your device — never sent anywhere |
| Vault items, passkeys, 2FA secrets | Encrypted on your device, then synced to your server |
| Recovery key, Vault+ PIN | Only on your device — never sent anywhere |
| What the server sees | Encrypted blobs only |

## How encryption works

- **Key derivation:** your master password is turned into a key on your device with **Argon2id** (64 MiB, 3 iterations, parallelism 4) or **PBKDF2-SHA256** (600,000 iterations).
- **Cipher format:** OpenVault uses Bitwarden's **Type 2 CipherString** format — **AES-256-CBC + HMAC-SHA256**, Encrypt-then-MAC, with a random IV for every item. The key is stretched into separate encryption and MAC keys (HKDF-Expand, `"enc"` / `"mac"`).
- **Why CBC is safe here:** decryption verifies the HMAC in constant time (`MessageDigest.isEqual`) *before* any CBC decryption runs, so there is no padding oracle. Switching to GCM would break Bitwarden compatibility without adding security.
- **Passkeys:** ES256 (P-256) WebAuthn passkeys, with private keys encrypted client-side inside the vault before syncing.
- **PIN:** the 6-digit vault PIN self-destructs local PIN material after 5 failed attempts.

## What the server checks

Even though the server cannot read your vault, it still defends itself:

- Per-user salted **PBKDF2-SHA256** password hashes plus a server-side **pepper**, compared with `timingSafeEqual`.
- `security_stamp`-bound JWTs, rotating refresh tokens with replay-theft family revocation, and brute-force rate limiting on the database.
- Personal single-user lock (`MAX_USERS=1`) and `ALLOW_SIGNUP=false` lockdown after you create your account.
- Daily encrypted R2 snapshots (03:00 UTC, SHA-256 checksums, 30-day retention) that exclude password hashes and active refresh tokens.

## Android app hardening

- Cloud backup extraction is blocked (`allowBackup="false"`), screenshots and screen recordings are blocked by default (`FLAG_SECURE`).
- Unlock is bound to hardware-backed Android Keystore keys (biometrics).
- The camera is requested only when scanning 2FA QR codes; internet is used only to talk to your own Cloudflare Worker (plus optional website favicons, which can be disabled in Settings).
- Copied passwords clear from the clipboard after your chosen timeout; PIN unlock wipes local PIN material after failed attempts.

## Reporting a vulnerability

If you find a security problem, please report it **privately** — do not open a public issue:

- Use [private vulnerability reporting](https://github.com/bryant-bui/OpenVault/security/advisories/new) on GitHub, or

Include a description, steps to reproduce, the affected component, and your assessment of the impact if any. Reports in English or Vietnamese are both welcome. We will acknowledge your report, keep you updated while a fix is prepared, and ask that you do not disclose the issue publicly until a fix is released (coordinated disclosure). See [SECURITY.md](https://github.com/bryant-bui/OpenVault/blob/main/SECURITY.md).