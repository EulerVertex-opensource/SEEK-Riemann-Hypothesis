---
type: definition
title: "The level character of an auxiliary pair"
status: draft
depends_on: [grh_aux_level_char, grh_aux_pair_2, grh_place_at, grh_is_conj_apart, grh_has_weight, grh_aux_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.levelChar"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "98-98"
  statement_hash: "aec1c02968c0"
  proof_hash: "197b8a696184"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a complex embedding inducing each infinite place, let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$.

The inherited level-place data of $`O`$ consist of finite index sets $`I_M`$ and $`I_Q`$, a chosen-place family indexed by $`I_M`$, and a twist-place family indexed by $`I_Q`$. Write $`w_i`$ for the [combined family of finite places](grh_place_at.md) indexed by $`I_M\sqcup I_Q`$. It is required that the places $`w_i`$ be [conjugate-apart](grh_is_conj_apart.md). The other data of $`O`$ are:

- A sign function $`\varepsilon_O:r\to\mathbb Z^\times`$ and a space $`W`$ given by a matrix $`J`$ over $`E`$ indexed by $`r\times r`$ and a point $`x\in\mathrm{GL}_r(\mathbb A_E)`$. The Gram matrix $`x^*Jx`$, formed after mapping $`J`$ into the adeles, is $`\mathrm{diag}(\varepsilon_O)`$ at the infinite places and the identity at the finite places.
- An injection $`u=u_O:r\hookrightarrow n`$, with $`|r|<|n|`$, and a function $`\mathrm{ord}_O:r\to\mathbb N`$.
- Two column-count functions $`k^+_O`$ and $`k^-_O`$ from $`V_E^\infty\times\mathbb N`$ to $`\mathbb N`$.
- A continuous circle-valued character $`\mu`$ of the norm-one adeles, trivial on rational norm-one elements, an integer weight $`\mathrm{wt}_O(v)`$ at each infinite place, and a multiplicative character $`\psi_w:k_w\to\mathbb C`$ at each finite place, where $`k_w`$ is the residue field of the local ring of integers. It is required that $`\mu`$ have [weight](grh_has_weight.md) $`\mathrm{wt}_O`$ and tame residue characters $`\psi`$: only finitely many $`\psi_w`$ differ from the trivial character and, on each norm-one adele with integral finite part, $`\mu`$ is the product of its infinite components raised to the powers $`\mathrm{wt}_O(v)`$ and the values of $`\psi_w`$ on the corresponding finite reductions. The latter product uses the finitely many nontrivial factors. In addition, $`\psi_w=1`$ for every $`w`$ outside the range of the combined place family.

Let $`\bar K_{O,u}`$ be the [auxiliary level subgroup](grh_aux_level.md) of $`\prod_{i\in I_M\sqcup I_Q}\mathrm{GL}_n(k_{w_i})`$. At a chosen-place index, its matrix fixes each standard basis vector indexed by $`u(r)`$. At a twist-place index, its matrix preserves the span of the standard basis vectors indexed by $`n\setminus u(r)`$. Let $`K_0`$ be the stabilizer of the standard integral lattice in the finite adelic unitary group $`\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$. The domain of the level character is the subgroup

```math
K_O=\{g\in K_0:(\bar g_i)_{i\in I_M\sqcup I_Q}\in \bar K_{O,u}\},
```

where $`\bar g_i`$ is reduction at $`w_i`$. We write $`\chi_O:K_O\to(\mathbb C,\cdot,1)`$ for the level character of $`O`$, the monoid homomorphism obtained by composing the reduction map $`K_O\to\bar K_{O,u}`$ with the [auxiliary level character](grh_aux_level_char.md) $`\bar\chi_O`$. Its value at $`g\in K_O`$ is

```math
\chi_O(g)=\prod_{j\in I_Q}\psi_{w_j}^{-1}\!\left(\det\bigl((\bar g_j)_{u(a),u(b)}\bigr)_{a,b\in r}\right),
```

where $`j\in I_Q`$ is viewed as an index of $`I_M\sqcup I_Q`$. Here the determinant is of the square submatrix with both indices pulled back along $`u`$. At each twist index this submatrix represents the induced invertible map on the quotient by the preserved complementary span. Thus its determinant is a unit, and the inverse character on that unit is the reciprocal of the character value. The product ranges over the twist indices and equals $`1`$ when the twist index set is empty. The homomorphism preserves multiplication and sends the identity to $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L98-L98)

```lean
/-- The character of the level subgroup of the auxiliary pair O obtained by reducing modulo the
places of M and Q and applying `AuxPair.auxLevelChar`. -/
abbrev levelChar := O.auxLevelChar.comp (levelOf.reduction ..)
```
