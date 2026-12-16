# Lurk — now vs after the 500-star drop

## What works today (preview in this repo)

- Multi-engine SERP harvest: Brave, DuckDuckGo, Bing, Yahoo, Google (Brave first by default).
- HTTP-first on the reliable tier (less Playwright, better on Linux VMs).
- Ten corpora (secrets, DB exposure, cloud, paste/code pivots, omega combinator, etc.).
- Keyword and path mode with optional site: scope.
- Master GHDB corpus (~6.8k templates, 18 categories) with --master-corpus.
- Presets: WordPress, wp-db, index, confidential, wallet/crypto, hosted docs (Drive, Proton, Scribd, pastebin, wikileaks, …).
- Tagged hits: INDEX, CONFIG, DB, DUMP, WALLET, hosted-doc tags; --all-links for full firehose.
- Engine quarantine after repeated bot walls.
- Rich operator UI (-v), dry-run, exports (.json, .urls, .csv).
- --strike path fuzz + local dumps; --pipeline 20-module surface pass.
- FastParse hooks for exposed directory listings.

## What ships at 500 stars (full drop)

- Pinned v1 release and one-line install story.
- Bundled preset pack (not “find the JSON yourself”).
- Textual board to pick categories/engines/caps.
- Stronger Brave/DDG challenge profiles and failover.
- Team preset import/export and shared hit bundles.
- Pipeline one-flag presets (secrets pass, paste pass, discovery pass).
- Public walkthrough (keyword → tagged JSON export).

Star: https://github.com/dntaskmehow/Dorking