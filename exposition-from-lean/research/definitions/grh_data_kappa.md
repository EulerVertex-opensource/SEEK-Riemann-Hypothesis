---
type: definition
title: "Number of columns of a given height at an infinite place"
status: draft
depends_on: [grh_tops, grh_data_a, grh_data_k, grh_data_w, grh_data_t, grh_data_h, grh_data_n1, grh_data_x1, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.κ"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "77-78"
  statement_hash: "6221ac5e42c8"
  proof_hash: "9b5804980447"
uses_definitions: [grh_data_phi, grh_data_e, grh_parameters_place_class, grh_formalization_conventions]
---

## Statement

Let $`P=(N_0,d)`$ be an [admissible parameter record](grh_parameters_2.md), and let $`\mathrm{Data}(P)`$ be the set of [admissible data](grh_data_2.md) over $`P`$. Fix $`D\in\mathrm{Data}(P)`$. Let $`\Phi_D`$ be the [set of infinite places](grh_data_phi.md) of the [field](grh_data_e.md) $`E_D`$ attached to $`D`$. For each $`\tau\in\Phi_D`$ and then each height $`q\in\mathbb N`$, we define the natural number $`\kappa_\tau(q)`$, the number of columns of height $`q`$ at $`\tau`$, as follows. Write $`u\mathbin{\dot{-}} v=\max(u-v,0)`$ for natural-number subtraction and use the floor for the quotient by $`2`$, by items 7 and 8 of the [total-function conventions](grh_formalization_conventions.md). Using the natural-number fields $`r`$ and $`m`$ of $`D`$, set $`k=(r+1)\mathbin{\dot{-}} m`$, $`t=5r`$, $`H_2=r^8`$, and $`H=2H_2`$.

Let $`N_1`$ denote the [modulus](grh_data_n1.md) of $`D`$ used in the rounding function, and let $`x_1`$ denote the [scale](grh_data_x1.md) $`x_1`$ of $`D`$. For real $`y`$, define

```math
R_D(y)=N_1\max\!\left(0,\left\lceil\frac{y}{N_1}\right\rceil\right),
```

where real division follows item 2 of the [total-function conventions](grh_formalization_conventions.md). With $`x=\exp(\log x)`$ and $`b=\exp(\log b)`$, where $`\log x`$ and $`\log b`$ are real fields of $`D`$, set $`a=R_D(xb)`$, $`b_1=R_D(a/x)`$, and $`b_2=R_D(a/x_1)`$. The weight $`w_1(\tau)`$ is $`b_1+H+H_2`$ when $`\tau`$ belongs to $`\mathrm{Thick}`$, the finite set of thick places stored in $`D`$, and $`b_2+H+H_2`$ otherwise. Let $`\mathrm{Tops}`$ be the finite set of [infinite places with trivial class modulo](grh_tops.md) $`N_0`$, the places $`\tau`$ whose image under the [place-class map](grh_parameters_place_class.md) for the divisor $`N_0\mid N_1`$ is the identity in $`(\mathbb Z/N_0\mathbb Z)^\times`$.

```math
\kappa_\tau(q)=
\begin{cases}
a & \text{if } q=1\text{ and }\tau\in\mathrm{Tops},\\
0 & \text{if } q=1\text{ and }\tau\notin\mathrm{Tops},\\
w_1(\tau)\mathbin{\dot{-}}\left\lfloor\dfrac{k+t+1}{2}\right\rfloor & \text{if } q\ne1\text{ and }q=k,\\
H\mathbin{\dot{-}}(t+1) & \text{if } q\ne1,\ k< q,\text{ and }t+1\mid(q\mathbin{\dot{-}} k),\\
0 & \text{otherwise.}
\end{cases}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L77-L78)

```lean
/-- The number of columns of height h at τ: a for h = 1 at tops, w_1(τ) − ⌊(k+t+1)/2⌋ for h = k,
𝗁 − (t+1) for h > k, h ≡ k mod t+1, else 0. -/
def κ := ite (h = 1) (ite (τ ∈ D.tops) D.a 0) (ite (h = D.k) (D.w 1 τ - (D.k + D.t + 1) / 2)
    (ite (D.k < h ∧ D.t + 1 ∣ h - D.k) (D.h - (D.t + 1)) 0))
```
