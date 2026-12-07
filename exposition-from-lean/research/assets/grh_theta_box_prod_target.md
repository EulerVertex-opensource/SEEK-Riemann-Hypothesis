---
type: lemma
title: "Theta factorization on Hom spaces under a block-diagonal target splitting"
status: draft
source:
  kind: note
depends_on: [grh_hom_signs_sum_target, grh_theta_box_prod]
uses_definitions: [grh_space_hom, grh_box_prod, grh_weil_data, grh_std_form_2, grh_space_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "theta_boxProd_target"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "226-228"
  statement_hash: "c508af3cdbdb"
  proof_hash: "9408619f9b3e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',n_1,n_2`$ be finite index sets, with sign functions $`s,s',s_1,s_2`$ on the respective sets taking values in $`\mathbb Z^\times=\{\pm1\}`$. Let $`e:n_1\sqcup n_2\to n`$ be a bijection satisfying $`s\circ e=s_1\sqcup s_2`$, where the function on the right restricts to $`s_i`$ on the $`i`$-th summand.

Let $`V,V_1,V_2,T`$ be pointed Hermitian spaces over $`E`$ with index and sign data $`(n,s),(n_1,s_1),(n_2,s_2),(n',s')`$, respectively. For such a space $`W`$ with data $`(I,r)`$, write $`J_W`$ for its Gram matrix over $`E`$ and $`x_W`$ for its invertible adelic frame. The defining relation is $`x_W^*J_W^{\mathbb A}x_W=J_{r,\mathbb A}`$, where $`J_W^{\mathbb A}`$ is obtained by applying the diagonal embedding $`E\to\mathbb A_E`$ entrywise, and the [standard form](../definitions/grh_std_form_2.md) $`J_{r,\mathbb A}`$ is $`\mathrm{diag}(r)`$ at every infinite place and the identity at the finite places. Suppose that reindexing the rows and columns of $`x_V`$ by $`e`$ gives

```math
x_V[e,e]=\begin{pmatrix}x_{V_1}&0\\0&x_{V_2}\end{pmatrix}.
```

For $`W=V,V_1,V_2`$, write $`H_W=\mathrm{Hom}(T,W)`$ for the pointed [Hom space](../definitions/grh_space_hom.md). If $`W`$ has index and sign data $`(I,r)`$, then $`H_W`$ has index set $`I\times n'`$, sign $`(i,a)\mapsto r(i)s'(a)`$, Gram matrix $`J_W\otimes (J_T^{-1})^{\mathsf T}`$, and adelic frame $`x_W\otimes (x_T^{-1})^{\mathsf T}`$. Let $`\widetilde e:(n_1\times n')\sqcup(n_2\times n')\to n\times n'`$ send $`\iota_i(u,a)`$ to $`(e(\iota_i u),a)`$, where $`\iota_i`$ denotes the relevant summand inclusion. For every $`f\in\mathcal S(H_{V_1})`$ and $`f'\in\mathcal S(H_{V_2})`$, the adelic Heisenberg model spaces of these pointed spaces,

```math
\theta_{H_V}\bigl(f\boxtimes_{\widetilde e}f'\bigr)
=\theta_{H_{V_1}}(f)\,\theta_{H_{V_2}}(f').
```

Here $`\boxtimes_{\widetilde e}`$ is the [box product](../definitions/grh_box_prod.md) for this coordinate splitting, and $`\theta_{H_W}`$ is the complex-valued [theta functional](../definitions/grh_space_theta.md).

## Proof

The map $`\widetilde e`$ preserves the signs, since $`s(e(\iota_iu))s'(a)=s_i(u)s'(a)`$, and reindexing the frame $`x_V\otimes(x_T^{-1})^{\mathsf T}`$ of $`H_V`$ by $`\widetilde e`$ gives the block-diagonal matrix with blocks $`x_{V_i}\otimes(x_T^{-1})^{\mathsf T}`$, the frames of $`H_{V_i}`$, by the block hypothesis on $`x_V`$ and the entry formula for Kronecker products. The [factorization of the theta functional on box products](./grh_theta_box_prod.md), applied to $`H_V,H_{V_1},H_{V_2}`$ and $`\widetilde e`$, then gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L226-L228)

```lean
/-- If the point of V is, along the splitting e of coordinates, the block diagonal sum of those
of V₁ and V₂, then θ(f ⊠ f') on Hom(T,V) equals θ(f)θ(f') for data f, f' on Hom(T,V₁),
Hom(T,V₂). -/
lemma theta_boxProd_target (h : V.x.1.submatrix e e = fromBlocks V₁.x 0 0 V₂.x) f f' :
  (T.hom V).θ (boxProd (homSigns_sum_target hs)
  f f') = (T.hom V₁).θ f * (T.hom V₂).θ f' := theta_boxProd _ (by simp_all [Space.hom]) ..
```
