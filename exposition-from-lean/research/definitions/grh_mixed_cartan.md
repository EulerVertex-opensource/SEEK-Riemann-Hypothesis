---
type: definition
title: "Chosen integral mixed Cartan embedding"
status: draft
depends_on: [grh_weyl_index, grh_weyl_gram, grh_mixed_cartan_embedding, grh_schur_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mixedCartan"
  module: "Lib.GLn.Dual.MixedCartan"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Dual/MixedCartan.lean"
  lines: "47-47"
  statement_hash: "1cc456a9b272"
  proof_hash: "88b22b451019"
uses_definitions: []
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets, put $`d=|n|`$, and let $`k_+,k_-\colon\Phi\times\mathbb N\to\mathbb N`$. Define the mixed column multiplicity function by

```math
\ell(\tau,i)=k_+(\tau,i)+k_-(\tau,\max(d-i,0)).
```

Write $`I_\kappa=I_{n,\kappa}`$ for the [index set](grh_weyl_index.md) of families of chosen standard fillings, and $`G_\kappa=G_{n,\kappa}`$ for the integral [Weyl Gram matrix](grh_weyl_gram.md). We write $`M_{k_+,k_-}`$ for a [mixed Cartan embedding](grh_mixed_cartan_embedding.md) for $`(n,k_+,k_-,\ell)`$, fixed once by choice among all such embeddings, [which exist](../assets/grh_nonempty_mixed_cartan_embedding.md). Abbreviating its matrix to $`M`$, the chosen embedding has the following properties.

1. $`M`$ is an integer matrix with rows indexed by $`I_{k_+}\times I_{k_-}`$ and columns indexed by $`I_\ell`$.
2. An integral left-inverse property. There exists an integer matrix $`L`$ with rows indexed by $`I_\ell`$ and columns indexed by $`I_{k_+}\times I_{k_-}`$ such that $`LM=\mathrm{Id}_{I_\ell}`$.
3. The Gram identity

   $`\displaystyle M_{k_+,k_-}^{\mathsf T}(G_{k_+}\otimes G_{k_-})M_{k_+,k_-}=G_\ell,`$

   where $`\otimes`$ denotes the Kronecker product.
4. For every field $`R`$ of characteristic zero, let $`M_R`$ denote the entrywise image of $`M`$ in $`R`$. Use a fixed enumeration $`e\colon n\to\{0,\dots,d-1\}`$. For $`p\colon\{0,\dots,d-1\}\to\mathbb N`$, let $`v_\kappa(p)`$ be the vector obtained by evaluating the basis minor products indexed by $`I_\kappa`$ on the array whose entry at $`((\tau,a),i)`$ is $`1`$ if $`p(e(a))=i`$ and $`0`$ otherwise. Put $`p_{\mathrm{id}}(j)=j`$ and $`p_{\mathrm{rev}}(j)=d-1-j`$, viewed as natural numbers for $`0\le j< d`$. The top-vector identity is

   $`\displaystyle \bigl(M_Rv_\ell(p_{\mathrm{id}})\bigr)_{(a,b)} =\bigl(v_{k_+}(p_{\mathrm{id}})\bigr)_a\,\bigl(v_{k_-}(p_{\mathrm{rev}})\bigr)_b \qquad((a,b)\in I_{k_+}\times I_{k_-}).`$

   This is the column-stacked vectorization of the outer product with $`v_{k_-}(p_{\mathrm{rev}})`$ as the column factor and $`v_{k_+}(p_{\mathrm{id}})`$ as the row factor.
5. For every field $`R`$ of characteristic zero, every family $`g=(g_\tau)_{\tau\in\Phi}`$ of invertible $`n\times n`$ matrices over $`R`$, and every column vector $`x\in R^{I_\ell}`$, the intertwining identity is

   $`\displaystyle M_R\left[\left(\prod_{\tau\in\Phi}\det(g_\tau)^{e_\tau}\right)S_\ell(g)\right]x =\left[S_{k_+}(g)\otimes S_{k_-}\bigl(((g_\tau^{-1})^{\mathsf T})_{\tau\in\Phi}\bigr)\right](M_Rx), \qquad e_\tau=-\sum_{1\le i< d}k_-(\tau,i)\in\mathbb Z.`$

   Here $`S_\kappa`$ is the [Schur matrix](grh_schur_2.md) for $`\kappa`$, the sum is over natural numbers, and the determinant powers use integer exponents.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Dual/MixedCartan.lean#L47-L47)

```lean
/-- A chosen element of `PolyRep.MixedCartanEmbedding` for l = `mixedWeight` n kp km: an integral
map Δ_l → Δ_kp ⊗ Δ_km together with its laws. -/
noncomputable def mixedCartan := (nonempty_mixedCartanEmbedding n kp km).some
```
