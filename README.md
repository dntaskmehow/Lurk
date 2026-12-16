<div align="center">
  <img src="dntaskmehow/Lurk/blob/main/Screenshot 2026-12-16 070237.png" alt="Lurk Banner" width="100%">
  <h1> 🪳 Lurk</h1>
</div>

<div align="center">

When this repository reaches **500 GitHub stars**, the **full Lurk drop** ships (pinned release, preset bundle, v1 walkthrough). Until then, Read...

**Lurk** - It loads dorks from **combos/recipes.json** (plus wordlist combinator on corpus **10**), harvests SERPs via **HTTP first** (**Brave**/DuckDuckGo/Bing/Yahoo — avoids Playwright `ERR_CONNECTION_CLOSED` on Kali), falls back to **Chromium/Playwright** for Google (and optional fallback), prints URLs, exports with **`-o`**.

Lurk does **not** apply `rules/composition.json` — it substitutes `{TARGET}` verbatim. For OR-splitting, exclusions reorder, and URL encoding per **Rules.md**, run **`tools/dork_builder.py`** (or pipe its output) before scraping.

## Install

From a clone (registers the **`lurk`** command on your PATH):

```bash
git clone https://futuregithublink.git
cd Lurk
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install .
playwright install chromium
```



Dev / editable (repo checkout stays live):

```bash
pip install -e .
```

Legacy shim still works: `python3 tools/lurk.py …`

## Run

```bash
lurk -t example.com
```

### Operator console (1.6+)

Matrix-on-black **Rich** UI: ASCII banner, harvest telemetry, query sparklines. Live dashboard with **`-v`** or `LURK_VERBOSE=1`. Script mode: `LURK_PLAIN=1`. Force dashboard without log flood: `LURK_LIVE_TUI=1`.

```bash
lurk -t victim.com -c 3 --engines bing,duckduckgo -v
LURK_PLAIN=1 lurk -t victim.com --dry-run -c 1   # minimal banner for scripts
```

### Keyword / path mode

Hunt by **keyword** (`wordpress`, `payments`) or **URL path** (`/wp-content/plugins/…`), optionally scoped with **`--site domain.com`**. Non-domains auto-detect as keywords; use **`-k`** to force.

```bash
lurk -k -t wordpress --site victim.com -c 4 --max-queries 50
lurk -t payments --global --engines bing    # [INDEX|DB|SECRET|CONFIG|DUMP] off-target OK
lurk -k -t '/wp-content/plugins/woocommerce-payments' --site chime.com
```

Templates: `combos/keyword-templates.json` · corpus: `combos/keyword-corpus.json` + url/intext wordlists (auto-expanded with `-k`).

```bash
lurk --list-keyword-corpus
lurk --list-keyword-corpus --list-keyword-terms
lurk -k --keyword-pack wordpress_cms --site victim.com --max-queries 120
lurk -k -t payments --site victim.com   # expands related commerce terms
lurk -k -t wordpress --no-keyword-expand --site victim.com   # primary only
```

Builder: `python3 tools/dork_builder.py -k -t wordpress --site victim.com`

### Master GHDB corpus (`--master-corpus`)

~6.8k deduped GHDB-style templates in **18 categories** (`combos/master-dorks.json`). Your **`-k` keyword** is woven into each dork (global hunts get `intext:"keyword"`; scoped hunts get `site:` + keyword). Default engine order is **Brave → DuckDuckGo → Bing → Yahoo → Google**.

```bash
lurk -k -t "wordpress" --master-corpus --global --all-links -v
lurk -k -t "payments" --master-corpus --global --engines brave,duckduckgo,bing --max-queries 80
lurk -k -t wordpress --master-corpus --site victim.com --master-categories cms_wordpress,database_sql
lurk --list-master-corpus
```

Rebuild after editing `combos/master-dorks-raw.txt`:

```bash
python3 tools/lurk/scripts/build_master_dorks.py --write
```

### FastParse + WPStrike (exposed listings)

After `wordpress` / `wp-db` harvests, Lurk can crawl **directory listings**, bucket files by extension, and browse in-terminal (`v` view, `d` WPStrike download):

```bash
lurk --preset wp-db -t victim.com --engines bing -o hits.json
# auto FastParse prompt when INDEX/WP/DUMP links appear (skip: LURK_NO_FASTPARSE=1)

lurk --fastparse 'https://victim.com/wp-content/uploads/' --fastparse-depth 4
# or: --fastparse-after on any harvest
```

Downloads land in `./lurk-fastparse` (`--fastparse-loot`).

Default corpus is **3** (secrets & config). Pass **`-c 1–10`**, or **`-i`** for the interactive menu:

```bash
lurk -t example.com -c 3 -o hits.json
lurk -t example.com -c 4 -o leaks.json          # DB / directory-listing corpus
lurk --global -c 4 --engines bing --max-queries 30   # web-wide [INDEX|DB|DUMP|…] (1.2.3+)
lurk -t example.com -c 10 --engines bing --max-queries 40
lurk -t example.com --dry-run -c 2
lurk -t example.com -i
```

**Engines (1.3+):** Default `--engines all` runs the **reliable tier** (`duckduckgo`, `bing`, `yahoo`, `brave`, `google`). DDG/Bing/Yahoo/Brave use **HTTP SERP only** by default (no Playwright — fixes Kali `ERR_CONNECTION_CLOSED` on corpus **10**). DuckDuckGo tries `html.duckduckgo.com` then `lite.duckduckgo.com`. Set `LURK_PLAYWRIGHT_FALLBACK=1` to allow browser fallback. Fragile portals (`ecosia`, `qwant`, `startpage`) auto-quarantine after repeated bot walls.

**No more 120s backoff loops:** challenges use short pauses; engines quarantine after 3 strikes and the run continues.

```bash
lurk -t victim.com --engines duckduckgo,bing,yahoo --max-queries 20
lurk -t victim.com --fragile-engines   # includes ecosia/qwant/startpage
```

### Surface strike (single link) — **1.4+**

From one URL, Lurk **fuzzes 150+ sensitive paths**, pulls **robots/sitemap**, mines **JS endpoints**, runs **concurrent GETs**, tags **`[INDEX|GIT|API|DB|…]`** live, and **dumps response bodies** under `lurk-strike/<host>/` + `strike_manifest.json`.

```bash
lurk -t https://victim.com --strike --strike-only -o strike.urls
lurk -t https://victim.com --strike --strike-workers 48 --strike-dir ./dumps
# strike then SERP harvest on same target host:
lurk -t victim.com --strike -c 4 --engines bing,duckduckgo -o combo.json
```

### Wallet super-preset (`--preset wallet` / `crypto`)

60+ dedicated dorks: mnemonics, seed phrases, hex private keys, ETH keystores, `wallet.dat`, MetaMask/Phantom exports, paste sites, GitHub raw leaks, index-of wallet folders, “lost/forgot seed” notes. **Web-wide by default.** Tags hits `[WALLET]`; optional body scoring drops tutorial noise:

```bash
lurk --preset wallet --engines bing,duckduckgo,brave --max-queries 120 -o wallets.json
lurk --preset crypto --site victim.com          # scoped hunt
export LURK_WALLET_VERIFY=1                     # curl hit pages; emit [WALLET_SIGNAL] only on strong text
lurk --preset wallet -o hits.json
```

`wordlists/bip39-en.txt` powers mnemonic token overlap scoring (not balance checks).

### Hosted docs / drives / pastes (Google, Proton, Scribd, Pastebin, WikiLeaks)

Corpus **7** (`paste_and_collab`) plus `--keyword-pack hosted_documents`. Hits are tagged
`[GDOCS]` `[GDRIVE]` `[PROTON_DOC]` `[PROTON_DRIVE]` `[SCRIBD]` `[PASTE]` `[WIKILEAKS]` and
emitted as **raw fetch URLs** when possible (e.g. `pastebin.com/raw/…`, Drive `uc?export=download`, Docs `export?format=txt`).

```bash
lurk --preset hosted-docs --global --engines bing,duckduckgo -o hosted.json
lurk --preset google-docs -t victim.com
lurk --preset google-drive -t victim.com
lurk --preset proton-docs -t victim.com
lurk --preset proton-drive -t victim.com
lurk --preset scribd-docs -t victim.com
lurk --preset pastebin -t victim.com
lurk --preset hastebin --global
lurk --preset wikileaks -t victim.com
lurk -k --keyword-pack hosted_documents -t victim.com --engines all
```

**Rich live TUI** (`-v`): telemetry panel lists the last raw hosted links. After a run:

```bash
lurk --preset hosted-docs -t victim.com -v --textual-hosted   # opens Textual link board
```

### Presets (keyword + corpus)

```bash
lurk --list-presets
lurk --preset wordpress -t victim.com --engines all
lurk --preset index -t victim.com --engines bing
lurk --preset wp-db -t victim.com
lurk --preset confidential --global --engines bing -c 4 --max-queries 40
```

### Command catalog

```bash
lurk --list-commands
lurk --list-corpora --enumerate-corpora
```

### HTTP-only crawler (`-http`)

Katana-style **`http://`** harvest from your seed: follows every cleartext link and pages that expose them (any host). Seeds `http` + `https` entrypoints.

```bash
lurk -t example.com -http
lurk -t example.com -http -o http.urls --http-max-pages 400 --http-depth 6
```

### Attack-surface pipeline (20 modules)

```bash
lurk -t example.com --pipeline
lurk -t example.com --pipeline --phase discovery
lurk -t example.com --pipeline --modules 1,15,20
lurk --list-modules
```

See [`docs/PIPELINE.md`](../../docs/PIPELINE.md) for module map and optional API keys.

### Corpus types

| # | Slug | Focus |
|---|------|--------|
| 1 | auth_surface | Auth, admin, compliance |
| 2 | api_graphql | API & GraphQL |
| 3 | secrets_config | Secrets & config |
| 4 | data_exposure | DB & directory leaks |
| 5 | debug_staging | Debug & staging |
| 6 | cloud_devops | Cloud, CI/CD, K8s, ELK |
| 7 | code_collab | GitHub/GitLab & paste pivots |
| 8 | cms_mobile | CMS & mobile deep links |
| 9 | infra_edge | Devices, VPN, SAML, takeover hints |
| 10 | omega | Full recipe set + wordlist combinator |

### Flags

| Flag | Meaning |
|------|---------|
| `-t` | Target domain/keyword (`{TARGET}`) |
| `-c` | Corpus 1–10 (interactive if omitted) |
| `-o` | Export `.json`, `.txt`, `.urls`, or `.csv` |
| `-n` | **Power mode**: prompts for ngrok authtoken, raises parallelism; honors `NGROK_PROXY_URL` / `HTTP_PROXY` if set |
| `--engines` | `all` or comma list: google, bing, duckduckgo, yahoo, brave, startpage, ecosia, qwant |
| `--max-queries` | Cap per engine (default 75) |
| `--pages` | SERP depth per dork |
| `--delay` | Base delay between requests |
| `--parallel` | Concurrent browser contexts |
| `--dry-run` | Print dorks only |

### Ngrok power (`-n`)

1. Prompts for your ngrok **API/authtoken** (or use env `NGROK_AUTHTOKEN`).
2. Validates when possible via ngrok API / local `ngrok config check`.
3. Bumps default parallelism and uses outbound proxy if `NGROK_PROXY_URL` is configured.

On throttle or challenge signals it backs off and continues with other engines when possible.

## Architecture

```
corpus.py   → dorks from recipes.json (+ wordlists on corpus 10)
engines.py  → URL builders for 8 engines
scraper.py  → Playwright harvest + link dedupe
ngrok_power → optional -n profile
cli.py      → UX, export, menu
```

When this repository reaches 500 GitHub stars, the full Lurk drop ships (pinned release, preset bundle, v1 walkthrough).
