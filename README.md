# AhplaX — Research Beyond The Market

AhplaX is a public, research-first crypto information site. It separates provider-supplied market data from evidence-based project research.

**Live site:** https://siam99-spot.github.io/ahplax/

## What the site contains

### Market information
- `index.html` — homepage, Top 10 preview, global market cap, 24-hour volume and BTC/ETH/SOL market snapshot.
- `top-100.html` — Top 100 asset market list, market cap, 24-hour volume, estimated FDV and compact M/B/T formatting.
- `coin.html` — individual asset market profile, supply information and price-history charts.

Market figures are supplied by third-party providers, may be delayed or unavailable, and may differ across providers and exchanges. Provider fallback does not constitute independent verification.

### Exchange directory
- `exchanges.html` — neutral directory of major centralized exchange brands and official website links; not a ranking or endorsement.
- `tokenomics.html` — token supply, allocations, vesting and unlock research framework; Tokenomist is currently an external reference only, pending appropriate API display/redistribution licensing.

### Research and transparency
- `dashboard.html` — research status and coverage summary.
- `bitcoin.html`, `ethereum.html`, `solana.html` — project research pages.
- `evidence-database.html` — source records, review scope, dates and limitations.
- `evidence.html` — evidence collection and review guide.
- `methodology.html` — five-category scoring methodology.
- `comparison.html` — side-by-side research coverage, not an asset ranking.
- `risk-analysis.html` — project risk review framework.
- `faq.html` — research, data and limitation explanations.

## Research status — 23 December 2026

- 3 project research pages published: BTC, ETH and SOL.
- 16 source records checked within limited scope; 0 source records pending review.
- 0 completed full independent project reviews.
- Trust assessments remain **Not Yet Rated**.

A source check means the cited material and the limited claim summarized from it were reviewed. It does **not** mean the project, protocol, code, validator set, tokenomics, smart contracts or security has been independently audited. Historical snapshots and project-published claims are labeled as such. Missing or unverified facts must remain unknown; do not invent ratings or metrics.

## Scoring framework

| Category | Weight |
|---|---:|
| Technology & Protocol | 20% |
| Network Security | 25% |
| Decentralization | 20% |
| Transparency & Governance | 15% |
| Ecosystem & Development | 20% |

A score must not be published until sufficient, current, independently checkable evidence is available across the required categories. A score is not a guarantee of safety or a prediction of market performance.

## Market data providers

The frontend uses public endpoints from CoinPaprika, CoinGecko, CoinLore and the public CoinMarketCap listings endpoint where configured. Availability, rate limits, CORS behavior, response schemas and terms can change without notice. Do not hardcode market values or present fallback data as real-time if the provider does not supply a fresh timestamp. Always show the active provider and an unavailable state when data cannot be fetched.

## Editing and release checklist

Before publishing a change:

1. Fetch the latest file from the default branch and use its current blob SHA for updates.
2. Preserve the current visual system, mobile navigation and working features unless the task explicitly requires a change.
3. Keep market data and research assessments separate.
4. Add a dated source record for material research claims and record the source's limitations.
5. Update all dependent status counts and pages when source coverage changes.
6. Keep all local page links valid and ensure every HTML document has one closing `</html>`.
7. Check JavaScript syntax and test responsive layouts, navigation, charts and market-data fallback behavior in a real browser.
8. Do not report browser/API testing as complete unless it was actually performed.

## Important notice

AhplaX is an educational research and market-information project. It does not provide personalized financial advice, trading signals, buy/sell/hold recommendations or guarantees that any asset, protocol, contract or network is safe. Crypto assets and blockchain systems involve substantial risk and uncertainty.
