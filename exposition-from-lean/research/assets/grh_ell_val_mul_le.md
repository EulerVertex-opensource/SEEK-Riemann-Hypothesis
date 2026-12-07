---
type: lemma
title: "Subadditivity of the truncated $\\ell$-adic valuation under multiplication"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_ell_val]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "ellVal_mul_le"
  module: "Lib.General.NumberTheory.Valuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/Valuation.lean"
  lines: "35-35"
---

## Statement

Let $`\ell`$ be a prime and let $`x, y \in \overline{\mathbb{Q}}_\ell`$. Then the [truncated](../definitions/grh_ell_val.md) $`\ell`$-adic valuation (written $`\mathrm{ellVal}=v_\ell^+`$) satisfies

```math
\mathrm{ellVal}(xy) \le \mathrm{ellVal}(x) + \mathrm{ellVal}(y).
```

## Proof

If $`\|x\| = 0`$ or $`\|y\| = 0`$, the right-hand side is $`\infty`$ and the inequality is trivial. Otherwise $`\|xy\| = \|x\| \, \|y\| > 0`$, so $`-\log_\ell \|xy\| = -\log_\ell \|x\| + (-\log_\ell \|y\|)`$, and using the subadditivity of the positive part gives $`\mathrm{ellVal}(xy) \le \mathrm{ellVal}(x) + \mathrm{ellVal}(y)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/Valuation.lean#L35-L35)

```lean
lemma ellVal_mul_le : ellVal (x * y) ≤ ellVal x + ellVal y := by aesop (add simp add_comm)
```
