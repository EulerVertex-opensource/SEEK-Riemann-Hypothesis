---
type: definition
title: "A chosen uniformizer at a finite place"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "uniformizer"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "74-75"
  statement_hash: "4f42c2c434b1"
  proof_hash: "4d143c95e3c4"
---

## Statement

Let $`E`$ be a number field and let $`w`$ be a finite place of $`E`$, represented by a nonzero prime ideal of its ring of integers $`\mathcal O_E`$. Write $`E_w`$ for the adic completion at $`w`$ and $`v_w`$ for its multiplicatively written valuation. The valuation $`v_w`$ on $`E_w`$ is surjective onto its value group with zero, so some element of $`E_w`$ has valuation $`\exp(-1)`$. The definition takes a chosen such element, which we denote $`\varpi_w\in E_w`$, so that

```math
v_w(\varpi_w)=\mathrm{exp}(-1).
```

Here $`\mathrm{exp}(-1)`$ is the multiplicative value corresponding to the integer $`-1`$. This value is positive, and $`v_w(0)=0`$, so $`\varpi_w`$ is nonzero. We write $`\varpi_w\in E_w^\times`$ also for the unit formed from this nonzero element; this is the chosen uniformizer at $`w`$. Its value is $`\varpi_w`$, its inverse is $`\varpi_w^{-1}`$, and its two unit identities are $`\varpi_w\varpi_w^{-1}=1`$ and $`\varpi_w^{-1}\varpi_w=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L74-L75)

```lean
/-- A chosen uniformiser of the completion of E at the finite place w. -/
def uniformizer :=
  Units.mk0 (w.valuedAdicCompletion_surjective E (exp (-1))).choose (by grind [exp_pos])
```
