---
type: definition
title: "The element $E$ of a chart"
status: draft
depends_on: [grh_chart_z, grh_series_equiv, grh_chart_s]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart.E"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "190-190"
  statement_hash: "128fd236ecef"
  proof_hash: "db07d55da2aa"
uses_definitions: []
---

## Statement

Let $`p\in\mathbb N`$ be prime and let $`c`$ be a chart. Its coefficient ring is $`W(\mathbb F_{p^f})`$, where $`f`$ is the chart's positive integer, $`W`$ denotes the ring of $`p`$-typical Witt vectors, and $`\mathbb F_{p^f}=\{x\in O^\flat:x^{p^f}=x\}`$. Write $`A_{\inf}=W(O^\flat)`$, where $`O^\flat`$ is the tilt of the ring of integers of $`C_p`$.

The chart gives a $`W(\mathbb F_{p^f})`$-algebra map $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, a unit $`U`$ of $`W(\mathbb F_{p^f})[[X]]`$, an element $`\varpi^\flat\in O^\flat`$, and an exponent $`e\in\mathbb N`$. Its axioms say that $`\alpha(X)`$ is a nonunit, that $`\alpha(X)`$ is the Teichmüller lift $`[\varpi^\flat]`$, and that $`\alpha(X^eU+p)`$ is associated to the distinguished element $`\xi`$ in $`A_{\inf}`$. Here $`U`$ in a ring expression denotes its underlying power series.

Let $`S=\mathrm{im}(\alpha)`$ be the [image subalgebra](grh_chart_s.md), let $`z=\alpha(X)`$ viewed as an element of $`S`$ (the [image of the variable](grh_chart_z.md)), and write also $`\alpha\colon W(\mathbb F_{p^f})[[X]]\xrightarrow{\sim}S`$ for the $`W(\mathbb F_{p^f})`$-algebra [isomorphism](grh_series_equiv.md) induced by $`\alpha`$. We write $`E\in S`$ for the element

```math
E=z^e\,\alpha(U)+p\cdot 1_S.
```

Equivalently, $`E=\alpha(X^eU+p)`$, with $`p`$ in the power series ring interpreted as the constant series $`p\cdot 1`$ and the usual convention $`z^0=1_S`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L190-L190)

```lean
/-- For a chart, the image E in S of the series X^e A + p; it equals ξ times a unit of A_inf. -/
@[irreducible, local simp] def E := c.z ^ c.e * c.seriesEquiv c.unitSeries + p
```
