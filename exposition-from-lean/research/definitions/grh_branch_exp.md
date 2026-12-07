---
type: definition
title: "Branching exponent at an infinite place"
status: draft
depends_on: [grh_diagram_weight, grh_rank_at, grh_data_x, grh_data_kappa, grh_kept_columns, grh_last_entry, grh_tops]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.branchExp"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "78-79"
  statement_hash: "be3a100647f7"
  proof_hash: "0476115c9e61"
uses_definitions: []
---

## Statement

For parameters $`P`$ and admissible data $`D\in\mathrm{Data}(P)`$, the branching exponent is an integer-valued function on $`\Phi_D`$, the set of infinite places of the CM field $`E`$ of $`D`$. Let $`m`$ and $`r`$ be the number of theta lifts and the row rank of $`D`$, and write $`k=\max(r+1-m,0)`$, $`t=5r`$, and $`n_j=k+j(t+1)`$ for $`j\in\mathbb N`$. At stage $`j`$ the basis index set is $`X_j=\mathrm{Fin}(\max(n_j-1,0))\sqcup\{*\}`$, where $`*`$ indexes the last basis vector. Set $`N=|X_m|=\max(n_m-1,0)+1`$.

Write $`H_2=r^8`$ for the half-gap and $`H=2H_2`$ for the gap. Let $`a`$ be the rounded weight scale of $`D`$ and let $`\mathrm{Tops}`$ be the set of [infinite places whose place class reduces](grh_tops.md) to $`1`$ modulo $`N_0`$. The stage weight $`w_j(\tau)`$ of $`D`$ is $`b_1+jH+H_2`$ at a thick place and $`b_2+jH+H_2`$ at every other place, with $`b_1`$ and $`b_2`$ the base weights of $`D`$.

For $`\tau\in\Phi_D`$ and $`h\in\mathbb N`$, the [column multiplicity](grh_data_kappa.md) $`\kappa_\tau(h)`$ is given by the following cases, applied in the displayed order.

```math
\kappa_\tau(h)=\begin{cases}
a & h=1\text{ and }\tau\in \mathrm{Tops},\\
0 & h=1\text{ and }\tau\notin \mathrm{Tops},\\
\max\!\left(w_1(\tau)-\left\lfloor(k+t+1)/2\right\rfloor,0\right) & h=k,\\
\max(H-(t+1),0) & h>k\text{ and }h\equiv k\pmod{t+1},\\
0 & \text{otherwise}.
\end{cases}
```

The [number of kept columns](grh_kept_columns.md) at height $`h`$ is

```math
\kappa'(h)=\begin{cases}
\max\!\left(H_2-\left\lfloor(t+1)/2\right\rfloor,0\right) & h\ge k\text{ and }h\equiv k\pmod{t+1},\\
0 & \text{otherwise}.
\end{cases}
```

The integer [determinant exponent](grh_last_entry.md) at stage $`m`$ is

```math
e_m(\tau)=\begin{cases}
0 & m=0,\\
\left\lfloor n_{m-1}/2\right\rfloor-w_m(\tau) & m>0.
\end{cases}
```

We write $`e^{\mathrm{br}}_\tau`$ for the branching exponent at $`\tau`$,

```math
e^{\mathrm{br}}_\tau=\left(\sum_{1\le h< N}\max\!\left(\kappa_\tau(h)-\kappa'(h),0\right)\right)+e_m(\tau).
```

The finite sum is taken in $`\mathbb N`$ and then embedded in $`\mathbb Z`$ for the addition. Each difference inside the sum is truncated separately. The height range comes from evaluating the [diagram weight](grh_diagram_weight.md) at the column indexed by $`0`$, since a height-$`h`$ contribution covers the column indices $`0,\ldots,h-1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L78-L79)

```lean
/-- The branching exponent n_τ: the sum over heights 1 ≤ h < 𝗇_m of κ_τ(h) − `Data.keptColumns` h,
plus the determinant exponent `Data.lastEntry` at stage m. -/
def branchExp τ :=
  diagramWeight (rankAt (D.X D.m)) (D.κ - fun _ ↦ D.keptColumns) (τ, 0) + D.lastEntry D.m τ
```
