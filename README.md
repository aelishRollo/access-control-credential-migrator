# Access Control Migrator

A universal migration tool for access-control systems. A hosted web app lets a project manager move cardholders and card credentials from one access-control provider to another with no manual re-entry.

The first supported path is **RS2 Access It! → Brivo Access**. More source systems (Lenel, Software House, Keri and others) will be added as plug-in adapters.

The PM signs in with their own Brivo account, uploads the source system's export (CSV or Excel), reviews the mapping and a dry-run preview, and runs the migration. They don't need API keys, configuration or coding.

## Planned design
- **Hosting:** Cloudflare Workers (free plan).
- **Secrets:** our Brivo API key, client ID and client secret are stored only as Worker secrets. They never reach the browser.
- **Sign-in:** the OAuth authorization-code flow against `auth.brivo.com`. The PM signs in on Brivo's own page.
- **How it runs:**
  - The browser parses the file and drives the migration row by row.
  - The Worker exchanges and refreshes tokens, and forwards Brivo API calls with the api-key header added.
  - Tokens are kept in an encrypted HttpOnly cookie. No database.
- **Region:** US only (`api.brivo.com`).
- **Required per row:** cardholder name plus one card.
- **Optional, migrated when present:** email, phone, custom fields, groups (mapped from access levels), and photos.
- **Card formats:** none are hardcoded. The tool reads the account's formats from `GET /credentials/formats`, auto-matches them, and the PM confirms.
- **Existing Brivo users:** the PM chooses per run whether to skip and report them, or update them and add the card.
- **Sources:** pluggable adapters, so Lenel, Software House, Keri and others can be added later.

## Status
Planning. No application code yet.
