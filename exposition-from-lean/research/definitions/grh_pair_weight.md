---
type: definition
title: "Weight of a congruent pair of near representatives at a fixed level"
status: draft
depends_on: [grh_congruent_terms, grh_is_near_rep, grh_filling_has_level, grh_term_weight, grh_shape_k, grh_common_link, grh_filling_classes, grh_terms_over, grh_g_res, grh_term_position, grh_boxed_points, grh_rat_to_inf, grh_class_unip, grh_has_common_flag_vector, grh_term_disc, grh_term_elem, grh_frame_value_index, grh_saturation_index, grh_lattice_disc, grh_tail_scale, grh_count_weight, grh_reduced_image]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.pairWeight"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "387-389"
  statement_hash: "2667537746d2"
  proof_hash: "eace9d33af56"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, at each infinite place, with a chosen complex embedding inducing that place. Assume $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$ with a distinguished element $`k_0\in\kappa`$, and $`k=|\kappa|`$ (the [number of indices](grh_shape_k.md)). Fix a filling datum $`S`$ over $`E`$ of shape $`\mathfrak s`$, with prime parameter $`N`$. Write $`X_0=E^\kappa`$. The group $`G_S(E)`$ is the unitary group over $`E`$ for the form with these hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$ on $`X_0\oplus Ez`$. The [class set](grh_filling_classes.md) $`\mathcal C_S`$ is the double-coset space of the finite adelic unitary group of the standard form on $`X_0`$, with the embedded rational subgroup on the left and the column level of $`S`$ on the right.

The pair weight $`\mathsf w_j(c,c';\gamma,\gamma')`$ takes, in order, $`j\in\{0,\ldots,\varrho+1\}`$, $`c,c'\in\mathcal C_S`$, and $`\gamma,\gamma'\in G_S(E)`$. Its values lie in $`[0,\infty]`$. The term-weight branch applies exactly under the following conditions.

- The elements $`\gamma`$ and $`\gamma'`$ are [congruent terms](grh_congruent_terms.md) over $`(c,c')`$: there is a single $`s\in\mathsf G_S`$ such that both $`\gamma`$ and $`\gamma'`$ belong to the set $`\mathcal T(c,s,c')`$ of [terms over](grh_terms_over.md) $`(c,s,c')`$. The [finite residue group](grh_g_res.md) $`\mathsf G_S`$ is the product, over $`i\in\{0,1\}`$ and the places chosen for $`i`$, of the general linear groups on the full basis index set over the corresponding residue fields. A term $`\delta`$ belongs to $`\mathcal T(c,s,c')`$ if there is an element of the lattice stabilizer whose reduction is $`s`$ and whose underlying element equals the [finite adelic position](grh_term_position.md) $`\mathrm{pos}_S(c,c',\delta)`$.
- Each $`\delta\in\{\gamma,\gamma'\}`$ is a [near representative](grh_is_near_rep.md) for $`(c,c')`$: there is a point $`y\in G_\infty^{\mathrm{box}}`$ of the [boxed archimedean points](grh_boxed_points.md) with $`\delta_\infty^{-1}y\in G_\infty^{\mathrm{box}}`$, where $`\delta_\infty`$ is the [rescaled archimedean image](grh_rat_to_inf.md), and $`\delta`$ equals the chosen representative of its double coset $`\mathsf U^0_c\,\delta\,\mathsf U^0_{c'}`$. For a class $`d`$, the subgroup $`\mathsf U^0_d`$ consists of the elements of the [class unipotent group](grh_class_unip.md) $`\mathsf U_d(g)`$ fixing every frame vector.
- Each $`\delta\in\{\gamma,\gamma'\}`$ [has level](grh_filling_has_level.md) $`j`$. This requires a scalar $`u\in E`$ with $`u\bar u=1`$ such that $`\delta`$ [has a common flag vector](grh_has_common_flag_vector.md) at $`a`$ with coefficients $`(u,1)`$ for every flag index $`a`$ whose zero-based index is at least $`j`$. It also requires $`D_j(\delta)\ne0`$ and $`\varrho< j`$ if and only if the [term discriminant](grh_term_disc.md) $`\mathfrak d_S(\delta)`$ is nonzero. Here $`D_m(\delta)`$ is the leading principal minor of size $`m`$ of $`Z(\delta)=(\langle f_a,\delta f_b\rangle)_{a,b}`$ for the frame $`(e_1,\ldots,e_\varrho,z)`$, with $`D_0=1`$. The term discriminant is $`\mathfrak d_S(\delta)=D_{\varrho+1}(\delta)\overline{D_{\varrho+1}(\delta)}-N^2D_\varrho(\delta)\overline{D_\varrho(\delta)}`$ in $`E`$.

Let $`X`$ be the span of the isotropic frame vectors $`e_1,\ldots,e_\varrho`$. The link of $`\delta`$ consists of the pairs of classes of $`y`$ and $`\delta^{-1}y`$ in $`(X^\perp/X)^2`$ as $`y`$ ranges over the vectors orthogonal to both $`X`$ and $`\delta X`$. Identify $`X^\perp/X`$ with the middle space. The [common link](grh_common_link.md) $`V=\mathrm{link}^\circ(\gamma,\gamma')\subseteq X_0`$ is obtained by taking the pairs in both links whose two components are orthogonal to $`z`$, then projecting onto the $`\kappa`$-coordinates of the first component. Put $`i=\max\{k-\dim_E V,0\}`$, $`p=(c',\gamma)`$, and $`p'=(c',\gamma')`$. The pair weight is

```math
\mathsf w_j(c,c';\gamma,\gamma')=
\begin{cases}
\mathsf w^{\mathrm{term}}_{j,i}(c;p,p';V),&\text{if all the conditions above hold},\\
0,&\text{otherwise}.
\end{cases}
```

To specify the [term weight](grh_term_weight.md), let $`h=\mathrm{pos}_S(c,c',\gamma)`$ and $`h'=\mathrm{pos}_S(c,c',\gamma')`$ be the [term elements](grh_term_elem.md) of $`p`$ and $`p'`$ in the finite adelic unitary group in the lattice basis. Write $`\widehat{\mathcal O}_E`$ for the ring of integral finite adeles, $`g`$ for the product of the two level primes viewed as an idele, and $`I_j=\mathrm{Fin}(\varrho)_{< j}=\{a\in\mathrm{Fin}(\varrho):a< j\}`$. Define

```math
B_j=[\widehat{\mathcal O}_E^{I_j}:\widehat{\mathcal O}_E^{I_j}\cap g\widehat{\mathcal O}_E^{I_j}],\qquad
A=o_c(h,1,V),\qquad
Q=\mathrm{sat}(h').
```

The [frame-value index](grh_frame_value_index.md) $`A`$ is $`[M:M\cap M']`$. Here $`M`$ is the module of pairing vectors $`(\langle hf_\ell,y\rangle)_\ell`$ for integral $`y`$ in the class-$`c`$ adelic coordinates of $`V`$, and $`M'`$ is the integral adelic span of the pairing vectors $`(\langle hf_\ell,e_a\rangle)_\ell`$ for the isotropic frame vectors $`e_a`$, using the lattice-basis form. For the [saturation index](grh_saturation_index.md) $`Q`$, let $`C`$ be the integral adelic span of the isotropic frame vectors $`e_a`$ and their images $`h'e_a`$. Let $`B`$ be the intersection of the finite adelic span of those vectors with the ambient integral coordinate module. Then $`Q=[B:B\cap C]`$. All three indices are additive-group indices, with an infinite index recorded as $`0`$.

Let $`D=\mathrm{disc}(L_c\cap V)`$ be the [discriminant](grh_lattice_disc.md) of $`L_c\cap V`$, where $`L_c`$ is the $`X_0`$ part of the class-$`c`$ lattice. Write $`f`$ for the number of infinite places and $`\tau=\tau_S`$ for the [tail scale](grh_tail_scale.md) of $`S`$. The real [count weight](grh_count_weight.md) is

```math
M_i=\frac{|\overline{\mathsf S}|\,|\mathcal C_S|}{N^{kf}}(2\tau^2)^i,
```

where $`\overline{\mathsf S}`$ is the [reduction](grh_reduced_image.md) of the Bessel subgroup $`\mathsf S`$. With $`[x]_+`$ denoting the image of $`\max(x,0)`$ in $`[0,\infty]`$, the term weight is

```math
\mathsf w^{\mathrm{term}}_{j,i}(c;p,p';V)=
[M_i^{-1}]_+\,
\bigl[(D^{k+1})^{-1}\bigr]_+\,
\bigl[((B_j A)^k)^{-1}\bigr]_+\,
\bigl[(Q^k)^{-1}\bigr]_+.
```

The index values are viewed in $`\mathbb R`$ in this formula. Each reciprocal is taken in $`\mathbb R`$ with $`0^{-1}=0`$ before applying $`[\cdot]_+`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L387-L389)

```lean
/-- For congruent kept terms γ, γ' (`Filling.IsNearRep`) of level j, the weight `Filling.termWeight`
of (γ, γ') for the space T° = `commonLink` γ γ' and its codimension; otherwise 0. -/
def pairWeight c c' γ γ' := ite (S.CongruentTerms c c' γ γ' ∧
  (S.IsNearRep c c' γ ∧ S.HasLevel j γ) ∧ S.IsNearRep c c' γ' ∧ S.HasLevel
  j γ') (S.termWeight j (𝔰.k - finrank E (commonLink γ γ')) c (c', γ) (c', γ') (commonLink γ γ')) 0
```
