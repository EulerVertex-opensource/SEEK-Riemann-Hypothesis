---
type: lemma
title: "Geometric upper bound for the collision sum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_collision, grh_collision_sum, grh_data_f, grh_data_a, grh_round_up, grh_tops]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.collisionSum_le"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "128-133"
  statement_hash: "e91eab29c5d9"
  proof_hash: "8b9a607e9b8e"
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and let $`p\in\mathbb N`$ be prime. Write $`\Phi=\Phi_D`$ for the finite group of infinite places of the CM field $`E`$ of $`D`$, $`f=|\Phi|`$, and let $`a`$ be the [natural number](../definitions/grh_data_a.md) $`a`$ of $`D`$. Here $`a=N_1\lceil xb/N_1\rceil`$ is obtained by [rounding up](../definitions/grh_round_up.md), where $`x=\exp(\log x)`$, $`b=\exp(\log b)`$, and $`N_1\lceil y/N_1\rceil=N_1\max(0,\lceil y/N_1\rceil)`$ for $`N_1=N_1(s)`$, $`s`$ the exponent of $`D`$, with the convention that real division by zero gives zero.

Let $`S\subseteq\Phi`$ be a finite subset and let $`o\in\mathbb N`$. Write $`\mathrm{Tops}`$ for the [places whose class reduces](../definitions/grh_tops.md) to $`1`$ modulo $`N_0`$. For $`\tau\in\Phi`$ and $`e\in\mathbb N`$, the condition that $`(p,e)`$ [gives a collision](../definitions/grh_is_collision.md) at $`\tau`$ outside $`S`$ requires $`e>0`$, either $`e`$ odd or $`p=d`$, and membership in $`\mathrm{Tops}\setminus S`$ for both $`\tau`$ and its product with the place $`\sigma_{-(p^e)}`$. For an integer $`\nu`$, the place $`\sigma_\nu`$ is the place corresponding to the residue class of $`\nu`$ modulo $`N_1`$ when that class is a unit, and the identity place otherwise.

Suppose that for every $`\tau\in\Phi`$ and every $`e\in\mathbb N`$, if $`(p,e)`$ gives a collision at $`\tau`$ outside $`S`$, then $`o\le e`$. Then the [weighted sum of collisions](../definitions/grh_collision_sum.md) satisfies

```math
C_D(p,S)=\sum_{\tau\in\Phi}\sum_{e=0}^{\infty}w_\tau(e)\le\frac{2fa}{p^o},
```

where $`w_\tau(e)=a/p^e`$ if $`(p,e)`$ gives a collision at $`\tau`$ outside $`S`$ and $`w_\tau(e)=0`$ otherwise. The quotients are real. Each inner sum uses the convention that the sum of a nonsummable series is zero.

## Proof

Fix $`\tau\in\Phi`$. The hypothesis gives $`w_\tau(e)=0`$ for every $`e< o`$, so every partial sum through an index at least $`o`$ is the corresponding partial sum of the shifted series with terms $`w_\tau(o+n)`$, $`n\in\mathbb N`$.

Since $`p`$ is prime, $`p\ge 2`$. Hence $`p^o>0`$ and $`p^n\ge 2^n>0`$ for each $`n\in\mathbb N`$. Also $`a\ge 0`$ because $`a`$ is a natural number. If the collision condition holds at $`(\tau,o+n)`$, then $`p^{o+n}=p^op^n`$ gives

```math
w_\tau(o+n)=\frac{a}{p^o}\frac{1}{p^n}\le\frac{a}{p^o}\left(\frac12\right)^n.
```

If the condition fails, the term is zero and the same bound holds. Thus every shifted term is nonnegative and is bounded by the corresponding term of a geometric series of ratio $`1/2`$, whose sum is $`2a/p^o`$. By comparison, the shifted series converges and its sum is at most $`2a/p^o`$. The equality of partial sums after the shift gives convergence and the same bound for the original series. This argument also covers $`o=0`$, when the initial segment is empty.

Summing the bound over the $`f`$ infinite places yields $`C_D(p,S)\le f(2a/p^o)=2fa/p^o`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/JetExponentBound.lean#L128-L133)

```lean
/-- For p prime, if every collision (τ, e) outside ev has e ≥ o, then `Data.collisionSum` p ev is at
most 2fa/p^o. -/
lemma Data.collisionSum_le {S o} (h : ∀ {τ e}, D.IsCollision p S τ e → o ≤ e) :
    D.collisionSum p S ≤ 2 * D.f * D.a / p ^ o := by
  grw [collisionSum, ((add_right_injective o).tsum_eq fun e a ↦ le.dest (by
    grind [Function.mem_support])).ge, le_norm_self (tsum _), tsum_of_norm_bounded
    (hasSum_geometric_two' (D.a / p ^ o * 2))]; simp [field]
  intro; split <;> simp [pow_add, ← div_div] <;> bound [cast_le (α := ℝ).2 q.1.two_le]
```
