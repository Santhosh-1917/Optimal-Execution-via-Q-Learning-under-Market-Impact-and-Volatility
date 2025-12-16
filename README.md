Reinforcement Learning for Optimal Trade Execution

This project implements a finite-horizon optimal execution problem as a Markov Decision Process (MDP) and solves it using tabular Q-learning. The goal is to liquidate a fixed inventory over a discrete time horizon while accounting for stochastic price dynamics and market impact. Performance is compared against standard execution benchmarks using risk-adjusted metrics (Sharpe ratio).

What’s in here

Core idea

At each time step, an agent chooses how many shares to sell (discrete action) given:
	•	remaining time
	•	remaining inventory
	•	current discretized price state

The environment returns:
	•	next price state (stochastic + impact)
	•	reward = execution revenue minus impact costs

Environments implemented

Four environments are included to study how execution behavior changes under different market frictions:
	1.	Base Linear-Impact Environment
	•	linear temporary impact
	•	moderate volatility
	•	baseline required by the assignment
	2.	AC-Like (Almgren–Chriss-inspired) Environment
	•	stronger temporary impact
	•	small permanent impact component
	•	encourages smoother liquidation in theory
	3.	High-Volatility Environment
	•	elevated stochastic noise
	•	tests whether the agent learns to front-load liquidation to reduce exposure
	4.	Cubic-Impact + Softmax Exploration Environment
	•	nonlinear (convex) temporary impact penalizing large trades
	•	softmax action selection used to stabilize learning and improve exploration

Methods

Q-learning (tabular, finite horizon)
	•	State: (t, inventory, price_bucket)
	•	Action: sell a ∈ {0,1,2,3,4,5} shares
	•	Reward: execution revenue net of impact costs
	•	Transition: stochastic price update + deterministic inventory update
	•	Key params: T=20, I=20, A=6, alpha=0.05, gamma=1.0

Benchmarks

The learned RL strategy is compared against:
	•	Constant-rate execution (uniform liquidation over time)
	•	Immediate liquidation (sell all at t=0)

Evaluation

Primary metric:
	•	Sharpe ratio (risk-adjusted performance)

Also tracked:
	•	mean/variance of episode rewards
	•	convergence diagnostics (Q-value stability)
	•	inventory and price trajectories
	•	reward/PnL histograms

Key findings (high-level)

Across all tested environments, the learned RL policy adapts to the impact structure (e.g., smoother schedules under cubic costs, more front-loaded trading under high volatility). However, risk from price volatility dominates impact savings, and immediate liquidation often achieves the highest Sharpe ratio under the parameter regimes studied. This does not indicate learning failure, but rather reflects the economic structure of the environment.

How to run
	1.	Open the notebook in Jupyter:
	•	notebooks/RL.ipynb
	2.	Run cells top-to-bottom.
	3.	Plots for convergence, execution paths, Sharpe comparisons, and histograms will be generated.

Notes
	•	Price is discretized into a fixed grid (P buckets). If you change volatility or impact strength, adjust the grid range to avoid out-of-bounds indexing.
	•	Softmax exploration is used in the nonlinear (cubic) environment to prevent premature convergence to a suboptimal policy.

Reference

Hambly, Ben M., Xu, Renyuan, & Yang, Huining. Recent Advances in Reinforcement Learning in Finance. SSRN (2021). https://ssrn.com/abstract=3971071


