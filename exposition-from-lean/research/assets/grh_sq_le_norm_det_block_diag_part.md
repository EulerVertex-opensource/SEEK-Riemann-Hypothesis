---
type: lemma
title: "A determinant bound for the sign-block diagonal part of a matrix preserving a diagonal sign form"
status: draft
source:
  kind: note
depends_on: [grh_exists_polar]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sq_le_norm_det_blockDiagPart"
  module: "Lib.General.LinearAlgebra.BlockDiagonalDet"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/BlockDiagonalDet.lean"
  lines: "19-31"
  statement_hash: "809b441ae3c7"
  proof_hash: "2b03dc7a3db3"
---

## Statement

For every finite index set $`n`$, every sign function $`\varepsilon\colon n\to\mathbb Z^\times=\{-1,1\}`$, and every $`g\in U(J)`$ with $`J=\mathrm{diag}(\varepsilon)`$, assume that $`n`$ is nonempty. Here $`U(J)`$ is the group of invertible complex matrices indexed by $`n\times n`$ satisfying $`g^*Jg=J`$. Let $`\mathrm{pr}_{\mathfrak k_{\mathbb C}}(X)`$ be the block-diagonal part of a matrix $`X`$ for $`\varepsilon`$, which retains $`X_{ij}`$ when $`\varepsilon_i=\varepsilon_j`$ and replaces it by zero otherwise. Then

```math
\left(\frac{\|g\|_{2\to2}}{2}\right)^2\leq \left|\det \mathrm{pr}_{\mathfrak k_{\mathbb C}}(g)\right|,
```

where $`\|\cdot\|_{2\to2}`$ is the operator norm induced by the Euclidean norm on $`\mathbb C^n`$ and $`|\cdot|`$ is the complex modulus.

## Proof

By [the polar decomposition](grh_exists_polar.md) in $`U(J)`$, write $`g=kz`$ with $`k\in K_\varepsilon`$, the maximal compact subgroup, and $`z\in U(J)`$ Hermitian positive definite. The matrix $`k`$ is unitary and commutes with $`J`$, by the characterization of $`K_\varepsilon`$ by commuting with the sign matrix and the definition of the algebra $`\mathfrak k_{\varepsilon,\mathbb C}`$ of matrices commuting with $`J`$. Thus, since the block-diagonal part of a product whose left factor commutes with $`J`$ is that factor times the block-diagonal part of the right factor, $`\mathrm{pr}_{\mathfrak k_{\mathbb C}}(g)=k\mathrm{pr}_{\mathfrak k_{\mathbb C}}(z)`$. Unitary left multiplication preserves the Euclidean operator norm, so $`\|g\|_{2\to2}=\|z\|_{2\to2}`$. Also $`|\det k|=1`$, so determinant multiplicativity gives $`|\det \mathrm{pr}_{\mathfrak k_{\mathbb C}}(g)|=|\det \mathrm{pr}_{\mathfrak k_{\mathbb C}}(z)|`$.

By the averaging formula for the block-diagonal part, $`\mathrm{pr}_{\mathfrak k_{\mathbb C}}(z)=\tfrac12(z+JzJ)`$. Since $`z=z^*`$, the inverse formula in $`U(J)`$ gives $`JzJ=z^{-1}`$. Diagonalize $`z`$ in an orthonormal eigenbasis and write its positive eigenvalues as $`(\lambda_a)_{a\in n}`$, counted with multiplicity. In this basis $`z^{-1}`$ has diagonal entries $`\lambda_a^{-1}`$, so

```math
|\det \mathrm{pr}_{\mathfrak k_{\mathbb C}}(z)|=\prod_{a\in n}\frac{\lambda_a+\lambda_a^{-1}}{2}.
```

Each factor is at least $`1`$ because $`\lambda_a+\lambda_a^{-1}-2=(\lambda_a-1)^2/\lambda_a\geq0`$.

Set $`M=\|z\|_{2\to2}`$. In the same orthonormal eigenbasis, the operator norms of $`z`$ and $`z^{-1}`$ are the maxima of $`(\lambda_a)`$ and $`(\lambda_a^{-1})`$, respectively. These maxima are attained because $`n`$ is finite and nonempty. By invariance of the operator norm under inversion in $`U(J)`$, applied to the Hermitian involution $`J`$, the two norms are equal. Hence there are indices $`i,j\in n`$ with $`\lambda_i=M`$ and $`\lambda_j^{-1}=M`$. If $`i=j`$, then $`M=M^{-1}`$ and positivity gives $`M=1`$. The product is then at least $`1\geq(M/2)^2`$. If $`i\ne j`$, the factors at $`i`$ and $`j`$ are each at least $`M/2`$, while every other factor is at least $`1`$. The product is therefore at least $`(M/2)^2`$ in this case as well. Substituting the norm and determinant equalities for $`g`$ proves the bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/BlockDiagonalDet.lean#L19-L31)

```lean
lemma sq_le_norm_det_blockDiagPart [Nonempty n] :
  (‖g.1.1‖ / 2) ^ 2 ≤ ‖(blockDiagPart ε g).det‖ := by
  have ⟨k, z, hz, _⟩ := exists_polar g
  have := (cosh_log <| hz.eigenvalues_pos ·)
  simp_all [-prod_mul_distrib, ← mem_maxCompactU, star, show blockDiagPart ε z =
    hz.1.cfc fun x ↦ 2⁻¹ * (x + x⁻¹) by
    rw [← hz.1.cfc_eq, cfc_const_mul .., cfc_add .., cfc_id' .., cfc_inv_id _]
    simp [blockDiagPart_eq, inv_mat, hz.1.eq, ← ext_iff], norm_mem_unitary_mul, mem_iff,
    ← maxCompactU.coe_inv, IsHermitian.cfc, -conjStarAlgAut_apply, -ofReal_mul]
  have ⟨⟨i, _⟩, j, _⟩ := hz.1.spectrum_real_eq_range_eigenvalues ▸ And.intro
    (norm_mem_spectrum_of_nonneg z.1.1) (spectrum.inv₀_mem (norm_inv z ▸
    norm_mem_spectrum_of_nonneg _ (CFC.inv_nonneg_of_nonneg _)))
  grw [← subset_univ {i, j}, (by simp : ∀ a, ‖a‖ ≤ ‖a‖ + ‖a‖⁻¹)] <;> grind [one_le_cosh, sq]
```
