---
type: lemma
title: "The rational embedding preserves block diagonal sums"
status: draft
source:
  kind: note
depends_on: [grh_mat_rat_embed]
uses_definitions: [grh_space_sum, grh_rat_embed, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.sum_ratEmbed"
  module: "Lib.Adelic.Unitary.SpaceBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceBasic.lean"
  lines: "70-71"
  statement_hash: "5308148e4823"
  proof_hash: "dfe6dbc8f019"
---

## Statement

Let $`n`$ and $`m`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`t\colon m\to\mathbb Z^\times`$. Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`\iota\colon E\to\mathbb A_E`$ for the diagonal map given by those embeddings at infinity and the canonical map to the finite adeles. For a matrix $`J`$ over a ring with involution $`R`$, write $`U_R(J)`$ for the group of invertible matrices $`g`$ satisfying $`g^*Jg=J`$, where $`g^*`$ is the conjugate transpose.

Let $`V=(J_V,x_V)`$ and $`W=(J_W,x_W)`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) with signs $`s`$ and $`t`$, respectively. Thus $`J_V`$ is an $`n\times n`$ matrix over $`E`$, $`x_V`$ is invertible over $`\mathbb A_E`$, and $`x_V^*\iota(J_V)x_V`$ is the standard adelic form with matrix $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite adeles. The data for $`W`$ satisfy the corresponding conditions on $`m`$ with signs $`t`$. Here $`\iota`$ acts entrywise on matrices. Write $`V\oplus W`$ for the [direct sum](../definitions/grh_space_sum.md), the space on the disjoint union $`n\sqcup m`$ with concatenated signs $`s\sqcup t`$ and with form and point given by the block diagonal sums of the respective forms and points. For a space $`X`$ and $`\gamma\in U_E(J_X)`$, write $`x_X^{-1}\gamma x_X`$ for the image of $`\gamma`$ under the [rational unitary homomorphism](../definitions/grh_rat_embed.md) of $`X`$.

For every pair $`(\gamma_1,\gamma_2)\in U_E(J_V)\times U_E(J_W)`$, the following equality holds in $`G(E,s\sqcup t)`$, the product of the complex unitary groups for the signs $`s\sqcup t`$ at the infinite places and the finite adelic unitary group for the identity form.

```math
x_{V\oplus W}^{-1}\mathrm{diag}(\gamma_1,\gamma_2)\,x_{V\oplus W}
=\mathrm{diag}\bigl(x_V^{-1}\gamma_1x_V,\;x_W^{-1}\gamma_2x_W\bigr).
```

Here $`\mathrm{diag}(\gamma_1,\gamma_2)`$ on the left is the image under the block-diagonal homomorphism of unitary groups, and $`\mathrm{diag}`$ on the right is the block diagonal sum in the adelic unitary groups.

## Proof

Elements of $`G(E,s\sqcup t)`$ are determined by their matrices. The matrix of the left side is $`\mathrm{diag}(x_V,x_W)^{-1}\mathrm{diag}(\iota(\gamma_1),\iota(\gamma_2))\mathrm{diag}(x_V,x_W)=\mathrm{diag}\bigl(x_V^{-1}\iota(\gamma_1)x_V,\,x_W^{-1}\iota(\gamma_2)x_W\bigr)`$, which is the matrix of the right side.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceBasic.lean#L70-L71)

```lean
lemma sum_ratEmbed γ : (V.sum W).ratEmbed (U.sum rfl γ) = G.sum (V.ratEmbed γ.1, W.ratEmbed γ.2) :=
  G.ext_mat (by erw [mat_ratEmbed]; simp)
```
