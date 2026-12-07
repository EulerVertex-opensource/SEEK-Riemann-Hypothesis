---
type: definition
title: "Teichmüller lift of a Kummer chart letter"
status: draft
depends_on: [grh_kummer_chart_letter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.letterTeich"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "168-168"
  statement_hash: "0ee9dd60cf61"
  proof_hash: "c609c0ff0a8c"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Let $`f\in\mathbb Z_{>0}`$ be the positive integer parameter of $`k`$ and $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$, the field of $`p^f`$ elements in the tilt of the ring of integers of $`\mathbb C_p`$. The [letters](grh_kummer_chart_letter.md) of $`k`$ form the group $`\mathbb F_{p^f}^\times`$. Write $`W(\mathbb F_{p^f})`$ for the ring of $`p`$-typical Witt vectors of $`\mathbb F_{p^f}`$, and let $`S\subseteq A_{\inf}=W(\mathcal O^\flat)`$ be the chart ring of $`k`$, the image of the chart's $`W(\mathbb F_{p^f})`$-algebra map $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$. Let $`\iota\colon W(\mathbb F_{p^f})\to S`$ be the structure map of this $`W(\mathbb F_{p^f})`$-algebra. We write $`[i]\in S`$ for the Teichmüller lift of a letter $`i`$; the map $`i\mapsto[i]`$ is the monoid homomorphism $`\mathbb F_{p^f}^\times\to S`$, with $`S`$ viewed as a multiplicative monoid, given by

```math
[i]=\iota\bigl(\omega(\underline i)\bigr)\qquad(i\in\mathbb F_{p^f}^\times),
```

where $`\underline i\in\mathbb F_{p^f}`$ is the underlying field element of the unit $`i`$ and $`\omega(\underline i)\in W(\mathbb F_{p^f})`$ is its Teichmüller lift. Thus the map is the composite of the inclusion $`\mathbb F_{p^f}^\times\subseteq\mathbb F_{p^f}`$, the multiplicative Teichmüller map, and the multiplicative map underlying $`\iota`$. It sends the identity to the identity and preserves multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L168-L168)

```lean
/-- The multiplicative map sending a letter to its Teichmüller lift in the Witt vectors of the
field with p^f elements, viewed in the ring S of the chart. -/
def letterTeich : Letter →* k.S := (algebraMap ..).1.comp ((teichmuller p).comp (Units.coeHom _))
```
