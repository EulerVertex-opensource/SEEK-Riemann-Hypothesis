---
type: lemma
title: "Matrix of the Inverse in the Adelic Unitary Group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_std_form_2, grh_to_unitary, grh_g_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.mat_inv"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "38-38"
  statement_hash: "65697d041f75"
  proof_hash: "a7a33584bd7c"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times`$ be a family of signs. Write $`\mathbb A_E=(\prod_{v\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for the adelic ring, with complex conjugation on the infinite factors and the involution induced by CM conjugation on the finite adeles. For a matrix over a ring with involution, let $`M^*`$ denote its conjugate transpose and write $`U(B)=\{M\in\mathrm{GL}_n\mid M^*BM=B\}`$ over the ring of $`B`$. Set $`D=\mathrm{diag}(s_i)_{i\in n}`$ over $`\mathbb C`$. Let $`J_{s,\mathbb A}`$ be the [standard form](../definitions/grh_std_form_2.md), the adelic matrix with component $`D`$ at every infinite place and component $`I_n`$ over the finite adeles. Let $`G(E,s)=(\prod_{v\mid\infty}U(D))\times U(I_n)`$, where the last factor is over $`\mathbb A_{E,f}`$, and [identify](../definitions/grh_to_unitary.md) $`G(E,s)`$ with $`U(J_{s,\mathbb A})`$. For $`g\in G(E,s)`$, write $`g`$ also for its assembled [adelic matrix](../definitions/grh_g_mat.md). Then, in the ring of $`n\times n`$ matrices over $`\mathbb A_E`$, the adelic matrix of the group inverse $`g^{-1}`$ is
```math
g^{-1}=J_{s,\mathbb A}\,g^*J_{s,\mathbb A}.
```

## Proof

The identification of $`G(E,s)`$ with $`U(J_{s,\mathbb A})`$ is a group isomorphism, so the matrix of $`g^{-1}`$ is the inverse of the matrix of $`g`$. Since $`s_i^2=1`$, we have $`J_{s,\mathbb A}^2=I_n`$, and the unitarity relation $`g^*J_{s,\mathbb A}g=J_{s,\mathbb A}`$ then gives $`g^{-1}=J_{s,\mathbb A}\,g^*J_{s,\mathbb A}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L38-L38)

```lean
lemma G.mat_inv : g⁻¹.mat = stdForm E s * g.matᴴ * stdForm E s := U.coe_inv (by simp) g.toUnitary
```
