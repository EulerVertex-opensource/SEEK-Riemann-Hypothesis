---
type: definition
title: "Multiplicative equivalence of polynomial root scaling"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "scaleRootsEquiv"
  module: "Lib.LocalGL.Green.LabelIdempotents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/LabelIdempotents.lean"
  lines: "13-15"
---

## Statement

Let $`k`$ be a field and let $`a \in k^\times`$ be a unit. The root-scaling map $`S_a`$ on $`k[X]`$ fixes zero and sends each nonzero polynomial $`p`$ of degree $`d`$ to $`S_a(p)(X)=a^d p(X/a)`$. Thus $`S_a`$ preserves the leading coefficient and multiplies each root by $`a`$ with its multiplicity unchanged. Since degrees add for products of nonzero polynomials over $`k`$, the formula gives $`S_a(pq)=S_a(p)S_a(q)`$, also valid when either factor is zero. The map $`S_a`$ preserves degree, so applying the same formula with $`a^{-1}`$ cancels both the factor $`a^d`$ and the substitution $`X/a`$. Hence $`S_a`$ is a multiplicative equivalence with inverse $`S_{a^{-1}}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/LabelIdempotents.lean#L13-L15)

```lean
noncomputable def scaleRootsEquiv {k} [Field k] (a : kˣ) : k[X] ≃* k[X] := by
  use! (·.scaleRoots a), (·.scaleRoots a⁻¹) <;>
    simp_intro _ [← scaleRoots_mul, mul_scaleRoots_of_noZeroDivisors]
```
