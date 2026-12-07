---
type: lemma
title: "Orthogonal sum decomposition at diagonal grid nodes"
status: draft
source:
  kind: note
depends_on: [grh_grid_diag_equiv_spec, grh_signed_space_eq_reindex, grh_is_primitive_root_zeta]
uses_definitions: [grh_grid_space, grh_signed_space, grh_grid_diag_equiv, grh_grid_index, grh_space_sum, grh_space_reindex, grh_space_y, grh_grid_signs, grh_norm_neg_one_idele, grh_stably_unram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridSpace_diag"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "132-136"
  statement_hash: "c102f53999ca"
  proof_hash: "7d56f54c004e"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ an admissible data record for $`P`$. Let $`E`$ be the CM field of $`D`$ and let $`m\in\mathbb N`$ be its number of theta lifts. For every $`j\in\mathbb N`$ with $`j\le m`$, let $`V_{\mathrm{false}}(j,j)`$ and $`V_{\mathrm{true}}(j,j)`$ be the [Hermitian spaces at the grid node](../definitions/grh_grid_space.md) $`(j,j)`$ of $`D`$ at offset zero, for the Boolean flags false and true, respectively. Let $`L_j`$ be the standard signed line over $`E`$, indexed by a one-point set $`\{*\}`$, with sign $`(-1)^j`$. Let $`\sigma^{\mathrm{diag}}_j`$ be the specified [diagonal reindexing](../definitions/grh_grid_diag_equiv.md), a bijection from $`I_{\mathrm{false}}(j,j)\sqcup\{*\}`$ to $`I_{\mathrm{true}}(j,j)`$, where $`I_z(i,j)`$ is the [index set of the grid node](../definitions/grh_grid_index.md). Then

```math
V_{\mathrm{true}}(j,j)=(\sigma^{\mathrm{diag}}_j)_*\bigl(V_{\mathrm{false}}(j,j)\oplus L_j\bigr).
```

This is equality of spaces with their Gram matrices and adelic frames. Here $`\oplus`$ is the [orthogonal sum](../definitions/grh_space_sum.md) and $`e_*`$ is the [reindexing](../definitions/grh_space_reindex.md) along a bijection $`e`$. The sign compatibility for the reindexing is the [behaviour of the signs under the diagonal grid bijection](grh_grid_diag_equiv_spec.md), applied to $`j\le m`$.

## Proof

Let $`s`$ be the exponent of $`D`$ and $`N_1=N_1(P,s)`$. The [chosen cyclotomic element](grh_is_primitive_root_zeta.md) for this parameter record $`P`$ and exponent $`s`$ has order $`N_1`$ in $`E=E(P,s)`$. Since $`18480\mid N_0`$ and $`N_1=N_0\,3^c2^s`$ with $`c\ge 5`$, we have $`5040\mid 3\cdot18480\mid N_1`$. Thus the $`(N_1/5040)`$-th power of the chosen element has order exactly $`5040`$, so $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), as required for signed-space reindexing.

If $`j=0`$, the defining clause for the false grid gives $`V_{\mathrm{false}}(0,0)=Y_0`$, the [chosen space](../definitions/grh_space_y.md) at $`0`$. The defining clause for the true grid gives the orthogonal sum of that same space with the positive standard line, reindexed along the identity. The bijection $`\sigma^{\mathrm{diag}}_0`$ is the identity and $`(-1)^0=1`$, so both sides have the same defining data.

Now let $`j>0`$. Both grid spaces are standard signed spaces by the last clause of the definition of the grid spaces. Write $`a`$ and $`b`$ for the [sign families](../definitions/grh_grid_signs.md) $`\epsilon^{0}_{\mathrm{false},j,j}`$ and $`\epsilon^{0}_{\mathrm{true},j,j}`$, and let $`c`$ be the family on the singleton with value $`(-1)^j`$. Set $`u=a\sqcup c`$ on the disjoint union of the two summand index sets. By the behaviour of the [signs under the diagonal grid bijection](./grh_grid_diag_equiv_spec.md), $`u\circ(\sigma^{\mathrm{diag}}_j)^{-1}=b`$.

Write $`q(1)=1`$ and $`q(-1)=\varepsilon_{\mathbb A}`$, the [chosen idele with infinite component](../definitions/grh_norm_neg_one_idele.md) $`1`$ and finite component of norm $`-1`$. By the definition of the [signed diagonal space](../definitions/grh_signed_space.md) $`I_u`$, its adelic frame has diagonal entries $`q(u(i))`$. The frame of $`V_{\mathrm{false}}(j,j)\oplus L_j`$ is the block diagonal matrix of the two frames, by the definition of the orthogonal sum. Its first block has diagonal entries $`q(a(i))`$ and its singleton block has entry $`q((-1)^j)`$. All off-diagonal entries vanish, both within the summands and between them. Thus its underlying matrix is exactly the diagonal matrix with entries $`q(u(i))`$. Since an invertible matrix is determined by its underlying matrix, the two frames are equal.

Apply the [reindexing of a space with the standard signed point](grh_signed_space_eq_reindex.md) to $`V_{\mathrm{false}}(j,j)\oplus L_j`$, using this equality with the standard frame for $`u`$ and the sign compatibility along $`\sigma^{\mathrm{diag}}_j`$. It identifies the reindexed sum with the signed diagonal space $`I_b`$, which is $`V_{\mathrm{true}}(j,j)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L132-L136)

```lean
/-- For j ≤ m, the space Z_{j,j} equals the orthogonal sum of V_{j,j} and the standard line of
sign (−1)^j, with the basis relabelled by the bijection `Data.gridDiagEquiv`. -/
lemma gridSpace_diag h : D.gridSpace 0 _ j j =
  ((gridSpace ..).sum (signedSpace ..)).reindex _ (D.gridDiagEquiv_spec h) := by
  cases j; rfl
  exact signedSpace_eq_reindex _
    (Units.ext ((fromBlocks_diagonal ..).trans (by simp; congr with ⟨⟩ <;> rfl)))
```
