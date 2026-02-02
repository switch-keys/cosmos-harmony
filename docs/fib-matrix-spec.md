
# Fib Matrix Model – Full Theoretical Specification

## I. System-Level Harmonic Decision Framework

This document formalizes the components that influence system-wide actions such as borrowing, lending, leverage, and asset rotation in a harmonic field-based model.

### Static Inputs

| Component | Description |
|------------|--------------|
| $\mathcal{A}$ | Set of assets (e.g., BTC, ETH, USDC) |
| OHLCV Data | Time-series data per asset |
| Channel/Circle Params | Defining points $A, B, C$ per channel |
| Fibonacci Ratios $\mathcal{R}$ | Set of levels for Gaussian resonance |

---

## II. Derived Harmonic Fields

| Field | Description |
|--------|--------------|
| $\Phi_a(t, \ell)$ | Scalar field for asset $a$ |
| $\vec{T}_a(t, \ell)$ | Flow vector field (tangents) |
| $\nabla \Phi_a(t, \ell)$ | Gradient of harmonic field |
| $C_a(t, \ell)$ | Directional coherence score |

---

## III. Market Kinematics

| Metric | Description |
|---------|--------------|
| $\vec{v}_{\text{price}, a}(t)$ | Local price vector |
| $\kappa_a(t) = \cos(\theta_a)$ | Price/harmonic flow alignment |

---

## IV. Harmonic State Classifiers

| State | Conditions |
|--------|-------------|
| Accumulation | $\Phi_a \ll \varepsilon$, $\kappa_a < 0$ |
| Resonant Long | $\Phi_a \gg \tau$, $\kappa_a > \delta$ |
| Compression Zone | $\| \nabla \Phi_a \| \gg \gamma$ |
| Conflict Zone | $C_a < \eta$ |
| Void / Flat | $\Phi_a \approx 0$, undefined flow |

---

## V. System Actions and Triggers

| Action | Triggered When |
|---------|----------------|
| Borrow asset $a$ | $\Phi_a > \tau$ and $\kappa_a > \delta$ |
| Lend asset $a$ | $\Phi_a < \varepsilon$ (low field) |
| Collateralize $a$ | Stable flow, low $\nabla \Phi_a$ |
| Open leverage | $\Phi_a, \kappa_a, C_a$ all high |
| Deleverage | Conflict or gradient zones |
| Asset rotation | Cross-asset $\Phi$ or $\kappa$ score shifts |

---

## VI. Polarity and Interpretation

The scalar field $\Phi_a(t, \ell)$ is direction-agnostic: it encodes harmonic energy, not bullish or bearish bias. Directional insight is achieved through vector alignment:

\begin{equation}
\kappa_a(t) = \cos(\theta_a) = \frac{ \vec{v}_{\text{price}, a}(t) \cdot \vec{T}_a(t, \ell) }{ \|\vec{v}_{\text{price}, a}\| \cdot \|\vec{T}_a\| }
\end{equation}

\begin{itemize}
  \item $\kappa > 0$: Price is aligned with harmonic flow (momentum builds)
  \item $\kappa < 0$: Price diverges from flow (reversal potential)
\end{itemize}

| Polarity | $\Phi_a$ | $\kappa_a$ | Interpretation | Action |
|-----------|-----------|-------------|----------------|---------|
| High + Aligned | $\gg \tau$ | $> 0$ | Resonant expansion | Leverage Long, Borrow |
| High + Divergent | $\gg \tau$ | $< 0$ | Reversal tension | Hedge, reduce long |
| Low + Drift | $\ll \varepsilon$ | $> 0$ | Soft float | Yield, Hold |
| Low + Divergent | $\ll \varepsilon$ | $< 0$ | Structural base | Accumulate, Lend others |

---

## VII. Phase Encoding via Flow Magnitude

To extract cyclic structure from the harmonic vector field, we define a smooth, phase-aware transformation of the vector magnitude. Rather than using the raw magnitude $\|\vec{T}(t, \ell)\|$ (which is unbounded and potentially discontinuous when modded), we encode it onto the unit circle:

\begin{align}
    \theta(t, \ell) &= 2\pi \cdot \|\vec{T}(t, \ell)\| \\
    \vec{p}(t, \ell) &= \left( \cos(\theta(t, \ell)),\ \sin(\theta(t, \ell)) \right)
\end{align}

This transformation yields a cyclic vector $\vec{p}(t, \ell)$ which maps the scalar magnitude to a smooth, circular phase. This eliminates discontinuities and allows the use of circular statistics to evaluate coherence and phase locking between harmonic components.

### Applications
- **Phase-locking Value (PLV):**
  \[
  \text{PLV}(t) = \left\| \frac{1}{N} \sum_{i=1}^{N} \vec{p}_i(t, \ell) \right\|
  \]
- **Winding Number:**
  \[
  w(t) = \frac{1}{2\pi} \int_0^t \frac{d\theta(t')}{dt'} dt'
  \]

This construction supports the detection of local resonance, oscillatory zones, and multi-asset harmonic synchrony.
