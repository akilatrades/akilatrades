# Akila Juan

**Quantitative research · trading · sports analytics · Houston, TX**

I'm a quantitative researcher with a year and a half of petrochemical industry research and hands-on work building pricing models, automated trading systems and risk models in Python and SQL. Most of my time now goes into sports and prediction markets: pricing player props and crypto contracts, running trading systems with real money under hard risk limits, and finding out whether a backtested edge survives real fills. I also build projects on energy and physical commodity markets.

The way I work is the same in every project here: ask one clear question, build the simplest model that can answer it, test it only on data it has never seen, and report the result honestly, even when the answer is "there's no edge."

## What I'm working on now

**[Sports market maker](https://github.com/akilatrades/sports-market-maker):** a market-making strategy for Kalshi's sports markets, built from my NBA and NFL player-prop models. In a replay of the 2025–26 season, resting "no" orders against retail "yes" buyers made 2.9¢ a contract (t = 6.1) with the model used only to skip bad lines, while buying the model's picks at the ask lost 0.9¢. I took it live with real money under small fixed limits from October to the end of November 2026: three bots, about 1,750 contracts in the first month, **+$3.04 after fees, statistically zero**. The most useful finding was the gap: on live NBA fills, "no" won 4.3 percentage points less often than the replay assumed, a gap larger than the whole simulated edge. I stopped the bots on 30 November and wrote down why.

**Now:** a stricter research process in private repositories. Every rule is written down before it is run, scored out of sample on markouts (how the price moves after a fill), and counted toward one Holm-adjusted family of tests (48 so far). It covers every Kalshi category, Fed decision markets against Polymarket, Polymarket US and Kalshi 15-minute crypto against Coinbase, weather, and a machine-learning pilot for passive orders. Two cells passed a first screen on paper and one survived the follow-up checks; it now needs real order-book data to pass a queue test. Nothing has passed a forward test yet, and I don't trade a rule until one does.

## Projects

### Sports pricing and probability

| Project | The question | What I found |
|---|---|---|
| [Sports market maker](https://github.com/akilatrades/sports-market-maker) | Where is the edge in Kalshi's sports markets, and for whom? | Not in forecasting: model picks lost 0.9¢/contract at the ask. In liquidity provision: resting "no" orders made 2.9¢/contract in replay (t = 6.1). Live for six weeks with real money: about break-even, and live fills were 4.3 points worse than the replay; stopped and documented |
| [Prop-ladder arbitrage screen](https://github.com/akilatrades/prediction-market-arbitrage-research) | Do Kalshi's player-stat thresholds ever price inconsistently enough to lock in a profit? | 597,797 price pairs, 7 gross inversions, none positive after fees at one contract; no arbitrage to fund |
| [NBA prop model](https://github.com/akilatrades/sports-market-maker/blob/main/docs/nba-model.md) | Can a model price NBA player props well? | Calibrated within half a point on a holdout season. Its repository became the project above (renamed); the model lives there as `markets/nba` |
| [NFL prop model](https://github.com/akilatrades/sports-market-maker/blob/main/docs/nfl-model.md) | Can a transparent model price NFL player props well? | Calibrated within ~1 point over 125,803 walk-forward predictions. Merged into the project above as `markets/nfl`; the original repository, [nfl-parlay-model](https://github.com/akilatrades/nfl-parlay-model), is archived |
| [Same-game parlay pricing](https://github.com/akilatrades/nfl-sgp-correlation) | How wrong is a parlay priced as if its legs were independent? | A QB's yards over and his top receiver's yards over hit together 1.33x as often as independence implies (fair +265, not +385); the correction held on seasons it hadn't seen |
| [NFL projection analysis](https://github.com/akilatrades/nfl-dfs-projection-analysis) | How do my weekly projections hold up against real results? | Monte Carlo lineup simulations, with pre-game inputs saved and reviewed against the results |
| [Apex Legends esports model](https://github.com/akilatrades/apex-algs-model) | Can team strength in a 20-team battle royale be rated from finishing orders? | Plackett-Luce ratings with regional shrinkage over 665 validated pro games, a championship simulator checked against closed-form answers, and each model extension kept only if it improved held-out games |

### Trading, risk and statistics

| Project | The question | What I found |
|---|---|---|
| [Risk forecast backtest](https://github.com/akilatrades/energy-commodity-var-engine) | Do daily 99% risk forecasts for a refiner's hedge book hold up? | Volatility scaling cut misses from 2.16% to 1.43% over 1,894 forecasts and passed the coverage test, but failed the independence test; I report both |
| [Refining margin signal test](https://github.com/akilatrades/energy-commodity-var-engine/tree/main/projects/refining-margin) | Does the 3-2-1 crack spread mean-revert day to day? | No usable edge (51.7% hit rate, p = 0.68); contract rolls and a one-day look-ahead error would each have faked one |
| [WTI producer hedge simulator](https://github.com/akilatrades/wti-producer-hedge-simulator) | How much revenue risk does a hedge remove, and what's left? | A full futures hedge cut revenue-surprise variance by about 96%; compares swaps and collars priced with Black-76 |

### Physical commodity markets

| Project | The question | What I found |
|---|---|---|
| [Physical crude book](https://github.com/akilatrades/commodity-decision-intelligence/tree/main/projects/physical-crude-book) | Can SQL handle a desk's month-end on a synthetic crude book? | Deal pricing, delivery checks, invoice reconciliation, positions and P&L; caught every planted error |
| [Crude export arb](https://github.com/akilatrades/wti-producer-hedge-simulator/tree/main/projects/crude-export-arb) | When does Brent pay for shipping Cushing crude to Europe? | Open in 44 of 129 months under base costs |
| [Crude storage carry](https://github.com/akilatrades/wti-producer-hedge-simulator/tree/main/projects/crude-storage-carry) | When does contango pay for storage? | Only 12 of 59 contango months covered the assumed carrying costs; also built in SQL |
| [Petchem feedstock and PE margins](https://github.com/akilatrades/commodity-decision-intelligence/tree/main/projects/petchem-feedstock) | What does a feedstock hedge actually protect? | It can work exactly as designed while the polyethylene margin still falls |

## Professional experience

- **Quantitative Researcher, Sports Analytics and Trading, independent (Oct 2026 – present).** Built and ran three automated trading systems on Kalshi from a Linux cloud server: 85,000+ reconciled orders under account-wide loss limits, a kill switch and 1,000+ automated tests. When live fills broke even against a replayed edge, traced the gap to queue position and adverse selection using 10-level order-book data, then moved every new idea to pre-registered pass bars, walk-forward holdouts and Holm correction.
- **Research Analyst, Phillip Townsend Associates, Houston (Apr 2025 – Oct 2026).** Benchmarked polyolefins (polyethylene, polypropylene) plant costs and operating performance against industry peers, and presented findings to client leadership after validating and reconciling large client datasets.
- **B.S. Computer Information Systems, Data Science,** University of Houston–Victoria (Dean's List, 2024).

## Tools

- **Quant methods:** calibration (Brier score, log loss), Poisson models, digital options, VaR and expected shortfall, Monte Carlo, walk-forward backtesting and pre-registration, game-clustered intervals and Holm correction.
- **Markets:** order books and market microstructure (markouts, adverse selection, queue position), prediction markets, sportsbook odds, energy futures (CL, RB, HO).
- **Programming:** Python (pandas, NumPy, SciPy, statsmodels, scikit-learn), SQL, Git, GitHub Actions, Linux, APIs.

## What I'm looking for

Quantitative research, trading and sports analytics roles, especially in sports and prediction markets. I'm also interested in commodity trading roles, and I build projects for that side of the market too: the physical crude book, export arb, storage carry and petchem work above. I'm based in Houston. The best way to reach me is [LinkedIn](https://www.linkedin.com/in/akilajuan).

Public portfolio work uses public or clearly synthetic data; it doesn't include any employer or client information. Outside work, I train and compete in Muay Thai.

## AI use

I used AI tools to help write code and documentation and to review my work. I reviewed the analytical assumptions, methods and results and remain responsible for the claims made in these projects.
