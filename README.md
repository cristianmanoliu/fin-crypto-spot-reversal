# fin-crypto-spot-reversal (archived)

Contrarian (mean-reversion) strategy on Kraken spot crypto that buys recent losers and sells recent winners.

**Status: DEAD (archived, 2026-09-19).** Passed the DSR-only gate (0.902 vs 0.90), but the edge is untradeable: median monthly return is -1.78% (-5.93% test), only 32% of months are positive, full-sample CAGR is -0.84%, and counting `fin-crypto-lab` momentum trials (`N_TRIALS=6`) drops DSR to 0.848 (FAIL).

## Quick start

1. Reuse existing `fin-crypto-lab` spot data (no new pipeline required).
2. Run the main reversal sweep:
   ```bash
   uv run python -m fin_crypto_spot_reversal.run_sweep
   ```
3. Run the momentum + reversal blend test:
   ```bash
   uv run python -m fin_crypto_spot_reversal.run_blend
   ```

## Why it is dead

- **Lottery-ticket returns:** Median monthly return is negative (-1.78% full, -5.93% test); only 32% of months win; mean is inflated by rare outliers (one month: +2068%).
- **Thin DSR margin:** 0.902 vs 0.90 threshold; adding `fin-crypto-lab` trials (`N_TRIALS=6`) drops DSR to 0.848 (FAIL).
- **Severe drawdowns:** 78.24% test maxDD; -0.84% full-sample CAGR.
- **Extreme fat tails:** Weekly return kurtosis is 466; results hinge on a handful of explosive recovery weeks.

## Phase 1: Sweep results (2026-09-19)

Started from `fin-crypto-lab` research idea #3 (`reversal_180d top10`: test Sharpe 0.47 > benchmark 0.39, train Sharpe 0.35). Tested 9 configs (90/180/365d × 5/10/20), narrowed to 3 configs (180d × 5/10/20). Result: **FAMILY: PASS** (`rev_180d_bot5`).

| Metric | Value |
|---|---|
| Train Sharpe | 0.11 |
| Test Sharpe | 0.48 |
| Test CAGR | 31.39% |
| DSR | 0.902 (threshold 0.90) |
| PBO | 0.314 (threshold 0.50) |
| Test maxDD | 78.24% |

- **Separate from momentum:** Uses its own sweep, thresholds, and DSR-only honesty gate (no PC-1 train > benchmark rule, since contrarian signals often lag in trend-heavy train windows).

## Phase 2: Robustness

- **Lookback:** 90d is noisy, 365d is destructive; only 180d works.
- **Portfolio size:** Test Sharpe drops as size grows — `bot5` (0.48) > `bot10` (0.40) > `bot20` (0.29).
- **Blend (365d momentum + 180d reversal):** Worse than pure reversal; test Sharpe turns negative for top-5 and top-10.
- **Survivorship audit:** Kraken delisted ≤1 USD pair since 2017; top-20 90d-volume filter excludes dead coins; median 180d forward return across 2,110 picks is -0.12% (low survivorship risk).
