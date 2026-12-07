---
type: definition
title: "Standard basis coordinates of $X_0$ in the middle lattice of a filling class"
status: draft
depends_on: [grh_filling_classes, grh_middle_base_change, grh_filling_class_basis, grh_term_position, grh_class_coord]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classCoordX₀"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "80-80"
  statement_hash: "d0a95162f9c8"
  proof_hash: "af15e3f2cac5"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place of $`E`$. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles and $`a\mapsto\overline a`$ for its involution induced by CM conjugation. Let $`\mathfrak s`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$ for the standard basis of $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$. Write $`K_c`$ for its column level and $`p=\bar\pi\in A^\times`$ for its conjugate generator of the split prime.

Let $`G`$ be the group of invertible $`\kappa\times\kappa`$ matrices over $`A`$ satisfying $`g^*g=I`$, where $`g^*`$ is the conjugate transpose. Let $`\Gamma\subseteq G`$ be the image of the unitary group of the identity form over $`E`$ under the finite adelic embedding. The double coset space $`\Gamma\backslash G/K_c`$ is the [set of classes](grh_filling_classes.md) $`\mathcal C_S`$ of $`S`$. For each filling datum $`S`$, fix a section $`\sigma_S`$ of the quotient map $`q_S:G\to\mathcal C_S`$ and put $`g_c=\sigma_S(c)`$, so $`q_S(g_c)=c`$. The [class basis matrix](grh_filling_class_basis.md) $`B_c`$ is obtained by multiplying the lattice basis matrix on the left by the block-diagonal matrix that acts by $`g_c`$ on $`X_0`$ and fixes the other blocks. The same section supplies the embedded representatives in [term positions](grh_term_position.md). With this choice, the restricted matrix below consists of the middle rows of the $`X_0`$ columns of the [full coordinate matrix](grh_class_coord.md) $`B_c^{-1}`$, by its [block decomposition](../assets/grh_class_coord_eq_from_blocks.md).

Let $`D`$ be the diagonal matrix indexed by $`\kappa`$ with entry $`\overline p`$ at $`k_0`$ and entry $`1`$ at every other index. Let $`e_{k_0}`$ be the standard coordinate column indexed by $`k_0`$. We write $`B_c^{-1}|_{X_0}`$ for the coordinate matrix of the standard basis of $`X_0`$ in the middle lattice of $`c`$. It has entries in $`A`$, rows indexed by $`\kappa\sqcup\{\bullet\}`$, and columns indexed by $`\kappa`$, and it is defined by

```math
B_c^{-1}|_{X_0}=
\begin{pmatrix}
D\\
-p^{-1}e_{k_0}^{\mathsf T}
\end{pmatrix}g_c^{-1}.
```

The row indexed by $`\bullet`$ gives the $`z`$-coordinate, and the first factor is the [middle base-change matrix](grh_middle_base_change.md) $`B^{\mathrm{lat}}(p)^{-1}|_{X_0}`$. Here $`p^{-1}`$ is the inverse of the adelic unit, and inverting the product defining $`B_c`$ gives the right factor $`g_c^{-1}`$ on the $`X_0`$ columns. The columns give the coordinates of the standard basis vectors of $`X_0`$ in the basis of the middle part of the lattice for $`c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L80-L80)

```lean
/-- The matrix whose columns are the standard basis vectors of X₀, written in the basis of the
middle part of the lattice of the class c. -/
def Filling.classCoordX₀ (c : S.Classes) := middleBaseChange 𝔰 S.piBar * c.out⁻¹.1.1
```
