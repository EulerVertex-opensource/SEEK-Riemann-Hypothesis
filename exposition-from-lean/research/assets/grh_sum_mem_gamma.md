---
type: lemma
title: "Membership in the rational subgroup of a block-diagonal sum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_sum, grh_space_gamma, grh_g_mat, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.sum_mem_Γ"
  module: "Lib.Adelic.Unitary.SpaceBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceBasic.lean"
  lines: "76-76"
  statement_hash: "ea7981d0cd86"
  proof_hash: "1bb665f1087d"
---

## Statement

Let $`n`$ and $`m`$ be finite index sets, and let $`s\colon n\to\mathbb Z^\times`$ and $`t\colon m\to\mathbb Z^\times`$ be sign functions. Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for its adelic and finite adelic rings, and let $`\iota\colon E\to\mathbb A_E`$ be the diagonal map given by the chosen embeddings at infinity and the canonical map at the finite adeles.

For a matrix $`J`$ over a ring $`R`$ with involution, write $`U(J;R)`$ for the group of invertible matrices $`a`$ satisfying $`a^*Ja=J`$, where $`*`$ denotes conjugate transpose for the given involution. For a sign function $`r`$ on a finite index set $`I`$, let $`G(E,r)`$ be the product of one copy of $`U(\mathrm{diag}(r);\mathbb C)`$ for each infinite place of $`E`$ and the group $`U(1_I;\mathbb A_{E,f})`$, with $`1_I`$ the identity matrix. Identify an element of $`G(E,r)`$ with its assembled [adelic matrix](../definitions/grh_g_mat.md). A [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`X=(J_X,x_X)`$ of signs $`r`$ consists of an $`I`$-by-$`I`$ matrix over $`E`$ and an $`x_X\in\mathrm{GL}_I(\mathbb A_E)`$ such that $`x_X^*\iota(J_X)x_X`$ equals $`\mathrm{diag}(r)`$ at each infinite place and $`1_I`$ at the finite adeles. Here $`\iota`$ acts entrywise on matrices. Let $`\Gamma_X`$ be the [image of the rational unitary group](../definitions/grh_space_gamma.md), the subgroup of $`G(E,r)`$ formed by the matrices $`x_X^{-1}\iota(a)x_X`$ for $`a\in U(J_X;E)`$.

Let $`V`$ be a space on $`n`$ of signs $`s`$ and $`W`$ a space on $`m`$ of signs $`t`$. Write $`V\oplus W`$ for the [direct sum](../definitions/grh_space_sum.md), the space on the disjoint union $`n\sqcup m`$ with concatenated signs, block-diagonal matrix $`\mathrm{diag}(J_V,J_W)`$ and block-diagonal point $`\mathrm{diag}(x_V,x_W)`$. For every $`(g_1,g_2)\in G(E,s)\times G(E,t)`$, one has

```math
\mathrm{diag}(g_1,g_2)\in\Gamma_{V\oplus W}
\quad\Longleftrightarrow\quad
g_1\in\Gamma_V\ \text{and}\ g_2\in\Gamma_W,
```

where $`\mathrm{diag}(g_1,g_2)`$ denotes the block-diagonal element of the adelic unitary group for the concatenated signs.

## Proof

By the entrywise rationality criterion, $`h\in\Gamma_X`$ exactly when every entry of $`x_Xhx_X^{-1}`$ lies in $`\iota(E)`$. Conjugating $`\mathrm{diag}(g_1,g_2)`$ by the block-diagonal point $`\mathrm{diag}(x_V,x_W)`$ gives $`\mathrm{diag}(x_Vg_1x_V^{-1},x_Wg_2x_W^{-1})`$, whose entries all lie in $`\iota(E)`$ exactly when those of both diagonal blocks do.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceBasic.lean#L76-L76)

```lean
lemma sum_mem_Γ {g} : G.sum g ∈ (V.sum W).Γ ↔ g.1 ∈ V.Γ ∧ g.2 ∈ W.Γ := by simp
```
