---
type: definition
title: "Block-diagonal embedding of finite adelic unitary groups"
status: draft
depends_on: [grh_data_e, grh_last_index_equiv, grh_data_y, grh_row_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.borderU"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "88-90"
  statement_hash: "ea25140fa066"
  proof_hash: "b13f0d5e0fbe"
uses_definitions: [grh_af]
---

## Statement

Let $`P`$ be a parameter record and $`D\in\mathrm{Data}(P)`$ be admissible data. Let $`m`$ be the number of theta lifts of $`D`$ and let $`R=\mathbb A_{E,f}`$ be the ring of finite adeles of the CM field $`E`$ of $`D`$, with the involution induced by CM conjugation. For a finite index set $`S`$, write $`U_S(R)=\{g\in\mathrm{GL}_S(R):g^{*}g=I_S\}`$, where $`g^{*}`$ denotes conjugate transpose.

Let $`Y_m`$ be the [basis index set](grh_data_y.md) formed from the set $`I_Y`$ of [row indices](grh_row_index.md) by successively adjoining $`m`$ disjoint copies of $`\mathrm{Fin}(t)`$, where $`t=5r`$ and $`r`$ is the row rank of $`D`$. Put $`J=\mathrm{Fin}(\max\{n_m-1,0\})`$ and $`X_m=J\sqcup\{\ast\}`$, with $`\ast`$ the last index. Let $`e:Y_m\to J`$ be the [fixed bijection](grh_last_index_equiv.md) $`Y_m\simeq\{0,\ldots,n_m-2\}`$ obtained from equality of cardinalities, and put $`\widetilde e=e\sqcup\mathrm{id}_{\{\ast\}}`$.

We write $`g\mapsto\mathrm{diag}(g,1)`$ for the homomorphism $`U_{Y_m}(R)\to U_{X_m}(R)`$ that sends $`g`$ to the block diagonal matrix with blocks $`g`$ and $`[1]`$, with both rows and columns relabelled along $`\widetilde e`$; it is the block-diagonal homomorphism $`\mathrm{diag}_{\widetilde e}(g,1)`$. Explicitly, for $`i,j\in X_m`$,

```math
\bigl(\mathrm{diag}(g,1)\bigr)_{ij}=
\begin{cases}
g_{e^{-1}(i),e^{-1}(j)} & i,j\in J,\\
1 & i=j=\ast,\\
0 & \text{exactly one of }i,j\text{ equals }\ast.
\end{cases}
```

The identity and multiplication laws of this homomorphism follow from block diagonal multiplication and the simultaneous relabelling of rows and columns.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L88-L90)

```lean
/-- The homomorphism g ↦ diag(g, 1) from the finite adelic unitary group of Y_m to that of X_m,
along the bijection `Data.lastIndexEquiv`. -/
def borderU := (U.block (R := 𝔸f D.E) (D.lastIndexEquiv.sumCongr (.refl Unit))).comp (.inl ..)
```
