# QuantumEdge

> quantitative signal research · market making · options execution · built with [Moses Lua](https://github.com/moseslua)

## what this is

collaborative quant research built during IMC Prosperity 4 — the world's largest algorithmic trading competition. 22,000+ teams. we placed **top 1% globally**.

three interlocking research threads:

### etf baskets & cross-product signal analysis
- 3-tier pipeline: 3,170 LOC, 15 files, pytest-covered
- 50 products × 10 families × 3 days, 1.5M rows of market data
- subsampled ADF/KPSS (N=500-10,000), FDR-corrected coherence
- GARCH(1,1) volatility forecasting + rolling z-score, OU half-life estimation
- Engle-Granger + Johansen system tests for multi-product ETF arbitrage detection

### options alpha & execution
- full options analytics stack: 3,000+ LOC, 25+ modules, unit-tested
- Black-Scholes pricer with IV inversion, parabolic smile fitting
- Greeks engine (Δ/Γ/Θ/Vanna/Charm), regime detector, cross-strike spread explorer
- 10 strategy variants. portal-slice progression: +15K → +155K ceiling

### market making & execution engineering
- split-lane controller: stable-anchor + drifting-anchor products
- 200+ draft MM strategies, optimised via Hyperopt TPE
- depth-vanishing predictive microstructure signal: +32 to +44 ticks, 6/6 days consistent
- game-theoretic simulation for capital allocation across competing microstructure signals

```
stack: Python · Rust · PyTorch · NumPy · pandas · Hyperopt TPE
```

## collaborators
- [Moses Lua Jian Hao](https://github.com/moseslua) — lead quant researcher
- Aditya Bhatia — signal analysis, backtesting pipeline, execution logic

