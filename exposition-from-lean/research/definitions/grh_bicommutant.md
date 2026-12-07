---
type: definition
title: "The chart bicommutant in the period ring B⁺"
status: draft
depends_on: [grh_chart_s, grh_lift_chart, grh_amax_image]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart.bicommutant"
  module: "Lib.PadicHodge.WachKisin.ChartScalars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/ChartScalars.lean"
  lines: "102-103"
  statement_hash: "66b12fa1b0a6"
  proof_hash: "0ae948dd011c"
---

## Statement

Let $`p`$ be a prime natural number and $`c`$ a [lift chart](grh_lift_chart.md). Write $`A_{\inf}=W(\mathcal O^\flat)`$ for the ring of $`p`$-typical Witt vectors over the tilt $`\mathcal O^\flat`$ of the ring of integers of $`C_p`$. Let $`f`$ be the chart’s positive integer, let $`\mathbb F_{p^f}=\{a\in\mathcal O^\flat:a^{p^f}=a\}`$, and let $`W(\mathbb F_{p^f})`$ be its ring of $`p`$-typical Witt vectors. Let $`S`$ be the [image](grh_chart_s.md) of the chart’s $`W(\mathbb F_{p^f})`$-algebra homomorphism $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, viewed as a ring. Let $`A_{\max}`$ be the $`p`$-adic [completion](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`A_{\inf}[T]/(pT-\xi)`$, where $`\xi`$ is the distinguished generator of the kernel of Fontaine’s map. Put $`B^+=A_{\max}[1/p]`$, and let $`I`$ be the [image of the localization map](grh_amax_image.md) $`A_{\max}\to B^+`$, viewed as an $`A_{\inf}`$-subalgebra. The $`S`$-algebra structure on $`B^+`$ is induced by the composite $`S\hookrightarrow A_{\inf}\to A_{\max}\to B^+`$.

The bicommutant of $`c`$, denoted $`S_B`$, is the $`S`$-subalgebra of $`B^+`$ defined by

```math
S_B=\bigl\{y\in B^+ : \forall G\in\mathrm{End}_S(B^+),\ (\forall a\in I,\ G(a)\in I)\ \Longrightarrow\ (\forall x\in B^+,\ G(yx)=yG(x))\bigr\}.
```

Here $`\mathrm{End}_S(B^+)`$ consists of $`S`$-linear endomorphisms of the underlying $`S`$-module. Equivalently, $`S_B`$ is the inverse image, under the $`S`$-algebra homomorphism $`y\mapsto (x\mapsto yx)`$, of the centralizer in $`\mathrm{End}_S(B^+)`$ of all endomorphisms that send $`I`$ into itself. The subalgebra contains the image of $`S`$ and inherits its ring operations from $`B^+`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/ChartScalars.lean#L102-L103)

```lean
/-- The S-subalgebra S_B of those y in B^+ whose multiplication commutes with every S-linear
endomorphism of B^+ that maps the image of A into itself. -/
noncomputable def bicommutant :=
  Subalgebra.comap (lmul c.S _) (.centralizer _ {G | ∀ y ∈ amaxImage, G y ∈ amaxImage})
```
