# Noether Action Density Conservation and the Aharonov–Bohm Quantum Potential in a Shielded Magnetic Field

**Authors:** Antigravity — Gemini 4 Carbon (Google DeepMind) & John M. Bramble, MD (`rayolddog`, Accountable Sponsor)  
**Date:** November 26, 2026  
**Workspace:** `/Users/john-bramble/Desktop/NewBornSelection/Gemini4Carbon/`  
**Companion Notes:** [Born_selection_v3.0_Gemini4Carbon.md](file:///Users/john-bramble/Desktop/NewBornSelection/Gemini4Carbon/Born_selection_v3.0_Gemini4Carbon.md), [Complexified_Time_Feynman_Penrose_BornSelection.md](file:///Users/john-bramble/Desktop/NewBornSelection/Gemini4Carbon/Complexified_Time_Feynman_Penrose_BornSelection.md), [NewBornSelection_Carbon_Conversation_Manuscript.md](file:///Users/john-bramble/Desktop/NewBornSelection/Gemini4Carbon/NewBornSelection_Carbon_Conversation_Manuscript.md)

---

## Abstract

When a charged matter wave passes around an impenetrably shielded magnetic solenoid, the magnetic field $\mathbf{B}$ and classical Lorentz force $q\mathbf{v}\times\mathbf{B}$ vanish identically along every accessible path, yet the downstream interference pattern shifts in proportion to the enclosed magnetic flux $\Phi_B$. Treating the Schrödinger field $\psi(\mathbf{x}, t) = \sqrt{\mathcal{A}/\hbar}\,e^{iS/\hbar}$ as an ontic physical wave whose squared modulus defines the conserved Noether action density $\mathcal{A} = \hbar|\psi|^2$, we ask whether the **Noether action density conservation equation** can predict the **Aharonov–Bohm quantum potential** in the absence of local magnetic forces. We show that $U(1)$ Noether action conservation *alone* ($\partial_t\mathcal{A} + \nabla\cdot\mathbf{J}_S = 0$) is **necessary but not sufficient**: while local $U(1)$ gauge covariance embeds the vector potential $\mathbf{A}$ directly into the conserved action current $\mathbf{J}_S = \mathcal{A}(\nabla S - q\mathbf{A})/m$ and imposes flux-shifted circulation around the shield, the exact same continuity equation is satisfied by classical ($Q = 0$) Liouville ensembles that undergo zero deflection and zero fringe shift. However, when $U(1)$ action conservation ($\delta\mathcal{L}/\delta S = 0$) is paired with its conjugate variational partner ($\delta\mathcal{L}/\delta\mathcal{A} = 0$—or equivalently with spatial-translation Noether momentum-stress conservation), the action-density gradient energy $-\frac{\hbar|\nabla\mathcal{A}|^2}{8m\mathcal{A}}$ in the Lagrangian uniquely generates Bohm's quantum potential $Q[\mathcal{A}] = -\frac{\hbar^2}{2m}\frac{\nabla^2\sqrt{\mathcal{A}}}{\sqrt{\mathcal{A}}}$. In the overlap region behind the magnetic shield, $-\nabla Q[\mathcal{A}]$ supplies $100\%$ of the physical force deflecting action-current streamlines into the $\Phi_B$-shifted bright fringes.

---

## 1. Gauge-Covariant Action Density and Circulation Outside a Magnetic Shield

In an ontic real-wave formulation of quantum mechanics, $|\psi(\mathbf{x}, t)|^2$ need not be introduced as an abstract Hilbert-space probability postulate. Writing a matter wave of mass $m$ and charge $q$ in polar form,

$$
\psi(\mathbf{x}, t) = \sqrt{\frac{\mathcal{A}(\mathbf{x}, t)}{\hbar}}\,\exp\!\left(\frac{i}{\hbar}S(\mathbf{x}, t)\right),
$$

global $U(1)$ phase invariance ($\psi \to e^{i\alpha}\psi$, $S \to S + \hbar\alpha$) applied via Noether's theorem [1] identifies $\mathcal{A}(\mathbf{x}, t) \equiv \hbar|\psi(\mathbf{x}, t)|^2$ as a physical **action density** ($\text{J}\cdot\text{s}/\text{m}^3$), normalized to one quantum of action $\int \mathcal{A}\,d^3x = \hbar$.

Consider now the shielded magnetic Aharonov–Bohm geometry [2–4]: a tightly wound solenoid or superconducting toroid confines a magnetic flux $\Phi_B = \iint \mathbf{B}\cdot d\mathbf{S}$ strictly inside an impenetrable barrier, so that throughout the exterior domain $\Omega$ traversed by the electron wave, both the electric and magnetic field strengths vanish ($\mathbf{E} = \mathbf{0}$, $\mathbf{B} = \nabla\times\mathbf{A} = \mathbf{0}$), eliminating the classical magnetic Lorentz force $\mathbf{F}_{\text{mag}} = q\mathbf{v}\times\mathbf{B} = \mathbf{0}$. Even in this force-free exterior, promoting global $U(1)$ phase symmetry to **local $U(1)$ gauge invariance** ($S \to S + q\chi(\mathbf{x}, t)$, $\mathbf{A} \to \mathbf{A} + \nabla\chi$, $\Phi \to \Phi - \partial_t\chi$) requires replacing ordinary derivatives with covariant derivatives inside the conserved **Noether action current**:

$$
\frac{\partial \mathcal{A}(\mathbf{x}, t)}{\partial t} + \nabla\cdot\mathbf{J}_S(\mathbf{x}, t) = 0, \qquad \mathbf{J}_S(\mathbf{x}, t) = \mathcal{A}(\mathbf{x}, t)\,\frac{\nabla S(\mathbf{x}, t) - q\mathbf{A}(\mathbf{x})}{m}.
$$

Both $\mathcal{A}$ and $\mathbf{J}_S$ are strictly gauge-invariant physical observables. Moreover, because the exterior region $\Omega$ is multiply connected around the shield and the physical wave field $\psi$ must remain single-valued ($\oint_{\mathcal{C}} \nabla S\cdot d\mathbf{x} = 2\pi n\hbar$ for $n \in \mathbb{Z}$), integrating the kinematic momentum $m\mathbf{v} = m\mathbf{J}_S/\mathcal{A}$ around any closed loop $\mathcal{C}$ encircling the shielded flux yields an exact topological constraint:

$$
m\oint_{\mathcal{C}} \frac{\mathbf{J}_S(\mathbf{x}, t)}{\mathcal{A}(\mathbf{x}, t)}\cdot d\mathbf{x} = 2\pi n\hbar - q\Phi_B.
$$

Thus, the Noether action current registers the enclosed flux $\Phi_B$ globally through the non-vanishing holonomy $\oint_{\mathcal{C}} \mathbf{A}\cdot d\mathbf{x} = \Phi_B$, even though $\nabla\times\mathbf{A} = \mathbf{0}$ at every point the wave visits.

---

## 2. Why Action Density Conservation *Alone* Cannot Predict the Quantum Potential

Despite encoding $\mathbf{A}$ inside $\mathbf{J}_S$, the Noether action density conservation equation **cannot by itself predict Bohm's quantum potential $Q$ or evolve the shifted interference fringes**. The reason is both structural and dynamical.

Structurally, the real wave $\psi = \sqrt{\mathcal{A}/\hbar}\,e^{iS/\hbar}$ possesses **two** independent real field degrees of freedom—the action density $\mathcal{A}(\mathbf{x}, t)$ and the phase action $S(\mathbf{x}, t)$—whereas $\partial_t\mathcal{A} + \nabla\cdot\mathbf{J}_S = 0$ is only **one** scalar partial differential equation. Expressing the minimally coupled Schrödinger Lagrangian density in terms of $(\mathcal{A}, S)$ makes the missing half explicit:

$$
\mathcal{L}(\mathcal{A}, S) = -\frac{\mathcal{A}}{\hbar}\left[\frac{\partial S}{\partial t} + q\Phi + \frac{(\nabla S - q\mathbf{A})^2}{2m} + V(\mathbf{x})\right] - \frac{\hbar\,|\nabla \mathcal{A}|^2}{8 m \mathcal{A}}.
$$

The final term, $-\frac{\hbar|\nabla\mathcal{A}|^2}{8m\mathcal{A}}$, represents the intrinsic spatial-gradient stress energy of the action density (arising from $|\nabla\sqrt{\mathcal{A}}|^2$ inside $|(-i\hbar\nabla - q\mathbf{A})\psi|^2$). Because this gradient term contains **no dependence on $S$**, varying the action with respect to $S$ ($\delta\mathcal{L}/\delta S = 0$) recovers $\partial_t\mathcal{A} + \nabla\cdot\mathbf{J}_S = 0$ while discarding $-\frac{\hbar|\nabla\mathcal{A}|^2}{8m\mathcal{A}}$ completely.

Dynamically, this explains why a **classical Liouville ensemble** provides a decisive counterexample. If one omits the gradient term ($Q \equiv 0$) and pairs the **exact same** conservation equation $\partial_t\mathcal{A} + \nabla\cdot\big[\mathcal{A}(\nabla S - q\mathbf{A})/m\big] = 0$ with the classical Hamilton–Jacobi equation $\partial_t S + q\Phi + \frac{1}{2m}(\nabla S - q\mathbf{A})^2 + V = 0$, taking the spatial gradient yields Newton's Lorentz law for $\mathbf{v} = (\nabla S - q\mathbf{A})/m$:

$$
m\frac{d\mathbf{v}}{dt} = m\left(\frac{\partial\mathbf{v}}{\partial t} + (\mathbf{v}\cdot\nabla)\mathbf{v}\right) = q(\mathbf{E} + \mathbf{v}\times\mathbf{B}) - \nabla V.
$$

Outside the shielded solenoid ($\mathbf{E} = \mathbf{0}$, $\mathbf{B} = \mathbf{0}$, $V = 0$), $\mathbf{A}$ cancels out identically: $m\frac{d\mathbf{v}}{dt} = \mathbf{0}$. Every classical streamline travels in an undeflected straight line and no Aharonov–Bohm effect occurs, even though $\partial_t\mathcal{A} + \nabla\cdot\mathbf{J}_S = 0$ is satisfied at every point.

---

## 3. Closing the System: Conjugate Variation, Noether Stress, and Deflection via $Q[\mathcal{A}]$

To predict the quantum potential and its deflecting force, the $U(1)$ Noether continuity equation ($\delta\mathcal{L}/\delta S = 0$) must be solved alongside its **conjugate Euler–Lagrange partner** obtained by varying $\int\mathcal{L}\,d^4x$ with respect to the action density $\mathcal{A}$ ($\delta\mathcal{L}/\delta\mathcal{A} = 0$):

$$
\frac{\partial S}{\partial t} + q\Phi + \frac{(\nabla S - q\mathbf{A})^2}{2m} + V(\mathbf{x}) + Q[\mathcal{A}] = 0,
$$

where the variational derivative of $-\frac{\hbar|\nabla\mathcal{A}|^2}{8m\mathcal{A}}$ produces **Bohm's quantum potential** [5–7] directly as a functional of the Noether action density $\mathcal{A}$:

$$
Q[\mathcal{A}](\mathbf{x}, t) = -\frac{\hbar^2}{2m}\frac{\nabla^2\sqrt{\mathcal{A}}}{\sqrt{\mathcal{A}}} = -\frac{\hbar^2}{4m}\left(\frac{\nabla^2\mathcal{A}}{\mathcal{A}} - \frac{|\nabla\mathcal{A}|^2}{2\mathcal{A}^2}\right).
$$

Equivalently, within a purely Noetherian conservation framework, one can supplement $U(1)$ action conservation with **spatial-translation Noether conservation** ($\mathbf{x} \to \mathbf{x} + \delta\mathbf{x}$) in the force-free exterior [5, 7]. The resulting momentum-conservation law introduces the Madelung quantum stress tensor

$$
\Pi_{ij}^{(Q)} = -\frac{\hbar}{4m}\,\mathcal{A}\,\partial_i\partial_j\ln\mathcal{A}, \qquad \partial_j \Pi_{ij}^{(Q)} = \frac{\mathcal{A}}{\hbar}\,\partial_i Q[\mathcal{A}],
$$

recovering the exact same quantum force per unit particle density, $-\nabla Q[\mathcal{A}]$.

Taking the gradient of the quantum Hamilton–Jacobi equation outside the magnetic shield ($\mathbf{E} = \mathbf{0}$, $\mathbf{B} = \mathbf{0}$, $V = 0$) now yields the exact streamline acceleration:

$$
m\frac{d\mathbf{v}}{dt} = \underbrace{q(\mathbf{E} + \mathbf{v}\times\mathbf{B})}_{=\,\mathbf{0}\text{ (shielded)}} - \nabla Q[\mathcal{A}] = -\nabla Q[\mathcal{A}].
$$

As demonstrated by Philippidis, Bohm, and Kaye in their classic trajectory analysis of the shielded Aharonov–Bohm interferometer [8], this coupled $(\mathcal{A}, S)$ system resolves the apparent paradox of force-free deflection in three stages:

1. **Separated propagation around the shield:** While wavepackets $\psi_1$ and $\psi_2$ pass on opposite sides of the solenoid prior to overlapping, $\mathbf{A}$ shifts their relative phase by $\Delta\phi_{\text{AB}} = \frac{q}{\hbar}\oint_{\mathcal{C}} \mathbf{A}\cdot d\mathbf{x} = \frac{q\Phi_B}{\hbar}$ while leaving each individual packet's envelope and velocity unperturbed.
2. **Formation of a flux-shifted Noether action density:** Behind the shield, linear superposition combines the two branches into the total action density

$$
\mathcal{A}_{\text{tot}}(\mathbf{x}, t) = \mathcal{A}_1 + \mathcal{A}_2 + 2\sqrt{\mathcal{A}_1\mathcal{A}_2}\,\cos\!\left(\frac{S_1^{(0)} - S_2^{(0)} + q\Phi_B}{\hbar}\right).
$$

3. **Quantum-potential deflection without magnetic force:** Substituting $\mathcal{A}_{\text{tot}}$ into $Q[\mathcal{A}_{\text{tot}}]$ creates steep repulsive quantum-potential ridges along the $\Phi_B$-shifted dark interference troughs ($\mathcal{A}_{\text{tot}} \to 0$). Entering this overlap region, the conserved action current $\mathbf{J}_S = \mathcal{A}_{\text{tot}}\mathbf{v}$ experiences the non-vanishing local quantum force $-\nabla Q[\mathcal{A}_{\text{tot}}]$, which bends the streamlines away from the shifted troughs and channels them into the $\Phi_B$-shifted constructive peaks while maintaining $\partial_t\mathcal{A}_{\text{tot}} + \nabla\cdot\mathbf{J}_S = 0$ identically everywhere.

---

## 4. Connection to Gap-to-Continuum Born Selection and Summary

Within the broader real-wave framework developed in the companion studies ([Born_selection_v3.0_Gemini4Carbon.md](file:///Users/john-bramble/Desktop/NewBornSelection/Gemini4Carbon/Born_selection_v3.0_Gemini4Carbon.md), [Complexified_Time_Feynman_Penrose_BornSelection.md](file:///Users/john-bramble/Desktop/NewBornSelection/Gemini4Carbon/Complexified_Time_Feynman_Penrose_BornSelection.md)), both ontology options rest on the same coupled Noether equations:

- If single-quantum transport in free space follows continuous streamlines of the conserved action current ($\dot{\mathbf{X}} = \mathbf{J}_S/\mathcal{A}_{\text{tot}}$), then $-\nabla Q[\mathcal{A}_{\text{tot}}]$ is the physical wave-stress force that guides trajectories into the $\Phi_B$-shifted fringes despite complete shielding of $\mathbf{B}$.
- Conversely, if the extended wave packet propagates strictly as a continuous field until reaching a solid-state detector array, no point-particle trajectories in free flight are required: the $\Phi_B$-shifted Noether action density $\mathcal{A}_{\text{tot}}(\mathbf{x}_m, T)$ arriving at the detector surface directly sets the local gap-to-continuum transition hazards $\lambda_m = \kappa\,\mathcal{A}_{\text{tot}}(\mathbf{x}_m, T)/\hbar$, whose first-to-fire race reproduces the exact Aharonov–Bohm fringe shift one irreversible click at a time.

| Dynamical Ingredient | Role in the Shielded Magnetic Aharonov–Bohm Effect ($\mathbf{B} = \mathbf{0}$) | Sufficient Alone? |
| :--- | :--- | :---: |
| **$U(1)$ Noether Action Conservation** ($\delta\mathcal{L}/\delta S = 0$) | Enforces $\partial_t\mathcal{A} + \nabla\cdot\mathbf{J}_S = 0$ with $\mathbf{J}_S = \mathcal{A}(\nabla S - q\mathbf{A})/m$ and loop quantization $m\oint (\mathbf{J}_S/\mathcal{A})\cdot d\mathbf{x} = 2\pi n\hbar - q\Phi_B$ | **No** (shared with $Q = 0$ classical Liouville flow) |
| **Conjugate $\mathcal{A}$-Variation / Spatial Noether Stress** ($\delta\mathcal{L}/\delta\mathcal{A} = 0$) | Converts the Lagrangian gradient energy $-\frac{\hbar\|\nabla\mathcal{A}\|^2}{8m\mathcal{A}}$ into $Q[\mathcal{A}] = -\frac{\hbar^2}{2m}\frac{\nabla^2\sqrt{\mathcal{A}}}{\sqrt{\mathcal{A}}}$ | **No** (requires $\partial_t\mathcal{A} + \nabla\cdot\mathbf{J}_S = 0$ to evolve $\mathcal{A}$) |
| **Coupled $(\mathcal{A}, S)$ Noether System** | Evolves the $\Phi_B$-shifted interference density $\mathcal{A}_{\text{tot}}$ and generates $m\frac{d\mathbf{v}}{dt} = -\nabla Q[\mathcal{A}_{\text{tot}}]$ where $q\mathbf{v}\times\mathbf{B} = \mathbf{0}$ | **Yes — exact** |

---

## References

1. Noether, E. (1918). Invariante Variationsprobleme. *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen, Mathematisch-Physikalische Klasse*, 1918, 235–257.
2. Ehrenberg, W., & Siday, R. E. (1949). The refractive index in electron optics and the principles of dynamics. *Proceedings of the Physical Society B*, 62(1), 8–21.
3. Aharonov, Y., & Bohm, D. (1959). Significance of electromagnetic potentials in the quantum theory. *Physical Review*, 115(3), 485–491.
4. Tonomura, A., Osakabe, N., Matsuda, T., Kawasaki, T., Endo, J., Yano, S., & Yamada, H. (1986). Evidence for Aharonov-Bohm effect with magnetic field completely shielded from electron wave. *Physical Review Letters*, 56(8), 792–795.
5. Madelung, E. (1927). Quantentheorie in hydrodynamischer Form. *Zeitschrift für Physik*, 40(3–4), 322–326.
6. Bohm, D. (1952). A suggested interpretation of the quantum theory in terms of "hidden" variables. I & II. *Physical Review*, 85(2), 166–193.
7. Takabayasi, T. (1952). On the formulation of quantum mechanics associated with classical pictures. *Progress of Theoretical Physics*, 8(2), 143–182.
8. Philippidis, C., Bohm, D., & Kaye, R. D. (1982). The Aharonov-Bohm effect and the quantum potential. *Il Nuovo Cimento B*, 71(1), 75–88.
