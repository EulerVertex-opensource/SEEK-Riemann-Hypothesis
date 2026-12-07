---
type: definition
title: "The column congruence subgroup at stage $j$"
status: draft
depends_on: [grh_chosen_level, grh_data_x, grh_congruence_gl, grh_data_pi]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.columnLevel"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "42-43"
  statement_hash: "daddada9a5f0"
  proof_hash: "592690a1b1f4"
---

## Statement

Let $`P`$ be a parameter record, let $`D\in\mathrm{Data}(P)`$ be admissible data, and let $`j\in\mathbb N`$. Write $`E`$ for the CM field attached to $`D`$, $`A=\mathbb A_{E,f}`$ for its ring of finite adeles, and $`\widehat{\mathcal O}_E\subseteq A`$ for the subring of adeles integral at every finite place. The matrix index set is $`X_j=\mathrm{Fin}(\max\{n_j-1,0\})\sqcup\{e\}`$, where $`n_j`$ is the rank of $`D`$ at stage $`j`$, $`\mathrm{Fin}(q)=\{i\in\mathbb N:i< q\}`$, and $`e`$ is the distinguished last index. The ambient group is $`G_f(E,X_j)=\{g\in\mathrm{GL}_{X_j}(A)\mid g^*g=I\}`$, with $`g^*`$ the conjugate transpose for the adelic CM involution.

Let $`K_{\mathrm{chosen}}`$ be the [congruence subgroup at the chosen finite places](grh_chosen_level.md) on $`X_j`$. It consists of elements of the base subgroup $`K_f(E,X_j)`$ whose reductions are the identity over the residue field at every chosen place. For each $`i\in\{0,1\}`$, the chosen places in the $`i`$-th family are the finite places whose prime ideals contain both the level prime $`g_i`$ of $`D`$ and the image in $`\mathcal O_E`$ of the complex conjugate $`\overline{\pi_G}`$ of the level element $`\pi_G\in\mathcal O_K`$ of $`D`$. Let $`\widetilde\pi\in A`$ be the image of the [algebraic integer](grh_data_pi.md) $`\pi\in\mathcal O_E`$ chosen in the data construction so that $`\pi\overline\pi=N`$, where $`N`$ is the chosen prime level of $`D`$.

We write $`K^{\mathrm{col}}_j`$ for the column level at stage $`j`$: the subgroup of $`G_f(E,X_j)`$ with carrier

```math
\bigl\{g\in K_{\mathrm{chosen}}\mid g\in\mathrm{GL}_{X_j}(\widehat{\mathcal O}_E),\quad g_{e,a}-\delta_{e,a}\in\widehat{\mathcal O}_E\,\widetilde\pi\text{ for every }a\in X_j\bigr\}.
```

Here $`\mathrm{GL}_{X_j}(\widehat{\mathcal O}_E)`$ is viewed inside $`\mathrm{GL}_{X_j}(A)`$, so both $`g`$ and $`g^{-1}`$ have integral entries. The congruence means that the last row is zero modulo $`\widetilde\pi`$ at every index other than $`e`$ and is one modulo $`\widetilde\pi`$ at $`e`$. The subgroup inherits its identity, multiplication, and inverses from $`G_f(E,X_j)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L42-L43)

```lean
/-- The level of stage j: elements of the principal level π̄₀π̄₁ on X_j whose last row is
congruent to (0, …, 0, 1) modulo π. -/
def columnLevel :=
  D.chosenLevel (n := D.X j) ⊓ (congruenceGL (Ô _ ∙ algebraMap _ _ D.π) Sum.inr).subgroupOf _
```
