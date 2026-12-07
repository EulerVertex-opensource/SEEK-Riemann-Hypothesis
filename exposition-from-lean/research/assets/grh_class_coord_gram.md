---
type: lemma
title: "Gram pairing in finite adelic class coordinates"
status: draft
source:
  kind: note
depends_on: [grh_map_split_gram_rat_middle, grh_class_coord_conj_split_gram]
uses_definitions: [grh_class_coord, grh_lat_middle, grh_rat_gram, grh_filling_classes, grh_filling_class_basis, grh_rat_middle, grh_af, grh_fin_adele_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classCoord_gram"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "102-104"
  statement_hash: "40a40a828e31"
  proof_hash: "e5930cbae279"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and write $`A=\mathbb A_{E,f}`$ for its ring of finite adeles. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`\sigma`$ and $`\tau`$ be arbitrary index sets. Put $`M=\kappa\sqcup\{z\}`$ and $`B=\{0,\ldots,\rho-1\}\sqcup(M\sqcup\{0,\ldots,\rho-1\})`$.

Let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$. For any $`c\in \mathcal C_S`$, the [double-coset set](../definitions/grh_filling_classes.md) $`\Gamma_f\backslash G_f/K_c`$ for the standard unitary space on $`\kappa`$ with column level $`K_c`$ of $`S`$, let $`B_c^{-1}`$ be the [coordinate matrix of the class](../definitions/grh_class_coord.md) $`c`$. This is the inverse of the [class basis matrix](../definitions/grh_filling_class_basis.md) $`B_c`$, viewed as a $`B\times B`$ matrix over $`A`$. Write $`G_{\mathrm{lat}}`$ for the split Gram matrix of the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,A}`$, and $`J_S`$ for the [Gram matrix](../definitions/grh_rat_gram.md) over $`E`$ in the split basis, the split Gram matrix of the [standard middle Gram matrix](../definitions/grh_rat_middle.md) $`T_{S,E}`$. In each split Gram matrix the two outer blocks pair by the identity, and the indicated middle form occupies the middle diagonal block. Write $`\iota`$ for the entrywise embedding of matrices over $`E`$ into matrices over $`A`$, and write $`\dagger`$ for conjugate transpose with respect to the involution on the coefficient ring.

For every $`t\in\mathrm{Mat}_{B,\sigma}(E)`$ and $`t'\in\mathrm{Mat}_{B,\tau}(E)`$, the following equality holds in $`\mathrm{Mat}_{\sigma,\tau}(A)`$.

```math
(B_c^{-1}\iota(t))^\dagger G_{\mathrm{lat}}(B_c^{-1}\iota(t'))
=\iota(t^\dagger J_St').
```

## Proof

By [the pullback of the lattice Gram matrix by the class coordinate matrix](grh_class_coord_conj_split_gram.md), the matrix $`(B_c^{-1})^\dagger G_{\mathrm{lat}}B_c^{-1}`$ is the split Gram matrix of $`T_{S,A}`$. By [the preservation of the split Gram matrix by entrywise ring maps](grh_map_split_gram_rat_middle.md) applied to the canonical ring homomorphism $`E\to A`$, that same split Gram matrix is $`\iota(J_S)`$. Also, the compatibility of the entrywise embedding with conjugate transpose gives $`\iota(t)^\dagger=\iota(t^\dagger)`$.

Every matrix product here sums over the finite index set $`B`$. Applying the embedding to an entry of a product therefore takes the finite sum of products to the corresponding finite sum of products of images. Thus $`\iota`$ preserves these matrix products. Conjugate transpose reverses products because the involution reverses scalar factors and preserves finite sums. Using this rule, matrix associativity, and the preceding identities gives

```math
\begin{aligned}
(B_c^{-1}\iota(t))^\dagger G_{\mathrm{lat}}(B_c^{-1}\iota(t'))
&=\iota(t)^\dagger((B_c^{-1})^\dagger G_{\mathrm{lat}}B_c^{-1})\iota(t')\\
&=\iota(t^\dagger)\,\iota(J_S)\,\iota(t')\\
&=\iota(t^\dagger J_St').
\end{aligned}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L102-L104)

```lean
lemma classCoord_gram : (S.classCoord c * finAdeleMat t)ᴴ * (S.latMiddle (𝔸f E)).splitGram *
  (S.classCoord c * finAdeleMat t') = finAdeleMat (tᴴ * S.ratGram * t') := by
    simp [map_splitGram_ratMiddle, ← classCoord_conj_splitGram c]
```
