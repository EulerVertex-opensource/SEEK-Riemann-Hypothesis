---
type: definition
title: "Hermitian invertible matrix over a commutative star ring"
status: draft
source:
  kind: note
  location: "Appendix A, item A.53 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "IsHermUnit"
  module: "Lib.General.LinearAlgebra.AdelicRingDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/AdelicRingDefs.lean"
  lines: "112-112"
---

## Statement

The assertion that $`J`$ is a Hermitian unit packages the facts that a square matrix $`J`$ over a commutative star ring is hermitian and is invertible in the matrix ring.

**Scope and conventions.** Let $`A`$ be a commutative ring with a star-ring structure (an involution $`a \mapsto \bar a`$), let $`n`$ be a finite index set, and let $`J \in M_n(A)`$ be an $`n\times n`$ matrix, with conjugate transpose $`J^{\mathsf H}_{ij} = \overline{J_{ji}}`$.

**Definition.** The definition has two conditions:

- $`J^{\mathsf H} = J`$
- $`J`$ is a unit in $`M_n(A)`$

$`J`$ is a Hermitian unit exactly when both conditions below hold:

```math
J^{\mathsf H} = J \quad\text{and}\quad J \in M_n(A)^{\times}.
```

Equivalently:

```math
\forall i,j\in n,\ \overline{J_{ji}} = J_{ij}, \qquad \exists K\in M_n(A),\ JK = KJ = 1.
```

Here $`\mathrm{is\,unit}(J)`$ means that $`J`$ lies in the image of the unit group $`M_n(A)^{\times} \hookrightarrow M_n(A)`$ (equivalently, $`J`$ has a two-sided inverse in $`M_n(A)`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/AdelicRingDefs.lean#L112-L112)

```lean
class IsHermUnit (J : Matrix n n A) where (conjTranspose_eq : Jᴴ = J) (isUnit : IsUnit J)
```
