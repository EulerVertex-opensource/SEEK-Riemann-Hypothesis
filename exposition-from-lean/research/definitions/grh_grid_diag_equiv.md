---
type: definition
title: "Bijection between diagonal grid index sets after adjoining one point"
status: draft
depends_on: [grh_grid_index, grh_data_2, grh_row_index, grh_grid_signs, grh_grid_block_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridDiagEquiv"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "91-95"
  statement_hash: "78e42769420c"
  proof_hash: "c07dae84a362"
uses_definitions: [grh_neg_count]
---

## Statement

For each parameter object $`P`$ and each [admissible datum](grh_data_2.md) $`D`$ for $`P`$, we define a family of bijections indexed by $`j\in\mathbb N`$. Write $`V_j=I_{\mathrm{false}}(j,j)`$ and $`Z_j=I_{\mathrm{true}}(j,j)`$ for the [index sets of the diagonal grid nodes](grh_grid_index.md), and let $`\{*\}`$ be a singleton. With $`m`$ the number of theta lifts of $`D`$, we write $`\sigma^{\mathrm{diag}}_j`$ for the family

```math
\sigma^{\mathrm{diag}}_j:V_j\sqcup\{*\}\xrightarrow{\sim}Z_j.
```

At $`j=0`$, both sides reduce to $`I_Y\sqcup\{*\}`$, where $`I_Y`$ is the [row index set](grh_row_index.md), and $`\sigma^{\mathrm{diag}}_0`$ is the identity. For $`j\ge 1`$, equip $`Z_j`$ with the sign function $`a_j=\epsilon^{0}_{\mathrm{true},j,j}`$ (the [signs at the grid node](grh_grid_signs.md)) and equip $`V_j\sqcup\{*\}`$ with the sign function $`b_j`$ given by

```math
b_j(\mathrm{inl}x)=\epsilon^{0}_{\mathrm{false},j,j}(x),
\qquad b_j(\mathrm{inr}*)=(-1)^{\min(j,m)}.
```

The signs take values in $`\mathbb Z^\times=\{-1,1\}`$, and the grid signs have offset zero. In the [block numbering](grh_grid_block_equiv.md) $`\beta_{z,j,j}`$, a base index $`u\in\mathrm{Fin}(r+z)`$ has sign $`(-1)^{q+\min(q,j)}`$, where $`r`$ is the row rank of $`D`$, $`z=0`$ on the false grid, $`z=1`$ on the true grid, and $`q=\max(u+1-k,0)`$, with $`k`$ the column rank of $`D`$, uses the zero-based index $`u`$. All indices in the added blocks have sign $`+1`$.

For $`j\ge 1`$, use sign-preserving bijections from equal sizes and equal negative counts to choose a bijection $`e_j:Z_j\xrightarrow{\sim}V_j\sqcup\{*\}`$ satisfying $`b_j\circ e_j=a_j`$, and set $`\sigma^{\mathrm{diag}}_j=e_j^{-1}`$. The inputs to this choice are equality of total cardinalities and equality of the counts $`\#s^{-1}(-1)`$ of indices with sign $`-1`$. For the cardinalities, the [cardinality of a grid node's index set](../assets/grh_card_grid_index.md) gives $`r+2jt+1`$ on both sides, with $`t\ge 1`$ by the [oddness](../assets/grh_t_odd.md) of $`t`$. For the negative counts, writing $`p=\max(m-j,0)`$, the [number of negative signs at a grid node with zero offset](../assets/grh_card_neg_grid_signs.md) and the additivity of the negative-sign count on a disjoint union give $`\lfloor(p+1)/2\rfloor`$ on $`Z_j`$ and $`\lfloor p/2\rfloor+\mathbf 1_{\{\min(j,m)\text{ odd}\}}`$ on the enlarged $`V_j`$. These are equal because $`m=2^{e+1}`$ for some $`e\in\mathbb N`$ by the definition of admissible data, so $`m`$ is even, and $`p=m-\min(j,m)`$, so $`p`$ and $`\min(j,m)`$ have the same parity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L91-L95)

```lean
/-- A bijection from the index set of V_{j,j} plus one point to that of Z_{j,j}: the identity
for j = 0, otherwise chosen to keep signs, the point having sign (−1)^{min(j,m)}. -/
def gridDiagEquiv : ∀ j, D.GridIndex false j j ⊕ Unit ≃ D.GridIndex true j j
  | 0 => .refl _ | j + 1 => (exists_equiv_of_card_neg (b := Sum.elim _ fun _ ↦ (-1) ^ min (j + 1)
    D.m) (by simp [card_gridIndex]; zify [D.t_odd.pos]; lia) (by
    rw [negCount_sumElim, card_neg_gridSigns, card_neg_gridSigns, negCount, neg_one_pow_eq_ite]
    split <;> simp <;> grind)).choose.symm
```
