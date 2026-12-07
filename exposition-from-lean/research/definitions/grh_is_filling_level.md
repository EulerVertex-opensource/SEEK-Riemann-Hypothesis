---
type: definition
title: "A standard local level compatible with a filling"
status: draft
depends_on: [grh_integral_place, grh_shape_k, grh_lat_middle, grh_char_on_places, grh_g_idele, grh_level_2, grh_is_std_level, grh_cm_type_2, grh_lat_middle_gram, grh_self_dual_char, grh_is_lattice_level, grh_ideal_zeta, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.IsFillingLevel"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "46-49"
  statement_hash: "a0d58e5f2dcc"
  proof_hash: "7d1203dd8a62"
uses_definitions: [grh_eval_places, grh_loc_prod_2, grh_shape_2, grh_star_stable, grh_fin_place, grh_split_gram, grh_formalization_conventions]
---

## Statement

A filling level is a standard level over the product of the chosen local fields whose additive character and distinguished unit agree with those specified by the filling.

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](grh_cm_type_2.md), let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, with level $`N`$, and let $`T`$ be a [conjugation-stable](grh_star_stable.md) finite set of [finite places](grh_fin_place.md) of $`E`$. Set
```math
A=\prod_{w\in T}E_w,\qquad r=\varrho,\qquad k=|\kappa|,\qquad d=\max\{k-(6r+13),0\},\qquad Q=T^{\mathrm{lat}}_{S,A}.
```
Here $`E_w`$ is the $`w`$-adic completion, $`A`$ is the [finite product of local completions](grh_loc_prod_2.md) with the product topology and compact open subring $`O=\prod_{w\in T}\mathcal O_{E_w}`$, where $`\mathcal O_{E_w}`$ is the ring of integers of $`E_w`$. The additive Haar measure on $`A`$ is normalized by $`\mathrm{vol}_A(O)=1`$. The involution is $`(\bar a)_w=c_{\bar w,w}(a_{\bar w})`$, where $`\bar w`$ is the conjugate place and $`c_{\bar w,w}:E_{\bar w}\to E_w`$ is induced by CM conjugation. The matrix $`Q`$ is the [middle Gram matrix in the lattice basis](grh_lat_middle.md), that is, $`Q=T^{\mathrm{lat}}_{\mathfrak s}(N)`$ (the [lattice-basis middle Gram matrix](grh_lat_middle_gram.md)) with $`N`$ viewed in $`A`$. The [middle Gram matrix is Hermitian and invertible](../assets/grh_is_unimodular_lat_middle.md) by unimodularity over the commutative ring with involution $`A`$, applied to the filling $`S`$ and the subring $`A`$ itself. The [split Gram matrix](grh_split_gram.md) $`J_Q`$ is then Hermitian because $`Q`$ is Hermitian and the off-diagonal identity blocks are transposes of one another. Its inverse is $`J_{Q^{-1}}`$, since multiplying the two matrices gives the identity on the outer blocks and $`QQ^{-1}=I`$ on the middle block. Fix an [integral place structure](grh_integral_place.md) $`P`$ on $`A`$ with these fixed structures, and write $`\psi_P`$ for its additive character. Write $`\mathcal L(\iota,Q,m)`$ for the set of [levels](grh_level_2.md) for the index set $`\iota`$, the Gram matrix $`Q`$ and the parameter $`m`$, and fix a level
```math
F\in\mathcal L\bigl(\{0,\ldots,d-1\},Q,r+1+2r+5\bigr),
```
with distinguished unit $`g_F\in A^\times`$. The index set $`\{0,\ldots,d-1\}`$ is empty when $`d=0`$. The difference defining $`d`$ uses item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

We say that $`F`$ is a filling level for $`S`$ on $`T`$ if the following three conditions hold:

1. $`F`$ is a [standard level](grh_is_std_level.md) at $`P`$.
2. Equality of additive characters on $`A`$:

   $`\displaystyle \psi_P=\psi_{S,T} =\psi_S\circ s_T.`$

   Here $`\psi_{S,T}`$ is the [pulled-back self-dual character](grh_char_on_places.md), $`\psi_S`$ is the [self-dual additive character](grh_self_dual_char.md) of $`\mathbb A_{E,f}`$, and $`s_T:A\to\mathbb A_{E,f}`$ is the extension by zero, which keeps the components in $`T`$ and assigns zero to every component outside $`T`$. Thus the equality means that for every $`a\in A`$, $`\psi_P(a)=\psi_S(s_T(a))`$.
3. Equality in the unit group $`A^\times`$:

   $`\displaystyle g_F=g_T.`$

   Here $`g_T`$ is the image of the [finite idele](grh_g_idele.md) $`g\in\mathbb A_{E,f}^\times`$ under [evaluation at the places](grh_eval_places.md) of $`T`$. Since $`E`$ is a number field and $`T`$ is finite, evaluation is a unital ring homomorphism $`\mathbb A_{E,f}\to A`$, so it sends units to units. The idele $`g`$ is the diagonal image of $`g_0g_1\in E`$, which is nonzero because $`g_0`$ and $`g_1`$ are the two level primes of $`S`$ and $`E`$ has characteristic zero.

More explicitly, the standard-level condition consists of $`F`$ being a [lattice level](grh_is_lattice_level.md) at $`P`$, together with
```math
\zeta_O(3r+5)^{r+1}
\leq 1+2^{-(r+1)},\qquad
3r+5<9(r+1),\qquad 13(r+1)\leq d,
```
and the existence of a left Haar measure $`\nu`$ on the unitary group $`G`$ of the split Gram matrix $`J_Q`$ that is also invariant under right multiplication. Here $`\zeta_O`$ is the [ideal zeta sum](grh_ideal_zeta.md) of $`O`$, with values in $`[0,\infty]`$, and the right side is read in $`[0,\infty]`$. The exponent parameter is $`3r+5`$ because the level parameter is $`(3r+5)+1`$. These are requirements of the definition, not additional assumptions on the inputs.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L46-L49)

```lean
class IsFillingLevel [P : IntegralPlace (LocProd T)] (F : Level (Fin (𝔰.k - (6 * 𝔰.ϱ + 13)))
  (S.latMiddle (LocProd T)) (𝔰.ϱ + 1 + 2 * 𝔰.ϱ + 5)) : Prop extends P.IsStdLevel F where
  psi_eq : P.ψ = S.charOnPlaces T
  g_eq : F.g = S.gIdele.map (evalPlaces T)
```
