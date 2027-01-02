# necrometer-dev

**High-Availability Agent Knowledge APIs.** — Private Beta.

`necrometer.dev` runs stateless, permissively licensed (**Apache-2.0 / MIT**) financial and market intelligence containers active-active across multi-node private cloud infrastructure (zero database split-brain, automatic failover):

- **SEC EDGAR** (`MIT`) — Public-domain 10-K, 10-Q, 8-K, Form 4, 13F, and XBRL filings as JSON & Markdown
- **OpenBB API** (`Apache-2.0`) — Stateless FastAPI equity fundamentals, macro, fixed-income, and BYOK market data
- **US Macro & Rates** (`MIT`) — FRED series, US Treasury yield curves, BLS releases, and CFTC Commitments of Traders
- **STOCK Act Disclosures** (`MIT`) — Structured JSON parsed from US House Clerk and Senate Periodic Transaction Reports
- **Doc & Web Reader** (`MIT · Apache-2.0`) — CPU-only MarkItDown + Trafilatura extraction to clean LLM Markdown
- **Quant Signals & GDELT** (`MIT · Apache-2.0`) — Stateless TA/QuantStats indicators and public-domain GDELT news tone

## Active Repositories

| Repository | Purpose |
|:---|:---|
| [**`necrometer-dev.github.io`**](https://github.com/necrometer-dev/necrometer-dev.github.io) | Public landing page and private beta request portal served at [necrometer.dev](https://necrometer.dev). |

## Archived

The following repositories belong to the previous GitHub activity badge project and are archived for reference:

- [`necrometer`](https://github.com/necrometer-dev/necrometer) — former Rust CLI / WASM badge engine
- [`necrometer-action`](https://github.com/necrometer-dev/necrometer-action) — former GitHub Action for automated SVG badge updates
