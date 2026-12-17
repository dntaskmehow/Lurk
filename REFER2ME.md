<div align="center">

# 👁️ Lurk → Command Matrix

**Placeholders:** `TARGET` - domain • `URL` - full URL • `KW` - keyword • `ORG/REPO` • `OUT` - output path

---

### → Discovery Helpers *- run once*

</div>

```bash
lurk --list-commands
lurk --list-presets
lurk --list-corpora
lurk --list-corpora --enumerate-corpora
lurk --list-keyword-corpus
lurk --list-keyword-corpus --list-keyword-terms
lurk --list-master-corpus
lurk --list-modules
```

## → Core SERP Harvest 

 🔍 Domain-Scoped

```bash
lurk -t TARGET -c 3 -o OUT/hits.json -v
lurk -t TARGET -c 4 -o OUT/leaks.json --engines all --max-queries 75
lurk -t TARGET -c 10 --engines brave,duckduckgo,bing --max-queries 40 -o OUT/omega.json
lurk -t TARGET -c 3 --dry-run
lurk -t TARGET -i
lurk -t TARGET -c 6 --engines brave --pages 2 --delay 3.0 -o OUT/cloud.json
lurk -t TARGET -n --parallel 4 --engines all -o OUT/power.json
```

Corpus focus swaps - `-c 1`…`10`: auth `1`, API `2`, secrets `3`, data exposure `4`, debug `5`, cloud/CI `6`, paste/GitHub `7`, CMS `8`, infra `9`, full combinator `10`.

---

## → global web-wide hunts

```bash
lurk --global -c 4 --engines brave,duckduckgo,bing -o OUT/index-global.json
lurk --global -c 3 --max-queries 50 --all-links -v -o OUT/secrets-global.json
lurk --global -c 7 --engines all --all-links -o OUT/paste-global.json
lurk -k -t payments --global --engines bing --max-queries 80 -o OUT/payments.json
```

---

## → keyword mode - `-k`

```bash
lurk -k -t wordpress --site TARGET -c 8 --max-queries 120 -o OUT/wp.json
lurk -k -t KW --site TARGET -c 4 --engines all -v
lurk -k -t '/wp-content/plugins/woocommerce-payments' --site TARGET -o OUT/wcp.json
lurk -k -t KW --site TARGET --no-keyword-expand --max-queries 30
lurk -k -t stripe --global -c 3 --engines brave,duckduckgo -o OUT/stripe-leaks.json
```

### Keyword packs - 15

`api_surface` · `auth_session` · `cloud_storage` · `confidential_docs` · `database_backup` · `devops_cloud` · `directory_index` · `env_secrets` · `git_vcs` · `hosted_documents` · `infra_surface` · `payments_commerce` · `staging_debug` · `wallet_crypto` · `wordpress_cms`

```bash
lurk -k --keyword-pack wordpress_cms --site TARGET --max-queries 120 -o OUT/wp-pack.json
lurk -k --keyword-pack wallet_crypto --global --engines brave,bing -o OUT/wallet-kw.json
lurk -k --keyword-pack hosted_documents -t TARGET --engines all -v --textual-hosted
lurk -k --keyword-pack env_secrets --site TARGET -c 3 --max-queries 60
lurk -k --keyword-pack payments_commerce --site TARGET -v -o OUT/pay.json
lurk -k --keyword-pack database_backup --global --all-links -c 4
lurk -k --keyword-pack devops_cloud --site TARGET --engines brave,duckduckgo,bing
lurk -k --keyword-pack confidential_docs --global --engines bing -c 4
lurk -k --keyword-pack git_vcs -t TARGET -c 3
lurk -k --keyword-pack api_surface --site TARGET -c 2
lurk -k --keyword-pack staging_debug --site TARGET -c 5
lurk -k --keyword-pack cloud_storage --global --max-queries 40
lurk -k --keyword-pack auth_session --site TARGET
lurk -k --keyword-pack infra_surface -t admin --site TARGET
```

Builder pipe:

```bash
python3 tools/dork_builder.py -k -t wordpress --site TARGET | head
```

---

## → master GHDB corpus - `--master-corpus`, ~6.8k templates

Categories: `ghdb_misc` · `directory_listings` · `cms_joomla` · `login_panels` · `cms_wordpress` · `database_sql` · `cameras_iot` · `config_secrets` · `documents_pii` · `paste_collab` · `backup_files` · `remote_access` · `network_infra` · `devops_ci` · `git_exposed` · `shells_exploits` · `cloud_storage` · `debug_errors`

```bash
lurk -k -t KW --master-corpus --global --all-links --engines brave,duckduckgo,bing -v -o OUT/ghdb.json
lurk -k -t wordpress --master-corpus --global --max-queries 120 --master-per-category 40
lurk -k -t KW --master-corpus --site TARGET --master-categories cms_wordpress,database_sql,config_secrets
lurk -k -t payments --master-corpus --global --master-categories config_secrets,paste_collab,directory_listings
lurk -k -t joomla --master-corpus --global --master-categories cms_joomla,login_panels --max-queries 80
lurk -k -t camera --master-corpus --global --master-categories cameras_iot,network_infra
lurk -k -t jenkins --master-corpus --global --master-categories devops_ci,config_secrets
lurk -k -t .git --master-corpus --global --master-categories git_exposed,config_secrets
lurk -k -t shell --master-corpus --global --master-categories shells_exploits,debug_errors
lurk -k -t s3 --master-corpus --global --master-categories cloud_storage,directory_listings
lurk -k -t confidential --master-corpus --global --master-categories documents_pii,backup_files
lurk -k -t vpn --master-corpus --global --master-categories remote_access,network_infra
lurk -k -t KW --master-corpus --site TARGET --engines all --fragile-engines --max-queries 50
lurk -k -t KW --master-corpus --global --pages 2 --delay 2.5 -o OUT/ghdb-deep.json
```

---

## → Presets - full catalog × heavy stacks

Presets: `wordpress` · `wp-db` · `index` · `confidential` · `leak` · `git` · `api` · `env` · `omega` · `wallet` · `crypto` · `crypto-wallet` · `hosted-docs` · `cloud-docs` · `google-docs` · `google-drive` · `proton-docs` · `proton-drive` · `scribd-docs` · `scribd` · `pastebin` · `hastebin` · `wikileaks` · `wiki-leaks`

**Per-target:**

```bash
lurk --preset wordpress -t TARGET --engines all --max-queries 80 -o OUT/wp.json -v
lurk --preset wp-db -t TARGET --engines bing,duckduckgo --fastparse-after -o OUT/wpdb.json
lurk --preset index -t TARGET --engines brave,bing -c 4
lurk --preset confidential -t TARGET --engines bing --max-queries 40
lurk --preset leak -t TARGET -c 4 --engines all -o OUT/backup.json
lurk --preset git -t TARGET -c 3 --strike --strike-only -o OUT/git.urls
lurk --preset api -t TARGET -c 2 --engines duckduckgo,bing
lurk --preset env -t TARGET -c 3 --max-queries 60 -v
lurk --preset omega -t TARGET --engines all --max-queries 100 -o OUT/omega.json
```

**Global / wallet / hosted:**

```bash
lurk --preset wallet --global --engines brave,bing,duckduckgo --max-queries 120 -o OUT/wallets.json -v
lurk --preset crypto --global --all-links -o OUT/crypto.json
lurk --preset crypto-wallet --global --engines all --max-queries 100
lurk --preset crypto --site TARGET
export LURK_WALLET_VERIFY=1
lurk --preset wallet --global -v -o OUT/wallet-verified.json

lurk --preset hosted-docs --global --engines bing,duckduckgo -o OUT/hosted.json
lurk --preset google-docs -t TARGET -v --textual-hosted
lurk --preset google-drive -t TARGET --all-links
lurk --preset proton-docs --global --max-queries 50
lurk --preset proton-drive --global
lurk --preset scribd-docs -t TARGET
lurk --preset pastebin --global --all-links -v
lurk --preset hastebin --global
lurk --preset wikileaks --global -v -o OUT/wl.json
lurk --preset wikileaks -t TARGET --engines brave
lurk --preset confidential --global --engines bing -c 4 --max-queries 40
```

**Preset × master-corpus × global - your “mass” lane:**

```bash
lurk -k -t KW --master-corpus --global --all-links --engines brave,duckduckgo,bing,yahoo --max-queries 200 -v -o OUT/mass.json
lurk --preset wallet -k -t mnemonic --master-corpus --global --engines brave --max-queries 150
lurk --preset wikileaks --global --engines all --all-links -v
```

---

## → surface strike

```bash
lurk -t URL --strike --strike-only -o OUT/strike.urls -v
lurk -t URL --strike --strike-workers 48 --strike-dir OUT/dumps
lurk -t TARGET --strike -c 4 --engines bing,duckduckgo -o OUT/combo.json
lurk --preset git -t https://TARGET --strike --strike-only
```

---

## → HTTP cleartext crawler - `-http`

```bash
lurk -t TARGET -http -o OUT/http.urls
lurk -t TARGET -http --http-max-pages 400 --http-depth 6 --http-workers 12
lurk -t TARGET -http -o OUT/http.json -v
```

---

## → FastParse / listings

```bash
lurk --fastparse 'https://TARGET/wp-content/uploads/' --fastparse-depth 4 --fastparse-loot ./lurk-fastparse
lurk --preset wp-db -t TARGET --fastparse-after --engines bing
export LURK_NO_FASTPARSE=1   # disable auto prompt
```

---

## → 20-module pipeline

```bash
lurk -t TARGET --pipeline -v
lurk -t TARGET --pipeline --phase discovery
lurk -t TARGET --pipeline --phase enrichment
lurk -t TARGET --pipeline --phase verification
lurk -t TARGET --pipeline --modules 1,3,15,20 --workdir OUT/lurk-state
lurk -t TARGET --pipeline --max-scrape-queries 60 --engines brave,bing
```

---

## → env / UX toggles - stack with anything

```bash
LURK_VERBOSE=1 lurk -t TARGET -c 3 -v
LURK_PLAIN=1 lurk -t TARGET --dry-run
LURK_LIVE_TUI=1 lurk --preset hosted-docs --global
LURK_TEXTUAL_HOSTED=1 lurk --preset pastebin --global -v
LURK_PLAYWRIGHT_FALLBACK=1 lurk -t TARGET --engines google
NO_COLOR=1 lurk -t TARGET
```
---

# Lurk →  operator pipelines - combo chains- 

Use only on systems you are authorized to test.

**1. Domain recon → secrets on disk → **

```bash
lurk -t TARGET --strike -c 3 --engines brave,bing -o OUT/lurk.json -v
lurk --preset env -t TARGET --engines all -o OUT/env.json
```

**2. Global wallet surface - Lurk + wallet harvest - Paydirt**

```bash
lurk --preset wallet --global --engines brave,duckduckgo,bing --max-queries 150 -o OUT/wlurk.json -v
export LURK_WALLET_VERIFY=1
lurk --preset crypto-wallet --global --all-links -o OUT/wdat.json
```

**3. Master GHDB keyword + Pastebin/Git dorks → parse pastes for keys**

```bash
lurk -k -t "sk-proj" --master-corpus --global --master-categories config_secrets,paste_collab -o OUT/keysurf.json
lurk --preset pastebin --global --all-links -v -o OUT/paste.json
```

**4. WordPress / DB exposure → FastParse → strike on findings**

```bash
lurk --preset wp-db -t TARGET --fastparse-after --engines bing -o OUT/wpdb.json
lurk --preset wordpress -t TARGET -c 8 --max-queries 100 -v
lurk -t https://TARGET --strike --strike-workers 32
```

**5. Hosted docs / leaks intel**

```bash
lurk --preset wikileaks --global -v -o OUT/wl.json
lurk --preset hosted-docs --global --textual-hosted -v
lurk -k --keyword-pack hosted_documents --global --all-links
```

**6. Full org cap - Jarvis-style**

```bash
# equivalent manual:
lurk -t TARGET --pipeline --phase discovery
lurk -k -t TARGET --master-corpus --site TARGET --max-queries 80
```

**7. Target web app API map + domain-tied GitHub**

```bash
lurk --preset api -t TARGET -c 2 --engines all
lurk -t TARGET -http --http-max-pages 300
lurk --preset git -t YOURDOMAIN --global --max-queries 40
```

---

## Quick “max volume” one-liners 

| Goal | Command |
|------|---------|
| GHDB + keyword, web-wide | `lurk -k -t KW --master-corpus --global --all-links --engines brave,duckduckgo,bing --max-queries 200 -v -o OUT.json` |
| WikiLeaks preset | `lurk --preset wikileaks --global --all-links -v` |
| Wallet SERP + verify | `LURK_WALLET_VERIFY=1 lurk --preset wallet --global --max-queries 120 -v` |
| Omega domain battery | `lurk --preset omega -t TARGET --engines all --max-queries 100 -v` |

---


