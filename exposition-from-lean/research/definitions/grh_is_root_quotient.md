---
type: definition
title: "Root Quotient Relation for a Unitary Matrix"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsRootQuotient"
  module: "Lib.GaloisRep.BaseChange.OrbitClassSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/OrbitClassSum.lean"
  lines: "25-25"
  statement_hash: "8680ba1e3d39"
  proof_hash: "a0b5589a0232"
---

## Statement

Let $`R`$ be a commutative ring with involution $`r\mapsto r^*`$, and let $`n`$ be a finite index set. Let $`\gamma\in U(I_n)`$, where $`U(I_n)=\{G\in\mathrm{GL}_n(R):G^{\mathrm H}I_nG=I_n\}`$ and $`(G^{\mathrm H})_{ij}=(G_{ji})^*`$. Write $`G`$ for the underlying matrix of $`\gamma`$. Given $`z\in R[X]`$ and any $`a\in\mathrm{Mat}_{n\times n}(R)`$, we say that $`a`$ is a root quotient of $`z`$ at $`\gamma`$ exactly when

```math
a\,z(G)^{\mathrm H}=z(G).
```

Here $`z(G)`$ is polynomial evaluation in the matrix algebra, with each coefficient $`c\in R`$ acting as the scalar matrix $`cI_n`$. The defining equality applies whether or not $`z(G)`$ is invertible.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/OrbitClassSum.lean#L25-L25)

```lean
/-- The relation a·z(γ)* = z(γ) between a matrix a, a polynomial z and a unitary γ; when z(γ) is
invertible it says a = z(γ)/z(γ)*. -/
abbrev IsRootQuotient a := a * (z.aeval γ.1.1)ᴴ = z.aeval ↑γ
```
