---
type: lemma
title: "Dimension of the link of a unitary element"
status: draft
source:
  kind: note
depends_on: [grh_mem_link_iff_orthogonal]
uses_definitions: [grh_filling_g_2, grh_link_2, grh_shape_k, grh_link_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.finrank_link"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "90-96"
  statement_hash: "e7e692803603"
  proof_hash: "6a05f07d54c9"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a shape with $`\varrho`$ hyperbolic pairs, finite middle index set $`\kappa`$ for $`X_0`$, and distinguished index $`k_0\in\kappa`$. Put $`k=|\kappa|`$ and let $`S`$ be a filling of shape $`\mathfrak{s}`$ over $`E`$. Write $`W=E^\kappa\oplus Ez`$ and $`T=\mathrm{diag}(I_\kappa,-N)`$ for the Gram matrix on $`W`$, with the prime $`N`$ of $`S`$ viewed in $`E`$.

Let $`V`$ be the orthogonal sum of $`W`$ and the $`\varrho`$ hyperbolic planes, with isotropic basis vectors $`e_i,e_i^*`$ paired by $`\langle e_i,e_j^*\rangle=\delta_{ij}`$. Let $`X`$ be the span of the $`e_i`$, and let $`\pi_W`$ be projection onto the middle summand. For every $`\gamma\in G_S(E)`$, the [unitary group](../definitions/grh_filling_g_2.md) of this form on $`V`$, consider the [link](../definitions/grh_link_2.md)

```math
\mathrm{link}_T(\gamma)=\{(\pi_W y,\pi_W(\gamma^{-1}y)):y\in X^\perp\cap(\gamma X)^\perp\}\subseteq W\oplus W.
```

Then $`\dim_E \mathrm{link}_T(\gamma)=k+1`$.

## Proof

Fix $`\gamma`$ and put $`L=\mathrm{link}_T(\gamma)`$ and $`J=\mathrm{diag}(T,-T)=T\oplus(-T)`$, the [Gram matrix of the difference of the two middle forms](../definitions/grh_link_form.md) on $`W\oplus W`$. The matrix $`J`$ is invertible. Indeed, $`N`$ is prime, so its image in the characteristic-zero field $`E`$ is nonzero. The diagonal entries of $`J`$ are $`1`$, $`-N`$, $`-1`$, and $`N`$ on the corresponding blocks, all nonzero.

By the existence of a left-invertible basis matrix for every subspace, choose a matrix $`A`$ with column span $`L`$ and a left inverse $`B`$, so $`BA=I`$. If $`r`$ is the number of columns of $`A`$, the map $`u\mapsto Au`$ is injective because $`BAu=u`$. Its image is $`L`$, so $`\dim_E L=r`$.

Consider $`F\colon W\oplus W\to E^r`$ given by $`F(p)=A^*Jp`$, where $`^*`$ denotes conjugate transpose. Taking conjugate transposes in $`BA=I`$ gives $`A^*B^*=I`$. Hence for every $`u\in E^r`$,

```math
F(J^{-1}B^*u)=A^*B^*u=u,
```

so $`F`$ is surjective. Since [the link equals its orthogonal complement](grh_mem_link_iff_orthogonal.md), a vector $`p`$ belongs to $`L`$ exactly when $`q^*Jp=0`$ for every $`q\in L`$. Each such $`q`$ has the form $`Au`$. The identity $`(Au)^*Jp=u^*A^*Jp`$ shows that $`F(p)=0`$ implies all these pairings vanish. Conversely, if all the pairings vanish, taking $`u`$ to be each coordinate vector shows that every coordinate of $`A^*Jp`$ vanishes. Thus $`\ker F=L`$.

Rank–nullity now gives

```math
2(k+1)=\dim_E(W\oplus W)=\dim_E\mathrm{im}F+\dim_E\ker F=r+r.
```

Cancelling the factor of two yields $`\dim_E L=k+1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L90-L96)

```lean
lemma finrank_link (γ : S.G E) : finrank E (link γ) = 𝔰.k + 1 := by
  obtain ⟨v, ⟨⟩, e⟩ := exists_basis_matrix (link γ)
  have := (vᴴ * S.linkForm).mulVecLin.finrank_range_add_finrank_ker
  rw [LinearMap.range_eq_top.2 (⟨S.linkForm⁻¹ *ᵥ ‹_›ᴴ *ᵥ ·, by simp_all [middleGram, det_neg,
          ← conjTranspose_mul]⟩), (_ : LinearMap.ker _ = link γ)] at this; simp_all [← two_mul]
  ext; rw [mem_link_iff_orthogonal]; simp [← e, star_mulVec_dotProduct]
  simp [star_dotProduct _ (_ *ᵥ _), dotProduct_eq_zero_iff]
```
