# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in Ultimate Playlist — including issues in the local FastAPI server, Host/Origin middleware, Spotify OAuth flow, media provider parsing, or Windows packaging — please **do not** open a public GitHub issue.

Instead, report it privately using GitHub's Private Vulnerability Reporting:

- https://github.com/Serhikko/ultimate-playlist/security/advisories/new

Please include a clear description of the issue, steps to reproduce, and affected version/commit.

## Security Model Notes

- The local web UI binds to `127.0.0.1` by default and validates `Host` and `Origin` headers to defend against DNS rebinding and cross-site requests.
- Spotify sign-in uses OAuth 2.0 Authorization Code flow with PKCE and stores tokens outside the repository in the user's local app-data directory.
- Tagged Windows releases include `SHA256SUMS.txt` and GitHub build provenance attestations (`gh attestation verify`).
