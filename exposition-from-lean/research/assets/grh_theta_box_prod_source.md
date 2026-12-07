---
type: lemma
title: "Theta factorization for a direct sum in the source of the Hom space"
status: draft
source:
  kind: note
depends_on: [grh_hom_signs_sum_source, grh_theta_box_prod]
uses_definitions: [grh_space_sum, grh_box_prod, grh_space_hom, grh_weil_data, grh_space_2, grh_std_form_2, grh_space_theta, grh_hom_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "theta_boxProd_source"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "232-233"
  statement_hash: "9bc6c5f5cd30"
  proof_hash: "ae5cea0ea980"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n',n_1,n_2`$ be finite index sets with sign functions $`s':n'\to\mathbb Z^\times`$, $`s_1:n_1\to\mathbb Z^\times`$, and $`s_2:n_2\to\mathbb Z^\times`$. Fix [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) $`V_i`$ for $`(E,n_i,s_i)`$, $`i=1,2`$. For every such space $`T`$ for $`(E,n',s')`$, set $`W_i=\mathrm{Hom}(V_i,T)`$ and $`W=\mathrm{Hom}(V_1\oplus V_2,T)`$, using the [Hom space](../definitions/grh_space_hom.md) and the [orthogonal sum](../definitions/grh_space_sum.md). Here a space with sign function $`s`$ has a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ satisfying $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$. The [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

For every $`f\in\mathcal S(W_1)`$ and $`f'\in\mathcal S(W_2)`$, one has

```math
\theta_W(f\boxtimes f')=\theta_{W_1}(f)\,\theta_{W_2}(f').
```

Here $`\mathcal S(U)`$ is the $`L^1`$ reproducing Banach model of the adelic Heisenberg datum for the signs of $`U`$, and $`\theta_U`$ is the complex-valued [theta functional](../definitions/grh_space_theta.md). The [box product](../definitions/grh_box_prod.md) $`\boxtimes`$ is taken for the sign-compatible bijection $`(n'\times n_1)\sqcup(n'\times n_2)\to n'\times(n_1\sqcup n_2)`$ sending the copy of $`(r,j)`$ in summand $`i`$ to $`(r,\iota_i(j))`$, where $`\iota_i`$ is the corresponding disjoint-union inclusion.

## Proof

Write $`d`$ for the displayed bijection. The sign on $`W`$ at $`(r,\iota_i(j))`$ is $`s'(r)s_i(j)`$ by the definition of the [product sign vector](../definitions/grh_hom_signs.md) and the concatenation of the source signs. This is the sign on $`W_i`$ at $`(r,j)`$. Thus the pullback of the signs of $`W`$ by $`d`$ is the concatenation of the signs of $`W_1`$ and $`W_2`$. This is precisely [distributivity of Hom signs over a disjoint union of source indices](grh_hom_signs_sum_source.md).

It remains to verify the adelic frame hypothesis of the [factorization of the theta functional on box products](grh_theta_box_prod.md). By the definition of the Hom space, the frame of $`\mathrm{Hom}(S,T)`$ is $`x_T\otimes(x_S^{-1})^{\mathsf T}`$, with $`\otimes`$ denoting the Kronecker product. By the definitions of the orthogonal sum and of the block diagonal matrix, the frame of $`V_1\oplus V_2`$ is $`\mathrm{diag}(x_{V_1},x_{V_2})`$. Its inverse is $`\mathrm{diag}(x_{V_1}^{-1},x_{V_2}^{-1})`$, as multiplication in either order gives the identity block by block. Transposition preserves this block structure and transposes each diagonal block.

Now pull back the rows and columns of $`x_W`$ along $`d`$. For a row $`(r,j)`$ in summand $`i`$ and a column $`(t,k)`$ in summand $`\ell`$, the resulting entry is $`(x_T)_{r,t}`$ times the entry of $`(x_{V_1\oplus V_2}^{-1})^{\mathsf T}`$ at $`(\iota_i(j),\iota_\ell(k))`$. This is zero when $`i\ne\ell`$. When $`i=\ell`$, it is $`(x_T)_{r,t}(x_{V_i}^{-1})_{k,j}`$, the corresponding entry of $`x_{W_i}`$. Consequently the reindexed frame is exactly $`\mathrm{diag}(x_{W_1},x_{W_2})`$. Applying the factorization on box products with this frame identity and the sign identity above gives the required equality for $`f`$ and $`f'`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L232-L233)

```lean
/-- For data f on Hom(V₁,T) and f' on Hom(V₂,T), the theta functional of Hom(V₁ ⊕ V₂, T) at f ⊠
f' equals θ(f)θ(f'). -/
lemma theta_boxProd_source f f' : ((V₁.sum V₂).hom T).θ (boxProd homSigns_sum_source f f') =
    (V₁.hom T).θ f * (V₂.hom T).θ f' := theta_boxProd _ (by simp [Space.hom, Space.sum, blockGL]) ..
```
