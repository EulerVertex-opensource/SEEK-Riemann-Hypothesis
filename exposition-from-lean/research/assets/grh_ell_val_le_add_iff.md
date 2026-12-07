---
type: lemma
title: "Norm criterion for an additive bound on the $\\ell$-adic valuation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_ell_val]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "ellVal_le_add_iff"
  module: "Lib.General.NumberTheory.Valuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/Valuation.lean"
  lines: "22-24"
---

## Statement

Let $`\ell`$ be a prime, let $`x, y \in \overline{\mathbb{Q}}_\ell`$ with $`\|y\| \le 1`$, and let $`c \in \mathbb{R}_{\ge 0}`$. Then the [truncated](../definitions/grh_ell_val.md) $`\ell`$-adic valuation (written $`\mathrm{ellVal}=v_\ell^+`$) satisfies

```math
\mathrm{ellVal}(x) \le c + \mathrm{ellVal}(y) \iff \ell^{-c} \|y\| \le \|x\|.
```

## Proof

Recall that $`\mathrm{ellVal}(z) = \infty`$ if $`\|z\| = 0`$ and $`\mathrm{ellVal}(z) = \max(0, -\log_\ell \|z\|)`$ otherwise. Splitting cases on whether $`\|x\| = 0`$ and whether $`\|y\| = 0`$: if $`\|y\| = 0`$, both sides hold trivially; if $`\|y\| > 0`$ and $`\|x\| = 0`$, both sides fail since $`\ell^{-c} \|y\| > 0`$ and $`c + \mathrm{ellVal}(y) < \infty`$; if both $`\|x\| > 0`$ and $`\|y\| > 0`$, then since $`\|y\| \le 1`$ we have $`-\log_\ell \|y\| \ge 0`$, so $`\mathrm{ellVal}(x) \le c + \mathrm{ellVal}(y)`$ is equivalent to $`-\log_\ell \|x\| \le c - \log_\ell \|y\| = -\log_\ell(\ell^{-c}\|y\|)`$, which (as $`\ell > 1`$) is equivalent to $`\ell^{-c} \|y\| \le \|x\|`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/Valuation.lean#L22-L24)

```lean
lemma ellVal_le_add_iff (hy : ‖y‖ ≤ 1) : ellVal x ≤ c + ellVal y ↔ ℓ ^ (-c.toReal) * ‖y‖ ≤ ‖x‖ := by
  simp; split_ifs <;> simp_all [← le_div_iff₀, ← le_logb_iff_rpow_le, logb_nonpos, rpow_pos_of_pos,
    pos, logb_div, ofReal_le_iff_le_toReal, toReal_add, Fact.out]
```
