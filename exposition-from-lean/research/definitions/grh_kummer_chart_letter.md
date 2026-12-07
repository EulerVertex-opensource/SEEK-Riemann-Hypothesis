---
type: definition
title: "The group of letters of a Kummer chart"
status: draft
depends_on: [grh_kummer_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.Letter"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "156-156"
  statement_hash: "225771350961"
  proof_hash: "6ba9d2d192ef"
---

## Statement

Let $`p`$ be a prime natural number, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a [Kummer chart](grh_kummer_chart.md) $`k`$ for $`\Gamma`$. Let $`f\in\mathbb N_{>0}`$ be the positive integer parameter of the underlying chart $`c`$ of $`k`$. Let $`\mathcal O_C`$ be the ring of integers of $`\mathbb C_p`$, and let $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$. The subring $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$ is the field of $`p^f`$ elements inside $`\mathcal O^\flat`$. The group of letters of $`k`$ is its unit group, which we denote

```math
\mathbb F_{p^f}^\times.
```

A letter is a unit of $`\mathbb F_{p^f}`$, represented by an element $`a\in \mathbb F_{p^f}`$ and its inverse $`b\in \mathbb F_{p^f}`$ with $`ab=ba=1`$. Equivalently, its underlying element is any nonzero element of $`\mathbb F_{p^f}`$. With multiplication inherited from $`\mathbb F_{p^f}`$, the letters form a finite cyclic commutative group.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L156-L156)

```lean
/-- The letters of a Kummer chart: the multiplicative group of the field with p^f elements in
O^♭. -/
def Letter := (flatFq k.f)ˣ deriving CommGroup, Finite, IsCyclic
```
