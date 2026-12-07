---
type: lemma
title: "Signs under the diagonal grid bijection"
status: draft
source:
  kind: note
depends_on: [grh_grid_signs_zero, grh_t_odd, grh_card_grid_index, grh_card_neg_grid_signs]
uses_definitions: [grh_grid_signs, grh_grid_diag_equiv, grh_parameters_2, grh_data_2, grh_grid_index, grh_block_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridDiagEquiv_spec"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "99-101"
  statement_hash: "f424d6855138"
  proof_hash: "04dfbd368f66"
---

## Statement

Let $`j\in\mathbb N`$, let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), and let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$. Assume $`j\le m`$, where $`m`$ is the number of theta lifts of $`D`$. For $`z\in\{0,1\}`$, using $`0`$ for false and $`1`$ for true, let $`I_z`$ be the [index set of the grid node](../definitions/grh_grid_index.md) $`I_z(j,j)`$, and let $`s_z\colon I_z\to\mathbb Z^\times`$ be the offset-zero [sign function](../definitions/grh_grid_signs.md) $`\epsilon^{0}_{z,j,j}`$. Let $`\sigma^{\mathrm{diag}}_j\colon I_0\sqcup\{*\}\to I_1`$ be the [bijection between diagonal grid index sets after adjoining one point](../definitions/grh_grid_diag_equiv.md). Define $`S_j`$ on this disjoint union by $`S_j(x)=s_0(x)`$ on the $`I_0`$ summand and $`S_j(*)=(-1)^j`$. Then

```math
S_j\circ (\sigma^{\mathrm{diag}}_j)^{-1}=s_1.
```

## Proof

When $`j=0`$, the zero-block case of the [iterated disjoint union](../definitions/grh_block_index.md) $`S\sqcup T^{\sqcup j}`$ identifies $`I_0`$ and the index set $`Y_0`$ with the row index set $`I_Y`$, and identifies $`I_1`$ with $`I_Y`$ disjointly adjoined with a singleton. In this case $`\sigma^{\mathrm{diag}}_0`$ is the identity on that disjoint union. By definition, the sign function $`\epsilon_{Y_0}`$ is $`s_0`$, and $`(-1)^0=1`$. The description of the [signs at the zero-offset grid node](grh_grid_signs_zero.md) $`Z_{0,0}`$ says that $`s_1`$ is the function given by $`\epsilon_{Y_0}`$ on the first summand and $`1`$ on the singleton. This gives the desired equality at $`j=0`$.

Suppose $`j>0`$. Let $`r`$ and $`t`$ be the natural numbers $`r`$ and $`t`$ of $`D`$, and write $`q=\min(j,m)`$. The positive-index case of the definition of $`\sigma^{\mathrm{diag}}_j`$ uses the sign function $`T`$ on $`I_0\sqcup\{*\}`$ that equals $`s_0`$ on $`I_0`$ and assigns $`(-1)^q`$ to the singleton. We verify the two equalities used in its application of sign-preserving bijections from equal sizes and equal negative counts.

First, since $`t`$ [is odd](grh_t_odd.md), $`t\ge 1`$, so the natural-number subtraction $`t-1`$ is exact. By the [cardinality of a grid node's index set](grh_card_grid_index.md),

```math
|I_1|=r+1+j(t+1)+j(t-1)=r+2jt+1=|I_0\sqcup\{*\}|.
```

For a sign function $`f`$, write $`\#f^{-1}(-1)`$ for the number of indices at which $`f=-1`$. Put $`n=m-q=\max(m-j,0)`$. By the [number of negative signs at a grid node with zero offset](grh_card_neg_grid_signs.md),

```math
\#s_0^{-1}(-1)=\left\lfloor\frac n2\right\rfloor,\qquad
\#s_1^{-1}(-1)=\left\lfloor\frac{n+1}{2}\right\rfloor.
```

The data condition $`m=2^{a+1}`$ for some $`a\in\mathbb N`$ shows that $`m`$ is even. Since $`n+q=m`$, the integers $`n`$ and $`q`$ have the same parity. Let $`\varepsilon\in\{0,1\}`$ be their common remainder modulo $`2`$. The singleton contributes exactly $`\varepsilon`$ negative signs to $`T`$. By the additivity of the negative-sign count on a disjoint union, writing $`n=2u+\varepsilon`$ gives

```math
\#T^{-1}(-1)=\left\lfloor\frac n2\right\rfloor+\varepsilon
=u+\varepsilon=\left\lfloor\frac{n+1}{2}\right\rfloor
=\#s_1^{-1}(-1).
```

With these equalities, the existence result supplies a bijection $`f\colon I_1\to I_0\sqcup\{*\}`$ satisfying $`T\circ f=s_1`$. The definition of $`\sigma^{\mathrm{diag}}_j`$ takes it to be the inverse of the bijection chosen from this existence statement, so $`T\circ(\sigma^{\mathrm{diag}}_j)^{-1}=s_1`$. The hypothesis $`j\le m`$ gives $`q=j`$ and hence $`T=S_j`$, proving the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L99-L101)

```lean
/-- For j ≤ m and offset 0, the signs of Z_{j,j} are, through the bijection `Data.gridDiagEquiv`,
those of V_{j,j} together with the sign (−1)^j on the extra index. -/
lemma gridDiagEquiv_spec (h : j ≤ D.m) :
  Sum.elim (D.gridSigns false 0 j j) (fun _ ↦ (-1) ^ j) ∘ (D.gridDiagEquiv j).symm =
  D.gridSigns true 0 j j := by cases j; use D.gridSigns_zero.symm; grind [gridDiagEquiv]
```
