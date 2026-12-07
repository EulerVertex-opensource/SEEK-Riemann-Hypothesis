---
type: lemma
title: "The dual-pair Weil representation respects box products under a block-diagonal target action"
status: draft
source:
  kind: note
depends_on: [grh_hom_signs_sum_target, grh_omega_box_prod]
uses_definitions: [grh_g_mat, grh_pair_weil, grh_box_prod, grh_weil_data, grh_space_2, grh_aut_char, grh_space_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_boxProd_target"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "246-250"
  statement_hash: "df10822d6804"
  proof_hash: "a42db872aa42"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',n_1,n_2`$ be finite index sets, with sign functions $`s,s',s_1,s_2`$ on the respective sets taking values in $`\mathbb Z^\times=\{\pm1\}`$. Let $`e:n_1\sqcup n_2\to n`$ be a bijection satisfying $`s\circ e=s_1\sqcup s_2`$. Let $`V,V_1,V_2,T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$, $`(E,n_1,s_1)`$, $`(E,n_2,s_2)`$, and $`(E,n',s')`$, respectively. Each such space has a Gram matrix over $`E`$ and an invertible adelic frame in which the Gram matrix is the standard form, with the specified diagonal signs at the infinite places and the identity at the finite places.

Let $`a,b,b'\in\widehat{[U(1)]}`$, the group of [continuous circle-valued characters](../definitions/grh_aut_char.md) of the norm-one adeles that are trivial on the diagonally embedded norm-one elements of $`E`$. For a sign function $`r`$, write $`G(E,r)`$ for the adelic unitary group of the corresponding standard form, and write a group element $`g`$ also for its [adelic matrix](../definitions/grh_g_mat.md). Suppose $`g\in G(E,s)`$, $`g_1\in G(E,s_1)`$, and $`g_2\in G(E,s_2)`$ satisfy

```math
(g)_{e(u),e(v)}=\begin{pmatrix}g_1&0\\0&g_2\end{pmatrix}_{u,v}\qquad(u,v\in n_1\sqcup n_2).
```

Write $`W=\mathrm{Hom}(T,V)`$ and $`W_i=\mathrm{Hom}(T,V_i)`$ for the [Hom spaces](../definitions/grh_space_hom.md). Let $`\boxtimes`$ be the [box product](../definitions/grh_box_prod.md) for the induced splitting $`(n_1\times n')\sqcup(n_2\times n')\to n\times n'`$, which sends $`(i,j)`$ in summand $`k`$ to $`(e(\iota_k i),j)`$, with $`\iota_k`$ the inclusion of $`n_k`$. Write $`\omega^{T,U}_{a,c}`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,c}`$ of the pair $`T,U`$ on the Banach data space $`\mathcal S(\mathrm{Hom}(T,U))`$. Then for every $`h\in G(E,s')`$, $`f\in\mathcal S(W_1)`$, and $`f'\in\mathcal S(W_2)`$,

```math
\omega^{T,V}_{a,bb'}(h,g)(f\boxtimes f')=
\bigl(\omega^{T,V_1}_{a,b}(h,g_1)f\bigr)\boxtimes
\bigl(\omega^{T,V_2}_{a,b'}(h,g_2)f'\bigr).
```

## Proof

After reindexing by the induced splitting, the adelic matrix $`g\otimes(h^{-1})^{\mathsf T}`$ of $`\rho_{\mathrm{Hom}}(h,g)`$ is block diagonal with blocks $`g_k\otimes(h^{-1})^{\mathsf T}`$, the matrices of $`\rho_{\mathrm{Hom}}(h,g_k)`$, and the signs match by the sign rule for Hom spaces under a disjoint-union decomposition of the target; so the untwisted Weil representations respect $`\boxtimes`$ by the box product formula for block-diagonal elements. Since reindexing preserves determinants, $`\det g=\det g_1\det g_2`$, hence the twist $`a(\det g)(bb')(\det h)^{-1}`$ is the product of the twists $`a(\det g_1)b(\det h)^{-1}`$ and $`a(\det g_2)b'(\det h)^{-1}`$, and bilinearity of $`\boxtimes`$ distributes it over the two factors.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L246-L250)

```lean
/-- If g is block diagonal with blocks g₁, g₂ along the splitting e of coordinates, then on
Hom(T,V), ω_{a,bb'}(h,g)(f ⊠ f') = ω_{a,b}(h,g₁)f ⊠ ω_{a,b'}(h,g₂)f' for data f, f' on
Hom(T,V₁), Hom(T,V₂). -/
lemma pairWeil_boxProd_target (H : g.mat.submatrix e e = fromBlocks g₁.mat 0 0 g₂.mat) h f f' :
  pairWeil T V a (b * b') (h, g) (boxProd (homSigns_sum_target hs) f f') = boxProd
  (homSigns_sum_target hs) (pairWeil T V₁ a b (h, g₁) f) (pairWeil T V₂ a b' (h, g₂) f') := by
  simp [show g.det =
    g₁.det * g₂.det by simpa using congr(det $H)]; rw [omega_boxProd]; module; aesop
```
