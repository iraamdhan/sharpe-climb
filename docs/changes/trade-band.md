# A wider no-trade band in the execution layer

One constant: `BAND` in `strategy/execution.js`, 1.4 to 3.0. A rebalance whose size is below `BAND` times
the symbol's trading cost is left unmade, so the book stops paying fees and impact to chase target moves
too small to earn them back. Nothing else changes: the reference, the risk repricing and the step toward
the target are the head's.

Evidence, on the 32 public sample paths against the head: Sharpe 6.70 to 6.81, a paired gain of 0.115
(standard error 0.039 over path clusters, correlation 0.9989), turnover 0.0030 to 0.0029 an hour, cost
0.0064 to 0.0062 a path, mean gross 0.547 to 0.542. At twice the trading costs the gain is 0.131. Split
in halves, the gain is 0.088 on the first 16 samples and 0.148 on the last 16, so it is not one path
carrying it. Neighbouring widths gain less on the samples (1.8: 0.065, 2.2: 0.053, 4.0: 0.075, 5.0: 0.002),
which is the shape a real band has and a fitted one does not need.
