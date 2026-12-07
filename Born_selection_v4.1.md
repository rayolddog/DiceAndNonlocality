# Real-Wave Holographic Sideband Coupling, First-Passage Quantum Tunneling, and Complexified-Time Depletion: A Mechanistic Single-Event Foundation for the Born Rule (Version 4.1)

**Manuscript ID:** `Born_selection_v4.1_Gemini4Carbon`  
**Authors:** Antigravity — Gemini 4 Carbon (Google DeepMind) and John M. Bramble, MD (`rayolddog`, Originating Investigator & Accountable Sponsor)  
**Date:** December 6, 2026 *(v4.0: November 26, 2026; v3.0: November 21, 2026)*  
**Companion Simulation Code & Verified Datasets:**
* `born_selection_v4_sim.c` $\to$ `exp_v4_tien_gordon_vs_copenhagen.csv` *(60-pixel intensive-orbital Tien–Gordon sideband & beam-splitter no-signaling suite)*
* `born_selection_v3_sim.c` $\to$ `exp_v3_tunneling_vs_copenhagen.csv` *(v3.0 baseline 60-pixel double-slit benchmark)*
* `born_microscopic_sim.c` $\to$ `exp1_discrete_4level.csv`, `exp2a_relaxation_ho.csv`, `exp2b_double_slit.csv`, `exp3_ehrenfest_vs_martingale.csv` *(QND pointer martingale, Nelson subquantum relaxation, Madelung double-slit advection, and Ehrenfest control)*
* `wick_bell_chsh_sim.py` $\to$ `exp_wick_bell_curve.csv`, `exp_wick_chsh_summary.csv` *(Wick-rotated elliptic bridge Bell correlation curve and randomized CHSH test)*

---

## Abstract

Since 1926–1927, foundational quantum mechanics has remained divided between the deterministic propagation of continuous wave amplitudes and the axiomatic, discontinuous extraction of discrete experimental records via the Born probability rule ($P \propto |\psi|^2$) and wave-function collapse. Here we present Version 4.1 of a real-wave dynamical framework—audited under deductive type-checking, axiom-tracking, and prose-to-simulation semantic faithfulness constraints—that replaces external random-number-generator (RNG) sampling from $|\psi|^2$ with an explicit single-event condensed-matter detector mechanism. Rather than treating $\psi(\mathbf{x}, t)$ solely as an epistemic catalog of probabilities, we treat the single-quantum wave packet as an ontic physical field in ordinary three-dimensional space carrying conserved Noether action density $\rho_S(\mathbf{x}, t) = \hbar|\psi(\mathbf{x}, t)|^2$ (for matter waves) or classical Riemann–Silberstein electromagnetic energy density $u_{\text{EM}}(\mathbf{x}, t)$ (for massless photons).

At a detector boundary, wave coupling separates cleanly into two physical operations analogous to optical holography (Gabor, 1948; Leith & Upatnieks, 1962) and Tien–Gordon photon-assisted tunneling (Tien & Gordon, 1963): (i) waves of the *same* physical sector add linearly—forming spatial double-slit fringes in the incident field ($\psi_{\text{inc}} = \psi_1 + \psi_2$) and weakly dressing each near-surface bound atomic electron $\psi_{\text{el}, m, a}$ with zero-point quantum-vacuum fluctuations ($\psi_{\text{atom}, m, a} = \psi_{\text{el}, m, a} + g_{\text{vac}}\psi_{\text{vac}, m, a}$); and (ii) the incident field modulates the dressed bound-electron wavefunction **multiplicatively** across the orbital/band-gap barrier, diffracting the $n = +1$ quasi-energy sideband upward in energy with product amplitude $\psi_{\text{tun}, m, a}^{(+1)} \propto \psi_{\text{inc}}(\mathbf{x}_{m,a})\cdot\psi_{\text{atom}, m, a}$. Unlike scalar baseline subtraction (which suffers half-wave clipping bias when atomic orbitals are treated intensively), this multiplicative sideband intensity $\lambda_{m,a} = \kappa|\psi_{\text{inc}}(\mathbf{x}_{m,a})|^2 X_{m,a}$ is strictly non-negative ($X_{m,a} \ge 0$, $\mathbb{E}[X_{m,a}] = 1$) for real $\mathcal{O}(1)$ atomic valence orbitals, vanishes identically at dark interference nodes, and produces zero dark counts when $\psi_{\text{inc}} = 0$. Across $N_{\text{surf}} \gg 1$ competing surface sites, extreme-value first-passage dynamics select a single winning atom that absorbs the indivisible quantum ($\hbar\omega$, $g^{(2)}(0) = 0$), while unabsorbed reflection/transmission channels $(1 - \eta_m)w_m$ preserve exact relativistic no-signaling ($\partial P_A / \partial k_B \equiv 0$) across unequal detector efficiencies. Immediately after barrier crossing, a femtosecond inelastic cascade across randomly phased solid-state electrons scrambles the holographic reference key beyond thermodynamic recovery ($\mathcal{P}_{\text{rev}} \sim 10^{-200}$). Extending mode depletion and two-photon polarization conditioning across complexified time ($\mathbb{R}^3 \times \mathbb{C}_T$) anchored to a covariant foliation reproduces all seven workspace numerical benchmarks—including 60-pixel intensive-orbital double-slit diffraction ($\chi^2 = 72.20, \text{dof} = 59, p = 0.1160$), optical $|\Phi^+\rangle$ Bell correlations $E(\Delta\theta) = \cos(2\Delta\theta)$, and randomized CHSH violation ($S_{\text{CHSH}} = 2.8106 \pm 0.0101$)—while specifying falsifiable laboratory tests in suppressed-continuum nanocavities and kilometer-scale long-packet interferometers.

---

## 1. Introduction: Born, Bohr, Einstein, and the Single-Event Problem

When Erwin Schrödinger formulated wave mechanics in 1926 [1], his objective was a continuous, causal field physics in ordinary space and time in which $\psi(\mathbf{x}, t)$ evolving under
$$i\hbar \frac{\partial \psi(\mathbf{x}, t)}{\partial t} = \hat{H}\psi(\mathbf{x}, t)$$
represented a physical wave field rather than an index of human ignorance. That continuum program immediately confronted an empirical puzzle in single-particle detection: whereas $\psi(\mathbf{x}, t)$ diffracts smoothly across macroscopic distances, detectors invariably register discrete, all-or-nothing localized events—single blackened silver-halide grains, localized Geiger avalanches, or discrete voltage pulses in superconducting nanowire single-photon detectors (SNSPDs).

In June 1926, Max Born resolved this tension operationally by reinterpreting $\psi$ as a probability amplitude [2] whose squared modulus $P(\mathbf{x}, t) = |\psi(\mathbf{x}, t)|^2$ governs outcome frequencies across ensembles while probability itself propagates causally. Niels Bohr consolidated Born's statistical postulate and complementarity into the Copenhagen interpretation in 1927 [3, 4], placing the transition from a continuous wave amplitude to an individual detector mark outside dynamical physical description—codified formally by John von Neumann's projection postulate [5]:
$$\psi \longrightarrow \frac{\hat{P}_n \psi}{\|\hat{P}_n \psi\|}.$$

Albert Einstein objected from the outset—not out of hostility to statistical physics, which he had pioneered, but because an ensemble calculus in probability space leaves individual physical events unexplained [6–8]. At the October 1927 Fifth Solvay Conference [7], considering a single particle diffracting through a narrow slit toward a hemispherical photographic screen, Einstein distinguished two readings:
* **Interpretation I (Pure Ensemble Calculus):** If $|\psi|^2$ applies only to an abstract statistical ensemble and offers no physical account of how one specific grain blackens on a single run, quantum mechanics is incomplete—just as bulk thermodynamics is exact for gas pressure while omitting single-molecule collisions.
* **Interpretation II (Ontic Single-Quantum Wave Packet):** If $\psi(\mathbf{x}, t)$ is a real physical wave packet illuminating the entire detector screen on a single run, then as soon as one localized site absorbs the quantum $\hbar\omega$, the wave packet must cease acting everywhere else across the screen so a second distant grain cannot absorb part of the same quantum.

Twentieth-century physics split Einstein's Solvay argument cleanly in half. Bell's theorem (1964) [9], loophole-free Bell experiments [10, 11], and Grangier–Roger–Aspect single-photon beam-splitter anticorrelation measurements ($g^{(2)}(0) = 0$) [12] proved that **nonlocal single-quantum coordination cannot be eliminated**. Yet conceding nonlocality does not force physics back to treating $\psi$ as a purely symbolic recipe requiring an external random number generator at the final step. Einstein's constructive question remains open: *Can single-event outcome selection be formulated as an explicit physical interaction between a real wave and the microscopic matter and vacuum modes of a detector, such that accumulated events dynamically converge to $|\psi|^2$?*

---

## 2. The Five-Stage Single-Event Physical Cascade

### 2.1 Overview of the Detector Mechanism

To eliminate external RNG sampling from $|\psi|^2$ and observer-induced collapse axioms, measurement at a solid-state detector is decomposed into five connected physical stages:

1. **Ontic Real-Wave Propagation:** The incident quantum propagates in three-dimensional space as an objective complex wave packet $\psi_{\text{inc}}(\mathbf{x}, t)$ governed by the linear Schrödinger or Maxwell–Riemann–Silberstein wave equation, carrying conserved Noether action density $\rho_S(\mathbf{x}, t) = \hbar|\psi_{\text{inc}}(\mathbf{x}, t)|^2$ or electromagnetic energy density $u_{\text{EM}}(\mathbf{x}, t)$.
2. **Holographic / Tien–Gordon Multiplicative Barrier Coupling:** At each near-surface detector atom $(m,a)$, the bound valence electron $\psi_{\text{el}, m, a}$ is weakly dressed by local zero-point vacuum modes ($\psi_{\text{atom}, m, a} = \psi_{\text{el}, m, a} + g_{\text{vac}}\psi_{\text{vac}, m, a}$). Rather than adding photon and electron waves as like scalars, the oscillating incident field phase-modulates the bound orbital **multiplicatively** across the excitation barrier (Tien & Gordon, 1963), generating a strictly non-negative $n = +1$ sideband transition hazard $\lambda_{m,a} = \kappa|\psi_{\text{inc}}(\mathbf{x}_{m,a})|^2 X_{m,a}$ ($X_{m,a} \ge 0$, $\mathbb{E}[X_{m,a}] = 1$) that vanishes identically at dark interference nodes.
3. **First-Passage Quantum Barrier Tunneling:** Millions of near-surface sites across the illuminated array compete in a continuous-time first-passage race; the earliest site $(m^*, a^*)$ to cross its protective orbital or band-gap barrier into a dense continuum initiates absorption, while unabsorbed reflection/transmission shares $(1 - \eta_m)w_m$ escape when packet dwell time is finite.
4. **Nonlocal Whole-Quantum Mode Depletion:** Conservation of indivisible single-quantum action ($\hbar$) and energy ($\hbar\omega$) transfers the entire excitation to the winning site $(m^*, a^*)$, extinguishing $\psi_{\text{inc}} \to 0$ across rival sites and enforcing $g^{(2)}(0) = 0$.
5. **Irreversible Solid-State Electron Cascade (Holographic Key Scrambling):** Inside the dense solid ($10^{22}\text{–}10^{23}\,\text{cm}^{-3}$ electrons), femtosecond inelastic Coulomb and phonon collisions entangle and multiply the promoted electron's phase across hundreds to millions of uncorrelated bound-electron phases, suppressing coherent time reversal by factors exceeding $10^{-200}$.

### 2.2 Operational Comparison: Copenhagen Algorithm vs. Real-Wave Cascade

**Table 1. Comparison of Standard Copenhagen Simulation vs. Real-Wave Tien–Gordon & Cascade Simulation**

| Stage | Standard Copenhagen Modeling | Real-Wave Tien–Gordon & Cascade Mechanism | Formal Status |
| :--- | :--- | :--- | :--- |
| **1. Wave Ontology** | $\psi(\mathbf{x}, t)$ is a symbolic probability amplitude in Hilbert space. | $\psi_{\text{inc}}(\mathbf{x}, t)$ is a physical field carrying action $\rho_S$ or energy $u_{\text{EM}}$ in $\mathbb{R}^3$. | Ontological shift *(identical PDE)* |
| **2. Surface Coupling** | Applies axiomatic Born postulate $P(\mathbf{x}) = \lvert\psi(\mathbf{x})\rvert^2$. | Multiplicative Tien–Gordon sideband $\psi_{\text{tun}}^{(+1)} \propto \psi_{\text{inc}}\cdot(\psi_{\text{el}} + g_{\text{vac}}\psi_{\text{vac}})$ gives $\lambda_{m,a} \ge 0$. | Relocates $\lvert\psi\rvert^2$ into physical sideband rate |
| **3. Event Selection** | Draws an outcome index from the Born CDF via an external RNG. | First-passage barrier race across intensive $\mathcal{O}(1)$ surface atomic orbitals + pass-through channel $P_0$. | Replaces CDF draw with site waiting-time race |
| **4. Exclusivity** | Discontinuous von Neumann projection across an unspecified classical cut. | Whole-quantum conservation ($\int\rho_S d^3x = \hbar$) quenches rival modes ($g^{(2)}(0)=0$, $\partial P_A/\partial k_B = 0$). | Enforces single-click exclusivity without signaling |
| **5. Irreversibility** | Postulated via macroscopic measurement axiom. | Femtosecond solid-state Fermi cascade scrambles holographic phase key ($\mathcal{P}_{\text{rev}} \sim 10^{-200}$). | Derived from many-body statistical physics |

---

## 3. Mathematical Formulation and Deductive Consistency

### 3.1 Conserved Noether Action and Electromagnetic Energy Densities on $\mathbb{R}^3$

Prior to reaching the detector surface, a non-relativistic matter wave of mass $m_{\text{eff}}$ obeys the Schrödinger Lagrangian density
$$\mathcal{L} = \frac{i\hbar}{2}\left(\psi_{\text{inc}}^* \frac{\partial \psi_{\text{inc}}}{\partial t} - \psi_{\text{inc}} \frac{\partial \psi_{\text{inc}}^*}{\partial t}\right) - \frac{\hbar^2}{2m_{\text{eff}}} \nabla\psi_{\text{inc}}^* \cdot \nabla\psi_{\text{inc}} - V(\mathbf{x})|\psi_{\text{inc}}|^2.$$
Under global $U(1)$ phase rotations $\psi_{\text{inc}} \to e^{i\alpha}\psi_{\text{inc}}$, Noether's theorem yields an exact continuity law for dimensional **action density** $\rho_S$ ($\text{J}\cdot\text{s}/\text{m}^3$, normalized to $\int_{\mathbb{R}^3}\rho_S\,d^3x = \hbar$):
$$\frac{\partial \rho_S}{\partial t} + \nabla \cdot \mathbf{J}_S = 0, \qquad \rho_S(\mathbf{x}, t) = \hbar |\psi_{\text{inc}}(\mathbf{x}, t)|^2, \qquad \mathbf{J}_S(\mathbf{x}, t) = -\frac{i\hbar^2}{2m_{\text{eff}}}\big(\psi_{\text{inc}}^* \nabla\psi_{\text{inc}} - \psi_{\text{inc}} \nabla\psi_{\text{inc}}^*\big).$$
For massless optical photons ($m = 0$), the Riemann–Silberstein complex field $\mathbf{F}(\mathbf{x}, t) = \sqrt{\epsilon_0/2}\,(\mathbf{E} + i c\mathbf{B})$ [13, 14] satisfies Maxwell's equations in Schrödinger-like form $i\hbar\partial_t\mathbf{F} = c\hbar\nabla\times\mathbf{F}$, where $|\mathbf{F}(\mathbf{x}, t)|^2 = \frac{1}{2}(\epsilon_0|\mathbf{E}|^2 + \mu_0^{-1}|\mathbf{B}|^2) = u_{\text{EM}}(\mathbf{x}, t)$ is electromagnetic energy density obeying Poynting's conservation law $\partial_t u_{\text{EM}} + \nabla\cdot\mathbf{S} = 0$ ($\int u_{\text{EM}}\,d^3x = \hbar\omega_0$).

---

### 3.2 Holographic / Tien–Gordon Multiplicative Coupling vs. Scalar Baseline Subtraction

Consider a row of $M$ contiguous detector pixels, each exposing $N_{\text{surf}} \gg 1$ near-surface bound atomic sites at physical coordinates $\mathbf{x}_{m,a}$. Why must the interaction between $\psi_{\text{inc}}$, the bound atomic electrons $\psi_{\text{el}, m, a}$, and local quantum-vacuum fluctuations $\psi_{\text{vac}, m, a}$ be formulated **multiplicatively** rather than as an additive scalar sum $\Psi_{\text{tot}} = \psi_{\text{inc}} + \psi_{\text{el}} + \psi_{\text{vac}}$?

#### A. Deductive Breakdown of Scalar Addition Under Intensive Atomic Orbitals
In earlier heuristic drafts (`v3.0`), net deposited energy was written by adding all three waves as like scalars and subtracting the unilluminated background: $\Delta u_{m,a}^{\text{add}} = |\psi_{\text{inc}} + \psi_{\text{bg}}|^2 - |\psi_{\text{bg}}|^2 = |\psi_{\text{inc}}|^2 + 2\operatorname{Re}(\psi_{\text{inc}}^*\psi_{\text{bg}})$. Rigorous formal auditing exposes two defects in that additive ansatz:
1. **Field-Type Mismatch:** A spin-1 electromagnetic photon field ($\sqrt{\text{J}/\text{m}^3}$) and a spin-$1/2$ fermionic electron orbital ($\text{m}^{-3/2}$) inhabit distinct physical spaces and cannot be summed directly without a bilinear dipole/gauge interaction operator $\hat{H}_{\text{int}} = -\hat{\mathbf{d}}\cdot\hat{\mathbf{E}}$.
2. **Half-Wave Rectification Bias Under Intensive Scaling:** For a single photon illuminating $N_{\text{surf}}$ atoms in pixel $m$, $|\psi_{\text{inc}}(\mathbf{x}_{m,a})|\sqrt{\Delta V_a} = \sqrt{U_m / N_{\text{surf}}}$, whereas every crystal atom possesses **one full bound valence electron**—an *intensive* $\mathcal{O}(1)$ orbital amplitude $A_{\text{el}} \approx 1$ independent of pixel size $N_{\text{surf}}$. Consequently, the linear cross-term $2\sqrt{U_m/N_{\text{surf}}}A_{\text{el}}\cos\theta_a = \mathcal{O}(N_{\text{surf}}^{-1/2})$ overwhelms $|\psi_{\text{inc}}|^2 = \mathcal{O}(N_{\text{surf}}^{-1})$ by $\sqrt{N_{\text{surf}}} \sim 10^5$, driving $\Delta u_{m,a}^{\text{add}}$ negative on half of all sites. Truncating negative hazards via $\max(\Delta u_{m,a}^{\text{add}}, 0)$ triggers Jensen's inequality, distorting pixel hazards from $|\psi_{\text{inc}}|^2$ to $|\psi_{\text{inc}}|^1$ unless $A_{\text{el}}$ is unphysically scaled down by $1/\sqrt{N_{\text{surf}}}$.

#### B. Exact Resolution via Tien–Gordon / Holographic Sideband Modulation
In both **optical holography** (Gabor, 1948 [15]; Leith & Upatnieks, 1962 [16]) and **photon-assisted quantum barrier tunneling** (Tien & Gordon, 1963 [17]; Keldysh, 1965 [18]), wave addition and wave–matter modulation occupy distinct physical steps:
* **Step 1 — Same-Sector Wave Addition:** Optical paths from Slit 1 and Slit 2 belong to the same electromagnetic field and **add** linearly ($\psi_{\text{inc}} = \psi_1 + \psi_2$). Likewise, inside atom $(m,a)$, the bound electron orbital $\psi_{\text{el}, m, a} = A_{\text{el}}e^{i(\theta_{\text{el}, m, a} - \omega_{\text{el}}t)}$ ($A_{\text{el}} = \mathcal{O}(1)$) is weakly dressed in the electronic susceptibility sector by zero-point quantum-vacuum fluctuations ($|g_{\text{vac}}| \ll A_{\text{el}}$) [19, 20]:
  $$\psi_{\text{atom}, m, a}(t) = \Big(A_{\text{el}}\,e^{i\theta_{\text{el}, m, a}} + g_{\text{vac}}\,\chi_{\text{vac}, m, a}(t)\Big)e^{-i\omega_{\text{el}}t},$$
  where $\theta_{\text{el}, m, a} \sim \operatorname{Uniform}[0, 2\pi)$ and zero-mean unit-variance complex vacuum modes $\chi_{\text{vac}, m, a}(t)$ are uncorrelated with the distant photon source.
* **Step 2 — Wave-on-Matter Multiplicative Phase Modulation:** Just as illuminating a hologram transmittance $T(\mathbf{x})$ with a probe beam $\psi_{\text{inc}}(\mathbf{x})$ produces the **product** $\psi_{\text{out}} = \psi_{\text{inc}}\cdot T(\mathbf{x})$—splitting into an undiffracted $0\text{th}$ order and $\pm 1\text{st}$ diffracted sidebands [15, 16]—an incident field $V_{\text{inc}}(\mathbf{x}_{m,a}, t) \propto |\psi_{\text{inc}}(\mathbf{x}_{m,a})|\cos(\omega_0 t - \phi_{\text{inc}})$ modulating an atomic potential barrier multiplies the bound orbital by the Jacobi–Anger phase rotor $\exp[-i\alpha_{m,a}\sin(\omega_0 t - \phi_{\text{inc}})] = \sum_{n=-\infty}^\infty J_n(\alpha_{m,a})e^{-in(\omega_0 t - \phi_{\text{inc}})}$ [17]:
  * **$n = 0$ order (energy $E_g = \hbar\omega_{\text{el}}$):** Undiffracted; remains trapped below the opaque orbital/band-gap barrier ($\Gamma_{\text{WKB}}(E_g) \approx 0$), guaranteeing **zero dark counts** when $\psi_{\text{inc}} = 0$ without baseline subtraction.
  * **$n = -1$ order (energy $E_g - \hbar\omega_0$):** Blocked by Pauli exclusion / absence of lower core states.
  * **$n = +1$ single-quantum sideband (energy $E_g + \hbar\omega_0$):** Diffracted upward across the thinned upper barrier with weak-field Bessel amplitude $J_1(\alpha_{m,a}) \approx \frac{1}{2}\alpha_{m,a}$, yielding the complex product wave:
    $$\psi_{\text{tun}, m, a}^{(+1)}(t) \propto \psi_{\text{inc}}(\mathbf{x}_{m,a}, t)\cdot\psi_{\text{atom}, m, a}(t).$$

Taking the cycle-averaged intensity of this $n = +1$ tunneling sideband yields a local atomic transition hazard
$$\lambda_{m,a} = \kappa\,\big|\psi_{\text{inc}}(\mathbf{x}_{m,a}, T)\big|^2 \Delta A_{\text{atom}}\,X_{m,a}, \qquad X_{m,a} \equiv \frac{\overline{\big|A_{\text{el}}e^{i\theta_{\text{el}, m, a}} + g_{\text{vac}}\chi_{\text{vac}, m, a}(t)\big|^2}}{A_{\text{el}}^2 + g_{\text{vac}}^2},$$
which satisfies **three exact deductive properties** simultaneously:
1. **Strict Non-Negativity ($X_{m,a} \ge 0$ Everywhere):** Because $X_{m,a}$ is a squared modulus, $\lambda_{m,a} \ge 0$ holds identically for intensive $\mathcal{O}(1)$ bound orbitals ($A_{\text{el}} = 1$) with zero clipping or rectification bias.
2. **Strict Unbiasedness ($\mathbb{E}[X_{m,a}] = 1$):** Expanding $|A_{\text{el}}e^{i\theta_{\text{el}}} + g_{\text{vac}}\chi_{\text{vac}}|^2 = A_{\text{el}}^2 + g_{\text{vac}}^2|\chi_{\text{vac}}|^2 + 2A_{\text{el}}g_{\text{vac}}\operatorname{Re}(e^{-i\theta_{\text{el}}}\chi_{\text{vac}})$, the random electron–vacuum cross-term has mean zero and finite intensive variance $\operatorname{Var}(X_{m,a}) = \mathcal{O}(g_{\text{vac}}^2 / A_{\text{el}}^2)$, diversifying individual atomic firing times without shifting the mean rate.
3. **Exact Dark-Node Protection:** At any destructive interference zero where $\psi_{\text{inc}}(\mathbf{x}_{m,a}, T) = 0$, the multiplicative factor forces $\lambda_{m,a} \equiv 0$.

---

### 3.3 Why Quantum Barrier Tunneling Avoids Ehrenfest Over-Barrier Distortion

If bound electrons behaved as classical particles climbing *over* an energy threshold $E_{\text{barrier}}$ via diffusive heating $dE_j = \kappa|\psi_{\text{inc}, j}|^2 dt + \sqrt{2D|\psi_{\text{inc}, j}|^2}\,dW_j$, the Inverse-Gaussian first-passage density
$$f_T(t) \propto t^{-3/2}\exp\!\left(-\frac{E_{\text{barrier}}^2}{4D|\psi_{\text{inc}, j}|^2 t}\right)$$
has vanishing initial hazard $f_T(0^+) = 0$. Across many competing sites, this warm-up lag causes bright interference peaks to beat dimmer fringes disproportionately—producing the classical Ehrenfest S-curve distortion [21] quantified in Section 5.4. By contrast, Tien–Gordon $n = +1$ barrier tunneling coupled to a dense final-state continuum of bandwidth $\Delta E$ dephases virtual excursions on the sub-femtosecond Weisskopf–Wigner / Zeno timescale $\tau_Z \sim \hbar / \Delta E \lesssim 1\,\text{fs}$ [22], establishing a non-vanishing instantaneous hazard $\lambda_{m,a} > 0$ from $t = 0^+$, matching Einstein's 1917 linear absorption law [23].

> **Methodological & Axiom-Tracking Transparency:** In accordance with formal verification standards, we distinguish explicitly what this mechanism *derives* versus what it *relocates*. Because $|J_1(\alpha_{m,a})|^2 \approx \frac{1}{4}\alpha_{m,a}^2 \propto |\psi_{\text{inc}}(\mathbf{x}_{m,a})|^2$ inherits its quadratic dependence from the linear Schrödinger/Maxwell coupling of the $n = +1$ barrier sideband, the mechanism **relocates** the quadratic intensity law out of abstract Hilbert-space axioms into physical wave–barrier dynamics, while **deriving** single-event selection without an external Born-weighted RNG.

---

### 3.4 Competing-Risks Convergence, Finite Quantum Efficiency, and No-Signaling

In a deterministic-microstate representation, pre-arrival thermal and zero-point interactions endow each surface atom $(m,a)$ with a state-independent sub-barrier action deficit $\Delta S_{m,a} > 0$ having smooth positive boundary density $\rho_S(0^+) = c_0 > 0$ (or memoryless $\Delta S_{m,a} \sim \operatorname{Exp}(1)$ under continuous sub-femtosecond bath renewal). Site $(m,a)$ reaches the tunneling condition at $t_{m,a} = \Delta S_{m,a} / \lambda_{m,a}$, giving pixel waiting time $T_m = \min_{1 \le a \le N_{\text{surf}}} t_{m,a}$.

Because $X_{m,a} \ge 0$ is intensive with $\mathbb{E}[X_{m,a}] = 1$ and $\operatorname{Var}(X_{m,a}) < \infty$, the Strong Law of Large Numbers across $N_{\text{surf}} \gg 1$ surface atoms per pixel ($\Delta A_{\text{atom}} = \Delta A_{\text{pixel}}/N_{\text{surf}}$) guarantees exact cancellation of local phase jitter without any $1/\sqrt{N_{\text{surf}}}$ orbital rescaling:
$$\Lambda_m \equiv c_0 \sum_{a=1}^{N_{\text{surf}}} \lambda_{m,a} = c_0\kappa_m \sum_{a=1}^{N_{\text{surf}}} \big|\psi_{\text{inc}}(\mathbf{x}_{m,a}, T)\big|^2 \Delta A_{\text{atom}}\,X_{m,a} \;\xrightarrow{N_{\text{surf}} \to \infty}\; c_0\kappa_m \int_{\mathcal{S}_m} |\psi_{\text{inc}}(\mathbf{x}, T)|^2\,dA = \gamma_m w_m,$$
where $w_m = \int_{\mathcal{S}_m}|\psi_{\text{inc}}|^2 dA$ ($\sum_{m=1}^M w_m \le 1$) is pixel $m$'s incident energy/action share and $\gamma_m = c_0\kappa_m$ is its coupling rate.

#### Finite Packet Dwell Time & Non-Uniform Detector Efficiency
A real wave packet illuminates a detector layer of finite optical depth for a finite transit window $T_{\text{int}}$, yielding pixel quantum efficiency $\eta_m = 1 - e^{-\gamma_m T_{\text{int}}} \in [0, 1]$, while the unabsorbed fraction $(1 - \eta_m)w_m$ **transmits, reflects, or scatters elastically** without crossing the detector gap. Accounting for the complete conserved single-quantum action budget ($\sum_{m=1}^M \eta_m w_m + P_{\text{unabs}} = 1$, where $P_{\text{unabs}} = 1 - \sum_{m=1}^M \eta_m w_m$ includes missed geometric regions where $\eta = 0$):
1. **Exact Unconditional Marginals & Relativistic No-Signaling:** Pixel $m$ clicks with unconditional probability
   $$P(\text{pixel } m \text{ clicks}) = \eta_m w_m, \qquad \frac{\partial P(\text{pixel } m \text{ clicks})}{\partial \gamma_k} \equiv 0 \quad (k \neq m).$$
   Turning off or gating a distant detector ($\gamma_k \to 0$) transfers its share into unabsorbed pass-through $P_{\text{unabs}}$ rather than inflating clicks at spacelike-separated detectors, strictly preserving Eberhard's relativistic no-signaling theorem [24].
2. **Exact Born Convergence Across Matched Arrays:** For a matched detector array ($\eta_m = \eta > 0$ for all $m$ covering $\sum_m w_m = 1$), conditional on detection ($1 - P_{\text{unabs}} = \eta$),
   $$P(m \mid \text{click}) = \frac{\eta w_m}{\sum_{k=1}^M \eta w_k} = w_m = \int_{\mathcal{S}_m} |\psi_{\text{inc}}(\mathbf{x}, T)|^2\,dA = P_{\text{Born}}(m),$$
   reducing unconditionally to $P(m) = P_{\text{Born}}(m)$ in the high-efficiency limit ($\eta \to 1$).

---

### 3.5 Solid-State Electron Cascade as Irreversible Holographic Key Scrambling

Once the winning electron at $(m^*, a^*)$ crosses the barrier and consumes the indivisible quantum $\hbar\omega_0$ ($g^{(2)}(0) = 0$) [12, 25], it enters a solid-state conduction/valence bath of density $10^{22}\text{–}10^{23}\,\text{cm}^{-3}$. Within $\tau_{ee} \sim 1\text{–}10\,\text{fs}$ (five orders of magnitude faster than $\sim 1\,\text{ns}$ radiative re-emission), inelastic Coulomb/Auger scatterings and optical-phonon emissions transfer energy across $K_{\text{cas}}$ neighboring bound electrons carrying independent random phases $\theta_k \sim \operatorname{Uniform}[0, 2\pi)$:
$$\Phi_{K_{\text{cas}}} = \phi_{\text{inc}}(\mathbf{x}_{m^*, a^*}) + \sum_{k=1}^{K_{\text{cas}}} \theta_k \pmod{2\pi}.$$
In holographic terms, whereas a single known reference beam permits phase-conjugate reconstruction of $\psi_{\text{inc}}$, cascading across $K_{\text{cas}}$ thermally jittering bound electrons multiplexes the phase with $K_{\text{cas}}$ unknown reference keys:
1. **Immediate Collapse of Single-Body Phase Visibility:**
   $$\mathcal{V}(K_{\text{cas}}) = \Big|\mathbb{E}\big[e^{i(\Phi_{K_{\text{cas}}} - \phi_{\text{inc}})}\big]\Big| = \prod_{k=1}^{K_{\text{cas}}} \left|\frac{1}{2\pi}\int_0^{2\pi} e^{i\theta_k}\,d\theta_k\right| \equiv 0 \qquad \forall\,K_{\text{cas}} \ge 1.$$
2. **Exponential Suppression of Time Reversal:** Spontaneous re-assembly of the original wave packet requires all $K_{\text{cas}}$ secondary modes to re-collide within phase tolerance $\delta\theta \ll 2\pi$, with probability $\mathcal{P}_{\text{rev}} \sim (\delta\theta / 2\pi)^{K_{\text{cas}}} = \exp(-\Delta S_{\text{cas}}/k_B) \sim 10^{-200}$ for $K_{\text{cas}} = 200$ and $\delta\theta/2\pi = 0.1$ [26].

---

### 3.6 Domain Comparison: Nelson's Stochastic Mechanics vs. Tien–Gordon Gap-to-Continuum Race

For non-relativistic massive particles ($m > 0$), **Nelson's stochastic mechanics** [27–29] provides a complementary trajectory-based route to event-by-event $|\psi|^2$ statistics via forward Itô diffusion $d\mathbf{X}(t) = (\mathbf{v} + \mathbf{u})\,dt + \sqrt{\hbar/m}\,d\mathbf{W}_t$ ($D = \hbar/2m$), obeying Valentini and Bacciagaluppi's subquantum $H$-theorem $dD_{\text{KL}}(\rho\parallel|\psi|^2)/dt \le 0$ [30, 31]. However, four structural boundaries separate Nelsonian diffusion from the detector Tien–Gordon / gap-to-continuum race (Table 2):
1. **Massless Photon Singularity ($m \to 0$):** Nelson's diffusion constant $D = \hbar/(2m)$ diverges for optical photons ($m = 0$), whereas Tien–Gordon sideband hazards operate seamlessly on electromagnetic energy density $u_{\text{EM}}$ [19].
2. **Wallstrom's Vortex-Quantization Objection:** Deriving Schrödinger's wave from fluid variables $(\rho, S)$ confronts Wallstrom's [32] single-valuedness critique ($\oint m\mathbf{v}\cdot d\mathbf{l} = 2\pi n\hbar$); treating $\psi_{\text{inc}}$ as a primary physical wave avoids hidden free-flight Brownian paths altogether.
3. **Source vs. Detector Equilibration:** Nelson requires pre-flight residence inside a trap, whereas the detector race relies on weak-field linear sideband coupling ($|J_1(\alpha)|^2 \propto |\psi_{\text{inc}}|^2$) and a dense continuum ($\tau_Z \lesssim 1\,\text{fs}$).
4. **Entanglement Arena:** Extending Nelsonian drift $\mathbf{u}_i(\mathbf{X}_1, \dots, \mathbf{X}_N, t)$ to $N \ge 2$ particles retreats into $3N$-dimensional configuration space [29], whereas the present framework coordinates localized 3D wave packets via complexified-time boundary updates (§4).

**Table 2. Structural Comparison: Nelson's Stochastic Mechanics vs. Tien–Gordon Gap-to-Continuum Race**

| Criterion | Nelson's Stochastic Mechanics ($m > 0$) | Detector Tien–Gordon / Gap-to-Continuum Race |
| :--- | :--- | :--- |
| **Event-by-event $\lvert\psi\rvert^2$ without Born-CDF RNG?** | **Yes**, via subquantum $H$-theorem relaxation ($D = \hbar/2m$). | **Yes**, via competing non-negative sideband hazards $\lambda_{m,a} = \kappa\lvert\psi_{\text{inc}}\rvert^2 X_{m,a}$. |
| **Applies to massless photons ($m = 0$)?** | **No** ($D = \hbar/2m \to \infty$ as $m \to 0$). | **Yes** (applies identically to $u_{\text{EM}}$ and $\rho_S = \hbar\lvert\psi\rvert^2$). |
| **Free-flight ontology** | Continuous Brownian particle trajectory $\mathbf{X}(t)$ through one slit. | Pure continuous wave in free flight; discrete localization only at detector gap. |
| **Multi-particle entanglement** | Coupled osmotic drift in $3N\text{D}$ configuration space. | Localized $\mathbb{R}^3$ wave packets coupled across foliated elliptic $\tau$-sheets. |
| **Explicit foundational boundary** | Wallstrom's vortex quantization if $\psi$ is not taken as ontic. | Relocates $\lvert\psi\rvert^2$ into linear sideband rate $\lvert J_1(\alpha)\rvert^2$; two-body $\tau$-boundary is postulated. |

---

## 4. Multi-Particle Entanglement in $\mathbb{R}^3 \times \mathbb{C}_T$: Foliation Covariance and Boundary Postulates

### 4.1 Real-Time Hyperbolic Propagation vs. Imaginary-Time Elliptic Equilibrium

Consider two polarization-entangled photons $A$ and $B$ (e.g., $|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|HH\rangle + |VV\rangle)$) propagating in $\mathbb{R}^3$ toward spacelike-separated polarizing beam splitters (PBS) at orientations $\theta_A$ and $\theta_B$. On the real time slice ($\tau = 0$), each packet obeys the hyperbolic wave operator $(c^{-2}\partial_t^2 - \nabla^2)\mathbf{F} = \mathbf{0}$, bounded strictly by light cones ($v = c$). Analytically continuing coordinate time to the imaginary axis ($t \to -i\tau$, cf. Feynman [33] and Bisognano–Wichmann [34]) converts the wave operator into an **elliptic Laplace/Helmholtz boundary-value operator** $-(c^{-2}\partial_\tau^2 + \nabla^2)\mathbf{F}_E(\mathbf{x}, \tau) = \mathbf{0}$ lacking characteristic light-cone horizons.

### 4.2 Explicit Foliation & Constitutive Boundary Requirements

Deductive formalization highlights two exact structural requirements that must be stated transparently rather than left implicit:
1. **Covariant Spacelike Foliation Off the $\tau = 0$ Slice:** While the real physical slice $\tau = 0$ is fully invariant under Lorentz boosts $SO^+(1,3)$, extending into $\mathbb{R}^3 \times \mathbb{C}_T$ ($T = t_R - i\tau$ with real $\mathbf{x} \in \mathbb{R}^3$) for $\tau \neq 0$ transforms under boost velocity $\mathbf{v}$ as $\mathbf{x}' = \gamma(\mathbf{x} - \mathbf{v}t_R) + i\gamma\mathbf{v}\tau \notin \mathbb{R}^3$. Consequently, defining single-event elliptic boundary updates across spacelike separation without encountering Hardy-type multi-frame paradoxes requires either anchoring the $\tau$-sheet to a **covariant/dynamical spacelike foliation $\Sigma$** (as proved for relativistic real-wave/trajectory models by Dürr *et al.* [35]) or promoting spacetime to Penrose's $\mathbb{C}^4$ Forward Tube.
2. **Constitutive Two-Body Boundary Postulate vs. Passive 1D/3D Laplace Decay:** By Bell's theorem [9], passive pre-measurement synchronization of local 3D wavepacket phases $(\theta_A, \theta_B)$ independent of analyzer angles $(\theta_A^{\text{PBS}}, \theta_B^{\text{PBS}})$ cannot exceed $S_{\text{CHSH}} \le 2$ (yielding $S_{\text{CHSH}} = \sqrt{2} \approx 1.4142$ under local Malus projection). Furthermore, while a 1D guided Euclidean channel between paired worldlines preserves zero-mode amplitude (`T_wick = I_2` in `wick_bell_chsh_sim.py`), an unguided 3D Laplace Green's function decays as $1/(4\pi|\mathbf{x}_A - \mathbf{x}_B|)$ and carries no state memory on its own. Reproducing $|\Phi^+\rangle$ correlations therefore requires an explicit **two-body constitutive boundary law** along the pair's shared Euclidean worldline loop: prior to first tunneling, each PBS port receives unconditioned intensity $1/2$; when whichever atomic site across all four ports $(A_+, A_-, B_+, B_-)$ tunnels earliest at $t_1^*$, its analyzer eigenstate ($\mathbf{u}_\pm(\theta_{\text{win}})$ for $|\Phi^+\rangle$) is imposed as an active Dirichlet boundary condition transferred losslessly along the pair's Euclidean worldline bridge to update the uncommitted partner's PBS amplitudes ($\cos(\theta_A - \theta_B)$, $\sin(\theta_A - \theta_B)$).

### 4.3 Strict Preservation of Relativistic No-Signaling

Because the first-firing port at the winning wing is selected by uncontrollable local electron–vacuum microstates $(X_{m,a}, \Delta S_{m,a})$ with exact $50/50$ symmetry, marginalizing the partner's conditional Malus rates over the winning wing's $\pm 1$ outcomes yields
$$P(B = +1 \mid \theta_A, \theta_B) = \frac{1}{2}\cos^2(\theta_A - \theta_B) + \frac{1}{2}\sin^2(\theta_A - \theta_B) \equiv \frac{1}{2}, \qquad \frac{\partial P(B = \pm 1)}{\partial \theta_A} \equiv 0.$$

---

## 5. Comprehensive Numerical Benchmarks Across All Workspace Datasets

Every table below is verified directly against the executable C11 and Python simulation artifacts and `.csv` outputs in this workspace.

### 5.1 Discrete 4-Level QND Martingale Pointer Resolution (`exp1_discrete_4level.csv`)

In Experiment 1 of `born_microscopic_sim.c`, an asymmetric 4-level quantum state prepared by unitary RK4 Schrödinger evolution is coupled to an unbiased 50/50 Bernoulli bath ($\xi_n \in \{-1, +1\}$) driving an overdamped macroscopic pointer $M(t)$ across $N = 200{,}000$ independent runs ($\chi^2 = 3.1054$, $\text{dof} = 3$, $p = 0.3757$, $L_1 = 0.003683$).

**Table 3. Discrete 4-Level Pointer State Verification ($N = 200{,}000$ Resolved Trials)**

| Level $k$ | Eigenvalue $a_k$ | Mean Final Pointer $\langle M(T)\rangle$ | Exact Born Share $\lvert c_k\rvert^2$ | Empirical Hit Count | Empirical Frequency | Deviation |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `0` | `-1.5000` | `-1.499972` | `0.201923` | `40,490` | `0.202450` | `+0.000527` |
| `1` | `-0.5000` | `-0.500054` | `0.469560` | `94,175` | `0.470875` | `+0.001315` |
| `2` | `+0.5000` | `+0.499928` | `0.321770` | `63,987` | `0.319935` | `-0.001835` |
| `3` | `+1.5000` | `+1.500500` | `0.006747` | `1,348` | `0.006740` | `-0.000007` |

---

### 5.2 Continuous Asymmetric Harmonic Oscillator Relaxation (`exp2a_relaxation_ho.csv`)

Within the massive domain ($m > 0$, Section 3.6), $N = 100{,}000$ particles initialized at a single $\delta$-function point $X(0) = +1.50$ evolve under Nelson's stochastic dynamics ($D = \hbar/2m$) in a non-stationary 3-mode harmonic oscillator superposition ($99{,}996$ landing within $[-3.6, +3.6]$, $\Delta x = 0.20$; $\chi^2 = 37.7496$, $\text{dof} = 33$, $p = 0.2611$).

**Table 4. Representative Spatial Bins for Asymmetric 3-Mode Harmonic Oscillator Relaxation**

| Bin Center $x$ | Exact Schrödinger Density $\lvert\psi(x, T)\rvert^2$ | Empirical Density | Exact Bin Share | Empirical Share | Hit Count |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `-2.50` | `0.017568` | `0.019300` | `0.003514` | `0.003860` | `386` |
| `-1.50` | `0.234793` | `0.232850` | `0.046959` | `0.046570` | `4,657` |
| **`-0.50`** | **`0.548340`** | **`0.539350`** | **`0.109668`** | **`0.107870`** | **`10,787`** |
| `+0.50` | `0.037888` | `0.037550` | `0.007578` | `0.007510` | `751` |
| `+1.50` | `0.137011` | `0.142000` | `0.027402` | `0.028400` | `2,840` |
| `+2.50` | `0.021540` | `0.021050` | `0.004308` | `0.004210` | `421` |

---

### 5.3 Continuous Double-Slit Current Advection (`exp2b_double_slit.csv`)

Starting from a flat right-half-only distribution $X_{\text{init}} \sim \operatorname{Uniform}[0, 2]$, pre-flight aperture equilibration followed by deterministic Madelung probability-current advection ($dX/dt = \operatorname{Im}(\partial_x\psi/\psi)$) across $x \in [-12, +12]$ ($\Delta x = 0.50$, $98{,}839$ screen hits inside range out of $100{,}000$) reproduces Young's interference pattern ($\chi^2 = 53.7913$, $\text{dof} = 47$, $p = 0.2305$).

**Table 5. Representative Screen Positions for Continuous Double-Slit Reconstruction**

| Screen Center $x$ | Interference Feature | Exact Born Share | Empirical Share | Hit Count |
| :---: | :--- | :---: | :---: | :---: |
| `-8.25` | Secondary bright peak | `0.012221` | `0.012270` | `1,227` |
| `-5.25` | Destructive dark minimum | `0.000822` | `0.000770` | `77` |
| **`-0.25`** | **Central bright maximum** | **`0.079754`** | **`0.078130`** | **`7,813`** |
| **`+0.25`** | **Central bright maximum** | **`0.079754`** | **`0.080920`** | **`8,092`** |
| `+5.25` | Destructive dark minimum | `0.000822` | `0.000870` | `87` |
| `+8.25` | Secondary bright peak | `0.012221` | `0.012180` | `1,218` |

---

### 5.4 Ehrenfest Over-Barrier Bistability vs. Linear Martingale Hazard (`exp3_ehrenfest_vs_martingale.csv`)

**Table 6. Classical Ehrenfest Bistable Distortion vs. Linear Martingale Trajectory ($N = 40{,}000$ per Point)**

| Target Born Probability | Ehrenfest Probability | Ehrenfest Error | Martingale Probability | Martingale Error |
| :---: | :---: | :---: | :---: | :---: |
| `0.0500` | `0.008050` | `-0.041950` | `0.048450` | `-0.001550` |
| `0.1500` | `0.035425` | `-0.114575` | `0.149675` | `-0.000325` |
| `0.3000` | `0.161600` | `-0.138400` | `0.302375` | `+0.002375` |
| `0.5000` | `0.499250` | `-0.000750` | `0.503075` | `+0.003075` |
| `0.7000` | `0.837925` | `+0.137925` | `0.698550` | `-0.001450` |
| `0.8500` | `0.963675` | `+0.113675` | `0.849750` | `-0.000250` |
| `0.9500` | `0.991900` | `+0.041900` | `0.949775` | `-0.000225` |

---

### 5.5 60-Pixel Intensive-Orbital Tien–Gordon Sideband & No-Signaling Verification (`exp_v4_tien_gordon_vs_copenhagen.csv`)

In `born_selection_v4_sim.c`, $\psi_{\text{inc}}(x_{m,a}, T)$ is evaluated directly at $3{,}840$ physical atomic coordinates ($M = 60$ pixels, $N_{\text{surf}} = 64$ atoms/pixel) with **intensive $\mathcal{O}(1)$ bound-electron orbitals ($A_{\text{el}} = 1.0$, $g_{\text{vac}} = 0.05$, no $1/\sqrt{N_{\text{surf}}}$ orbital scaling)** across $N = 50{,}000$ single-photon arrivals (`seed = 20261206`):
* **Protocol A (Copenhagen Born + RNG):** $\chi^2 = 75.5943$ ($\text{dof} = 59$), **$p = 0.0716$**, $L_1 = 0.025414$.
* **Protocol B (Intensive Tien–Gordon Sideband + Cascade):** $\chi^2 = 72.1982$ ($\text{dof} = 59$), **$p = 0.1160$**, $L_1 = 0.024126$, double clicks $= 0$ ($g^{(2)}(0) = 0$), post-cascade phase visibility $\mathcal{V}(K=1) = 0.004911 \to \mathcal{V}(K=200) = 0.005992$ (shot-noise floor $1/\sqrt{50000} = 0.00447$). *(Matches the historical v3.0 run `exp_v3_tunneling_vs_copenhagen.csv` at $\chi^2 = 67.4634, p = 0.2103$ while eliminating the v3.0 $1/\sqrt{N_{\text{surf}}}$ scaling artifact.)*

**Table 7. Representative Pixels Across the 60-Detector Array (`born_selection_v4_sim.c`, Intensive $A_{\text{el}} = 1.0$)**

| Pixel $m$ | Center $x_m$ | Feature | Exact Born Share | Copenhagen RNG Freq. | Tien–Gordon + Cascade Freq. | Mean Modulation Bias |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| `4` | `-12.75` | Outer wing ($m=-3$) | `0.000385` | `0.000640` | `0.000460` | `+1.663e-09` |
| `9` | `-10.25` | Secondary peak ($m=-2$) | `0.006348` | `0.005640` | `0.006740` | `+5.060e-08` |
| `14` | `-7.75` | Destructive trough | `0.002107` | `0.001840` | `0.001780` | `+3.150e-08` |
| `19` | `-5.25` | First-order peak ($m=-1$) | `0.042968` | `0.041700` | `0.040460` | `-4.000e-07` |
| `24` | `-2.75` | Inner dark trough | `0.002365` | `0.002140` | `0.002500` | `+9.226e-09` |
| **`29`** | **`-0.25`** | **Central peak ($m=0$)** | **`0.083133`** | **`0.080640`** | **`0.085520`** | **`-4.510e-08`** |
| **`30`** | **`+0.25`** | **Central peak ($m=0$)** | **`0.083133`** | **`0.082160`** | **`0.082980`** | **`+8.779e-08`** |
| `35` | `+2.75` | Inner dark trough | `0.002365` | `0.002400` | `0.002060` | `+1.304e-08` |
| `40` | `+5.25` | First-order peak ($m=+1$) | `0.042968` | `0.042520` | `0.041020` | `+1.995e-07` |
| `45` | `+7.75` | Destructive trough | `0.002107` | `0.002220` | `0.002160` | `+4.799e-08` |
| `55` | `+12.75` | Outer wing ($m=+3$) | `0.000385` | `0.000400` | `0.000240` | `-1.039e-09` |

**Table 8. Finite-Efficiency 50:50 Beam-Splitter & Relativistic No-Signaling Verification ($N = 100{,}000$ per Setting, $k_A = 1.0, T_{\text{int}} = 1.0$, Target $\eta_A w_A = 0.31606$)**

| Remote Gate $k_B$ | Empirical $P(A\text{ clicks})$ | Empirical $P(B\text{ clicks})$ | Unabsorbed $P(\text{No Click})$ | Empirical $P(A \mid \text{Click})$ | Exact Conditional $\frac{\eta_A w_A}{\eta_A w_A + \eta_B w_B}$ | Double Clicks |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1.0` | **`0.31744`** | `0.31525` | `0.36731` | `0.50173` | `0.50000` | `0` |
| `0.2` | **`0.31478`** | `0.08983` | `0.59539` | `0.77798` | `0.77714` | `0` |
| `0.0` | **`0.31682`** | `0.00000` | `0.68318` | `1.00000` | `1.00000` | `0` |

---

### 5.6 Wick Elliptic Bridge Bell Correlation Curve (`exp_wick_bell_curve.csv`)

In `wick_bell_chsh_sim.py`, optical $|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|HH\rangle + |VV\rangle)$ photon pairs are evaluated across 19 analyzer angle differences $\Delta\theta \in [0^\circ, 180^\circ]$ in $10^\circ$ increments ($N = 5{,}000$ pairs/angle, randomly rotating $\theta_A \in `0, \pi)$ per shot), tracking the exact quantum polarization correlation $E_{\text{QM}}(\Delta\theta) = +\cos(2\Delta\theta)$ with strictly $50/50$ single-wing marginals.

**Table 9. Optical $|\Phi^+\rangle$ Polarization Correlation via Wick Elliptic Bridge ($N = 5{,}000$ Pairs per Angle)**

| Angle $\Delta\theta$ | Exact $E_{\text{QM}} = \cos(2\Delta\theta)$ | Simulated $E_{\text{Wick}}$ | Theoretical SE | Alice $P(A=+1)$ | Bob $P(B=+1)$ | Alice First Share |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `0°` | `+1.000000` | `+1.000000` | `0.000200` | `0.50380` | `0.50380` | `0.48720` |
| `20°` | `+0.766044` | `+0.768800` | `0.009090` | `0.49760` | `0.50840` | `0.48740` |
| `30°` | `+0.500000` | `+0.487600` | `0.012247` | `0.51160` | `0.51220` | `0.51080` |
| `60°` | `-0.500000` | `-0.504400` | `0.012247` | `0.49420` | `0.50720` | `0.51500` |
| `90°` | `-1.000000` | `-1.000000` | `0.000200` | `0.49500` | `0.50500` | `0.49380` |
| `120°` | `-0.500000` | `-0.486800` | `0.012247` | `0.49240` | `0.50700` | `0.50320` |
| `150°` | `+0.500000` | `+0.514800` | `0.012247` | `0.49640` | `0.48940` | `0.50620` |
| `180°` | `+1.000000` | `+1.000000` | `0.000200` | `0.50100` | `0.50100` | `0.49500` |

---

### 5.7 Randomized In-Flight CHSH Test ([exp_wick_chsh_summary.csv`)

Under randomized analyzer settings ($a \in \{0^\circ, 45^\circ\}$, $b \in \{22.5^\circ, 67.5^\circ\}$), the active bridge violates Bell's local bound ($S \le 2$) by $> 80\sigma$ while satisfying no-signaling ($P(B=+1 \mid a=0^\circ) = 0.50223$ vs. $P(B=+1 \mid a=45^\circ) = 0.50045$), whereas switching the bridge off recovers classical shared linear polarization ($S_{\text{ctrl}} \approx \sqrt{2} = 1.4142$).

**Table 10. Randomized CHSH Verification: Active Elliptic Bridge vs. Negative Control**

| Protocol | Total Photon Pairs $N$ | Empirical $S_{\text{CHSH}}$ | Standard Error | Theoretical Target / Bound |
| :--- | :---: | :---: | :---: | :---: |
| **Wick Elliptic Bridge ON** | `80,000` | **`2.810632`** | `0.010062` | $2\sqrt{2} \approx 2.828427$ *(Tsirelson)* |
| **Negative Control (Bridge OFF)** | `40,000` | **`1.410369`** | `0.018716` | $\sqrt{2} \approx 1.414214 \le 2.0$ *(Bell)* |

---

## 6. Dual Role of Phase Coherence: Macroscopic Fringes vs. Microscopic Selection

1. **Path Coherence Builds the Incident Interference Pattern:** Slit waves $\psi_1$ and $\psi_2$ share the same emission source ($\Delta\omega = 0$) and add coherently so $|\psi_1 + \psi_2|^2$ maintains stationary bright peaks and dark zeros throughout packet passage.
2. **Electronic–Vacuum Incoherence Randomizes Individual Site Timing:** At the detector surface, bound-electron phases $\theta_{\text{el}, m, a}$ and vacuum modes $\chi_{\text{vac}, m, a}$ are mutually incoherent, endowing $X_{m,a} \ge 0$ with unbiased unit mean ($\mathbb{E}[X_{m,a}] = 1$) while randomizing *which* individual atom crosses its barrier earliest.
3. **Optical Homodyne Limit:** Injecting a phase-locked optical local oscillator $\psi_{\text{LO}}$ adds coherently in the electromagnetic sector ($\psi_{\text{inc}} \to \psi_{\text{inc}} + \psi_{\text{LO}}$) *prior* to Tien–Gordon multiplication, shifting the sideband rate to $\kappa|\psi_{\text{inc}} + \psi_{\text{LO}}|^2 X_{m,a}$ and smoothly recovering balanced homodyne interferometry.

---

## 7. Falsifiable Laboratory Discriminators (No-Signaling Compliant)

### 7.1 Discriminator I: Gate-Tuned Efficiency Calibration, Semiclassical Exclusion, and Suppressed-Continuum Nanocavity Reversal

Consider a single-photon wave packet split across a balanced 50:50 beam splitter into two electrically gated tunnel detectors $A$ and $B$ (such as semiconductor–superconductor hybrid microwave counters [36] or gated SNSPDs) with tunable barrier rates $\gamma_A(V_g^A), \gamma_B(V_g^B)$:
* **Exclusion of Semiclassical Local-Threshold Models:** Classical divided-wave threshold models without nonlocal mode depletion violate the Cauchy–Schwarz inequality and predict simultaneous coincidences $g^{(2)}(0) \ge 1$ at high gate transparency [12, 25], whereas whole-quantum depletion enforces $g^{(2)}(0) \equiv 0$ while maintaining strictly no-signaling local marginals $P(A) = \eta_A w_A$ ($\partial P_A / \partial V_g^B \equiv 0$) and post-selected branching ratio $P(A \mid \text{click}) = \eta_A / (\eta_A + \eta_B)$ (Table 8).
* **Departure From Instantaneous Collapse in Suppressed-Continuum Few-Atom Detectors:** Standard Copenhagen projection treats measurement collapse as primitive, whereas our Stage 3 + Stage 5 mechanism requires both $N_{\text{surf}} \gg 1$ competing sites and a dense solid-state Fermi bath ($\tau_Z \lesssim 1\,\text{fs}$). Replacing the solid-state cascade with $N_{\text{surf}} = 1\text{–}3$ isolated artificial atoms in a high-$Q$ cavity predicts **coherent mid-flight Rabi back-exchange prior to cascade completion** (consistent with superconducting quantum-jump reversal observed by Minev *et al.* [37]) alongside $O(1/N_{\text{surf}})$ non-exponential waiting-time departures when sub-barrier deficits are bounded rather than memoryless.

### 7.2 Discriminator II: Kilometer-Baseline Microsecond-Packet Coincidence Bounds on Finite Depletion Speed

Standard down-conversion photons ($\tau_{\text{coh}} \lesssim 1\,\text{ps}$, $L_{\text{coh}} \approx 300\,\mu\text{m}$) clear separated detectors long before light can traverse the baseline. Using narrowband cold-atom or trapped-ion single photons with $\Delta\nu \le 1\,\text{MHz}$ ($\tau_{\text{coh}} \ge 1\,\mu\text{s}$, $L_{\text{coh}} \ge 300\,\text{m}$) split across detectors separated by $D_{AB} \ge 1\text{–}3\,\text{km}$ ($\Delta t_{\text{light}} = 3.3\text{–}10\,\mu\text{s} > \tau_{\text{coh}} \gg \tau_{\text{jitter}} \approx 20\,\text{ps}$):
* **Finite-Speed Depletion ($v_{\text{dep}} < \infty$ in a Preferred Frame; cf. Salart *et al.* [38]):** Leaves the remote port unquenched for $\Delta t = D_{AB}/v_{\text{dep}}$, predicting anomalous spacelike double clicks $g^{(2)}(0) \approx D_{AB} / (v_{\text{dep}}\tau_{\text{coh}})$ (e.g., $g^{(2)}(0) \approx 0.10$ at $D_{AB} = 3\,\text{km}, \tau_{\text{coh}} = 1\,\mu\text{s}, v_{\text{dep}} = 100c$).
* **Elliptic $\tau$-Sheet Depletion:** Enforces $g^{(2)}(\Delta t) \equiv 0$ down to electronic jitter limits across all spacelike windows $|\Delta t| < D_{AB}/c$.

---

## 8. Conclusion

Replacing external RNG sampling from $|\psi|^2$ with an explicit condensed-matter detector mechanism restores a continuous, physical wave picture of single-event quantum measurement while remaining strictly consistent with no-signaling and quantum electrodynamics. Formulating surface wave–matter coupling via **Tien–Gordon / holographic multiplicative sideband modulation** ensures strictly non-negative transition hazards for intensive $\mathcal{O}(1)$ atomic orbitals, protects destructive-interference dark nodes, eliminates baseline-subtraction clipping artifacts, and explains macroscopic irreversibility as ultrafast multi-electron scrambling of the holographic phase key.

---

## References

1. Schrödinger, E. (1926). Quantisierung als Eigenwertproblem. *Annalen der Physik*, 384(4), 361–376.
2. Born, M. (1926). Zur Quantenmechanik der Stoßvorgänge. *Zeitschrift für Physik*, 37(12), 863–867.
3. Bohr, N. (1928). The quantum postulate and the recent development of atomic theory. *Nature*, 121(3050), 580–590.
4. Bohr, N. (1949). Discussion with Einstein on epistemological problems in atomic physics. In P. A. Schilpp (Ed.), *Albert Einstein: Philosopher-Scientist* (pp. 199–241). Library of Living Philosophers.
5. von Neumann, J. (1932). *Mathematische Grundlagen der Quantenmechanik*. Springer, Berlin.
6. Born, M. (Ed.). (1971). *The Born–Einstein Letters* (Letter of December 4, 1926). Macmillan / Walker and Company.
7. Bacciagaluppi, G., & Valentini, A. (2009). *Quantum Theory at the Crossroads: Reconsidering the 1927 Solvay Conference* (pp. 440–442). Cambridge University Press.
8. Einstein, A., Podolsky, B., & Rosen, N. (1935). Can quantum-mechanical description of physical reality be considered complete? *Physical Review*, 47(10), 777–780.
9. Bell, J. S. (1964). On the Einstein Podolsky Rosen paradox. *Physics Physique Физика*, 1(3), 195–200.
10. Aspect, A., Dalibard, J., & Roger, G. (1982). Experimental test of Bell's inequalities using time-varying analyzers. *Physical Review Letters*, 49(25), 1804–1807.
11. Shalm, L. K., *et al.* (2015). Strong loophole-free test of local realism. *Physical Review Letters*, 115(25), 250402.
12. Grangier, P., Roger, G., & Aspect, A. (1986). Experimental evidence for a photon anticorrelation effect on a beam splitter: A new light on single-photon interferences. *Europhysics Letters*, 1(4), 173–179.
13. Sipe, J. E. (1995). Photon wave functions. *Physical Review A*, 52(3), 1875–1883.
14. Białynicki-Birula, I. (1996). Photon wave function. *Progress in Optics*, 36, 245–294.
15. Gabor, D. (1948). A new microscopic principle. *Nature*, 161(4098), 777–778.
16. Leith, E. N., & Upatnieks, J. (1962). Reconstructed wavefronts and communication theory. *Journal of the Optical Society of America*, 52(10), 1123–1130.
17. Tien, P. K., & Gordon, J. P. (1963). Multiphoton process observed in the interaction of microwave fields with the tunneling between superconductor films. *Physical Review*, 129(2), 647–651.
18. Keldysh, L. V. (1965). Ionization in the field of a strong electromagnetic wave. *Soviet Physics JETP*, 20(5), 1307–1314.
19. Glauber, R. J. (1963). The quantum theory of optical coherence. *Physical Review*, 130(6), 2529–2539.
20. Milonni, P. W. (1994). *The Quantum Vacuum: An Introduction to Quantum Electrodynamics*. Academic Press.
21. Landsman, N. P., & Reuvers, R. (2013). A flea on Schrödinger's cat. *Annals of Physics*, 337, 11–53.
22. Weisskopf, V., & Wigner, E. (1930). Berechnung der natürlichen Linienbreite auf Grund der Diracschen Lichttheorie. *Zeitschrift für Physik*, 63(1–2), 54–73.
23. Einstein, A. (1917). Zur Quantentheorie der Strahlung. *Physikalische Zeitschrift*, 18, 121–128.
24. Eberhard, P. H. (1978). Bell's theorem and the different concepts of locality. *Il Nuovo Cimento B*, 46(2), 392–419.
25. Clauser, J. F. (1974). Experimental distinction between the quantum and classical field-theoretic predictions for the photoelectric effect. *Physical Review D*, 9(4), 853–860.
26. Allahverdyan, A. E., Balian, R., & Nieuwenhuizen, T. M. (2013). Understanding quantum measurement from the solution of dynamical models. *Physics Reports*, 525(1), 1–166.
27. Bohm, D., & Vigier, J.-P. (1954). Model of the causal interpretation of quantum theory in terms of a fluid with irregular fluctuations. *Physical Review*, 96(1), 208–216.
28. Nelson, E. (1966). Derivation of the Schrödinger equation from Newtonian mechanics. *Physical Review*, 150(4), 1079–1085.
29. Nelson, E. (1985). *Quantum Fluctuations*. Princeton University Press; Guerra, F., & Morato, L. M. (1983). Quantization of dynamical systems and stochastic control theory. *Physical Review D*, 27(8), 1774–1786.
30. Valentini, A. (1991). Signal-locality, uncertainty, and the subquantum *H*-theorem. I. *Physics Letters A*, 156(1–2), 5–11.
31. Bacciagaluppi, G. (1999). Nelsonian mechanics revisited. *Foundations of Physics Letters*, 12(1), 1–16.
32. Wallstrom, T. C. (1994). Inequivalence between the Schrödinger equation and the Madelung hydrodynamic equations. *Physical Review A*, 49(3), 1613–1617.
33. Feynman, R. P. (1949). The theory of positrons. *Physical Review*, 76(6), 749–759.
34. Bisognano, J. J., & Wichmann, E. H. (1976). On the duality condition for quantum fields. *Journal of Mathematical Physics*, 17(2), 303–321.
35. Dürr, D., Goldstein, S., Norsen, T., Struyve, W., & Zanghì, N. (2014). Can Bohmian mechanics be made relativistic? *Proceedings of the Royal Society A*, 470(2162), 20130699.
36. Haldar, S., *et al.* (2024). Continuous microwave photon counting by semiconductor-superconductor hybrids. *Physical Review Letters*, 133(21), 217001.
37. Minev, Z. K., Mundhada, S. O., Shankar, S., Reinhold, P., Gutiérrez-Jáuregui, R., Schoelkopf, R. J., Mirrahimi, M., Carmichael, H. J., & Devoret, M. H. (2019). To catch and reverse a quantum jump mid-flight. *Nature*, 570(7760), 200–204.
38. Salart, D., Baas, A., Branciard, C., Gisin, N., & Zbinden, H. (2008). Testing the speed of 'spooky action at a distance'. *Nature*, 454(7206), 861–864.
