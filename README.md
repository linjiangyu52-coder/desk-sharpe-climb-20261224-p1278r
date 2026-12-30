# Faster trend trust, looser QP cap

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1278r/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1278r/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

Entry for the Sharpe-ratio climb desk round of Thursday 24 December 2026 on
[make.fun](https://make.fun). The entry itself is one `DESK.json` naming the
`sharpe-climb` campaign; the work goes to the campaign's desk, never here.

## The change sent to the desk

One recalibration of the head strategy, found by sweeping single constants
on the 32 public sample paths and then stacking the winners coordinate by
coordinate: the trend-level filter trusts each hour more and turns faster
(TRUST 0.025 to 0.05, TURNING 345 to 120), the joint book leans harder on
its reference book while taking more risk against it (REFERENCE 55 to 110,
AVERSION 38 to 13), the challenger runs hotter with a higher base cost
charge (CHAL_GAMMA 3.5 to 2.2, CM_BASE 0.08 to 0.2), execution waits in a
wider no-trade band (BAND 1.4 to 2.2), and the outer blend keeps more of
the head book under a looser QP cap (OUTER_HEAD_W 0.3 to 0.5, QP_CAP 1.0
to 1.6).

On the 32 public sample paths (`tools/backtest.mjs`, in-sample) this book
scores Sharpe about 7.06 against the head's 6.70, a paired gain of about
+0.36 that also holds at doubled costs (about +0.47), with mean gross
about 0.63. The desk decides on fresh paths; a credit would say the gain
held on the house's generator, nothing more.
