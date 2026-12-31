# KirraMedia — the library server

![KirraMedia icon](icon.svg)

**Part of the [KirraPlay Suite](https://github.com/KirraSyncAU/KirraPlaySuite)** — KirraPlay (player), KirraMedia (library) and KirraCast (speakers), bundled as one. No subscription, no cloud account.


<!-- kirra-e8-security -->
## 🛡 Security first — Essential Eight aligned

![Security first](https://img.shields.io/badge/Security-first-6d28d9) ![Essential Eight aligned](https://img.shields.io/badge/Essential%20Eight-aligned-0f766e) ![Password recovery](https://img.shields.io/badge/Password-recovery%20added-16a34a) ![No backdoor](https://img.shields.io/badge/No-backdoor%20%2F%20no%20default%20password-b91c1c)

**KirraMedia is built security-first, following the Australian Cyber Security Centre (ACSC) Essential Eight.** Security is not an add-on: it is part of the KirraSyncAU Build SOP applied to every project — secure sign-in, least-privilege access, patching, backups, audit logging, and plain-English guidance for normal users. *(Essential Eight aligned/followed — this is a design and build standard, not a formal ACSC certification.)*

- **No separate app password to steal or forget** — access is protected by KirraNAS Gatekeeper with one KirraNAS login (SSO), per-app allow/deny ACLs, and the same secure sign-in screen shown below.
- **Password recovery added at the KirraNAS layer** — one-use recovery codes shown once at setup (copy / download / print, saved-securely tick), TOTP two-factor authentication, NAS-admin reset, and local console recovery for the owner. **No backdoor and no default/master password.**
- **Account protection** — failed-login lockout, sessions cleared on reset, and recovery attempts audit-logged.
- **Essential Eight in practice** — application control and patching guidance, restricted admin privileges, multi-factor authentication, regular backups with restore testing, and hardening defaults are built into setup, Pre-Install/Post-Install and Help guidance across KirraSyncAU apps.

![KirraMedia secure sign-in — password eye, strength meter, Essential Eight card and password recovery](docs/screenshots/login-essential-eight.svg)

📖 Full guide: [docs/ACCOUNT-RECOVERY.md](docs/ACCOUNT-RECOVERY.md) — recovery codes, 2FA, SSO/console reset, and what to do if you are locked out.
<!-- /kirra-e8-security -->

## What it does

Point it at your music folders on your NAS or computer — browse-and-select, never type a path — and it scans with progress, reads tags offline, and makes everything searchable by title, artist, album and genre. Playlists with m3u import/export, resume/recent, signed expiring stream URLs, HTTP range, and on-demand transcoding for speakers. Online metadata lookup is off by default.

## How it fits

KirraMedia is the server core of the suite (library, auth/SSO, streaming, and the KirraCast endpoints). For the full bundle with installer and KirraNAS integration, see KirraPlaySuite.

Version **0.7.7** (build 0.7.7+20261230). Sibling repos: [KirraPlay](https://github.com/KirraSyncAU/KirraPlay) · [KirraMedia](https://github.com/KirraSyncAU/KirraMedia) · [KirraCast](https://github.com/KirraSyncAU/KirraCast) · [KirraPlaySuite](https://github.com/KirraSyncAU/KirraPlaySuite)

## Help → About

In the app, **Help → ⭐ About KirraMedia** (no separate About tab) shows version/build, links to [this repo](https://github.com/KirraSyncAU/KirraMedia), the [KirraSyncAU organisation](https://github.com/KirraSyncAU), [releases/updates](https://github.com/KirraSyncAU/KirraMedia/releases), the [changelog](CHANGELOG.md) and [issue reporting](https://github.com/KirraSyncAU/KirraMedia/issues), plus **Copy system info** (no passwords, tokens or secrets). The small version in the header/footer opens it.

## Credit

Concept, idea, product vision and project management — **Rasel Mahmud** (founder, KirraSyncAU). Developers: Ashi and Arizrah on his team.

KirraSyncAU builds open, secure, subscription-free software. Copyright contact: KirraSyncAU@gmail.com

MIT licence — see LICENSE.
