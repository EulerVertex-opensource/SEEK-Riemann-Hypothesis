---
type: lemma
title: "Finite Heisenberg action on the arrow product"
status: draft
source:
  kind: note
depends_on: [grh_apply_fin_vec, grh_beta_phi, grh_rho_box_prod]
uses_definitions: [grh_fin_heis_op, grh_arrow_product, grh_semichar, grh_norm_neg_one, grh_weil_data, grh_space_2, grh_space_hom, grh_flip_space, grh_fin_vec_2, grh_flip_coords, grh_std_map, grh_star_coord_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "finHeisOp_arrowProduct"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "123-128"
  statement_hash: "ab27ee9211b4"
  proof_hash: "19bfafe3e5ba"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I,J,K`$ be finite index sets with sign functions $`s:I\to\mathbb Z^\times`$, $`s':J\to\mathbb Z^\times`$, and $`s'':K\to\mathbb Z^\times`$. Let $`V,V',V''`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with these respective index sets and signs. Their adelic frames put their Gram matrices in the prescribed diagonal sign form at every infinite place and in the identity form at the finite places.

Write $`X=\mathrm{Hom}(V,V')`$, $`L=\mathrm{Hom}(V',V^-)`$, $`R=\mathrm{Hom}(V',V'')`$, and $`W=\mathrm{Hom}(V',V^-\oplus V'')`$, using the [Hom space](../definitions/grh_space_hom.md) and the [opposite space](../definitions/grh_flip_space.md) $`V^-`$. The coordinate sets of $`X,L,R,W`$ are respectively $`J\times I`$, $`I\times J`$, $`K\times J`$, and $`(I\sqcup K)\times J`$. Write $`\mathcal S(U)`$ for the complex Banach space of vacuum-model coefficients on $`U`$ and $`\star`$ for the [arrow product](../definitions/grh_arrow_product.md), which applies the scaled-adjoint coordinate pullback to the first input and then takes the box product with the second input.

Write $`\bar z`$ for the CM involution on $`\mathbb A_{E,f}`$. Let $`\varepsilon`$ be the finite adele underlying the [chosen integral adelic unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$, so $`\bar\varepsilon\varepsilon=-1`$. For a finite adelic vector $`z=(z_a)_a`$, put $`Q(z)=\sum_a\bar z_a z_a`$ and $`\mathrm{sc}(z)=\psi_0((c_0/2)Q(z))`$, where $`c_0=(1-j^{-1})/2`$ and $`\psi_0(v)=\psi_f(j\alpha\bar\alpha v)`$ for the Weil data $`j,\alpha`$. Thus $`\mathrm{sc}`$ is the [semicharacter on finite adelic vectors](../definitions/grh_semichar.md). On $`\mathcal S(U)`$ write $`\varrho^U_f(z)=\mathrm{sc}(z)\varrho_U(\lambda_f(z))`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md), where $`\varrho_U`$ is the adelic Heisenberg operator and $`\lambda_f(z)_a=(0,\alpha z_a)`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md).

For every $`f\in\mathcal S(X)`$, $`f'\in\mathcal S(R)`$, and $`y:(I\sqcup K)\times J\to\mathbb A_{E,f}`$, define $`y_L(i,b)=y(i,b)`$ for $`i\in I`$, $`y_R(k,b)=y(k,b)`$ for $`k\in K`$, where $`I`$ and $`K`$ are viewed as the two summands of $`I\sqcup K`$, and $`u(b,i)=\varepsilon\,\overline{y_L(i,b)}`$. Then in $`\mathcal S(W)`$,

```math
\varrho^W_f(y)(f\star f')=\mathrm{sc}(y_L)^2\,\bigl(\varrho^X_f(u)f\bigr)\star\bigl(\varrho^R_f(y_R)f'\bigr).
```

## Proof

Let $`D`$ be the [adelic coordinate flip](../definitions/grh_flip_coords.md) for $`\varepsilon`$, from the adelic coordinates of $`L`$ to those of $`X`$. Let $`\phi`$ be its map on adelic coordinates and let $`T`$ be its [pullback on coefficients](../definitions/grh_std_map.md). The complex scalar twist is the identity, so $`(Tf)(x)=f(\phi x)`$. The finite component of $`D`$ is the [continuous additive equivalence](../definitions/grh_star_coord_equiv.md) given by the transposition of the two indices, the involution and the constant unit $`\varepsilon`$. It therefore sends $`y_L`$ to $`u`$. By [the action of a standard adelic coordinate change on finite adelic vectors](grh_apply_fin_vec.md), $`\phi(\lambda_f(y_L))=\lambda_f(u)`$.

Write $`\beta_U`$ for the bicharacter on the adelic coordinates of $`U`$. By [preservation of the adelic bicharacter under a standard change of coordinates](grh_beta_phi.md), $`\beta_L(w,x)=\beta_X(\phi w,\phi x)`$. Using the formula for $`\varrho`$ and additivity of $`\phi`$, we obtain

```math
\begin{aligned}
(\varrho_L(w)Tf)(x)
&=\beta_L(w,x)f(\phi(x-w))\\
&=\beta_X(\phi w,\phi x)f(\phi x-\phi w)\\
&=(T\varrho_X(\phi w)f)(x).
\end{aligned}
```

By definition, $`f\star f'`$ is the box product of $`Tf`$ and $`f'`$ for the coordinate splitting of $`W`$ into the left and right blocks. This splitting preserves the signs. The sign at $`(i,b)`$ with $`i\in I`$ is $`(-s(i))s'(b)`$, and the sign at $`(k,b)`$ with $`k\in K`$ is $`s''(k)s'(b)`$. Thus the [equivariance of the box product under adelic Heisenberg operators](grh_rho_box_prod.md) applies. Since $`\lambda_f`$ acts coordinatewise, the restrictions of $`\lambda_f(y)`$ are $`\lambda_f(y_L)`$ and $`\lambda_f(y_R)`$. Combining box-product equivariance with the pullback identity gives

```math
\varrho_W(\lambda_f(y))(f\star f')=\bigl(\varrho_X(\lambda_f(u))f\bigr)\star\bigl(\varrho_R(\lambda_f(y_R))f'\bigr).
```

For the scalar factors, splitting the finite sum along the two blocks gives $`Q(y)=Q(y_L)+Q(y_R)`$. Transposing the indices and using commutativity in $`\mathbb A_{E,f}`$ and $`\bar\varepsilon\varepsilon=-1`$ gives

```math
\begin{aligned}
Q(u)&=\sum_{b\in J}\sum_{i\in I}\bar\varepsilon\varepsilon\,y_L(i,b)\overline{y_L(i,b)}\\
&=-Q(y_L).
\end{aligned}
```

Since $`\psi_f`$ is an additive character, $`\mathrm{sc}(y)=\mathrm{sc}(y_L)\mathrm{sc}(y_R)`$ and $`\mathrm{sc}(y_L)\mathrm{sc}(u)=1`$. Hence $`\mathrm{sc}(y)=\mathrm{sc}(y_L)^2\mathrm{sc}(u)\mathrm{sc}(y_R)`$. Multiply the adelic operator identity by $`\mathrm{sc}(y)`$ and use complex bilinearity of $`\star`$ to absorb $`\mathrm{sc}(u)`$ and $`\mathrm{sc}(y_R)`$ into its two inputs. This gives the stated identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L123-L128)

```lean
lemma finHeisOp_arrowProduct y : finHeisOp _ y (arrowProduct f f') =
  stdLattice.semichar (fun q ↦ y (.inl q.2, Prod.fst q)) ^ 2 • arrowProduct (finHeisOp _ (fun q ↦
  normNegOne.1.1 * star (y (.inl q.2, q.1))) f) (finHeisOp _ (fun q ↦ y (.inr q.1, q.2)) f') := by
  simp [finHeisOp]; erw [Std.apply_finVec]; congr
  simp [stdLattice.semichar, dotProduct, sum_prod_type, sq, ← AddChar.map_add_eq_mul,
    mul_mul_mul_comm _ (y _), Finset.sum_comm (γ := ι)]; grind [-stdLattice.two_mul_half]
```
