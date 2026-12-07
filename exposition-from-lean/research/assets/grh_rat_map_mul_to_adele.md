---
type: lemma
title: "Compatibility of the adelic matrix in chosen frames with right multiplication"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rat_map, grh_to_adele_2, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ratMap_mul_toAdele"
  module: "Lib.Weil.MixedModel.AdaptedSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdaptedSplitting.lean"
  lines: "25-26"
  statement_hash: "754deef199bf"
  proof_hash: "8d9f039a96a2"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathbb A_E`$ for the product of the complex factors indexed by the infinite places and the finite adele ring of $`E`$. For any matrix $`a`$ over $`E`$, write $`a_{\mathbb A}`$ for its entrywise image under the [diagonal embedding](../definitions/grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$, which uses $`\Phi_w`$ at each infinite place and the canonical map at the finite adeles.

Let $`n,n_0,p`$ be index sets, with $`n`$ and $`n_0`$ finite, and let $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$. Let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, with invertible adelic frame matrices $`x`$ and $`x_0`$, respectively. Each such space consists of a square matrix $`J`$ over $`E`$ and an invertible adelic matrix whose Gram matrix $`x^H J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite adeles, with the corresponding indices and signs for $`V_0`$. For every $`i\in\mathrm{Mat}_{n\times n_0}(E)`$ and $`k\in\mathrm{Mat}_{n_0\times p}(E)`$, one has

```math
\tilde\imath\bigl(x_0^{-1}k_{\mathbb A}\bigr)=x^{-1}(ik)_{\mathbb A},
```

where $`\tilde\imath=x^{-1}i_{\mathbb A}x_0`$ is the [adelic matrix](../definitions/grh_rat_map.md) of $`i`$ in the chosen frames of $`V`$ and $`V_0`$.

## Proof

By associativity and $`x_0x_0^{-1}=I`$, the left-hand side is $`x^{-1}i_{\mathbb A}k_{\mathbb A}`$, and $`i_{\mathbb A}k_{\mathbb A}=(ik)_{\mathbb A}`$ because the entrywise application of the ring homomorphism $`\iota`$ preserves the finite sums of products in a matrix product.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdaptedSplitting.lean#L25-L26)

```lean
@[simp] lemma Space.ratMap_mul_toAdele i (k : Matrix n₀ p E) :
    V.ratMap V₀ i * (V₀.x⁻¹.1 * k.map toAdele) = V.x⁻¹.1 * (i * k).map toAdele := by simp
```
