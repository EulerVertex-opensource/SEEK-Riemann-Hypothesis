---
type: definition
title: "A chosen integral GL_{n+1} to GL_n branching matrix for the admissible data"
status: draft
depends_on: [grh_last_index_equiv, grh_columns_y, grh_data_k, grh_last_entry, grh_kept_columns, grh_data_kappa, grh_reduced_half_gap, grh_data_y, grh_init_index, grh_weyl_index_fam, grh_rank_at, grh_block_scalar, grh_weyl_rep, grh_diagram_weight, grh_weyl_norm_sq, grh_weyl_gram, grh_spans_branching_maps]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.branching"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "58-62"
  statement_hash: "100cd788fc3f"
  proof_hash: "192333d783d9"
uses_definitions: []
---

## Statement

Let $`D`$ be admissible data for $`P`$, and let $`m`$ be its number of theta lifts. Let $`\Phi`$ be the set of infinite places of the CM field $`E`$ of $`D`$. Let $`Y=Y_m`$ be the [basis index set](grh_data_y.md) at stage $`m`$, and let $`X=\mathrm{Fin}(n_m-1)\sqcup\{*\}`$, consisting of the $`n_m-1`$ [initial indices](grh_init_index.md) of $`X_m`$ together with one last index. Identify $`Y`$ with $`\mathrm{Fin}(n_m-1)=\{0,\ldots,n_m-2\}`$ via the [fixed bijection](grh_last_index_equiv.md) $`Y_m\simeq\{0,\ldots,n_m-2\}`$, and extend it by the identity on the last index to a bijection $`\iota\colon Y\sqcup\{*\}\to X`$. Let $`\kappa_\tau(h)`$ be the [column multiplicities](grh_data_kappa.md) of $`D`$, let $`\kappa'(h)`$ be the [number of kept columns](grh_kept_columns.md), which does not depend on $`\tau`$, and let $`\gamma=\kappa-\kappa'`$, with truncated subtraction taken pointwise. Let $`\kappa_0=c_Y`$ be the [column multiplicities of the weight](grh_columns_y.md) on $`Y_m`$, so that
```math
\kappa_0(\tau,h)=\kappa'(h)+\max\bigl(\kappa_\tau(h+1)-\kappa'(h+1),0\bigr),
```
let $`e=e_m`$ be the [determinant exponent](grh_last_entry.md) at stage $`m`$, and let $`k`$ be the [column rank](grh_data_k.md) of $`D`$.

We write $`A^{\mathrm{br}}`$ for the branching matrix of $`D`$: an integer matrix with rows indexed by $`I_{Y,\kappa_0}`$ and columns indexed by $`I_{X,\kappa}`$, the [families of chosen standard tableaux](grh_weyl_index_fam.md), satisfying the three conditions below. It is a fixed choice of such a matrix, whose existence is supplied by [the existence result for integer matrices with these three properties](../assets/grh_exists_branching_matrix.md), applied with the hypotheses $`\gamma+\kappa'=\kappa`$; $`\kappa_0(\tau,h)=\kappa'(h)+\gamma(\tau,h+1)`$ for $`0< h<|Y|`$; $`\kappa'(i)=0`$ for $`i< k`$; and $`e_0=e+\kappa'(|Y|)`$, where $`e_0=e`$ and $`|Y|`$ is the [rank](grh_rank_at.md) of $`Y`$ at each place. These hypotheses hold for the data above. Write $`\overline A`$ for $`A^{\mathrm{br}}`$ with its entries mapped into the relevant field.

1. Equivariance. For every field $`R`$ of characteristic $`0`$, every $`g=(g_\tau)_{\tau\in\Phi}`$ with $`g_\tau\in\mathrm{GL}_Y(R)`$, every $`s=(s_\tau)_{\tau\in\Phi}`$ with $`s_\tau\in R^\times`$, and every $`x=(x_\tau)_{\tau\in\Phi}`$ with $`x_\tau\in\mathrm{GL}_X(R)`$ and $`x_\tau=\mathrm{diag}(g_\tau,s_\tau)`$, the [block-diagonal matrix with a scalar block](grh_block_scalar.md) reindexed by $`\iota`$, the [Weyl representations](grh_weyl_rep.md) satisfy

   $`\displaystyle \overline A\,\rho_{\kappa,e}(x)=\Bigl(\prod_{\tau\in\Phi}s_\tau^{\lambda_{|X|,\gamma}(\tau,0)+e(\tau)}\Bigr)\,\rho_{\kappa_0,e}(g)\,\overline A,`$

   where $`\lambda_{|X|,\gamma}`$ is the [diagram weight](grh_diagram_weight.md) of $`\gamma`$. The exponent is an integer.

2. Norm bound. For every $`L\in\mathbb N`$ with

   $`\displaystyle \sum_{\tau\in\Phi}\ \sum_{k\le h<|Y|}h\,\kappa_0(\tau,h)\le L`$

   and every $`\xi\colon I_{X,\kappa}\to\mathbb C`$, one has $`\|\overline A\xi\|^2_{G_{Y,\kappa_0}}\le((L^L)^3)^2\,\|\xi\|^2_{G_{X,\kappa}}`$. Here $`\|\xi\|^2_{G_{n,\kappa}}=\mathrm{Re}(\xi^*G_{n,\kappa}\xi)`$ is the [Weyl squared norm](grh_weyl_norm_sq.md), with $`G_{n,\kappa}`$ the integer [Weyl Gram matrix](grh_weyl_gram.md) for the relevant index set.

3. Spanning. $`\overline A`$ [spans the branching maps](grh_spans_branching_maps.md) from $`\rho_{\kappa,e}`$ to $`\rho_{\kappa_0,e}`$ along $`\iota`$: every complex matrix $`T`$ satisfying $`T\,\rho_{\kappa,e}(\mathrm{diag}(g,1))=\rho_{\kappa_0,e}(g)\,T`$ for all tuples $`g`$ of unitary matrices is a complex scalar multiple of $`\overline A`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L58-L62)

```lean
/-- An integer matrix from weight κ on X_m to weight `Data.columnsY` on Y_m, chosen with the
branching properties (GL_{n+1} to GL_n) of `exists_branching_matrix`. -/
def branching := Classical.indefiniteDescription _ (exists_branching_matrix (fun _ ↦
  D.lastIndexEquiv.sumCongr (.refl _)) D.columnsY D.k (D.lastEntry D.m) (D.lastEntry D.m)
  (tsub_add_cancel_of_le (by grind [Pi.le_def] : (fun _ ↦ D.keptColumns) ≤ D.κ))
  (by bound) (by grind) (by simp (disch := grind [dvd_mul_left]) [ite_eq_right, card_congr
  D.lastIndexEquiv, keptColumns, reducedHalfGap, n, Nat.sub_right_comm _ 1, Nat.dvd_sub_iff_right]))
```
