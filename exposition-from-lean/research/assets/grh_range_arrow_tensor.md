---
type: lemma
title: "The range of the arrow tensor map is the target finite part"
status: draft
source:
  kind: note
depends_on: [grh_arrow_product_vac_elem, grh_fin_heis_op_arrow_product]
uses_definitions: [grh_arrow_tensor, grh_space_hom, grh_flip_sum, grh_space_finite_part, grh_arrow_product, grh_norm_neg_one, grh_mat_to_vec, grh_vec_to_mat, grh_weil_data, grh_space_2, grh_flip_space, grh_fin_heis_op, grh_semichar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "range_arrowTensor"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "145-149"
  statement_hash: "86d910428283"
  proof_hash: "5f81d7c00c79"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Let $`I,I',I''`$ be finite index sets with sign functions $`s,s',s''`$ to $`\mathbb Z^\times`$, respectively. Let $`V,V',V''`$ be arbitrary [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ on these respective index sets with these signs. In each space the adelic frame carries the Gram matrix to the diagonal matrix of the given signs at every infinite place and to the identity at the finite places.

Write $`X=\mathrm{Hom}(V,V')`$, $`Y=\mathrm{Hom}(V',V'')`$, and $`Z=\mathrm{Hom}(V',V^-\oplus V'')`$, using the [Hom space](../definitions/grh_space_hom.md). Here the [flipped orthogonal sum](../definitions/grh_flip_sum.md) $`V^-\oplus V''`$ is the orthogonal sum of the [opposite space](../definitions/grh_flip_space.md) $`V^-`$ of $`V`$ and $`V''`$. For such a space $`W`$, let $`\mathcal S(W)`$ be its adelic Weil model and let $`\mathcal W_f(W)`$ be the complex linear span in $`\mathcal S(W)`$ of all finite Heisenberg translates of its vacuum. The [arrow tensor map](../definitions/grh_arrow_tensor.md) $`\star_\otimes\colon \mathcal W_f(X)\otimes_{\mathbb C}\mathcal W_f(Y)\to\mathcal S(Z)`$ is the linearization of the [arrow product](../definitions/grh_arrow_product.md) $`\star`$ on these two subspaces. Its range satisfies

```math
\mathrm{im}(\star_\otimes)=\mathcal W_f(Z)
```

as complex linear subspaces of $`\mathcal S(Z)`$.

## Proof

Put $`R=\mathbb A_{E,f}`$ and let $`\varepsilon\in R^\times`$ be the image of the [chosen integral finite-adelic unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$. Write $`\varphi^\circ_W`$ for the vacuum of $`W`$, and $`\varrho^W_f(w)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) of $`W`$ at a vector $`w`$ of finite adeles on the index set of $`W`$. The index sets of $`X,Y,Z`$ are respectively $`I'\times I`$, $`I''\times I'`$, and $`(I\sqcup I'')\times I'`$. For a finite-adelic vector $`y`$ on the last set, define vectors $`L_y`$ on $`I'\times I`$ and $`D_y`$ on $`I''\times I'`$ by

```math
L_y(i',i)=y(i,i'),\qquad D_y(i'',i')=y(i'',i'),
```

where $`i\in I`$ and $`i''\in I''`$ are viewed in the two summands of $`I\sqcup I''`$. Let $`\sigma(y)=\mathrm{sc}(L_y)^2`$, with the [semicharacter](../definitions/grh_semichar.md) $`\mathrm{sc}`$ taken on $`I'\times I`$. The [finite Heisenberg action on the arrow product](grh_fin_heis_op_arrow_product.md), applied to $`\varphi^\circ_X`$ and $`\varphi^\circ_Y`$, and the equality $`\varphi^\circ_X\star\varphi^\circ_Y=\varphi^\circ_Z`$ from [the arrow product of two vacuum vectors](grh_arrow_product_vac_elem.md) give

```math
\varrho^Z_f(y)\varphi^\circ_Z=\sigma(y)\,\bigl(\varrho^X_f(\varepsilon\,\overline{L_y})\varphi^\circ_X\bigr)\star\bigl(\varrho^Y_f(D_y)\varphi^\circ_Y\bigr),
```

where conjugation on $`R`$ acts entrywise. The scalar $`\sigma(y)`$ is nonzero by the nonvanishing of the semicharacter.

Write $`M=\mathrm{im}(\star_\otimes)`$. By the definition of the tensor map, its value on a pure tensor $`a\otimes b`$ is $`a\star b`$. Pure tensors span the algebraic tensor product, and $`\mathcal W_f(X)`$ and $`\mathcal W_f(Y)`$ are the spans of their respective translates $`\varrho^X_f(u)\varphi^\circ_X`$ and $`\varrho^Y_f(v)\varphi^\circ_Y`$. By expanding each factor of a pure tensor as a finite linear combination of these translates and using bilinearity, we obtain

```math
M=\mathrm{span}_{\mathbb C}\bigl\{\varrho^X_f(u)\varphi^\circ_X\star\varrho^Y_f(v)\varphi^\circ_Y\mid u\in R^{I'\times I},\ v\in R^{I''\times I'}\bigr\}.
```

The vacuum identity above puts each generator $`\varrho^Z_f(y)\varphi^\circ_Z`$ in $`M`$, so $`\mathcal W_f(Z)\subseteq M`$.

Conversely, fix $`u\in R^{I'\times I}`$ and $`v\in R^{I''\times I'}`$. Prescribe the two blocks of $`y`$ by

```math
y(i,i')=\overline{\varepsilon^{-1}u(i',i)}\ (i\in I),\qquad y(i'',i')=v(i'',i')\ (i''\in I'').
```

These prescriptions cover the two disjoint summands of the target index set. Since $`\varepsilon`$ is a unit and conjugation is involutive, $`\varepsilon\,\overline{L_y}=u`$ and $`D_y=v`$. It follows that $`\varrho^X_f(u)\varphi^\circ_X\star\varrho^Y_f(v)\varphi^\circ_Y=\sigma(y)^{-1}\varrho^Z_f(y)\varphi^\circ_Z`$, which lies in $`\mathcal W_f(Z)`$. Thus every generator of $`M`$ lies in $`\mathcal W_f(Z)`$, giving the reverse inclusion and the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L145-L149)

```lean
lemma range_arrowTensor : arrowTensor.range = (V'.hom (flipSum V V'')).finitePart := by
  simp [← map₂_eq_range_lift_comp_mapIncl, finitePart, map₂_span_span, ← arrowProduct_vacElem,
    finHeisOp_arrowProduct, -arrowProduct, le_antisymm_iff, span_le, smul_mem, mem_span_of_mem]
  exact (starMulAut.1.trans (normNegOne.map (Ô E).subtype.1).mulLeft).surjective.comp_left.forall.2
    ((smul_mem_iff _ (by simp)).1 <| subset_span ⟨matToVec <| flip ·.curry ⊕ᵥ vecToMat ·, rfl⟩)
```
