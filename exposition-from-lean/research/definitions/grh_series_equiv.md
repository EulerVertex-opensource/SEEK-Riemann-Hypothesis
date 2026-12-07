---
type: definition
title: "The power series algebra isomorphism onto the image of a chart"
status: draft
depends_on: [grh_chart_s, grh_lift_chart, grh_eps_root]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart.seriesEquiv"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "183-187"
  statement_hash: "570e07176d65"
  proof_hash: "b77f3b8a619b"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number. Write $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p} \mathcal O_C/p\mathcal O_C`$, where $`\mathcal O_C`$ is the ring of integers of $`\mathbb C_p`$, and put $`A_{\inf}=W(\mathcal O^\flat)`$, with $`W`$ denoting the $`p`$-typical Witt vector functor.

Let $`c`$ be a [chart](grh_lift_chart.md). Its degree $`f`$ is a positive integer. Set $`\mathbb F_{p^f}=\{a\in \mathcal O^\flat:a^{p^f}=a\}`$ and let $`W(\mathbb F_{p^f})`$ be its ring of Witt vectors. The chart has a $`W(\mathbb F_{p^f})`$-algebra map $`\alpha:W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, where the scalar map on $`A_{\inf}`$ is induced by $`\mathbb F_{p^f}\hookrightarrow \mathcal O^\flat`$. The chart also has a unit $`A(X)\in W(\mathbb F_{p^f})[[X]]^\times`$, an element $`\varpi^\flat\in \mathcal O^\flat`$, and a natural number $`e`$. Its conditions are that $`\alpha(X)=[\varpi^\flat]`$ is a nonunit and that $`\alpha(X^eA(X)+p)`$ is associated to the fixed element $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$ of $`A_{\inf}`$, where $`\varepsilon^{1/p}`$ is the [chosen](grh_eps_root.md) $`p`$-th root of $`\varepsilon`$. Here $`[a]`$ denotes the Teichmüller lift, $`A(X)`$ is viewed as a power series in the formula, and $`p`$ is regarded as a constant series in $`W(\mathbb F_{p^f})[[X]]`$.

Let $`S=\alpha(W(\mathbb F_{p^f})[[X]])\subseteq A_{\inf}`$ be the [image subalgebra](grh_chart_s.md). Since $`\alpha`$ is injective, it is an isomorphism onto its image, and we write $`\alpha`$ also for the $`W(\mathbb F_{p^f})`$-algebra isomorphism

```math
\alpha:W(\mathbb F_{p^f})[[X]]\xrightarrow{\sim}S,\qquad F\longmapsto \alpha(F)\text{ regarded as an element of }S.
```

The image of $`F`$ lies in $`S`$ because it is the image of $`F`$ itself. For every $`s\in S`$, the inverse sends $`s`$ to the unique $`F\in W(\mathbb F_{p^f})[[X]]`$ whose image under $`\alpha`$ is the underlying element of $`s`$ in $`A_{\inf}`$. Existence comes from membership in the image and uniqueness from injectivity. These formulas show that the two maps are mutually inverse. The forward map preserves zero, one, addition, multiplication, and the scalar maps from $`W(\mathbb F_{p^f})`$ because it is $`\alpha`$ with codomain restricted to its image.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L183-L187)

```lean
/-- For a chart, the Λ-algebra isomorphism from Λ[[X]] onto S given by the chart's map, which is
injective. -/
def seriesEquiv : (WittFq c.f)⟦X⟧ ≃ₐ[WittFq c.f] c.S := .ofInjective _ (.of_ker _
  fun f h ↦ constantCoeff_divXPowOrder_eq_zero_iff.1 (wittFq_map_residue_injective (by
  obtain _ := c.4, c.not_p_dvd_z, f.X_pow_order_mul_divXPowOrder ▸ h,
    congr(toWittResidue (c.seriesMap $f.divXPowOrder.eq_X_mul_shift_add_const))
  aesop (add simp [seriesMap_X, toWittResidue, z, C_eq_algebraMap, ((residue_eq_zero_iff _).2)]))))
```
