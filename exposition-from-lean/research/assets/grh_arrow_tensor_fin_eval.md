---
type: lemma
title: "Recovering the finite zero term by the arrow tensor map"
status: draft
source:
  kind: note
depends_on: [grh_left_inverse_arrow_tensor, grh_range_arrow_tensor, grh_zero_term_fin_spec, grh_fin_heis_op_mem_finite_part]
uses_definitions: [grh_space_finite_part, grh_arrow_tensor, grh_arrow_pair_fin_eval, grh_arrow_product, grh_zero_term_fin, grh_arrow_pair_splitting, grh_fin_heis_op, grh_stacked_t_fin, grh_weil_data, grh_space_2, grh_grading_2, grh_arrow_pair_2, grh_std_space_2, grh_flip_space, grh_space_hom, grh_flip_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ArrowPair.arrowTensor_finEval"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "171-174"
  statement_hash: "726b118af249"
  proof_hash: "af92d800c561"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',\iota'',X,X',X'',X_0,q`$ be finite sets. Fix sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ on $`\iota,\iota',\iota''`$, respectively, with values in $`\mathbb Z^\times`$, and [framed Hermitian spaces](../definitions/grh_space_2.md) $`V,V',V''`$ with these signs. For $`s,s',s''\in\mathbb N`$ and $`N\in E`$, let $`Y`$, $`Y'`$, and $`Y''`$ be [gradings](../definitions/grh_grading_2.md) of $`V`$, $`V'`$, and $`V''`$ with parameters $`(N,X,s)`$, $`(N,X',s')`$, and $`(N,X_0,s'')`$, respectively. Let $`\mathsf A`$ be an [arrow pair](../definitions/grh_arrow_pair_2.md) for $`(Y,Y',Y'')`$ with model data $`(X'',q)`$.

Write $`\mathcal S(U)`$ for the adelic Heisenberg vacuum model of a framed space $`U`$ and $`\mathcal W_f(U)`$ for its [finite part](../definitions/grh_space_finite_part.md), the complex subspace spanned by the finite Heisenberg translates of the vacuum. For any finite set $`J`$, let $`I_J`$ be the [standard definite space](../definitions/grh_std_space_2.md) over $`E`$ on $`J`$. Use $`U^-`$ for the [opposite framed space](../definitions/grh_flip_space.md), and put $`H=\mathrm{Hom}(V',V^-\oplus V'')`$ and $`H_0=\mathrm{Hom}(I_{X'},I_X^-\oplus I_{X''})`$, using the framed [Hom space](../definitions/grh_space_hom.md) and the [flipped orthogonal sum](../definitions/grh_flip_sum.md).

For every $`\Phi\in\mathcal W_f(\mathrm{Hom}(V,V'))`$ and $`\Psi\in\mathcal W_f(\mathrm{Hom}(V',V''))`$, let $`f\in\mathcal S(H)`$ be the [arrow product](../definitions/grh_arrow_product.md) $`\Phi\star\Psi`$ of their underlying elements, formed by applying the scaled adjoint to the first factor and taking the box product with the second. Let $`t=\mathbf t_{Y,Y',Y''}`$, the [rescaled finite coordinates](../definitions/grh_stacked_t_fin.md) of the stacked map $`(T^*,T')`$ in the frame of $`H`$, scaled by the inverse of the finite idele $`\alpha`$ in the Weil data. Write $`R_t=\varrho_f(t)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) of $`H`$ at $`t`$, and $`Z^{\mathrm{fin}}_{\Sigma_{\mathsf A}}\colon\mathcal S(H)\to\mathcal S(H_0)`$ for the [finite zero-term map](../definitions/grh_zero_term_fin.md) of the [splitting](../definitions/grh_arrow_pair_splitting.md) $`\Sigma_{\mathsf A}`$. Let $`A_0`$ be the [arrow tensor map](../definitions/grh_arrow_tensor.md) $`\star_\otimes`$ for the triple $`(I_X,I_{X'},I_{X''})`$. Then the [finite evaluation](../definitions/grh_arrow_pair_fin_eval.md) $`\mathrm{ev}_{\mathsf A}(f)`$ belongs to the domain of $`A_0`$, namely $`\mathcal W_f(\mathrm{Hom}(I_X,I_{X'}))\otimes_{\mathbb C}\mathcal W_f(\mathrm{Hom}(I_{X'},I_{X''}))`$, and the following equality holds in $`\mathcal S(H_0)`$.

```math
A_0\bigl(\mathrm{ev}_{\mathsf A}(f)\bigr)=Z^{\mathrm{fin}}_{\Sigma_{\mathsf A}}\bigl(R_t(f)\bigr).
```

## Proof

Let $`A`$ be the arrow tensor map for $`(V,V',V'')`$. By its construction as the linear map induced by the arrow product after including the two finite parts in their ambient models, $`A(\Phi\otimes\Psi)=f`$. Thus $`f\in\mathrm{ran} A`$. [The identification of the range of the arrow tensor map](grh_range_arrow_tensor.md) for this triple gives $`\mathrm{ran} A=\mathcal W_f(H)`$, so $`f\in\mathcal W_f(H)`$.

Since [finite Heisenberg operators preserve the finite part](grh_fin_heis_op_mem_finite_part.md), $`R_t(f)\in\mathcal W_f(H)`$. Apply the first assertion of [the preservation of finite parts by the finite zero-term operator](grh_zero_term_fin_spec.md) to $`\Sigma_{\mathsf A}`$ and $`R_t(f)`$. It gives $`g:=Z^{\mathrm{fin}}_{\Sigma_{\mathsf A}}(R_t(f))\in\mathcal W_f(H_0)`$. Now the identification of the range for the standard triple gives $`\mathcal W_f(H_0)=\mathrm{ran} A_0`$. Hence there is a tensor $`u`$ in the domain of $`A_0`$ with $`A_0(u)=g`$.

Let $`L_0`$ be the linear left inverse of $`A_0`$ used in the definition of $`\mathrm{ev}_{\mathsf A}`$. By the definition of finite evaluation, $`\mathrm{ev}_{\mathsf A}(f)=L_0(g)`$. [The left inverse of the arrow tensor map](grh_left_inverse_arrow_tensor.md) for the standard triple gives $`L_0(A_0(u))=u`$. Substituting the chosen preimage of $`g`$ yields

```math
A_0\bigl(\mathrm{ev}_{\mathsf A}(f)\bigr)
=A_0\bigl(L_0(g)\bigr)
=A_0\bigl(L_0(A_0(u))\bigr)
=A_0(u)
=g
=Z^{\mathrm{fin}}_{\Sigma_{\mathsf A}}\bigl(R_t(f)\bigr).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L171-L174)

```lean
lemma ArrowPair.arrowTensor_finEval (Φ Ψ : finitePart _) : arrowTensor (D.finEval (arrowProduct Φ
  Ψ.1)) = zeroTermFin D.splitting (finHeisOp _ (stackedTFin Y Y' Y'') (arrowProduct Φ.1 Ψ)) :=
  Function.LeftInverse.rightInvOn_range leftInverse_arrowTensor (range_arrowTensor.ge
  ((zeroTermFin_spec _).1 _ (finHeisOp_mem_finitePart _ (range_arrowTensor.le ⟨Φ ⊗ₜ Ψ, rfl⟩))))
```
