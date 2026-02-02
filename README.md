# Generative Hypothesis Evolution (GHE): Symbolic Alpha Discovery

![Status](https://img.shields.io/badge/Status-Research%20Proposal-blue)
![Method](https://img.shields.io/badge/Method-Symbolic%20Regression-purple)
![Core](https://img.shields.io/badge/Core-LLM%20Evolution-red)

## Abstract
Traditional quantitative finance relies heavily on manual hypothesis generation or "black box" deep learning. This project introduces **Generative Hypothesis Evolution (GHE)**, a framework leveraging LLMs for the automated discovery of trading strategies (Alpha). Unlike models that predict prices directly, GHE utilizes LLMs to perform **Symbolic Regression**, generating interpretable, executable trading logic (Python/Pandas code).

## 1. Methodology

The framework consists of three coupled agents in an evolutionary cycle:

### 1. The Generator (Stochastic Explorer)
An LLM fine-tuned on financial literature. It outputs symbolic expressions representing trading signals:
$$ S_t = f_{LLM}(I_t, \theta) $$
Where $S_t$ is the signal, $I_t$ is the information set, and $\theta$ is the prompt context.

### 2. The Evaluator (Adversarial Critic)
A vectorized backtesting engine. Crucially, it employs **synthetic data augmentation** (referencing GANs) to test strategy robustness across unseen market regimes.

### 3. The Optimizer (Evolutionary Feedback)
The core innovation. Performance metrics (Sharpe, Drawdown) are converted into natural language feedback. The LLM is prompted to "mutate" the function $f$ to correct specific flaws (e.g., *"The strategy performs well in trends but fails in mean-reversion; add a volatility filter"*).

## 2. Mathematical Formulation
We frame the problem as a search for the optimal function $f^*$ within the space of valid symbolic expressions $\mathbb{E}$:

$$ f^* = \arg \max_{f \in \mathbb{E}} [\mathbb{E}[R(f)] - \lambda \cdot \text{Complexity}(f)] $$

Where $R(f)$ is risk-adjusted return and $\lambda$ is a regularization penalty for code complexity.

## 3. Research Objectives
1.  **Interpretability:** Ensuring generated alphas are semantically meaningful and align with economic theory.
2.  **Regime Adaptation:** Investigating if the evolutionary mechanism can adapt "dead" strategies into profitable ones via conditional logic.
3.  **Benchmarking:** Comparing GHE-derived factors against Fama-French factors and standard Genetic Programming (GP).

## 4. References
*   Zhang, C., et al. (2020). *Deep Learning for Asset Pricing*. Review of Financial Studies.
*   Gu, S., Kelly, B., & Xiu, D. (2020). *Empirical Asset Pricing via Machine Learning*.

---
*Author: Alex Guo*
*Date: Feb 2026*