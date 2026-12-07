---
type: definition
title: "Number of columns of height $h$ at an infinite place for the weight on $Y_m$"
status: draft
depends_on: [grh_kept_columns, grh_data_kappa, grh_round_up]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.columnsY"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "92-92"
  statement_hash: "7eeba76a4db1"
  proof_hash: "bdfb618ec57c"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter datum and $`D\in\mathrm{Data}(P)`$ an admissible datum. Let $`E_D`$ be the field attached to $`D`$ and $`\Phi_D=V_{E_D}^\infty`$ its set of infinite places. For every $`\tau\in\Phi_D`$ and every height $`h\in\mathbb N`$, we write $`c_Y(\tau,h)`$ for the number of columns of height $`h`$ at $`\tau`$ for the weight on the [basis index set](grh_data_y.md) $`Y_m`$, the natural number

```math
c_Y(\tau,h)=\kappa'(h)+\bigl(\kappa_\tau(h+1)\mathbin{\ominus}\kappa'(h+1)\bigr).
```

Here $`u\ominus v=\max(u-v,0)`$ is truncated subtraction on $`\mathbb N`$. Let $`m`$ and $`r`$ be the natural numbers of $`D`$, and write $`k=(r+1)\ominus m`$, $`t=5r`$, $`h_2=r^8`$, and $`H=2h_2`$ for the gap of the datum. For each $`j\in\mathbb N`$, the [number of columns that keep their height](grh_kept_columns.md) is

```math
\kappa'(j)=
\begin{cases}
h_2\mathbin{\ominus}\left\lfloor (t+1)/2\right\rfloor & \text{if } k\le j\text{ and }(t+1)\mid(j\mathbin{\ominus}k),\\
0 & \text{otherwise}.
\end{cases}
```

The [column count](grh_data_kappa.md) $`\kappa_\tau(j)`$ uses the first applicable case below. In particular, the height-$`1`$ case takes precedence if $`k=1`$.

```math
\kappa_\tau(j)=
\begin{cases}
a & \text{if }j=1\text{ and }\tau\in \mathrm{Tops},\\
0 & \text{if }j=1\text{ and }\tau\notin \mathrm{Tops},\\
w_1(\tau)\mathbin{\ominus}\left\lfloor(k+t+1)/2\right\rfloor & \text{if }j=k,\\
H\mathbin{\ominus}(t+1) & \text{if }k< j\text{ and }(t+1)\mid(j\mathbin{\ominus}k),\\
0 & \text{otherwise}.
\end{cases}
```

The set $`\mathrm{Tops}`$ consists of the infinite places whose place class modulo $`N_0`$ is $`1`$. The value $`a`$ is $`N_1\lceil xb/N_1\rceil`$, the [rounding up](grh_round_up.md) of $`xb`$ to a natural multiple of the modulus $`N_1`$ of $`D`$, where $`x`$ and $`b`$ are the scales of $`D`$. The number $`w_1(\tau)`$ is $`b_1+H+h_2`$ on the set $`\mathrm{Thick}`$ of thick places of $`D`$ and $`b_2+H+h_2`$ elsewhere, where $`b_1,b_2`$ are the base weights of $`D`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L92-L92)

```lean
/-- Columns of height h at τ of the weight on Y_m: c(h) + (κ_τ(h+1) − c(h+1)), c = `keptColumns`. -/
def columnsY := D.keptColumns h + (D.κ τ (h + 1) - D.keptColumns (h + 1))
```
