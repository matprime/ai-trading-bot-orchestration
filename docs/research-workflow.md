# Research Workflow

The goal is to spend capital only on strategies that have earned it, and to stop quickly on those that have not.

```mermaid
flowchart LR
    H[Hypothesis] --> S[Shadow execution]
    S --> V{Viability criteria met?}
    V -->|yes| L[Small live test]
    V -->|no| R[Retire and document]
    L --> V2{Still viable live?}
    V2 -->|yes| SC[Scale carefully]
    V2 -->|no| R
```

## 1. Hypothesis

Each strategy starts as a written hypothesis: where the edge is expected to come from, what market conditions it needs and what would prove it wrong.

## 2. Shadow Execution

Strategies first run as shadow observers on live market data with simulated orders. Shadow results account for fees, slippage and executable prices rather than mid prices, so that a shadow profit is a realistic estimate of a live one.

Historical replay is used alongside shadow runs to test variations without waiting for new data.

## 3. Viability Criteria

Every strategy is measured against criteria fixed before testing:

- A minimum net profit per month at a reference capital size
- A maximum acceptable loss for the test
- A limit on how long a strategy may run with no net-positive trades

A strategy that misses any of these is a candidate for retirement, however promising it looked on paper.

## 4. Small Live Test

A strategy that passes in shadow mode goes live with small capital and hard loss caps, to confirm that real execution matches the shadow estimate.

## 5. Retirement

Retired strategies and bots are not deleted. They are stopped, archived and recorded with the evidence that ended them. This record prevents the same idea from being retried without new information and is often the most valuable research output.

## Measuring the Work

Daily digests and backlog history give a continuous, dated record of what was tried, what changed and why. Every live change can be traced back to the evidence and approval behind it.
