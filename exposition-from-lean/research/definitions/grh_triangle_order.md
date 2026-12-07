---
type: definition
title: "Order of the general linear group at a triangle node"
status: draft
depends_on: [grh_grid_index, grh_triangle_modulus, grh_data_u1d52a, grh_row_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.triangleOrder"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "92-92"
  statement_hash: "f5410c600e13"
  proof_hash: "e581388b7f7b"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be admissible data for $`P`$, let $`z\in\{\mathrm{false},\mathrm{true}\}`$, let $`\vartheta`$ be an $`m`$-fold twist of $`D`$, and let $`n\in\mathbb N`$. Let $`E`$ be the CM number field attached to $`D`$. The [triangle modulus](grh_triangle_modulus.md) is

```math
\mathfrak m^{\triangle}_{z,\vartheta}=
\begin{cases}
\mathfrak m_D(\vartheta,1,\mathrm{true}),&z=\mathrm{false},\\
\mathfrak m_D(\mathbf 1_{\mathrm{tame}},b_1,\mathrm{true}),&z=\mathrm{true},
\end{cases}
```

where $`\mathfrak m_D`$ is the [level modulus](grh_data_u1d52a.md) of $`D`$ and $`b_1`$ is the thick-place base weight of $`D`$. Here the first argument of $`\mathfrak m_D`$ is the underlying tame character of the indicated twist, and $`\mathbf 1_{\mathrm{tame}}`$ denotes the trivial twist. The modulus $`\mathfrak m_D(\chi,c,\mathrm{true})`$ has ideal $`M^cQ_\chi`$, where $`M`$ is the product of the chosen places above the level primes $`g_0`$ and $`g_1`$, and $`Q_\chi`$ is the product of the places of $`\chi`$. Its residue ring is $`R_z=\mathcal O_E/\mathfrak m^{\triangle}_{z,\vartheta}`$.

Let $`I_z(0,n)`$ be the [basis index set](grh_grid_index.md) at node $`(0,n)`$. With $`\epsilon=0`$ for $`z=\mathrm{false}`$ and $`\epsilon=1`$ for $`z=\mathrm{true}`$, and with $`t=5r`$ for the row rank $`r`$ of $`D`$, this index set is the disjoint union of the [row index set](grh_row_index.md) $`I_Y`$, $`\epsilon`$ copies of a singleton, and $`n`$ copies of $`\{0,\ldots,\max(t-\epsilon,0)-1\}`$. An index interval of length zero is empty. We write $`\lvert\mathrm{GL}_{I_z(0,n)}(R_z)\rvert`$ for the triangle order, the natural number

```math
\bigl|\mathrm{GL}_{I_z(0,n)}(R_z)\bigr|\in\mathbb N,
```

where $`\mathrm{GL}_{I}(R)`$ is the group of invertible square matrices over $`R`$ with both rows and columns indexed by $`I`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L92-L92)

```lean
/-- The order of the general linear group over the residue ring of `Data.triangleModulus`, of the
rank of the space at node (0, n) of grid z. -/
abbrev triangleOrder z ϑ n := Fintype.card (GL (D.GridIndex z 0 n) (D.triangleModulus z ϑ).ResRing)
```
