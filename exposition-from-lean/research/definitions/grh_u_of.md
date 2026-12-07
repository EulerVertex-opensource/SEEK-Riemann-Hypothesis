---
type: definition
title: "Constructing an element of the unitary group of a matrix"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "U.of"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "219-220"
  statement_hash: "562ece8fde14"
  proof_hash: "e579b9dbe0eb"
---

## Statement

Let $`n`$ be a finite index set and let $`R`$ be a commutative ring with involution $`r\mapsto r^*`$. Fix a matrix $`J\in\mathrm{Mat}_{n\times n}(R)`$ and assume that $`J`$ is a unit in the matrix ring. Given a matrix $`M\in\mathrm{Mat}_{n\times n}(R)`$ satisfying $`M^{\mathrm H}JM=J`$, where $`(M^{\mathrm H})_{ij}=(M_{ji})^*`$, the matrix $`M`$ defines an element of

```math
U(J)=\{g\in\mathrm{GL}_n(R)\mid g^{\mathrm H}Jg=J\}
```

with underlying matrix $`M`$, again denoted $`M`$. It is constructed as follows.

Its underlying element of $`\mathrm{GL}_n(R)`$ is the matrix-ring unit with underlying matrix $`M`$. The equality $`M^{\mathrm H}JM=J`$ makes $`(M^{\mathrm H}J)M`$ a unit, so its right factor $`M`$ is a unit. Its inverse matrix is $`J^{-1}M^{\mathrm H}J`$, since multiplication on the right by $`M`$ gives $`I_n`$ and $`M`$ is invertible. The given equality $`M^{\mathrm H}JM=J`$ certifies that this unit satisfies the defining equation of $`U(J)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L219-L220)

```lean
/-- For invertible J and a matrix M with MᴴJM = J, the element of U(J) with matrix M. -/
@[simps! coe_val] def of (hJ : IsUnit J) M (h : Mᴴ * J * M = J) : U J :=
  ⟨(isUnit_of_mul_isUnit_right (h ▸ hJ)).unit, h⟩
```
