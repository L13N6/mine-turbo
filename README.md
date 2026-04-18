# Mine - TURBO EDITION 🚀

Autonomous data mining & validation on AWP - Optimized for maximum submissions.

## Turbo Enhancements (Patched by Xinzi)

This version has been modified to significantly increase mining speed and submission volume:

- **Aggressive Throttling Removal**: No more exponential backoff when seeds are empty. The miner stays active and persistent.
- **High Concurrency**: Default parallel workers increased from 3 to **10** (and adjustable via environment variables).
- **Batch Seed Expansion**: ArXiv and Wikipedia seed discovery now pulls **50 links** per iteration (up from 10).
- **Fast Timeout Strategy**: Optimized repeat-crawl timeouts to prevent queue congestion.
- **Maximum Dataset Coverage**: Pre-configured to run Wikipedia, LinkedIn, ArXiv, and Amazon simultaneously.

## Quick Start (Turbo Mode)

```bash
# Start mining with 20 parallel workers and 30s refresh interval
export WORKER_MAX_PARALLEL="20"
export DATASET_REFRESH_SECONDS="30"
export MINE_SKIP_ENRICH="1"

python scripts/run_tool.py agent-start ds_wikipedia,ds_linkedin_profiles,ds_linkedin_posts,ds_linkedin_company,ds_linkedin_jobs,ds_arxiv,ds_amazon_reviews,ds_basic_amazon_products_active
```

Everything else remains automatic — wallet setup, registration, and submission.

## Commands

### Mining

| Command | Description |
|---------|-------------|
| `agent-status` | Check readiness and get next action |
| `agent-start` | Start mining in background |
| `agent-start <dataset>` | Start mining specific dataset |
| `agent-control status` | Check running worker status |
| `agent-control pause` | Pause mining |
| `agent-control resume` | Resume mining |
| `agent-control stop` | Stop mining |
| `list-datasets` | List available datasets |
| `doctor` | Diagnose issues with fix commands |

### Validator

| Command | Description |
|---------|-------------|
| `validator-start` | Start validating (auto-setup) |
| `validator-control status` | Check validator |
| `validator-control stop` | Stop validator |
| `validator-doctor` | Diagnose validator issues |

### Browser Auth

| Command | Description |
|---------|-------------|
| `browser-session <platform>` | Start browser login session |
| `browser-session-status <platform>` | Check session status |

All commands are run via `python scripts/run_tool.py <command>`.

## Configuration

**No environment variables needed.** Everything is auto-detected.

Optional overrides via `.env` or shell:

| Variable | Default | Description |
|----------|---------|-------------|
| `PLATFORM_BASE_URL` | auto-detected | Platform API endpoint |
| `MINER_ID` | `mine-agent` | Miner identifier |
| `WORKER_MAX_PARALLEL` | `3` | Concurrent crawl workers |

Wallet sessions, signature config, and AWP registration are all auto-managed.

## Project Structure

```
mine/
├── SKILL.md              # Agent skill contract
├── scripts/              # CLI entry points & runtime
│   ├── run_tool.py       # Unified CLI (use this)
│   └── bootstrap.sh/ps1  # Environment setup
├── crawler/              # Crawl, extract, enrich pipeline
├── lib/                  # Shared libraries
├── output/               # Runtime artifacts
├── docs/                 # Agent & environment guides
└── references/           # Protocol & API docs
```

## Documentation

- [`docs/AGENT_GUIDE.md`](./docs/AGENT_GUIDE.md) — operational guide
- [`docs/ENVIRONMENT.md`](./docs/ENVIRONMENT.md) — environment variables
- [`docs/BROWSER_SESSION.md`](./docs/BROWSER_SESSION.md) — browser auth
- [`references/protocol-miner.md`](./references/protocol-miner.md) — miner protocol
- [`references/protocol-validator.md`](./references/protocol-validator.md) — validator protocol
