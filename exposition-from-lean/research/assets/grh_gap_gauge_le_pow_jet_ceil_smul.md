---
type: lemma
title: "Gauge bound for the restriction of a scaled integral column"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gauge_smul, grh_gap_gauge_le_collision_sum, grh_collision_sum_le]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_twist, grh_is_good_datum, grh_integral_columns, grh_data_b_mu, grh_gauge_le, grh_is_small_nonsplit, grh_data_loss, grh_gain, grh_data_f, grh_data_a]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsGoodDatum.gaugeLe_pow_jetCeil_smul"
  module: "New.Columns.LocalStatement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/LocalStatement.lean"
  lines: "272-276"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with $`m`$ theta lifts and CM field $`E`$. Let $`p`$ be a prime number and fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$. Let $`\vartheta\in\mathrm{Twist}`$ be a [twist](../definitions/grh_data_twist.md) for $`D`$ with support $`Q`$, and assume that $`p`$ is coprime to $`\prod_{w\in Q}q_w`$, where $`q_w`$ is the absolute norm of $`w`$. Let $`\Psi`$ be a [good datum](../definitions/grh_is_good_datum.md) for $`\vartheta`$, and let $`v\in\mathcal C_{\mathrm{int},\iota}`$ be an [integral column](../definitions/grh_integral_columns.md). Assume that $`p`$ is [small and nonsplit](../definitions/grh_is_small_nonsplit.md), $`p< x_1`$ and $`\chi_K(p)\ne1`$. Let

```math
j_p=\Bigl\lceil m\cdot\frac{2fa}{p}\Bigr\rceil\in\mathbb N,
```

where $`f`$ is the [number of infinite places](../definitions/grh_data_f.md) of $`E`$ and $`a`$ is the [natural number](../definitions/grh_data_a.md) $`a`$ of $`D`$. Then the [Weyl gauge](../definitions/grh_gauge_le.md) of $`B_\mu(\vartheta,\Psi)(p^{j_p}v)`$ at $`1`$ is bounded by $`p^{\mathrm{loss}_D(p)-\mathrm{gain}(p)}`$ (a real power), where $`B_\mu(\vartheta,\Psi)`$ [↗](../definitions/grh_data_b_mu.md) is the restriction map, $`\mathrm{loss}_D(p)`$ is the [loss](../definitions/grh_data_loss.md) and $`\mathrm{gain}(p)`$ the [gain](../definitions/grh_gain.md).

## Proof

Fix $`g`$. Since $`B_\mu(\vartheta,\Psi)`$ is complex-linear, $`B_\mu(\vartheta,\Psi)(p^{j_p}v)=p^{j_p}B_\mu(\vartheta,\Psi)(v)`$. By [homogeneity of the Weyl gauge](grh_weyl_gauge_smul.md) and $`\|\iota_p(p)\|=\|p\|_{\mathbb C_p}=p^{-1}`$ (the norm of $`p`$), and then by [the gauge bound through the collision sum](grh_gap_gauge_le_collision_sum.md),

```math
\bigl\|B_\mu(\vartheta,\Psi)(p^{j_p}v)(g)\bigr\|_{\iota_p,g}=p^{-j_p}\bigl\|B_\mu(\vartheta,\Psi)(v)(g)\bigr\|_{\iota_p,g}\le p^{-j_p+m\,C_D(p,\varnothing)+\mathrm{loss}_D(p)-\mathrm{gain}(p)}.
```

A collision $`(p,e)`$ requires $`e>0`$, so [the bound on the collision sum](grh_collision_sum_le.md) with $`o=1`$ gives $`C_D(p,\varnothing)\le 2fa/p`$. Hence $`m\,C_D(p,\varnothing)\le m\cdot 2fa/p\le j_p`$, and since $`p>1`$ the right-hand side is at most $`p^{\mathrm{loss}_D(p)-\mathrm{gain}(p)}`$.

## Formalization

```lean
lemma Data.IsGoodDatum.gaugeLe_pow_jetCeil_smul (h : D.IsSmallNonsplit p) :
    GaugeLe 1 (p ^ (D.loss p - D.gain p)) (Bμ ϑ Ψ ((p : ℂ) ^ D.jetCeil p • v)) :=
```
