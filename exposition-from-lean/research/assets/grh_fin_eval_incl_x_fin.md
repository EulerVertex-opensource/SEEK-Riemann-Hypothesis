---
type: lemma
title: "Equivariance of finite evaluation under the finite grading inclusions"
status: draft
source:
  kind: note
depends_on: [grh_left_inverse_arrow_tensor, grh_arrow_tensor_map_lift_weil_fin, grh_arrow_tensor_fin_eval, grh_zero_term_splitting_triple_weil, grh_hom_heis_op_arrow_product, grh_arrow_product_twisted_pair_weil, grh_incl_x_mul_string_map_mul_incl_x_inv, grh_rat_coord_matrix_incl_x, grh_incl_x_inr, grh_omega_integrated, grh_on_hom_eq, grh_on_hom_mul_vec, grh_space_omega_u3f1]
uses_definitions: [grh_incl_x_fin, grh_arrow_pair_fin_eval, grh_arrow_product, grh_lift_weil_fin, grh_integrated, grh_triple_weil, grh_zero_term_fin, grh_fin_heis_op, grh_fin_vec_2, grh_stacked_t_fin, grh_hom_at_point, grh_flip_sum, grh_a, grh_string_map, grh_mat_to_vec, grh_stacked_t, grh_g_neg, grh_cm_type_2, grh_weil_data, grh_space_2, grh_grading_2, grh_arrow_pair_2, grh_upsilon_u1, grh_space_finite_part, grh_space_hom, grh_aut_char, grh_std_space_2, grh_splitting_zero_term, grh_arrow_pair_splitting, grh_arrow_tensor, grh_semichar, grh_hom_heis_op, grh_rat_coord_matrix, grh_twisted_pair_weil]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "ArrowPair.finEval_inclXFin"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "211-225"
  statement_hash: "99190d41663b"
  proof_hash: "c5deb88ba131"
---

## Statement

Let $`E`$ be a [CM field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',\iota'',X,X',X'',X_0,q`$ be finite sets, let $`\varepsilon,\varepsilon',\varepsilon''`$ be the respective sign functions with values in $`\mathbb Z^\times`$, and let $`V,V',V''`$ be [Hermitian spaces with adelic points](../definitions/grh_space_2.md)
```math
V\ \text{on }(\iota,\varepsilon),\qquad V'\ \text{on }(\iota',\varepsilon'),\qquad V''\ \text{on }(\iota'',\varepsilon'').
```
Fix $`N\in E`$, $`s,s',s''\in\mathbb N`$, [gradings](../definitions/grh_grading_2.md)
```math
Y\ \text{of }V\text{ with parameters }(N,X,s),\quad Y'\ \text{of }V'\text{ with parameters }(N,X',s'),\quad Y''\ \text{of }V''\text{ with parameters }(N,X_0,s''),
```
and an [arrow pair](../definitions/grh_arrow_pair_2.md) $`\mathsf A`$ for $`(Y,Y',Y'')`$ with model data $`(X'',q)`$, with all the data and conditions of that structure.

Write $`G_f(E,\eta)`$ for the finite component of the adelic group $`G(E,\eta)`$; its inclusion into the full group is $`h\mapsto(1,h)`$. A constant sign function $`1`$ below is on the indicated index set. Let $`i_{Y,f}`$ be the [finite-component homomorphism](../definitions/grh_incl_x_fin.md) of $`Y`$, and similarly define $`i_{Y',f}`$ and $`i_{Y'',f}`$. For a character $`c`$ and a space $`A`$ write $`c_A=c\,\upsilon_{U(1)}^{\lfloor\#\mathrm{index}(A)/2\rfloor}`$, with $`\upsilon_{U(1)}`$ the [splitting character on norm-one ideles](../definitions/grh_upsilon_u1.md). For spaces $`A,B`$, write
```math
\mathcal W_f(\mathrm{Hom}(A,B)),\qquad \omega^f_{c_A,c_B}(u,v)
```
for the [finite part](../definitions/grh_space_finite_part.md) of the [Hom space](../definitions/grh_space_hom.md) and the [rank-twisted finite Weil representation](../definitions/grh_lift_weil_fin.md) on it. Here the finite part is the complex span of finite Heisenberg translates of the vacuum, and $`\omega^f_{c_A,c_B}`$ uses the rank twists $`c_A`$ and $`c_B`$.

For every $`a,b`$ in the group $`\widehat{[U(1)]}`$ of [automorphic characters of the norm-one adeles](../definitions/grh_aut_char.md), every
```math
g\in G_f(E,1_X),\quad g'\in G_f(E,1_{X'}),\quad k\in G_f(E,1_{X_0}),\quad k'\in G_f(E,1_{X''}),\quad x\in G_f(E,\varepsilon''),
```
satisfying
```math
i_{Y'',f}(k)=x,\qquad e_{\mathsf A}(1,k)=(1,k'),
```
where $`e_{\mathsf A}`$ is the embedding of the residual group of $`\mathsf A`$, and every $`\Phi\in \mathcal W_f(\mathrm{Hom}(V,V'))`$ and $`\Phi'\in \mathcal W_f(\mathrm{Hom}(V',V''))`$, one has
```math
\begin{aligned}
&\mathrm{ev}_{\mathsf A}\Bigl(\omega^f_{a_V,a_{V'}}(i_{Y,f}(g),i_{Y',f}(g'))\Phi\star \omega^f_{b_{V'},b_{V''}}(i_{Y',f}(g'),x)\Phi'\Bigr)\\
&\quad=\Bigl(\omega^f_{a_{I_X},a_{I_{X'}}}(g,g')\otimes_{\mathbb C}\omega^f_{b_{I_{X'}},b_{I_{X''}}}(g',k')\Bigr)
\Bigl(\mathrm{ev}_{\mathsf A}(\Phi\star\Phi')\Bigr),
\end{aligned}
```
where $`I_A`$ is the [standard definite space](../definitions/grh_std_space_2.md) on $`A`$, $`\star`$ is the [arrow product](../definitions/grh_arrow_product.md), and $`\mathrm{ev}_{\mathsf A}`$ is the [finite evaluation](../definitions/grh_arrow_pair_fin_eval.md) of $`\mathsf A`$. Both sides belong to $`\mathcal W_f(\mathrm{Hom}(I_X,I_{X'}))\otimes_{\mathbb C}\mathcal W_f(\mathrm{Hom}(I_{X'},I_{X''}))`$. In arrow products, finite-part vectors are regarded as vectors in their ambient spaces; the tensor product of operators acts on pure tensors factorwise.

## Proof

Replace $`x`$ by $`i_{Y'',f}(k)`$ using the first hypothesis. Set
```math
P=\Phi\star\Phi',\qquad H=\varrho_f\bigl(\mathbf t_{Y,Y',Y''}\bigr),\qquad Z=Z_{\Sigma_{\mathsf A}},
```
where $`\varrho_f`$ is the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md), $`\mathbf t_{Y,Y',Y''}`$ are the [rescaled finite coordinates of the stacked map](../definitions/grh_stacked_t_fin.md), and $`Z_{\Sigma_{\mathsf A}}`$ is the [zero term](../definitions/grh_splitting_zero_term.md) along the [splitting](../definitions/grh_arrow_pair_splitting.md) $`\Sigma_{\mathsf A}`$. Let $`I`$ be the [integrated real operator](../definitions/grh_integrated.md) appearing in the definition of the [finite zero-term map](../definitions/grh_zero_term_fin.md) $`Z^{\mathrm{fin}}_{\Sigma_{\mathsf A}}`$. Thus this finite zero-term operator is $`ZI`$. Let $`A`$ denote the [arrow tensor map](../definitions/grh_arrow_tensor.md) $`\star_\otimes`$ for the three standard spaces $`I_X,I_{X'},I_{X''}`$, and let $`B`$ be the chosen left inverse of $`A`$. By definition,
```math
\mathrm{ev}_{\mathsf A}=BZI H.
```
Define the source and target [triple Weil operators](../definitions/grh_triple_weil.md) by
```math
\begin{aligned}
T&=\omega^{(3)}_{a,b}\bigl(i_Y(1,g),i_{Y'}(1,g'),i_{Y''}(1,k)\bigr),\\
T_0&=\omega^{(3)}_{a,b}\bigl((1,g),(1,g'),(1,k')\bigr),
\end{aligned}
```
where $`i_Y`$ is the inclusion of the definite factor. [The preservation of the finite adelic factor by the graded inclusion](grh_incl_x_inr.md) identifies each source group element with $`(1,i_{Y,f}(g))`$, and similarly for the other two. The compatibility of finite lifts with the triple action, expressed by [the equivariance of the arrow tensor map for the finite Weil actions](grh_arrow_tensor_map_lift_weil_fin.md) on pure tensors, therefore identifies the arrow product on the left-hand side of the asserted equality with $`TP`$.

We first show $`HTP=THP`$. Put $`e_f=(0,1)\in\mathbb A_E`$, and put
```math
w=e_f\,\mathsf T_{Y,Y'},\qquad w'=e_f\,\mathsf T_{Y',Y''},
```
with $`\mathsf T`$ the [string maps](../definitions/grh_string_map.md). The definitions of the [finite vector embedding](../definitions/grh_fin_vec_2.md) $`\lambda_f`$, of $`\mathbf t_{Y,Y',Y''}`$ and the [stacked map](../definitions/grh_stacked_t.md) $`\mathbf T_{Y,Y',Y''}`$, of the [frame coordinates](../definitions/grh_hom_at_point.md) $`\mathrm{vec}`$, and of the form adjoint $`(\cdot)^{\#}`$ give the coordinate identity
```math
\lambda_f(\mathbf t_{Y,Y',Y''})
=\mathrm{vec}_{V',V^-\oplus V''}
\begin{pmatrix}w^{\#}\\ w'\end{pmatrix},
```
with $`V^-\oplus V''`$ the [flipped orthogonal sum](../definitions/grh_flip_sum.md). Consequently, apart from the fixed [semicharacter](../definitions/grh_semichar.md) scalar in $`H`$, [the Heisenberg equivariance of the arrow product](grh_hom_heis_op_arrow_product.md) expresses $`H`$ on an arrow product as the arrow product of the Heisenberg operators with parameters $`w`$ and $`w'`$.

Consider either edge $`S\to R`$, and let $`D`$ denote its finite string map ($`w`$ for $`V\to V'`$, $`w'`$ for $`V'\to V''`$). Write $`u,v`$ for the corresponding consecutive group elements in $`T`$, identified with their adelic matrices. For $`L=S,R`$, let $`x_L`$ be the chosen frame and $`M_L(h)=x_L h x_L^{-1}`$ the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md). By [invariance of the string map under the definite factors](grh_incl_x_mul_string_map_mul_incl_x_inv.md), applied to the two graded inclusions on this edge, $`M_R(v)D M_S(u)^{-1}=D`$, since the scalar $`e_f`$ commutes with both matrices. Thus the matrix $`C=x_R^{-1}D x_S`$ in frame coordinates satisfies
```math
v C u^{-1}=x_R^{-1}M_R(v)D M_S(u)^{-1}x_S=x_R^{-1}D x_S=C.
```
By the [Hom action on vectorized matrices](grh_on_hom_mul_vec.md), the induced action sends $`\mathrm{vec}(C)`$ to $`\mathrm{vec}(v C u^{-1})=\mathrm{vec}(C)`$. This is precisely the [frame-coordinate vector](../definitions/grh_hom_at_point.md) $`\mathrm{vec}_{S,R}(D)`$ of the Heisenberg translation. Applying [Weil covariance](grh_space_omega_u3f1.md) on $`\mathrm{Hom}(S,R)`$ at this fixed vector gives commutation of the Weil and Heisenberg operators on each edge. The character factors in the twisted pair actions are scalars and commute as well. Combining these two commutations with [the equivariance of the arrow product for rank-twisted Weil operators](grh_arrow_product_twisted_pair_weil.md) proves $`HTP=THP`$; the fixed scalar in $`H`$ does not alter the identity.

Next, $`TI=IT`$. Indeed, by the preservation of the finite adelic factor, all three group elements defining $`T`$ have identity infinite component. [The components of the adelic action on matrices](grh_on_hom_eq.md), together with the definitions of the block sum and of the [sign reversal](../definitions/grh_g_neg.md), show that the induced group element in the Weil operator defining $`T`$ also has identity infinite component. By [the equivariance of the integrated Fock action under the Weil representation](grh_omega_integrated.md), the real Weil action on the vector defining $`I`$ is thus the identity. This proves commutation for the Weil factor of $`T`$, and complex linearity of $`I`$ proves it also for the scalar character factor in the triple Weil operator.

By [the intertwining of the triple Weil actions by the constant term](grh_zero_term_splitting_triple_weil.md), specialized to $`(1,g),(1,g'),(1,k)`$, and the hypothesis $`e_{\mathsf A}(1,k)=(1,k')`$, we have $`ZT=T_0Z`$. Hence
```math
ZIHTP=ZITHP=ZTIHP=T_0ZIHP.
```
Let $`M=\omega^f_{a_{I_X},a_{I_{X'}}}(g,g')\otimes_{\mathbb C}\omega^f_{b_{I_{X'}},b_{I_{X''}}}(g',k')`$. [The recovery of the finite zero term by the arrow tensor map](grh_arrow_tensor_fin_eval.md) and the equivariance of the arrow tensor map for the finite Weil actions give, respectively,
```math
A(\mathrm{ev}_{\mathsf A}(P))=ZIHP,\qquad AM=T_0A.
```
Finally, [the left inverse of the arrow tensor map](grh_left_inverse_arrow_tensor.md) gives $`BA=\mathrm{id}`$. Applying $`B`$ to the preceding identities yields
```math
\begin{aligned}
\mathrm{ev}_{\mathsf A}(TP)
&=BZIHTP\\
&=BT_0ZIHP\\
&=BT_0A(\mathrm{ev}_{\mathsf A}(P))\\
&=BAM(\mathrm{ev}_{\mathsf A}(P))\\
&=M(\mathrm{ev}_{\mathsf A}(P)).
\end{aligned}
```
This is the required equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L211-L225)

```lean
lemma ArrowPair.finEval_inclXFin a b {g g' k k' x} (hx : Y''.inclXFin k = x) (e : D.embX (1, k) =
  (1, k')) Φ Φ' : D.finEval (arrowProduct (liftWeilFin a (Y.inclXFin g, Y'.inclXFin g') Φ).1
  (liftWeilFin b (Y'.inclXFin g', x) Φ').1) = .map (liftWeilFin a (g, g'))
  (liftWeilFin b (g', k')) (D.finEval (arrowProduct Φ Φ')) := by
  erw [← hx, ← leftInverse_arrowTensor (.map _ _ _), arrowTensor_map_liftWeilFin,
    arrowTensor_finEval, ← e, ← D.zeroTerm_splitting_tripleWeil,
    (?_ : Function.Commute (tripleWeil ..) (integrated _ _))]
  simp [finEval, zeroTermFin, finHeisOp, show finVec (stackedTFin Y Y' Y'') =
    V'.homAtPoint (flipSum V V'') (fromRows (V.formAdjoint V' (((0, 1) :
    𝔸 E) • Y.stringMap Y')) (((0, 1) : 𝔸 E) • Y'.stringMap Y'')) by ext <;> simp [finVec,
    stackedTFin, homAtPoint, matToVec, stackedT, formAdjoint,
    Prod.fst_sum, Prod.snd_sum], homHeisOp_arrowProduct, ← arrowProduct_twistedPairWeil,
    pairWeil_homHeisOp, inclX_mul_stringMap_mul_inclX_inv, -ratCoordMatrix_inclX, ← inclX_inr]
  intro; simp [tripleWeil, omega_integrated, inclX_inr, G.onHom_eq, G.sum, G.neg, ← Pi.one_def,
    MulEquiv.prodCongr]
```
