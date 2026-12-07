---
type: definition
title: "Matching of doubled Harish–Chandra parameters for a Fock dual pair"
status: draft
depends_on: [grh_hc_param_has_gap, grh_is_matched_pair, grh_centred_param, grh_fock_dual_pair_swap, grh_fock_dual_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsMatch"
  module: "Lib.DiscreteSeries.Theta.OscillatorDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/OscillatorDefs.lean"
  lines: "124-128"
  statement_hash: "d512f858bf23"
  proof_hash: "50ea054ba9d8"
uses_definitions: []
---

## Statement

Let $`R`$ and $`C`$ be finite index sets with cardinalities $`n`$ and $`m`$, and let $`\iota`$ be a set. Fix sign functions $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$. Let $`T`$ be a [Fock dual pair](grh_fock_dual_pair.md) consisting of a sign $`\sigma\in\mathbb Z^\times`$, two integers $`\gamma,\gamma'`$, and a bijection $`R\times C\to\iota`$. Let $`l\colon R\to\mathbb Z`$ and $`l'\colon C\to\mathbb Z`$ be the doubled Harish–Chandra parameters.

Define the [centred parameters](grh_centred_param.md) of $`T`$ and of the [swapped pair](grh_fock_dual_pair_swap.md) $`T^{\mathrm{swap}}`$, and the real gap threshold, by

```math
\xi_r=l(r)-2\gamma+m,\qquad \xi'_c=l'(c)-2\gamma'+n,\qquad h=500(n+m)^3.
```

A row $`r`$ and a column $`c`$ are [matched](grh_is_matched_pair.md) if $`\xi_r=-\xi'_c`$ and $`|n-m|<\sigma\varepsilon(r)\varepsilon'(c)\xi_r`$, with signs interpreted as integers. Cardinalities in the centred parameters and matching inequalities are viewed as integers, so the differences there are signed.

We say that the parameters $`(l,l')`$ are matched for $`T`$ if the following four conditions hold.

- (Row gap.) $`l`$ is injective, $`l(r)+n-1`$ is even for every $`r\in R`$, and $`2h\le |l(r)-l(s)|`$ for all $`r,s\in R`$ with $`\varepsilon(r)\ne\varepsilon(s)`$; that is, $`l`$ [has gap](grh_hc_param_has_gap.md) $`h`$.
- (Column gap.) $`l'`$ is injective, $`l'(c)+m-1`$ is even for every $`c\in C`$, and $`2h\le |l'(c)-l'(d)|`$ for all $`c,d\in C`$ with $`\varepsilon'(c)\ne\varepsilon'(d)`$. Both gap inequalities are in $`\mathbb R`$.
- (Rows.) For every $`r\in R`$, either there exists $`c\in C`$ such that $`r`$ and $`c`$ are matched, or $`|\xi_r|< n-m`$.
- (Columns.) For every $`c\in C`$, either there exists $`r\in R`$ such that $`r`$ and $`c`$ are matched, or $`|\xi'_c|< m-n`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Theta/OscillatorDefs.lean#L124-L128)

```lean
/-- The parameters l = 2λ, l' = 2λ' have gap 500(n+n')³; with ξ_r = λ_r−γ+n'/2, ξ'_c = λ'_c−γ'+n/2,
each ξ_r is some −ξ'_c or |ξ_r| < (n−n')/2, symmetrically for ξ'_c, and matched pairs have
σε_rε'_cξ_r > |n−n'|/2. -/
structure IsMatch where
  gap : l.HasGap (500 * (card R + card C) ^ 3)
  gap' : l'.HasGap (500 * (card C + card R) ^ 3)
  left r : (∃ c, T.IsMatchedPair l l' r c) ∨ |T.centredParam l r| < card R - card C
  right c : (∃ r, T.IsMatchedPair l l' r c) ∨ |T.swap.centredParam l' c| < card C - card R
```
