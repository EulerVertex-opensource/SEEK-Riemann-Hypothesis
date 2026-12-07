---
type: definition
title: "Frobenius permutation of the letters of a Kummer chart"
status: draft
depends_on: [grh_kummer_chart_letter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.letterFrob"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "164-164"
  statement_hash: "a5f3b115bf4f"
  proof_hash: "89bbb086091f"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open, and let $`k`$ be a Kummer chart for $`\Gamma`$. Let $`f\in\mathbb Z_{>0}`$ be the chart's parameter. In the tilt $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p`$, where $`\mathcal O_C`$ is the ring of integers of $`C_p`$, put $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$, the field with $`p^f`$ elements. The [group of letters](grh_kummer_chart_letter.md) is $`\mathbb F_{p^f}^\times`$. We write $`i\mapsto i^p`$ for the Frobenius permutation of the letters, the bijection $`\mathbb F_{p^f}^\times\simeq \mathbb F_{p^f}^\times`$ induced on units by the Frobenius automorphism of $`\mathbb F_{p^f}`$. Its forward and inverse maps are

```math
i\longmapsto i^p,\qquad i\longmapsto i^{p^{f-1}}\quad(i\in \mathbb F_{p^f}^\times).
```

Both composites are the identity because $`i^{p^f}=i`$ for every $`i\in \mathbb F_{p^f}^\times`$. When $`f=1`$, both maps are the identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L164-L164)

```lean
/-- The permutation i ↦ i^p of the letters, the units of the field with p^f elements. -/
def letterFrob : Equiv.Perm Letter := (Units.mapEquiv (frobeniusEquiv _ p).toMulEquiv).1
```
