---
type: lemma
title: "Equivariance of adelic vector coordinates under the rational unitary group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rat_embed, grh_vec_at_point, grh_space_2, grh_std_form_2, grh_to_rat_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ratEmbed_mulVec_vecAtPoint"
  module: "Lib.Adelic.Unitary.SpaceBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceBasic.lean"
  lines: "61-62"
  statement_hash: "64c044fca370"
  proof_hash: "8aa3135c7edb"
---

## Statement

Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign function, and let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`\iota\colon E\to\mathbb A_E`$ for the diagonal adelic embedding determined by these choices. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$, with matrix $`J\in M_n(E)`$ and point $`x=x_V\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x^*\iota(J)x=J_{s,\mathbb A}`$. Here $`\iota(J)`$ is formed entrywise, $`*`$ denotes conjugate transpose, and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity in the finite adelic component. For $`\gamma\in U(J)(E)=\{g\in\mathrm{GL}_n(E):g^*Jg=J\}`$, write $`x_V^{-1}\gamma x_V`$ for its image under the [rational unitary homomorphism](../definitions/grh_rat_embed.md), and for $`y\colon n\to E`$ write $`x_V^{-1}y\in\mathbb A_E^n`$ for its [adelic coordinates at the point](../definitions/grh_vec_at_point.md). For every $`\gamma\in U(J)(E)`$ and every $`y\colon n\to E`$, one has
```math
(x_V^{-1}\gamma x_V)\,(x_V^{-1}y)
=x_V^{-1}(\gamma y)
\qquad\text{in }\mathbb A_E^n.
```
Here the left factor stands for the underlying adelic matrix, and the products with vectors are matrix–vector products over the indicated rings.

## Proof

The underlying matrix of $`x_V^{-1}\gamma x_V`$ is $`x^{-1}\iota(\gamma)x`$, and $`x_V^{-1}y=x^{-1}\iota(y)`$, both formed entrywise. So the left side is $`x^{-1}\iota(\gamma)\iota(y)=x^{-1}\iota(\gamma y)`$, because $`\iota`$ is a ring homomorphism.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceBasic.lean#L61-L62)

```lean
lemma ratEmbed_mulVec_vecAtPoint γ y : (V.ratEmbed γ).mat *ᵥ V.vecAtPoint y =
  V.vecAtPoint (γ *ᵥ y) := by simp
```
