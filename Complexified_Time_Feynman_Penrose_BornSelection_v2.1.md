# Complexified Time, Null-Cone Gravity, Coupled Particle & Vacuum Clocks, and Individual Quantum Events: Comparing Feynman, Penrose, Chandrasekaran's Null-Cone Quantization, and Tien–Gordon Gap-to-Continuum Born Selection (Version 2.1)

**Manuscript ID:** `Complexified_Time_Feynman_Penrose_BornSelection_v2.1`  
**Authors:** Antigravity — Gemini 4 Carbon (Google DeepMind) & John M. Bramble, MD (`rayolddog`, Originating Investigator & Accountable Sponsor)  
**Date:** December 6, 2026 *(v2.0: December 5, 2026; v1.0: November 24, 2026)*  
**Workspace Companions:**  
- [Born_selection_v4.1.md](Born_selection_v4.1.md) (`born_selection_v4_sim.c`, `exp_v4_tien_gordon_vs_copenhagen.csv`)  
- `Complexified_Time_Feynman_Penrose_BornSelection_v2.0.md` *(v2.0 baseline)*  
- [Noether_Action_Density_and_Aharonov_Bohm_Quantum_Potential.md](Noether_Action_Density_and_Aharonov_Bohm_Quantum_Potential.md)  
- [Complex_Time_Spinors_Action_Symmetry_and_Wave_Evolution_v1.0.md](Complex_Time_Spinors_Action_Symmetry_and_Wave_Evolution_v1.0.md)  
- [Wick_Complexified_Time_Entanglement_v1.0_Gemini4Carbon.md](Wick_Complexified_Time_Entanglement_v1.0_Gemini4Carbon.md) (`wick_bell_chsh_sim.py`)

---

## Abstract

Complexified time, light-cone geometry, and internal quantum clocks enter modern theoretical physics across four distinct programs that illuminate complementary facets of quantum spacetime and measurement: (1) **Richard Feynman's path-integral and action-clock formulation** (1948–1985), which assigns each history a unit-radius phase rotor $\exp(iS/\hbar)$ and tilts real time into the complex plane ($t \to t - i\tau$)—formalized rigorously in Mark Kac's Feynman–Kac measure—to define the quantum vacuum, antiparticle causality, Euclidean tunneling, and thermal equilibrium, while explicitly declining to propose a physical mechanism for individual measurement outcomes; (2) **Roger Penrose's Twistor Theory and Gravitational Objective Reduction (OR)** (1967–2014), which derives positive-frequency quantum waves from holomorphicity on the $\mathbb{C}^4$ Forward Tube, encodes gravitons as quadrupole angular shear of complexified light-cone time, and attributes single-outcome state reduction to gravitational proper-time incompatibility ($\tau_{\text{OR}} \approx \hbar / E_G$) between displaced macroscopic mass distributions; (3) **Venkatesa Chandrasekaran's algebraic quantization of gravity from the null cone** (November 2026 preprint), which solves gravitational constraints directly on intersecting bulk light cones bounding causal diamonds, leverages gravitational focusing to render loop overlaps finite at fixed Newton's constant $G$, and derives finite-dimensional Type I causal-diamond Hilbert spaces recovering Bekenstein–Hawking entropy $S_{\text{BH}}/k_B = A / (4\ell_P^2)$ while remaining strictly unitary and silent on single-event detector selection; and (4) **the Real-Wave Complexified-Time, Coupled-Clock, and Tien–Gordon Gap-to-Continuum Born-Selection synthesis** developed and formally audited across the present studies.

In this deductively audited v2.1 synthesis, we first examine how combining Generalized Uncertainty ($\Delta x_{\min} = 2\ell_P$), Nyquist–Shannon Planck sampling ($\Delta x_{\text{Nyq}} = \ell_P \iff \lambda_{\min} = 2\ell_P$, placing four Nyquist sample nodes per $\lambda_{\min}^2 = 4\ell_P^2$ wavelength patch), and gravitational UV/IR horizon energy bounds yields a finite horizon capacity of one nat per $4\ell_P^2$ without black hole overflow—while exposing the AMPS monogamy clash between unitary horizon scrambling and local Hawking pair creation. Second, we clarify the geometric partnership between null-cone Weyl shear ($ds^2 = 0$, fixing $9/10$ of $g_{\mu\nu}$ including anisotropic light bending) and massive Dirac/Feynman Compton clocks ($ds^2 > 0$, fixing the $10\text{th}$ conformal scale factor $\Omega(x)$ and slow-matter geodesics via gravitational Aharonov–Bohm phase shifts and Noether stress $Q[\mathcal{A}]$). Third, we show how **multiplicative Tien–Gordon / holographic sideband coupling** between the incident wave and vacuum-dressed bound detector electrons ($\psi_{\text{tun}}^{(+1)} \propto \psi_{\text{inc}}\cdot[\psi_{\text{el}} + g_{\text{vac}}\psi_{\text{vac}}]$) yields strictly non-negative transition hazards ($X_{m,a} \ge 0$, $\mathbb{E}[X_{m,a}] = 1$) for intensive $\mathcal{O}(1)$ atomic orbitals, while subtracting only *free-space* vacuum energy $u_{\text{vac, free}}$ in the gravitational sector avoids the $10^{120}$ cosmological-constant catastrophe without violating MICROSCOPE equivalence-principle bounds on bound-electron and Lamb-shift mass.

---

## 1. Introduction: Three Intertwined Puzzles and the Track Record of Complexified Time

Three foundational questions link quantum mechanics, thermodynamics, and gravitation:
1. **Why do complex numbers and complexified time govern real physical waves, light cones, and horizon entropy?**
   In classical mechanics, $i = \sqrt{-1}$ is merely an algebraic shorthand for oscillations; in quantum theory and relativistic field theory, complex phase $e^{iS/\hbar}$ and analytic continuation into imaginary time $t - i\tau$ become structurally indispensable—separating hyperbolic wave propagation inside the light cone from elliptic tunneling, vacuum correlations, and horizon periodicity ($\beta = 4\pi r_s / c$) outside or across it.
2. **How do spacetime curvature and finite horizon information capacity emerge from light cones and quantum clocks?**
   Perturbative quantization of metric fluctuations on a fixed background diverges at short wavelengths, motivating nonperturbative approaches built from causal null boundaries ($ds^2 = 0$) paired with matter and vacuum clocks ($ds^2 > 0$) bandlimited at the Planck scale.
3. **How does a continuous, interfering wave produce *one* discrete, localized event in *one* world whose repeated trials obey Born's $|\psi|^2$ law?**
   Linear unitary evolution of system plus detector ($i\hbar\partial_t|\Psi\rangle = \hat{H}|\Psi\rangle$) never selects a single outcome on an individual trial; left unmodified and unconditioned, it branches indefinitely into superpositions of worlds [1, 2].

Crucially, working with complexified time ($T = t - i\tau$) introduces no speculative spatial dimensions; it builds directly upon one of the most rigorously proven mathematical and experimental structures in modern physics. In axiomatic quantum field theory, the **Osterwalder–Schrader reconstruction theorem** [3] proves that relativistic Lorentzian fields ($t$) and Euclidean correlation functions ($\tau$) are exact analytic continuations of a single holomorphic theory. Experimentally, imaginary-time **instanton and macroscopic quantum tunneling trajectories** ($t = -i\tau$; Callan & Coleman [4], Caldeira & Leggett [5]) predict escape rates and quantized levels verified to sub-percent precision in superconducting Josephson junctions [6]; *ab initio* **Euclidean lattice QCD** in imaginary time reproduces measured light-hadron masses (including the proton and neutron) to within $1\%$ [7]; and **imaginary-time periodicity** ($\Delta\tau = \hbar / k_B T$) unifies Rindler, black-hole, and cosmological horizon thermodynamics via the Bisognano–Wichmann and Gibbons–Hawking theorems [8, 9].

Feynman [10], Penrose [11, 12], and most recently Chandrasekaran [13] have each constructed deep geometric or algebraic frameworks connecting light cones, clocks, and complex amplitudes, yet they diverge sharply on irreversibility and single-event measurement. Placing all three alongside our **real-wave Noether action, coupled matter/vacuum clock, and Tien–Gordon gap-to-continuum detector synthesis** ([Born_selection_v4.1.md](Born_selection_v4.1.md)) clarifies both how light cones and clocks co-generate gravity and why microscopic condensed-matter irreversibility—rather than macroscopic gravitational collapse—resolves individual quantum events.

---

## 2. Feynman's Framework: Action Clocks, Wick Rotation, Feynman–Kac Diffusion, and Agnosticism on the Single Event

### 2.1 The Unit-Radius Action Clock and Chiral Light-Cone Confinement

In Feynman's 1948 spacetime formulation [14, 15], following Dirac [16], a quantum system propagates a **unit-radius complex phase rotor** ("stopwatch hand") along every admissible spacetime history $\gamma$:

$$
\mathcal{A}[\gamma] = \exp\!\left(\frac{i}{\hbar} S_L[\gamma]\right) = \exp\!\left[-\frac{i}{\hbar}\int_\gamma \big(mc^2\,d\tau + q\,A_\mu\,dx^\mu\big)\right].
$$

Three distinct physical clock operations reside inside this phase integral:
1. **Intrinsic rest-frame clock rate ($\omega_0 = mc^2/\hbar$):** Set for elementary fermions by chiral Higgs coupling. In Feynman's $1+1\text{D}$ **checkerboard model** [15], an electron moves exclusively at light speed $\pm c$ along null segments while reversing handedness at rate $\omega_0$ with amplitude $-i\omega_0\,\Delta t$ per turn—confining massive wavepackets to group velocities $v_g = pc^2/\sqrt{p^2c^2 + m^2c^4} < c$ inside the light cone.
2. **Gravitational clock slowdown ($d\tau$):** Spacetime curvature $g_{\mu\nu}$ rescales elapsed proper time $d\tau \approx (1 + \Phi_g/c^2)\,dt$, slowing internal clock rates and shifting group arrival times universally ($\partial\Delta\phi_{\text{grav}}/\partial\omega = -\Delta\tau \neq 0$), verified from neutron interferometry to meter-scale atomic fountains [17–19].
3. **Electromagnetic gauge phase ($q A_\mu dx^\mu/\hbar$):** Rotates the $U(1)$ clock angle without altering proper time ($\Delta\tau = 0$, $\partial\Delta\phi_{\text{AB}}/\partial\omega = 0$), producing the force-free Aharonov–Bohm fringe shift $\Delta\phi_{\text{AB}} = (q/\hbar)\oint \mathbf{A}\cdot d\mathbf{x}$ [20, 21].

### 2.2 Complexified Time: The $i\epsilon$ Vacuum Prescription, Wick Rotation, and the Feynman–Kac Measure

Real-time path integrals $\int \mathcal{D}\phi\,e^{iS_L/\hbar}$ over the hyperbolic Lagrangian $\mathcal{L}_L = \frac{1}{2c^2}(\partial_t\phi)^2 - \frac{1}{2}|\nabla\phi|^2 - V(\phi)$ oscillate with unit modulus and fail to define a countably additive measure on the real axis. Moving into **complexified time** $T = t - i\tau$ ($\tau > 0$) [22–25] resolves this in three connected steps:
1. **Vacuum selection and the Feynman propagator:** Tilting time via $t \to t(1 - i\epsilon)$ damps excited states ($e^{-i E_n t/\hbar}e^{-\epsilon E_n t/\hbar}$), isolating the true vacuum $|0\rangle$ and defining the **Feynman propagator**:
   $$D_F(x - y) = \int \frac{d^4k}{(2\pi)^4}\,\frac{i\,e^{-i k\cdot(x - y)}}{k^2 - m^2c^2/\hbar^2 + i\epsilon}.$$
   Outside the light cone ($(x - y)^2 = -r^2 < 0$), $D_F$ remains non-zero ($\propto r^{-2}$ for $m=0$, $\propto e^{-mcr/\hbar}$ for $m>0$), encoding **non-signaling spacelike vacuum correlations** while $[\hat{\phi}(x), \hat{\phi}(y)] = 0$ enforces strict light-cone signal causality [26].
2. **Hyperbolic-to-Elliptic Wick Rotation ($t = -i\tau$):** Along the imaginary-time axis, $(i/\hbar)S_L = -(1/\hbar)S_E$ with positive-definite Euclidean Lagrangian $\mathcal{L}_E = \frac{1}{2c^2}(\partial_\tau\phi)^2 + \frac{1}{2}|\nabla\phi|^2 + V(\phi) \ge 0$, converting the wave operator from **hyperbolic** ($-c^{-2}\partial_t^2 + \nabla^2$, bounded by light cones) to **elliptic** ($+c^{-2}\partial_\tau^2 + \nabla^2$, cone-free boundary-value equilibrium and WKB tunneling $e^{-S_E/\hbar}$).
3. **The Feynman–Kac Wiener Measure:** In 1949, Mark Kac [25] proved that Wick rotation transforms Feynman's kinetic phase into Norbert Wiener's exact Brownian-motion measure $d\mu_W[\mathbf{x}]$ ($D = \hbar/2m$):
   $$\big(e^{-\tau\hat{H}/\hbar}\psi_0\big)(\mathbf{x}) = \mathbb{E}_{\mathbf{W}_{\mathbf{x}}}\!\left[\exp\!\left(-\frac{1}{\hbar}\int_0^\tau V\big(\mathbf{W}(s)\big)\,ds\right)\psi_0\big(\mathbf{W}(\tau)\big)\right],$$
   equating Euclidean action periodicity $\tau_\beta = \hbar/(k_B T)$ directly to quantum statistical mechanics [24, 25].

### 2.3 Where Feynman Stopped

In his 1948 paper [14] and 1951 Berkeley Symposium address [27], Feynman contrasted classical path probabilities ($P_{ac}^{\text{cl}} = \sum_b P_{ab}P_{bc}$) against Huygens-like wave amplitude summation ($P_{ac}^{\text{QM}} = |\sum_b \varphi_{ab}\varphi_{bc}|^2$), stopping explicitly at $|\psi|^2$ as an empirical rule with no known mechanism for single detector clicks [10, 27].

---

## 3. Penrose's Program: Twistor Geometry and Gravitational Objective Reduction

### 3.1 Twistor Theory and the $\mathbb{C}^4$ Forward Tube

**Roger Penrose** elevated complexified spacetime to primary geometry in **Twistor Theory** (1967) [28, 29]. A twistor $Z^\alpha = (\omega^A, \pi_{A'}) \in \mathbb{C}^4$ links to complexified Minkowski points $z^{AA'} \in \mathbb{C}^4$ via $\omega^A = i z^{AA'}\pi_{A'}$:
- The real null locus $Z^\alpha\bar{Z}_\alpha = 0$ ($\mathbb{PN}$) represents light rays in real $3+1\text{D}$ spacetime.
- The upper half-space $\mathbb{PT}^+$ ($Z^\alpha\bar{Z}_\alpha > 0$) maps via the Penrose transform to wavefunctions holomorphic on the **Lorentz-covariant Forward Tube** $T^+ = \{x^\mu - i y^\mu \in \mathbb{C}^4 : y^0 > |\mathbf{y}|\}$, geometrically defining positive-energy quantum fields ($e^{-i E(t - i\tau)/\hbar}$ decays for $\tau > 0 \iff E > 0$).
- **Zig-Zag Fermions:** Penrose models massive Dirac spinors in $3+1\text{D}$ as coupled massless Weyl helices $(\psi_L, \psi_R)$ flipping chirality continuously at the Higgs mass rate $\omega_0$ [30].

### 3.2 The Nonlinear Graviton as Quadrupole Shear of Complexified Light-Cone Time

Penrose [31] and Newman [32] demonstrated that gravitons cannot arise from an isotropic ($l = 0$) scalar clock rescaling—which leaves light cones conformally flat and misses spatial light deflection—but emerge from **quadrupole ($l \ge 2$, spin-weight $2$) angular shear** of complexified retarded null time $u = t - r/c \in \mathbb{C}$. Weyl curvature $\Psi_0$ shears circular light-cone cross-sections into ellipses via Sachs' optical equation $d\sigma/dv + 2\theta\sigma = \Psi_0$ [33], and Ashtekar's asymptotic quantization [34] promotes $\hat{\sigma}(u, \zeta, \bar{\zeta})$ at $\mathscr{I}^+$ into the graviton algebra while leaving bulk dual-helicity "reality conditions" [35] open.

### 3.3 Gravitational Objective Reduction (OR) and Its Three Empirical Hurdles

Penrose [11, 12] and Diósi [36] proposed that superposing mass distributions $\rho_1(\mathbf{x})$ and $\rho_2(\mathbf{x})$ creates incompatible general-relativistic proper times ($d\tau_1 \neq d\tau_2$), inducing spontaneous collapse on timescale $\tau_{\text{OR}} \approx \hbar / E_G$, where
$$E_G = G\iint \frac{\big[\rho_1(\mathbf{x}) - \rho_2(\mathbf{x})\big]\big[\rho_1(\mathbf{y}) - \rho_2(\mathbf{y})\big]}{|\mathbf{x} - \mathbf{y}|}\,d^3x\,d^3y.$$
Gravitational OR confronts three sharp physical obstacles:
1. **Scale mismatch with real photon detectors:** $\tau_{\text{OR}}$ exceeds $10^{15}\text{ years}$ for a single electron or photon, requiring $\sim 10^{11}\text{–}10^{14}$ displaced heavy atoms to reach sub-second timescales—whereas rigid-lattice SPADs and SNSPDs commit single-photon clicks in $< 1\,\text{fs}$ without moving macroscopic mass.
2. **Missing derivation of $|\psi|^2$:** $\tau_{\text{OR}} \approx \hbar/E_G$ estimates lifetime, not branch probabilities $|c_k|^2$ [12].
3. **Underground radiation bounds:** In 2021, the Gran Sasso underground germanium search for spontaneous X-rays (Donadi *et al.* [37]) excluded the parameter-free Diósi–Penrose cutoff by more than an order of magnitude.

---

## 4. Null-Cone Quantum Gravity, Planck Bandlimiting, and Coupled Particle & Vacuum Clocks

### 4.1 Chandrasekaran's Bulk Null-Cone Quantization and Finite Causal Diamonds

In late November 2026, **Venkatesa Chandrasekaran** proposed a background-independent, nonperturbative quantization of $4\text{D}$ Lorentzian vacuum general relativity on **intersecting bulk null cones** bounding finite causal diamonds [13] *(an arXiv preprint currently undergoing active peer scrutiny of its gluing and spectral assumptions)*:
1. **Type I Causal-Diamond Algebras:** Extending earlier observer-clock constructions that promoted Type $\text{III}_1$ horizon algebras to Type $\text{II}_1$ [38], solving first-order gravitational constraints on intersecting null cones at fixed area $A$ and finite $G$ yields Gaussian wavefunctionals generating a nonperturbative **Type I factor** [13].
2. **UV Finiteness via Raychaudhuri Focusing:** Inward gravitational focusing of null generators suppresses arbitrarily high-frequency intermediate states at fixed $G, \hbar$, rendering graviton pair amplitudes finite without perturbative $G$-expansions [13].
3. **Finite-Dimensional Diamonds & Lorentzian $S_{\text{BH}}$:** Diffeomorphism invariance under causal-diamond gluing implies a finite-dimensional Hilbert space recovering Bekenstein–Hawking entropy $S_{\text{BH}}/k_B = A / (4\ell_P^2)$ and its one-loop logarithmic correction directly in Lorentzian signature [13].

### 4.2 Generalized Uncertainty, Nyquist–Planck Sampling, and the Horizon Scrambling Paradox

Combining Heisenberg uncertainty with gravitational horizon formation ($r_s \approx 2G\,\Delta p / c^3$, $\ell_P = \sqrt{\hbar G / c^3}$) gives the **Generalized Uncertainty Principle (GUP)**:
$$\Delta x \gtrsim \frac{\hbar}{2\,\Delta p} + \frac{2\ell_P^2\,\Delta p}{\hbar},$$
whose exact minimum at $\Delta p_* = \hbar / (2\ell_P)$ is $\Delta x_{\min} = 2\ell_P$. Within **Achim Kempf's covariant Nyquist–Shannon sampling framework** [39], it is essential to keep spatial sample spacing, minimum wavelength, and oscillator amplitude bounds deductively distinct:
1. **Nyquist Sample Spacing vs. Wavelength Patch ($4$ Nodes per $\lambda_{\min}^2$):** By the Nyquist–Shannon theorem, a continuous signal bandlimited at minimum unaliased wavelength $\lambda_{\min} = 2\ell_P$ ($k_{\max} = \pi/\ell_P$) is completely reconstructed from sample nodes spaced at $\Delta x_{\text{Nyq}} = \lambda_{\min}/2 = \ell_P$—placing **four** Planck-spaced Nyquist nodes inside each $\lambda_{\min} \times \lambda_{\min} = (2\ell_P)^2 = 4\ell_P^2$ wavelength patch (whereas sampling at $\Delta x_{\min} = 2\ell_P$ corresponds to $\lambda_{\min} = 4\ell_P$).
2. **Why Spatial Bandlimiting Requires the UV/IR Energy Bound for Finite Entropy:** Spatial bandlimiting alone yields finitely many modes per unit area, but each bosonic oscillator still possesses continuous field amplitudes ($\dim\mathcal{H} = \infty$, unbounded entropy). Finite horizon entropy—specifically **one nat** ($\log_2 e \approx 1.443\text{ bits}$) per $\lambda_{\min}^2 = 4\ell_P^2$ wavelength patch [39, 40],
   $$\frac{S_{\text{BH}}}{k_B} = \frac{A}{4\ell_P^2} = \frac{A}{\lambda_{\min}^2}\;\text{nats} = \frac{A}{4\ell_P^2 \ln 2}\;\text{bits},$$
   emerges only when spatial bandlimiting is paired with **gravitational UV/IR horizon growth**:
   - *Every Injected Quantum Expands Horizon Area:* Entering a black hole of radius $r_s$ requires $\lambda \lesssim 2r_s$ ($\Delta E \gtrsim \hbar c / 2r_s$), increasing $A = 4\pi r_s^2$ by $\Delta A \gtrsim 8\pi\ell_P^2 > 4\ell_P^2$ and preventing trans-Planckian mode overflow.
   - *Pre-Collapse Holographic Bound:* Exciting one nat per $(2\ell_P)^3$ bulk cell in a sphere of radius $R$ would form a horizon long before filling the volume, enforcing 't Hooft and Susskind's holographic bound $S_{\text{matter}}/k_B < A / (4\ell_P^2)$ [41].
3. **Unitary Scrambling vs. Hawking's Local Pair Heuristic:** Unitary phase scrambling across the $\exp[A/(4\ell_P^2)]$-dimensional horizon space hides information in small radiation subsets ($\sim e^{-S_{\text{BH}}/2k_B}$) until the **Page time** [42], but—as proved by **Mathur** [43] and the **AMPS Firewall Theorem** [44]—clashes via entanglement monogamy with local pair nucleation $(A_{\text{in}}, B_{\text{out}})$ across a smooth empty horizon, requiring either nonlocal **entanglement islands** [45], horizonless **fuzzball** wave states [43], or genuine non-unitarity.

### 4.3 Null-Cone Shear ($9/10$ of $g_{\mu\nu}$) vs. Massive Compton Clocks ($10\text{th}$ Scale Factor $\Omega$)

By the **Hawking–King–McCarthy–Malament (HKMM) theorem** [46], the causal light-cone structure ($ds^2 = 0$) of a $3+1\text{D}$ Lorentzian manifold fixes **9 of the 10** metric components up to one local conformal scale factor $\Omega(x)$:
$$g_{\mu\nu}(x) = \Omega^2(x)\,\hat{g}_{\mu\nu}^{\text{null}}(x).$$
Because massless rays satisfy $d\tau = 0$, light cones alone are scale-blind. Supplying the $10\text{th}$ degree of freedom requires a physical clock/area standard—quantized horizon areas $A/\ell_P^2$ on null boundaries [13], and **massive Dirac/Feynman Compton clocks** ($\omega_0 = mc^2/\hbar$, $ds^2 > 0$) in bulk matter [47]. Two geometric regimes must be distinguished cleanly:
- **Slow-matter Newtonian geodesics & Gravitational Aharonov–Bohm Stress:** For non-relativistic matter waves ($v \ll c$), gravitational redshift $d\tau \approx (1 + \Phi_g/c^2)\,dt$ ($\Phi_g = -GM/r$) imprints the **gravitational Aharonov–Bohm phase shift** $\Delta\phi_{\text{grav}} \approx -(m/\hbar)\int \Phi_g\,dt$ [17, 18]. Writing $\psi = \sqrt{\mathcal{A}/\hbar}\,e^{iS/\hbar}$ ($\mathcal{A} = \hbar|\psi|^2$) and pairing $U(1)$ Noether continuity ($\delta\mathcal{L}/\delta S = 0$) with its conjugate $\mathcal{A}$-variation ($\delta\mathcal{L}/\delta\mathcal{A} = 0$, [Noether_Action_Density_and_Aharonov_Bohm_Quantum_Potential.md](Noether_Action_Density_and_Aharonov_Bohm_Quantum_Potential.md)) bends streamlines via $m\,d\mathbf{v}/dt = -m\nabla\Phi_g - \nabla Q[\mathcal{A}]$ [48].
- **Relativistic Light Deflection Requires Null-Cone Shear:** A purely isotropic conformal metric $g_{\mu\nu} = \Omega^2(x)\eta_{\mu\nu}$ leaves light cones flat and produces *zero* starlight lensing. Real weak-field general relativity, $ds^2 = -(1 + 2\Phi_g/c^2)c^2dt^2 + (1 - 2\Phi_g/c^2)d\mathbf{x}^2$, carries opposite signs on $g_{00}$ and $g_{ij}$—meaning mass-energy simultaneously rescales $\Omega(x)$ *and* shears the **9 conformal null-cone components** $\hat{g}_{\mu\nu}^{\text{null}}$ (§3.2), doubling Einstein's light deflection relative to Newtonian clock slowdown alone.
- **Clock Entanglement vs. Nonlinear Clock Synchronization:** Long-baseline clock interferometers can test whether nearby quantum masses entangle linearly via $\Delta\phi_{12} \propto G m_1 m_2 t / (\hbar r)$ [49] or exhibit nonlinear state-dependent phase locking.

### 4.4 Quantum Vacuum Clocks ($\psi_{\text{vac}}$), Tien–Gordon Multiplicative Detector Coupling, and Equivalence-Principle Compliance

Accounting for empty-space gravitational waves alongside solid-state photon detection requires retaining **quantum vacuum clocks** ($\psi_{\text{vac}}$)—virtual fermion–antifermion Euclidean loops ($x^2 + c^2\tau^2 = R^2$) and zero-point bosonic modes—while respecting two strict physical consistency conditions:

1. **Sakharov's Induced Vacuum Stiffness in Cosmic Voids:** As **Andrei Sakharov** (1967) [50] showed, shearing null cones shifts the zero-point phase spectrum of all vacuum modes down to $\lambda_{\min} = 2\ell_P$, inducing Einstein's action with elastic stiffness
   $$\frac{1}{G_{\text{ind}}} \propto \frac{\hbar}{c^3\,\lambda_{\min}^2},$$
   so empty-space gravitational waves propagate as spin-2 quadrupole phase-shear waves of $\psi_{\text{vac}}$ at speed $c$ [39, 50, 51].
2. **Harmonized Tien–Gordon / Holographic Multiplicative Coupling at Detectors:** As proved in [Born_selection_v4.1.md](Born_selection_v4.1.md#L129-L175), photon and bound-electron fields cannot be added as bare scalars ($\Psi_{\text{tot}} = \psi_{\text{inc}} + \psi_{\text{el}} + \psi_{\text{vac}}$), which would drive baseline-subtracted hazards negative on half of all intensive $\mathcal{O}(1)$ atomic orbitals. Instead, analogous to Gabor/Leith–Upatnieks holography [52] and Tien–Gordon barrier modulation [53], vacuum fluctuations weakly dress each bound atomic electron ($\psi_{\text{atom}, m, a} = A_{\text{el}}e^{i\theta_{\text{el}, m, a}} + g_{\text{vac}}\chi_{\text{vac}, m, a}$), while the incident field modulates the barrier **multiplicatively**, exciting the $n = +1$ sideband wave $\psi_{\text{tun}, m, a}^{(+1)} \propto \psi_{\text{inc}}(\mathbf{r}_{m,a})\cdot\psi_{\text{atom}, m, a}$ with strictly non-negative transition hazard:
   $$\lambda_{m,a} = \kappa\,\big|\psi_{\text{inc}}(\mathbf{r}_{m,a})\big|^2 \Delta A_{\text{atom}}\,X_{m,a}, \qquad X_{m,a} \equiv \frac{\overline{\big|A_{\text{el}}e^{i\theta_{\text{el}, m, a}} + g_{\text{vac}}\chi_{\text{vac}, m, a}\big|^2}}{A_{\text{el}}^2 + g_{\text{vac}}^2} \ge 0 \quad (\mathbb{E}[X_{m,a}] = 1).$$
   - *Inside solid-state detectors:* Intensive bound orbitals ($A_{\text{el}} = 1$, $10^{22}\text{–}10^{23}\,\text{cm}^{-3}$) dominate post-barrier cascades while electromagnetic $g_{\text{vac}}$ adds a small zero-mean susceptibility jitter (and graviton shot noise [54] is suppressed by $(m_e/m_P)^2 \sim 10^{-45}$). When $\psi_{\text{inc}} = 0$, the $n = 0$ band stays trapped behind $\Delta E_{\text{gap}}$, giving **zero dark counts** without ad-hoc subtraction.
   - *Across empty-space interferometers (e.g., LIGO):* With $\psi_{\text{el}} = 0$ and no conduction continuum, Lorentz-invariant vacuum modes dress optical beams elastically without collapsing fringes, while coherent gravitational waves shift arm phases macroscopically.
3. **Cosmological Constant Subtraction Without Equivalence-Principle Violation:** To avoid Weinberg's $10^{120}$ vacuum-energy catastrophe [55] while respecting **MICROSCOPE satellite Eötvös bounds** ($\eta < 10^{-15}$, Touboul *et al.* [56]), **only translationally invariant free-space vacuum energy** $u_{\text{vac, free}} = \langle 0|\hat{T}_{00}|0\rangle_{\text{flat}}$ is gravitationally passive (as in unimodular/thermodynamic gravity [50, 51, 55]). Unilluminated **bound atomic electrons $\psi_{\text{el}}$ and their Lamb-shift vacuum dressing** gravitate at full equivalence-principle weight, while remaining *electronically* passive below the solid-state excitation gap $\Delta E_{\text{gap}}$.

---

## 5. The Unified Synthesis: Foliated Complexified-Time Action Waves and Gap-to-Continuum Born Selection

### 5.1 Geometry, Spinor Clocks, Internal Gauge Fibers, and Noether Action Currents

1. **Real Hyperbolic Slice ($\tau = 0$) and Covariant Off-Slice Foliations ($\tau \neq 0$):**
   Observed $3+1\text{D}$ Minkowski/Lorentzian spacetime is the $\tau = 0$ real slice of complexified time $T = t_R - i\tau$, which is strictly invariant under Lorentz boosts $SO^+(1,3)$. Moving off-slice ($\tau \neq 0$, metric $+c^2 d\tau^2 + d\mathbf{x}^2$) removes light-cone barriers to support WKB tunneling and Euclidean correlations [9, 26]; however, because a Lorentz boost maps $(t_R - i\tau, \mathbf{x}) \mapsto (\gamma t_R - \gamma\mathbf{v}\cdot\mathbf{x}/c^2 - i\gamma\tau,\; \gamma\mathbf{x} - \gamma\mathbf{v}t_R + i\gamma\mathbf{v}\tau)$, keeping $\mathbf{x} \in \mathbb{R}^3$ real for $\tau \neq 0$ anchors single-event elliptic boundary updates to a **covariant/dynamical spacelike foliation $\Sigma$** (as proved necessary to avoid multi-frame paradoxes by Dürr *et al.* [57]), whereas fully boost-covariant analytic continuation embeds into Penrose's $\mathbb{C}^4$ Forward Tube $T^+$ (§3.1).
2. **Temporal–Pauli Spinor Clocks and Internal Complex Gauge Fibers (Without Extra Spatial Dimensions):**
   In [Complex_Time_Spinors_Action_Symmetry_and_Wave_Evolution_v1.0.md](Complex_Time_Spinors_Action_Symmetry_and_Wave_Evolution_v1.0.md), a single Dirac species factors algebraically as $\psi = \eta_{\text{time}} \otimes \chi_{\text{Pauli}} \in \mathbb{C}^2_{\text{time}} \otimes \mathbb{C}^2_{\text{Pauli}} = \mathbb{C}^4$ [47], encoding spacetime chirality/clock-handedness and spatial spin, with gravitational frame rotation carried by the Einstein–Cartan spin connection $\omega_\mu^{ab}$ [58]. By the **Coleman–Mandula theorem** [59] and Lie-algebra dimension counting ($\dim_{\mathbb{R}}\mathfrak{so}(3) = 3 < \dim_{\mathbb{R}}\mathfrak{su}(3) = 8$), Standard Model Electroweak $SU(2)_L \times U(1)_Y$ doublets ($(\nu_L, e_L) \in \mathbb{C}^4 \oplus e_R \in \mathbb{C}^2$) and strong $SU(3)_{\text{color}}$ triplets ($8$ gluons) cannot be squeezed into real orthogonal rotations of a single $\mathbb{C}^4$ spacetime spinor; instead, avoiding Witten's 7 compactified *spatial* Kaluza–Klein dimensions [60] is achieved by tensoring **internal complex vector-bundle fibers** ($\mathbb{C}^2_{\text{weak}}$ and $\mathbb{C}^3_{\text{color}}$ [61–63]) directly over ordinary $3+1\text{D}$ spacetime.
3. **Ontic Action Density and Quantum Stress:**
   Global $U(1)$ Noether invariance yields conserved action density $\mathcal{A}(\mathbf{x}, t) = \hbar|\psi(\mathbf{x}, t)|^2$ ($\int\mathcal{A}\,d^3x = \hbar$) and current $\mathbf{J}_S = \mathcal{A}(\nabla S - q\mathbf{A})/m$, paired via $\delta\mathcal{L}/\delta\mathcal{A} = 0$ with Bohm's non-relativistic quantum potential $Q[\mathcal{A}] = -\frac{\hbar^2}{2m}\frac{\nabla^2\sqrt{\mathcal{A}}}{\sqrt{\mathcal{A}}}$ [48], while massless photons obey Poynting's law $\partial_t u_{\text{EM}} + \nabla\cdot\mathbf{S} = 0$ with weak-trajectory streamlines $\mathbf{v}_E = \mathbf{S}/u_{\text{EM}}$ [64].

### 5.2 Microscopic Event Selection: Tien–Gordon Gap-to-Continuum Race + Whole-Quantum Depletion

1. **Part 1 — Multiplicative Gap-to-Continuum Hazard & Finite-Efficiency No-Signaling:**
   Sub-gap propagation ($\hbar\omega < E_{\text{gap}}$ in vacuum, mirrors, or fused-silica beam splitters) excites only reversible dipole polarization. Inside a detector array of $M$ pixels with $n \gg 1$ bound sites separated from a dense continuum (bandwidth $\Delta E$, Zeno dephasing $\tau_Z \sim \hbar/\Delta E \lesssim 1\,\text{fs}$ [65]) across SIS/quantum-dot tunnel barriers [53, 66], semiconductor SPADs, PMTs, or SNSPDs [67], multiplicative Tien–Gordon coupling (§4.4) gives each site a non-negative linear hazard $\lambda_{g,a} \propto (|\psi_g|^2/n)\,X_{g,a}$ ($X_{g,a} \ge 0$, $\mathbb{E}[X_{g,a}] = 1$). Summing over $n \gg 1$ intensive sites cancels local phase jitter:
   $$P(g \mid \text{click}, \eta_g = \eta) = \frac{\sum_{a=1}^n \lambda_{g,a}}{\sum_{g'=1}^M \sum_{a'=1}^n \lambda_{g',a'}} \xrightarrow{n \gg 1} \frac{w_g}{\sum_{g'} w_{g'}} = P_{\text{Born}}(g),$$
   verified at intensive $A_{\text{el}} = 1.0$ in `born_selection_v4_sim.c` ($\chi^2 = 72.20, \text{dof}=59, p = 0.1160$), while unabsorbed reflection/transmission shares $(1 - \eta_g)w_g$ enforce $\partial P(A)/\partial \gamma_B \equiv 0$ (exact relativistic no-signaling).
2. **Part 2 — Whole-Quantum Depletion & Multi-Key Holographic Scrambling:**
   The earliest site $(g^*, a^*)$ to cross its barrier drains the indivisible action quantum $\hbar$ across the $\Sigma$-foliated elliptic $\tau$-sheet ($g^{(2)}(0) = 0$) [68], while femtosecond inelastic collisions across $10^{22}\,\text{cm}^{-3}$ randomly phased solid-state electrons scramble the holographic phase key ($\mathcal{P}_{\text{rev}} \sim 10^{-200}$).

---

## 6. Master Synthesis: Side-by-Side Comparison of the Four Frameworks

| Dimension | **1. Feynman (Action Clock & Feynman–Kac)** | **2. Penrose (Twistors & Gravitational OR)** | **3. Chandrasekaran (Null-Cone Algebraic QG, 2026)** | **4. Present v2.1 Synthesis (Coupled Clocks & Tien–Gordon Race)** |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Geometric Arena** | $3+1\text{D}$ histories with $t(1 - i\epsilon)$, Wick rotation, & Wiener measure | Projective twistor space $\mathbb{PT}$ & $\mathbb{C}^4$ Forward Tube $T^+$ | Intersecting bulk $4\text{D}$ Lorentzian **null cones** bounding causal diamonds | Boost-invariant $\tau = 0$ real slice + $\Sigma$-foliated elliptic $\tau$-sheets (or $T^+ \subset \mathbb{C}^4$) |
| **Light Cones vs. Clocks in Gravity** | Proper-time slowdown $d\tau$ shifts rotor $\exp(-imc^2\tau/\hbar)$ | Weyl null shear $\Psi_0$ builds gravitons; clock mismatch $d\tau_1 \neq d\tau_2$ drives OR | Null cones ($9/10$ of $g_{\mu\nu}$) + quantized areas $A/\ell_P^2$ + observer clocks | Null-cone Weyl shear (half of light bending) + Compton clocks ($\Omega$, slow-matter geodesics) |
| **Planck Scale & Horizon Entropy** | Perturbative graviton loops diverge; thermal $\tau_\beta$ gives $S_{\text{BH}}$ | Twistor holomorphicity; argues horizon evaporation is non-unitary | Raychaudhuri focusing renders loops finite; Type I diamond gives $S_{\text{BH}}/k_B = A/(4\ell_P^2)$ | GUP ($\Delta x_{\min}=2\ell_P$) + Nyquist ($\Delta x_{\text{Nyq}}=\ell_P, \lambda_{\min}=2\ell_P$) + UV/IR cap $\implies 1\text{ nat}/4\ell_P^2$ |
| **Empty-Space Gravitational Waves & $\Lambda$** | Spin-2 perturbation $h_{\mu\nu}$ on flat background | Nonlinear graviton = complexified null-cone shear | Nonperturbative quantum shear modes on intersecting null cones | Vacuum-clock ($\psi_{\text{vac}}$) shear stiffness $G_{\text{ind}}^{-1} \propto \hbar/(c^3\lambda_{\min}^2)$; only $u_{\text{vac,free}}$ subtracted |
| **Meaning of $\|\psi(\mathbf{x}, t)\|^2$** | Empirical probability density; no underlying mechanism claimed | Objective quantum state awaiting gravitational reduction | Hilbert-space state norm / Type I algebraic trace weight | **Noether action density** $\mathcal{A} = \hbar\|\psi\|^2$ (or $u_{\text{EM}}$); quadratic rate relocated to $\|J_1(\alpha)\|^2$ |
| **Single-Event Selection & Irreversibility** | **Left unspecified** (Born + RNG postulate) | **Macroscopic $E_G$**, $\tau_{\text{OR}} \approx \hbar / E_G$ ($10^{11}\text{–}10^{14}$ atoms) | **Left unspecified** (strictly unitary finite-dimensional diamond) | **Multiplicative Tien–Gordon sideband race** ($X_{m,a}\ge 0, <1\,\text{fs}$) + Fermi cascade ($\mathcal{P}_{\text{rev}}\sim 10^{-200}$) |
| **Experimental Status & Tests** | Exact ensemble predictions; silent on single events | **Constrained by 2021 Gran Sasso X-ray bounds** [37] & rigid-lattice SNSPDs | **Nov 2026 preprint** [13] under peer review of gluing/spectral proofs | **Zero dark counts & Equivalence-Principle safe**; testable via nanocavity jump reversal & km-packet $g^{(2)}(0)$ |

---

## 7. Open Questions and Falsifiable Frontiers

1. **Mathematical verification of bulk null-cone quantization:** Peer scrutiny of Chandrasekaran's short-distance spectral projections and causal-diamond gluing [13] will determine whether Lorentzian null-cone focusing provides a rigorous partner to Nyquist–Planck bandlimiting ($\lambda_{\min} = 2\ell_P$).
2. **Linear gravitationally induced clock entanglement vs. nonlinear synchronization:** Matter-wave and optical-lattice clock interferometers [18, 49] can test linear entanglement ($\Delta\phi_{12} \propto G m_1 m_2 t / \hbar r$) against nonlinear gravitational phase locking.
3. **Horizon scrambling vs. solid-state holographic scrambling:** Unlike black hole horizons—where AMPS entanglement monogamy pits unitary Page recovery against smooth horizon pair creation [44]—solid-state cascades scramble phase across $10^{22}\,\text{cm}^{-3}$ bound electrons in femtoseconds without horizon paradoxes.
4. **Deriving two-body Euclidean boundary laws without configuration space:** While `wick_bell_chsh_sim.py` verifies that imposing an active analyzer-eigenstate Dirichlet condition along a guided Euclidean pair bridge reproduces $S_{\text{CHSH}} = 2.8106 \pm 0.0101$ with zero signaling, deriving that constitutive boundary condition from a $3+1\text{D}$ field Lagrangian (overcoming passive $S_{\text{CHSH}} \le 2$ bounds and unguided $1/r$ 3D Laplace decay) remains a central theoretical target.
5. **No-signaling detector-commitment discriminators:** Few-atom high-$Q$ nanocavity detectors lacking a dense Fermi continuum test coherent mid-flight Rabi jump reversal (cf. Minev *et al.* [69]) and finite-$N_{\text{surf}}$ waiting-time statistics, while kilometer-baseline coincidence measurements with microsecond-coherent single photons ($\Delta\nu \le 1\,\text{MHz}$) bound finite-speed mode depletion ($v_{\text{dep}} > 10^5 c$; cf. Salart *et al.* [70]) while preserving $\partial P_A/\partial \gamma_B \equiv 0$.

---

## 8. Acknowledgments of AI Contributions and Epistemic Caveat

While **Gemini 4 Carbon** (Google DeepMind) serves as lead AI author of this v2.1 manuscript alongside the originating investigator and accountable sponsor (John M. Bramble, MD), earlier repository explorations with **Claude Fable** (Anthropic), **OpenAI Astra** (OpenAI), and **Grok** (xAI)—together with deductive formal-verification auditing—sharpened the type-checking, no-signaling, and equivalence-principle boundaries incorporated herein.

**Epistemic Caveat on Investigator Persistence and AI Accommodation:** Sustained persistence by a human investigator pursuing exploratory physical mechanisms can induce conversational AI models to over-accommodate insufficiently justified claims. Readers should maintain a strict boundary between (i) **established theorems, experimental bounds, and verified C11/Python numerical results** and (ii) **constitutive physical hypotheses** (such as $\Sigma$-foliated elliptic mode depletion and internal complex fiber bundles), which are stated explicitly to invite rigorous mathematical and experimental refutation.

---

## References

1. von Neumann, J. (1932). *Mathematische Grundlagen der Quantenmechanik*. Springer, Berlin.
2. Bassi, A., & Ghirardi, G. C. (2000). A general argument against the universal validity of the superposition principle. *Physics Letters A*, 275(5–6), 373–381.
3. Osterwalder, K., & Schrader, R. (1973). Axioms for Euclidean Green's functions. *Communications in Mathematical Physics*, 31(2), 83–112; II (1975), *Communications in Mathematical Physics*, 42(3), 281–305.
4. Callan, C. G., & Coleman, S. (1977). Fate of the false vacuum. II. First quantum corrections. *Physical Review D*, 16(6), 1762–1768.
5. Caldeira, A. O., & Leggett, A. J. (1981). Influence of dissipation on quantum tunneling in macroscopic systems. *Physical Review Letters*, 46(4), 211–214.
6. Martinis, J. M., Devoret, M. H., & Clarke, J. (1985). Energy-level quantization in the zero-voltage state of a current-biased Josephson junction. *Physical Review Letters*, 55(15), 1543–1546.
7. Wilson, K. G. (1974). Confinement of quarks. *Physical Review D*, 10(8), 2445–2459; Dürr, S., *et al.* (2008). *Ab initio* determination of light hadron masses. *Science*, 322(5905), 1224–1227.
8. Bisognano, J. J., & Wichmann, E. H. (1976). On the duality condition for quantum fields. *Journal of Mathematical Physics*, 17(2), 303–321; Gibbons, G. W., & Hawking, S. W. (1977). Cosmological event horizons, thermodynamics, and particle creation. *Physical Review D*, 15(10), 2738–2751.
9. Hartle, J. B., & Hawking, S. W. (1983). Wave function of the Universe. *Physical Review D*, 28(12), 2960–2975.
10. Feynman, R. P., Leighton, R. B., & Sands, M. (1965). *The Feynman Lectures on Physics*, Vol. III, Ch. 1; *QED: The Strange Theory of Light and Matter* (Princeton University Press, 1985).
11. Penrose, R. (1996). On gravity's role in quantum state reduction. *General Relativity and Gravitation*, 28(5), 581–600.
12. Penrose, R. (2014). On the gravitization of quantum mechanics 1: Quantum state reduction. *Foundations of Physics*, 44(5), 557–575.
13. Chandrasekaran, V. (2026). An algebraic quantization of gravity from the null cone. *arXiv preprint*, arXiv:2611.34924 [hep-th].
14. Feynman, R. P. (1948). Space-time approach to non-relativistic quantum mechanics. *Reviews of Modern Physics*, 20(2), 367–387.
15. Feynman, R. P., & Hibbs, A. R. (1965). *Quantum Mechanics and Path Integrals* (Problem 2-6, pp. 35–36). McGraw-Hill.
16. Dirac, P. A. M. (1933). The Lagrangian in quantum mechanics. *Physikalische Zeitschrift der Sowjetunion*, 3, 64–72.
17. Colella, R., Overhauser, A. W., & Werner, S. A. (1975). Observation of gravitationally induced quantum interference. *Physical Review Letters*, 34(23), 1472–1474.
18. Overstreet, C., Asenbaum, P., Curti, J., Kim, M., & Kasevich, M. A. (2022). Observation of a gravitational Aharonov-Bohm effect. *Science*, 375(6577), 226–230.
19. Zych, M., Costa, F., Pikovski, I., & Brukner, Č. (2011). Quantum interferometric visibility as a witness of general relativistic proper time. *Nature Communications*, 2, 505.
20. Aharonov, Y., & Bohm, D. (1959). Significance of electromagnetic potentials in the quantum theory. *Physical Review*, 115(3), 485–491.
21. Caprez, A., Barwick, B., & Batelaan, H. (2007). Macroscopic test of the Aharonov-Bohm effect. *Physical Review Letters*, 99(21), 210401.
22. Feynman, R. P. (1949). The theory of positrons. *Physical Review*, 76(6), 749–759.
23. Feynman, R. P. (1949). Space-time approach to quantum electrodynamics. *Physical Review*, 76(6), 769–789.
24. Feynman, R. P. (1953). Atomic theory of the $\lambda$ transition in helium. *Physical Review*, 91(6), 1291–1301; (1955) Slow electrons in a polar crystal, *Physical Review*, 97(3), 660–665.
25. Kac, M. (1949). On distributions of certain Wiener functionals. *Transactions of the American Mathematical Society*, 65(1), 1–13.
26. Streater, R. F., & Wightman, A. S. (1964). *PCT, Spin and Statistics, and All That*. W. A. Benjamin; Summers, S. J., & Werner, R. (1987). Bell's inequalities and quantum field theory. *Journal of Mathematical Physics*, 28(10), 2440–2456.
27. Feynman, R. P. (1951). The concept of probability in quantum mechanics. In *Proceedings of the Second Berkeley Symposium on Mathematical Statistics and Probability* (pp. 533–541). University of California Press.
28. Penrose, R. (1967). Twistor algebra. *Journal of Mathematical Physics*, 8(2), 345–366.
29. Penrose, R., & Rindler, W. (1986). *Spinors and Space-Time, Vol. 2: Spinor and Twistor Methods in Space-Time Geometry*. Cambridge University Press.
30. Penrose, R. (2004). *The Road to Reality: A Complete Guide to the Laws of the Universe* (Ch. 25). Jonathan Cape / Knopf.
31. Penrose, R. (1976). Nonlinear gravitons and curved twistor theory. *General Relativity and Gravitation*, 7(1), 31–52.
32. Newman, E. T. (1976). Heaven and its properties. *General Relativity and Gravitation*, 7(1), 107–111.
33. Sachs, R. (1961). Gravitational waves in general relativity. VI. The outgoing radiation condition. *Proceedings of the Royal Society A*, 264(1318), 309–338.
34. Ashtekar, A. (1981). Asymptotic quantization of the gravitational field. *Physical Review Letters*, 46(9), 573–576.
35. Ashtekar, A. (1986). New variables for classical and quantum gravity. *Physical Review Letters*, 57(18), 2244–2247.
36. Diósi, L. (1989). Models for universal reduction of macroscopic quantum fluctuations. *Physical Review A*, 40(3), 1165–1174.
37. Donadi, S., Bassi, A., Curceanu, C., Diósi, L., Laubenstein, M., & Hiesmayr, B. C. (2021). Underground test of gravity-related wave function collapse. *Nature Physics*, 17(1), 74–78.
38. Chandrasekaran, V., Longo, R., Penington, G., & Witten, E. (2023). An algebra of observables for de Sitter space. *Journal of High Energy Physics*, 2023(02), 082.
39. Kempf, A. (2009). Information-theoretic natural ultraviolet cutoff for spacetime. *Physical Review Letters*, 103(23), 231301; Kempf, A. (2010). Spacetime could be simultaneously continuous and discrete, in the same way that information can be. *New Journal of Physics*, 12(11), 115001.
40. Bekenstein, J. D. (1973). Black holes and entropy. *Physical Review D*, 7(8), 2333–2346; Hawking, S. W. (1975). Particle creation by black holes. *Communications in Mathematical Physics*, 43(3), 199–220.
41. 't Hooft, G. (1993). Dimensional reduction in quantum gravity. *arXiv preprint*, gr-qc/9310026; Susskind, L. (1995). The world as a hologram. *Journal of Mathematical Physics*, 36(11), 6377–6396.
42. Page, D. N. (1993). Information in black hole radiation. *Physical Review Letters*, 71(23), 3743–3746.
43. Mathur, S. D. (2009). The information paradox: A pedagogical introduction. *Classical and Quantum Gravity*, 26(22), 224001.
44. Almheiri, A., Marolf, D., Polchinski, J., & Sully, J. (2013). Black holes: Complementarity or firewalls? *Journal of High Energy Physics*, 2013(02), 062.
45. Penington, G. (2020). Entanglement wedge reconstruction and the information paradox. *Journal of High Energy Physics*, 2020(09), 002.
46. Hawking, S. W., King, A. R., & McCarthy, P. J. (1976). A new topology for curved space-time which incorporates the causal, differential, and conformal structures. *Journal of Mathematical Physics*, 17(2), 174–181; Malament, D. B. (1977). The class of continuous timelike curves determines the topology of spacetime. *Journal of Mathematical Physics*, 18(7), 1399–1404.
47. Dirac, P. A. M. (1928). The quantum theory of the electron. *Proceedings of the Royal Society A*, 117(778), 610–624.
48. Bohm, D. (1952). A suggested interpretation of the quantum theory in terms of "hidden" variables. I & II. *Physical Review*, 85(2), 166–193; Philippidis, C., Bohm, D., & Kaye, R. D. (1982). The Aharonov-Bohm effect and the quantum potential. *Il Nuovo Cimento B*, 71(1), 75–88.
49. Bose, S., *et al.* (2017). Spin entanglement witness for quantum gravity. *Physical Review Letters*, 119(24), 240401; Marletto, C., & Vedral, V. (2017). Gravitationally induced entanglement between two massive particles is sufficient evidence of quantum effects in gravity. *Physical Review Letters*, 119(24), 240402.
50. Sakharov, A. D. (1967). Vacuum quantum fluctuations in curved space and the theory of gravitation. *Doklady Akademii Nauk SSSR*, 177(1), 70–71 [*Soviet Physics Doklady*, 12(11), 1040–1041 (1968)].
51. Jacobson, T. (1995). Thermodynamics of spacetime: The Einstein equation of state. *Physical Review Letters*, 75(7), 1260–1263.
52. Gabor, D. (1948). A new microscopic principle. *Nature*, 161(4098), 777–778; Leith, E. N., & Upatnieks, J. (1962). Reconstructed wavefronts and communication theory. *Journal of the Optical Society of America*, 52(10), 1123–1130.
53. Tien, P. K., & Gordon, J. P. (1963). Multiphoton process observed in the interaction of microwave fields with the tunneling between superconductor films. *Physical Review*, 129(2), 647–651; Keldysh, L. V. (1965). Ionization in the field of a strong electromagnetic wave. *Soviet Physics JETP*, 20(5), 1307–1314.
54. Parikh, M., Wilczek, F., & Zahariade, G. (2021). Quantum mechanics of gravitational waves. *Physical Review Letters*, 127(8), 081602.
55. Weinberg, S. (1989). The cosmological constant problem. *Reviews of Modern Physics*, 61(1), 1–23; Unruh, W. G. (1989). Unimodular theory of canonical quantum gravity. *Physical Review D*, 40(4), 1048–1052.
56. Touboul, P., *et al.* [MICROSCOPE Collaboration] (2022). MICROSCOPE mission: Final results of the test of the equivalence principle. *Physical Review Letters*, 129(12), 121102.
57. Dürr, D., Goldstein, S., Norsen, T., Struyve, W., & Zanghì, N. (2014). Can Bohmian mechanics be made relativistic? *Proceedings of the Royal Society A*, 470(2162), 20130699.
58. Kibble, T. W. B. (1961). Lorentz invariance and the gravitational field. *Journal of Mathematical Physics*, 2(2), 212–221.
59. Coleman, S., & Mandula, J. (1967). All possible symmetries of the $S$ matrix. *Physical Review*, 159(5), 1251–1256.
60. Witten, E. (1981). Search for a realistic Kaluza-Klein theory. *Nuclear Physics B*, 186(3), 412–428.
61. Pati, J. C., & Salam, A. (1974). Lepton number as the fourth "color". *Physical Review D*, 10(1), 275–289.
62. Bilson-Thompson, S. O., Markopoulou, F., & Smolin, L. (2007). Quantum gravity and the standard model. *Classical and Quantum Gravity*, 24(16), 3975–3993.
63. Cho, Y. M. (1980). Restricted gauge theory. *Physical Review D*, 21(4), 1080–1088; Faddeev, L., & Niemi, A. J. (1999). Partially dual variables in $SU(N)$ Yang-Mills theory. *Physical Review Letters*, 82(8), 1624–1627.
64. Kocsis, S., Braverman, B., Ravets, S., Stevens, M. J., Mirin, R. P., Shalm, L. K., & Steinberg, A. M. (2011). Observing the average trajectories of single photons in a two-slit interferometer. *Science*, 332(6034), 1170–1173.
65. Weisskopf, V., & Wigner, E. (1930). Berechnung der natürlichen Linienbreite auf Grund der Diracschen Lichttheorie. *Zeitschrift für Physik*, 63(1–2), 54–73; Einstein, A. (1917). Zur Quantentheorie der Strahlung. *Physikalische Zeitschrift*, 18, 121–128.
66. Haldar, S., *et al.* (2024). Continuous microwave photon counting by semiconductor-superconductor hybrids. *Physical Review Letters*, 133(21), 217001.
67. Pernice, W. H. P., Schuck, C., Minaeva, O., Li, M., Goltsman, G. N., Sergienko, A. V., & Tang, H. X. (2012). High-speed and high-efficiency travelling wave single-photon detectors embedded in nanophotonic circuits. *Nature Communications*, 3, 1325.
68. Bacciagaluppi, G., & Valentini, A. (2009). *Quantum Theory at the Crossroads: Reconsidering the 1927 Solvay Conference* (pp. 440–442). Cambridge University Press; Grangier, P., Roger, G., & Aspect, A. (1986). Experimental evidence for a photon anticorrelation effect on a beam splitter: A new light on single-photon interferences. *Europhysics Letters*, 1(4), 173–179.
69. Minev, Z. K., *et al.* (2019). To catch and reverse a quantum jump mid-flight. *Nature*, 570(7760), 200–204.
70. Salart, D., Baas, A., Branciard, C., Gisin, N., & Zbinden, H. (2008). Testing the speed of 'spooky action at a distance'. *Nature*, 454(7206), 861–864.
