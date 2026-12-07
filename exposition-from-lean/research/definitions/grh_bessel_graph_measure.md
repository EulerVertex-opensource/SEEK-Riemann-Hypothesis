---
type: definition
title: "Pushforward measure on the Bessel graph"
status: draft
depends_on: [grh_bessel_haar, grh_bessel_graph_chart, grh_haar_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.besselGraphMeasure"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "51-51"
  statement_hash: "a300941007bb"
  proof_hash: "ce2fafa51f0a"
uses_definitions: []
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`G_1`$ be the complex unitary group of the Hermitian space with $`\varrho`$ hyperbolic planes, the identity form on $`X_0`$ with basis indexed by $`\kappa`$, and a vector $`z`$ of norm $`-1`$ orthogonal to $`X_0`$ and the hyperbolic planes. Write $`\mathsf U`$ for its Bessel unipotent subgroup, consisting of the block upper triangular elements of $`G_1`$ with identity diagonal blocks for the levels $`i`$, $`\varrho`$, and $`2\varrho-i`$ on the first, middle, and last basis blocks, respectively. In the outer blocks, $`0\le i<\varrho`$.

Let $`U(\kappa)=\{h\in\mathrm{GL}_{\kappa}(\mathbb C):h^*h=I_\kappa\}`$, and let $`\iota(h)`$ be the element of $`G_1`$ acting by $`h`$ on $`X_0`$ and by the identity on the other basis vectors. The Bessel graph and its [chart](grh_bessel_graph_chart.md) are

```math
\mathrm{Gr}_{\mathfrak s}=\{(g,h)\in G_1\times U(\kappa):\iota(h)^{-1}g\in\mathsf U\},
\qquad
\phi_{\mathfrak s}\colon\mathsf U\times U(\kappa)\longrightarrow \mathrm{Gr}_{\mathfrak s},\quad
\phi_{\mathfrak s}(u,h)=(\iota(h)u,h).
```

Let $`du_{\mathfrak s}`$ be the [pushforward measure on the Bessel unipotent subgroup](grh_bessel_haar.md), and let $`d\mu_{I_\kappa}`$ be the [Cayley-chart measure](grh_haar_u.md) on $`U(\kappa)`$ at the identity matrix $`I_\kappa`$, which is the standard measure on $`U(\kappa)`$. We write $`\nu_{\mathfrak s}`$ for the measure on $`\mathrm{Gr}_{\mathfrak s}`$ defined by

```math
\nu_{\mathfrak s}=(\phi_{\mathfrak s})_*\bigl(du_{\mathfrak s}\otimes d\mu_{I_\kappa}\bigr).
```

Thus for each measurable set $`A\subseteq \mathrm{Gr}_{\mathfrak s}`$, $`\nu_{\mathfrak s}(A)=(du_{\mathfrak s}\otimes d\mu_{I_\kappa})(\{(u,h)\in\mathsf U\times U(\kappa):(\iota(h)u,h)\in A\})`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/BesselExistence.lean#L51-L51)

```lean
/-- The measure on S = `Shape.besselGraph` that is the image, under (u, h) ↦ (hu, h), of the
product of `Shape.besselHaar` on 𝖴 and the compact dual measure on U(κ). -/
noncomputable def Shape.besselGraphMeasure := (𝔰.besselHaar.prod volume).map 𝔰.besselGraphChart
```
