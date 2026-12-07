---
type: lemma
title: "The twisted sigma function is a theta section of degree one"
status: draft
source:
  kind: note
depends_on: [lib_sigma_quasi_periodicity]
uses_definitions: [lib_normalized_sigma_function, grh_cm_lattice_theta, grh_cm_lattice_sections, grh_twisted_translate, grh_multiplier, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "CMLattice.θ_mem"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "266-267"
  statement_hash: "9bfd975b980e"
  proof_hash: "06dea107484b"
---

## Statement

For every $`d\in\mathbb N`$ and every [CM lattice](../definitions/grh_cm_lattice.md) $`C`$ for $`d`$, let $`\Lambda_C`$ be the lattice of the underlying period pair $`L`$, $`A=\mathrm{area}(L)`$ its fundamental parallelogram area, $`t`$ the marked point, and $`\sigma_L`$ the [sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) of that period pair. For $`u,v\in\mathbb C`$, put $`H_L(u,v)=(\pi/A)\overline u v`$ and $`E(u,v)=\mathrm{Im}(H_L(u,v)-H_L(v,u))/(2\pi)`$. Let $`\varepsilon_L(\ell)=1`$ if $`\ell/2\in\Lambda_C`$ and $`\varepsilon_L(\ell)=-1`$ otherwise, and let $`\chi_C(\ell)=\varepsilon_L(\ell)\exp(2\pi iE(\ell,t))`$ be the [multiplier](../definitions/grh_multiplier.md) of $`C`$. Set

```math
F(z)=\exp\!\left(-H_L(t,z)-\tfrac12 H_L(t,t)\right)\sigma_L(z+t),\qquad \theta_C(z)=F(z)/F(0),
```

with the convention that the quotient is zero if $`F(0)=0`$. Then the [normalized theta function](../definitions/grh_cm_lattice_theta.md) $`\theta_C`$ belongs to the space $`\Theta_C(1)`$ of [degree-one sections](../definitions/grh_cm_lattice_sections.md) of $`C`$. Explicitly, $`\theta_C`$ is entire and, for every $`\ell\in\Lambda_C`$ and every $`z\in\mathbb C`$,

```math
\theta_C(z+\ell)=\chi_C(\ell)\exp\!\left(H_L(\ell,z)+\tfrac12 H_L(\ell,\ell)\right)\theta_C(z).
```

## Proof

The transformation law of $`\sigma_L`$, which is part of its [definition](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) (see also its explicit form), is the [quasi-periodicity of the Weierstrass sigma function](../library/lang_elliptic_functions/assets/lib_sigma_quasi_periodicity.md) in the Hermitian normalization: the factor $`\exp(H_L(\ell,z)+\tfrac12H_L(\ell,\ell))`$, with the factor $`\pi`$ built into $`H_L`$, takes the place of $`\exp(\eta(\ell)(z+\ell/2))`$, and by Legendre's relation the two normalizations differ by a Gaussian factor $`e^{az^2}`$. We only use the law as stated for $`\sigma_L`$; translating by $`t`$ produces the multiplier.

If $`F(0)=0`$, then $`\theta_C=0`$, which lies in $`\Theta_C(1)`$. Otherwise $`\theta_C(z)=c\,e^{-H_L(t,z)}\sigma_L(z+t)`$ with the constant $`c=e^{-H_L(t,t)/2}/F(0)`$, and $`\theta_C`$ is entire. For $`\ell\in\Lambda_C`$, the law for $`\sigma_L`$ at the point $`z+t`$ and the complex linearity of $`H_L`$ in its second variable give

```math
\theta_C(z+\ell)=c\,e^{-H_L(t,z)-H_L(t,\ell)}\,\varepsilon_L(\ell)\,e^{H_L(\ell,z)+H_L(\ell,t)+\frac12H_L(\ell,\ell)}\,\sigma_L(z+t)
=\varepsilon_L(\ell)\,e^{H_L(\ell,t)-H_L(t,\ell)}\,e^{H_L(\ell,z)+\frac12H_L(\ell,\ell)}\,\theta_C(z).
```

Finally $`H_L(\ell,t)-H_L(t,\ell)=(\pi/A)(\overline\ell t-\overline t\ell)`$ is purely imaginary, so it equals $`i\mathrm{Im}\bigl(H_L(\ell,t)-H_L(t,\ell)\bigr)=2\pi iE(\ell,t)`$. The factor in front is therefore $`\chi_C(\ell)`$, and $`\theta_C\in\Theta_C(1)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L266-L267)

```lean
/-- The function θ of a CM lattice is a section of degree one: a theta function for Λ with
hermitian form H and multiplier χ. -/
lemma θ_mem : C'.θ ∈ C'.sections 1 := ⟨by fun_prop [θ], by
  simp_all [θ, twistedTranslate, (thetaShift_mem sigma_mem_thetaSpace _).2, multiplier, field]⟩
```
