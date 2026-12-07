---
type: lemma
title: "Integrality of the Bessel frame pairings"
status: draft
source:
  kind: note
depends_on: [grh_frame_gram_term_position, grh_is_unimodular_lat_middle, grh_is_int_matrix_term_position]
uses_definitions: [grh_frame_products, grh_filling_classes, grh_g_res, grh_terms_over, grh_term_position, grh_lat_middle, grh_bessel_frame, grh_form_frame_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.isIntegral_frameProducts"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "315-317"
  statement_hash: "d062981bfb5e"
  proof_hash: "be05baeca1ba"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`S`$ be filling data for $`E`$ and $`\mathfrak s`$. Write $`h`$ for the Hermitian form over $`E`$ whose standard Gram matrix has $`\rho`$ hyperbolic pairs and middle block $`\mathrm{diag}(1_{\kappa},-N)`$, where $`N`$ is the prime of $`S`$. Let $`(f_a)_{a\in\{0,\ldots,\rho\}}=(e_1,\ldots,e_\rho,z)`$ be the Bessel frame. Fix $`\gamma\in G_S(E)`$, the unitary group of $`h`$, classes $`c,c'\in \mathcal C_S`$, and $`r\in \mathsf G_S`$. Here $`\mathcal C_S`$ is the [double-coset set](../definitions/grh_filling_classes.md) for the standard unitary space on $`\kappa`$, with the finite-adelic image of its rational unitary group on the left and the column level on the right. The [residue group](../definitions/grh_g_res.md) $`\mathsf G_S`$ is the product, over $`i\in\{0,1\}`$ and $`w\in \mathcal P_i`$, the set of chosen places over the $`i`$-th level prime, of the general linear groups on the full Bessel index set over the residue fields at $`w`$.

Assume $`\gamma\in \mathcal T(c,r,c')`$, the set of [terms over](../definitions/grh_terms_over.md) $`(c,r,c')`$. Thus its finite adelic position $`h_c^{-1}\gamma_fh_{c'}`$, written in the lattice basis, belongs to the lattice stabilizer and reduces to $`r`$ at the chosen places. Then for every $`a,b\in\{0,\ldots,\rho\}`$, the pairing $`h(f_a,\gamma f_b)`$ is integral over $`\mathbb Z`$.

## Proof

Let $`\mathbb A_{E,f}`$ be the finite adele ring, let $`\widehat{\mathcal O}_E`$ be its subring of adeles integral at every finite place, and let $`\iota:E\to\mathbb A_{E,f}`$ be the canonical embedding. Write $`P`$ for the matrix of the [term position](../definitions/grh_term_position.md) $`\mathrm{pos}_S(c,c',\gamma)`$ and $`J=J_{T}`$ for the full split Gram matrix in the lattice basis, with middle block the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) $`T=T^{\mathrm{lat}}_{S,\mathbb A_{E,f}}`$. By [the unimodularity of the middle lattice Gram matrix](grh_is_unimodular_lat_middle.md) over $`\widehat{\mathcal O}_E`$, and since the split Gram matrix of a unimodular middle block is unimodular, the matrix $`J`$ is unimodular over $`\widehat{\mathcal O}_E`$. In particular its entries lie in $`\widehat{\mathcal O}_E`$. The membership hypothesis gives the same entrywise integrality for $`P`$ by [the entrywise integrality of the term position](grh_is_int_matrix_term_position.md). Each entry of $`JP`$ is a finite sum of products of entries of $`J`$ and $`P`$, so it lies in the subring $`\widehat{\mathcal O}_E`$, by the closure of integral matrices under products.

Write $`\beta=f_{\mathfrak s}`$ for the [Bessel frame](../definitions/grh_bessel_frame.md), the map from the frame index set into the full Bessel index set. By the definition of the [frame Gram matrix](../definitions/grh_form_frame_gram.md) $`Z_T`$, the $`(a,b)`$ entry of the finite adelic frame Gram matrix $`Z_T(P)`$ is $`(JP)_{\beta(a),\beta(b)}`$. [The frame Gram matrix of a term position](grh_frame_gram_term_position.md), evaluated at $`(a,b)`$ and using the definition of the entrywise embedding of matrices into the finite adeles, gives

```math
(JP)_{\beta(a),\beta(b)}=\iota\bigl(h(f_a,\gamma f_b)\bigr).
```

The left side lies in $`\widehat{\mathcal O}_E`$. By the integrality criterion for diagonal finite adeles, an element of $`E`$ is integral over $`\mathbb Z`$ exactly when its image under $`\iota`$ lies in $`\widehat{\mathcal O}_E`$. Applying this to the pairing proves the claim for every $`a,b`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L315-L317)

```lean
lemma isIntegral_frameProducts : IsIntegral ℤ (S.frameProducts γ a b) := by
  simpa using congr($frameGram_termPosition a b).subst
    (S.isUnimodular_latMiddle.splitGram.isIntMatrix.mul (termsOver.isIntMatrix_termPosition k) _ _)
```
