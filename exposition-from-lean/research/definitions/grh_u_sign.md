---
type: definition
title: "Indefinite unitary group of a sign vector over the complex numbers"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "USign"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "193-193"
  statement_hash: "199d1410e697"
  proof_hash: "351caf636da1"
---

## Statement

**Description.** For a finite index set $`n`$ and a sign vector $`\varepsilon`$, $`U(J_\varepsilon)`$ is the subgroup of $`\mathrm{GL}_n(\mathbb{C})`$ preserving the diagonal sign form $`J_\varepsilon`$ under the conjugate-transpose pairing.

**Definition.** Let $`n`$ be a finite index set and let $`\varepsilon : n \to \mathbb{Z}^\times`$, where $`\mathbb{Z}^\times=\{\pm1\}`$. Define $`J_\varepsilon := \mathrm{diag}(\varepsilon)\in M_n(\mathbb{C})`$ by

```math
(J_\varepsilon)_{ij}=\begin{cases}\varepsilon_i & i=j,\\ 0 & i\ne j,\end{cases}
```

with each $`\varepsilon_i\in\{\pm1\}`$ viewed as an element of $`\mathbb{C}`$. For a matrix $`J \in M_n(R)`$ over a commutative ring $`R`$ with involution $`\star`$, $`U(J)`$ is the subgroup of $`\mathrm{GL}_n(R)`$ given by

```math
U(J)=\{g\in \mathrm{GL}_n(R)\mid g^{H}\,J\,g=J\},
```

where $`g^H`$ is the conjugate transpose $`(g^H)_{ij}=\star(g_{ji})`$. For $`J_\varepsilon`$, take $`R=\mathbb{C}`$ with complex conjugation as the involution, so $`g^H=\overline{g}^{\,T}`$. Then

```math
U(J_\varepsilon)=\{g\in \mathrm{GL}_n(\mathbb{C})\mid g^H J_\varepsilon g=J_\varepsilon\}.
```

This is a $`\mathrm{U}(p,q)`$-type group, where $`p`$ and $`q`$ are the numbers of indices with $`\varepsilon_i=1`$ and $`\varepsilon_i=-1`$, respectively.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L193-L193)

```lean
abbrev USign := U (signMatrix ε)
```
