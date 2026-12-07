---
type: lemma
title: "Closedness of the Bessel graph and the measure of open and compact sets"
status: draft
source:
  kind: note
depends_on: [grh_bessel_graph_measure_is_mul_right_invariant, grh_mem_bessel_u, grh_is_unimodular_haar_of_free_entries, grh_bessel_s_le_normalizer_bessel_u, grh_injective_free_entries_bessel_u, grh_measure_preserving_free_entries_bessel_haar, grh_is_haar_measure_haar_u]
uses_definitions: [grh_shape_2, grh_shape_j1, grh_embed_h, grh_bessel_u, grh_bessel_graph, grh_bessel_graph_chart, grh_bessel_graph_measure, grh_bessel_haar, grh_haar_u, grh_fi_level]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "instIsClosedProdSubtypeGeneralLinearGroupBesselIndexComplexMemSubgroupG₁κUOfNatMatrixCoeBesselGraph"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "39-57"
---

## Statement

**Setting.** Fix a [shape](../definitions/grh_shape_2.md) $`(\varrho,\kappa,k_0)`$. Let $`G_1=U(J_1)`$ for the [complex Gram matrix](../definitions/grh_shape_j1.md) with $`\varrho`$ hyperbolic planes and middle block $`\mathrm{diag}(I_\kappa,-1)`$. Write $`K=U(I_\kappa)`$, $`\iota:K\to G_1`$ for the [embedding acting](../definitions/grh_embed_h.md) on the $`\kappa`$ coordinates, and $`\mathsf U`$ for the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md). The [Bessel graph](../definitions/grh_bessel_graph.md) $`\Gamma`$ and its [chart](../definitions/grh_bessel_graph_chart.md) are
```math
\Gamma=\{(g,k)\in G_1\times K:\iota(k)^{-1}g\in\mathsf U\},
\qquad \phi:\mathsf U\times K\longrightarrow\Gamma,\quad (u,k)\longmapsto(\iota(k)u,k).
```
Give $`\Gamma`$ the subspace topology. Its [measure](../definitions/grh_bessel_graph_measure.md) is $`\nu=\phi_*(du\otimes dk)`$, where $`du`$ is the specified [unipotent measure](../definitions/grh_bessel_haar.md) and $`dk`$ is the [Cayley-chart measure](../definitions/grh_haar_u.md) on $`K`$.

1. The underlying set of $`\Gamma`$ is closed in $`G_1\times K`$.

2. Every nonempty open subset $`O`$ of $`\Gamma`$ satisfies $`\nu(O)>0`$.

3. Every compact subset $`C`$ of $`\Gamma`$ satisfies $`\nu(C)<\infty`$.

For right translations on $`\Gamma`$, use [right invariance of the Bessel graph measure](grh_bessel_graph_measure_is_mul_right_invariant.md).

## Proof

1. By the [entrywise criterion](grh_mem_bessel_u.md), $`\mathsf U`$ is cut out inside $`G_1`$ by $`u_{ij}=\delta_{ij}`$ for the pairs with $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$, where $`\mathrm{lev}`$ is the [block level](../definitions/grh_fi_level.md). Each equation defines a closed set by continuity of matrix entries. Their intersection is closed, and its inverse image under the continuous map $`(g,k)\mapsto\iota(k)^{-1}g`$ is precisely $`\Gamma`$.

2. The [free-entry Haar criterion](grh_is_unimodular_haar_of_free_entries.md) applies to $`du`$ by the entrywise criterion, [normalization](grh_bessel_s_le_normalizer_bessel_u.md) of $`\mathsf U`$ by the Bessel subgroup, [injectivity of the free entries](grh_injective_free_entries_bessel_u.md), and their [measure-preserving property](grh_measure_preserving_free_entries_bessel_haar.md). The compact factor carries its [Haar measure](grh_is_haar_measure_haar_u.md). Both factor measures are positive on nonempty open sets, so their product is positive on each nonempty open rectangle. Since $`\phi`$ is continuous and onto, $`\phi^{-1}(O)`$ is open and nonempty and contains such a rectangle.

3. The same Haar properties give finiteness on compact sets in both factors. Since $`\phi`$ is a homeomorphism, $`\phi^{-1}(C)`$ is compact. It lies in the product of its compact projections, which has finite product measure. The definition of $`\nu`$ gives the result.

## Formalization

[Pinned Lean source, lines 39–40](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/BesselExistence.lean#L39-L40)

```lean
instance : IsClosed (SetLike.coe 𝔰.besselGraph) :=
  (isClosed_of_entries_eq_one mem_besselU).preimage_of_continuous
```

[Pinned Lean source, lines 53–57](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/BesselExistence.lean#L53-L57)

```lean
instance : 𝔰.besselGraphMeasure.IsOpenPosMeasure :=
  𝔰.besselGraphChart.2.isOpenPosMeasure_map 𝔰.besselGraphChart.surjective

instance Shape.besselGraphMeasure_finiteOnCompacts :
  IsFiniteMeasureOnCompacts 𝔰.besselGraphMeasure := Measure.IsFiniteMeasureOnCompacts.map ..
```
