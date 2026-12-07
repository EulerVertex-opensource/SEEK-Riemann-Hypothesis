---
type: lemma
title: "The matrix inverse of a maximal compact subgroup element is its conjugate transpose"
status: draft
source:
  kind: note
  location: "Appendix A, item A.18 of the paper"
depends_on: [grh_u_one_mem_unitary_group]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "maxCompactU.coe_inv"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "150-151"
---

## Statement

Let $`n`$ be a finite index type and let $`\varepsilon:n\to\mathbb Z^\times`$. Put $`J=\mathrm{diag}(\varepsilon(i))_{i\in n}`$, viewing the integer units as complex numbers. For every $`k\in K_\varepsilon=U(I)\cap U(J)`$, where $`K_\varepsilon`$ is viewed as a subgroup of $`U(J)`$, let $`K\in\mathrm{Mat}_{n\times n}(\mathbb C)`$ be its underlying matrix. Then

```math
K^{-1}=K^{H},
```

where $`K^{H}`$ is the conjugate transpose and $`K^{-1}`$ denotes the matrix inverse.

## Proof

By the definition of $`K_\varepsilon`$, the underlying element of $`k`$ belongs to $`U(I)`$. This is the membership condition defining the subgroup. Applying the result “[membership in the complex unitary group for the identity form](grh_u_one_mem_unitary_group.md)” to this element shows that $`K`$ belongs to the group of complex unitary matrices indexed by $`n`$. This is the submonoid of unitary elements in the monoid of complex matrices indexed by $`n`$, whose membership conditions are

```math
K^{H}K=I\qquad\text{and}\qquad KK^{H}=I.
```

Here the star operation on complex matrices is conjugate transpose. In particular, $`K^{H}`$ is a left inverse of $`K`$. The result that a left inverse of a square matrix equals its inverse, applied with $`A=K`$ and $`B=K^{H}`$ to the first identity, yields $`K^{-1}=K^{H}`$, as asserted. No nonemptiness assumption on the finite index type is needed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L150-L151)

```lean
lemma maxCompactU.coe_inv (k : maxCompactU ε) : k.1.1.1⁻¹ = kᴴ :=
  inv_eq_left_inv (U_one_mem_unitaryGroup ⟨_, k.2⟩).1
```
