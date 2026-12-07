---
type: definition
title: "Sign frame for a complex matrix"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SignFrame"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "117-117"
  statement_hash: "a6e614da9f61"
  proof_hash: "a6e614da9f61"
---

## Statement

Let $`n`$ be a finite index set, let $`J`$ be a complex matrix indexed by $`n\times n`$, and let $`\varepsilon\colon n\to\mathbb Z^\times`$ assign an integer unit (either $`+1`$ or $`-1`$) to each index. A sign frame for $`(J,\varepsilon)`$, denoted $`p`$, is an invertible complex matrix $`p\in\mathrm{GL}_n(\mathbb C)`$ for which it is required that

```math
p^*Jp=J_\varepsilon=\mathrm{diag}\bigl((\varepsilon_i)_{i\in n}\bigr).
```

Here $`p^*`$ is the conjugate transpose of the underlying matrix of $`p`$. The diagonal matrix of signs $`J_\varepsilon`$ on the right has the complex image of $`\varepsilon_i`$ in entry $`(i,i)`$ and zero in every off-diagonal entry.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L117-L117)

```lean
/-- A frame for the complex matrix J with signs ε: an invertible matrix p with pᴴJp = diag(ε). -/
class SignFrame (J ε : outParam _) where (p : GL n ℂ) (gram_eq : p.1ᴴ * J * p.1 = signMatrix ε)
```
