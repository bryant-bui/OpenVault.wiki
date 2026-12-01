# FAQ

## Is OpenVault free?

Yes. OpenVault is free and open source under the MIT license — no subscription, no ads, no paid tier. Running your own server is near-free too: Cloudflare's free tier covers Workers and D1, and R2's free 10 GB requires a payment method on file.

## Is my data safe if the server is hacked?

Yes. The server only ever stores encrypted blobs it cannot read. Your master password, master key and decrypted vault items never leave your device — everything is encrypted client-side before sync. Even the daily server backups exclude password hashes and active refresh tokens. See [[Security-Model]] for the details.

## What if I forget my master password?

Nobody can reset it for you — not the server owner, not us. That is the trade-off of zero-knowledge encryption: there is no back door. Keep your master password and your recovery key somewhere safe (for example, written down and stored offline).

## Does it work offline?

Yes. The Android app keeps an encrypted offline copy of your vault and syncs your changes when you are back online.

## Do the Android app and the Chrome extension sync?

Yes. Both connect to your own Cloudflare Worker and sync the same vault — including passkeys, which sync encrypted between Chrome and Android. The Android app syncs with a lightweight revision check about every 25 seconds.

## Can I import my passwords from Bitwarden?

Yes. The Chrome extension imports Bitwarden JSON in one click, and also imports Proton Pass (ZIP, JSON or CSV). Your data stays yours — you can export it any time.

## What is Vault+?

Vault+ is a second, extra-protected vault inside your vault, with its own PIN, for the things that matter most. It keeps your most sensitive items behind an additional unlock step.

## Which APK do I download?

The releases ship split APKs, one per device type. For most modern phones, grab **arm64-v8a**. The other builds (`armeabi-v7a`, `x86_64`) are there for older or less common devices.

## How is OpenVault different from Bitwarden?

OpenVault uses Bitwarden-compatible cryptography and can import Bitwarden data, but it is built to be self-hosted from the start: it runs on your own Cloudflare server, is locked to a single personal user by default, needs no vendor account, has no subscription, and is fully free and open source (MIT). Bitwarden is a company product with hosted and self-hosted options and paid plans; OpenVault is a personal, self-hosted alternative.

## Where do I report a bug or a security problem?

- Bugs and feature ideas: open an [issue](https://github.com/bryant-bui/OpenVault/issues).
- Security vulnerabilities: **do not** open a public issue. Use [private vulnerability reporting](https://github.com/bryant-bui/OpenVault/security/advisories/new). See [SECURITY.md](https://github.com/bryant-bui/OpenVault/blob/main/SECURITY.md).
