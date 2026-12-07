---
type: definition
title: "Weyl element at a single floor"
status: draft
depends_on: [grh_weyl_on, grh_shape_2, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "floorWeyl"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "58-58"
  statement_hash: "7cc2b88ac450"
  proof_hash: "9626e09bf013"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution $`c\mapsto\bar c`$. Fix a [shape](grh_shape_2.md) $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. The full basis, in block order, consists of $`e_1,\ldots,e_\varrho`$, the middle basis indexed by $`\kappa\sqcup\{z\}`$, and $`e_1^*,\ldots,e_\varrho^*`$. Its [split Gram matrix](grh_split_gram.md) is

```math
J_T=\begin{pmatrix}0&0&I_\varrho\\0&T&0\\I_\varrho&0&0\end{pmatrix}.
```

For each $`l\in\mathbb N`$ and $`c\in A`$, we write $`s_l(c)`$ for the Weyl element at floor $`l`$, the element of the group $`U(J_T)`$ of invertible matrices $`g`$ satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is conjugate transpose, defined as follows. If $`l<\varrho`$ and $`c`$ is a unit, the matrix of $`s_l(c)`$ and its inverse both fix every basis vector outside the pair $`(e_{l+1},e_{l+1}^*)`$. On this ordered pair their matrices are, respectively,

```math
\begin{pmatrix}0&\bar c^{-1}\\c&0\end{pmatrix}
\qquad\text{and}\qquad
\begin{pmatrix}0&c^{-1}\\\bar c&0\end{pmatrix},
```

where $`\bar c^{-1}`$ denotes the inverse of $`\bar c`$. Thus $`s_l(c)`$ sends $`e_{l+1}`$ to $`c e_{l+1}^*`$ and $`e_{l+1}^*`$ to $`\bar c^{-1}e_{l+1}`$. If $`l\ge\varrho`$ or $`c`$ is a nonunit, both matrices are the identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L58-L58)

```lean
/-- The Weyl element w_l(c): e_{l+1} ↦ ce*_{l+1}, e*_{l+1} ↦ e_{l+1}/c̄, fixing the other basis
vectors; it is 1 if l ≥ ϱ or c is not a unit. -/
def floorWeyl c := (weylOn (· = l) fun _ ↦ c : T.G)
```
