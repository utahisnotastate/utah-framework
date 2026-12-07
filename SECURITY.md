# Security Policy

## IPC / WebView hardening (Dec 2026 Golden Master)

When aligning with Tauri 2.0-style binary Channels:

- Bind every queued IPC response to its **owning WebView** using randomized IDs (`getrandom`), never monotonic `u32` counters.
- Purge stale queue entries on WebView close (lesson from GHSA-w28w-mhc8-qvjv cross-WebView drain).
- Keep capability ACLs deny-by-default for filesystem/network privileges.

## Reporting

Report vulnerabilities privately to the repository owner.
