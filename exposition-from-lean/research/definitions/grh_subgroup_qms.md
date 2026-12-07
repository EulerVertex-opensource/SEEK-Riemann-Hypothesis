---
type: definition
title: "Cutoff-weighted measure for a subgroup action"
status: draft
depends_on: [grh_orbit_measure, grh_is_cutoff, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Subgroup.qms"
  module: "Lib.General.Measure.SubgroupIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/SubgroupIntegral.lean"
  lines: "46-47"
  statement_hash: "d115516c002c"
  proof_hash: "9efcd97d33e6"
---

## Statement

Let $`G`$ be a group equipped with a measurable space structure, let $`N\le G`$ be a subgroup, and let $`\mu`$ be a measure on $`G`$. Equip $`N`$ with the induced measurable space structure and its counting measure $`\#_N`$. It acts on $`G`$ by left multiplication, $`(n,x)\mapsto nx`$.

Choose $`\beta\colon G\to[0,\infty]`$ by a choice operator for the [cutoff property](grh_is_cutoff.md) that $`\beta`$ is measurable and that, for every $`x\in G`$,

```math
\int_N^{-} \beta(nx)\,d\#_N(n)=1.
```

The zero function belongs to the function space, so item 21 of the [total-function conventions](grh_formalization_conventions.md) applies. If a cutoff exists, the chosen function satisfies the cutoff property. If no function satisfies this property, the choice operator supplies an unspecified function $`G\to[0,\infty]`$. We write $`\beta_N\mu`$ for $`\mu`$ with density $`\beta`$; it is the [orbit measure](grh_orbit_measure.md) $`\beta_\nu\mu`$ for $`\nu=\#_N`$ and the action of $`N`$ on $`G`$ by left multiplication. Thus for every measurable $`A\subseteq G`$,

```math
(\beta_N\mu)(A)=\int_A^{-} \beta(x)\,d\mu(x).
```

Here $`\int^{-}`$ denotes the lower Lebesgue integral. The orbit section $`n\mapsto\beta(nx)`$ need not be measurable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/SubgroupIntegral.lean#L46-L47)

```lean
/-- The measure `orbitMeasure` on G for counting measure on the subgroup N and μ on G: μ weighted by
a chosen cutoff, computing integrals over N\G. -/
@[to_additive] noncomputable abbrev Subgroup.qms [MeasurableSpace G]
    (μ : Measure G := by volume_tac) := orbitMeasure (@Measure.count N _) μ
```
