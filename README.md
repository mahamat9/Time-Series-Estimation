# Estimation in Dependent Stationary Series

<!--suppress HtmlUnknownAttribute -->
<p align="center">
  <img src="https://img.shields.io/badge/Python-3-blue?logo=python" alt="Python 3"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter" alt="Jupyter"/>
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License"/>
  <img src="https://img.shields.io/badge/Time%20Series-Stockastics-red" alt="Time Series"/>
</p>

> **Academic mini-project** · Time Series · Master 2 Data Science, Université d'Angers · Dec. 2024   

---

## Table of Contents

1. [Overview](#overview)
2. [Theory](#theory)
3. [Experiments](#experiments)
4. [Results](#results)
5. [Repository Structure](#repository-structure)
6. [Setup](#setup)
7. [Authors](#authors)

---

## Overview

In i.i.d. settings, the sample mean $\bar{X}_n$ converges at rate $1/n$. Under **dependence**, covariance terms between distant observations inflate the variance — the rate can degrade to $1/n^{\alpha}$ with $\alpha<1$. This project studies how **mixing conditions** allow us to characterize this loss and recover valid asymptotic results.

**Deliverables:** [Slides (PDF)](slides.pdf) · [Notebook](script_v2.ipynb)

**Stack:** Python 3 · NumPy · SciPy · Matplotlib · Jupyter

---

## Theory

### α-Mixing (Strong Mixing) — Rosenblatt (1956)

$$
\alpha(n) \;=\; \sup_{A \in \mathcal{F}_{-\infty}^0,\; B \in \mathcal{F}_n^{\infty}} \bigl| P(A \cap B) - P(A)P(B) \bigr|
$$

A process is **α-mixing** if $\alpha(n) \to 0$ as $n \to \infty$.

### m-Dependence

A process is **m-dependent** if $X_i \perp X_j$ for $|i-j|>m$. It's a special case of α-mixing where $\alpha(n)=0$ for $n>m$.

### DMR Condition — Mokkadem (1987)

Beyond geometric decay, the **definitive mixing rate (DMR)** imposes:

$$
\forall k \in \mathbb{N},\quad \alpha(k) = \mathcal{O}\!\bigl(\gamma^k\bigr)
$$

with $\gamma \in (0,1)$. This enables sharper bounds on the asymptotic variance.

### Generalized Central Limit Theorem (CLT)

Under α-mixing with DMR and $\sum_{n=1}^{\infty} \alpha(n) < \infty$:

$$
\sqrt{n}\bigl(\bar{X}_n - \mathbb{E}[X_0]\bigr) \;\xrightarrow{d}\; \mathcal{N}\!\Bigl(0,\;\sigma^2_{\infty}\Bigr)
$$

with:

$$
\sigma^2_{\infty} = \mathbb{V}\!\bigl(X_0\bigr) + 2\sum_{k=1}^{\infty} \mathrm{Cov}\!\bigl(X_0, X_k\bigr)
$$

The covariance sum is the core correction term that i.i.d. analysis ignores.

---

## Experiments

Four simulation experiments in the notebook:

| # | Experiment | Process | Key Observation |
|---|---|---|---|
| 1 | CLT Convergence | AR(1) — $\phi=0.8$ | Sample mean normalized deviations converge to $N(0,1)$; histogram matches theory |
| 2 | m-Dependence | Custom m-dep. series | Correlation $\approx 0$ for lag $>m$; confirms independence beyond the dependence window |
| 3 | α(n) — AR(1) & MA(1) | AR(1) $\phi=0.5$, MA(1) $\theta=0.5$ | α(n) decays rapidly for AR(1); slower decay for MA(1) due to infinite memory |
| 4 | α(n) — Gaussian White Noise | i.i.d. $N(0,1)$ | α(n) $\approx 0$ at all lags (i.i.d. is trivially mixing) |

---

## Results

### CLT Convergence (AR(1), φ = 0.8)

| Metric | Value |
|---|---|
| Sample size | $n = 10{,}000$ |
| Normalized deviations | $\sqrt{n}\,(\bar{X}_n - \mu)$ |
| Empirical distribution | Histogram overlaid with $N(0,1)$ |
| Visual check | Deviations stay within $\pm 1.96$ asymptotic std 95% CI |

### α(n) Mixing Coefficients

| Process | Parameters | Decay behavior |
|---|---|---|
| AR(1) | $\phi = 0.5$ | Fast exponential decay — process is strongly mixing |
| MA(1) | $\theta = 0.5$ | Slower decay — dependence encoded in innovation terms |
| White noise | $\sigma = 1$ | $\alpha(n) \approx 0$ for all $n$ — i.i.d. is $\alpha$-mixing |

---

## Authors

| Name | Role |
|---|---|
| **M. Mahamat-Nour Bachar** | Co-author |
| **R. Jaffal** | Co-author |
| **J. Malard** | Co-author |

> Course: *Time Series*, Master 2 Data Science, Université d'Angers — Dec. 2024  
> Supervisor: Stuphler G.