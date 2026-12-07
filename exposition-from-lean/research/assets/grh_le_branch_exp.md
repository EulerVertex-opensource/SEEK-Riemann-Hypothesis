---
type: lemma
title: "Lower bound for the branching exponent at an infinite place"
status: draft
source:
  kind: note
depends_on: [grh_diagram_weight_eq_succ_add, grh_w_le_two_mul_b]
uses_definitions: [grh_data_kappa, grh_data_b, grh_branch_exp, grh_rank_at, grh_data_x, grh_init_index, grh_kept_columns, grh_last_entry]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.le_branchExp"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "83-84"
  statement_hash: "69a7322dba26"
  proof_hash: "3b2fbd8d4031"
---

## Statement

For every parameter set $`P`$, every admissible datum $`D\in\mathrm{Data}(P)`$, and every infinite place $`\tau`$ of the CM field $`E`$ of $`D`$, let $`\kappa_\tau(1)`$ be the [number of columns](../definitions/grh_data_kappa.md) of height one, let $`b=\exp(\log b)`$ be the scale of $`D`$, and let $`e^{\mathrm{br}}_\tau`$ be the integer [branching exponent](../definitions/grh_branch_exp.md). Then

```math
\kappa_\tau(1)-2b\le e^{\mathrm{br}}_\tau,
```

where the column count and branching exponent are viewed as real numbers.

## Proof

Write $`L=\log x`$ for the stored logarithm of the scale $`x`$, and let $`m`$, $`r`$, $`k`$, $`t`$, and $`s`$ be the number of theta lifts, the row rank, the column rank, the parameter $`t`$, and the exponent of $`D`$. The power condition in the definition of admissible data gives $`m=2^{e+1}`$ and $`s=22(e+1)`$ for some $`e\in\mathbb N`$. Thus $`m>0`$ and $`s\ge22`$. The condition $`s\le32\log x`$ gives $`32L\ge s`$, so $`L\ge11/16`$. By the lower bound in the size interval for $`r`$ and the upper bound in the size interval for $`m`$,

```math
r\ge \exp(5L)=\exp(L/2)\exp(9L/2)>2\exp(L/2)\ge m.
```

The strict inequality uses $`\exp(9L/2)\ge 1+9L/2\ge 1+99/32>2`$. Since $`r`$ and $`m`$ are natural numbers, the truncated difference $`k=\max(r+1-m,0)`$ is at least $`2`$.

Let $`n_j=k+j(t+1)`$ and let $`N_\tau=|X_m|`$ be the [rank](../definitions/grh_rank_at.md) at $`\tau`$ of the basis index set $`X_m`$ at stage $`m`$. By the definitions of the [basis index set](../definitions/grh_data_x.md) and of the [initial basis indices](../definitions/grh_init_index.md), the basis index set at stage $`m`$ has $`\max(n_m-1,0)`$ indices and one additional point. Hence $`N_\tau=n_m\ge2`$. Also, the definition of the [number of kept columns](../definitions/grh_kept_columns.md) gives $`\kappa'(1)=0`$ because $`1< k`$.

For each natural height $`h`$, put $`C_\tau(h)=\max\{\kappa_\tau(h)-\kappa'(h),0\}`$, the truncated difference of the two column counts. Write $`W_\tau(i)=\sum_{i< h< N_\tau}C_\tau(h)`$ for the corresponding diagram weight at row index $`i\in\mathbb N`$. Since $`1< N_\tau`$, the [diagram weight recurrence at successive column indices](grh_diagram_weight_eq_succ_add.md) at $`i=0`$ gives

```math
W_\tau(0)=W_\tau(1)+C_\tau(1)=W_\tau(1)+\kappa_\tau(1)\ge\kappa_\tau(1).
```

As $`m>0`$, the definition of the [determinant exponent](../definitions/grh_last_entry.md) gives $`e_m(\tau)=\lfloor n_{m-1}/2\rfloor-w_m(\tau)`$, where $`w_m(\tau)`$ is the stage weight of $`D`$. The floor term is nonnegative. Since $`m\le2m`$, the [upper bound of twice the scale](grh_w_le_two_mul_b.md) $`b`$ for the weights at stage $`m`$ gives $`w_m(\tau)\le2b`$ in $`\mathbb R`$. Consequently $`e_m(\tau)\ge-2b`$. By the definition of the branching exponent, $`e^{\mathrm{br}}_\tau=W_\tau(0)+e_m(\tau)`$. Adding the two lower bounds in $`\mathbb R`$ proves the inequality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L83-L84)

```lean
/-- At every infinite place τ, the exponent n_τ (`Data.branchExp`) is at least κ_τ(1) − 2b, where
κ_τ(1) is the number of columns of height one at τ. -/
lemma le_branchExp τ : D.κ τ 1 - 2 * D.b ≤ D.branchExp τ := by grw [branchExp,
  PolyRep.diagramWeight_eq_succ_add, ← D.w_le_two_mul_b .refl τ]; simp; norm_cast; grind
```
