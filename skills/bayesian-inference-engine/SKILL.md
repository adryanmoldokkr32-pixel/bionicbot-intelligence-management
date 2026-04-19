---
name: bayesian-inference-engine
description: Dynamically update probability of success based on new market data.
---

# Bayesian Inference Engine

This skill focuses on 'Predictive Accuracy', using Bayes' Theorem to refine our expectations as the world changes.

## Instructions
1. Set an initial 'Prior' probability for a market move (e.g., Gold Up = 60%).
2. Ingest new evidence (e.g., DXY drop, news alert).
3. Automatically update the 'Posterior' probability based on the weight of new evidence.
4. Signal an 'Execution Trigger' only when the probability crosses the user-defined threshold (e.g., 96%).

## Examples
- "Update the success probability of our Oil trade after the latest OPEC announcement."