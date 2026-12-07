---
type: definition
title: "The Bessel Graph Homeomorphism"
status: draft
depends_on: [grh_bessel_graph, grh_embed_h, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.besselGraphChart"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "45-47"
  statement_hash: "5850c2308b5f"
  proof_hash: "0639e9d875fd"
uses_definitions: []
---

## Statement

Fix a shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`G_1`$ be the complex unitary group of the form with $`\varrho`$ hyperbolic pairs $`(e_j,e_j^*)`$, the identity form on the summand $`X_0`$ indexed by $`\kappa`$, and Gram entry $`-1`$ on the remaining basis vector $`z`$. Thus $`G_1`$ consists of the invertible matrices $`g`$ satisfying $`g^*Jg=J`$ for this Gram matrix $`J`$, where $`g^*`$ denotes conjugate transpose. Let $`U(\kappa)=\{h\in\mathrm{GL}_\kappa(\mathbb C):h^*h=I\}`$, and write $`\iota(h)=\iota_{\mathfrak s,1}(h)`$ for the element of $`G_1`$ that acts by $`h`$ on $`X_0`$ and fixes the other basis vectors ([the embedding](grh_embed_h.md) of $`U(\kappa)`$ into $`G_1`$).

Let $`\mathsf U`$ be the [block unitriangular subgroup](grh_bessel_u.md) of $`G_1`$, consisting of block upper triangular matrices with identity diagonal blocks, with blocks ordered by increasing level. The level is $`j`$ on $`e_j`$, $`\varrho`$ on $`X_0\oplus\mathbb Cz`$, and $`2\varrho-j`$ on $`e_j^*`$, with $`0\le j<\varrho`$. Give the groups their inherited topologies, and give the [Bessel graph](grh_bessel_graph.md) the subspace topology from $`G_1\times U(\kappa)`$:

```math
\mathrm{Gr}_{\mathfrak s}=\{(g,h)\in G_1\times U(\kappa):\iota(h)^{-1}g\in\mathsf U\}.
```

We write $`\phi_{\mathfrak s}\colon\mathsf U\times U(\kappa)\to\mathrm{Gr}_{\mathfrak s}`$ for the Bessel graph chart, the homeomorphism with forward and inverse maps

```math
\phi_{\mathfrak s}(u,h)=(\iota(h)u,h),\qquad \phi_{\mathfrak s}^{-1}(g,h)=(\iota(h)^{-1}g,h).
```

The forward map uses the inclusion $`\mathsf U\subseteq G_1`$ and lands in $`\mathrm{Gr}_{\mathfrak s}`$ because $`\iota(h)^{-1}(\iota(h)u)=u`$. The inverse uses the graph membership condition to regard its first coordinate as an element of $`\mathsf U`$. It is required that $`\phi_{\mathfrak s}^{-1}\circ\phi_{\mathfrak s}=\mathrm{id}_{\mathsf U\times U(\kappa)}`$ and $`\phi_{\mathfrak s}\circ\phi_{\mathfrak s}^{-1}=\mathrm{id}_{\mathrm{Gr}_{\mathfrak s}}`$, both of which hold by cancellation in $`G_1`$. It is also required that the two maps are continuous for the indicated product and subspace topologies, which follows from the continuity of the block embedding $`\iota`$, of group multiplication and inversion, and of the coordinate projections.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/BesselExistence.lean#L45-L47)

```lean
/-- The homeomorphism 𝖴 × U(κ) → S (S = `Shape.besselGraph`) sending (u, h) to the pair (hu, h). -/
@[simps!] noncomputable def Shape.besselGraphChart :=
  (.mk ⟨fun q ↦ ⟨(embedH q.2 * q.1.1, q.2), by simp [besselGraph]⟩,
  fun s ↦ (⟨_, s.2⟩, s.1.2), by simp_intro _, by simp_intro _⟩ : besselU × _ ≃ₜ 𝔰.besselGraph)
```
