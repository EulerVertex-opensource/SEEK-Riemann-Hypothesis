---
type: lemma
title: "Weighted moment bound for a Fock-space Bochner integral"
status: draft
source:
  kind: note
depends_on: [lib_minkowski_integral_inequality]
uses_definitions: [grh_weighted_norm, grh_model_inner, grh_is_vacuum_heis_op, grh_is_vacuum_vac_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightedNorm_integral_le"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "60-65"
  statement_hash: "828592f7084f"
  proof_hash: "e66949d87f2b"
---

## Statement

Let $`\iota`$ be a finite index set, let $`\varepsilon:\iota\to\mathbb Z^\times=\{-1,1\}`$, and let $`N\in\mathbb N`$. Put $`W=\mathbb C^\iota`$ with its supremum norm and let $`\mu`$ be Lebesgue measure on $`W`$ divided by $`\pi^{|\iota|}`$. Write $`\mathcal F_\varepsilon`$ for the Fock space of $`\mu`$-integrable functions $`v:W\to\mathbb C`$ satisfying, for every $`x\in W`$,
```math
v(x)=\int_W v(y)\,\beta_\varepsilon(y,x)\,e(x-y)\,d\mu(y),
```
where $`e(z)=\exp(-\sum_{i\in\iota}|z_i|^2/2)`$ and $`\beta_\varepsilon(a,b)=\exp\!\bigl(\tfrac12\sum_{i\in\iota}\varepsilon_i(\overline{b_i}a_i-\overline{a_i}b_i)\bigr)`$. Equip $`\mathcal F_\varepsilon`$ with its $`L^1(\mu)`$ norm and let $`\|\cdot\|_{(N)}`$ be the [weighted norm](../definitions/grh_weighted_norm.md)
```math
\|v\|_{(N)}=\int_W (1+\|y\|_\infty)^N|v(y)|\,d\mu(y)\in[0,\infty],
```
using the nonnegative extended integral. For any measurable space $`Y`$, any s-finite measure $`\nu`$ on $`Y`$ (a countable sum of finite measures), and any map $`F:Y\to\mathcal F_\varepsilon`$, one has
```math
\left\|\int_Y F(t)\,d\nu(t)\right\|_{(N)}
\le \int_Y \|F(t)\|_{(N)}\,d\nu(t).
```
The integral of $`F`$ is the Bochner integral in the Fock space, defined to be zero when $`F`$ is not Bochner integrable. The right-hand side is the nonnegative lower integral, defined for arbitrary nonnegative functions.

## Proof

By [Minkowski's inequality for integrals](../library/folland_real_analysis/assets/lib_minkowski_integral_inequality.md) with $`p=1`$, after the following reduction. If $`F`$ is not Bochner integrable, the left-hand side is $`\|0\|_{(N)}=0`$. Otherwise choose $`G\colon Y\to\mathcal F_\varepsilon`$ that is a pointwise limit of measurable simple functions $`G_k`$, a $`\nu`$-null measurable set $`Z`$ with $`F=G`$ off $`Z`$, and note $`\int_Y\|G(t)\|_{L^1}\,d\nu(t)<\infty`$. Then $`S=\{t\in Y\setminus Z:G(t)\neq0\}=\bigcup_{n\ge1}\{t\in Y\setminus Z:\|G(t)\|_{L^1}>1/n\}`$ is a countable union of sets of finite measure, so $`\nu|_S`$ is $`\sigma`$-finite, and $`\int_YF\,d\nu=\int_SG\,d\nu`$.

For $`v\in\mathcal F_\varepsilon`$ and $`x\in W`$ the reproducing identity gives $`|v(x)|\le\|v\|_{L^1}`$, because $`|\beta_\varepsilon|=1`$ and $`0< e\le1`$. So evaluation at $`x`$ is a bounded linear functional; it commutes with the Bochner integral, and it makes $`(x,t)\mapsto G(t)(x)=\lim_kG_k(t)(x)`$ measurable on $`W\times S`$. Put $`h(x,t)=(1+\|x\|_\infty)^N|G(t)(x)|`$. Then

```math
(1+\|x\|_\infty)^N\left|\left(\int_YF\,d\nu\right)(x)\right|=(1+\|x\|_\infty)^N\left|\int_SG(t)(x)\,d\nu(t)\right|\le\int_Sh(x,t)\,d\nu(t).
```

Integrating over $`x`$ and applying the cited inequality on $`W\times S`$, with the $`\sigma`$-finite measures $`\mu`$ and $`\nu|_S`$, gives

```math
\left\|\int_YF\,d\nu\right\|_{(N)}\le\int_S\int_Wh(x,t)\,d\mu(x)\,d\nu(t)=\int_S\|G(t)\|_{(N)}\,d\nu(t).
```

The cited theorem also makes $`t\mapsto\mathbf 1_S(t)\|G(t)\|_{(N)}`$ measurable. It is bounded by $`t\mapsto\|F(t)\|_{(N)}`$ everywhere, since $`G=F`$ on $`S`$. Hence its integral is at most the lower integral $`\int_Y\|F(t)\|_{(N)}\,d\nu(t)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L60-L65)

```lean
/-- For an s-finite measure ν and any map F to the Fock space, the weighted norm `weightedNorm`
of the Bochner integral satisfies mom_N(∫ F dν) ≤ ∫ mom_N(F(t)) dν(t) in [0, ∞]. -/
lemma weightedNorm_integral_le : weightedNorm N (integral ν F) ≤ ∫⁻ t, weightedNorm N (F t) ∂ν := by
  by_cases hF : Integrable F ν <;> simp_all [weightedNorm, ← modelInner_heisOp_vacElem,
    integral_undef, -ofReal_norm]
  grw [enorm_integral_le_lintegral_enorm, lintegral_lintegral_swap]; simp
  refine' .mul _ (Continuous.comp_aestronglyMeasurable₂ (g := (modelInner <| heisOp · vacElem)) _ _
    hF.1.comp_fst).enorm <;> fun_prop
```
