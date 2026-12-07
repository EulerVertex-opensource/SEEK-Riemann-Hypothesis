---
type: lemma
title: "Transformation law for smooth forms in a character level space"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_smooth_form]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "levelSpace_smoothFormRep_apply"
  module: "Lib.Adelic.CuspForms.DeltaForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/DeltaForms.lean"
  lines: "77-78"
---

## Statement

Use the setting of [smooth forms](../definitions/grh_smooth_form.md) for $`(e, \rho)`$. Let $`K \le G`$ be any subgroup and let $`\chi\colon K\to\mathbb{C}`$ be a multiplicative monoid homomorphism.

The representation $`\mathrm{smoothFormRep}(e, \rho)`$ of $`G`$ on smooth forms acts by right translation, with $`(R_a\varphi)(x) = \varphi(xa)`$ for $`a,x \in G`$. The space $`\mathrm{levelSpace}(\mathrm{smoothFormRep}(e, \rho), K, \chi)`$ consists of the smooth forms $`\varphi`$ satisfying $`R_k\varphi = \chi(k)\cdot\varphi`$ for every $`k \in K`$.

If $`\varphi`$ belongs to this space, then for all $`\gamma \in \Gamma`$, $`g \in G`$, and $`k \in K`$,

```math
\varphi(e(\gamma) g k) = \chi(k) \cdot \rho(\gamma)(\varphi(g)).
```

## Proof

By left equivariance of the smooth form $`\varphi`$, we have $`\varphi(e(\gamma) g k) = \rho(\gamma)(\varphi(g k))`$. By membership of $`\varphi`$ in the $`(K, \chi)`$-level space, $`\varphi(g k) = \chi(k) \cdot \varphi(g)`$. Combining these with linearity of $`\rho(\gamma)`$ yields $`\varphi(e(\gamma) g k) = \chi(k) \cdot \rho(\gamma)(\varphi(g))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/DeltaForms.lean#L77-L78)

```lean
lemma levelSpace_smoothFormRep_apply {φ} (h : φ ∈ levelSpace (smoothFormRep e ρ) K χ) γ g (k : K) :
    φ.1 (e γ * g * k) = χ k • ρ γ (φ.1 g) := φ.2.2 .. ▸ congr($(h k).1 _)
```
