---
type: definition
title: "The image subalgebra of a chart"
status: draft
depends_on: [grh_lift_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart.S"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "154-154"
  statement_hash: "be2c02771d49"
  proof_hash: "ac31321208cd"
---

## Statement

Let $`p\in\mathbb N`$ be prime and let $`c`$ be a [power series chart](grh_lift_chart.md) at $`p`$. Let $`f\in\mathbb N_{>0}`$ be the positive integer of $`c`$, let $`W(\mathbb F_{p^f})`$ be the ring of $`p`$-typical Witt vectors of $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$, and let $`A_{\inf}=W(\mathcal O^\flat)`$. Here $`\mathcal O^\flat`$ is the inverse limit of $`\mathcal O_{C_p}/p`$ under Frobenius, and the $`W(\mathbb F_{p^f})`$-algebra structure on $`A_{\inf}`$ comes from the inclusion $`\mathbb F_{p^f}\hookrightarrow\mathcal O^\flat`$ via Witt vectors.

Let $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$ be the chart's $`W(\mathbb F_{p^f})`$-algebra homomorphism. We write $`S_c`$, or $`S`$ when the chart is fixed, for its range as a $`W(\mathbb F_{p^f})`$-subalgebra of $`A_{\inf}`$, with carrier

```math
\{a\in A_{\inf}:\exists F\in W(\mathbb F_{p^f})[[X]],\ \alpha(F)=a\}.
```

The subalgebra has the inherited zero, unit, addition and multiplication, and contains the image of $`W(\mathbb F_{p^f})`$ under the scalar map to $`A_{\inf}`$. The constant series with value $`\lambda\in W(\mathbb F_{p^f})`$ maps to the image of $`\lambda`$ under that scalar map.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L154-L154)

```lean
/-- For a chart, the Λ-subalgebra S of A_inf that is the image of the chart's map Λ[[X]] →
A_inf. -/
def S := c.seriesMap.range
```
