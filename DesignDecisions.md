RS2 → Brivo Migration Tool: Design Decisions

Captured 2026-12-08, updated 2026-12-08 (moved to a hosted website)

Decisions
Users: project managers at many customer sites. They are not technical: no coding, no configuration, no manual credential entry.
Form: a hosted website, not an .exe. The PM opens a link, signs in on Brivo's own sign-in page (OAuth authorization-code flow), uploads the RS2 export, reviews, and migrates.
Secrets live only on the server. Our Brivo API key, client ID and client secret are stored as server secrets. They are never in the page or in a download. The PM never sees or enters them.
Hosting: Cloudflare Workers, free plan.
Limits: 100,000 requests/day, 10 ms CPU per request (time spent waiting on the network doesn't count), 50 subrequests per request. Static page assets are free and unlimited.
A proxy is almost all network wait, so it fits. At roughly 4 Brivo calls per cardholder, that's about 25,000 cardholders a day.
Rejected: Vercel Hobby (non-commercial use only) and Render free (spins down after 15 minutes idle, with about a minute to wake).
Architecture:
The browser parses the CSV/Excel and drives the migration row by row.
The Worker only handles the OAuth code exchange and token refresh, and forwards Brivo API calls, adding the api-key header and the user's token.
Tokens are kept in an encrypted, HttpOnly cookie. No database needed.
Access: anyone with the link can only do what their own Brivo login allows. The tool grants no extra rights.
Region: US only (auth.brivo.com / api.brivo.com).
Source: RS2 Access It! CSV/Excel export. Source adapters are pluggable so Lenel, Software House, Keri and others can be added later.
Scope: the minimum is a cardholder (first and last name) plus a card. Email, phone, custom fields, groups (from RS2 access levels) and photos migrate only when the export contains them.
Card formats: none are hardcoded. The tool pulls the account's live list from GET /credentials/formats, auto-matches where it can, and the PM confirms. It also supports a raw encoded/hex credential.
Duplicates: the operator chooses per run: skip and report, or update the existing user and add the card. Matching is by external ID, then email.
Brivo API notes
Authorization-code flow: the user goes to https://auth.brivo.com/oauth/authorize and is redirected back to our HTTPS callback. The code is exchanged at POST https://auth.brivo.com/oauth/token with Authorization: Basic base64(client_id:client_secret) and the api-key header, sending form data only. Client credentials go in the header only, not also in the body.
The access token lasts 300 seconds; refresh with grant_type=refresh_token.
Brivo Marketplace apps allow one redirect URI each. Production requires HTTPS.
Paging: offset and pageSize (max 100). Errors are {code, message}. A 403 "Developer Inactive" means a bad api-key.
Flow per cardholder: POST /users, then POST /credentials (credentialFormat id, referenceId, fieldValues[]), then PUT /users/{userId}/credentials/{credentialId}, then optionally PUT /groups/{groupId}/users/{userId}, PUT /users/{id}/custom-fields/{cfId}, and POST /users/{id}/photo.
Docs: https://apidocs.brivo.com/access/llms.txt
Setup needed from our side (one time)
A free Cloudflare account.
A 3-legged application in Brivo Marketplace with redirect URI https://<app-name>.<subdomain>.workers.dev/oauth/callback, plus a production API key.
Enter the key, client ID and client secret as Worker secrets during deployment.
Open items
Confirm the shared Marketplace app works when PMs sign in to different customers' Brivo accounts. Test with one customer account first.
A sample RS2 export (anonymized) to build the RS2 column presets.