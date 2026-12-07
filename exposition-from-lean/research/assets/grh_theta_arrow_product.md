---
type: lemma
title: "Factorization of the theta functional on the arrow product"
status: draft
source:
  kind: note
depends_on: [grh_exists_pair_theta_flip, grh_star_norm_neg_one_mul_self, grh_theta_box_prod_target, grh_hom_signs_sum_target]
uses_definitions: [grh_arrow_product, grh_space_hom, grh_flip_space, grh_pair_theta, grh_weil_data, grh_space_2, grh_space_theta, grh_norm_neg_one, grh_flip_idele, grh_std_map, grh_flip_coords, grh_pair_weil, grh_space_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "theta_arrowProduct"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "112-115"
  statement_hash: "3782db1181e9"
  proof_hash: "2fd2dfa58847"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I,I',I''`$ be finite index sets with sign functions $`s,s',s''`$, respectively, taking values in $`\mathbb Z^\times=\{\pm1\}`$. Let $`V,V',V''`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with these indices and signs. For an index set $`K`$ and sign function $`r`$, such a space consists of a matrix $`J\in\mathrm{Mat}_{K\times K}(E)`$ and a frame $`x\in\mathrm{GL}_K(\mathbb A_E)`$ such that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(r)`$ at every infinite place and the identity on the finite adeles. Here $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, with $`V_E^\infty`$ the set of infinite places of $`E`$, and $`J_{\mathbb A_E}`$ is obtained via the diagonal embedding using the chosen complex embeddings.

Write $`\mathrm{Hom}(S,T)`$ for the framed [Hom space](../definitions/grh_space_hom.md), with Gram matrix $`J_T\otimes J_S^{-\mathsf T}`$ and frame $`x_T\otimes x_S^{-\mathsf T}`$. Write $`\mathcal S(H)`$ for the complex adelic Heisenberg vacuum model of a framed space $`H`$ and $`\theta_H\colon\mathcal S(H)\to\mathbb C`$ for its fixed [theta functional](../definitions/grh_space_theta.md). Let $`V^-`$ be the [opposite space](../definitions/grh_flip_space.md) of $`V`$, with Gram matrix $`-J_V`$, signs $`-s`$, and frame $`\overline{\mathfrak f_{\varepsilon,1}}\,x_V`$, where $`\varepsilon`$ is the [chosen integral finite adele unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$. The [flip idele](../definitions/grh_flip_idele.md) $`\mathfrak f_{\varepsilon,1}`$ has infinite components $`1`$ and finite part $`\varepsilon\alpha/\bar\alpha`$ for the finite idele $`\alpha`$ of the Weil datum. The sum $`V^-\oplus V''`$ has block-diagonal Gram matrix and frame on $`I\sqcup I''`$.

Let $`F\colon\mathcal S(\mathrm{Hom}(V,V'))\to\mathcal S(\mathrm{Hom}(V',V^-))`$ be the complex-linear [transport](../definitions/grh_std_map.md) along the [adelic coordinate flip](../definitions/grh_flip_coords.md) for this $`\varepsilon`$ and the opposite signs. The [arrow product](../definitions/grh_arrow_product.md) $`f\star f'`$ is the box product of $`Ff`$ and $`f'`$ for the target decomposition $`V^-\oplus V''`$. There exists $`z\in\mathbb C^\times`$ such that for every $`f\in\mathcal S(\mathrm{Hom}(V,V'))`$ and every $`f'\in\mathcal S(\mathrm{Hom}(V',V''))`$,

```math
\theta_{\mathrm{Hom}(V',V^-\oplus V'')}\bigl(f\star f'\bigr)
=z\,\bigl(\theta_{\mathrm{Hom}(V,V')}(f)\,\theta_{\mathrm{Hom}(V',V'')}(f')\bigr).
```

## Proof

Apply [the flip of the two spaces in the adelic theta kernel](grh_exists_pair_theta_flip.md) with original space $`V`$, partner $`V'`$, flipped space $`V^-`$, and the unit $`\varepsilon`$. The required equation $`\bar\varepsilon\varepsilon=-1`$ is [the norm identity](grh_star_norm_neg_one_mul_self.md) for $`\varepsilon`$. The signs of $`V^-`$ are $`-s`$ by definition. Take the comparison element $`l`$ to be the identity of the standard adelic unitary group for those signs. Since the matrix of $`l`$ is the identity, the required frame equation is $`x_{V^-}=\overline{\mathfrak f_{\varepsilon,1}}\,x_V`$, which is the defining frame formula of $`V^-`$.

Take the fixed character $`b`$ in the flip theorem to be the trivial automorphic character. The theorem gives a complex number $`z`$ of modulus $`1`$ before quantifying over the remaining character and the datum $`f`$. In the resulting identity, take the remaining character to be trivial and all three group arguments to be their respective identities. The compatibility condition on their matrices then reads $`1=1\cdot1`$. For any two character parameters, the [pair theta kernel](../definitions/grh_pair_theta.md) $`\theta^{S,T}_{a,b}(f)`$ at the identity of the product group is the underlying theta functional evaluated at $`f`$, because the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$ is a monoid homomorphism and its identity operator fixes every datum. This applies also to the twisted character parameters on the flipped side. The transport in the flip theorem is exactly $`F`$, so for every $`f`$ we obtain

```math
\theta_{\mathrm{Hom}(V',V^-)}(Ff)
=z\,\theta_{\mathrm{Hom}(V,V')}(f).
```

For the [theta factorization under a block-diagonal target splitting](grh_theta_box_prod_target.md), take the common source to be $`V'`$ and the two target summands to be $`V^-`$ and $`V''`$. The target signs are the concatenation of the signs of the two summands, and the target frame is the block-diagonal sum of their frames by the definition of the [orthogonal sum](../definitions/grh_space_sum.md). The source factor $`I'`$ remains fixed when the target coordinates are split. Each Hom sign is the product of a target sign and a source sign, so under the canonical bijection $`(I\sqcup I'')\times I'\cong(I\times I')\sqcup(I''\times I')`$ the Hom signs restrict to those of the respective summands, as in the [compatibility of Hom signs with a decomposition of the target](grh_hom_signs_sum_target.md). Thus the theta factorization gives

```math
\theta_{\mathrm{Hom}(V',V^-\oplus V'')}\bigl(f\star f'\bigr)
=\theta_{\mathrm{Hom}(V',V^-)}(Ff)\,\theta_{\mathrm{Hom}(V',V'')}(f').
```

Substituting the flip identity and associating complex multiplication gives the claimed equality for all $`f,f'`$. The same $`z`$ works throughout, and $`|z|=1`$ ensures $`z\ne0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L112-L115)

```lean
lemma theta_arrowProduct : ∃ z ≠ 0, ∀ f f', θ _ (arrowProduct f f') =
  z * ((V.hom V').θ f * (V'.hom V'').θ f') := (exists_pairTheta_flip star_normNegOne_mul_self rfl V
  V' (flipSpace V) 1 (by simp) 1).imp fun _ ↦ .imp (by aesop) fun H f
  _ ↦ by erw [theta_boxProd_target rfl _ rfl]; specialize H 1 f 1 1 1; simp_all [pairTheta, field]
```
