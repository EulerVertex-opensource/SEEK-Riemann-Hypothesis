---
type: lemma
title: "Adelic formula for the inverse Gram matrix"
status: draft
source:
  kind: note
depends_on: [grh_map_j_inv_mul_map_j]
uses_definitions: [grh_to_adele_2, grh_std_form_2, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.map_J_inv"
  module: "Lib.Adelic.Unitary.SpaceGram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceGram.lean"
  lines: "42-43"
  statement_hash: "ec2200867346"
  proof_hash: "73c70fd08ce0"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, and let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal embedding](../definitions/grh_to_adele_2.md) given by $`\Phi_w`$ at infinity and the canonical map into the finite adeles. Write $`\iota_*`$ for entrywise application of $`\iota`$ to matrices. Let $`J_{s,\mathbb A}`$ be the [standard form](../definitions/grh_std_form_2.md), the diagonal adelic matrix with diagonal entries $`s(i)`$ at each infinite place and $`1`$ in the finite adelic component. Write $`H`$ for conjugate transpose with respect to the adelic involution.

For every [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ over $`E`$ with index set $`n`$ and signs $`s`$, write $`J=J_V\in M_n(E)`$ for its matrix and $`X=x_V\in\mathrm{GL}_n(\mathbb A_E)`$ for its point. The defining Gram identity of $`V`$ is $`X^H\iota_*(J)X=J_{s,\mathbb A}`$. Then

```math
\iota_*(J^{-1})=XJ_{s,\mathbb A}X^H.
```

Here $`J^{-1}`$ is the matrix inverse over $`E`$, with the convention that it is zero when $`J`$ is singular.

## Proof

Taking determinants in the Gram identity shows that $`\det J\ne0`$, so $`J`$ is invertible and $`\iota_*(J^{-1})=\iota_*(J)^{-1}`$. Inverting $`\iota_*(J)=(X^{-1})^HJ_{s,\mathbb A}X^{-1}`$ gives $`XJ_{s,\mathbb A}^{-1}X^H=XJ_{s,\mathbb A}X^H`$, because $`J_{s,\mathbb A}^2=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceGram.lean#L42-L43)

```lean
lemma Space.map_J_inv : V.J⁻¹.map toAdele = V.x * stdForm E s * V.x.1ᴴ := left_inv_eq_right_inv
    V.map_J_inv_mul_map_J (by simp [← mul_assoc, mul_eq_one_comm, gram_point])
```
