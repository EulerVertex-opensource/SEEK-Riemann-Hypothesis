---
type: lemma
title: "The pair Weil action preserves box products under direct sums in the source"
status: draft
source:
  kind: note
depends_on: [grh_hom_signs_sum_source, grh_omega_box_prod]
uses_definitions: [grh_pair_weil, grh_space_sum, grh_box_prod, grh_weil_data, grh_space_2, grh_aut_char, grh_space_omega, grh_pair_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_boxProd_source"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "238-241"
  statement_hash: "358f79083f45"
  proof_hash: "d2a6ba3f7a56"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n',n_1,n_2`$ be finite index sets with sign functions $`s',s_1,s_2`$, respectively, valued in $`\mathbb Z^\times=\{\pm1\}`$. Let $`V_i`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n_i,s_i)`$, $`i=1,2`$, and $`T`$ one for $`(E,n',s')`$. Here a space consists of a matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ such that $`x^*Jx`$ is the standard form with diagonal $`s`$ at each infinite place and the identity at the finite places. Write $`V_1\oplus V_2`$ for the space with block-diagonal matrix and frame. Write $`G(E,s)`$ for the adelic unitary group of the standard form for $`s`$.

Let $`a,b,b'\in\widehat{[U(1)]}`$, the group of [continuous circle-valued characters](../definitions/grh_aut_char.md) of the norm-one adeles that are trivial on elements coming from $`E`$. Take $`g_i\in G(E,s_i)`$, $`h\in G(E,s')`$, $`f\in\mathcal S(\mathrm{Hom}(V_1,T))`$, and $`f'\in\mathcal S(\mathrm{Hom}(V_2,T))`$. Here $`\mathcal S`$ denotes the adelic Weil data space. Write $`\omega_{c,d}^{S,T}(g,h)`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{c,d}`$ of the pair $`S,T`$ evaluated at $`(g,h)`$, whose scalar twist is $`c(\det h)d(\det g)^{-1}`$. Let $`\boxtimes`$ be the [box product](../definitions/grh_box_prod.md) for the coordinate bijection
```math
(n'\times n_1)\sqcup(n'\times n_2)\;\longrightarrow\; n'\times(n_1\sqcup n_2),\qquad (i,j)\longmapsto(i,\iota_k(j))\quad(j\in n_k).
```
The Hom signs are $`s'(i)s_k(j)`$ on the $`k`$th block, so this is the sign-compatible box product given by [distributivity of Hom signs over a disjoint union of source indices](grh_hom_signs_sum_source.md). For the block-diagonal element $`g=\mathrm{diag}(g_1,g_2)`$ one has
```math
\omega_{bb',a}^{V_1\oplus V_2,T}(g,h)(f\boxtimes f')
=\bigl(\omega_{b,a}^{V_1,T}(g_1,h)f\bigr)\boxtimes
 \bigl(\omega_{b',a}^{V_2,T}(g_2,h)f'\bigr).
```

## Proof

Put $`H=\mathrm{Hom}(V_1\oplus V_2,T)`$ and $`H_i=\mathrm{Hom}(V_i,T)`$. Write $`u=\rho_{\mathrm{Hom}}(g,h)`$ and $`u_i=\rho_{\mathrm{Hom}}(g_i,h)`$ for the images under the action on the Hom space. In the adelic matrix coordinates, $`\rho_{\mathrm{Hom}}(g,h)`$ acts by $`X\mapsto hXg^{-1}`$, with each group element represented by its standard-form adelic matrix. By the matrix of the block diagonal sum, the matrix of $`g`$ is block diagonal, so its inverse is block diagonal with the inverses of the two blocks. Under the stated coordinate bijection a matrix in $`H`$ has column blocks $`[X_1\;X_2]`$. Thus
```math
h[X_1\;X_2]g^{-1}=[hX_1g_1^{-1}\;hX_2g_2^{-1}].
```
Consequently the matrix of $`u`$, reindexed in both rows and columns by that bijection, has diagonal blocks equal to the matrices of $`u_1,u_2`$ and zero off-diagonal blocks. The sign hypothesis of the [Weil representation on box products for block-diagonal elements](grh_omega_box_prod.md) holds because the Hom sign at $`(i,\iota_k(j))`$ is $`s'(i)s_k(j)`$. Applying that theorem gives
```math
\omega_H(u)(f\boxtimes f')
=\bigl(\omega_{H_1}(u_1)f\bigr)\boxtimes\bigl(\omega_{H_2}(u_2)f'\bigr),
```
where $`\omega_H`$ and $`\omega_{H_i}`$ are the untwisted [Weil representations](../definitions/grh_space_omega.md).

The determinant of $`g`$ is $`\det g_1\det g_2`$ by the matrix of the block diagonal sum and the determinant of a block triangular matrix. The equality holds in the norm-one adelic group because its elements are determined by their underlying adeles. Since $`a`$ is multiplicative and character multiplication is pointwise, the scalar in $`\omega_{bb',a}^{V_1\oplus V_2,T}(g,h)`$, given by the [determinant character](../definitions/grh_pair_char.md), satisfies
```math
(bb')(\det h)a(\det g)^{-1}
=\bigl(b(\det h)a(\det g_1)^{-1}\bigr)
 \bigl(b'(\det h)a(\det g_2)^{-1}\bigr).
```
By complex bilinearity of $`\boxtimes`$, multiplying the untwisted box product by this product of scalars is the same as multiplying its first and second inputs by the respective factors. By the definition of the twisted representations those scaled inputs are precisely the two pair Weil translates on the right-hand side.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L238-L241)

```lean
/-- The Weil action of a pair respects a sum in the first space: on Hom(V₁ ⊕ V₂, T),
ω_{bb',a}(diag(g₁,g₂), h)(f ⊠ f') = ω_{b,a}(g₁,h)f ⊠ ω_{b',a}(g₂,h)f' for data f on
Hom(V₁,T) and f' on Hom(V₂,T). -/
lemma pairWeil_boxProd_source h f f' : pairWeil (V₁.sum V₂) T (b * b') a (.sum (g₁, g₂),
  h) (boxProd homSigns_sum_source f f') = boxProd homSigns_sum_source (pairWeil V₁ T
  b a (g₁, h) f) (pairWeil V₂ T b' a (g₂, h) f') := by
  simp [show (G.sum (g₁, g₂)).det = g₁.det * g₂.det by simp]; rw [omega_boxProd]; module; simp
```
