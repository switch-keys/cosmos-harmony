# **Causal Market Waveform (CMW) Model Design Note**
**Author:** The Harmonicist  
**Date:** _\today_  

---

## 1. Hypothesis

We assume that financial markets exhibit **latent cyclical structure** that can be **causally extracted** from price using **time–frequency decompositions**.  
These cycles correspond to **behavioral regimes** — such as _expansion_, _distribution_, and _consolidation_ — and transitions between them carry predictive information.

---

## 2. Transform Basis

Let the log-price series be defined as:

$$
x(t) = \log P(t)
$$

We apply a **causal Morlet wavelet transform**:

$$
W_x(\alpha, t) = \int_{-\infty}^t x(\tau) \cdot \psi^*_{\alpha}(t - \tau)\, d\tau
$$

where $\psi_{\alpha}(t)$ is the Morlet wavelet scaled by $\alpha$.  
This yields a complex-valued, time–frequency representation of the price.

---

## 3. Feature Extraction

From the wavelet coefficients $W_x(\alpha, t)$ at the **dominant scale** $\alpha^*$, we compute:

- **Amplitude:**  
  $$
  A(t) = |W_x(\alpha^*, t)|
  $$
- **Phase:**  
  $$
  \theta(t) = \arg W_x(\alpha^*, t)
  $$
- **Instantaneous Frequency:**  
  $$
  \omega(t) = \frac{d\theta(t)}{dt}
  $$

Cross-series phase coherence is measured via the **Phase Locking Value (PLV):**

$$
\text{PLV}(t) = \left|\frac{1}{N}\sum_{k=1}^{N} e^{i(\theta_1(t_k) - \theta_2(t_k))}\right|
$$

---

## 4. Full Mathematical Model Specification

### 4.1 Ridge Extraction

To isolate the dominant cycle, define the **instantaneous scale** $\alpha^*(t)$ as:

$$
\alpha^*(t) = \arg\max_{\alpha} |W_x(\alpha, t)|
$$

This ridge is computed **causally**, using only data up to time $t$.

---

### 4.2 Regime State Inference

Define the **regime function**:

$$
R(t) = \mathcal{F}(A(t), \theta(t), \omega(t))
$$

A simple discretization defines regimes as:

| Regime | Conditions |
|---------|-------------|
| **Consolidation** | $A(t) < \tau_A^-$ and $|\omega(t)| < \tau_\omega^-$ |
| **Expansion** | $A(t)$ rising and $\omega(t) > \tau_\omega^+$ |
| **Distribution** | $A(t)$ falling and $\omega(t) < -\tau_\omega^+$ |

---

### 4.3 Transition Detection

A **regime transition** occurs when:
1. $R(t) \ne R(t-1)$  
2. The complex phase $\theta(t)$ crosses a quadrant boundary (indicating a topological phase shift)

---

### 4.4 Phase Trustworthiness Conditions

Phase $\theta(t)$ is considered valid only if:

$$
A(t) > \tau_A^{\text{min}} \quad \text{and} \quad \text{local var}(\theta(t)) < \tau_{\theta}^{\text{max}}
$$

These empirical thresholds ensure the phase is not noise-dominated.

---

### 4.5 Causality and Temporal Bounds

All computations are **causal**, relying only on data up to time $t$:

- Wavelet transform uses a **one-sided kernel**
- Ridge detection uses **trailing maxima**
- Regime mapping $\mathcal{F}$ uses **no lookahead**

---

### 4.6 Model Summary

$$
\begin{aligned}
x(t) &= \log P(t) \\
W_x(\alpha, t) &= \text{CausalMorlet}(x(t)) \\
\alpha^*(t) &= \arg\max_{\alpha} |W_x(\alpha, t)| \\
A(t) &= |W_x(\alpha^*(t), t)| \\
\theta(t) &= \arg W_x(\alpha^*(t), t) \\
\omega(t) &= \frac{d\theta(t)}{dt} \\
R(t) &= \mathcal{F}(A(t), \theta(t), \omega(t))
\end{aligned}
$$

---

## 5. Signal Derivation

Each signal is derived **causally** from the state transitions or spectral changes defined by the CMW model.

---

### **`enter_expansion`**
**Inputs:** $R(t)$  
**Trigger:**
$$
R(t-1) = \text{consolidation}, \quad R(t) = \text{expansion}
$$
**Interpretation:** Market beginning a new expansion phase.  
**Action:** Bullish entry zone; rotate into risk-on assets.

---

### **`exit_expansion`**
**Inputs:** $R(t)$  
**Trigger:**
$$
R(t-1) = \text{expansion}, \quad R(t) = \text{distribution}
$$
**Interpretation:** Expansion peaking; regime likely decelerating.  
**Action:** Exit momentum trades or rotate to neutral positions.

---

### **`enter_consolidation`**
**Inputs:** $R(t), A(t), \omega(t)$  
**Trigger:**
$$
R(t) = \text{consolidation}, \quad A(t) \downarrow, \quad |\omega(t)| < \tau_\omega^-
$$
**Interpretation:** Market entering a range-bound state.  
**Action:** Switch to mean-reversion or hedging strategies.

---

### **`phase_instability`**
**Inputs:** $\omega(t)$  
**Trigger:**
$$
\text{var}(\omega(t:t+\Delta)) > \tau_{\text{instability}}
$$
**Interpretation:** Volatility burst or cycle breakdown.  
**Action:** Prepare for a regime transition or reallocation.

---

### **`quadrant_shift`**
**Inputs:** $\theta(t)$  
**Trigger:**
$$
\text{Quadrant}(\theta(t)) \ne \text{Quadrant}(\theta(t-1))
$$
**Interpretation:** Topological phase shift.  
**Action:** Trigger rotation logic or reassess exposure.

---

## 6. Threshold Calibration Strategy

### 6.1 Empirical Calibration of $\tau_{\text{instability}}$

1. Compute $\omega(t)$ across rolling windows of size $\Delta$  
2. Evaluate empirical distribution of $\text{var}(\omega(t:t+\Delta))$  
3. Set $\tau_{\text{instability}}$ as a high percentile (e.g. 95th)

---

### 6.2 Strategic Roadmap for Model Usage

#### **Phase 1 — Statistical Calibration**
Empirically derive and validate signal thresholds using historical data.

#### **Phase 2 — Signal System Optimization**
Combine and tune multiple signals for performance, stability, and turnover.

#### **Phase 3 — Predictive Learning Layer**
Train contextual ML models (transformers, GNNs, etc.) on signals and contextual features.

---

## 7. Refinement Studies and Future Work

The current CMW model is interpretable and causal, but further refinements can enhance precision and robustness.

### 7.1 Regime Definition Enhancements
- Include higher-order dynamics: acceleration of $\omega(t)$, curvature of $\theta(t)$  
- Adaptive thresholds via volatility-normalized or percentile bands  
- Bayesian changepoint or HMM-based probabilistic $R(t)$

### 7.2 Cross-Market Phase Synchronization
- Phase Locking Value (PLV) between assets  
- Sequential phase shifts to detect money flow  
- Relative phase offsets to time cross-market transitions

### 7.3 Multi-Scale or Multi-Ridge Extensions
- Track multiple concurrent cycles  
- Use synchrosqueezing or adaptive ridge-following  
- Assign confidence weights by scale coherence

### 7.4 Regime Quality Metrics
- Stability scores via amplitude/frequency persistence  
- Signal purity and predictive consistency  
- Validation against volatility, drawdown, entropy

### 7.5 Toward a Learned Policy
- Supervised or imitation learning for mapping signal states to actions  
- Contextual transformers or RNNs for sequence encoding  
- Reinforcement learning for policy optimization on structured signals

---

### **Summary**

The **Causal Market Waveform model** defines a **causal, interpretable, and extensible framework** for regime identification and signal generation.  
It combines harmonic reasoning with modern spectral methods to construct a foundation for both empirical strategy calibration and long-term machine learning integration.
