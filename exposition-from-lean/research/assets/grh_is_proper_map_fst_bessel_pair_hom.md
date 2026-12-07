---
type: lemma
title: "Properness of the first component of the Bessel pair homomorphism"
status: draft
source:
  kind: note
depends_on: [grh_bessel_graph_closed_and_haar, grh_mem_bessel_u]
uses_definitions: [grh_frame_2, grh_bessel_pair_hom, grh_frame_equiv_2, grh_bessel_index, grh_bessel_u, grh_fi_level, grh_bessel_graph]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isProperMap_fst_besselPairHom"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "177-179"
  statement_hash: "845271f3cd2a"
  proof_hash: "cf0015865c09"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Write $`I_{\mathrm{Bessel}}`$ for the [Bessel basis index set](../definitions/grh_bessel_index.md), the disjoint union of two copies of $`\{0,\dots,\varrho-1\}`$ and the middle index set $`\kappa\sqcup\{z\}`$. Let $`J_1`$ be the complex Gram matrix on $`I_{\mathrm{Bessel}}`$ with $`\varrho`$ hyperbolic pairs, the identity on the $`\kappa`$ block, and entry $`-1`$ at $`z`$. For a complex matrix $`J`$, write $`U(J)`$ for the group of invertible matrices $`g`$ satisfying $`g^*Jg=J`$, where $`g^*`$ is the conjugate transpose. Put $`G_1=U(J_1)`$ and $`K=U(1_\kappa)`$, where $`1_\kappa`$ is the identity matrix on $`\kappa`$.

Let $`\varepsilon\colon I_{\mathrm{Bessel}}\to\mathbb Z^\times`$ be a sign function and fix a frame for $`(\mathfrak s,\varepsilon)`$. Its matrix $`p\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(\mathbb C)`$ satisfies $`p^*p=1`$ and $`p^*J_1p=D_\varepsilon`$, where $`D_\varepsilon=\mathrm{diag}(\varepsilon)`$ has the signs viewed as complex numbers. Let $`\mathsf U\le G_1`$ be the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) for the form with Gram matrix $`J_1`$, given by the block upper triangular condition for the [levels](../definitions/grh_fi_level.md) of the indices, with identity diagonal blocks. For $`k\in K`$, let $`\iota(k)\in G_1`$ act by $`k`$ on the $`\kappa`$ block and by the identity on the other basis vectors. Equip the [Bessel graph](../definitions/grh_bessel_graph.md)

```math
\mathrm{Gr}_{\mathfrak s}=\{(g,k)\in G_1\times K:\iota(k)^{-1}g\in\mathsf U\}
```

with the subspace topology. For every $`x\in G_1`$, the first component of the [Bessel pair homomorphism](../definitions/grh_bessel_pair_hom.md) $`j_x`$,

```math
\mathrm{Gr}_{\mathfrak s}\longrightarrow U(D_\varepsilon),\qquad (g,k)\longmapsto p^{-1}x^{-1}gxp,
```

is a proper map.

## Proof

The matrix realization of $`K`$ is closed by the equation $`k^*k=1_\kappa`$ and lies in the compact product of closed unit disks indexed by $`\kappa\times\kappa`$, since each column has norm one. Hence $`K`$ is compact. Since $`K`$ is compact, the first projection $`G_1\times K\to G_1`$ is proper. By the [entrywise membership criterion](grh_mem_bessel_u.md) for the complex split form with Gram matrix $`J_1`$, the equations $`u_{ij}=\delta_{ij}`$ for $`\mathrm{lev}(j)\le \mathrm{lev}(i)`$ define $`\mathsf U`$ by finitely many closed conditions on the matrix entries. For the given shape, $`\mathrm{Gr}_{\mathfrak s}`$ is the preimage of $`\mathsf U`$ under the continuous map $`(g,k)\mapsto\iota(k)^{-1}g`$, because the block embedding, inversion, and multiplication are continuous. Thus [part 1 of the Bessel graph lemma](grh_bessel_graph_closed_and_haar.md) gives closedness in $`G_1\times K`$. Thus the restriction of a proper map to a closed subset makes the restricted projection $`\pi_1|_{\mathrm{Gr}_{\mathfrak s}}\colon \mathrm{Gr}_{\mathfrak s}\to G_1`$ proper.

Conjugation by $`x^{-1}`$ maps $`G_1`$ to itself and is a homeomorphism. Its inverse is conjugation by $`x`$. The map $`a\mapsto p^{-1}ap`$ is the homeomorphism underlying the [frame isomorphism](../definitions/grh_frame_equiv_2.md) $`p^{-1}(\cdot)\,p`$. Indeed, the frame identity gives

```math
(p^{-1}ap)^*D_\varepsilon(p^{-1}ap)=p^*a^*J_1ap.
```

For $`a\in G_1`$ the right-hand side is $`D_\varepsilon`$, and conjugation by $`p`$ gives the inverse from $`U(D_\varepsilon)`$ to $`G_1`$. Both conjugations by fixed matrices are continuous in the matrix group topologies. The composite homeomorphism $`G_1\to U(D_\varepsilon)`$ therefore sends $`g`$ to $`p^{-1}x^{-1}gxp`$ and is proper, as every homeomorphism is. By the formula for $`j_x`$, its first component is precisely this homeomorphism composed with $`\pi_1|_{\mathrm{Gr}_{\mathfrak s}}`$. A composition of proper maps is proper.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/BesselExistence.lean#L177-L179)

```lean
lemma isProperMap_fst_besselPairHom {𝔰 ε} [Frame 𝔰 ε] (x : 𝔰.G₁) : IsProperMap
  ((MonoidHom.fst ..).comp (besselPairHom x)) := ((Homeomorph.smul (x⁻¹ : ConjAct _)).trans
  frameEquiv.toHomeomorph).isProperMap.comp (isProperMap_fst_of_compactSpace.restrict inferInstance)
```
