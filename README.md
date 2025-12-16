# Reinforcement Learning for Optimal Trade Execution

This repository implements an optimal trade execution problem using **reinforcement learning**, formulated as a **finite-horizon Markov Decision Process (MDP)** and solved via **tabular Q-learning**.  
The objective is to liquidate a fixed inventory over a discrete time horizon while accounting for **stochastic price dynamics**, **market impact**, and **risk exposure**.

Performance is evaluated against standard execution benchmarks using **risk-adjusted metrics**, primarily the **Sharpe ratio**.

---

## Problem Overview

At each discrete time step, an agent decides how many shares to sell given:

- Remaining time
- Remaining inventory
- Current discretized price state

The environment simulates:
- Stochastic price evolution
- Execution impact
- Rewards based on executed trades

The learned policy is evaluated using risk-adjusted performance measures.

---

## Core Framework

**State Space**
- Time remaining
- Inventory remaining
- Discretized price bucket
  
**Action Space**
- Sell a ∈ {0, 1, 2, 3, 4, 5} shares

**Reward**
- Execution revenue minus market impact costs

**Transition**
- Stochastic price update
- Deterministic inventory update

**Learning Algorithm**
- Tabular Q-learning (finite horizon)
- Learning rate (alpha = 0.05)
- Discount factor (gamma = 1.0)

---

## Environments Implemented

Four execution environments are implemented to study how market structure affects optimal execution behavior:

### 1. Base Linear-Impact Environment
- Linear temporary market impact
- Moderate price volatility
- Serves as the baseline environment

### 2. AC-Like (Almgren–Chriss Inspired) Environment
- Stronger temporary impact
- Small permanent impact component
- Encourages smoother execution paths

### 3. High-Volatility Environment
- Elevated stochastic price noise
- Tests robustness under execution risk
- Incentivizes early liquidation

### 4. Cubic-Impact + Softmax Exploration Environment
- Nonlinear (convex) temporary impact
- Penalizes large trades more heavily
- Softmax action selection improves exploration and convergence stability

---

## Benchmarks

The learned RL strategy is compared against:

- **All-at-Once Execution**  
  Immediate liquidation at the initial time step

- **Constant-Rate Execution**  
  Uniform liquidation over the entire horizon

These benchmarks provide interpretable baselines for economic comparison.

---

## Evaluation Metrics

- **Total execution reward**
- **Reward variance**
- **Sharpe ratio (primary metric)**

All results are reported over multiple simulated episodes to assess stability and robustness.

---

## Key Results Summary

- Across all environments, the **all-at-once benchmark consistently achieves the highest Sharpe ratio**
- RL policies adapt execution paths sensibly but remain **volatility-dominated**
- Increased market impact encourages smoother liquidation but does not overturn the economic dominance of early execution
- Softmax exploration improves learning stability but does not change the optimal economic conclusion

These results align with classical execution theory:  
> In volatility-dominated markets, minimizing time-in-market is the primary concern.

---

## References

Hambly, B. M., Xu, R., & Yang, H. (2021).  
*Recent Advances in Reinforcement Learning in Finance*.  
Available at SSRN: https://ssrn.com/abstract=3971071
