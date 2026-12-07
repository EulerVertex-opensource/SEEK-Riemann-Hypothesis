---
type: lemma
title: "Sign-preserving reindexing of the subdiagonal grid spaces"
status: draft
source:
  kind: note
depends_on: [grh_t_odd, grh_card_grid_index, grh_card_neg_grid_signs, grh_signed_space_eq_reindex, grh_is_primitive_root_zeta]
uses_definitions: [grh_grid_space, grh_parameters_2, grh_data_2, grh_grid_index, grh_grid_signs, grh_space_reindex, grh_data_t, grh_signed_space, grh_data_e, grh_data_n1, grh_stably_unram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridSpace_subdiag"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "140-143"
  statement_hash: "3b788cff1637"
  proof_hash: "3f22fc42799a"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$, every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, and every $`j\in\mathbb N`$, set $`I_Z=I_{\mathrm{true}}(j,j+1)`$ and $`I_V=I_{\mathrm{false}}(j+1,j)`$, the [index sets of these grid nodes](../definitions/grh_grid_index.md). Write $`s_Z=\epsilon^{0}_{\mathrm{true},j,j+1}`$ and $`s_V=\epsilon^{0}_{\mathrm{false},j+1,j}`$ for the respective offset-zero [sign functions](../definitions/grh_grid_signs.md), with values in $`\mathbb Z^\times=\{1,-1\}`$. Let $`Z=V_{\mathrm{true}}(j,j+1)`$ and $`V=V_{\mathrm{false}}(j+1,j)`$ be the [Hermitian spaces at these grid nodes](../definitions/grh_grid_space.md) at offset zero, both over the CM field $`E`$ of $`D`$. There exist a bijection $`\tau:I_Z\to I_V`$ and an equality $`h:s_V\circ\tau=s_Z`$ such that

```math
Z=(\tau^{-1})_*V.
```

Here the [reindexing](../definitions/grh_space_reindex.md) $`(\tau^{-1})_*`$, formed with the sign compatibility $`h`$, relabels both the form matrix and the chosen adelic frame of $`V`$ along $`\tau^{-1}:I_V\to I_Z`$. The equality is one of spaces with their chosen frames and sign function $`s_Z`$. The statement includes $`j=0`$ and imposes no upper bound on $`j`$.

## Proof

Write $`r`$ for the row rank of $`D`$, $`m`$ for its number of theta lifts, and $`t`$ for its [parameter](../definitions/grh_data_t.md) $`t`$. By the [oddness of the parameter](grh_t_odd.md) $`t`$, $`t`$ is an odd natural number, so $`t\ge 1`$ and the truncated subtraction $`t-1`$ agrees with ordinary subtraction. The [cardinality formula for the index set of a grid node](grh_card_grid_index.md) gives

```math
|I_Z|=r+1+j(t+1)+(j+1)(t-1)=r+(2j+1)t=|I_V|.
```

For the negative-sign counts, write $`a\mathbin{\dot{-}}b=\max(a-b,0)`$. By the [count of negative signs at a grid node with zero offset](grh_card_neg_grid_signs.md), the counts for $`s_Z`$ and $`s_V`$ are, respectively,

```math
\left\lfloor\frac{(m\mathbin{\dot{-}}(j+1))+1}{2}\right\rfloor
\quad\text{and}\quad
\left\lfloor\frac{m\mathbin{\dot{-}}j}{2}\right\rfloor.
```

If $`j< m`$, then $`j+1\le m`$, so both numerators equal $`m-j`$. If $`j\ge m`$, the numerators are $`1`$ and $`0`$, and both floors are zero. Thus the negative-sign classes have the same size. Equality of the total sizes gives equality of the positive-sign counts as well. Choosing bijections on the negative and positive classes and joining them gives $`\tau:I_Z\to I_V`$ with $`s_V\circ\tau=s_Z`$. This is the content of the existence of sign-preserving bijections from equal sizes and equal negative counts.

Let $`s`$ be the exponent of $`D`$. Its [field](../definitions/grh_data_e.md) $`E`$ is the cyclotomic field of [order](../definitions/grh_data_n1.md) $`N_1`$ over the quadratic field of $`P`$. Applying [primitivity of the chosen cyclotomic element](grh_is_primitive_root_zeta.md) to $`P`$ at this stage $`s`$ gives an element $`\zeta\in E`$ of order $`N_1`$. The parameter condition gives $`18480\mid N_0`$, and $`N_1=N_0\,3^c2^s`$ with $`c\ge5`$. Hence $`11\cdot5040=3\cdot18480`$ divides $`N_1`$. Writing $`N_1=5040q`$, we obtain a root $`\zeta^q`$ of order exactly $`5040`$, so $`E`$ is [stably unramified](../definitions/grh_stably_unram.md).

The defining equations of the grid spaces make $`Z`$ the [signed diagonal space](../definitions/grh_signed_space.md) $`I_{s_Z}`$ because its second grid coordinate is $`j+1>0`$, excluding the exceptional true-grid origin. They also make $`V`$ the signed diagonal space $`I_{s_V}`$ because its first grid coordinate is $`j+1>0`$, excluding the exceptional false-grid row. Both arguments hold when $`j=0`$. In particular, the frame of $`V`$ equals the frame of $`I_{s_V}`$ by definition. Apply the [reindexing of a space with the standard signed point](grh_signed_space_eq_reindex.md) to $`V`$ with the reindexing bijection $`e=\tau^{-1}`$. Its sign condition is $`s_V\circ e^{-1}=s_Z`$, exactly $`h`$. The lemma identifies $`I_{s_Z}`$ with the reindexed $`V`$, including its frame, and therefore gives the required equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L140-L143)

```lean
/-- For every j there is a bijection of basis indices, compatible with the signs, under which
the space Z_{j+1,j} equals the space V_{j+1,j}. -/
lemma gridSpace_subdiag j : ∃ τ h, D.gridSpace 0 true j (j + 1) =
  (D.gridSpace 0 false (j + 1) j).reindex (.symm τ) h :=
  (exists_equiv_of_card_neg (by cases D.t_odd; simp_all [card_gridIndex]; lia) (by
  grind [card_neg_gridSigns])).imp fun _ ↦ (⟨·, by cases j <;> exact signedSpace_eq_reindex _ rfl⟩)
```
