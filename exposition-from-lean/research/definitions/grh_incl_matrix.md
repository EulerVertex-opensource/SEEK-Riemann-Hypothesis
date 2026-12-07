---
type: definition
title: "Matrix associated with a map of index types"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "inclMatrix"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "114-114"
  statement_hash: "d1344af1fb12"
  proof_hash: "b9b036d4f7a6"
---

## Statement

For arbitrary types $`m,n`$, a type $`R`$ equipped with distinguished elements $`0_R`$ and $`1_R`$, and a map $`u:m\to n`$, define $`\mathrm{incl\,matrix}_R(u)`$ as the matrix with rows indexed by $`n`$ and columns indexed by $`m`$ whose $`(i,j)`$ entry is defined to be $`1_R`$ when $`i=u(j)`$ and $`0_R`$ otherwise.
```math
\mathrm{incl\,matrix}_R(u):n\to m\to R,\qquad
\bigl(\mathrm{incl\,matrix}_R(u)\bigr)_{i,j}
=\begin{cases}
1_R,& i=u(j),\\
0_R,& i\ne u(j),
\end{cases}
\qquad(i\in n,\ j\in m).
```
The index types need not be finite, $`u`$ need not be injective, and no algebraic laws or condition $`0_R\ne1_R`$ are imposed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L114-L114)

```lean
def inclMatrix R [Zero R] [One R] (u : m → n) := (1 : Matrix n n R).submatrix id u
```
