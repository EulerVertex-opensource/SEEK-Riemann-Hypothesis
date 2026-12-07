---
type: lemma
title: "Adelic vector coordinates under a unitary change of point"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_move, grh_vec_at_point, grh_cm_type_2, grh_to_adele_2, grh_std_form_2, grh_space_2, grh_g_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.move_vecAtPoint"
  module: "Lib.Adelic.Reduction.FirstMinimum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/FirstMinimum.lean"
  lines: "24-25"
  statement_hash: "0917a7058570"
  proof_hash: "5bf0c6ae1abf"
---

## Statement

Let $`E`$ be a CM number field with a [CM type structure](../definitions/grh_cm_type_2.md), a chosen complex embedding inducing each infinite place $`w`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for its adele ring and $`\iota:E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) given by those choices at infinity and by the canonical embedding at the finite adeles. Let $`n`$ be a finite index set and let $`s:n\to\mathbb Z^\times`$ be a sign function. Write $`J_{s,\mathbb A}`$ for the [standard form](../definitions/grh_std_form_2.md), the adelic matrix with component $`\mathrm{diag}(s)`$ at each infinite place and identity finite component. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md): an $`n\times n`$ matrix $`J`$ over $`E`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x^*\iota(J)x=J_{s,\mathbb A}`$, where $`\iota`$ acts entrywise and $`*`$ denotes conjugate transpose.

Let $`G(E,s)`$ be the product of the complex unitary group of $`\mathrm{diag}(s)`$ at each infinite place and the unitary group of the identity over $`\mathbb A_{E,f}`$. Here the unitary group of a matrix $`H`$ consists of the invertible matrices $`a`$ satisfying $`a^*Ha=H`$. For $`g\in G(E,s)`$, write again $`g`$ for its [underlying adelic matrix](../definitions/grh_g_mat.md), and let $`V\cdot g=(J,xg)`$ be the [translate](../definitions/grh_space_move.md) of $`V`$ by $`g`$. The [adelic coordinates](../definitions/grh_vec_at_point.md) of $`\xi`$ at $`V`$ are $`x_V^{-1}\xi=x^{-1}\iota(\xi)`$, with $`\iota`$ applied coordinatewise. Then for every $`g\in G(E,s)`$ and every $`\xi\in E^n`$, the following equality holds in $`\mathbb A_E^n`$.

```math
x_{V\cdot g}^{-1}\xi=g^{-1}\,(x_V^{-1}\xi).
```

## Proof

The point of $`V\cdot g`$ is $`xg`$, and the matrix of $`g^{-1}`$ is the inverse of the matrix of $`g`$, so $`x_{V\cdot g}^{-1}\xi=(xg)^{-1}\iota(\xi)=g^{-1}\bigl(x^{-1}\iota(\xi)\bigr)=g^{-1}(x_V^{-1}\xi)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/FirstMinimum.lean#L24-L25)

```lean
lemma move_vecAtPoint g ξ : (V.move g).vecAtPoint ξ = g⁻¹.mat *ᵥ V.vecAtPoint ξ :=
  (mulVec_mulVec ..).symm
```
