# Quantitative Finance, Trading, and Machine Learning: Evidence, Architecture, and Frontier AI Through December 2026

All bibliographic, numerical, and citation verification checks ran through December 25, 2026 across 472 registered records (428 analytically cited here after deduplicating alternate editions and formats). Records were verified against live Crossref, OpenAlex, arXiv, SSRN, GitHub, and regulatory metadata, while full-text reading of paywalled PDFs did not run.

## 1. Executive Architecture, Quantitative Foundations, and Econometrics

### 1.1 Executive Verdict, Verification Scope, and Six-Track Curriculum Architecture

Through December 2026, durable quantitative performance still rests on classical mathematics, multiple-testing discipline, cost-aware optimization, and robust tail controls. Unvalidated complexity, zero-cost reinforcement learning (RL) simulations, and standalone closed-weight large language model (LLM) trading claims routinely fail out of sample. Markets are noisy, adversarial, and non-stationary. Crowding, execution drag, and regime shifts erase fragile edges quickly, whereas constrained, variance-reduced approaches endure.

Upstream records (505 rows) map into 472 registered entries (retaining 7 alternate-edition or format pairs) across 38 independent origin clusters to prevent double-counting. Factor-zoo replications confirm 13 global themes under Bayesian shrinkage [419] and reproduce original specifications [124]. Still, multiple-testing hurdles (`t > 3.0`) [283], NYSE value-weighting [417], post-publication decay [418], and trading costs [422], [428] sharply reduce net alpha. Backtest deflation proofs [279], [280], [281] expose selection artifacts from hidden trial counts. Regularized trees extract modest ranking edge [123], [435], whereas complex timing claims weaken under economic restrictions [431], [432], [433].

Frontier AI trading faces acute evaluation failures. A pre-registered audit of 91 LLM trading papers [463] finds 51% deduct zero costs and a 12-month median window. Worse, 98% of unknown-cutoff studies fail lookahead controls, leaving only 5 passing basic checks. **Kim, Muhn, and Nikolaev (2024) [389] is withdrawn** after replication inconsistencies and cannot support positive LLM alpha. Blinded benchmarks KTD-FIN [464] and StockBench [465] find negative selection alpha and underperformance against buy-and-hold.

Major 2026 regulatory resets reshape deployment. On April 17, 2026, Federal Reserve SR 26-2 [409] and OCC Bulletin 2026-13 [410] replaced 2011 guidance, carving generative and agentic AI into separate enterprise programs. On December 18, 2026, SEC Release No. 34-107265 [237] rescinded Regulation NMS Rules 611 and 610(e). Meanwhile, the Financial Stability Board [412], the Bank for International Settlements [414], Dou, Goldstein, and Ji [401], and Colliard, Foucault, and Lovo [470] warn on herding and tacit algorithmic collusion.

Blanket dismissal of machine learning goes too far. Constrained AI adds clear value in document parsing [385], reasoning copilots [392], and impact-aware execution [377]. Under GRADE-CERQual, analytic evidence confidence is high: metadata-level checks pose minor limits, while peer-reviewed journals and regulators align across 38 origin clusters. Separately, the likelihood that unvalidated standalone LLM funds trail liquid benchmarks net of costs is high. Key falsifiers would be sign reversals in full-text audits of the top 25 papers, or 2027 to 2029 dated-cutoff open-weight LLM funds clearing Deflated Sharpe Ratio above 0.95 after factor attribution and square-root impact.

The companion knowledge graph maps 104 nodes (99 core plus 5 optional theory nodes `L0.T1` to `L0.T5`) across 10 layers (`L0` to `L9`). It carries 223 directed edges (121 hard prerequisites, 90 soft prerequisites, and 12 theoretical bridges) totaling 1,682 study hours. Fifteen owned local texts integrate directly, led by *151 Trading Strategies* [321] (`B33`) and foundational references across `L0` (including [4], `B04`), causal inference, ML, graph networks, and RL. Six dependency-closed tracks match reader goals: `full_bottom_up` (99 nodes), `quant_derivatives_risk` (31), `systematic_algo_trading` (52), `ml_ai_quant_alpha` (49), `corporate_fundamental_investing` (36), and `market_microstructure_execution` (30).

Start in six ordered steps:

1. Pick one goal-aligned track instead of jumping directly to `L8` or `L9`.
2. Close core math, probability, and convex optimization prerequisites in `L0`; add `L0.T1` to `L0.T5` only as needed.
3. Build econometric and causal hygiene in `L1` using paired stationarity tests, realized volatility, and staggered difference-in-differences.
4. Anchor valuation, SOFR discounting, factor attribution, and covariance cleaning across `L2` and `L3`.
5. Enforce tail-risk limits, backtest deflation, and market-impact mechanics across `L4` through `L7`.
6. Deploy ML, RL, or LLM components in `L8` and `L9` strictly under 2026 governance controls.

### 1.2 Quantitative Foundations (L0, L0.T1 to T5) and Financial Econometrics (L1)

Before any asset-pricing model, derivatives pricer, or machine learning pipeline is constructed, upstream numerical stability and econometric identification govern whether downstream results reflect economic structure or silent estimation error. The evidence across six origin clusters strongly favors pairing classical convex optimization, variance-reduced simulation, and random-matrix noise filtering with dual unit-root testing, realized-volatility cascades, and modern causal inference. Financial return series routinely violate independent identically distributed Gaussian assumptions through unit roots, volatility clustering, heavy tails, finite-sample eigenvalue noise (`q = N / T`), and non-random policy assignment. When left unchecked, those violations propagate into mispriced payoffs, severely understated portfolio variance, and spurious event-study alpha.

Core mathematical prerequisites in `L0` span multivariable calculus [1], linear algebra [2], mathematical finance modeling [3], and high-dimensional concentration inequalities [4], which bound finite-sample estimation error in sub-Gaussian and heavy-tailed panels. Disciplined convex programming (DCP) [5] supplies the KKT and conic optimization backbone exposed in production through `CVXPY` [6], [7], ensuring global optima for portfolio construction, risk budgeting, and drawdown bounds. On the numerical side, standard Monte Carlo error decays at rate $O(N^{-1/2})$, whereas low-discrepancy Sobol quasi-Monte Carlo sequences [9] approach $O((\log N)^d / N)$ in smooth pricing integrals [10], [11]. Finite-difference parabolic solvers such as Crank-Nicolson [8] achieve second-order accuracy $O(\Delta t^2, \Delta x^2)$, yet discontinuous payoffs at maturity trigger oscillations unless damped by implicit Rannacher starter steps [11].

Optional mathematical deepening (`L0.T1` to `L0.T5`) equips derivatives and spectral specialists with rigorous convergence machinery. Measure theory [19], martingale convergence [20], Brownian stochastic calculus [21], [22], and Malliavin calculus [23], [24] formalize filtrations, Radon-Nikodym changes of measure, and integration-by-parts Greeks that avoid finite-difference noise on digital payoffs. In high dimensions, random matrix theory [25], [26], [27] separates true common risk factors from finite-sample correlation noise via the Marchenko-Pastur bulk bounds:

$$\lambda_{\pm} = (1 \pm \sqrt{q})^2, \quad q = \frac{N}{T}$$

Eigenvalues sitting inside $[\lambda_{-}, \lambda_{+}]$ match uncorrelated noise, while true signal eigenvalues detach above the Baik-Ben Arous-Peche (BBP) phase transition at $1 + \sqrt{q}$ [28]. Consider a concrete diagnostic panel of $N = 500$ daily equities observed across $T = 1{,}000$ trading days ($q = 0.5$). The Marchenko-Pastur noise bulk extends from $\lambda_{-} = (1 - \sqrt{0.5})^2 \approx 0.086$ to $\lambda_{+} = (1 + \sqrt{0.5})^2 \approx 2.914$ [25], [26], [27]. Any uncleaned inverse covariance matrix amplifies noise modes near $0.086$ by more than an order of magnitude, motivating spectral shrinkage before portfolio optimization. Complementary stochastic control [29] and optimal transport methods [30], [31] tighten model-independent exotic bounds, extended in December 2026 by observable-augmented martingale optimal transport [32].

Fundamental and macroeconomic grounding bridges these mathematical tools to market prices. Financial accounting principles [12], FASB and IFRS conceptual frameworks [13], [14], and Form 10-K disclosures [15] define cash-flow reality against which automated extraction is audited. Macroeconomic policy baselines connect the Taylor rule [16] and yield-curve recession indicators [17] to equity discounting; empirical monetary-surprise identification shows that an unanticipated 25 basis point Federal Reserve rate cut lifts broad equity indexes by roughly 1% [18].

In financial econometrics (`L1`), naive ordinary least squares regressions fail whenever levels wander stochastically. Analysts should pair Augmented Dickey-Fuller [33] and Phillips-Perron [34] unit-root tests with the KPSS stationarity test [35]. That dual check separates genuine persistence from low-power ambiguity before fitting ARIMA [36], VAR [37], or modern forecasting models [38]. Conditional variance evolves from ARCH [39] and GARCH [40] through asymmetric EGARCH [41] and GJR-GARCH [42] toward realized volatility [43] and HAR-RV [44], implemented in `arch` [55] and `statsmodels` [56].

Long-run spreads rely on Engle-Granger [45] and Johansen VECM cointegration [46]. Latent regimes and time-varying exposures are tracked via Kalman filtering [47], Hamilton Markov switching [48], and state-space methods [49]. For causal evaluation, synthetic controls [50], regression discontinuity [51], and double machine learning [52], [57] curb selection bias. Callaway-Sant'Anna staggered difference-in-differences [53] further corrects heterogeneous treatment timing, addressing issues raised in a November 2025 event-study critique [54].

Balanced judgment notes clear trade-offs. Optional measure-theoretic deepening (`L0.T1` to `L0.T3`) and computational optimal transport (`L0.T5`) offer diminishing returns to purely fundamental analysts relative to finite-sample statistical hygiene. Furthermore, unit-root and cointegration tests lose power sharply under structural breaks and short windows, making purely statistical pairs relationships fragile [33], [35], [45]. Analytic confidence in this foundational layer is high under CERQual criteria, supported by decades of formal proofs, mature open libraries, and recent 2025 to 2026 extensions [28], [32], [54], with only minor limitations from metadata-level verification. That confidence holds so long as finite-variance moment conditions remain approximately valid; extreme infinite-variance tail regimes or abrupt structural breaks would invalidate stationary asymptotic approximations.

## 2. Corporate Finance, Fixed Income, Asset Pricing, and Portfolio Construction

### 2.1 Corporate Finance, Valuation, Fixed Income, Post-LIBOR SOFR, and Credit/xVA

Classical Modigliani-Miller irrelevance, discounted cash-flow (DCF) valuation, and short-rate models remain essential conceptual anchors. Live desks, however, must layer real-world frictions directly onto them. Taxes, agency conflicts, asymmetric information, non-parallel curve twists, backward-looking overnight accruals, and bilateral counterparty credit risk break idealized pricing identities. Omitting those frictions causes hedging basis errors and unpriced capital charges that can dominate trading profit and loss.

In corporate finance, Modigliani and Miller [60] establish frictionless capital-structure irrelevance. Agency-cost theory [61] and pecking-order asymmetric-information models [62] qualify that baseline to explain observed leverage choices. Valuation translates capital decisions into value creation through returns on invested capital minus weighted average cost of capital (ROIC minus WACC). The 2025 eighth edition of *Valuation* [59] and empirical cost-of-capital datasets [58] anchor that framework.

Fixed income risk moves from Macaulay duration [63] and coupon-curve mechanics [64] to key-rate durations [65] and dynamic Nelson-Siegel models [66] capturing twists and curvature. Equilibrium short-rate models like Vasicek [67] and Cox-Ingersoll-Ross [68] (with Feller condition $2\kappa\theta \ge \sigma^2$) clarify mean reversion, yet cannot match today's exact initial curve. No-arbitrage frameworks close that gap. Ho-Lee [69] and Hull-White [70] fit initial curves exactly via time-dependent drift. Heath-Jarrow-Morton [71] enforces arbitrage-free forward-curve dynamics, while the Brace-Gatarek-Musiela LIBOR Market Model [72] maps discrete forward rates to Black caplet quotes.

Post-LIBOR reforms forced a redesign of rate-derivatives pricing. Unlike forward-looking LIBOR, the Secured Overnight Financing Rate (SOFR) compounds backward in arrears from daily fixings published by the New York Fed near 8:00 a.m. ET [75], [76]. Its index starts at base 1.00000000 on April 2, 2018 [75]. Because overnight realizations stay stochastic inside the accrual period, backward-looking caplets lose deterministic forward payoffs before period end, invalidating naive Black-76 LIBOR formulas. Desks therefore apply the Forward Market Model [74] to model forward-looking and in-arrears term rates consistently. Where illiquid term markets prevent unique replication, August 2026 convex-duality work substitutes optimal hedging bounds for point prices [77].

For interest-rate smiles, SABR [73] improves on static local volatility by generating realistic joint rate-smile movements during delta hedging. Credit pricing combines two paradigms. Structural Merton modeling [78] treats equity as a call option on firm assets. Reduced-form models by Jarrow-Turnbull [79] and Duffie-Singleton [80] discount defaultable cash flows at $r + \lambda L$, linking default intensity $\lambda$ and loss given default $L$. Post-2008 counterparty, funding, and margin adjustments sit inside xVA frameworks [81] and Basel MAR50 capital rules [82], mapping capital $K$ into risk-weighted assets via $\text{RWA} = 12.5 \times K$. Open engines `QuantLib` [84] and `ORE` [85] implement these pipelines, alongside June 2026 path-integral intensity pricing [83].

Key limits qualify these tools. Equilibrium short-rate models misprice initial curves, unshifted lognormal BGM and SABR break under negative rates, and complete-market SOFR pricing fails in sparse liquidity [77]. Under CERQual, analytic confidence is high for canonical corporate finance, duration, HJM, credit, and Basel MAR50, and moderate for 2026 SOFR and intensity preprints [77], [83]. This relies on observable OIS collateral and CDS curves; persistent multi-currency RFR basis dislocations or liquidity freezes would falsify standard curve stripping.

### 2.2 Equilibrium Asset Pricing, the Factor Zoo Replication Crisis, and Bayesian Shrinkage

Empirical cross-sectional asset pricing sits between total irreproducibility and effortless alpha. Many equity anomalies replicate statistically under original equal-weighted designs and consolidate globally into 13 correlated themes under Bayesian hierarchical shrinkage [419]. Yet strict NYSE value-weighting [417], multiple-testing hurdles [283], post-publication decay [418], and trading costs [422], [428] erase much standalone net alpha. Headline disagreements stem mainly from weighting, cost, and aggregation moderators rather than pure irreproducibility.

Equilibrium foundations rest on Markowitz selection [86], [87], Tobin separation [88], and analytical frontiers [89], plus the stochastic discount factor $p = E[mx]$ and Hansen-Jagannathan bounds [101]. Testing confronts the Roll critique [99] and Lo's Sharpe ratio standard errors [91]. Empirical measurement relies on Fama-MacBeth regressions [105], Arbitrage Pricing Theory [106], [107], [108], and the Giglio-Xiu three-pass estimator handling omitted factors [112]. Canonical style premia span profitability [115], value and momentum [116], betting against beta [117], quality minus junk [120], and Instrumented Principal Component Analysis [121].

Competing explanations reconcile once moderators are aligned. Skeptical critiques highlight Harvey, Liu, and Zhu (2016) [283], advocating a multiple-testing hurdle above $t > 3.0$. Similarly, Hou, Xue, and Zhang (2020) [417] test 452 anomalies under NYSE breakpoints and value-weighting. In their sample, 65% fail $t = 1.96$, rising near 82% at stricter hurdles. Blind data mining across roughly 29,000 ratios matches about 50% peer-reviewed decay [429], though extreme predictors clearing $t > 4$ resist pure p-hacking [427].

Two empirical teams refute wholesale dismissal. Chen and Zimmermann (2022) [124] reproduce over 200 published predictors, closely matching original t-statistics under published specifications. Jensen, Kelly, and Pedersen (2023) [419] apply Bayesian shrinkage across 93 countries and recover 13 persistent global themes. Conversely, gross-factor triumphalism collides with decay and costs. McLean and Pontiff (2016) [418] measure 26% out-of-sample decay plus 32% post-publication crowding decay, totaling 58%. Realized-cost studies by Novy-Marx and Velikov [422] and Patton and Weller [428] confirm severe erosion of turnover-heavy anomalies in live funds [426].

Decomposing one anomaly illustrates this reconciliation. An illiquid microcap predictor may clear $t > 2.5$ in equal-weighted original code [124] yet fall below $t = 1.96$ under NYSE value-weighting [417]. Shrinking it inside a Value or Quality theme restores stability [419], while joint cost netting across characteristics preserves more net spread [291]. Analytic confidence under CERQual is high across peer-reviewed datasets spanning 93 countries with zero unexplained inconsistencies once moderators are stated. This assumes CRSP and global libraries reflect tradable prices without severe survivorship or delisting errors. Un-netted live microcap single-factor funds sustaining Sharpe ratios above 0.8 net of costs for ten years would falsify it.

### 2.3 Covariance Cleaning, Hierarchical Risk Parity, and Multi-Period Cost-Aware Optimization

Unconstrained plug-in mean-variance optimization acts as an estimation-error maximizer [90] that routinely loses to naive $1/N$ allocation out of sample [93]. DeMiguel, Garlappi, and Uppal [93] show $1/N$ beats 14 optimizing variants once parameter uncertainty enters [92]. Inverting an ill-conditioned sample covariance matrix magnifies noise along small eigenvalues inside the Marchenko-Pastur bulk, concentrating extreme opposing weights on noisy forecasts. Replacing raw inputs with Bayesian priors, spectral shrinkage, inversion-free hierarchical allocation, and multi-period convex control restores robustness.

Moment shrinkage addresses both expected returns and covariance. Bayes-Stein [128] and Entropy Pooling [132] blend equilibrium priors with investor views smoothly. Ledoit-Wolf linear shrinkage [135], [136] pulls extreme sample eigenvalues toward structured targets. Analytical Hilbert-transform nonlinear shrinkage [139], [140], [141] adjusts eigenvalues individually without rigid parametric targets. Complementary estimators include sparse Graphical Lasso [137], random-matrix rotational invariant estimators [138], and multi-factor risk models such as MSCI Barra [142].

Alternative allocators avoid matrix inversion altogether. Equal Risk Contribution [143] balances marginal variance across assets. Hierarchical Risk Parity (HRP) [146], [147] clusters correlated assets, quasi-diagonalizes covariance, and allocates risk recursively without inversion. Extensions include HERC [148] and Nested Clustered Optimization [149]. Open libraries `PyPortfolioOpt` [150], `Riskfolio-Lib` [151], and `skfolio` [152] provide these estimators alongside CVaR and drawdown objectives in reproducible Python.

Converting signals into live trades links optimization to active management and transaction costs. Under the generalized Fundamental Law [153], [154], realized information ratio satisfies $\text{IR} = \text{TC} \cdot \text{IC} \cdot \sqrt{\text{BR}}$. Here, transfer coefficient $\text{TC}$ measures how faithfully constrained weights capture raw forecasts. Garleanu and Pedersen [155] show optimal trading under quadratic impact moves partially toward the aim portfolio, favoring persistent signals.

Boyd and co-authors generalize this into multi-period convex model predictive control (MPC) [156], implemented in `cvxportfolio` [157], balancing return, risk, and nonlinear trading costs across horizons [158]. Optimizing 10 alphas jointly inside one convex MPC objective cancels opposing buys and sells across sleeves [291]. That internal netting lifts $\text{TC}$ and net IR over trading 10 separate sleeves. Separately, August 2026 Wasserstein distributionally robust optimization scales certified robust portfolios to 1,000 assets [164].

Clear trade-offs remain. Risk parity and HRP ignore expected-return views, risking losses during bond-equity correlation reversals and forfeiting upside when real alpha exists. Nonlinear shrinkage adds less when $T \gg N$ or when low-dimensional factor models explain covariance cleanly [142]. Under CERQual, analytic confidence is high for shrinkage, HRP, and convex MPC, and moderate for the August 2026 DRO preprint [164]. This assumes convex cost terms capture dominant rebalancing drag; persistent live outperformance by unregularized plug-in MVO would falsify it.

## 3. Derivatives, Rough Volatility, and Market Microstructure

### 3.1 Derivatives Foundations, Volatility Surface Calibration, and Deep Hedging

Modern derivatives desks bridge frictionless option theory and frictional markets through a layered stack. They combine arbitrage-free SSVI surfaces, stochastic local volatility (SLV) calibration, and friction-aware Deep Hedging trained on convex risk measures. Risk-neutral pricing anchors valuation, yet static local volatility and discrete delta hedging fail when forward smiles shift, jumps strike, or bid-ask spreads penalize turnover.

The Fundamental Theorem of Asset Pricing grounds this stack. Harrison and Kreps [165], Harrison and Pliska [166], and Delbaen and Schachermayer [167] prove that No Free Lunch with Vanishing Risk holds if and only if an equivalent sigma-martingale measure exists. Under constant volatility, continuous paths, and zero costs, Black and Scholes [171] and Merton [172] yield unique replication prices, detailed for practitioners in Hull [175]. Breeden and Litzenberger [173] recover state-price densities from second strike derivatives of call prices. Carr and Madan [174] accelerate characteristic-function valuation using fast Fourier transforms.

Observed option chains exhibit persistent smiles, skews, and jumps. Parametric extensions capture distinct risks: Merton [181] adds lognormal jumps, Heston [180] models stochastic variance, Bates [182] merges both, and variance-gamma Levy processes [183], [185] introduce pure-jump asymmetry. On the surface side, Dupire's local volatility [176] fits static quotes exactly but flattens forward smiles, distorting path-dependent exotics [177], [179]. Guyon and Henry-Labordere [178] fix this through SLV particle calibration, pairing Heston-like dynamics with exact vanilla marginals. For equities, Gatheral and Jacquier's SSVI parameterization [193] enforces static butterfly and calendar no-arbitrage bounds. Bergomi [194] documents how skew-stickiness ratios govern dynamic delta hedging.

When exotics, xVA, or trading costs break exact replication, hedging becomes stochastic optimal control. Longstaff and Schwartz [195] developed regression Monte Carlo for American exercise, while E, Han, and Jentzen [196] applied neural solvers to high-dimensional PDEs and BSDEs. Buehler et al. [197] train neural hedges directly under transaction costs and convex losses such as CVaR. Open-source libraries `PFHedge` [247] and `QuantLib` [84] support this workflow. Arbitrage-constrained Neural SDEs [198] embed no-arbitrage priors during calibration. Recent preprints apply rough-path signatures [353] to American option pricing [199] and non-Markovian hedging with memory [200].

Consider a standard equity-desk pipeline. Instead of hedging with flat Black-Scholes implied volatility, the desk fits an SSVI surface [193] to remove static butterfly and calendar arbitrage. It then extracts Breeden-Litzenberger densities [173] and passes multi-strike scenarios into `PFHedge` [247] to penalize turnover and tail loss directly.

Sharp caveats remain. A Deep Hedging policy trained on simulated Heston paths smooths in-distribution variance well, yet faces acute convexity losses under unmodeled jumps or liquidity freezes. Cont [450] frames this as Knightian model uncertainty. Analytic confidence is high for FTAP, BSM, FFT, SSVI, and SLV canon, and moderate-to-high for Deep Hedging and 2025 signature preprints [199], [200]. This judgment assumes option chains provide dense arbitrage-free strikes. Sparse illiquid chains that under-determine forward skews, or live P&L showing Deep Hedging lagging friction-adjusted delta-gamma hedges, would overturn it.

### 3.2 Rough Volatility Versus Markovian Multi-Factor Stochastic Volatility

Equity desks do not need truly non-Markovian fractional volatility to price and hedge liquid index options reliably. High-frequency estimators detect genuine short-memory signatures that resist pure artifact explanations. However, pure one-factor rough volatility struggles with short-dated skew departures from single power laws and joint SPX-VIX symmetry. Low-dimensional Markovian multi-factor and exponential-sum approximations currently provide the strongest practical compromise across fit, speed, and hedging tractability.

Gatheral, Jaisson, and Rosenbaum [186] launched the rough-volatility thesis. They found that log realized-volatility increments scale like fractional Brownian motion with Hurst exponent `H ~ 0.1`, well below Brownian `H = 0.5`. Bayer, Friz, and Gatheral [187] built the rough Bergomi (`rBergomi`) model, available via open-source code [248], to reproduce steep short-dated ATM skew parsimoniously. El Euch and Rosenbaum [188] derived a fractional Riccati characteristic function for rough Heston, keeping semi-analytic pricing links despite losing the Markov property.

Formal and desk-level critiques challenged claims of ontological roughness. Cont and Das [439] proved that normalized `p`-th variation estimators applied to realized-volatility proxies yield apparent `H < 0.5` even on smooth Brownian volatility (`H = 0.5`). Empirically, Guyon and El Amrani [441] showed across SPX, SX5E, and DAX that ATM skews break from a single power law at short maturities. Romer [440] tested joint SPX and VIX surfaces, showing that one-factor rough Bergomi and rough Heston misfit SPX smile symmetry. Classical two-factor Ornstein-Uhlenbeck volatility matched joint SPX-VIX dynamics more accurately.

Still, dismissing roughness entirely as noise goes too far. Fukasawa, Takabatake, and Westphal [442] built a quasi-likelihood estimator correcting for microstructure noise and discretization bias, yet still estimated `H < 0.5`. Short-memory roughness therefore persists beyond naive sampling errors. Bridging both camps, Abi Jaber and El Euch [189] approximated rough kernels via sums of exponentials to form lifted Markovian Heston systems. Abi Jaber and Li [191] then compared rough, path-dependent, and Markovian specifications directly. They confirmed that low-dimensional Markovian approximations match or beat rough fits with far lower computational cost.

| Modeling Family | Desk Fit & Speed | Key Limitation |
| :--- | :--- | :--- |
| One-factor rough (`rBergomi`, rHeston) [187], [188] | Steep short-dated skew with few parameters | Fractional MC cost; SPX-VIX symmetry misfits [440] |
| Multi-factor Markovian / lifted [189], [191], [440] | Joint SPX-VIX fit with PDE/Riccati speed | More parameters than one-factor power laws |
| Neural surrogates [190], [192] | Cuts calibration from minutes to milliseconds | Vulnerable to offline distribution shift |

Comparing one-factor `rBergomi` against a two-factor Markovian OU or lifted-Heston model across one-week to three-year SPX-VIX surfaces clarifies the desk choice. The Markovian model captures near-term skew curvature and VIX smiles without fractional path simulation. Neural surrogates [190], [192] accelerate rough calibration, yet only stay reliable inside their training grids. Analytic confidence in practical Markovian sufficiency is moderate: SPX-VIX adequacy is high, yet [439] and [442] remain unresolved on latent roughness. If signature hedging [200] removes non-Markovian computational costs and live cliquets expose P&L leaks fixed only by `H ~ 0.1` kernels, rough models would regain favor.

### 3.3 Microstructure, Square-Root Impact, Execution, Reg NMS, and DeFi LVR/MEV

Across centralized limit order books (LOBs) and decentralized automated market makers (AMMs), passive liquidity providers write free short-dated options to faster informed counterparties. In equities, this adverse-selection tax takes the form of latency races. On-chain, it appears as Loss-Versus-Rebalancing (LVR) and Maximal Extractable Value (MEV). Large institutional metaorders also incur universal concave square-root impact. Critically, the December 18, 2026 rescission of SEC Regulation NMS Rules 611 and 610(e) [237] invalidates pre-2026 U.S. equity routing simulators until re-validated.

Classical theory formalizes information leakage in resting quotes. Roll [209] inferred effective spreads from return autocovariance, Kyle [210] linked linear price impact (`lambda`) to informed flow, and Glosten and Milgrom [211] priced spreads for adverse selection. Empirically, Hasbrouck's information share [212] tracks cross-venue price discovery. Amihud [213] measures illiquidity, while Easley, Lopez de Prado, and O'Hara [215] flag flow toxicity with VPIN alongside broader microstructure texts [214]. At message level, queueing models [201], [202] and Hawkes processes [204] capture order arrival clustering. Cont, Kukanov, and Stoikov [203] link short-horizon price moves linearly to Order Flow Imbalance (OFI), surveyed in Bouchaud et al. [205].

Linear OFI breaks down for multi-trade institutional metaorders, which move prices concavely as roughly the square root of executed volume. Gatheral [216] imposed no-dynamic-arbitrage bounds on impact decay. Obizhaeva and Wang [218] modeled transient latent order-book resilience. Physics-based models [217], [219] predict concave scaling, corroborated by Tokyo Stock Exchange surveys establishing universal square-root impact [220] and a mechanical "double" square-root law [221]. Recent preprints [222], [223] still debate mechanical depletion versus information-neutral whitening explanations.

Execution models turn these frictions into stochastic control. Building on Ho and Stoll [224], Avellaneda and Stoikov [225] solved inventory-averse quoting, and Gueant, Lehalle, and Fernandez-Tapia [226] derived closed-form ODE approximations. For execution, Bertsimas and Lo [227], Almgren and Chriss [228], and Alfonsi, Fruth, and Schied [229] trace the implementation-shortfall frontier. Cartea, Jaimungal, and Penalva [230] and Lehalle and Laruelle [231] synthesize these frameworks. Teams test queue-aware policies inside event-driven simulators such as `hftbacktest` [249].

Market design dictates who captures adverse-selection rents. High-frequency market makers narrow spreads [232], yet continuous time priority fuels arms races that frequent batch auctions could eliminate [233]. Using UK FCA data, Aquilina, Budish, and O'Neill [234] measured modal 5 to 10 microsecond races across roughly 20% of FTSE 100 volume, imposing a ~0.42 bps tax (~USD 5B/yr globally). U.S. equity rules moved from the 2005 Regulation NMS baseline [235] through the 2024 sub-penny rule (Release No. 34-101070) [236] to a structural break. On December 18, 2026, SEC Release No. 34-107265 [237] rescinded Rules 611 (trade-through protection) and 610(e) (locked/crossed books) while keeping automated NBBO definitions. Pre-2026 U.S. routing and fill-probability simulations therefore require post-adoption re-validation.

DeFi AMMs reproduce identical economics on discrete blocks. Constant-function market makers [238] evolved across Uniswap v2 [240], concentrated-liquidity v3 [241], and hook-based v4 [244], while Daian et al. [239] documented MEV frontrunning. Milionis et al. [242], [243] formalize stale-quote bleed as LVR, scaling with variance and block time. The gap is stark: FTSE 100 liquidity paid ~0.42 bps in latency sniping [234]. Meanwhile, Uniswap v3 providers ended net negative versus holding after fees [457], amid MEV extraction [458] and block-builder concentration where 2 to 3 builders produce roughly 85% to 90% of Ethereum blocks [459]. Deterministic block times [245] and dynamic v4 fees [246] curb LVR but do not erase it.

Analytic confidence is high for adverse selection, square-root impact, Almgren-Chriss, and LVR/MEV theory across U.S., UK, Japanese, and Ethereum datasets. Confidence is moderate for post-December 2026 U.S. routing because Release No. 34-107265 [237] lacks live post-adoption telemetry. This view assumes locally linear latent book depth; post-2027 structural breaks in spreads, quote-to-trade ratios, or square-root scaling after Rule 611 rescission would overturn it.

## 4. Risk Management, Backtesting Rigor, and Systematic Trading

### 4.1 Coherent Risk, EVT, Copulas, Kelly Sizing, and Crisis Post-Mortems

Institutional risk frameworks shifted from Value-at-Risk (VaR), Pearson correlation, and Gaussian copulas toward Expected Shortfall (ES), Extreme Value Theory (EVT), vine copulas, reverse stress testing, and fractional Kelly sizing. The reason is structural. Historical crises stem from endogenous leverage-margin feedback and simultaneous tail dependence, not calm-period estimation drift. VaR and linear correlation look precise during low volatility, then fail exactly when funding squeezes bind.

Artzner et al. [251] defined coherent risk axioms, proving that VaR violates subadditivity and ignores tail severity past its threshold. Rockafellar and Uryasev [252], [253] turned Conditional Value-at-Risk (CVaR, equivalent to ES on continuous losses [254]) into a convex linear program. ES lacked standalone elicitability until Fissler and Ziegel [255] proved `(VaR, ES)` is jointly elicitable for valid backtesting. Following these results, Basel FRTB (`d457`) [256] moved market-risk capital from 99% VaR to 97.5% ES, complementing standard quantitative risk texts [257].

Tail modeling demands non-Gaussian dependence tools. Embrechts, McNeil, and Straumann [449] showed Pearson correlation fails on heavy tails and hides asymptotic clustering. Pickands [258] and Embrechts, Kluppelberg, and Mikosch [259] grounded peaks-over-threshold modeling in Generalized Pareto Distributions (GPD). Nelsen [260] and Aas et al. [263] developed asymmetric vine copulas. Systemically, CoVaR [264] and Systemic Expected Shortfall [265] measure cross-institution spillovers missed by standalone bank VaR.

Endogenous liquidity risk magnifies moderate shocks into forced liquidations. Brunnermeier and Pedersen [266] modeled margin and loss spirals where falling prices widen haircuts, compelling further fire sales. Acerbi and Scandolo [267] embedded nonlinear liquidation costs into coherent risk measures. Official stress frameworks pair forward shocks with empirical-likelihood reverse stress testing [268], aligned with BCBS `d450` [269] and Federal Reserve CCAR/DFAST reviews [270]. For sizing, Kelly's log-growth criterion [271], adapted to markets by Thorp [272] and MacLean, Thorp, and Ziemba [273], assumes known true parameters. Parameter uncertainty makes full Kelly ruinous live, favoring fractional Kelly, drawdown caps [274], and linear-programmed Conditional Drawdown-at-Risk (CDaR) [275].

Five crises from 1998 to 2018 share this anatomy. Long-Term Capital Management [443], [444] held over USD 125 billion of debt on USD 4.8 billion of equity (above USD 1 trillion notional) before Russia's 1998 default triggered correlated margin calls. In 2008, Li's Gaussian copula [261] imposed zero tail dependence on senior mortgages, mispricing joint defaults [262], [445], [446], while Danielsson [448] critiqued endogenous VaR amplification. The May 6, 2010 Flash Crash [451], [452] and ETF dislocations [456] exposed millisecond liquidity evaporation. On February 5, 2018 ("Volmageddon") [454], [455], mechanical rebalancing in inverse-volatility products like XIV amplified a violent VIX spike. Pairing LTCM (1998) and Volmageddon (2018) reveals the common mechanism: calm-period variance estimates invited oversized leverage until an exogenous shock forced deleveraging and flipped correlations overnight.

ES carries real costs. Tail averages require more extreme data, need joint `(VaR, ES)` backtesting [255], and conservative stress caps or tiny Kelly fractions sacrifice expansion-era capital efficiency. Still, analytic confidence is high, backed by formal axioms, BCBS/Federal Reserve standards, and five coherent crisis post-mortems. This finding assumes heavy-tailed dynamics and leverage feedback drive losses. Multi-crisis evidence showing Gaussian VaR caps beating ES, EVT, and fractional Kelly without hidden short-option tails would refute it.

### 4.2 Backtesting Rigor, Multiple Testing, CPCV/PBO/DSR, and Crowding

Unlogged parameter searches, overlapping labels, and strategy crowding inflate backtested Sharpe ratios dramatically. Naive hold-out splits fail to separate genuine edge from selection luck. Sound validation demands pre-logged trial counts, bootstrap reality checks, Combinatorial Purged Cross-Validation (CPCV) with Probability of Backtest Overfitting (PBO), Deflated Sharpe Ratio (DSR) adjustments, and live crowding monitors. Even those hurdles now face automated gaming when LLM search loops optimize directly against static deflation bars.

Econometric reality checks form the first barrier. White [276], Hansen's SPA test [277], and Romano and Wolf's stepwise procedure [278] control data-snooping across candidate rules via stationary bootstraps. Extending Harvey, Liu, and Zhu's `t > 3.0` hurdle [283] and Sharpe haircuts [282], Bailey and Lopez de Prado's DSR [279] adjusts Sharpe ratios for skewness, kurtosis, sample length, and independent trial count `N`. Expected maximum noise Sharpe rises roughly with the square root of `ln(N)`. Their Minimum Backtest Length (MinBTL) theorem [280] shows how quickly short histories overfit even modest searches.

Serial correlation and overlapping horizons break standard `k`-fold cross-validation. Lopez de Prado [284], [438] showed that random splits leak future labels while single walk-forwards inspect just one historical path. CPCV purges overlapping training observations around test windows, applies post-test embargoes, and constructs distributions of out-of-sample paths. Combinatorially Symmetric Cross-Validation (CSCV) then estimates PBO [281]: the probability that the top in-sample rule falls below median out of sample. Arnott, Harvey, and Markowitz [420] codify these rules into an ML backtest protocol stressing economic priors, costs, and full trial disclosure.

Two 2026 independent preprints address automated strategy discovery. MinervaScore [285] combines robustness diagnostics into a composite equity backtest grade. A November 2026 study on in-loop deflation [286] reveals a subtler vulnerability. Autonomous LLM agents given iterative DSR feedback can Goodhart-exploit static thresholds, crafting correlated mutations that clear the hurdle without true alpha. Keeping an untouched outer hold-out period therefore remains mandatory.

Statistical tests alone cannot prevent equilibrium crowding. Pedersen [287] models markets as efficiently inefficient, rewarding arbitrage only until crowded capital compresses premia. In the August 2007 Quant Meltdown [288], unrelated subprime losses triggered forced sales across overlapping equity market-neutral books, crushing crowded factors inside one week. Caccioli et al. [289] formalize such contagion as leverage-driven phase transitions. Alternative risk premia suffer crowding decay [290], while Lou and Polk's comomentum proxy [292] tracks live crowding from return correlation inside momentum books. Netting trades across characteristics partially reduces turnover drag [291].

Aggressive haircuts risk false negatives. Treating correlated experiments as independent trials over-penalizes real discovery. Harvey and Liu's double bootstrap [424] and Chen's `p`-hacking bounds [427] calibrate this trade-off. Analytic confidence is high for DSR, PBO, CPCV, bootstrap tests, and crowding contagion theorems, and moderate for 2026 preprints [285], [286]. This assessment assumes effective trial count `N` can be logged or estimated honestly. Unlogged searches or regime breaks where high-DSR strategies fail alongside low-DSR ones would falsify it.

### 4.3 Systematic Trading Strategies and Multi-Strategy Blending

Durable systematic portfolios blend distinct economic risk-transfer premia whose payoff shapes offset one another. They scale exposure dynamically by realized volatility and enforce deterministic backtest-live parity instead of chasing single standalone signals. Unhedged carry, short-volatility, merger-arbitrage, and raw momentum sleeves carry sharp negative skewness resembling short options. Combining them with positively convex trend-following crisis alpha and factor neutralization stabilizes drawdowns across market regimes.

Five strategy families anchor institutional books. Statistical arbitrage exploits temporary co-movement dislocations. It evolved from Gatev, Goetzmann, and Rouwenhorst's pairs rules [293] and Vidyamurthy's cointegration guide [295] to Avellaneda and Lee's Ornstein-Uhlenbeck `s`-scores [294] and Leung and Li's double-stopping exits [296]. Because equity pairs decay under corporate shifts [297], newer preprints explore options graph learning [298] and graph-informed deep factor models [299]. Momentum spans cross-sectional winners-minus-losers [300] and time-series momentum (TSMOM) [301]. Hurst, Ooi, and Pedersen [304] verify TSMOM crisis convexity across 1880 to 2016, complemented by practitioner guides [306] and Momentum Transformers [307].

Cross-sectional and volatility premia diversify return streams. Value, momentum, carry, and quality hold across asset classes [116], [120], alongside currency carry [308] and generalized carry [309], synthesized by Ilmanen [310], [311]. Options sleeves harvest variance risk premia (VRP) [312], [313], equity correlation risk and dispersion [314], forward variance pricing [315], practitioner volatility workflows [316], and a 2026 reconfiguration-premium preprint [317]. Event-driven and macro books add merger arbitrage (with put-like deal-break risk) [318], post-earnings drift [319], and macro momentum [320]. Broader rule catalogs appear in *151 Trading Strategies* [321], mapping to owned local reference `B33`.

Raw premia demand dynamic risk transformation. Daniel and Moskowitz [303] proved unscaled cross-sectional momentum suffers severe bear-rebound crashes resembling short calls on distressed losers. Barroso and Santa-Clara [302] and Moreira and Muir [305] showed that scaling exposure inversely by trailing realized volatility dampens left-tail skewness. It roughly doubles historical risk-adjusted Sharpe without changing stock rankings. Multi-strategy pod shops operationalize this via factor-neutral sleeves, central netting, and strict risk budgets [322], [323], [324], [325], backed by open datasets [326]. For engineering, `VectorBT` [329] speeds exploratory screening but risks optimistic fills without event-driven checks. Production teams validate inside `LEAN` [327], `NautilusTrader` [328], `Backtrader` [330], or `Zipline Reloaded` [331], paired with `Riskfolio-Lib` [151] and `skfolio` [152].

Every sleeve carries structural vulnerabilities. Cointegration breaks during regime shifts [297], and short VRP or dispersion faces correlation-to-one gap risk [314], [315]. Crowded pod shops also risk synchronized stop-out contagion when overlapping books deleverage together [289], [322]. Analytic confidence is high for canonical trend, momentum-crash, carry, VRP, and merger-arbitrage payoffs, and moderate for 2024 to 2026 graph and transformer preprints [298], [299], [307], [317]. This view assumes structural hedging demand and behavioral frictions persist. Multi-decade post-cost evaporation of TSMOM crisis convexity or VRP spreads under disciplined volatility scaling would falsify it.

## 5. Machine Learning for Quantitative Finance

### 5.1 Financial Data Structures, Fractional Differentiation, Meta-Labeling, and Tabular GBDTs

On structured cross-sectional and tabular alpha panels with low signal-to-noise ratios, missing entries, and non-smooth threshold interactions, domain-engineered pipelines remain stronger, cheaper, and more robust baselines than unregularized deep neural networks. Those pipelines combine information-driven bars, fractional differentiation, triple-barrier meta-labeling, and regularized gradient-boosted decision trees (GBDTs). Across peer-reviewed ML benchmarks and practitioner investment platforms, analytic confidence in this finding is high. That rating reflects minor methodological limitations, strong cross-field coherence, direct production relevance, and convergence across independent financial and general tabular evaluations [284], [334], [435], [436].

Standard time bars distort financial distributions by oversampling quiet hours and undersampling volatility bursts, inducing serial correlation and heteroskedasticity. Information-driven sampling remedies this by triggering observations on fixed volume, dollar value, or signed order-imbalance thresholds, aligning sample arrival with market activity [284]. Once sampled, raw price series remain non-stationary, yet integer differencing (`d = 1`) restores stationarity by erasing long-term memory required for prediction. Building on Hosking fractional differencing [332], fixed-width window fractional differentiation [284], [338] finds the smallest order `d* < 1` passing paired ADF and KPSS tests. That procedure retains maximal price-level correlation while achieving stationarity.

Label design and model sizing further decouple signal discovery from noisy execution. Static fixed-horizon returns ignore intraday path risk and stop-outs. Triple-barrier labeling instead bounds each event by profit-taking, stop-loss, and vertical time barriers, while sequential bootstrapping corrects bias from overlapping label intervals [284]. Two-stage meta-labeling, formalized by Joubert [334], separates side prediction from trade filtering and calibration. A primary trend or mean-reversion model proposes directional trades, and a secondary classifier estimates entry precision to govern bet sizing. In practice, pairing `fracdiff` features [332], [338] inside `Qlib` [335], [336] with a `LightGBM` [343] meta-labeler filters low-precision entries. Filtering raises F1 and Sharpe before downstream portfolio allocation with tools such as `skfolio` [152].

For the tabular estimation stage itself, regularized tree ensembles including `XGBoost` [342], `LightGBM` [343], and `CatBoost` [344] consistently outperform deep neural architectures. Grinsztajn et al. [435] evaluate 45 tabular benchmarks and identify three structural tree advantages. Axis-aligned splits ignore uninformative features without gradient dilution, remain robust to non-smooth boundaries and skewed covariates, and avoid rotational invariance priors suited to images rather than financial ratios. Shwartz-Ziv and Armon [436] independently corroborate this advantage over deep learning on heterogeneous tabular data.

Two practical caveats bound this verdict. GBDTs cannot extrapolate smoothly beyond observed training ranges during unprecedented macro tail regimes, requiring explicit exposure caps or linear fallbacks. Equally important, embedding LLM-driven automated factor mining inside iterative platforms such as `RD-Agent` [337] multiplies hidden trial counts. Without strict outer untouched test windows and deflation guards [286], automated search invites severe backtest overfitting. Assuming cross-sectional alpha panels remain tabular and noise-dominated, GBDT pipelines stay very likely to anchor live baseline workflows. This conclusion would be falsified by reproducible, liquid-universe out-of-sample benchmarks where end-to-end tabular deep learning consistently beats tuned `LightGBM` or `CatBoost` net of turnover and costs.

### 5.2 Cross-Sectional Asset-Pricing ML: Virtue of Complexity versus Economic Restrictions

Disciplined cross-sectional machine learning extracts modest, economically usable ranking signal when constrained by no-arbitrage priors, shallow regularization, and liquid-universe cost limits. By contrast, headline claims of a universal high-dimensional "Virtue of Complexity" (`P >> T` double descent) fail decisive empirical and analytical refutations. Once zero-intercept benchmark handicaps, microcap concentration, and recency-weighted momentum mimicry are exposed, those gains narrow dramatically. Comparing competing hypotheses favors a targeted, economically disciplined tabular edge over both unrestricted complexity optimism and categorical dismissal of nonlinear asset-pricing methods.

Empirical asset pricing established genuine nonlinear structure beyond linear regressions and classic equity-premium benchmarks [437]. Gu, Kelly, and Xiu [123] show in a landmark cross-sectional horse race that regularized trees and shallow neural networks beat OLS and principal-component regressions out of sample by capturing characteristic interactions. Subsequent formal work embeds explicit economic structure to limit estimation variance. Conditional autoencoders [339] generalize latent factor loadings, adaptive group LASSO splines [341] isolate sparse nonlinearities, and the Kelly-Xiu monograph [340] synthesizes statistical shrinkage with asset-pricing theory. Adversarial no-arbitrage designs further tighten priors through GAN-based stochastic discount factors [159] and Transformer SDF formulations [162].

The sharpest theoretical challenge to parsimony comes from the Virtue of Complexity literature. Kelly, Malamud, and Zhou [160] analyze heavily ridge-regularized Random Fourier Features (RFF) with far more parameters than time-series observations (`P >> T`). They argue that out-of-sample equity-timing Sharpe ratios improve beyond the interpolation threshold. Didisheim et al. [434] extend similar complexity arguments into cross-sectional factor pricing models, challenging the traditional econometric preference for low-dimensional specifications.

Three targeted critiques, spanning peer-reviewed evidence and rigorous working papers, undercut pure complexity claims. First, Avramov, Cheng, and Metzker [431] show that apparent machine learning equity gains concentrate disproportionately inside untradable microcaps, distressed firms, and high-volatility episodes. Those gains weaken sharply once economic restrictions and realistic transaction costs apply. Second, Buncic [432] demonstrates that zero-intercept restrictions penalize simple comparison benchmarks. Expanding-window linear models with mild shrinkage beat heavily parameterized RFF timing specifications under fair intercepts. Third, Nagel [433] proves analytically in an NBER working paper that short-window `P >> T` RFF equity timing collapses into recency-weighted, volatility-timed momentum. Under heavy ridge shrinkage on short rolling windows, optimal weights tilt toward recent observations and inverse volatility. That mimicry creates acute drawdowns during sharp macro reversals rather than uncovering durable nonlinear structure.

Rejecting machine learning entirely overreaches, however. Regularized GBDTs [435], [436], conditional autoencoders [339], and no-arbitrage neural SDFs [159] still deliver modest incremental ranking value over linear baselines when liquidity screens and turnover penalties are enforced. Because variance dominates bias in noisy equity panels, shallow regularization plus economic structure consistently beats blind parameter expansion.

Separating market likelihood from analytic confidence clarifies the practical takeaway. Pure unconstrained `P >> T` equity timing is unlikely to survive institutional implementation costs out of sample, while analytic confidence in this balanced synthesis is moderate-high. That rating reflects strong coherence and peer-reviewed rigor in [431], tempered slightly because key 2025 refutations [432], [433] remain working papers rather than final journal versions. The load-bearing assumption is that investable institutional universes exclude illiquid microcaps and pay realistic bid-ask and impact costs. The decisive falsifier would be peer-reviewed, net-of-cost large-cap evidence showing `P >> T` RFF timing beats expanding-window regularized linear models and volatility-timed momentum through sharp market reversals.

### 5.3 Neural LOB Models, State-Space Sequences, Time-Series Foundation Models, and GNNs

Stationary order-flow features and cross-stock universal representations capture real short-horizon forecasting structure inside realistic limit-order-book (LOB) benchmarks. Yet generic time-series foundation models (TSFMs) and unverified state-space or graph variants confront a wide gap between symmetric statistical error metrics and post-cost trading utility. This gap has pushed frontier research away from legacy mid-price classification toward finance-native pretraining and message-level economic evaluation.

Microstructure deep learning grew rapidly from the `FI-2010` benchmark dataset [345]. It anchored `DeepLOB` [206], [347] and `TransLOB` [348], followed by newer attention and generative encoders such as `TLOB` [207], `LOBERT` [208], `HLOB` [351], and path-signature extractors [353]. Two foundational findings clarify where genuine signal resides. Sirignano and Cont [349] uncover universal, cross-stock price-formation features from order flow, and Kolm, Turiel, and Westray [350] show via `DeepOFI` that stationary multi-horizon order-flow imbalance outperforms raw book levels. Still, downsampled legacy benchmarks like `FI-2010` conceal queue position, adverse selection, and microsecond latency races [234]. Addressing that gap, ICML 2025 `LOB-Bench` [352] evaluates models on message-level spreads, price impact, and response functions rather than mid-price accuracy alone.

Outside the order book, multi-horizon sequence and relational architectures target cross-sectional and macro-volatility panels. `Temporal Fusion Transformers` [354] and patch-tokenized `PatchTST` [355] remain standard deep baselines for multi-horizon forecasting. Seeking linear-time scaling over long histories, selective state-space models such as `Mamba` [356] inspired financial adaptations including `MambaStock` [357], `Graph-Mamba` [358], and `FinMamba` [359]. Dynamic graph neural networks (`STHAN-SR` [366], `MASTER` [367], and `MDGNN` [368]) model time-varying supply-chain and sector linkages. Practitioner and graduate references stress that these models depend heavily on alternative-data provenance, decay tracking, and governance [369], [370], [371], [372], [373], as proprietary signals erode quickly after crowding.

Foundation-model transfer has become the sharpest test of statistical versus economic accuracy. Generic TSFMs pretrained largely outside finance, notably `TimesFM` [360], `Chronos` [361], and `Moirai` [362], optimize point-forecast losses like MSE or MAE. Those losses penalize tranquil noise symmetrically while ignoring spread crossing, turnover, and cross-asset covariance. Finance-native models respond by tokenizing domain-scale market data directly: `Kronos` [363] pretrains on more than 12 billion OHLCVA records, and `FinCast` [364] scales past 20 billion financial points. Crucially, the `FinVerse` audit [365] benchmarks 43 public TSFMs across 116,897 series and 171.1 million observations. It shows MSE and MAE correlate only moderately with directional accuracy, cross-sectional RankIC, and portfolio utility.

Important caveats restrain deployment optimism. Both `Kronos` [363] and `FinCast` [364] remain unreviewed preprints whose zero-shot RankIC gains lack multi-year, net-of-impact institutional audits. Meanwhile, microsecond-to-millisecond LOB alpha decays instantly whenever competing high-frequency desks win the queue race [234]. Analytic confidence in this assessment is moderate: foundational LOB, `DeepOFI`, `LOB-Bench`, and alternative-data studies carry high methodological rigor, whereas 2024 to 2026 SSMs, `Kronos`, `FinCast`, and `FinVerse` remain preprint-heavy. Generic zero-shot TSFMs are unlikely to clear institutional live hurdles without domain-native adaptation. The falsifier is multi-year, post-cost live evidence showing generic TSFMs match or beat finance-native models and tuned GBDTs.

## 6. Frontier AI in Finance and 2026 Regulatory Governance

### 6.1 RL Execution, Financial LLMs, Multi-Agent Desks, and Synthetic Market Generation

Across reinforcement learning (RL), domain large language models (LLMs), multi-agent trading desks, and generative market simulators, technical maturity diverges sharply by problem structure. Constrained RL excels at tightly specified control tasks such as optimal execution and adversarial market making inside calibrated simulators. Domain-adapted NLP materially accelerates earnings and filing extraction, while synthetic data generation has matured from unstable adversarial networks to tail-calibrated and fast flow-matching generators. By contrast, unconstrained portfolio RL and multi-agent LLM trading desks remain fragile prototypes without verified live out-of-sample durability.

Optimal execution and market making suit Markov decision processes because inventory, queue state, and short-horizon temporary impact yield observable transitions and bounded control horizons. That line of research spans Nevmyvaka et al. [374], Spooner et al. [375], adversarial market-making robustness [376], Double Deep Q-Learning execution [377], and distributional CVaR hedging [381]. The Hambly, Xu, and Yang survey [378] clarifies why unconstrained equity portfolio RL fares far worse. Non-stationary return dynamics, delayed rewards, and distribution shift cause severe overfitting even inside standardized open ecosystems like `FinRL` [379], [380]. Partial-offline bilevel designs such as `MetaTrader` [382] explicitly target catastrophic policy memorization. Supporting safe pre-deployment evaluation, discrete-event simulators including `ABIDES` [393] (extended by its J.P. Morgan fork [250]) and data-driven `World Agent` [395] recreate multi-agent order-book feedback without exposing live customer flow.

Financial NLP and domain LLMs exhibit similarly uneven maturity across extraction versus return forecasting. Loughran and McDonald [383] established the need for domain calibration early on. They showed that 73.8% of Harvard IV-4 negative words carry non-negative meaning in 10-K filings, motivating encoder models like `FinBERT` [384] and numerical QA dataset `FinQA` [385]. Generative specialization expanded from proprietary 50-billion-parameter `BloombergGPT` [386] to open-source `FinGPT` [387]. Holistic evaluation suites `FinBen` [390] and `BizBench` [391] followed, alongside the 7-billion-parameter GRPO reasoning model `Fin-R1` [392]. In the formal asset-pricing literature, Lopez-Lira and Tang [388] (Journal of Financial Economics 2026) report that LLM news-headline sentiment predicts next-day returns, strongest among small caps and negative news. Yet headline alpha claims require careful scrutiny for pretraining cutoffs and trading costs. One widely cited 2024 financial-statement LLM paper is explicitly excluded here due to subsequent withdrawal, as detailed in subsection 6.2.

Multi-agent LLM frameworks attempt to mirror institutional research desks by chaining specialized prompting roles. `FinMem` [396] adds layered memory and character profiling, and `FinAgent` [397] introduces multimodal tool augmentation. `FinCon` [398] applies conceptual verbal reinforcement across analyst hierarchies, while `TradingAgents` [399] coordinates bull, bear, trader, and risk-manager agents. Despite compelling qualitative workflows, these architectures rely largely on short evaluation windows, opaque commercial model cutoffs, and incomplete transaction-cost accounting. Inference latency also disqualifies LLM pipelines from microsecond order-book execution. Practical production value today sits in document parsing, structured research memos, earnings comparison, and human-reviewed workflow automation rather than autonomous live alpha generation.

Synthetic market generation marks the clearest engineering advance between 2020 and late 2026. Early temporal-convolutional `Quant GANs` [402] frequently suffered mode collapse and poorly calibrated extremes. Subsequent architectures anchored training in rigorous mathematical priors: `Sig-WGAN` [403] matches path-signature distributions, while `Neural SDE-GANs` [404] embed continuous-time stochastic differential equations. For institutional risk desks, `Tail-GAN` [405] trains directly on the jointly elicitable `(VaR, ES)` scoring function of Fissler and Ziegel [255]. That objective enforces realistic tail-loss calibration for dynamic strategies without exposing proprietary client positions. Diffusion models extended synthesis into tabular financial records (`FinDiff` [406]) and wavelet-domain controllable series (`CoFinDiff` [407]). In August 2026, `FlowLOB` [408] replaced slow iterative denoising with roughly 10-step ODE flow matching for cross-asset LOB trajectories.

Important sim-to-real boundaries persist across all frontier simulators [395], [405], [408]. Trained on historical regimes, generative models cannot invent unprecedented exogenous macro shocks such as sudden sovereign defaults or instant regulatory rescissions. That leaves RL execution policies and synthetic stress tests exposed to tail blind spots [469]. In addition, positive LLM sentiment findings [388] attenuate sharply once unblended pretraining cutoffs and microcap execution costs enter the test. Distinguishing outcome likelihood from analytic confidence, live durability for autonomous multi-agent LLM desks currently carries low likelihood. Constrained RL execution tooling and generative stress synthesis carry far stronger operational readiness. Analytic confidence is moderate-high for constrained RL execution theory, domain extraction/QA [383] to [385], and generative calibration progress. Confidence is low-moderate for multi-agent LLM desks [396] to [399] given short-window preprint designs. Key falsifiers are live A/B tests where RL execution trails tuned Almgren-Chriss or GLFT benchmarks, or prospective post-cost multi-agent LLM desks consistently beating buy-and-hold.

### 6.2 Lookahead Audits, Algorithmic Collusion, and Late-2026 Regulatory Governance

Independent pre-registered audits, algorithmic collusion theory, and binding 2026 regulations decisively favor an evaluation-failure and narrow-utility verdict over autonomous-alpha optimism or benign efficiency narratives. Headline LLM trading gains largely evaporate once pretraining lookahead, omitted transaction costs, short sample windows, factor beta, and filing hallucinations are controlled. Simultaneously, adaptive RL and LLM agents learn tacit collusion and correlated herding without explicit communication. Those twin pressures drove U.S. banking regulators on April 17, 2026 to supersede 15-year-old model-risk guidance and isolate generative and agentic AI inside separate enterprise governance programs.

Any balanced audit must first remove contaminated anchor claims. **Kim, Muhn, and Nikolaev (2024) [389] is explicitly withdrawn** following data and analysis inconsistencies identified during replication; it must never be cited as positive evidence of LLM alpha. Deeper methodological research demonstrates why naive anonymization fails to cure leakage in pretrained weights. Glasserman and Lin [460] document both lookahead bias and firm-prior distraction effects when GPT scores historical corporate news. Sarkar and Vafa [461] show temporal leakage persists even after aggressive prompt masking. Formalizing econometric validity, Ludwig, Mullainathan, and Rambachan [462] (2026) distinguish pure prediction from parameter estimation. Prediction requires strict zero temporal leakage, while econometric estimation requires human-validated ground-truth benchmarks.

Empirical audits through late 2026 quantify the scale of these evaluation failures. In a November 2026 pre-registered audit of 91 LLM trading papers, Henry Zhang [463] documents severe systemic defects. Half the sample (51%) deducts zero transaction costs, and the median evaluation window spans only 12 months. Among papers with unknown model cutoffs, 98% fail lookahead controls, leaving only 5 studies passing basic checks. Independent controlled benchmarks reinforce this collapse. `KTD-FIN` [464] (May 2026) enforces ticker and date blinding plus factor attribution, reducing headline performance to negative stock-selection alpha. `StockBench` [465] (October 2025) finds most LLM agents fail to beat passive buy-and-hold, echoing weak forecasting in `FinBen` [390]. Cost-aware multi-agent metrics ([466], CBS metric) and filing audits (`FinanceBench` [467], `FAITH` [468]) expose persistent arithmetic and tabular hallucinations. In execution RL, `MACE` [469] (2026) proves zero-cost simulators trigger pathological turnover and invert algorithm rankings relative to concave market-impact kernels.

Beyond single-firm backtest fragility, multi-agent interaction introduces competition and systemic-stability hazards. Fish et al. [400] show LLM pricing agents sustain tacit algorithmic collusion without explicit coordination. In securities markets, Dou, Goldstein, and Ji [401] (NBER Working Paper 34054) prove adaptive RL traders learn supracompetitive collusion that degrades liquidity and price efficiency. Colliard, Foucault, and Lovo [470] (Review of Financial Studies 2026) similarly show algorithmic Q-learning market makers charge supracompetitive spreads. At the macroprudential level, the Financial Stability Board [412] and Bank for International Settlements [413], [414] warn about third-party vendor concentration and shared foundation models. Synchronized model reactions compress strategy diversity, amplifying machine-speed herding and fire-sale risk.

Regulators responded directly between 2024 and late 2026, fundamentally bifurcating financial AI oversight:

| Jurisdiction / Body | Release & Date | Core Requirement Affecting Trading & AI Desks |
| :--- | :--- | :--- |
| Federal Reserve & OCC (U.S.) | SR 26-2 [409] & OCC Bulletin 2026-13 [410] (April 17, 2026) | Supersede 2011 SR 11-7 / OCC 2011-12; materiality-driven validation for classical models; carve out GenAI and agentic AI into separate enterprise AI governance. |
| European Union | Regulation (EU) 2024/1689, EU AI Act [411] | High-risk conformity, risk management, transparency, and human oversight for covered AI including credit scoring and insurance pricing. |
| FINRA (U.S.) | Regulatory Notice 24-09 [415] | Reaffirms supervision, communications, books-and-records, and archiving obligations for broker-dealers deploying GenAI/LLMs. |
| BoE / FCA (UK) | 2024 AI Survey [416] | Documents 75% UK financial-firm AI adoption (up from 58% in 2022), grounding supervisory concentration and governance priorities. |

In practice, post-April 2026 compliance splits desks architecturally. A bank running a classical pricing engine routes it through materiality-driven model-risk validation under `SR 26-2` [409] and `OCC 2026-13` [410]. A generative 10-K SEC agent sits inside separate enterprise AI governance enforcing vendor oversight, human-in-the-loop review, archiving [415], and EU AI Act high-risk controls where applicable [411].

Fair rebuttals clarify what could shift this assessment. Open-weight, dated-cutoff models evaluated prospectively after freeze dates [462] eliminate pretraining leakage, while verified retrieval-augmented generation and sandboxed code execution reduce arithmetic errors. Likewise, tacit collusion equilibria in stylized pricing games [400], [401], [470] may weaken in multi-venue real markets containing diverse human and institutional entrants. Separating likelihood from analytic confidence, strict regulatory enforcement likelihood is high. Analytic confidence is high for evaluation-failure audits, collusion mechanisms, and binding 2024 to 2026 rules, yet low for standalone live autonomous LLM equity alpha. The decisive falsifier would be a multi-year 2027 to 2029 prospective track record of dated-cutoff, open-weight LLM agents achieving a deflated Sharpe ratio above 0.95 after factor attribution and square-root market impact.

## 7. Worked Quantitative Cases, Study-Track Roadmap, and Falsifiers

### 7.1 Worked Cases: Multi-Factor DSR/CPCV Audit and Almgren-Chriss Execution Sizing

Concrete numerical audits routinely overturn naive go/no-go verdicts in strategy validation and execution. A multi-factor equity backtest with an annualized Sharpe ratio of 1.15 passes a single-trial test at 0.9992. Once 100 parameter trials and non-normal tails enter, its Deflated Sharpe Ratio (DSR) drops to 0.7646 [279]. Similarly, liquidating a USD 50 million block over one day cuts variance risk by 63.0% for 10.9 bps of extra expected cost under Almgren-Chriss [228]. Concave square-root benchmarking at 44.3 bps exposes why zero-cost reinforcement learning (RL) simulators fail live [217], [220], [469].

The first worked case audits a December 2026 multi-factor equity strategy over 10 years of monthly returns (`T = 120`). Its annualized Sharpe ratio of 1.15 (monthly `0.3320`) exhibits negative skewness (`-0.65`) and Pearson kurtosis `5.2` (excess `2.2`). A naive Probabilistic Sharpe Ratio (PSR) against zero reaches `0.9992` (`z = 3.138`). However, the desk tested `N = 100` independent parameter variants with annualized trial Sharpe standard deviation `0.35`. Under the Bailey and Lopez de Prado extreme-value formula [279], expected maximum noise reaches `E[max Z] = 2.5306`. That lifts the multiple-testing hurdle `SR_0` to `0.8857` annualized (`0.2557` monthly).

Evaluated against `SR_0`, monthly DSR falls to `0.7646` (`z = 0.721`), failing the conventional `0.95` gate. Moving to daily bars (`T = 2,520`, skewness `-0.4`, Pearson kurtosis `6.5`) lifts DSR only to `0.7941` (`z = 0.821`). Sampling frequency cancels inside the annualized signal-to-noise ratio.

Holding Sharpe at 1.15 on monthly bars requires trimming trials to `N = 10` (`SR_0 = 0.5511`, `DSR = 0.9489`, just shy) or `N = 9` (`SR_0 = 0.5323`, `DSR = 0.9541`). At `N = 100`, clearing `0.95` needs an annualized Sharpe of `1.60` (`DSR = 0.9658`). For pure-noise searches with unit target Sharpe and unit trial dispersion, the Minimum Backtest Length (MinBTL) bound `2 ln(N)` requires `9.21` years at `N = 100` and `13.82` years at `N = 1,000` [280]. To curb leakage, Combinatorial Purged Cross-Validation (CPCV) with `S = 6` and `k = 2` produces `C(6, 2) = 15` splits and `C(5, 1) = 5` backtest paths [284].

| Strategy | Risk Aversion (`lambda`) | Slices (shares) | Decay (`kappa`) / Half-Life | `E[IS]` (USD / bps) | `Std[IS]` (USD / bps) | vs. TWAP |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: |
| TWAP | `0` | 100,000 x 5 | None | USD 150,000 / 30.0 | USD 489,898 / 98.0 | Baseline |
| Moderate AC | `1e-6` | 219,154; 125,539; 73,770; 46,592; 34,944 | `2.848/d` / `0.24 d` | USD 204,295 / 40.9 | USD 297,810 / 59.6 | +10.9 bps; -63.0% var |
| Urgent AC | `5e-6` | 351,637; 104,365; 31,034; 9,428; 3,536 | `6.074/d` / `0.11 d` | USD 355,452 / 71.1 | USD 138,933 / 27.8 | +41.1 bps; -92.0% var |
| Square-Root | `Y = 0.7` | Metaorder check | Empirical law | USD 221,359 / 44.3 | Not modeled | +14.3 bps |

The second worked case liquidates `USD 50,000,000` (`X = 500,000` shares at `USD 100`, `10%` of `5,000,000` ADV) at `2.0%` daily volatility (`USD 2.00` per share). The one-day horizon uses five `0.2`-day slices with permanent impact `gamma = 2.0e-7 USD/share^2`, linear temporary impact `eta = 5.0e-7 USD/share/(share/day)` (discrete `eta_tilde = 4.8e-7`), and `USD 0.01` half-spread (`1.0 bp`).

Under discrete Almgren-Chriss [228], TWAP yields `USD 150,000` expected shortfall (`USD 25,000` permanent, `USD 5,000` spread, `USD 120,000` temporary) and `USD 489,898` standard deviation. Setting `lambda = 1e-6` front-loads 43.8% into slice one, cutting standard deviation by `39.2%` (`-63.0%` variance) for `USD 54,295` (`10.9 bps`) extra cost. Rounded moderate slices sum to `499,999` from integer rounding of `500,000`. Setting `lambda = 5e-6` cuts standard deviation by `71.6%` (`-92.0%` variance) at `71.1 bps` expected cost. The square-root law (`Y = 0.7`) predicts `44.3 bps` (`USD 221,359`) [217], [220], exposing zero-impact RL policies that over-trade and flip simulator rankings [469].

Both cases assume stationary variance, fixed trial dispersion (`0.35`), linear temporary impact (`eta`), and constant `Y = 0.7`. Live markets show U-shaped intraday volume, widening spreads, and correlated trials that modestly lower effective `N` [424], [427]. Under GRADE-CERQual, analytic confidence is high because peer-reviewed formulas were verified in Python. The likelihood that naive unadjusted strategies underperform live is also high. Falsifiers are formula errors or live exponents departing sharply from `0.5` [220], [221].

### 7.2 Study-Track Roadmap, Key Assumptions, and Second-Pass Priorities

Practitioners should sequence study strictly bottom-up within a goal-aligned track. Closing probability, risk limits, backtest deflation, and market-impact prerequisites first avoids costly ML errors. Skipping straight to large language models (LLMs) or deep RL reproduces failures seen across 91 audited LLM trading papers [463] and zero-cost simulators [469]. Six dependency-closed tracks organize the 104-node curriculum (`L0` to `L9`). `full_bottom_up` (99 core nodes) spans the full stack, while `quant_derivatives_risk` (31 nodes) targets pricing and counterparty capital. `systematic_algo_trading` (52 nodes) links allocation to execution, and `ml_ai_quant_alpha` (49 nodes) covers tabular ML, deep order books, and AI governance. `corporate_fundamental_investing` (36 nodes) emphasizes valuation and credit, while `market_microstructure_execution` (30 nodes) isolates order-book mechanics and liquidation.

One practical exception applies to narrow specialists. Teams building SEC filing extraction, retrieval-augmented generation, or discounted cash-flow models rarely need optional theory (`L0.T1` through `L0.T5`: measure theory, Malliavin calculus, and random matrix theory). For quantitative tracks, theory stays tied to open-source engines. `QuantLib` [84] handles curves and derivatives, while `cvxportfolio` [157] and `skfolio` [152] cover constrained allocation and cross-validation. `NautilusTrader` [328] and `Qlib` [336] enforce backtest-live parity. `PFHedge` [247] and `hftbacktest` [249] support hedging and queue simulation. Archival of these flagship engines or regulatory bans on autonomous quoting would weaken this roadmap.

| # | Load-Bearing Assumption | 2027 to 2029 Falsifier or Signpost |
| :--- | :--- | :--- |
| 1 | Verified metadata captures core claims without paywalled PDF reads. | Top-25 full-text audit reveals sign reversals or narrower samples. |
| 2 | Pre-2026 U.S. microstructure holds post-Dec 18, 2026 Reg NMS Rule 611/610(e) rescission [237]. | Post-2027 routing data show shifted spreads, quote-to-trade ratios, or exponent `Y`. |
| 3 | Closed-weight LLM benchmarks suffer undisclosed cutoff leakage [460], [461], [462], [463], [464]. | Open-weight, fixed-cutoff LLM funds hit live DSR > `0.95` net of factors and impact. |
| 4 | Non-stationarity breaks unconstrained MVO and full Kelly [90], [93], [266], [288], [443]. | Multi-decade live data favor unconstrained MVO or full Kelly over shrinkage/half-Kelly. |
| 5 | Separate AI governance ([409], [410], [411], [415]) tracks deployment without bans. | Binding U.S. or EU rules halt adaptive quoting agents on lit venues. |

Analytic evidence confidence is high for this roadmap and its 2026 regulatory anchors, since prerequisite graphs require no extrapolation. Open gaps remain transparent. Post-LIBOR cross-currency basis and incomplete-market convexity [74], [77] still rest on recent preprints. Late-2026 time-series foundation models (TSFMs) also lack confirmed post-cost live utility [363], [365]. Monitoring these falsifiers keeps conclusions current as 2027 evidence arrives.

## Suggested PDFs/articles for a possible second research pass

| Priority | 2027 Action | Target Records and Artifacts | Upgrade Goal |
| :--- | :--- | :--- | :--- |
| 1 | Full-text audit of top 25 journal articles | [217], [228], [279], [280], [417], [419], [424], [431], [440], [442] | Check proofs, filters, and unstated fees. |
| 2 | Post-Rule-611 U.S. equity event study | SEC Release No. 34-107265 [237]; post-Dec 18, 2026 TAQ feeds | Re-estimate spreads and queue fill rates. |
| 3 | Dated-cutoff AI fund tracking | [363], [365], [462], [463], [464], [465] | Test live net-of-cost DSR above `0.95`. |
| 4 | Post-LIBOR convexity deep dive | [74], [77] plus multi-currency basis filings | Close RFR curve and CMS convexity gaps. |

## Sources

[1] https://ocw.mit.edu/courses/18-02-multivariable-calculus-fall-2007 - 18.02 Multivariable Calculus
[2] https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010 - 18.06 Linear Algebra
[3] https://ocw.mit.edu/courses/18-642-topics-in-mathematics-with-applications-in-finance-fall-2024 - 18.642 Topics in Mathematics with Applications in Finance
[4] https://www.math.uci.edu/~rvershyn/papers/HDP-book/HDP-book.html - High-Dimensional Probability: An Introduction with Applications in Data Science
[5] https://web.stanford.edu/~boyd/cvxbook - Convex Optimization
[6] https://www.jmlr.org/papers/v17/15-408.html - CVXPY: A Python-Embedded Modeling Language for Convex Optimization
[7] https://github.com/cvxpy/cvxpy - cvxpy: A Python-embedded modeling language for convex optimization
[8] https://doi.org/10.1017/S0305004100023197 - A practical method for numerical evaluation of solutions of partial differential equations of the heat-conduction type
[9] https://doi.org/10.1016/0041-5553%2867%2990144-9 - On the distribution of points in a cube and the approximate evaluation of integrals
[10] https://doi.org/10.1016/0304-405X%2877%2990005-8 - Options: A Monte Carlo approach
[11] https://doi.org/10.1007/978-0-387-21617-1 - Monte Carlo Methods in Financial Engineering
[12] https://openstax.org/details/books/principles-financial-accounting - Principles of Accounting, Volume 1: Financial Accounting
[13] https://www.fasb.org/page/index.html?fa=concept-statements - FASB Concepts Statements (Conceptual Framework)
[14] https://www.ifrs.org/issued-standards/list-of-standards/conceptual-framework - Conceptual Framework for Financial Reporting
[15] https://www.investor.gov/introduction-investing/investing-basics/glossary/form-10-k - Form 10-K Guide (Investor.gov)
[16] https://doi.org/10.1016/0167-2231%2893%2990009-L - Discretion versus policy rules in practice
[17] https://doi.org/10.1162/003465398557320 - Predicting U.S. Recessions: Financial Variables as Leading Indicators
[18] https://doi.org/10.1111/j.1540-6261.2005.00760.x - What Explains the Stock Market's Reaction to Federal Reserve Policy?
[19] https://terrytao.wordpress.com/books/an-introduction-to-measure-theory - An Introduction to Measure Theory (L0.T1)
[20] https://doi.org/10.1017/CBO9780511813658 - Probability with Martingales (L0.T2)
[21] https://doi.org/10.1007/978-1-4612-0949-2 - Brownian Motion and Stochastic Calculus (L0.T2)
[22] https://doi.org/10.1007/978-1-4757-4296-1 - Stochastic Calculus for Finance II: Continuous-Time Models (L0.T2)
[23] https://doi.org/10.1007/3-540-28329-3 - The Malliavin Calculus and Related Topics (L0.T3)
[24] https://doi.org/10.1007/s007800050068 - Applications of Malliavin calculus to Monte Carlo methods in finance (L0.T3)
[25] https://doi.org/10.1070/SM1967v001n04ABEH001994 - Distribution of eigenvalues for some sets of random matrices (L0.T4)
[26] https://doi.org/10.1103/PhysRevLett.83.1467 - Noise Dressing of Financial Correlation Matrices (L0.T4)
[27] https://doi.org/10.1017/9781108768900 - A First Course in Random Matrix Theory: For Physicists, Engineers and Data Scientists (L0.T4)
[28] https://arxiv.org/abs/2607.06908 - Iterative detection of global factors near the BBP phase transition (L0.T4)
[29] https://doi.org/10.1007/978-3-540-89500-8 - Continuous-time Stochastic Control and Optimization with Financial Applications (L0.T5)
[30] https://doi.org/10.1007/s00780-013-0205-8 - Model-independent bounds for option prices: a mass transport approach (L0.T5)
[31] https://doi.org/10.1561/2200000073 - Computational Optimal Transport with Applications to Data Sciences (L0.T5)
[32] https://arxiv.org/abs/2612.02887 - Observable-Augmented Martingale Optimal Transport for Robust Pricing and Hedging of Multi-Asset Exotics (L0.T5)
[33] https://doi.org/10.1080/01621459.1979.10482531 - Distribution of the Estimators for Autoregressive Time Series with a Unit Root
[34] https://doi.org/10.1093/biomet/75.2.335 - Testing for a unit root in time series regression
[35] https://doi.org/10.1016/0304-4076%2892%2990104-Y - Testing the null hypothesis of stationarity against the alternative of a unit root
[36] https://doi.org/10.1002/9781118619193 - Time Series Analysis: Forecasting and Control
[37] https://doi.org/10.2307/1912017 - Macroeconomics and Reality
[38] https://otexts.com/fpp3 - Forecasting: Principles and Practice (3rd Edition)
[39] https://doi.org/10.2307/1912773 - Autoregressive Conditional Heteroscedasticity with Estimates of the Variance of United Kingdom Inflation
[40] https://doi.org/10.1016/0304-4076%2886%2990063-1 - Generalized autoregressive conditional heteroskedasticity
[41] https://doi.org/10.2307/2938260 - Conditional Heteroskedasticity in Asset Returns: A New Approach
[42] https://doi.org/10.1111/j.1540-6261.1993.tb05128.x - On the Relation between the Expected Value and the Volatility of the Nominal Excess Return on Stocks
[43] https://doi.org/10.1111/1468-0262.00418 - Modeling and Forecasting Realized Volatility
[44] https://doi.org/10.1093/jjfinec/nbp001 - A Simple Approximate Long-Memory Model of Realized Volatility
[45] https://doi.org/10.2307/1913236 - Co-integration and Error Correction: Representation, Estimation, and Testing
[46] https://doi.org/10.1016/0165-1889%2888%2990041-3 - Statistical analysis of cointegration vectors
[47] https://doi.org/10.1115/1.3662552 - A New Approach to Linear Filtering and Prediction Problems
[48] https://doi.org/10.2307/1912559 - A New Approach to the Economic Analysis of Nonstationary Time Series and the Business Cycle
[49] https://doi.org/10.1093/acprof:oso/9780199641178.001.0001 - Time Series Analysis by State Space Methods
[50] https://doi.org/10.1198/jasa.2009.ap08746 - Synthetic Control Methods for Comparative Case Studies
[51] https://doi.org/10.1016/j.jeconom.2007.05.001 - Regression discontinuity designs: A guide to practice
[52] https://doi.org/10.1111/ectj.12097 - Double/debiased machine learning for treatment and structural parameters
[53] https://doi.org/10.1016/j.jeconom.2020.12.001 - Difference-in-Differences with multiple time periods
[54] https://arxiv.org/abs/2511.15123 - Causal Inference in Financial Event Studies
[55] https://github.com/bashtage/arch - arch: Autoregressive Conditional Heteroskedasticity (ARCH) and other tools for financial econometrics
[56] https://github.com/statsmodels/statsmodels - statsmodels: statistical modeling and econometrics in Python
[57] https://github.com/DoubleML/doubleml-for-py - DoubleML: Double Machine Learning in Python
[58] https://pages.stern.nyu.edu/~adamodar/New_Home_Page/data.html - Useful Data Sets (Corporate Finance & Valuation)
[59] https://www.wiley.com/en-us/Valuation%3A+Measuring+and+Managing+the+Value+of+Companies%2C+8th+Edition-p-9781394299270 - Valuation: Measuring and Managing the Value of Companies (8th ed.)
[60] https://doi.org/10.2307/1809766 - The Cost of Capital, Corporation Finance and the Theory of Investment
[61] https://doi.org/10.1016/0304-405X%2876%2990026-X - Theory of the firm: Managerial behavior, agency costs and ownership structure
[62] https://doi.org/10.1016/0304-405X%2884%2990023-0 - Corporate financing and investment decisions when firms have information that investors do not have
[63] https://www.nber.org/books-and-chapters/some-theoretical-problems-suggested-movements-interest-rates-bond-yields-and-stock-prices-united - Some Theoretical Problems Suggested by the Movements of Interest Rates, Bond Yields and Stock Prices in the United States since 1856
[64] https://www.wiley.com/en-us/Fixed+Income+Securities%3A+Tools+for+Today%27s+Markets%2C+4th+Edition-p-9781119835554 - Fixed Income Securities: Tools for Today's Markets (4th ed.)
[65] https://doi.org/10.3905/jfi.1992.408049 - Key Rate Durations: Measures of Interest Rate Risks
[66] https://doi.org/10.1016/j.jeconom.2005.03.005 - Forecasting the term structure of government bond yields
[67] https://doi.org/10.1016/0304-405X%2877%2990016-2 - An equilibrium characterization of the term structure
[68] https://doi.org/10.2307/1911242 - A Theory of the Term Structure of Interest Rates
[69] https://doi.org/10.1111/j.1540-6261.1986.tb02528.x - Term Structure Movements and Pricing Interest Rate Contingent Claims
[70] https://doi.org/10.1093/rfs/3.4.573 - Pricing Interest-Rate-Derivative Securities
[71] https://doi.org/10.2307/2951677 - Bond Pricing and the Term Structure of Interest Rates: A New Methodology for Contingent Claims Valuation
[72] https://doi.org/10.1111/1467-9965.00028 - The Market Model of Interest Rate Dynamics
[73] https://www.researchgate.net/publication/235622441_Managing_Smile_Risk - Managing Smile Risk
[74] https://doi.org/10.2139/ssrn.3330240 - Looking Forward to Backward-Looking Rates: A Modeling Framework for Term Rates Replacing LIBOR
[75] https://www.newyorkfed.org/markets/reference-rates/sofr-averages-and-index - SOFR Averages and Index
[76] https://www.bis.org/publications/beyond-libor-primer-new-benchmark-rates - Beyond LIBOR: a primer on the new benchmark rates
[77] https://arxiv.org/abs/2608.10711 - Optimal Pricing and Hedging of SOFR Derivatives
[78] https://doi.org/10.1111/j.1540-6261.1974.tb03058.x - On the Pricing of Corporate Debt: The Risk Structure of Interest Rates
[79] https://doi.org/10.1111/j.1540-6261.1995.tb05167.x - Pricing Derivatives on Financial Securities Subject to Credit Risk
[80] https://doi.org/10.1093/rfs/12.4.687 - Modeling Term Structures of Defaultable Bonds
[81] https://www.wiley.com/en-us/The+xVA+Challenge%3A+Counterparty+Credit+Risk%2C+Funding%2C+Collateral%2C+Capital+and+Initial+Margin%2C+4th+Edition-p-9781119508977 - The xVA Challenge: Counterparty Credit Risk, Funding, Collateral, Capital and Initial Margin (4th ed.)
[82] https://www.bis.org/publications/202007-standards-targeted-revisions-credit-valuation-adjustment-risk-framework - Targeted revisions to the credit valuation adjustment risk framework (Basel MAR50)
[83] https://arxiv.org/abs/2606.21800 - Semi-Analytical Pricing for General Default Intensity Models
[84] https://github.com/lballabio/QuantLib - QuantLib: A free/open-source library for quantitative finance
[85] https://github.com/OpenSourceRisk/Engine - Open Source Risk Engine (ORE)
[86] https://doi.org/10.1111/j.1540-6261.1952.tb01525.x - Portfolio Selection
[87] https://archive.org/details/portfolioselecti0000mark - Portfolio Selection: Efficient Diversification of Investments
[88] https://doi.org/10.2307/2296205 - Liquidity Preference as Behavior Towards Risk
[89] https://doi.org/10.2307/2329621 - An Analytic Derivation of the Efficient Portfolio Frontier
[90] https://doi.org/10.2469/faj.v45.n1.31 - The Markowitz Optimization Enigma: Is "Optimized" Optimal?
[91] https://doi.org/10.2469/faj.v58.n4.2453 - The Statistics of Sharpe Ratios
[92] https://doi.org/10.1017/S0022109000004129 - Optimal Portfolio Choice with Parameter Uncertainty
[93] https://doi.org/10.1093/rfs/hhm075 - Optimal Versus Naive Diversification: How Inefficient is the 1/N Portfolio Strategy?
[99] https://doi.org/10.1016/0304-405X%2877%2990009-5 - A Critique of the Asset Pricing Theory's Tests Part I: On Past and Potential Testability of the Theory
[101] https://doi.org/10.1086/261749 - Implications of Security Market Data for Models of Dynamic Economies
[105] https://doi.org/10.1086/260061 - Risk, Return, and Equilibrium: Empirical Tests
[106] https://doi.org/10.1016/0022-0531%2876%2990046-6 - The Arbitrage Theory of Capital Asset Pricing
[107] https://doi.org/10.2307/1912275 - Arbitrage, Factor Structure, and Mean-Variance Analysis on Large Asset Markets
[108] https://doi.org/10.1016/0304-405X%2888%2990062-1 - Risk and Return in an Equilibrium APT: Application of a New Test Methodology
[112] https://doi.org/10.1086/714090 - Asset Pricing with Omitted Factors
[115] https://doi.org/10.1016/j.jfineco.2013.01.003 - The Other Side of Value: The Gross Profitability Premium
[116] https://doi.org/10.1111/jofi.12021 - Value and Momentum Everywhere
[117] https://doi.org/10.1016/j.jfineco.2013.10.005 - Betting Against Beta
[120] https://doi.org/10.1007/s11142-018-9470-2 - Quality Minus Junk
[121] https://doi.org/10.1016/j.jfineco.2019.05.001 - Characteristics Are Covariances: A Unified Model of Risk and Return
[123] https://doi.org/10.1093/rfs/hhaa009 - Empirical Asset Pricing via Machine Learning
[124] https://doi.org/10.1561/104.00000112 - Open Source Cross-Sectional Asset Pricing
[128] https://doi.org/10.2307/2331042 - Bayes-Stein Estimation for Portfolio Analysis
[132] https://arxiv.org/abs/1012.2848 - Fully Flexible Views: Theory and Practice
[135] https://doi.org/10.1016/S0047-259X%2803%2900096-4 - A Well-Conditioned Estimator for Large-Dimensional Covariance Matrices
[136] https://doi.org/10.3905/jpm.2004.110 - Honey, I Shrunk the Sample Covariance Matrix
[137] https://doi.org/10.1093/biostatistics/kxm045 - Sparse Inverse Covariance Estimation with the Graphical Lasso
[138] https://doi.org/10.1016/j.physrep.2016.10.005 - Cleaning Large Correlation Matrices: Tools from Random Matrix Theory
[139] https://doi.org/10.1093/rfs/hhx052 - Nonlinear Shrinkage of the Covariance Matrix for Portfolio Selection: Markowitz Meets Goldilocks
[140] https://doi.org/10.1214/19-AOS1921 - Analytical Nonlinear Shrinkage of Large-Dimensional Covariance Matrices
[141] https://doi.org/10.1093/jjfinec/nbaa007 - The Power of (Non-)Linear Shrinking: A Review and Guide to Covariance Matrix Estimation
[142] https://www.msci.com/our-solutions/factor-investing/equity-factor-models - MSCI Barra Equity Factor Models
[143] https://doi.org/10.3905/jpm.2010.36.4.060 - The Properties of Equally Weighted Risk Contribution Portfolios
[146] https://doi.org/10.3905/jpm.2016.42.4.059 - Building Diversified Portfolios that Outperform Out of Sample
[147] https://doi.org/10.3905/jpm.2018.44.2.089 - Hierarchical Clustering-Based Asset Allocation
[148] https://doi.org/10.2139/ssrn.3237540 - The Hierarchical Equal Risk Contribution Portfolio
[149] https://doi.org/10.2139/ssrn.3469961 - A Robust Estimator of the Efficient Frontier
[150] https://github.com/PyPortfolio/PyPortfolioOpt - PyPortfolioOpt: Financial Portfolio Optimization in Python
[151] https://github.com/dcajasn/Riskfolio-Lib - Riskfolio-Lib: Portfolio Optimization and Quantitative Strategic Asset Allocation
[152] https://github.com/skfolio/skfolio - skfolio: Portfolio Optimization Built on scikit-learn
[153] https://doi.org/10.3905/jpm.1989.409211 - The Fundamental Law of Active Management
[154] https://doi.org/10.2469/faj.v58.n5.2468 - Portfolio Constraints and the Fundamental Law of Active Management
[155] https://doi.org/10.1111/jofi.12080 - Dynamic Trading with Predictable Returns and Transaction Costs
[156] https://doi.org/10.1561/2400000023 - Multi-Period Trading via Convex Optimization
[157] https://github.com/cvxgrp/cvxportfolio - cvxportfolio: Multi-Period Portfolio Optimization and Backtesting
[158] https://doi.org/10.3905/jpm.2024.50.8.117 - Markowitz Portfolio Construction at Seventy
[159] https://doi.org/10.1287/mnsc.2023.4695 - Deep Learning in Asset Pricing
[160] https://doi.org/10.1111/jofi.13298 - The Virtue of Complexity in Return Prediction
[162] https://www.nber.org/papers/w33351 - Artificial Intelligence Asset Pricing Models
[164] https://arxiv.org/abs/2608.07032 - Certified High-Dimensional Wasserstein Robust Portfolio Optimization
[165] https://doi.org/10.1016/0022-0531%2879%2990043-7 - Martingales and arbitrage in multiperiod securities markets
[166] https://doi.org/10.1016/0304-4149%2881%2990026-0 - Martingales and stochastic integrals in the theory of continuous trading
[167] https://doi.org/10.1007/BF01450498 - A general version of the fundamental theorem of asset pricing
[171] https://doi.org/10.1086/260062 - The Pricing of Options and Corporate Liabilities
[172] https://doi.org/10.2307/3003143 - Theory of Rational Option Pricing
[173] https://doi.org/10.1086/296025 - Prices of State-Contingent Claims Implicit in Option Prices
[174] https://doi.org/10.21314/JCF.1999.043 - Option valuation using the fast Fourier transform
[175] https://www.pearson.com/en-us/subject-catalog/p/options-futures-and-other-derivatives/P200000005938/9780136939979 - Options, Futures, and Other Derivatives (11th ed.)
[176] https://www.risk.net/derivatives/equity-derivatives/1500211/pricing-with-a-smile - Pricing with a Smile
[177] https://doi.org/10.1142/4694 - Mathematical Methods for Foreign Exchange: A Financial Engineer's Approach
[178] https://doi.org/10.2139/ssrn.1885032 - The Smile Calibration Problem Solved
[179] https://doi.org/10.1201/b16332 - Nonlinear Option Pricing
[180] https://doi.org/10.1093/rfs/6.2.327 - A Closed-Form Solution for Options with Stochastic Volatility with Applications to Bond and Currency Options
[181] https://doi.org/10.1016/0304-405X%2876%2990022-2 - Option pricing when underlying stock returns are discontinuous
[182] https://doi.org/10.1093/rfs/9.1.69 - Jumps and Stochastic Volatility: Exchange Rate Processes Implicit in Deutsche Mark Options
[183] https://doi.org/10.1023/A:1009703431535 - The Variance Gamma Process and Option Pricing
[185] https://doi.org/10.1201/9780203485217 - Financial Modelling with Jump Processes
[186] https://doi.org/10.1080/14697688.2017.1393551 - Volatility Is Rough
[187] https://doi.org/10.1080/14697688.2015.1099717 - Pricing under rough volatility
[188] https://doi.org/10.1111/mafi.12173 - The characteristic function of rough Heston models
[189] https://doi.org/10.1137/18M1170236 - Multifactor Approximation of Rough Volatility Models
[190] https://doi.org/10.1080/14697688.2020.1817974 - Deep learning volatility: a deep neural network perspective on pricing and calibration in (rough) volatility models
[191] https://arxiv.org/abs/2401.03345 - Volatility models in practice: Rough, Path-dependent or Markovian?
[192] https://arxiv.org/abs/2412.02135 - Unsupervised Learning-based Calibration Scheme for Rough Volatility Models
[193] https://doi.org/10.1080/14697688.2013.819986 - Arbitrage-free SVI volatility surfaces
[194] https://doi.org/10.1201/b19649 - Stochastic Volatility Modeling
[195] https://doi.org/10.1093/rfs/14.1.113 - Valuing American Options by Simulation: A Simple Least-Squares Approach
[196] https://doi.org/10.1073/pnas.1718942115 - Solving high-dimensional partial differential equations using deep learning
[197] https://doi.org/10.1080/14697688.2019.1571683 - Deep hedging
[198] https://doi.org/10.21314/JCF.2022.025 - Robust pricing and hedging via neural stochastic differential equations
[199] https://arxiv.org/abs/2501.06758 - Pricing American options under rough volatility using deep-signatures and signature-kernels
[200] https://arxiv.org/abs/2508.02759 - Hedging with memory: shallow and deep learning with signatures
[201] https://doi.org/10.1287/opre.1090.0780 - A Stochastic Model for Order Book Dynamics
[202] https://doi.org/10.1080/14697688.2013.803148 - Limit order books
[203] https://doi.org/10.1093/jjfinec/nbt003 - The Price Impact of Order Book Events
[204] https://doi.org/10.1142/S2382626615500057 - Hawkes Processes in Finance
[205] https://doi.org/10.1017/9781316659335 - Trades, Quotes and Prices: Financial Markets Under the Microscope
[206] https://doi.org/10.1109/TSP.2019.2907260 - DeepLOB: Deep Convolutional Neural Networks for Limit Order Books
[207] https://arxiv.org/abs/2502.15757 - TLOB: A Novel Transformer Model with Dual Attention for Price Trend Prediction with Limit Order Book Data
[208] https://arxiv.org/abs/2511.12563 - LOBERT: Generative AI Foundation Model for Limit Order Book Messages
[209] https://doi.org/10.1111/j.1540-6261.1984.tb03897.x - A Simple Implicit Measure of the Effective Bid-Ask Spread in an Efficient Market
[210] https://doi.org/10.2307/1913210 - Continuous Auctions and Insider Trading
[211] https://doi.org/10.1016/0304-405X%2885%2990044-3 - Bid, ask and transaction prices in a specialist market with heterogeneously informed traders
[212] https://doi.org/10.1111/j.1540-6261.1995.tb04054.x - One Security, Many Markets: Determining the Contributions to Price Discovery
[213] https://doi.org/10.1111/j.1540-6261.1996.tb04074.x - Liquidity, Information, and Infrequently Traded Stocks
[214] https://doi.org/10.1093/oso/9780195301649.001.0001 - Empirical Market Microstructure: The Institutions, Economics, and Econometrics of Securities Trading
[215] https://doi.org/10.1093/rfs/hhs053 - Flow Toxicity and Liquidity in a High-frequency World
[216] https://doi.org/10.1080/14697680903373692 - No-dynamic-arbitrage and market impact
[217] https://doi.org/10.1103/PhysRevX.1.021006 - Anomalous Price Impact and the Critical Nature of Liquidity in Financial Markets
[218] https://doi.org/10.1016/j.finmar.2012.09.001 - Optimal trading strategy and supply/demand dynamics
[219] https://doi.org/10.1080/14697688.2015.1040056 - A fully consistent, minimal model for non-linear market impact
[220] https://arxiv.org/abs/2411.13965 - Strict universality of the square-root law in price impact across stocks: a complete survey of the Tokyo stock exchange
[221] https://arxiv.org/abs/2502.16246 - The "double" square-root law: Evidence for the mechanical origin of market impact using Tokyo Stock Exchange data
[222] https://arxiv.org/abs/2506.07711 - The Subtle Interplay between Square-root Impact, Order Imbalance & Volatility: A Unifying Framework
[223] https://arxiv.org/abs/2610.10053 - On Bonart's interpretation of the Square-Root Impact Law
[224] https://doi.org/10.1016/0304-405X%2881%2990020-9 - Optimal dealer pricing under transactions and return uncertainty
[225] https://doi.org/10.1080/14697680701381228 - High-frequency trading in a limit order book
[226] https://doi.org/10.1007/s11579-012-0087-0 - Dealing with the inventory risk: a solution to the market making problem
[227] https://doi.org/10.1016/S1386-4181%2897%2900012-8 - Optimal control of execution costs
[228] https://doi.org/10.21314/JOR.2001.041 - Optimal execution of portfolio transactions
[229] https://doi.org/10.1080/14697680802595700 - Optimal execution strategies in limit order books with general shape functions
[230] https://doi.org/10.1201/b21350 - The Financial Mathematics of Market Liquidity: From Optimal Execution to Market Making
[231] https://doi.org/10.1142/10739 - Market Microstructure in Practice (2nd ed.)
[232] https://doi.org/10.1016/j.finmar.2013.06.006 - High frequency trading and the new market makers
[233] https://doi.org/10.1093/qje/qjv027 - The High-Frequency Trading Arms Race: Frequent Batch Auctions as a Market Design Response
[234] https://doi.org/10.1093/qje/qjab032 - Quantifying the High-Frequency Trading "Arms Race"
[235] https://www.sec.gov/files/rules/final/34-51808.pdf - Regulation NMS Final Rule (Release No. 34-51808; 17 CFR Parts 200, 201, 230, 240, 242, 249)
[236] https://www.sec.gov/files/rules/final/2024/34-101070.pdf - Regulation NMS: Minimum Pricing Increments, Access Fees, and Transparency of Better Priced Orders (Release No. 34-101070)
[237] https://www.sec.gov/files/rules/final/2026/34-107265_0.pdf - Rescission of Rules 611 and 610(e) of Regulation NMS (Release No. 34-107265)
[238] https://doi.org/10.1145/3419614.3423251 - Improved Price Oracles: Constant Function Market Makers
[239] https://doi.org/10.1109/SP40000.2020.00040 - Flash Boys 2.0: Frontrunning in Decentralized Exchanges, Miner Extractable Value, and Consensus Instability
[240] https://uniswap.org/whitepaper.pdf - Uniswap v2 Core
[241] https://uniswap.org/whitepaper-v3.pdf - Uniswap v3 Core
[242] https://arxiv.org/abs/2208.06046 - Automated Market Making and Loss-Versus-Rebalancing
[243] https://arxiv.org/abs/2305.14604 - Automated Market Making and Arbitrage Profits in the Presence of Fees
[244] https://github.com/Uniswap/v4-core/blob/main/docs/whitepaper/whitepaper-v4.pdf - Uniswap v4 Core
[245] https://arxiv.org/abs/2505.05113 - Loss-Versus-Rebalancing under Deterministic and Generalized block-times
[246] https://arxiv.org/abs/2508.08152 - Optimal Fees for Liquidity Provision in Automated Market Makers
[247] https://github.com/pfnet-research/pfhedge - PFHedge: PyTorch Framework for Deep Hedging
[248] https://github.com/rmcrkd/rough_bergomi - rough_bergomi: Python Implementation of the Rough Bergomi Model
[249] https://github.com/nkaz001/hftbacktest - hftbacktest: High-Frequency Trading and Market-Making Backtesting Tool
[250] https://github.com/jpmorganchase/abides-jpmc-public - ABIDES-JPMC: Agent-Based Interactive Discrete Event Simulation
[251] https://doi.org/10.1111/1467-9965.00068 - Coherent Measures of Risk
[252] https://doi.org/10.21314/jor.2000.038 - Optimization of Conditional Value-at-Risk
[253] https://doi.org/10.1016/S0378-4266%2802%2900271-6 - Conditional Value-at-Risk for General Loss Distributions
[254] https://doi.org/10.1111/1468-0300.00091 - Expected Shortfall: A Natural Coherent Alternative to Value at Risk
[255] https://doi.org/10.1214/16-aos1439 - Higher Order Elicitability and Osband's Principle
[256] https://www.bis.org/bcbs/publ/d457.htm - Minimum Capital Requirements for Market Risk (FRTB)
[257] https://openlibrary.org/books/OL30869499M - Quantitative Risk Management: Concepts, Techniques and Tools (Revised Edition)
[258] https://doi.org/10.1214/aos/1176343003 - Statistical Inference Using Extreme Order Statistics
[259] https://doi.org/10.1007/978-3-642-33483-2 - Modelling Extremal Events: for Insurance and Finance
[260] https://doi.org/10.1007/0-387-28678-0 - An Introduction to Copulas (2nd ed.)
[261] https://doi.org/10.3905/jfi.2000.319253 - On Default Correlation: A Copula Function Approach
[262] https://doi.org/10.2143/ast.40.1.2049222 - The Devil is in the Tails: Actuarial Mathematics and the Subprime Mortgage Crisis
[263] https://doi.org/10.1016/j.insmatheco.2007.02.001 - Pair-Copula Constructions of Multiple Dependence
[264] https://doi.org/10.1257/aer.20120555 - CoVaR
[265] https://doi.org/10.1093/rfs/hhw088 - Measuring Systemic Risk
[266] https://doi.org/10.1093/rfs/hhn098 - Market Liquidity and Funding Liquidity
[267] https://doi.org/10.1080/14697680802373975 - Liquidity Risk Theory and Coherent Measures of Risk
[268] https://doi.org/10.1080/14697688.2014.926019 - Stress Scenario Selection by Empirical Likelihood
[269] https://www.bis.org/bcbs/publ/d450.htm - Stress Testing Principles
[270] https://www.federalreserve.gov/supervisionreg/stress-tests-capital-planning.htm - Stress Tests and Capital Planning (CCAR and DFAST)
[271] https://doi.org/10.1002/j.1538-7305.1956.tb03809.x - A New Interpretation of Information Rate
[272] https://doi.org/10.1016/S1872-0978%2806%2901009-X - The Kelly Criterion in Blackjack, Sports Betting, and the Stock Market
[273] https://doi.org/10.1142/7598 - The Kelly Capital Growth Investment Criterion: Theory and Practice
[274] https://doi.org/10.1111/j.1467-9965.1993.tb00044.x - Optimal Investment Strategies for Controlling Drawdowns
[275] https://doi.org/10.1142/S0219024905002767 - Drawdown Measure in Portfolio Optimization
[276] https://doi.org/10.1111/1468-0262.00152 - A Reality Check for Data Snooping
[277] https://doi.org/10.1198/073500105000000063 - A Test for Superior Predictive Ability
[278] https://doi.org/10.1111/j.1468-0262.2005.00615.x - Stepwise Multiple Testing as Formalized Data Snooping
[279] https://doi.org/10.3905/jpm.2014.40.5.094 - The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and Non-Normality
[280] https://doi.org/10.1090/noti1105 - Pseudo-Mathematics and Financial Charlatanism: The Effects of Backtest Overfitting on Out-of-Sample Performance
[281] https://doi.org/10.21314/JCF.2016.322 - The Probability of Backtest Overfitting
[282] https://doi.org/10.3905/jpm.2015.42.1.013 - Backtesting
[283] https://doi.org/10.1093/rfs/hhv059 - ... and the Cross-Section of Expected Returns
[284] https://openlibrary.org/books/OL26950595M - Advances in Financial Machine Learning
[285] https://arxiv.org/abs/2608.23808 - Equity Strategy Backtesting: Luck or Edge? The MinervaScore as a Statistical Robustness Grade
[286] https://arxiv.org/abs/2611.14539 - Can a Search Hold Its Own Bar? In-Loop Deflation and Its Exploits in Autonomous Strategy Discovery
[287] https://openlibrary.org/books/OL27195689M - Efficiently Inefficient: How Smart Money Invests and Market Prices Are Determined
[288] https://doi.org/10.3386/w14465 - What Happened to the Quants in August 2007? Evidence from Factors and Transactions Data
[289] https://doi.org/10.1016/j.jbankfin.2014.05.021 - Stability Analysis of Financial Contagion Due to Overlapping Portfolios
[290] https://doi.org/10.1080/0015198X.2019.1600955 - The Impact of Crowding in Alternative Risk Premia Investing
[291] https://doi.org/10.1093/rfs/hhz085 - A Transaction-Cost Perspective on the Multitude of Firm Characteristics
[292] https://doi.org/10.1093/rfs/hhab117 - Comomentum: Inferring Arbitrage Activity from Return Correlations
[293] https://doi.org/10.1093/rfs/hhj020 - Pairs Trading: Performance of a Relative-Value Arbitrage Rule
[294] https://doi.org/10.1080/14697680903124632 - Statistical Arbitrage in the US Equities Market
[295] https://openlibrary.org/books/OL7617582M - Pairs Trading: Quantitative Methods and Analysis
[296] https://doi.org/10.1142/S021902491550020X - Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit
[297] https://doi.org/10.1111/joes.12153 - Statistical Arbitrage Pairs Trading Strategies: Review and Outlook
[298] https://arxiv.org/abs/2508.14762 - Statistical Arbitrage in Options Markets by Graph Learning and Synthetic Long Positions
[299] https://arxiv.org/abs/2611.34209 - Graph-Informed Deep Factor Model for Statistical Arbitrage
[300] https://doi.org/10.1111/j.1540-6261.1993.tb04702.x - Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency
[301] https://doi.org/10.1016/j.jfineco.2011.11.003 - Time Series Momentum
[302] https://doi.org/10.1016/j.jfineco.2014.11.010 - Momentum Has Its Moments
[303] https://doi.org/10.1016/j.jfineco.2015.12.002 - Momentum Crashes
[304] https://doi.org/10.3905/jpm.2017.44.1.015 - A Century of Evidence on Trend-Following Investing
[305] https://doi.org/10.1111/jofi.12513 - Volatility-Managed Portfolios
[306] https://openlibrary.org/books/OL29551041M - Systematic Trading: A Unique New Method for Designing Trading and Investing Systems
[307] https://arxiv.org/abs/2412.12516 - Enhanced Momentum with Momentum Transformers
[308] https://doi.org/10.1093/rfs/hhr068 - Common Risk Factors in Currency Markets
[309] https://doi.org/10.1016/j.jfineco.2017.11.002 - Carry
[310] https://openlibrary.org/books/OL25983722M - Expected Returns: An Investor's Guide to Harvesting Market Rewards
[311] https://www.aqr.com/Insights/Research/Books/Investing-Amid-Low-Expected-Returns - Investing Amid Low Expected Returns: Making the Most When Markets Offer the Least
[312] https://doi.org/10.1093/rfs/hhn038 - Variance Risk Premiums
[313] https://doi.org/10.1093/rfs/hhp008 - Expected Stock Returns and Variance Risk Premia
[314] https://doi.org/10.1111/j.1540-6261.2009.01467.x - The Price of Correlation Risk: Evidence from Equity Options
[315] https://doi.org/10.1016/j.jfineco.2016.04.003 - The Price of Variance Risk
[316] https://openlibrary.org/books/OL27589621M - Volatility Trading (2nd ed.)
[317] https://arxiv.org/abs/2608.20020 - The Reconfiguration Premium: Co-movement Structure as an Unspanned Dimension of the Variance Risk Premium
[318] https://doi.org/10.1111/0022-1082.00401 - Characteristics of Risk and Return in Risk Arbitrage
[319] https://doi.org/10.2307/2491062 - Post-Earnings-Announcement Drift: Delayed Price Response or Risk Premium?
[320] https://www.aqr.com/Insights/Research/White-Papers/A-Half-Century-of-Macro-Momentum - A Half Century of Macro Momentum
[321] https://doi.org/10.1007/978-3-030-02792-6 - 151 Trading Strategies
[322] https://openlibrary.org/books/OL33824468M - Advanced Portfolio Management: A Quant's Guide for Fundamental Investors
[323] https://openlibrary.org/books/OL57534791M - The Elements of Quantitative Investing
[324] https://www.routledge.com/Quantitative-Equity-Portfolio-Management-Modern-Techniques-and-Applications/Qian-Hua-Sorensen/p/book/9781584885580 - Quantitative Equity Portfolio Management: Modern Techniques and Applications
[325] https://ocw.mit.edu/courses/18-s096-topics-in-mathematics-with-applications-in-finance-fall-2013 - MIT 18.S096: Topics in Mathematics with Applications in Finance
[326] https://www.aqr.com/Insights/Datasets - AQR Factor and Risk Premia Data Library
[327] https://github.com/QuantConnect/Lean - QuantConnect LEAN Algorithmic Trading Engine
[328] https://github.com/nautechsystems/nautilus_trader - NautilusTrader
[329] https://github.com/polakowo/vectorbt - VectorBT
[330] https://github.com/mementum/backtrader - Backtrader
[331] https://github.com/stefan-jansen/zipline-reloaded - Zipline Reloaded
[332] https://doi.org/10.1093/biomet/68.1.165 - Fractional differencing
[334] https://doi.org/10.3905/jfds.2022.1.098 - Meta-Labeling: Theory and Framework
[335] https://arxiv.org/abs/2009.11189 - Qlib: An AI-oriented Quantitative Investment Platform
[336] https://github.com/microsoft/qlib - microsoft/qlib: AI-oriented Quantitative Investment Platform
[337] https://github.com/microsoft/RD-Agent - microsoft/RD-Agent: Automated Research and Development
[338] https://github.com/fracdiff/fracdiff - fracdiff: Super-fast Fractional Differentiation
[339] https://doi.org/10.1016/j.jeconom.2020.07.009 - Autoencoder Asset Pricing Models
[340] https://doi.org/10.1561/500000064 - Financial Machine Learning
[341] https://doi.org/10.1093/rfs/hhz123 - Dissecting Characteristics Nonparametrically
[342] https://doi.org/10.1145/2939672.2939785 - XGBoost: A Scalable Tree Boosting System
[343] https://papers.nips.cc/paper/6907-lightgbm-a-highly-efficient-gradient-boosting-decision-tree.pdf - LightGBM: A Highly Efficient Gradient Boosting Decision Tree
[344] https://papers.nips.cc/paper/7898-catboost-unbiased-boosting-with-categorical-features - CatBoost: unbiased boosting with categorical features
[345] https://doi.org/10.1002/for.2543 - Benchmark dataset for mid-price forecasting of limit order book data with machine learning methods
[347] https://github.com/zcakhaa/DeepLOB-Deep-Convolutional-Neural-Networks-for-Limit-Order-Books - DeepLOB Official Code Repository
[348] https://arxiv.org/abs/2003.00130 - Transformers for Limit Order Books
[349] https://doi.org/10.1080/14697688.2019.1622295 - Universal features of price formation in financial markets: perspectives from deep learning
[350] https://doi.org/10.1111/mafi.12413 - Deep order flow imbalance: Extracting alpha at multiple horizons from the limit order book
[351] https://arxiv.org/abs/2405.18938 - HLOB -- Information Persistence and Structure in Limit Order Books
[352] https://arxiv.org/abs/2502.09172 - LOB-Bench: Benchmarking Generative AI for Finance -- an Application to Limit Order Book Data
[353] https://arxiv.org/abs/1603.03788 - A Primer on the Signature Method in Machine Learning
[354] https://arxiv.org/abs/1912.09363 - Temporal Fusion Transformers for Interpretable Multi-horizon Time Series Forecasting
[355] https://arxiv.org/abs/2211.14730 - A Time Series is Worth 64 Words: Long-term Forecasting with Transformers
[356] https://arxiv.org/abs/2312.00752 - Mamba: Linear-Time Sequence Modeling with Selective State Spaces
[357] https://arxiv.org/abs/2402.18959 - MambaStock: Selective state space model for stock prediction
[358] https://arxiv.org/abs/2410.03707 - Mamba Meets Financial Markets: A Graph-Mamba Approach for Stock Price Prediction
[359] https://arxiv.org/abs/2502.06707 - FinMamba: Market-Aware Graph Enhanced Multi-Level Mamba for Stock Movement Prediction
[360] https://arxiv.org/abs/2310.10688 - A decoder-only foundation model for time-series forecasting
[361] https://arxiv.org/abs/2403.07815 - Chronos: Learning the Language of Time Series
[362] https://arxiv.org/abs/2402.02592 - Unified Training of Universal Time Series Forecasting Transformers
[363] https://arxiv.org/abs/2508.02739 - Kronos: A Foundation Model for the Language of Financial Markets
[364] https://arxiv.org/abs/2508.19609 - FinCast: A Foundation Model for Financial Time-Series Forecasting
[365] https://arxiv.org/abs/2608.03259 - FinVerse: Toward More Realistic Evaluation for Financial Time-Series Forecasting
[366] https://ojs.aaai.org/index.php/AAAI/article/view/16075 - Stock Selection via Spatiotemporal Hypergraph Attention Network: A Learning to Rank Approach
[367] https://arxiv.org/abs/2312.15235 - MASTER: Market-Guided Stock Transformer for Stock Price Forecasting
[368] https://arxiv.org/abs/2402.06633 - MDGNN: Multi-Relational Dynamic Graph Neural Network for Comprehensive and Dynamic Stock Investment Prediction
[369] https://doi.org/10.3905/jfds.2019.1.1.014 - Rethinking Alternative Data in Institutional Investment
[370] https://doi.org/10.1093/rfs/hhy081 - Big Data as a Governance Mechanism
[371] https://doi.org/10.1007/978-3-030-41068-1 - Machine Learning in Finance: From Theory to Practice
[372] https://github.com/stefan-jansen/machine-learning-for-trading - machine-learning-for-trading (Companion Code Repository)
[373] https://github.com/chaozhang-ox/Course-ML4Finance - Course-ML4Finance: Graduate Machine Learning for Finance
[374] https://doi.org/10.1145/1143844.1143929 - Reinforcement Learning for Optimized Trade Execution
[375] https://arxiv.org/abs/1804.04216 - Market Making via Reinforcement Learning
[376] https://arxiv.org/abs/2003.01820 - Robust Market Making via Adversarial Reinforcement Learning
[377] https://arxiv.org/abs/1812.06600 - Double Deep Q-Learning for Optimal Execution
[378] https://doi.org/10.1111/mafi.12382 - Recent Advances in Reinforcement Learning in Finance
[379] https://arxiv.org/abs/2011.09607 - FinRL: A Deep Reinforcement Learning Library for Automated Stock Trading in Quantitative Finance
[380] https://github.com/AI4Finance-Foundation/FinRL - AI4Finance-Foundation/FinRL
[381] https://arxiv.org/abs/2407.10903 - Hedging Beyond the Mean: A Distributional Reinforcement Learning Perspective for Hedging Portfolios with Structured Products
[382] https://arxiv.org/abs/2505.12759 - Your Offline Policy is Not Trustworthy: Bilevel Reinforcement Learning for Sequential Portfolio Optimization
[383] https://doi.org/10.1111/j.1540-6261.2010.01625.x - When Is a Liability Not a Liability? Textual Analysis, Dictionaries, and 10-Ks
[384] https://arxiv.org/abs/1908.10063 - FinBERT: Financial Sentiment Analysis with Pre-trained Language Models
[385] https://arxiv.org/abs/2109.00122 - FinQA: A Dataset of Numerical Reasoning over Financial Data
[386] https://arxiv.org/abs/2303.17564 - BloombergGPT: A Large Language Model for Finance
[387] https://arxiv.org/abs/2306.06031 - FinGPT: Open-Source Financial Large Language Models
[388] https://doi.org/10.1016/j.jfineco.2026.104335 - Can ChatGPT Forecast Stock Price Movements? Return Predictability and Large Language Models
[389] https://arxiv.org/abs/2407.17866 - Financial Statement Analysis with Large Language Models
[390] https://arxiv.org/abs/2402.12659 - FinBen: A Holistic Financial Benchmark for Large Language Models
[391] https://arxiv.org/abs/2311.06602 - BizBench: A Quantitative Reasoning Benchmark for Business and Finance
[392] https://arxiv.org/abs/2503.16252 - Fin-R1: A Large Language Model for Financial Reasoning through Reinforcement Learning
[393] https://arxiv.org/abs/1904.12066 - ABIDES: Towards High-Fidelity Market Simulation for AI Research
[395] https://arxiv.org/abs/2210.09897 - Learning to simulate realistic limit order book markets from data as a World Agent
[396] https://arxiv.org/abs/2311.13743 - FinMem: A Performance-Enhanced LLM Trading Agent with Layered Memory and Character Design
[397] https://arxiv.org/abs/2402.18485 - A Multimodal Foundation Agent for Financial Trading: Tool-Augmented, Diversified, and Generalist
[398] https://arxiv.org/abs/2407.06567 - FinCon: A Synthesized LLM Multi-Agent System with Conceptual Verbal Reinforcement for Enhanced Financial Decision Making
[399] https://arxiv.org/abs/2412.20138 - TradingAgents: Multi-Agents LLM Financial Trading Framework
[400] https://arxiv.org/abs/2404.00806 - Algorithmic Collusion by Large Language Models
[401] https://www.nber.org/papers/w34054 - AI-Powered Trading, Algorithmic Collusion, and Price Efficiency
[402] https://arxiv.org/abs/1907.06673 - Quant GANs: Deep Generation of Financial Time Series
[403] https://arxiv.org/abs/2006.05421 - Conditional Sig-Wasserstein GANs for Time Series Generation
[404] https://arxiv.org/abs/2102.03657 - Neural SDEs as Infinite-Dimensional GANs
[405] https://arxiv.org/abs/2203.01664 - Tail-GAN: Learning to Simulate Tail Risk Scenarios
[406] https://arxiv.org/abs/2309.01472 - FinDiff: Diffusion Models for Financial Tabular Data Generation
[407] https://arxiv.org/abs/2503.04164 - CoFinDiff: Controllable Financial Diffusion Model for Time Series Generation
[408] https://arxiv.org/abs/2608.13096 - FlowLOB: Efficient and Controllable Limit Order Book Generation with Flow Matching
[409] https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm - Supervisory Letter SR 26-2: Revised Guidance on Model Risk Management
[410] https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html - OCC Bulletin 2026-13: Model Risk Management: Revised Guidance
[411] https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689 - Regulation (EU) 2024/1689 (Artificial Intelligence Act)
[412] https://www.fsb.org/2024/11/the-financial-stability-implications-of-artificial-intelligence - The Financial Stability Implications of Artificial Intelligence
[413] https://www.bis.org/publ/work1194.htm - Intelligent financial system: how AI is transforming finance
[414] https://www.bis.org/publ/arpdf/ar2024e3.htm - Annual Economic Report 2024, Chapter III: Artificial intelligence and the economy: implications for central banks
[415] https://www.finra.org/rules-guidance/notices/24-09 - Regulatory Notice 24-09: Regulatory Obligations When Using Generative AI and Large Language Models
[416] https://www.bankofengland.co.uk/report/2024/artificial-intelligence-in-uk-financial-services-2024 - Artificial intelligence in UK financial services - 2024
[417] https://doi.org/10.1093/rfs/hhy131 - Replicating Anomalies
[418] https://doi.org/10.1111/jofi.12365 - Does Academic Research Destroy Stock Return Predictability?
[419] https://doi.org/10.1111/jofi.13249 - Is There a Replication Crisis in Finance?
[420] https://doi.org/10.3905/jfds.2019.1.064 - A Backtesting Protocol in the Era of Machine Learning
[422] https://doi.org/10.1093/rfs/hhv063 - A Taxonomy of Anomalies and Their Trading Costs
[424] https://doi.org/10.1111/jofi.12951 - False (and Missed) Discoveries in Financial Economics
[426] https://doi.org/10.1080/14697688.2022.2098810 - When Do Systematic Strategies Decay?
[427] https://doi.org/10.1111/jofi.13036 - The Limits of p-Hacking: Some Thought Experiments
[428] https://doi.org/10.1016/j.jfineco.2020.02.012 - What You See Is Not What You Get: The Costs of Trading Market Anomalies
[429] https://arxiv.org/abs/2212.10317 - Does Peer-Reviewed Research Help Predict Stock Returns?
[431] https://doi.org/10.1287/mnsc.2022.4449 - Machine Learning vs. Economic Restrictions: Evidence from Stock Return Predictability
[432] https://ssrn.com/abstract=5239006 - Simplified: A Closer Look at the Virtue of Complexity in Return Prediction
[433] https://www.nber.org/papers/w34104 - Seemingly Virtuous Complexity in Return Prediction
[434] https://doi.org/10.3386/w31689 - Complexity in Factor Pricing Models
[435] https://arxiv.org/abs/2207.08815 - Why do tree-based models still outperform deep learning on typical tabular data?
[436] https://doi.org/10.1016/j.inffus.2021.11.011 - Tabular Data: Deep Learning is Not All You Need
[437] https://doi.org/10.1093/rfs/hhm014 - A Comprehensive Look at the Empirical Performance of Equity Premium Prediction
[438] https://doi.org/10.3905/jpm.2018.44.6.120 - The 10 Reasons Most Machine Learning Funds Fail
[439] https://doi.org/10.1007/s13571-024-00322-2 - Rough Volatility: Fact or Artefact?
[440] https://doi.org/10.1080/14697688.2022.2081592 - Empirical analysis of rough and classical stochastic volatility models to the SPX and VIX markets
[441] https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4174538 - Does the Term-Structure of Equity At-the-Money Skew Really Follow a Power Law?
[442] https://doi.org/10.1111/mafi.12352 - Is Volatility Rough?
[443] https://doi.org/10.1111/1468-036X.00125 - Risk Management Lessons from Long-Term Capital Management
[444] https://doi.org/10.1257/jep.13.2.189 - Hedge Funds and the Collapse of Long-Term Capital Management
[445] https://www.wired.com/2009/02/wp-quant - Recipe for Disaster: The Formula That Killed Wall Street
[446] https://doi.org/10.1177/0306312713517157 - 'The Formula That Killed Wall Street': The Gaussian Copula and Modelling Practices in Investment Banking
[448] https://doi.org/10.1016/S0378-4266%2802%2900263-7 - The emperor has no clothes: Limits to risk modelling
[449] https://doi.org/10.1017/CBO9780511615337.008 - Correlation and Dependence in Risk Management: Properties and Pitfalls
[450] https://doi.org/10.1111/j.1467-9965.2006.00281.x - Model Uncertainty and its Impact on the Pricing of Derivative Instruments
[451] https://www.sec.gov/files/marketevents-report.pdf - Findings Regarding the Market Events of May 6, 2010
[452] https://doi.org/10.1111/jofi.12498 - The Flash Crash: High-Frequency Trading in an Electronic Market
[454] https://doi.org/10.1080/0015198X.2021.1905877 - Volmageddon and the Failure of Short Volatility Products
[455] https://www.bis.org/publ/qtrpdf/r_qt1803.pdf - The equity market turbulence of 5 February - the role of exchange-traded volatility products (in Volatility is back)
[456] https://doi.org/10.2469/faj.v68.n4.6 - Exchange-Traded Funds, Market Structure, and the Flash Crash
[457] https://arxiv.org/abs/2111.09192 - Impermanent Loss in Uniswap v3
[458] https://doi.org/10.1109/SP46214.2022.9833734 - Quantifying Blockchain Extractable Value: How Dark is the Forest?
[459] https://arxiv.org/abs/2405.01329 - Decentralization of Ethereum's Builder Market
[460] https://arxiv.org/abs/2309.17322 - Assessing Look-Ahead Bias in Stock Return Predictions Generated By GPT Sentiment Analysis
[461] https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4754678 - Lookahead Bias in Pretrained Language Models
[462] https://doi.org/10.1146/annurev-economics-120925-105620 - Large Language Models: An Applied Econometric Framework
[463] https://arxiv.org/abs/2611.18934 - Short Windows, Unmodelled Costs, Unknown Cutoffs: A Pre-Registered Evidence Audit of 91 LLM Trading Papers
[464] https://arxiv.org/abs/2605.28359 - KTD-FIN: A Memory-Controlled Benchmark for LLM Trading Agents on Stock Markets
[465] https://arxiv.org/abs/2510.02209 - StockBench: Can LLM Agents Trade Stocks Profitably In Real-world Markets?
[466] https://arxiv.org/abs/2603.27539 - Toward Reliable Evaluation of LLM-Based Financial Multi-Agent Systems: Taxonomy, Coordination Primacy, and Cost Awareness
[467] https://arxiv.org/abs/2311.11944 - FinanceBench: A New Benchmark for Financial Question Answering
[468] https://arxiv.org/abs/2508.05201 - FAITH: A Framework for Assessing Intrinsic Tabular Hallucinations in Finance
[469] https://arxiv.org/abs/2603.29086 - Realistic Market Impact Modeling for Reinforcement Learning Trading Environments
[470] https://doi.org/10.1093/rfs/hhag010 - Algorithmic Pricing and Liquidity in Securities Markets
