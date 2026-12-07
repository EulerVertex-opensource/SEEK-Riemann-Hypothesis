---
type: lemma
title: "Scaling the roots by a nonzero scalar preserves labels"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_label, grh_scale_roots_equiv]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsLabel.scaleRoots"
  module: "Lib.LocalGL.Green.LabelIdempotents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/LabelIdempotents.lean"
  lines: "20-22"
---

## Statement

Let $`k`$ be a field, let $`r \in \mathbb{N}`$, let $`c \in k[X]`$ be a [label of degree](../definitions/grh_is_label.md) $`r`$, and let $`a \in k^\times`$. Then the [root-scaled polynomial](../definitions/grh_scale_roots_equiv.md) $`S_a(c)`$ is also a label of degree $`r`$.

## Proof

Root scaling sends zero to zero and sends a nonzero polynomial $`p(X)=\sum_{i=0}^d p_i X^i`$ of degree $`d`$ to $`a^d p(X/a)=\sum_{i=0}^d p_i a^{d-i} X^i`$. For the label $`c`$, the coefficient of $`X^r`$ is therefore $`c_r a^0=1`$, and all higher coefficients vanish. Thus the scaled polynomial is monic of degree $`r`$, with constant term $`c(0)a^r\ne 0`$ since both $`c(0)`$ and $`a`$ are nonzero. Moreover, because [root scaling](../definitions/grh_scale_roots_equiv.md) is a multiplicative automorphism of $`k[X]`$, it preserves divisibility and units, hence preserves squarefreeness of $`c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/LabelIdempotents.lean#L20-L22)

```lean
omit [Finite k] in
lemma IsLabel.scaleRoots (a : kˣ) (hc : IsLabel r c) :
    IsLabel r (c.scaleRoots a) := by simp_all [IsLabel, Monic]; use (reindex_equiv _).1.2 fun x h ↦
    (hc.2.1 x ((map_dvd_iff (scaleRootsEquiv a)).1 (by simpa))).map _
```
