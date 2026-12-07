---
type: lemma
title: "Inverse formula for a matrix preserving a diagonal sign form"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_u_sign]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "U.inv_mat"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "147-148"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon : n \to \mathbb{Z}^\times`$ be a sign tuple with diagonal sign matrix $`J_\varepsilon = \mathrm{diag}(\varepsilon)`$, and let $`g \in \mathrm{USign}(\varepsilon)`$ be an element of the [indefinite unitary group](../definitions/grh_u_sign.md) preserving $`J_\varepsilon`$. Then the matrix inverse of $`g`$ is given by

```math
g^{-1} = J_\varepsilon g^* J_\varepsilon.
```

## Proof

Since $`J_\varepsilon`$ is a Hermitian involution ($`J_\varepsilon^2 = I`$), the defining relation $`g^* J_\varepsilon g = J_\varepsilon`$ of $`\mathrm{USign}(\varepsilon)`$ yields $`(J_\varepsilon g^* J_\varepsilon) g = J_\varepsilon^2 = I`$, so $`g^{-1} = J_\varepsilon g^* J_\varepsilon`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L147-L148)

```lean
lemma U.inv_mat : g.1.1⁻¹ =
  signMatrix ε * gᴴ * signMatrix ε := by simp [← coe_inv IsHermInvolution.mul_self]
```
