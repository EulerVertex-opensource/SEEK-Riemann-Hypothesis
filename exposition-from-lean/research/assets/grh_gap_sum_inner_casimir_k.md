---
type: lemma
title: "Moving the compact Casimir across a K-invariant form"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap, grh_is_unitary_casimir_ge, grh_is_k_invariant_form]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsKInvariantForm.sum_inner_casimirK"
  module: "Lib.DiscreteSeries.Rigidity.CasimirGrowth"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirGrowth.lean"
  lines: "32-35"
---

## Statement

Let $`n`$ be a finite index set, let $`H`$ be a complex inner product space, let $`\varepsilon\colon n\to\mathbb Z^\times`$ be signs, let $`l`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$, and let $`\rho`$ be a $`\mathfrak{gl}_n(\mathbb C)`$-module structure on $`H`$ with matrix-unit actions $`E_{ab}`$. Assume that $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`A`$ for some real $`A`$ and that $`\rho`$ is [infinitesimally unitary with Casimir bounded below](../definitions/grh_is_unitary_casimir_ge.md) for $`l`$. Let $`I`$ be a finite index set and $`J\colon I\to\mathrm{End}_{\mathbb C}(H)`$ a family whose form $`\sum_i\langle J_iu,J_iv\rangle`$ is $`K`$-invariant [↗](../definitions/grh_is_k_invariant_form.md). Then for all $`u,v\in H`$, with $`\rho(\mathrm{Cas}_{\mathfrak k})=\sum_{\substack{a,b\in n\\ \varepsilon(a)=\varepsilon(b)}}E_{ab}E_{ba}`$ the compact Casimir endomorphism,

```math
\sum_{i\in I}\bigl\langle J_iu,\,J_i\rho(\mathrm{Cas}_{\mathfrak k})v\bigr\rangle=\sum_{i\in I}\sum_{\substack{c,d\in n\\ \varepsilon(c)=\varepsilon(d)}}\bigl\langle J_iE_{dc}u,\,J_iE_{dc}v\bigr\rangle.
```

## Proof

Since the form is $`K`$-invariant [↗](../definitions/grh_is_k_invariant_form.md), there is an endomorphism $`D`$ of $`H`$ that commutes with every $`E_{cd}`$ with $`\varepsilon(c)=\varepsilon(d)`$ and satisfies $`\sum_i\langle J_iu,J_iw\rangle=\langle u,Dw\rangle`$ for all $`u,w\in H`$. By the definition of the compact Casimir endomorphism,

```math
\sum_{i\in I}\bigl\langle J_iu,\,J_i\rho(\mathrm{Cas}_{\mathfrak k})v\bigr\rangle=\bigl\langle u,D\rho(\mathrm{Cas}_{\mathfrak k})v\bigr\rangle=\sum_{\substack{c,d\in n\\ \varepsilon(c)=\varepsilon(d)}}\bigl\langle u,\,E_{cd}\,D\,E_{dc}v\bigr\rangle,
```

where we moved $`D`$ past $`E_{cd}`$ in each summand. The first condition of [infinitesimal unitarity](../definitions/grh_is_unitary_casimir_ge.md) gives $`\langle E_{dc}u,w\rangle=\varepsilon(d)\varepsilon(c)\langle u,E_{cd}w\rangle`$. Here the sign is $`1`$, because $`\varepsilon(c)=\varepsilon(d)`$. Hence each summand equals $`\langle E_{dc}u,DE_{dc}v\rangle=\sum_i\langle J_iE_{dc}u,J_iE_{dc}v\rangle`$, by the defining property of $`D`$ again. Exchanging the finite sums gives the claim.

## Formalization

```lean
lemma IsKInvariantForm.sum_inner_casimirK (h : IsUnitaryCasimirGe l ρ) : IsKInvariantForm ε ρ J →
  ∀ u v, ∑ i, ⟪J i u, J i (ρ.casimirK ε v)⟫_ℂ = ∑ i, ∑ c, ∑ d with
  ε c = ε d, ⟪J i (ρ.E d c u), J i (ρ.E d c v)⟫_ℂ :=
```
