---
type: lemma
title: "Gauge bound for the restriction of an integral column with the collision sum"
status: draft
source:
  kind: note
depends_on: [grh_gap_gauge_le_mark_operator_pow, grh_gap_le_jet_exponent, grh_le_loss, grh_m_eq_two_mul_varrho_add_two]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_twist, grh_is_good_datum, grh_integral_columns, grh_data_b_mu, grh_gauge_le, grh_is_small_nonsplit, grh_collision_sum, grh_data_loss, grh_gain, grh_is_marked, grh_tops, grh_data_f, grh_data_a]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsGoodDatum.gaugeLe_collisionSum"
  module: "New.Columns.LocalStatement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/LocalStatement.lean"
  lines: "264-268"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with $`m`$ theta lifts and CM field $`E`$. Let $`p`$ be a prime number and fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$. Let $`\vartheta\in\mathrm{Twist}`$ be a [twist](../definitions/grh_data_twist.md) for $`D`$ with support $`Q`$, and assume that $`p`$ is coprime to $`\prod_{w\in Q}q_w`$, where $`q_w`$ is the absolute norm of $`w`$. Let $`\Psi`$ be a [good datum](../definitions/grh_is_good_datum.md) for $`\vartheta`$, and let $`v\in\mathcal C_{\mathrm{int},\iota}`$ be an [integral column](../definitions/grh_integral_columns.md). Assume that $`p`$ is [small and nonsplit](../definitions/grh_is_small_nonsplit.md), $`p< x_1`$ and $`\chi_K(p)\ne1`$. Then the [Weyl gauge](../definitions/grh_gauge_le.md) of $`B_\mu(\vartheta,\Psi)(v)`$ at $`1`$ is bounded by

```math
p^{\,m\,C_D(p,\varnothing)+\mathrm{loss}_D(p)-\mathrm{gain}(p)},
```

where $`B_\mu(\vartheta,\Psi)`$ [↗](../definitions/grh_data_b_mu.md) is the restriction map, $`C_D(p,\varnothing)`$ is the [weighted collision sum](../definitions/grh_collision_sum.md) with empty excluded set, $`\mathrm{loss}_D(p)`$ is the [loss](../definitions/grh_data_loss.md) and $`\mathrm{gain}(p)`$ the [gain](../definitions/grh_gain.md); the exponent is real.

## Proof

Throughout, $`f`$ is the number of infinite places of $`E`$, $`a`$ the rounded weight scale, $`L=\log b`$ the stored logarithm of the scale $`b`$, and $`J_{p,j}(\mathrm{ev})`$ the jet exponent, as in [the lower bound for the jet exponent](grh_gap_le_jet_exponent.md).

**Step 1 (the empty set is marked).** Take $`\Lambda=\varnothing`$. Conditions 1, 2 and 3 in the definition of [marked](../definitions/grh_is_marked.md) are about elements of $`\Lambda`$, or require $`\Lambda`$ to be nonempty, so they hold vacuously. Condition 4 says that $`p`$ is [small and nonsplit](../definitions/grh_is_small_nonsplit.md), which is a hypothesis. So $`\varnothing`$ is marked for $`D`$ at $`p`$.

**Step 2 (the marked bound for the empty set).** Apply [the gauge bound for marked translates](grh_gap_gauge_le_mark_operator_pow.md) with $`\Lambda=\varnothing`$. Its hypotheses hold: $`p`$ is prime, $`\iota_p`$ is fixed, $`p`$ is coprime to $`\prod_{w\in Q}q_w`$, $`\Psi`$ is good for $`\vartheta`$, $`v`$ is an integral column, and $`\varnothing`$ is marked by Step 1. For $`\Lambda=\varnothing`$ the quantities in that statement become the following.

- $`Y`$ is the product of the empty family of mark operators, which is the identity endomorphism. Hence $`Y^m=\mathrm{id}`$ and $`Y^mv=v`$.
- $`\#\Lambda=0`$, so the term $`\#\Lambda\,\delta_p`$ vanishes.
- The set $`\mathrm{ev}=\{\sigma\in\Phi:\mathfrak P_\sigma\in\varnothing\}`$ is empty. So $`\sum_{\sigma\in\mathrm{ev}}r_j(\sigma)=0`$, and the lift loss is $`\lambda_j=r_p\cdot0-J_{p,j}(\varnothing)=-J_{p,j}(\varnothing)`$.

So, putting

```math
E_0=-\sum_{j< m}J_{p,j}(\varnothing),
```

the [Weyl gauge](../definitions/grh_gauge_le.md) of $`B_\mu(\vartheta,\Psi)(v)`$ at $`1`$ is bounded by $`p^{E_0}`$:

```math
\lVert B_\mu(\vartheta,\Psi)(v)(g)\rVert_{\iota_p,g}\le p^{E_0}\qquad\text{for every }g.\qquad\text{(1)}
```

**Step 3 (lower bound for each jet exponent).** Let $`j< m`$. Apply [the lower bound for the jet exponent](grh_gap_le_jet_exponent.md) with this $`j`$, the small nonsplit prime $`p`$, and the finite set $`\mathrm{ev}=\varnothing`$. Since $`\mathrm{Tops}\cap\varnothing=\varnothing`$, the term $`\frac{1-\chi_K(p)}{2}\,\#(\mathrm{Tops}\cap\varnothing)\,\frac{a}{x_1}`$ is $`0`$, and we get

```math
\frac{\mathrm{gain}(p)}{m}-C_D(p,\varnothing)-\frac{fL^2\,(a/p)}{m}\le J_{p,j}(\varnothing).\qquad\text{(2)}
```

**Step 4 (summing over the lifts).** By [the identity](grh_m_eq_two_mul_varrho_add_two.md) $`m=2\varrho+2`$, $`m\ge2`$, so $`m\ne0`$ in $`\mathbb R`$. Sum (2) over the $`m`$ indices $`j=0,\ldots,m-1`$. The left side is the same for every $`j`$, so

```math
\sum_{j< m}J_{p,j}(\varnothing)\ge m\Bigl(\frac{\mathrm{gain}(p)}{m}-C_D(p,\varnothing)-\frac{fL^2\,(a/p)}{m}\Bigr)=\mathrm{gain}(p)-m\,C_D(p,\varnothing)-fL^2\,\frac ap .
```

Changing sign, and then using [the lower bound for the loss](grh_le_loss.md), $`fL^2(a/p)\le\mathrm{loss}_D(p)`$, we obtain

```math
E_0\le m\,C_D(p,\varnothing)+fL^2\,\frac ap-\mathrm{gain}(p)\le m\,C_D(p,\varnothing)+\mathrm{loss}_D(p)-\mathrm{gain}(p).\qquad\text{(3)}
```

**Step 5 (conclusion).** Since $`p`$ is prime, $`p\ge2>1`$, so $`t\mapsto p^t`$ is increasing on $`\mathbb R`$. By (3),

```math
p^{E_0}\le p^{\,m\,C_D(p,\varnothing)+\mathrm{loss}_D(p)-\mathrm{gain}(p)}.
```

Combining this with (1), for every $`g`$,

```math
\lVert B_\mu(\vartheta,\Psi)(v)(g)\rVert_{\iota_p,g}\le p^{\,m\,C_D(p,\varnothing)+\mathrm{loss}_D(p)-\mathrm{gain}(p)},
```

so the Weyl gauge of $`B_\mu(\vartheta,\Psi)(v)`$ at $`1`$ is bounded as claimed. $`\blacksquare`$

## Formalization

```lean
lemma Data.IsGoodDatum.gaugeLe_collisionSum (h : D.IsSmallNonsplit p) :
  GaugeLe 1 (p ^ (D.m * D.collisionSum p ∅ + D.loss p - D.gain p)) (Bμ ϑ Ψ v) :=
```
