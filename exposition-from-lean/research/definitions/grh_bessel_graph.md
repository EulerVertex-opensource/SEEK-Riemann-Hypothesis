---
type: definition
title: "The Bessel Graph Subgroup"
status: draft
depends_on: [grh_embed_h]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.besselGraph"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "34-37"
  statement_hash: "3307f32f6277"
  proof_hash: "52a79c1cdf5a"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`X_0=\mathbb C^\kappa`$. Let $`G_1`$ be the complex unitary group of the Hermitian space with $`\varrho`$ hyperbolic pairs $`(e_i,e_i^*)`$ indexed by $`0\le i<\varrho`$ and middle summand $`X_0\oplus\mathbb Cz`$. The hyperbolic pairs have identity pairing between the two isotropic blocks, and the middle Gram matrix is $`\mathrm{diag}(I_\kappa,-1)`$. Write $`U(\kappa)=\{h\in\mathrm{GL}_\kappa(\mathbb C):h^*h=I_\kappa\}`$, where $`h^*`$ is the conjugate transpose. Let $`\iota=\iota_{\mathfrak s,1}\colon U(\kappa)\to G_1`$ be the [embedding](grh_embed_h.md) acting by $`h`$ on $`X_0`$ and fixing $`z`$ and every $`e_i,e_i^*`$. Let $`\mathsf U`$ be the subgroup of $`G_1`$ consisting of block upper triangular matrices with identity diagonal blocks for the level function that assigns $`i`$ to $`e_i`$, $`\varrho`$ to every middle basis vector, and $`2\varrho-i`$ to $`e_i^*`$. Blocks are ordered by increasing level.

We write $`\mathrm{Gr}_{\mathfrak s}`$ for the Bessel graph, the subgroup of $`G_1\times U(\kappa)`$ with underlying set

```math
\{(g,h)\in G_1\times U(\kappa): \iota(h)^{-1}g\in\mathsf U\}.
```

The product group operations are componentwise. The set contains the identity $`(1,1)`$, since $`\iota(1)^{-1}1=1\in\mathsf U`$. For the remaining subgroup laws it suffices to check closure under $`ab^{-1}`$. For elements $`a=(g,h)`$ and $`b=(g',h')`$ of the set, put $`u=\iota(h)^{-1}g`$ and $`v=\iota(h')^{-1}g'`$. The membership test for $`ab^{-1}=(gg'^{-1},hh'^{-1})`$ is

```math
\iota(hh'^{-1})^{-1}gg'^{-1}=\iota(h')uv^{-1}\iota(h')^{-1}\in\mathsf U.
```

Here $`uv^{-1}\in\mathsf U`$ by the subgroup laws. The facts that [the middle unitary group maps into the Bessel subgroup](../assets/grh_to_bessel_h_mem.md) and that [the floor group is contained in the unitriangular group](../assets/grh_mem_unitri_group_of_mem_floor_group.md) place $`\iota(h')`$ in the Bessel subgroup, and the fact that [the Bessel subgroup normalizes](../assets/grh_bessel_s_le_normalizer_bessel_u.md) $`\mathsf U`$ gives the required conjugation closure.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/BesselExistence.lean#L34-L37)

```lean
/-- The group S = H𝖴 as a graph: the pairs (g, h) in G₁ × U(κ) with h⁻¹g in the unipotent group
𝖴, h embedded in G₁ by `embedH`. -/
noncomputable def Shape.besselGraph : Subgroup (𝔰.G₁ × U (1 : Matrix 𝔰.κ _ ℂ)) := .ofDiv
    {s | (embedH s.2)⁻¹ * s.1 ∈ besselU} ⟨1, by simp⟩ fun _ a t b ↦ by
  simpa [mul_assoc] using (besselS_le_normalizer_besselU
    (mem_unitriGroup_of_mem_floorGroup (toBesselH_mem t.2)) _).1 (mul_mem a (inv_mem b))
```
