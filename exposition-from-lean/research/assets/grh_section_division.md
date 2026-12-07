---
type: lemma
title: "Division of theta sections by a rescaled twisted translate"
status: draft
source:
  kind: note
depends_on: [grh_theta_space_two_eq_span]
uses_definitions: [grh_cm_lattice_sections, grh_twisted_translate, grh_cm_lattice, grh_is_appell_humbert, grh_multiplier, grh_cm_lattice_theta, grh_sigma_sign, lib_normalized_sigma_function, grh_riemann_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.section_division"
  module: "Lib.CM.Sigma.PadicSeriesDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/PadicSeriesDefs.lean"
  lines: "49-61"
  statement_hash: "9dce7539cdd1"
  proof_hash: "295c294632bc"
---

## Statement

Let $`d,e\in\mathbb N`$, let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$ and $`D`$ a CM lattice for $`e`$, and let $`y\in\mathbb C`$. Let $`m,k\in\mathbb N`$, let $`S`$ be a complex linear subspace of the space of all functions $`\mathbb C\to\mathbb C`$, let $`f,g\colon\mathbb C\to\mathbb C`$, and let $`a\in\mathbb C`$.

Write $`\Lambda_C`$, $`H_C`$, and $`\chi_C`$ for the period lattice, Hermitian form, and [multiplier](../definitions/grh_multiplier.md) of $`C`$. For $`n\in\mathbb N`$, write $`\Theta_C(n)`$ for the space of degree-$`n`$ [sections](../definitions/grh_cm_lattice_sections.md) of $`C`$: the entire functions $`F\colon\mathbb C\to\mathbb C`$ satisfying, for every $`\lambda\in\Lambda_C`$ and every $`z\in\mathbb C`$,

```math
F(z+\lambda)=\chi_C(\lambda)^n\exp\!\left(n\left[H_C(\lambda,z)+\tfrac12H_C(\lambda,\lambda)\right]\right)F(z).
```

For the datum $`D`$, write $`\mathrm{sh}^{(1)}_v`$ for its degree-one [twisted translation](../definitions/grh_twisted_translate.md) and $`\theta_D`$ for its [normalized theta function](../definitions/grh_cm_lattice_theta.md):

```math
(\mathrm{sh}^{(1)}_v F)(w)=\exp\!\left(-H_D(v,w)-\tfrac12H_D(v,v)\right)F(w+v),
\qquad
\theta_D(w)=\frac{(\mathrm{sh}^{(1)}_{t_D}\sigma_D)(w)}{(\mathrm{sh}^{(1)}_{t_D}\sigma_D)(0)},
```

where $`t_D`$ is the distinguished point of $`D`$ and $`\sigma_D`$ is the sigma function of its period pair. All twisted translations below are those of $`D`$. Assume $`\Theta_C(k)\subseteq S`$, $`g\in\Theta_C(m)`$, $`f\in\Theta_C(m+k)`$, and $`a\ne0`$. Assume that $`g(z)=(\mathrm{sh}^{(1)}_y\theta_D)(az)`$ for every $`z\in\mathbb C`$ and that, for every $`z\in\mathbb C`$, $`g(z)=0`$ implies $`f(z)=0`$. Then there exists $`c\in S`$ such that $`c(z)g(z)=f(z)`$ for every $`z\in\mathbb C`$.

## Proof

First observe that for any period pair $`L=(\omega_1,\omega_2)`$ with lattice $`\Lambda_L=\mathbb Z\omega_1+\mathbb Z\omega_2`$, area $`A_L=|\mathrm{Im}(\overline{\omega_1}\omega_2)|>0`$, and Hermitian form $`H_L(u,v)=(\pi/A_L)\overline u\,v`$, the pair $`(H_L,\varepsilon_L)`$ formed with the [sigma sign](../definitions/grh_sigma_sign.md) $`\varepsilon_L`$ is [Appell–Humbert data](../definitions/grh_is_appell_humbert.md) for $`\Lambda_L`$. Indeed, $`\mathrm{Re}H_L(u,v)=(\pi/A_L)\mathrm{Re}(\overline u\,v)`$ is symmetric, $`|\varepsilon_L(\lambda)|=1`$ since $`\varepsilon_L(\lambda)\in\{1,-1\}`$, and the [Riemann form](../definitions/grh_riemann_form.md) of $`H_L`$ is $`E_{H_L}(u,v)=\mathrm{Im}(H_L(u,v)-H_L(v,u))/(2\pi)=\mathrm{Im}(\overline u\,v)/A_L`$. On the periods we have $`E_{H_L}(\omega_1,\omega_2)=s\in\{1,-1\}`$, so for $`\lambda=p_1\omega_1+p_2\omega_2`$ and $`\mu=q_1\omega_1+q_2\omega_2`$ in $`\Lambda_L`$ ($`p_1,p_2,q_1,q_2\in\mathbb Z`$), bilinearity gives $`E_{H_L}(\mu,\lambda)=(q_1p_2-q_2p_1)s\in\mathbb Z`$ and hence $`\exp(\pi i E_{H_L}(\mu,\lambda))=(-1)^{q_1p_2-q_2p_1}`$. By $`\mathbb R`$-linear independence of $`\omega_1,\omega_2`$, an element $`(n_1\omega_1+n_2\omega_2)/2`$ ($`n_1,n_2\in\mathbb Z`$) lies in $`\Lambda_L`$ if and only if $`n_1`$ and $`n_2`$ are both even, so $`\varepsilon_L(n_1\omega_1+n_2\omega_2)=(-1)^{n_1+n_2+n_1n_2}`$; since $`(p_1+q_1)+(p_2+q_2)+(p_1+q_1)(p_2+q_2)-(p_1+p_2+p_1p_2)-(q_1+q_2+q_1q_2)=p_1q_2+p_2q_1\equiv q_1p_2-q_2p_1\pmod 2`$, the semicharacter identity $`\varepsilon_L(\lambda+\mu)=\varepsilon_L(\lambda)\varepsilon_L(\mu)\exp(\pi i E_{H_L}(\mu,\lambda))`$ holds.

Let $`L_D`$ be the period pair of $`D`$. By definition of the [normalized theta function](../definitions/grh_cm_lattice_theta.md), $`\sigma_D`$ is the [normalized sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) of $`L_D`$: it is entire and odd (so $`\sigma_D(0)=0`$), satisfies $`\sigma_D'(0)=1`$ (so $`\sigma_D\ne0`$), and obeys the theta transformation law for $`(H_D,\varepsilon_{L_D})`$. Applying the first two conclusions of [the description of simple lattice zeros and the doubled theta space](grh_theta_space_two_eq_span.md) to $`\sigma_D`$ with the Appell–Humbert data $`(H_D,\varepsilon_{L_D})`$ established above gives that the zeros of $`\sigma_D`$ are precisely $`\Lambda_D`$ and that $`\sigma_D'(\lambda)\ne0`$ for every $`\lambda\in\Lambda_D`$ (matching the simple-zero property stated in the [normalized sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md)). Since $`t_D\notin\Lambda_D`$, we have $`\sigma_D(t_D)\ne0`$, and hence the normalization constant $`N=(\mathrm{sh}^{(1)}_{t_D}\sigma_D)(0)=\exp(-\tfrac12 H_D(t_D,t_D))\sigma_D(t_D)`$ is nonzero.

Expanding the two twisted translations by their definition gives

```math
g(z)=B(z)\sigma_D(az+y+t_D),\qquad
B(z)=\frac{\exp\!\left(-H_D(y,az)-\tfrac12H_D(y,y)-H_D(t_D,az+y)-\tfrac12H_D(t_D,t_D)\right)}{N}.
```

The second argument of $`H_D`$ is complex-linear, so $`B`$ is entire and nowhere zero. If $`g(z_0)=0`$, then $`w_0=az_0+y+t_D`$ is a zero of $`\sigma_D`$. The product and chain rules therefore give $`g'(z_0)=B(z_0)a\sigma_D'(w_0)\ne0`$.

Define a function $`c\colon\mathbb C\to\mathbb C`$ by

```math
c(z)=\begin{cases}
f(z)/g(z),&g(z)\ne0,\\
f'(z)/g'(z),&g(z)=0.
\end{cases}
```

At a point where $`g`$ is nonzero, continuity gives a neighborhood on which $`c=f/g`$ is holomorphic. At a zero $`z_0`$ of $`g`$, both $`f`$ and $`g`$ vanish. For $`h=f,g`$, let $`h_1`$ be the holomorphic extension of $`(h(z)-h(z_0))/(z-z_0)`$ with value $`h'(z_0)`$ at $`z_0`$. The Taylor expansion of $`h`$ at $`z_0`$ gives this extension by removing one power of $`z-z_0`$. Since $`g_1(z_0)=g'(z_0)\ne0`$, there is a neighborhood of $`z_0`$ on which $`g_1`$ is nonzero. On its punctured neighborhood, $`g(z)=(z-z_0)g_1(z)\ne0`$ and $`c=f_1/g_1`$. At $`z_0`$ the same equality follows from the derivative values. Thus $`c`$ is entire. The equality $`cg=f`$ holds by division where $`g\ne0`$ and by the assumed vanishing of $`f`$ where $`g=0`$.

For each $`\lambda\in\Lambda_C`$ and $`n\in\mathbb N`$, set

```math
J_n(\lambda,z)=\chi_C(\lambda)^n\exp\!\left(n\left[H_C(\lambda,z)+\tfrac12H_C(\lambda,\lambda)\right]\right).
```

These factors are entire in $`z`$ because $`H_C(\lambda,\cdot)`$ is complex-linear, and they are nonzero: by definition of the [multiplier](../definitions/grh_multiplier.md), $`\chi_C(\lambda)=\varepsilon_{L_C}(\lambda)\exp(2\pi i E_{H_C}(\lambda,t_C))`$, where $`L_C`$ is the period pair of $`C`$, $`t_C`$ is its distinguished point, and $`E_{H_C}`$ is the real-valued [Riemann form](../definitions/grh_riemann_form.md) of $`H_C`$. Since $`\varepsilon_{L_C}(\lambda)\in\{1,-1\}`$ and the complex exponential never vanishes, $`\chi_C(\lambda)\ne0`$ (indeed, multiplying $`\varepsilon_{L_C}`$ by the unit-modulus homomorphism $`\lambda\mapsto\exp(2\pi i E_{H_C}(\lambda,t_C))`$ preserves the Appell–Humbert conditions established for $`(H_C,\varepsilon_{L_C})`$ above, giving $`|\chi_C(\lambda)|=1`$). Hence $`\chi_C(\lambda)^n\ne0`$ and the exponential factor in $`J_n(\lambda,z)`$ is nonzero, so $`J_n(\lambda,z)\ne0`$. The exponential addition law gives $`J_{m+k}=J_mJ_k`$. Fix $`\lambda\in\Lambda_C`$ and $`z\in\mathbb C`$. If $`g(z)\ne0`$, then $`g(z+\lambda)\ne0`$, and dividing the transformation laws of $`f`$ and $`g`$ gives $`c(z+\lambda)=J_k(\lambda,z)c(z)`$. If $`g(z)=0`$, the transformation law of $`g`$ gives $`g(z+\lambda)=0`$, and $`f(z)=0`$ by hypothesis. Differentiate the transformation laws of $`f`$ and $`g`$ in $`z`$. The terms involving derivatives of $`J_{m+k}`$ and $`J_m`$ vanish at this point, so

```math
f'(z+\lambda)=J_{m+k}(\lambda,z)f'(z),\qquad
g'(z+\lambda)=J_m(\lambda,z)g'(z).
```

Since $`g'(z)`$, $`g'(z+\lambda)`$, and $`J_m(\lambda,z)`$ are all nonzero, dividing these identities gives the same transformation law for the derivative quotient defining $`c`$ at the two zeros. Hence $`c\in\Theta_C(k)\subseteq S`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/PadicSeriesDefs.lean#L49-L61)

```lean
/-- Let g(z) = (U_yθ_D)(az), a ≠ 0, D any CM datum, be a section of degree m of C. A section f of
degree m + k that vanishes at the zeros of g is cg with c in any subspace S containing the sections
of degree k. -/
lemma CMLattice.section_division {e} D y {m k S f g a} (s : C.sections k ≤ S) (hg :
  g ∈ C.sections m) (hf : f ∈ C.sections (m + k)) (a0 : a ≠ 0) (E : g =
  (@twistedTranslate e D 1 y D.θ <| a * ·)) (h : ∀ z, g z = 0 → f z = 0) : ∃ c ∈ S, c * g = f := by
  replace E z : g z = 0 → deriv g z ≠ 0 := E ▸ by simp (disch := fun_prop) [↓deriv_comp_mul_left, θ,
    funext (thetaShift_apply _ _ _), add_assoc, deriv_comp_add_const]; grind [thetaSpace_two_eq_span
    sigma_mem_thetaSpace D.σ_ne_zero sigma_apply_zero, CMLattice, exp_ne_zero]
  obtain ⟨⟨u⟩, ⟨v⟩⟩ := hf, hg; let T z h : ℂ → ℂ := ite (g z = 0) (dslope h z) h
  have A {z h} := ((by simp [T, apply_ite, ← differentiableOn_univ, differentiableOn_dslope] :
    Differentiable ℂ h → Differentiable ℂ (T z h)) · z)
  use fun z ↦ (T z f / T z g) z, s ⟨fun z ↦ ((A u).div (A v) ?n).congr_of_eventuallyEq
    (((A v).continuousAt.eventually_ne ?n).mono ?_), ?_⟩, funext ?_ <;> simp +contextual (disch :=
    first | fun_prop | trivial) [T, dslope, update, slope, *, ite_apply, ← deriv_comp_add_const,
    exp_add, add_div] <;> grind [C.isAppellHumbert_multiplier.ne_zero, exp_ne_zero, pow_ne_zero]
```
