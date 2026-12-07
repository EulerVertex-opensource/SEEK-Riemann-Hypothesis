---
type: definition
title: "Chosen linear extension to the period ring $B^+$"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart.extendToBPlus"
  module: "Lib.PadicHodge.WachKisin.ChartScalars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/ChartScalars.lean"
  lines: "133-133"
  statement_hash: "d3d0c65c00d4"
  proof_hash: "a9e8022db9d5"
uses_definitions: [lib_ainf_cyclotomic_elements, grh_lift_chart, lib_amax_bmax, grh_amax_image]
---

## Statement

Let $`p\in\mathbb N`$ be prime and put $`A_{\inf}=W(O^\flat)`$, the ring of $`p`$-typical Witt vectors of the tilt $`O^\flat`$ of the ring of integers of $`C_p`$. For the fixed compatible system of primitive $`p`$-power roots of unity defining $`\varepsilon\in O^\flat`$, take $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$, the [cyclotomic generator](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) of the kernel of Fontaine's map $`\theta`$ used in the definition of a [chart](grh_lift_chart.md). Let $`A=A_{\max}`$ be the $`p`$-adic completion of $`A_{\inf}[T]/(pT-\xi)`$ and put $`B^+=A_{\max}[1/p]`$, as in the [period ring construction](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md). Write $`\iota_{B^+/A_{\inf}}`$ for the composite $`A_{\inf}\to A_{\max}\to B^+`$ and $`I`$ for the [image](grh_amax_image.md) of $`A_{\max}`$ under the localization map $`A_{\max}\to B^+`$.

Let $`c`$ be a chart. Its data consist of a positive integer $`d`$, a $`W(\mathbb F_{p^d})`$-algebra map $`\alpha\colon W(\mathbb F_{p^d})[[X]]\to A_{\inf}`$, where $`\mathbb F_{p^d}=\{x\in O^\flat:x^{p^d}=x\}`$ and $`W(\mathbb F_{p^d})`$ is its ring of $`p`$-typical Witt vectors, a unit $`U\in W(\mathbb F_{p^d})[[X]]^\times`$, an element $`u\in O^\flat`$, and an exponent $`e\in\mathbb N`$. The chart requires $`\alpha(X)=[u]`$ to be a nonunit, where $`[u]`$ is the Teichmüller lift, and $`\alpha(X^eU+p)`$ to be associated to $`\xi`$. Set $`S=\mathrm{im}(\alpha)`$. The scalars in $`S`$ act on $`A_{\inf}`$ by inclusion and on $`B^+`$ through $`\iota_{B^+/A_{\inf}}`$.

For each $`S`$-linear map $`f\colon A_{\inf}\to A_{\inf}`$, we write $`\widehat f\colon B^+\to B^+`$ for an $`S`$-linear map chosen among those satisfying the two conditions below; such maps exist by the [existence result for these extensions](../assets/grh_gap_exists_extend_to_b_plus.md). The chosen map satisfies

```math
\bigl(\forall a\in A_{\inf},\ \widehat f(\iota_{B^+/A_{\inf}}(a))=\iota_{B^+/A_{\inf}}(f(a))\bigr)
\quad\text{and}\quad
\bigl(\forall y\in B^+,\ y\in I\implies \widehat f(y)\in I\bigr).
```

The chosen linear map itself is the value of the definition. The choice may be any map satisfying these two conditions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/ChartScalars.lean#L133-L133)

```lean
/-- For an S-linear map f: A_inf → A_inf, a chosen S_B-linear extension f̂: B^+ → B^+ that maps
the image of A into itself. -/
noncomputable def extendToBPlus f := (c.exists_extendToBPlus f).choose
```
