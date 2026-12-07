---
type: lemma
title: "Coordinate bound for the lowest $K$-type"
status: draft
source:
  kind: note
depends_on: [grh_two_mul_lowest_k_type]
uses_definitions: [grh_hc_param_has_gap, grh_lowest_k_type]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "abs_lowestKType_le"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "130-131"
---

## Statement

Let $`n`$ be a finite index type, $`\varepsilon : n \to \mathbb{Z}^\times`$ a sign assignment, and $`l : n \to \mathbb{Z}`$ a Harish-Chandra parameter [having some gap](../definitions/grh_hc_param_has_gap.md) $`h`$. Suppose $`|l_a| \le L`$ for all $`a \in n`$, where $`L \in \mathbb{N}`$. Then every coordinate of the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type $`\Lambda = l.\mathrm{lowestKType}`$ satisfies
```math
|\Lambda_a| \le L + |n|.
```

## Proof

By the [doubled formula for the lowest](grh_two_mul_lowest_k_type.md) $`K`$-type,
```math
2 \Lambda_a = l_a + (2\rho_{\mathrm{nc}})_a - (2\rho_c)_a,
```
where $`2\rho_{\mathrm{nc}}`$ and $`2\rho_c`$ are the signed root counts for unequal and equal signs, respectively. Each of these two root sums is a difference of cardinalities of subsets of $`n`$, hence has absolute value at most $`|n|`$ (and in fact $`|(2\rho_{\mathrm{nc}})_a| + |(2\rho_c)_a| \le 2|n|`$). Since $`|l_a| \le L`$, the triangle inequality gives $`2|\Lambda_a| \le L + 2|n| \le 2(L + |n|)`$, so $`|\Lambda_a| \le L + |n|`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirBound.lean#L130-L131)

```lean
lemma abs_lowestKType_le {L : ℕ} (hL : ∀ a, |l a| ≤ L) a : |l.lowestKType a| ≤
  ↑(L + card n) := by grind
```
