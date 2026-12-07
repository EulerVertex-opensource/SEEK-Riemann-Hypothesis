---
type: definition
title: "Radical element associated with two matrices"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Reduction.radicalElem"
  module: "Lib.Adelic.CuspForms.CuspStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/CuspStep.lean"
  lines: "19-19"
  statement_hash: "e2abb6e2c3a7"
  proof_hash: "182e843a88b4"
---

## Statement

Let $`n`$ be a finite index set and $`R`$ a commutative ring with involution $`r\mapsto r^\ast`$. For any two $`n\times n`$ matrices $`J'`$ and $`T`$ over $`R`$, we write $`\mathcal R_{J'}(T)`$ for the radical element, the $`n\times n`$ matrix

```math
\mathcal R_{J'}(T)=I_n+2\bigl((T-T^{\mathrm H}-T^{\mathrm H}J'T)J'\bigr).
```

Here $`I_n`$ is the identity matrix, $`(T^{\mathrm H})_{ij}=(T_{ji})^\ast`$, and multiplication by $`2=1_R+1_R`$ doubles each entry. All products between matrices are ordinary matrix products.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/CuspStep.lean#L19-L19)

```lean
/-- For n × n matrices J, T over a commutative ring with involution, the matrix 1 + 2(T − Tᴴ −
TᴴJT)J. -/
noncomputable def radicalElem := 1 + 2 * ((T - Tᴴ - Tᴴ * J' * T) * J')
```
