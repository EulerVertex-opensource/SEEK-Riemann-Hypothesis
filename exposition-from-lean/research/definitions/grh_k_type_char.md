---
type: definition
title: "The normalized $K$-type character"
status: draft
depends_on: [grh_hc_param_2, grh_weight_minors, grh_haar_k, grh_k_type_norm_sq]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.kTypeChar"
  module: "Lib.DiscreteSeries.Character.KTypeMultiplicity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/KTypeMultiplicity.lean"
  lines: "21-24"
  statement_hash: "2703f3b8365c"
  proof_hash: "255a2bcc268f"
uses_definitions: [grh_max_compact_u]
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon\colon I\to\mathbb Z^\times=\{\pm1\}`$, and let $`\nu\colon I\to\mathbb Z`$ be any integer weight (a [doubled Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$). For a complex matrix $`J`$ indexed by $`I`$, write $`U(J)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$, where $`g^*`$ is the conjugate transpose. Let $`J_\varepsilon=\mathrm{diag}\varepsilon`$ be the diagonal sign matrix and $`K_\varepsilon=U(J_\varepsilon)\cap U(\mathbf 1)`$ be the maximal compact subgroup, where $`\mathbf 1`$ is the identity matrix, and let $`dk_\varepsilon`$ be the [Haar measure](grh_haar_k.md) on $`K_\varepsilon`$ normalized to total mass one.

For $`t\in\mathbb Z`$, set $`S_t=\{i\in I:\nu(i)\ge t\}`$. For an invertible complex matrix $`A`$ indexed by $`I`$, let $`m_\nu`$ be the [weight-minor function](grh_weight_minors.md)

```math
m_\nu(A)=\prod_{t\in\mathbb Z}\frac{\det A[S_t,S_t]}{d_t(A)},
\qquad
d_t(A)=\begin{cases}\det A,&t\le 0,\\1,&t>0.\end{cases}
```

Here $`A[S_t,S_t]`$ is the principal submatrix on $`S_t`$, with determinant $`1`$ when $`S_t`$ is empty. The product is over the factors different from $`1`$. For sufficiently small $`t`$ the principal submatrix is all of $`A`$ and its determinant cancels the denominator. For sufficiently large $`t`$ the principal submatrix is empty and the denominator is $`1`$.

We write $`\chi_\nu`$ for the normalized character of the $`K`$-type $`\nu`$, the continuous function $`K_\varepsilon\to\mathbb C`$ given by

```math
\|m_\nu\|^2_{L^2(K_\varepsilon)}=\int_{K_\varepsilon} |m_\nu(k)|^2\,dk_\varepsilon\in\mathbb R,
\qquad
\chi_\nu(g)=\frac{\displaystyle\int_{K_\varepsilon} m_\nu(k^{-1}gk)\,dk_\varepsilon}{\|m_\nu\|^2_{L^2(K_\varepsilon)}}
\quad(g\in K_\varepsilon).
```

Here $`\|m_\nu\|^2_{L^2(K_\varepsilon)}`$ is the [squared](grh_k_type_norm_sq.md) $`K`$-type norm. Elements of $`K_\varepsilon`$ are evaluated as their underlying matrices. The integrals are Bochner integrals, and the denominator in $`\chi_\nu`$ is a real number viewed in $`\mathbb C`$, with division by zero defined to give zero. Continuity of $`\chi_\nu`$ is required; it follows from joint continuity of $`(g,k)\mapsto m_\nu(k^{-1}gk)`$, continuity of parameter-dependent integration over compact $`K_\varepsilon`$, and continuity of division by a fixed complex scalar.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/KTypeMultiplicity.lean#L21-L24)

```lean
/-- The continuous class function χ_ν(g) = c_ν⁻¹ ∫_K m_ν(y⁻¹gy) dy on K = U(diag ε) ∩ U(n), with
c_ν = ∫_K |m_ν|². -/
noncomputable def HCParam.kTypeChar (ν : HCParam ε) : C(maxCompactU ε, ℂ) := ⟨fun g ↦
  (∫ y, weightMinors ν (y⁻¹ * g * y).1 ∂haarK ε) /
  ν.kTypeNormSq, (haarK ε).restrict_univ ▸ (continuous_parametric_integral_of_continuous
  (by fun_prop (disch := simp)) isCompact_univ).div_const _⟩
```
