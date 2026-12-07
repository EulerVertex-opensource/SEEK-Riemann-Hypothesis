---
type: lemma
title: "Heisenberg equivariance of the arrow product"
status: draft
source:
  kind: note
depends_on: [grh_flip_coords_apply, grh_map_j_inv, grh_map_j, grh_star_norm_neg_one_mul_self, grh_beta_phi, grh_hom_signs_sum_target, grh_rho_box_prod]
uses_definitions: [grh_hom_heis_op, grh_arrow_product, grh_hom_at_point, grh_space_sum, grh_mat_to_vec, grh_cm_type_2, grh_weil_data, grh_space_2, grh_to_adele_2, grh_space_hom, grh_flip_space, grh_flip_coords, grh_norm_neg_one, grh_flip_idele, grh_std_map]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "homHeisOp_arrowProduct"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "117-121"
  statement_hash: "30e05e0681bc"
  proof_hash: "6a2ee1caf0ee"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md) and a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A=\mathbb A_E`$ for its adele ring. Let $`\iota,\iota',\iota''`$ be finite index sets with sign functions $`s,s',s''`$ into $`\mathbb Z^\times=\{1,-1\}`$, respectively. Let $`V,V',V''`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ on those index sets with those signs. For such a space $`S`$, write $`J_S`$ for its matrix over $`E`$ and $`x_S`$ for its invertible adelic frame. If $`r`$ is its sign function, the frame satisfies $`x_S^*(J_S)_{\mathbb A}x_S=D_r`$, where $`D_r`$ is diagonal with entries $`r`$ at every infinite place and is the identity at the finite places. Here $`*`$ is conjugate transpose and the subscript $`\mathbb A`$ denotes entrywise application of the [diagonal embedding](../definitions/grh_to_adele_2.md) $`E\to\mathbb A_E`$.

Write $`\mathcal S(\mathrm{Hom}(S,T))`$ for the reproducing model on the matrix coordinates of the [Hom space](../definitions/grh_space_hom.md) $`\mathrm{Hom}(S,T)`$, with signs $`r_T(i)r_S(j)`$ on the row–column pairs $`(i,j)`$. For an adelic matrix $`u`$ from $`S`$ to $`T`$, let $`\varrho_{S\to T}(u)`$ denote the [Heisenberg operator of a homomorphism](../definitions/grh_hom_heis_op.md), the Heisenberg operator with parameter $`x_T^{-1}ux_S`$ read as a vector on those pairs. Let $`V^-`$ denote the [opposite space](../definitions/grh_flip_space.md) of $`V`$ and write $`f\star f'`$ for the [arrow product](../definitions/grh_arrow_product.md). It transports the first input to $`\mathcal S(\mathrm{Hom}(V',V^-))`$ by the pullback along the [adelic coordinate flip](../definitions/grh_flip_coords.md), then takes the box product with the second input using the two row blocks of $`\mathrm{Hom}(V',V^-\oplus V'')`$.

For every $`f\in\mathcal S(\mathrm{Hom}(V,V'))`$ and $`f'\in\mathcal S(\mathrm{Hom}(V',V''))`$, and every $`w\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb A)`$ and $`w'\in\mathrm{Mat}_{\iota''\times\iota'}(\mathbb A)`$, let $`w^{\#}=(J_V^{-1})_{\mathbb A}\,w^*\,(J_{V'})_{\mathbb A}`$ be the form adjoint of $`w`$ with respect to $`V`$ and $`V'`$. Then in $`\mathcal S(\mathrm{Hom}(V',V^-\oplus V''))`$,

```math
\varrho_{V'\to V^-\oplus V''}\!\left(\begin{bmatrix}w^{\#}\\ w'\end{bmatrix}\right)(f\star f')
=\bigl(\varrho_{V\to V'}(w)f\bigr)\star\bigl(\varrho_{V'\to V''}(w')f'\bigr).
```

## Proof

Write $`X=x_V`$, $`Y=x_{V'}`$, $`Z=x_{V''}`$, $`D=D_s`$, and $`D'=D_{s'}`$. Let $`\varepsilon`$ be the [distinguished unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$ of the ring of everywhere-integral finite adeles, so $`\bar\varepsilon\varepsilon=-1`$ [↗](grh_star_norm_neg_one_mul_self.md). Set $`k=\mathfrak f_{\varepsilon,1}`$, the [flip idele](../definitions/grh_flip_idele.md). Its infinite components are all $`1`$ and its finite component is $`\varepsilon\alpha/\bar\alpha`$, with $`\alpha`$ from the Weil datum. By the definitions of $`V^-`$ and of the [orthogonal sum](../definitions/grh_space_sum.md), the frame of $`V^-\oplus V''`$ is $`\mathrm{diag}(\bar kX,Z)`$.

Identify each adelic matrix with the vector $`\mathrm{vec}`$ of its entries, as in [the vectorization of a matrix](../definitions/grh_mat_to_vec.md). Write $`\varrho(a)`$ for the Heisenberg operator in the model to which the coordinate parameter $`a`$ belongs. The parameters for $`\varrho_{V\to V'}(w)`$ and $`\varrho_{V'\to V''}(w')`$ are $`A=Y^{-1}wX`$ and $`B=Z^{-1}w'Y`$. By the definition of the [frame coordinates](../definitions/grh_hom_at_point.md) $`\mathrm{vec}_{V',V^-\oplus V''}`$, the stacked matrix on the left has parameter

```math
\mathrm{diag}\bigl((\bar kX)^{-1},Z^{-1}\bigr)
\begin{bmatrix}w^{\#}\\w'\end{bmatrix}Y
=\begin{bmatrix}U\\B\end{bmatrix},
\qquad U=(\bar k)^{-1}X^{-1}w^{\#} Y.
```

The [adelic formula for the inverse Gram matrix](grh_map_j_inv.md) for $`V`$ and the [adelic formula for the Gram matrix](grh_map_j.md) for $`V'`$ give $`(J_V^{-1})_{\mathbb A}=XDX^*`$ and $`(J_{V'})_{\mathbb A}=(Y^{-1})^*D'Y^{-1}`$. Substitution yields

```math
U=(\bar k)^{-1}DX^*w^*(Y^{-1})^*D'=(\bar k)^{-1}DA^*D'.
```

Let $`\phi`$ be the coordinate equivalence underlying the adelic coordinate flip for the first factor of the arrow product. It takes coordinates of $`\mathrm{Hom}(V',V^-)`$ to coordinates of $`\mathrm{Hom}(V,V')`$. On matrices, the [matrix formula for the adelic coordinate flip](grh_flip_coords_apply.md) and the recovery of a matrix from its function on index pairs give $`\phi(T)=kD'T^*D`$. Both standard-form matrices are self-adjoint and square to the identity, since their diagonal entries are signs at infinity and $`1`$ at the finite places. Thus

```math
\phi(U)=kD'\bigl((\bar k)^{-1}DA^*D'\bigr)^*D
=kD'D'A D D\,k^{-1}=A.
```

Let $`F`$ be the map on the first model induced by $`\phi`$. Here the complex scalar map in the [semilinear transport](../definitions/grh_std_map.md) is the identity, so $`(Ff)(z)=f(\phi(z))`$. [Preservation of the adelic bicharacter under a standard change of coordinates](grh_beta_phi.md) gives $`\beta_{\mathrm{target}}(U,z)=\beta_{\mathrm{source}}(\phi(U),\phi(z))`$, where the target is the model of $`\mathrm{Hom}(V',V^-)`$. Using the formula for the Heisenberg operator and the additivity of $`\phi`$, we obtain for every target coordinate $`z`$

```math
\begin{aligned}
(\varrho(U)Ff)(z)
&=\beta_{\mathrm{target}}(U,z) f(\phi(z-U))\\
&=\beta_{\mathrm{source}}(A,\phi(z)) f(\phi(z)-A)\\
&=(F(\varrho(A)f))(z).
\end{aligned}
```

The sign-compatible splitting used by the arrow product is the row-block bijection from $`(\iota\times\iota')\sqcup(\iota''\times\iota')`$ to $`(\iota\sqcup\iota'')\times\iota'`$, as in the [compatibility of Hom signs with a decomposition of the target](grh_hom_signs_sum_target.md). The restrictions of the stacked parameter to the two blocks are $`U`$ and $`B`$. Therefore the [equivariance of the box product under adelic Heisenberg operators](grh_rho_box_prod.md) gives, with $`\boxtimes`$ denoting the box product for this splitting,

```math
\varrho\!\left(\begin{bmatrix}U\\ B\end{bmatrix}\right)(Ff\boxtimes f')
=(\varrho(U)Ff)\boxtimes(\varrho(B)f')
=F(\varrho(A)f)\boxtimes(\varrho(B)f').
```

This is the asserted equality by the definitions of the arrow product and the three Heisenberg operators.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L117-L121)

```lean
lemma homHeisOp_arrowProduct w w' : homHeisOp (fromRows (V.formAdjoint V' w) w')
  (arrowProduct f f') = arrowProduct (homHeisOp w f) (homHeisOp w' f') := by
  simp [homHeisOp, homAtPoint, sum]
  congr; erw [flipCoords_apply (x := matToVec (toRows₁ _)), vecToMat_matToVec, toRows₁_fromRows]
  simp [formAdjoint, map_J_inv, V'.map_J]
```
