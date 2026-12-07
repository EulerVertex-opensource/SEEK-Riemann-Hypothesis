---
type: lemma
title: "Semilinear maps commute with the split Hecke action on a vector"
status: draft
source:
  kind: note
depends_on: [grh_at_split_mem_supported_on]
uses_definitions: [grh_hecke_split, grh_supported_on, grh_gf, grh_fin_place, grh_at_split]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "map_heckeSplit"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "47-49"
---

## Statement

Let $`E`$ be a CM number field, $`n`$ a finite index set, $`A`$ a commutative ring, $`\sigma\colon A\to A`$ a ring endomorphism, and $`\pi,\pi'`$ be $`A`$-linear representations of the [finite adelic unitary group](../definitions/grh_gf.md) $`G_f(E,n)`$ on $`A`$-modules $`W,W'`$. Let $`w`$ be a [finite place](../definitions/grh_fin_place.md) of $`E`$ that is split, meaning $`\bar w\ne w`$ for its conjugate place $`\bar w`$. Let $`j\in\mathbb N`$, $`v\in W`$, and $`L\colon W\to W'`$ a $`\sigma`$-semilinear map such that $`L(\pi(g)v)=\pi'(g)(L(v))`$ for every $`g`$ in the [subgroup supported](../definitions/grh_supported_on.md) at $`\{w\}`$. Then
```math
L\bigl(T_{w,j}^{\pi} v\bigr) = T_{w,j}^{\pi'}\bigl(L(v)\bigr),
```
where $`T_{w,j}^{\pi}`$ and $`T_{w,j}^{\pi'}`$ are the [split Hecke operators](../definitions/grh_hecke_split.md) at $`w`$.

## Proof

By definition, $`T_{w,j}^\pi v`$ is a finite sum of indicator-weighted translates $`\pi(\iota_w(g))v`$ with coefficients $`0`$ or $`1`$ in $`A`$ (hence fixed by $`\sigma`$), where $`\iota_w`$ denotes the [split-place embedding](../definitions/grh_at_split.md). The [support lemma](../assets/grh_at_split_mem_supported_on.md) puts each embedded representative $`\iota_w(g)`$ in the subgroup supported at $`\{w\}`$. Applying the $`\sigma`$-semilinear map $`L`$ term by term and using equivariance on elements supported at $`\{w\}`$ yields $`T_{w,j}^{\pi'}(L(v))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L47-L49)

```lean
lemma map_heckeSplit (L : W →ₛₗ[σ] W') (hL : ∀ g ∈ supportedOn n {w}, L (π g v) =
  π' g (L v) := by tauto) : L (heckeSplit π hw j v) = heckeSplit (A :=
  A) π' hw j (L v) := by simp [heckeSplit, heckeGL, heckeFun_sum, map_indicator, *]
```
