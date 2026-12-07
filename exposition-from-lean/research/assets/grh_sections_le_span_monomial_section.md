---
type: lemma
title: "Monomial spanning of theta sections"
status: draft
source:
  kind: note
depends_on: [grh_finrank_theta_space_nsmul, grh_theta_mem, grh_monomial_section_mem, grh_section_division, grh_theta_eq_zero_iff, grh_phi_theta_cube_sq_add]
uses_definitions: [grh_cm_lattice_sections, grh_monomial_section, grh_monomial_deg, grh_cm_lattice, grh_multiplier, grh_is_appell_humbert, grh_sigma_sign, grh_riemann_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.sections_le_span_monomialSection"
  module: "Lib.CM.Sigma.PadicSeriesDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/PadicSeriesDefs.lean"
  lines: "65-76"
  statement_hash: "87d815ca0c3b"
  proof_hash: "7bb9919c0856"
---

## Statement

Let $`d\in\mathbb N`$, let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$, and let $`m\in\mathbb N`$. Write $`\Lambda_C`$ for its period lattice, $`t`$ for its chosen half-period, $`a_1`$ for its parameter, and $`\sigma_C`$ for the sigma function of its period pair $`L`$. Let $`A`$ be the area of a fundamental parallelogram of $`\Lambda_C`$ and set $`H_C(u,z)=(\pi/A)\overline u z`$. On $`\Lambda_C`$ the [multiplier](../definitions/grh_multiplier.md) $`\chi_C`$ of $`C`$ is $`\chi_C(\ell)=\varepsilon_L(\ell)\exp(2\pi i E(\ell,t))`$, where $`E`$ is the Riemann form of $`H_C`$ and $`\varepsilon_L(\ell)`$ is $`1`$ if $`\ell/2\in\Lambda_C`$ and $`-1`$ otherwise. Write $`\Theta_C(m)`$ for the space of degree-$`m`$ [sections](../definitions/grh_cm_lattice_sections.md), the entire functions $`f:\mathbb C\to\mathbb C`$ satisfying, for every $`\ell\in\Lambda_C`$ and every $`z\in\mathbb C`$,

```math
f(z+\ell)=\chi_C(\ell)^m\exp\!\left(m\left(H_C(\ell,z)+\tfrac12H_C(\ell,\ell)\right)\right)f(z).
```

Define the twisted translation $`\mathrm{sh}^{(1)}_t f(z)=\exp(-H_C(t,z)-H_C(t,t)/2)f(z+t)`$ and the normalized theta function $`\theta_C(z)=(\mathrm{sh}^{(1)}_t\sigma_C)(z)/(\mathrm{sh}^{(1)}_t\sigma_C)(0)`$. Put $`G_C=\sigma_C(\sigma_C'\theta_C-\sigma_C(\theta_C'+\tfrac12a_1\theta_C))`$, with all products taken pointwise. Then, as subspaces of the complex vector space of functions $`\mathbb C\to\mathbb C`$, the [monomial sections](../definitions/grh_monomial_section.md) $`M_{a,b,c}=\theta_C^a\sigma_C^{2b}G_C^c`$ satisfy

```math
\Theta_C(m)\subseteq\mathrm{span}_{\mathbb C}\bigl\{\theta_C^a\sigma_C^{2b}G_C^c:(a,b,c)\in\mathbb N^3,\ c\leq 1,\ a+2b+3c=m\bigr\}.
```

## Proof

Denote the span on the right by $`V_m`$. We use two-step induction on $`m`$. Every degree-zero section is an entire $`\Lambda_C`$-periodic function, hence bounded on $`\mathbb C`$ by compactness of a fundamental parallelogram and therefore constant by Liouville's theorem; since the triple $`(0,0,0)`$ gives the constant function $`1`$, we have $`\Theta_C(0)\subseteq V_0`$.

For degree one, we first verify that $`(H_C,\chi_C)`$ is [Appell–Humbert data](../definitions/grh_is_appell_humbert.md) for $`\Lambda_C`$. Write $`\omega_1,\omega_2`$ for the $`\mathbb R`$-linearly independent periods of $`L`$, so $`\Lambda_C=\mathbb Z\omega_1+\mathbb Z\omega_2`$ and $`A=|\mathrm{Im}(\overline{\omega_1}\omega_2)|>0`$. Because $`A`$ is real and $`\overline{\overline u v}=\overline v u`$, we have $`\mathrm{Re}H_C(u,v)=(\pi/A)\mathrm{Re}(\overline u v)=\mathrm{Re}H_C(v,u)`$ for all $`u,v\in\mathbb C`$. For the [sigma sign](../definitions/grh_sigma_sign.md) $`\varepsilon_L`$, we have $`\varepsilon_L(\ell)\in\{1,-1\}`$, so $`|\varepsilon_L(\ell)|=1`$ for every $`\ell\in\Lambda_C`$. Since $`H_C(v,u)=\overline{H_C(u,v)}`$, the [Riemann form](../definitions/grh_riemann_form.md) of $`H_C`$ is

```math
E(u,v)=\frac{\mathrm{Im}\bigl(H_C(u,v)-H_C(v,u)\bigr)}{2\pi}=\frac{\mathrm{Im}(\overline u v)}{A}.
```

Thus $`E(\omega_1,\omega_2)=s\in\{1,-1\}`$, $`E(\omega_2,\omega_1)=-s`$, and $`E(\omega_1,\omega_1)=E(\omega_2,\omega_2)=0`$. For $`\ell=p_1\omega_1+p_2\omega_2`$ and $`v=q_1\omega_1+q_2\omega_2`$ in $`\Lambda_C`$ ($`p_1,p_2,q_1,q_2\in\mathbb Z`$), $`\mathbb R`$-bilinearity gives $`E(v,\ell)=(q_1p_2-q_2p_1)s\in\mathbb Z`$, and hence $`\exp(\pi iE(v,\ell))=(-1)^{q_1p_2-q_2p_1}`$ because $`s`$ is odd. By $`\mathbb R`$-linear independence of $`\omega_1,\omega_2`$, an element $`(n_1\omega_1+n_2\omega_2)/2`$ ($`n_1,n_2\in\mathbb Z`$) lies in $`\Lambda_C`$ if and only if $`n_1`$ and $`n_2`$ are both even, so $`\varepsilon_L(n_1\omega_1+n_2\omega_2)=(-1)^{n_1+n_2+n_1n_2}`$. Comparing exponents for $`\ell+v=(p_1+q_1)\omega_1+(p_2+q_2)\omega_2`$ yields

```math
(p_1+q_1)+(p_2+q_2)+(p_1+q_1)(p_2+q_2)-(p_1+p_2+p_1p_2)-(q_1+q_2+q_1q_2)=p_1q_2+p_2q_1\equiv q_1p_2-q_2p_1\pmod 2,
```

so $`\varepsilon_L(\ell+v)=\varepsilon_L(\ell)\varepsilon_L(v)\exp(\pi iE(v,\ell))`$, and $`(H_C,\varepsilon_L)`$ is Appell–Humbert data for $`\Lambda_C`$. Shifting by $`t`$ multiplies $`\varepsilon_L(\ell)`$ by $`\exp(2\pi iE(\ell,t))`$; since $`E(\cdot,t)`$ is real-valued and additive, $`\ell\mapsto\exp(2\pi iE(\ell,t))`$ is a group homomorphism $`\Lambda_C\to\mathbb C^\times`$ of modulus $`1`$, so $`|\chi_C(\ell)|=1`$ and $`\chi_C(\ell+v)=\chi_C(\ell)\chi_C(v)\exp(\pi iE(v,\ell))`$ for all $`\ell,v\in\Lambda_C`$. Thus $`(H_C,\chi_C)`$ is Appell–Humbert data for $`\Lambda_C`$.

Applying [the dimension formula for theta spaces of multiples of the period-pair form](grh_finrank_theta_space_nsmul.md) in degree one ($`1\ne 0`$) gives $`\dim_{\mathbb C}\Theta_C(1)=1`$. Since $`\theta_C`$ [is a theta section of degree one](grh_theta_mem.md), $`\theta_C`$ belongs to $`\Theta_C(1)`$. By [the description of the zeros](grh_theta_eq_zero_iff.md) of $`\theta_C`$ at $`z=0`$, since $`t\notin\Lambda_C`$ we have $`\theta_C(0)\ne 0`$ (and hence $`\theta_C(0)=1`$ from its normalization). Thus $`\theta_C`$ is a nonzero element of the one-dimensional space $`\Theta_C(1)`$; it therefore spans $`\Theta_C(1)`$, and the triple $`(1,0,0)`$ gives $`\Theta_C(1)\subseteq V_1`$.

Let $`m\geq0`$ and assume $`\Theta_C(m+1)\subseteq V_{m+1}`$. Write $`m=2q+r`$ with $`q=\lfloor m/2\rfloor`$ and $`r\in\{0,1\}`$, and put $`b=q+1-r`$. This is a nonnegative integer and $`2b+3r=m+2`$. Thus $`M=M_{0,b,r}=\sigma_C^{2b}G_C^r`$ is a generator of $`V_{m+2}`$ and belongs to $`\Theta_C(m+2)`$ because [a monomial section has degree](grh_monomial_section_mem.md) $`a+2b+3c`$.

By [the description of the zeros](grh_theta_eq_zero_iff.md) of $`\theta_C`$, we have $`\theta_C(-t)=0`$. Since $`t\notin\Lambda_C`$ and $`\Lambda_C`$ is closed under negation, $`-t\notin\Lambda_C`$. Since $`\sigma_C`$ vanishes exactly on the period lattice, $`\sigma_C(-t)\ne0`$. Substituting $`z=-t`$ into [the Weierstrass cubic after clearing theta denominators](grh_phi_theta_cube_sq_add.md) makes all terms containing $`\theta_C(-t)`$ vanish, leaving $`G_C(-t)^2=\sigma_C(-t)^6\ne0`$. Hence $`M(-t)\ne0`$ for either value of $`r`$.

Given $`f\in \Theta_C(m+2)`$, set $`\lambda=f(-t)/M(-t)`$ and $`F=f-\lambda M`$. Then $`F\in \Theta_C(m+2)`$ and $`F(-t)=0`$. If $`\theta_C(z)=0`$, the description of the zeros of $`\theta_C`$ gives $`\ell=z+t\in\Lambda_C`$. The transformation law of $`F`$ at $`-t`$ expresses $`F(z)=F(-t+\ell)`$ as a scalar multiple of $`F(-t)`$, so $`F(z)=0`$.

Apply [division of theta sections by a rescaled twisted translate](grh_section_division.md) with divisor $`\theta_C\in \Theta_C(1)`$, dividend $`F\in \Theta_C(1+(m+1))`$, and target subspace $`V_{m+1}`$. The auxiliary datum is $`C`$, the translation parameter is $`0`$, and the complex dilation is $`1`$. The divisor has the required form because translation by zero fixes $`\theta_C`$. The subspace inclusion is the induction hypothesis, and the zero condition was established above. The lemma yields $`h\in V_{m+1}`$ with $`h\theta_C=F`$.

Pointwise multiplication by $`\theta_C`$ is complex-linear and sends each generator $`\theta_C^a\sigma_C^{2b'}G_C^c`$ of $`V_{m+1}`$ to $`\theta_C^{a+1}\sigma_C^{2b'}G_C^c`$. This increases the degree by one and preserves $`c\leq1`$, so $`h\theta_C\in V_{m+2}`$. As $`M\in V_{m+2}`$, we obtain $`f=h\theta_C+\lambda M\in V_{m+2}`$. This proves the inclusion in every degree.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/PadicSeriesDefs.lean#L65-L76)

```lean
/-- Every section of degree m is a complex linear combination of the functions θ^a σ^{2b} G^c
(that is, θ^m ξ^b φ^c) with c ≤ 1 and a + 2b + 3c = m. -/
lemma CMLattice.sections_le_span_monomialSection m : C.sections m ≤ span ℂ (C.monomialSection ''
  {x | x.2.2 ≤ 1 ∧ monomialDeg x = m}) := m.twoStepInduction (C.sections_zero_le_const.trans
  (by aesop)) ((eq_span_singleton_of_mem_of_finrank_eq_one finrank_thetaSpace_nsmul C.θ_mem
  (ne_iff.2 ⟨0, by simp⟩)).trans_le (span_mono (by simp; use 1, 0; simp))) fun m _ ih f k ↦ by
  let x := (0, m / 2 + 1 - m % 2, m % 2)
  have F := sub_mem k (smul_mem _ ((f / C.monomialSection x) (-C.t))
    (by convert C.monomialSection_mem x using 2; lia))
  refine (sub_mem_iff_left _ (smul_mem _ _ (subset_span (by grind)))).1 ((map_span_le (.mulRight ..)
    ..).2 ?_ (C.section_division C 0 ih C.θ_mem (add_comm 1 _ ▸ F) one_ne_zero (by simp) ?_))
  use fun _ ⟨x, _⟩ ↦ subset_span ⟨x + (1, 0), by simp_all; grind⟩
  simpa [x, t_notMem, by simpa [C.θ_eq_zero_iff.2]
    using congr(($(C.phiThetaCube_sq_add (-C.t))) = 0)] using fun z ↦ (F.2 (z + C.t) · (-C.t))
```
