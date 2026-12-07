---
type: definition
title: "Block-diagonal homomorphism of unitary groups"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "U.sum"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "127-128"
---

## Statement

Let $`R`$ be a commutative star-ring, let $`m`$ and $`n`$ be finite index sets, and let $`J \in M_m(R)`$, $`J' \in M_n(R)`$, and $`J'' \in M_{m \oplus n}(R)`$ satisfy $`\mathrm{diag}(J, J') = J''`$. For any finite index set $`I`$ and any square matrix $`K \in M_I(R)`$, write $`U(K) = \{a \in \mathrm{GL}_I(R) \mid a^\dagger K a = K\}`$, where $`\mathrm{GL}_I(R)`$ is the group of invertible matrices indexed by $`I`$ and $`a^\dagger`$ is the conjugate transpose of $`a`$. The block-diagonal homomorphism from $`U(J) \times U(J')`$ to $`U(J'')`$ sends $`(g, h)`$ to the block-diagonal matrix $`\mathrm{diag}(g, h)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L127-L128)

```lean
def U.sum {J : Matrix m m R} {J' J''} (h : fromBlocks J 0 0 J' = J'') : U J × U (n := n) J' →* U
    J'' := (blockGL.comp ((U J).subtype.prodMap (U J').subtype)).codRestrict _ (by aesop)
```
