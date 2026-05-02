# Week 4 Lab: Temporal-Difference Learning (SARSA vs Q-Learning)

## Overview
This project implements and compares two Temporal-Difference (TD) control algorithms:
- **SARSA (On-Policy)**
- **Q-Learning (Off-Policy)**

The goal is to analyze how different learning strategies affect agent behavior in a risky environment using the **CliffWalking** problem from Gymnasium.

---

## Objectives
- Implement TD learning with **online updates**
- Understand **on-policy vs off-policy learning**
- Compare **SARSA vs Q-learning performance**
- Analyze **risk-sensitive vs optimal behavior**
- Visualize learning using graphs and heatmaps

---

## Environment Details
- Environment: `CliffWalking-v0` (or v1 depending on setup)
- Grid size: **4 x 12**
- State space: **48 states**
- Action space: **4 actions (↑ → ↓ ←)**

### Rewards:
- Step penalty: **-1**
- Cliff penalty: **-100**
- Goal: reach terminal state

---

## Algorithms Implemented

### 1. SARSA (On-Policy)
- Updates based on **actual next action**
- Learns **safe policy**
- Avoids risky states (cliff)

Update rule:

Q(s,a) ← Q(s,a) + α [r + γ Q(s', a') - Q(s,a)]


---

### 2. Q-Learning (Off-Policy)
- Updates using **maximum future reward**
- Learns **optimal policy**
- Risky during learning

Update rule:

Q(s,a) ← Q(s,a) + α [r + γ max Q(s', a) - Q(s,a)]


---

## Training Setup
- Episodes: **500**
- Learning rate (α): **0.1**
- Discount factor (γ): **0.99**
- Exploration: **ε-greedy policy**
- ε-decay applied over episodes
- Experiments run over **30 random seeds**

---

## Evaluation Metrics
- Total reward per episode
- Mean performance across seeds
- **95% Confidence Interval**

---

## Visualizations

### 1. Learning Curve
- Shows convergence of SARSA vs Q-learning
- Includes confidence intervals

### 2. Policy Visualization
- Displays optimal actions using arrows
- Highlights safe vs risky paths

### 3. Value Function Heatmap
- Shows state values derived from Q-table
- Illustrates learning behavior

### 4. Sample Trajectories
- Demonstrates agent movement in environment

---

## Key Observations

### SARSA:
- Learns **safe path**
- Avoids cliff
- More stable learning
- Slower convergence

### Q-Learning:
- Learns **optimal shortest path**
- Moves near cliff
- Faster convergence
- Risky during exploration

---

## Comparison

| Metric | SARSA | Q-Learning |
|--------|------|-----------|
| Policy Type | On-policy | Off-policy |
| Risk Level | Low | High |
| Path | Safe | Optimal |
| Stability | High | Medium |
| Learning Speed | Slower | Faster |

---

## How to Run

### 1. Install dependencies
```bash
pip install -r requirements.txt

2. Run the notebook

open the notebook and run all cells.