---
type: lemma
title: "Semilinear maps intertwine the Hecke polynomial operator at a split place"
status: draft
source:
  kind: note
depends_on: [grh_map_hecke_split]
uses_definitions: [grh_hecke_poly_op, grh_hecke_poly_eval, grh_supported_on]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "map_heckePolyOp"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "226-227"
---

## Statement

Let $`E`$ be a CM number field, $`n`$ a finite index set, $`W, W'`$ complex vector spaces, and $`\pi, \pi'`$ complex linear representations of $`G_f(E,n)`$ on $`W, W'`$. Let $`w`$ be a split finite place of $`E`$, $`y\in W`$, $`T\in\mathbb C`$, $`\sigma\colon\mathbb C\to\mathbb C`$ a ring endomorphism, and $`L\colon W\to W'`$ a $`\sigma`$-semilinear map such that $`L(\pi(g)y)=\pi'(g)(L(y))`$ for every $`g`$ in the [subgroup supported](../definitions/grh_supported_on.md) at $`\{w\}`$. Then
```math
L\bigl(H_{\pi,w}(T)\,y\bigr) = H_{\pi',w}(\sigma(T))\bigl(L(y)\bigr),
```
where $`H_{\pi,w}`$ and $`H_{\pi',w}`$ denote the [Hecke polynomial operators](../definitions/grh_hecke_poly_op.md) at $`w`$.

## Proof

Expand $`H_{\pi,w}(T)y = \sum_{i=0}^{|n|} (-T)^i q_w^{\binom{i}{2}} T_{w,i}^{\pi} y`$ using the [evaluation formula](../definitions/grh_hecke_poly_eval.md). Apply the $`\sigma`$-semilinear map $`L`$ term by term: $`\sigma`$ preserves the integer power $`q_w^{\binom{i}{2}}`$ and sends $`(-T)^i`$ to $`(-\sigma(T))^i`$, while [commutation of semilinear maps with the split Hecke action](grh_map_hecke_split.md) gives $`L(T_{w,i}^\pi y) = T_{w,i}^{\pi'}(L(y))`$ for each $`i`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L226-L227)

```lean
lemma map_heckePolyOp T (hL : ∀ g ∈ Gf.supportedOn n {w}, L (π g y) = π' g (L y) := by tauto) :
    L (heckePolyOp π hw T y) = heckePolyOp π' hw (σ T) (L y) := by simp [map_heckeSplit _ _ L hL]
```
