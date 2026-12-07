---
type: definition
title: "Image of the Power Series Variable in the Chart Subalgebra"
status: draft
depends_on: [grh_chart_s, grh_lift_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart.z"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "157-157"
  statement_hash: "49021489a84d"
  proof_hash: "38ab65b8c30f"
---

## Statement

Let $`p`$ be a prime natural number and let $`c`$ be a [lift chart](grh_lift_chart.md) at $`p`$. Let $`f\in\mathbb Z_{>0}`$ be the positive integer of $`c`$, let $`\mathbb F_{p^f}=\{u\in O^\flat:u^{p^f}=u\}`$, and let $`W(\mathbb F_{p^f})`$ be its ring of $`p`$-typical Witt vectors, where $`O^\flat`$ is the tilt of the ring of integers of $`\mathbb C_p`$. Let $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}=W(O^\flat)`$ be the chart's $`W(\mathbb F_{p^f})`$-algebra homomorphism, and let $`S_c=\mathrm{im}(\alpha)`$ be its [image](grh_chart_s.md) as a $`W(\mathbb F_{p^f})`$-subalgebra of $`A_{\inf}`$. We write $`z_c`$, or $`z`$ when the chart is fixed, for the element of $`S_c`$ with underlying value $`\alpha(X)`$. It lies in $`S_c`$ because it is the image of the formal power series variable $`X\in W(\mathbb F_{p^f})[[X]]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L157-L157)

```lean
/-- For a chart, the image z of the variable X, as an element of S. -/
def z : c.S := ⟨c.seriesMap X, _, rfl⟩
```
