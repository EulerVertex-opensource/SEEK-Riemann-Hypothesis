---
type: lemma
title: "Left multiplication by an embedded middle-block unitary preserves the operator norm"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_embed_h]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_embedH_mul"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "184-185"
  statement_hash: "21a7d974b540"
  proof_hash: "82fd4d7ba0a5"
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Use the whole-space basis indexed in blocks by $`\{0,\ldots,\varrho-1\}`$, $`\kappa`$, the singleton for $`z`$, and a second copy of $`\{0,\ldots,\varrho-1\}`$. Let $`J_{T_1}`$ be the Hermitian Gram matrix that pairs the two outer blocks by identity matrices and has middle block $`\mathrm{diag}(I_\kappa,-1)`$. For every $`u\in G_1=\{g\in\mathrm{GL}(\mathbb C):g^*J_{T_1}g=J_{T_1}\}`$ on this basis and every $`h\in U(I_\kappa)`$ over $`\mathbb C`$, let the [embedding](../definitions/grh_embed_h.md) $`\iota_{\mathfrak s,1}(h)`$ act as $`h`$ on the $`\kappa`$-block and as the identity on the other blocks. Then
```math
\bigl\|\iota_{\mathfrak s,1}(h)u\bigr\|_{2\to2}=\|u\|_{2\to2},
```
where both norms are the Euclidean operator norms of the underlying complex matrices.

## Proof

The matrix of $`\iota_{\mathfrak s,1}(h)`$ is block diagonal with blocks $`I`$, $`h`$, $`1`$, $`I`$, hence unitary for the standard inner product. Left multiplication by a unitary matrix preserves the Euclidean norm of every vector, and therefore the operator norm.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L184-L185)

```lean
lemma norm_embedH_mul h : ‖(embedH h * u).1.1‖ = ‖u.1.1‖ := CStarRing.norm_mem_unitary_mul _
    (by simp [unitary, star, ← U.inv_val_eq_conjTranspose])
```
