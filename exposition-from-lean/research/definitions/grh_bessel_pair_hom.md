---
type: definition
title: "Bessel graph homomorphism in a sign frame"
status: draft
depends_on: [grh_bessel_graph, grh_frame_equiv_2, grh_embed_h, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselPairHom"
  module: "New.DiscreteSeries.BesselExistence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/BesselExistence.lean"
  lines: "91-93"
  statement_hash: "aad657b1ed97"
  proof_hash: "bec354768509"
uses_definitions: [grh_u_sign]
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`B=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ be its Bessel index set. The Gram matrix $`J_1`$ pairs the two outer blocks by the identity, has the identity on the middle summand $`X_0`$ indexed by $`\kappa`$, and has entry $`-1`$ at $`z`$. For a complex Gram matrix $`J`$, write $`U(J)`$ for the group of invertible complex matrices $`a`$ satisfying $`a^*Ja=J`$, where $`*`$ denotes conjugate transpose. Set $`G_1=U(J_1)`$, the complex unitary group of the shape, and write $`U(I_\kappa)`$ for the unitary group of the identity matrix on $`\kappa`$.

The [Bessel graph](grh_bessel_graph.md) of $`\mathfrak s`$ is the subgroup
```math
\mathrm{Gr}_{\mathfrak s}=\{(g,k)\in G_1\times U(I_\kappa):\iota_{\mathfrak s,1}(k)^{-1}g\in\mathsf U\}.
```
Here $`\iota_{\mathfrak s,1}(k)`$ [acts](grh_embed_h.md) by $`k`$ on $`X_0`$ and by the identity on the other basis vectors. The subgroup $`\mathsf U`$ consists of elements of $`G_1`$ that are block upper triangular for the [levels](grh_fi_level.md) and have identity diagonal blocks.

Fix a sign function $`\varepsilon:B\to\{1,-1\}`$, and let $`D_\varepsilon=\mathrm{diag}(\varepsilon)`$ with its entries viewed in $`\mathbb C`$. Fix a frame for $`\mathfrak s`$ with signs $`\varepsilon`$. Its matrix $`p\in\mathrm{GL}_B(\mathbb C)`$ satisfies $`p^*J_1p=D_\varepsilon`$ and is unitary for the identity Gram matrix, so $`p^*p=I_B`$. For each $`x\in G_1`$, we write $`j_x`$ for the homomorphism
```math
j_x:\mathrm{Gr}_{\mathfrak s}\longrightarrow U(D_\varepsilon)\times U(I_\kappa),\qquad (g,k)\longmapsto\bigl(p^{-1}x^{-1}gxp,\,k\bigr).
```
The first component applies conjugation by $`x^{-1}`$ and then the [change of frame](grh_frame_equiv_2.md) $`a\mapsto p^{-1}ap`$ into the sign-unitary group. The second component is the identity on matrices, viewing $`U(I_\kappa)`$ as the sign-unitary group for the constant sign $`+1`$ on $`\kappa`$. The homomorphism is the restriction of this product homomorphism to the Bessel graph. Its identity and multiplication laws follow from those of conjugation and the inclusion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/BesselExistence.lean#L91-L93)

```lean
/-- For x in `Shape.G₁`, the homomorphism (g, k) ↦ (p⁻¹x⁻¹gxp, k) from `Shape.besselGraph` to U(diag
ε) × U(κ), where p is a basis with Gram matrix diag ε. -/
noncomputable def besselPairHom (x : 𝔰.G₁) : 𝔰.besselGraph →* USign ε × @USign 𝔰.κ _ 1 :=
  .domRestrict (.prodMap (.comp (frameEquiv (ε := ε)) (MulAut.conj x⁻¹).toMonoidHom)
  (inclusion (by simp [USign]))) _
```
