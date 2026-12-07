# Cloud development and project continuity

Prepared on 2026-12-06.

## Branches

- Repository: `diegofrancoe/portafolio-nano`.
- Consolidated development branch: `sync/cloud-2026-12-06`.
- Existing default branch: `main`; unchanged by this synchronization.
- Original local working branch: `main`; its files and checkout are preserved.

This branch integrates the published baseline and the preserved working version. Open its pull request to inspect the combined changes before promoting them. Pushing this branch is not a production release. Vercel auto-deployment is disabled specifically for this branch where a Vercel configuration exists.

## Open in the browser

Select `sync/cloud-2026-12-06` in GitHub, then Code → Codespaces → Create codespace on this branch. The checked-in dev container defines the runtime and forwarded port. No Codespace or Codex Cloud task is created automatically by these files.

Run `python3 -m http.server 8080 --bind 0.0.0.0` for a private static preview.

For Codex Cloud, select this repository and the same branch. Install dependencies with `npm ci` when a package lock exists. Commit and push important work: an uncommitted cloud workspace is not a durable backup.

## Verification

Suggested project checks:

Review Markdown, links and configuration; this repository has no automated application test script.

See `docs/continuity/sync-2026-12-06.md` for the exact source commits and the validation result recorded for this integration. Cloud container startup itself has not yet been exercised.

## Private settings and data

Use Codespaces secrets, the cloud environment secret store, or the provider's environment settings. Never commit real `.env` files, API keys, tokens, database files, customer exports, personal attachments or production state. Configure only the variable names required by `.env.example` and the project documentation.

Keep database exports and private documents in a separately verified private backup. Browser storage and local application state are not included in a Git push. Do not remove a local copy until source, private settings and application data have been independently checked.

Use fictional data for verification. Do not send real email/WhatsApp messages, invoke paid AI providers, reset databases or deploy merely to verify the repository.

The local and remote histories differ. The remote main history, its current README and two remote-only SVG assets are preserved; only the pending local security policy and Vercel headers are applied. A blob comparison found the other 64 common committed files identical.
