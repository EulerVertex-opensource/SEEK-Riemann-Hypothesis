---
type: definition
title: "The Kummer chart element $z\\tau$"
status: draft
depends_on: [lib_ainf_cyclotomic_elements, grh_kummer_chart, grh_eps_root]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.zTau"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "105-105"
  statement_hash: "65b90d7dae53"
  proof_hash: "1528fdfaa6c9"
uses_definitions: []
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open, and let $`k`$ be a [Kummer chart](grh_kummer_chart.md) for $`\Gamma`$. Let $`c`$ be the underlying chart of $`k`$, with positive integer $`f`$ and chart map $`\alpha`$, let $`W(\mathbb F_{p^f})`$ be the ring of Witt vectors of $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^{f}}=x\}`$, and let $`A_{\inf}=W(\mathcal O^\flat)`$, where $`W`$ denotes the ring of $`p`$-typical Witt vectors and $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_{C_p}/p`$. The coordinate $`z=\alpha(X)`$ belongs to the image subalgebra $`S=\alpha(W(\mathbb F_{p^f})[[X]])`$ and is viewed in $`A_{\inf}`$ in the following product. With $`[\cdot]`$ denoting the Teichmüller lift and $`\varepsilon^{1/p}`$ the [chosen element](grh_eps_root.md) of $`\mathcal O^\flat`$, let $`\tau=[\varepsilon^{1/p}]-1`$ be the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md). We write $`\tau z`$ for the element

```math
\tau z=\bigl([\varepsilon^{1/p}]-1\bigr)\alpha(X)\in A_{\inf}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChart.lean#L105-L105)

```lean
/-- The element δ = zτ of A_inf, where z is the coordinate of the Kummer chart. -/
def zTau := tau * k.z
```
