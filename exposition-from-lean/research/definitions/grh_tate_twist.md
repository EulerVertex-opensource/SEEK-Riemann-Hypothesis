---
type: definition
title: "Tate twist Λ(−e) as a rank-one Galois representation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cyc_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "tateTwist"
  module: "Lib.ClassField.Places.SelmerDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/SelmerDefs.lean"
  lines: "87-87"
---

## Statement

Let $`\ell`$ be a prime, $`E`$ a number field embedded in the algebraic closure $`\Omega`$ of $`\mathbb{Q}`$, $`\Lambda`$ a commutative $`\mathbb{Z}_\ell`$-algebra, and $`e \in \mathbb{N}`$. Let $`\chi_\ell^{-1} : \mathrm{Gal}(\Omega/E) \to \Lambda`$ be the inverse of the $`\ell`$-adic [cyclotomic character](../definitions/grh_cyc_char.md) pushed forward along $`\mathbb{Z}_\ell \to \Lambda`$. The *Tate twist* $`\mathrm{tateTwist}(\ell, E, \Lambda, e)`$ is the rank-one matrix representation
```math
\mathrm{Gal}(\Omega/E) \longrightarrow M_1(\Lambda), \qquad g \longmapsto \bigl(\chi_\ell(g)^{-e}\bigr),
```
obtained by viewing the character $`(\chi_\ell^{-1})^e`$ as $`1 \times 1`$ scalar matrices over $`\Lambda`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/SelmerDefs.lean#L87-L87)

```lean
def tateTwist := (Matrix.scalar Unit).1.comp (cycInv ℓ E Λ ^ e)
```
