---
type: lemma
title: "The unitary level-one subgroup consists of integral invertible matrices"
status: draft
source:
  kind: note
  location: "Appendix A, item A.52 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "unitaryLevel_one"
  module: "Lib.General.LinearAlgebra.ColumnLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ColumnLattices.lean"
  lines: "81-81"
---

## Statement

Let $`A`$ be a commutative ring equipped with a star-ring structure, let $`R\subseteq A`$ be a unital subring, let $`n`$ be a finite index type, and let $`J\in\mathrm{Mat}_{n\times n}(A)`$. Write $`U(J)\leq\mathrm{GL}_n(A)`$ for the unitary subgroup associated with this matrix, and set

```math
H=\mathrm{im}\bigl(\mathrm{GL}_n(R)\longrightarrow\mathrm{GL}_n(A)\bigr),
```

where the map is induced entrywise by the inclusion $`R\hookrightarrow A`$. Then, as subgroups of $`U(J)`$,

```math
{\Gamma_{\bullet}}_R(1,J)=\{k\in U(J):\iota(k)\in H\},
```

where $`\iota:U(J)\hookrightarrow\mathrm{GL}_n(A)`$ is the inclusion and $`1`$ is the identity unit of $`A`$. The subgroup on the right is the restriction of the integral general linear subgroup to the unitary subgroup. No star-stability assumption on $`R`$ or additional condition on $`J`$ is imposed.

## Proof

Fix $`k\in U(J)`$ and write $`K`$ for its underlying matrix. The definition of the principal congruence subgroup of $`U(J)`$ at level one relative to $`R`$ gives

```math
k\in{\Gamma_{\bullet}}_R(1,J)
\quad\Longleftrightarrow\quad
\iota(k)\in H\ \text{and}\ \forall i,j\in n,\ (K-I)_{ij}\in R.
```

Indeed, the inverse of the identity unit is the identity, so its scalar action on $`K-I`$ leaves that matrix unchanged. The integrality condition means entrywise membership in $`R`$.

Suppose $`\iota(k)\in H`$. By the definition of the integral general linear subgroup as the range of the entrywise inclusion on general linear groups, there is an invertible matrix over $`R`$ whose entrywise image in $`A`$ is $`K`$. Thus $`K_{ij}\in R`$ for every $`i,j`$. Each entry of $`I`$ is either $`0`$ or $`1`$, both of which belong to the unital subring $`R`$. Closure of $`R`$ under subtraction therefore gives $`(K-I)_{ij}\in R`$ for every $`i,j`$. Consequently, the second condition in the displayed equivalence follows from the first, and

```math
k\in{\Gamma_{\bullet}}_R(1,J)\quad\Longleftrightarrow\quad\iota(k)\in H.
```

By the definition of subgroup restriction, the subgroup $`(H\cap\cdot)(U(J))`$ is the inverse image of $`H`$ under $`\iota`$, so its membership condition is precisely the right-hand side. The two subgroups have identical members and hence are equal. This argument also applies when $`n`$ is empty, since the entrywise conditions are then vacuous.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ColumnLattices.lean#L81-L81)

```lean
lemma unitaryLevel_one : unitaryLevel R 1 J = (intGL n R).subgroupOf _ := by aesop
```
