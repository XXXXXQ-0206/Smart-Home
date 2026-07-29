# Security Policy

## Supported Versions

Only the latest `main` branch and the most recent tagged release receive security fixes.

## Reporting a Vulnerability

Use the repository's GitHub Security Advisories page for private reports. Do not publish credentials, session material, personal data, or exploitable details in an issue. Include the affected asset, commit or version, reproduction steps using synthetic data, and impact.

## Deployment Requirements

Serve the bundle over HTTPS, place it behind a trusted API origin, apply least-privilege backend permissions, and keep all provider keys and session tokens outside static assets. The frontend must not be treated as a security boundary.
