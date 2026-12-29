# PropMonte — Open NBA & MLB 10,000-Draw Monte Carlo Calibration & Correlation Benchmarks

> Live interactive 10,000-draw player probability sliders & 2–6 pick same-game correlation terminal: **[https://propmonte.com](https://propmonte.com)**  
> Daily NBA Edge Board: **[propmonte.com/nba](https://propmonte.com/nba)** · MLB Statcast Engine: **[propmonte.com/mlb](https://propmonte.com/mlb)**

## Why Monte Carlo Joint Game-Script Simulation Beats Last-10 Box-Score Charts

Standard sports prop tools display backward-looking Last-10 hit rates that ignore:
1. **Late-scratch & injury usage-shift reallocation** (when a high-usage ball-handler is ruled OUT, teammate minutes & shot share shift nonlinearly);
2. **Same-game joint correlation** (teammate points + assists, opposing starters in overtime/blowout game scripts, starting pitcher strikeouts vs opposing lineup contact profiles);
3. **Statcast pitch-physics, ballpark wind carry & home-plate umpire strike-zone profiles** in MLB.

PropMonte runs **10,000 conditional Monte Carlo draws per matchup** and **20,000 joint correlation draws** for 2–6 pick same-game combinations, publishing SHA-256 pre-tip timestamps and grading settled slates publicly.

## Publicly Audited NBA Out-of-Sample Recaps

| Slate Date (ET) | Settled Active Players | High-Conviction Hits | High-Conviction Accuracy | DNP Voids |
| :--- | ---: | ---: | ---: | ---: |
| [2026-12-27](https://propmonte.com/nba/recap/2026-12-27) | 219 | 107/164 | **65.2%** | 16 |
| [2026-12-26](https://propmonte.com/nba/recap/2026-12-26) | 152 | 76/109 | **69.7%** | 18 |
| [2026-12-25](https://propmonte.com/nba/recap/2026-12-25) | 37 | 19/28 | **67.9%** | 3 |
| [2026-12-23](https://propmonte.com/nba/recap/2026-12-23) | 266 | 132/198 | **66.7%** | 9 |
| [2026-12-22](https://propmonte.com/nba/recap/2026-12-22) | 51 | 20/37 | **54.0%** | 2 |
| [2026-12-21](https://propmonte.com/nba/recap/2026-12-21) | 174 | 93/129 | **72.1%** | 6 |
| [2026-12-20](https://propmonte.com/nba/recap/2026-12-20) | 173 | 86/120 | **71.7%** | 5 |

Full machine-readable summary: [`data/nba_verified_recap_summary.json`](data/nba_verified_recap_summary.json).

## Live Interactive Research Surfaces

- 🏀 **NBA 10,000-Sim Board & Half-Point Sliders**: [https://propmonte.com/nba](https://propmonte.com/nba)
- ⚾ **MLB Statcast Pitch-Physics & Weather Board**: [https://propmonte.com/mlb](https://propmonte.com/mlb)
- ⚡ **NBA 2–6 Pick Same-Game Correlation Simulator**: [https://propmonte.com/nba/tools/parlay-simulator](https://propmonte.com/nba/tools/parlay-simulator)
- ⚡ **MLB 2–6 Pick Same-Game Correlation Simulator**: [https://propmonte.com/mlb/tools/parlay-simulator](https://propmonte.com/mlb/tools/parlay-simulator)
- ✅ **Public SHA-256 Verified Calibration Scorecards**: [https://propmonte.com/nba/recap](https://propmonte.com/nba/recap) · [https://propmonte.com/mlb/recap](https://propmonte.com/mlb/recap)
- 🤖 **Machine-Readable Discovery**: [`https://propmonte.com/llms.txt`](https://propmonte.com/llms.txt) · [`https://propmonte.com/rss.xml`](https://propmonte.com/rss.xml)

## Sister Quantitative Sports Research Portals

- **TrackQuant Global (AU / JP / FR Horse Racing)**: [https://trackquant.win](https://trackquant.win) ([Multi-Market Benchmark Hub](https://github.com/lrw98/trackquant-open-sports-benchmarks))
- **TrackQuant UK & Ireland**: [https://trackquant.co.uk](https://trackquant.co.uk) ([60-Day OOS Calibration Sample](https://github.com/lrw98/uk-racing-oos-calibration-sample))
- **TrackData HK (Hong Kong 10-Season Track & Draw Bias)**: [https://trackdatahk.com](https://trackdatahk.com) ([Open 10-Season Draw Bias CSV](https://github.com/lrw98/hk-racing-10season-track-draw-bias))

## Statutory Notice & Non-Affiliation (United States)

- **18+ / 21+ Only** (where required by state or local law).
- PropMonte is an independent sports statistics and Monte Carlo probability simulation research software platform. It is **not** a sportsbook, accepts zero wagers, carries zero sportsbook affiliate links, and makes zero guarantees of financial return.
- Not affiliated with, endorsed by, or sponsored by the NBA, NBPA, MLB, MLBPA, or ESPN.
- Problem Gambling Helpline: **1-800-GAMBLER** (National Council on Problem Gambling).

## Public Mirrors & Write-ups

- **Kaggle Dataset (CC BY 4.0)**: https://www.kaggle.com/datasets/rongweiliang/nba-and-mlb-10k-monte-carlo-prop-benchmarks
- **Hashnode Technical Article**: https://trackquant.hashnode.dev/why-90-of-sports-betting-models-fail-out-of-sample-lessons-from-150-000-calibrated-horse-races
