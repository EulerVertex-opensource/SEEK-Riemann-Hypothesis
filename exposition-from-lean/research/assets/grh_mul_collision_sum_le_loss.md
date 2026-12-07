---
type: lemma
title: "The loss bound for collisions at an unserved small nonsplit prime"
status: draft
source:
  kind: note
depends_on: [grh_le_of_has_log_bound, grh_collision_sum_le, grh_ne_and_odd_and_dvd]
uses_definitions: [grh_is_small_nonsplit, grh_is_served, grh_collision_sum, grh_data_loss, grh_ceil_log_m, grh_is_collision, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.mul_collisionSum_le_loss"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "138-144"
  statement_hash: "04b6548924e6"
  proof_hash: "4308c0d3ec61"
---

## Statement

Let $`P`$ be a [parameter tuple](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`p\in\mathbb N`$ be prime. Let $`d`$ be the prime and $`N_0`$ the modulus of $`P`$, let $`x_1=\exp(\log x_1)`$ be the scale $`x_1`$ of $`D`$, let $`m`$ be its number of theta lifts, $`a`$ its natural number $`a`$, and $`L=\log b`$ the stored logarithm of its scale $`b`$. Let $`\Phi`$ be the group of infinite places of the CM field $`E`$ of $`D`$, let $`f=|\Phi|`$, and put $`N_1=N_1(s)`$, where $`s`$ is the exponent of $`D`$. Write $`\rho_0`$ for the place-class map to $`(\mathbb Z/N_0\mathbb Z)^\times`$ and $`\mathrm{Tops}=\{\tau\in\Phi:\rho_0(\tau)=1\}`$ for the set of top places. For an integer $`\nu`$, let $`\sigma_\nu`$ be the place named by the unit class of $`\nu`$ modulo $`N_1`$, with $`\sigma_\nu=1`$ when $`\nu`$ is not coprime to $`N_1`$.

Call $`p`$ short if $`m\mid p-1`$ or $`m\mid p+1`$. Let $`r_p`$ be the [ceiling logarithm](../definitions/grh_ceil_log_m.md), the least $`j\in\mathbb N`$ with $`m\le p^j`$, and let $`o_0`$ be the order of $`\rho_0(\sigma_{-p})`$. By definition, $`p`$ [is served](../definitions/grh_is_served.md) if $`\chi_K(p)=-1`$, $`p`$ is not short, $`o_0`$ is odd, and $`o_0\le r_p`$, where $`\chi_K(p)=\left(\frac{p}{d}\right)`$.

Assume $`p< x_1`$, $`\chi_K(p)\ne 1`$ (that is, $`p`$ is [small and nonsplit](../definitions/grh_is_small_nonsplit.md)), and $`p`$ is not served. A [collision](../definitions/grh_is_collision.md) is a pair $`(\tau,e)\in\Phi\times\mathbb N`$ with $`e>0`$, with $`e`$ odd or $`p=d`$, and with both $`\tau`$ and $`\sigma_{-p^e}\tau`$ in $`\mathrm{Tops}`$. With no places excluded, let $`C_D(p,\varnothing)`$ be the [weighted sum of collisions](../definitions/grh_collision_sum.md), the sum of $`a/p^e`$ over all such pairs. Let $`\lambda_p=m`$ if $`p`$ is short and $`\lambda_p=1`$ otherwise. Then the following real inequality holds.
```math
m C_D(p,\varnothing)\le f L^2\frac{a}{p}\lambda_p.
```

## Proof

Since $`p`$ is prime, $`p\ge 2`$. For any $`k\in\mathbb N`$ such that every collision has exponent at least $`k`$, the sum for each fixed place is bounded by the geometric tail $`\sum_{e=k}^{\infty}a/p^e=(a/p^k)/(1-p^{-1})\le 2a/p^k`$. This comparison also gives convergence, since the summands are nonnegative and every collision has $`e\ge 1`$. Summing over the $`f`$ places gives the [geometric upper bound for the collision sum](grh_collision_sum_le.md).
```math
C_D(p,\varnothing)\le \frac{2fa}{p^k}.
```
The power condition in the definition of admissible data gives $`s=22(t+1)`$ for some $`t\in\mathbb N`$, so $`s\ge 22`$. The condition $`s\le32\log x`$ and the scale inequalities give $`\log x\ge 22/32`$, $`\log x_1\ge 10^6 \log x`$, and $`L\ge 10^6 \log x_1`$. Thus $`L\ge 10^{12}(22/32)>2`$, which implies $`L^2\ge 2`$.

If $`p`$ is short, use $`k=1`$. Since $`m`$, $`f`$, and $`a`$ are nonnegative, this gives
```math
m C_D(p,\varnothing)\le \frac{2fam}{p}\le \frac{fL^2am}{p}.
```
This is the claimed bound with $`\lambda_p=m`$.

Now suppose $`p`$ is not short and consider any collision $`(\tau,e)`$. By [prime exclusion, parity, and order divisibility for a collision](grh_ne_and_odd_and_dvd.md), we have $`p\ne d`$, $`e`$ odd, and $`o_0\mid e`$. Since $`e>0`$, this divisibility implies $`o_0\le e`$, and since $`e`$ is odd, $`o_0`$ is odd. By the values of the quadratic character $`\chi_K`$ at a prime, the prime $`p\ne d`$ has character value $`1`$ or $`-1`$. The hypothesis $`\chi_K(p)\ne 1`$ therefore gives $`\chi_K(p)=-1`$. If $`e\le r_p`$, then $`o_0\le r_p`$ and all the conditions for $`p`$ to be served hold, contrary to the hypothesis. Thus every collision has $`e\ge r_p+1`$.

Apply the sum estimate with $`k=r_p+1`$. The defining property of $`r_p`$ gives $`m\le p^{r_p}`$. Since $`p>0`$ and $`L^2\ge 2`$, we obtain
```math
m C_D(p,\varnothing)\le \frac{2fa m}{p^{r_p+1}}\le \frac{2fa}{p}\le \frac{fL^2a}{p}.
```
Here $`\lambda_p=1`$, so this is the claimed bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/JetExponentBound.lean#L138-L144)

```lean
/-- Let p < x₁ be a prime with χ_K(p) ≠ 1 that is not served. Then m times the sum of a/p^e over
all collisions (τ, e), no place being excluded (`Data.collisionSum` at the empty set), is at
most `Data.loss` at p. -/
lemma Data.mul_collisionSum_le_loss (H : D.IsSmallNonsplit p) (h : ¬D.IsServed p) :
  D.m * D.collisionSum p ∅ ≤ D.loss p := by
  grw [loss, ← (D.le_of_hasLogBound : 2 ≤ D.logB ^ 2)]; split; grw [collisionSum_le (·.1.1)]; grind
  grw [collisionSum_le (o := D.ceilLogM p + 1) (by grind [IsServed, IsCollision.ne_and_odd_and_dvd,
    IsCollision, chiK_cases, Odd.of_dvd_nat,
    → le_of_dvd]), le_pow_clog q.1.one_lt D.m, ← ceilLogM]
  have := q.1.ne_zero; simp [pow_succ, field]
```
