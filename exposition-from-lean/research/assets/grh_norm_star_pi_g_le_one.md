---
type: lemma
title: "A $p$-adic norm bound for the conjugate of $\\pi_G$"
status: draft
source:
  kind: note
depends_on: [grh_norm_le_one_of_is_integral]
uses_definitions: [grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.norm_star_piG_le_one"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "337-338"
  statement_hash: "1c2c1f7d7dda"
  proof_hash: "53f11371e728"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ admissible data for $`P`$. Write $`K=\mathbb Q(i\sqrt{d})\subseteq\mathbb C`$ for the quadratic field of $`P`$, and let $`\pi_G\in\mathcal O_K`$ be the level element of $`D`$, viewed in $`\mathbb C`$ via the inclusions $`\mathcal O_K\hookrightarrow K\hookrightarrow\mathbb C`$. For every prime $`p\in\mathbb N`$ and every choice of $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$ (a unital ring homomorphism), one has

```math
\bigl\|\iota_p(\overline{\pi_G})\bigr\|_p\le 1,
```

where the bar denotes complex conjugation and $`\|\cdot\|_p`$ is the norm on $`\mathbb C_p`$.

## Proof

Since $`\pi_G\in\mathcal O_K`$, it satisfies a monic polynomial over $`\mathbb Z`$. Its image $`x`$ in $`\mathbb C`$ satisfies the same polynomial because the inclusions preserve the integer coefficients.

Complex conjugation $`z\mapsto\bar z`$ is a ring automorphism of $`\mathbb C`$. Thus $`\varphi\colon z\mapsto\iota_p(\bar z)`$ is a ring homomorphism from $`\mathbb C`$ into the ultrametric normed field $`\mathbb C_p`$. A ring homomorphism from a commutative ring to an ultrametric normed field sends every element integral over $`\mathbb Z`$ to an element of norm at most $`1`$. Apply this to $`\varphi`$ and $`x`$. Since $`\varphi(x)=\iota_p(\overline{\pi_G})`$, this gives the stated bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L337-L338)

```lean
lemma norm_star_piG_le_one :
    ‖ιₚ (star D.piG)‖ ≤ 1 := norm_le_one_of_isIntegral (ιₚ.comp (starRingEnd _)) D.piG.2.algebraMap
```
