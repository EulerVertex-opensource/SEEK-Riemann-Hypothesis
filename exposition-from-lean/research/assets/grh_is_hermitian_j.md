---
type: lemma
title: "The matrix of a space with an adelic Gram point is Hermitian"
status: draft
source:
  kind: note
depends_on: [grh_map_j]
uses_definitions: [grh_to_adele_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.isHermitian_J"
  module: "Lib.Adelic.Unitary.SpaceGram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceGram.lean"
  lines: "46-47"
  statement_hash: "723763190264"
  proof_hash: "ce0a93c14ff2"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$, with a chosen complex embedding $`\Phi_w`$ inducing $`w`$. Let $`I`$ be a finite index set and let $`s\colon I\to\mathbb Z^\times`$. Write $`\mathbb A_E`$ for the adele ring and $`\iota\colon E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) defined using the chosen embeddings at infinity. Let $`J_{s,\mathbb A}`$ be the [standard form](../definitions/grh_std_form_2.md), the adelic matrix with component $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite adeles. For every $`V=(J,x)`$ with $`J\in M_I(E)`$ and $`x\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying $`x^*\iota(J)x=J_{s,\mathbb A}`$, the matrix $`J`$ is Hermitian. Here $`\iota`$ acts entrywise on matrices, and $`*`$ denotes conjugate transpose for the respective ring involution, given on $`E`$ by CM conjugation.

## Proof

The Gram identity gives $`\iota(J)=(x^{-1})^*J_{s,\mathbb A}\,x^{-1}`$, which is Hermitian because $`J_{s,\mathbb A}`$ is. Since $`\iota`$ commutes with conjugate transpose, $`\iota(J^*)=\iota(J)^*=\iota(J)`$, and injectivity of $`\iota`$ gives $`J^*=J`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceGram.lean#L46-L47)

```lean
/-- The matrix J over E of a space (J, x) is hermitian: Jᴴ = J. -/
lemma Space.isHermitian_J : V.J.IsHermitian := map_injective toAdele.injective (by
  simp [← conjTranspose_map_toAdele, map_J, mul_assoc])
```
