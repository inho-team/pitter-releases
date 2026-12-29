# Pitter Releases

Public distribution hub for **Pitter** — desktop/mobile installers, auto-update feeds, release notes, changelog, and community bug reports.

> The Pitter core engine, desktop/mobile apps, and `vengine` live in a private repository (`inho-team/pitter`).  
> This repository is kept **public** so users can always verify release history, download signed binaries, receive auto-updates, and file issues without exposing private source code.

## What Lives Here

- **Installers & Auto-update feeds** — GitHub Releases assets and update metadata for macOS and Windows.
- **Changelog** — Version-by-version release notes summarizing features, fixes, and breaking changes.
- **Public Issue Tracker** — Bug reports, crash diagnostics (stripped of secrets/local paths), and feature feedback.
- **Policy & Legal Docs** — `PRIVACY.md`, `TERMS.md`, and release security checksums.

## What Does NOT Live Here

- Private source code or build secrets
- User data, logs, or telemetry payloads
- Billing/licensing server code (see `pitter-license`)

## Direction

1. Replace hard-coded links to the private core repo so auto-updates and bug reports never return 404 after privatization.
2. Publish predictable, frequent release notes to demonstrate active maintenance and build user trust.
3. Attach signed artifacts and SHA-256 checksums for every production release.
4. Route public bug reports into internal triage without leaking internal repository details.
