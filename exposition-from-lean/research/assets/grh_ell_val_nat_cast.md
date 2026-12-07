---
type: lemma
title: "The normalized $\\ell$-adic valuation of a nonzero natural number"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_ell_val]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "ellVal_natCast"
  module: "Lib.General.NumberTheory.Valuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/Valuation.lean"
  lines: "41-43"
---

## Statement

Let $`\ell`$ be a prime and let $`f \in \mathbb{N}`$ be nonzero. Then the [normalized](../definitions/grh_ell_val.md) $`\ell`$-adic valuation (written $`\mathrm{ellVal}=v_\ell^+`$) of $`f`$ in $`\overline{\mathbb{Q}}_\ell`$ equals its $`\ell`$-adic valuation as a natural number:

```math
\mathrm{ellVal}(f) = v_\ell(f).
```

## Proof

Since the norm on $`\overline{\mathbb{Q}}_\ell`$ extends the $`\ell`$-adic norm on $`\mathbb{Q}_\ell`$, we have $`\|f\| = \ell^{-v_\ell(f)} > 0`$. Taking $`-\log_\ell \|f\|`$ yields $`v_\ell(f) \ge 0`$, so $`\mathrm{ellVal}(f) = v_\ell(f)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/Valuation.lean#L41-L43)

```lean
lemma ellVal_natCast (h : f ≠ 0) : @ellVal ℓ _ f =
  padicValNat ℓ f := have := PadicAlgCl.norm_extends ℓ f
  by simp_all [Padic.norm_eq_zpow_neg_valuation, Fact.out]
```
