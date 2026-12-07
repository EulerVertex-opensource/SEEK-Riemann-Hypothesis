---
type: definition
title: "Weighted sum of collisions outside an excluded set"
status: draft
depends_on: [grh_is_collision, grh_data_a]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.collisionSum"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "65-65"
  statement_hash: "92038e5db12a"
  proof_hash: "8b55d93682ea"
---

## Statement

Let $`P`$ be a parameter record with entries $`N_0`$ and $`d`$, and let $`D`$ be admissible data for $`P`$, with exponent $`s`$. Write $`N_1=N_1(s)`$ and let $`\Phi_D`$ be the finite group of infinite places of the cyclotomic field $`E_D`$ attached to $`D`$ over $`K=\mathbb Q(i\sqrt d)`$, identified with $`(\mathbb Z/N_1\mathbb Z)^\times`$. Let $`\mathrm{Tops}`$ consist of the places whose classes reduce to $`1`$ modulo $`N_0`$. For $`\nu\in\mathbb Z`$, let $`\sigma_\nu`$ be the place corresponding to the class of $`\nu`$ modulo $`N_1`$ if $`\gcd(\nu,N_1)=1`$, and the identity place otherwise.

Set $`x=\exp(\log x)`$ and $`b=\exp(\log b)`$, the scales of $`D`$ given by their stored logarithms. The natural-number weight is $`a=N_1\max\{0,\lceil xb/N_1\rceil\}`$. For any natural number $`p`$ and any finite subset $`\mathrm{ev}\subseteq\Phi_D`$, we write $`C_D(p,\mathrm{ev})`$ for the weighted sum of collisions outside $`\mathrm{ev}`$:

```math
C_D(p,\mathrm{ev})
=\sum_{\tau\in\Phi_D}\sum_{e\in\mathbb N}^{\prime}
\begin{cases}
\dfrac{a}{p^e}, & e>0,\quad (e\text{ is odd or }p=d),\quad
\tau\in \mathrm{Tops}\setminus\mathrm{ev},\quad
\sigma_{-(p^e)}\,\tau\in \mathrm{Tops}\setminus\mathrm{ev},\\
0, & \text{otherwise}.
\end{cases}
```

The condition in the first case says that $`(p,e)`$ [gives a collision](grh_is_collision.md) at $`\tau`$ outside $`\mathrm{ev}`$, and $`a`$ is the [rounded weight scale](grh_data_a.md) of $`D`$. The quotient in the summand is taken in $`\mathbb R`$, with division by zero equal to $`0`$. The outer sum runs over every infinite place once. For each place, the primed inner sum is the sum over all natural exponents, including $`0`$, and is defined to be $`0`$ if its summand family is not summable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L65-L65)

```lean
/-- The sum of a/p^e over all pairs (τ, e) that are collisions outside ev (`Data.IsCollision`). -/
def collisionSum ev := ∑ τ, ∑' e, ite (D.IsCollision p ev τ e) (D.a / p ^ e : ℝ) 0
```
