---
type: lemma
title: "Integrability and bound for negative norm powers weighted by the formal degree"
status: draft
source:
  kind: note
depends_on: [grh_gap_has_large_gap_mem_lp, grh_formal_degree_pos, grh_gap_norm_ds_coeff_sub_le, grh_ds_coeff_of_mem_max_compact_u, grh_measure_ball_le_covering, grh_compact_dual_haar_measure, grh_measure_preserving_haar_u, grh_measure_ball_le_integral_ds_coeff]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_formal_degree, grh_haar_u, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "integral_tail_le"
  module: "Lib.DiscreteSeries.FlenstedJensen.TailBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/TailBounds.lean"
  lines: "59-66"
---

## Statement

Let $`n`$ be a nonempty finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ signs, $`B\in\mathbb N`$, and let $`l=2\lambda`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that has a [large gap relative](../definitions/grh_has_large_gap.md) to $`B`$. Let $`L\in\mathbb N`$ with $`|l(a)|\le L`$ for every $`a\in n`$, and let $`\deg_\lambda`$ be the [formal degree](../definitions/grh_formal_degree.md). For every $`c\in\mathbb N`$ with $`8|n|^2< c`$, the function

```math
f(g)=\deg_\lambda\Bigl(\frac{2}{\lVert g\rVert}\Bigr)^{c}
```

on the indefinite unitary group $`U(J_\varepsilon)`$, with $`\lVert g\rVert`$ the operator norm, is integrable with respect to the [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu_{J_\varepsilon}`$ used to define $`\deg_\lambda`$, and

```math
\int_{U(J_\varepsilon)}f(g)\,d\mu_{J_\varepsilon}(g)\le 8\bigl(2000(|n|+L+1)^6\bigr)^{2|n|^2}\,2^{c}.
```

## Proof

Write $`N=|n|`$, $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$, $`G=U(J)`$ with $`\mu=\mu_J`$ (the diagonal signs give $`J^*=J`$ and $`J^2=1`$, so [part 1 of the Cayley-chart measure result](grh_compact_dual_haar_measure.md) identifies the designated volume on $`G`$ with $`\mu_J`$), $`\psi=\psi_\lambda`$, $`u(g)=\lVert g\rVert`$, $`\beta=N+L+1`$, $`K=2000\beta^6`$ and $`d=2N^2`$. For $`g\in G`$ we have $`g^{-1}=J_\varepsilon g^*J_\varepsilon`$, so $`\lVert g^{-1}\rVert=\lVert g\rVert`$ and $`1\le\lVert g\rVert\,\lVert g^{-1}\rVert=u(g)^2`$; thus $`u\ge1`$, and $`u`$ is continuous. By [square integrability of the module](grh_gap_has_large_gap_mem_lp.md) applied to the generator, $`I=\int_G|\psi|^2\,d\mu`$ is finite, and $`\deg_\lambda=I^{-1}>0`$ by [positivity of the formal degree](grh_formal_degree_pos.md). If $`I=0`$, its reciprocal would vanish by item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Thus $`I>0`$ and $`\deg_\lambda I=1`$.

**Near the identity $`|\psi|\ge\frac12`$.** If $`\lVert h-1\rVert\le(200\beta^5)^{-1}`$, the [Lipschitz bound for the coefficient](grh_gap_norm_ds_coeff_sub_le.md) with $`x=1`$ and $`\psi(1)=m_\Lambda(1)=1`$ ([values on the maximal compact subgroup](grh_ds_coeff_of_mem_max_compact_u.md)) gives $`|\psi(h)-1|\le\frac12`$, hence $`|\psi(h)|\ge\frac12`$.

**Measure of norm balls.** For $`b\in G`$, right translation $`g\mapsto gb`$ is a bijection with inverse $`g\mapsto gb^{-1}`$. Apply [measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md) with both forms equal to $`J`$, left multiplier $`1`$, right multiplier $`b`$, and real scalar $`1`$. The required identity $`b^*Jb=J`$ holds because $`b\in G`$, so every right translation preserves $`\mu`$. For $`R\ge1`$, the [norm-ball estimate for the squared coefficient](grh_measure_ball_le_integral_ds_coeff.md) now applies with the identity homomorphism since $`|\psi|^2`$ is $`\mu`$-integrable and multiplication on $`G`$ is continuous, hence measurable. Its [covering bound for norm balls](grh_measure_ball_le_covering.md) uses $`y=1`$, $`D=200\beta^5\ge1`$ and the constant $`KR^2\ge3DR^2`$. By the previous step and Chebyshev's inequality,

```math
\mu\{u\le R\}\le(KR^2)^{d}\,\mu\{\lVert h-1\rVert\le D^{-1}\}\le(KR^2)^{d}\,\mu\{|\psi|\ge\tfrac12\}\le(KR^2)^{d}\cdot4I .
```

**Layer-cake estimate.** Since $`u\ge1`$, $`0< u^{-c}\le1`$, and the layer-cake formula with the substitution $`s=R^{-c}`$ gives

```math
\int_Gu^{-c}\,d\mu=\int_0^1\mu\{u^{-c}>s\}\,ds=\int_1^\infty\mu\{u< R\}\,cR^{-c-1}\,dR\le4IK^{d}c\int_1^\infty R^{2d-c-1}\,dR=\frac{4IK^{d}c}{c-2d}.
```

Here $`c>8N^2=4d`$ gives $`c-2d>c/2`$, so the right-hand side is finite and at most $`8K^dI`$. Thus $`u^{-c}`$ is integrable, and so is $`f=\deg_\lambda2^c\,u^{-c}`$, with

```math
\int_Gf\,d\mu\le\deg_\lambda2^c\cdot8K^dI=8\bigl(2000(N+L+1)^6\bigr)^{2N^2}2^c .
```

## Formalization

```lean
lemma integral_tail_le c (hc : 8 * card n ^ 2 < c) : let f (g : USign ε) :=
    l.formalDegree * (2 / ‖g.1.1‖) ^
    c; Integrable f ∧ ∫ g, f g ≤ 8 * (2000 * (card n + L + 1) ^ 6) ^ (2 * card n ^ 2) * 2 ^ c :=
```
