---
type: lemma
title: "Nonvanishing of the carrier theta lift"
status: draft
source:
  kind: note
depends_on: [grh_is_sharp_mod_datum, grh_lin_subst_letter_minor, grh_real_inner_real_pair_weil_eq_hol_minors_pi, grh_poly_vector_injective, grh_heisenberg_is_vacuum_eq_zero_of_model_inner_self, grh_mem_rapid_functions, grh_one_le_first_minimum, grh_exists_is_compact_of_definite, grh_adelic_cutoff_finite_volume_level, grh_integral_quot_measure_tsum, grh_inner_product_formula, grh_exists_dual_datum, grh_pair_weil_integrated_all, grh_proj_real_of_mem_finite_part, grh_pair_weil_integrated_fin, grh_data_inner_integrated, lib_adele_fundamental_domain_volume, grh_mat_rat_embed]
uses_definitions: [grh_carrier_form, grh_hol_minors_pi, grh_cm_type_2, grh_weil_data, grh_rapid_functions, grh_real_inner, grh_real_pair_weil, grh_space_petersson, grh_letter_minor, grh_poly_vector, grh_mod_datum]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "carrierForm_ne_zero"
  module: "New.Rows.NaturalFormNear"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/NaturalFormNear.lean"
  lines: "39-50"
---

## Statement

Let $`E`$ be a CM field with a chosen [CM type](../definitions/grh_cm_type_2.md) and [Weil data](../definitions/grh_weil_data.md), and let $`m > 0`$ be a natural number. Then the [carrier theta lift](../definitions/grh_carrier_form.md) $`\mathrm{carrierForm}_{E,m}`$ (the theta lift of the constant function $`1`$ from $`U(0,m)`$ to $`U(2m,m)`$) is not identically zero.

## Proof

Suppose $`\mathrm{carrierForm}_{E,m}=0`$. The constant function $`1`$ is continuous and invariant under left translation by rational points and right translation by the whole finite adelic group, so it is automorphic and fixed by the level subgroup. All source signs are $`-1`$, so [rapid decay for equal signs](grh_mem_rapid_functions.md) puts $`1`$ in the space of [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md). The height bound in this argument holds for every adelic translate. Indeed, let $`J`$ be the source form, $`z`$ a translated frame and $`y`$ a nonzero vector of its lattice. The scalar $`a=-y^*Jy`$ lies in the maximal real subfield and is integral because the finite coordinates of $`z^{-1}y`$ are integral and the finite Gram matrix in that frame is the identity. Each real conjugate of $`a`$ is the squared Euclidean norm of the corresponding archimedean coordinates of $`z^{-1}y`$. These conjugates are positive, so their product is a positive integer and at least one is at least $`1`$. Thus every such vector has archimedean length at least $`1`$, as in the [first-minimum bound for equal signs](grh_one_le_first_minimum.md). The capped first minimum and its reciprocal, the height, are both $`1`$ on every translate. Write $`S,T`$ for the source and target, $`v`$ for the carrier's Fock vector, and $`f`$ for its adelic datum. Write $`\Theta(f',1)`$ for the lift with the carrier's characters $`(\upsilon_{U(1)}^m,1)`$, so $`\Theta(f,1)`$ is the carrier. The unit ideal has no prime divisors, and its residue ring is the zero ring. Thus the residue matrix space and the residue general linear group each have one element. The constant input $`F=1`$ has $`\sum_y|F(y)|^2=1`$, the left-inverse condition holds with $`L=0`$, and the kernel of reduction is the whole integral subgroup $`K_0`$. The source signs agree and the second character has weight zero and trivial tame part. Hence the [sharpness formula](../assets/grh_is_sharp_mod_datum.md) gives mass $`c=1/(1\cdot1)=1`$. In particular, $`f`$ is clean and is fixed by the finite vacuum projection at every finite set of places.

Both source functions are the rapidly decreasing, $`K_0`$-fixed constant $`1`$, and the ranks satisfy $`2m<3m`$. The [stable-range inner-product formula](grh_inner_product_formula.md) therefore gives, for any test datum $`f'`$,
```math
\langle\Theta(f',1),\Theta(f,1)\rangle_T
=V_T\int_{G_S}\langle f',\omega_{1,1}(g,1)f\rangle\,\langle1,R(g)1\rangle_S\,dg ,
```
where $`R(g)`$ is right translation, $`dg`$ is the adelic Haar measure giving $`K_0`$ finite-part mass one, and $`V_T`$ is the target quotient volume. For both $`S`$ and $`T`$, the adelic unitary group is closed in the second-countable locally compact Hausdorff space of adelic matrices. Indeed, for the standard adelic Gram matrix $`H`$, the equation $`g^*Hg=H`$ is closed and forces $`g`$ to be invertible since $`H`$ is invertible. Each group thus has these topological properties and carries its Borel Haar measure. In rational coordinates, [discreteness of the diagonal number field](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md) isolates the identity entrywise. Explicitly, take the open neighborhood where every entry of $`g-I`$ is integral at all finite places and has absolute value less than $`1`$ at every infinite place. For a rational matrix each such entry is an algebraic integer. If it were nonzero, its absolute field norm would be a positive integer strictly less than $`1`$. By the [matrix formula for the rational embedding](grh_mat_rat_embed.md), the rational subgroup in each adelic group is the conjugate of these rational unitary matrices by its frame. Frame conjugation is a homeomorphism, so both subgroups are discrete. The target volume is [finite by part 5](grh_adelic_cutoff_finite_volume_level.md). For positivity, take the indicator of a relatively compact open identity neighborhood in $`G_T`$. It is Haar-integrable, and [unfolding](grh_integral_quot_measure_tsum.md) gives its orbit sum integral equal to the positive Haar volume of the neighborhood. Hence the target quotient measure has positive mass. Taking $`f'=f`$ gives an integrable diagonal integrand $`k(g)`$. The assumed vanishing of $`\Theta(f,1)`$ makes every pairing on the left zero, including the self-pairing.

For each finite set $`B`$ of finite places, the vacuum projection fixes $`f`$, so the [dual datum](grh_exists_dual_datum.md) gives a test vector $`f'_B`$ whose mixed coefficient equals the diagonal coefficient on elements integral at $`B`$ and vanishes elsewhere. Using $`f'_B`$ in the formula and cancelling $`V_T>0`$ shows that the integral of $`k`$ over those elements is zero. As $`B`$ exhausts the finite places, the domains decrease to $`G_{S,\infty}\times K_0`$. Dominated convergence with majorant $`|k|`$ gives zero for the integral on this intersection. To evaluate this integral, put $`V=\mathrm{Hom}(S,T)`$ and let $`D`$ be the sharp datum obtained by applying the naming operator for $`F=1`$ at the unit modulus to the adelic vacuum. By the [definition of the modular datum](../definitions/grh_mod_datum.md), $`f=I_V(v)D`$, where $`I_V`$ is the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md). For $`x\in G_{S,\infty}`$ and $`u\in K_0`$, write $`W_u=\omega_{1,1}((1,u),1)`$. Both characters in the Weil coefficient are trivial, with weight zero and trivial tame part. The [factorization of the integrated Weil action](grh_pair_weil_integrated_all.md), with target element $`1`$, gives
```math
\omega_{1,1}((x,u),1)f=I_V\bigl(\omega^\infty_{0,0}(x,1)v\bigr)W_uD.
```
Sharpness puts $`D`$ in the span of finite Heisenberg translates of the vacuum, so the [real vacuum projection fixes](grh_proj_real_of_mem_finite_part.md) $`D`$. Applying [finite Weil commutation](grh_pair_weil_integrated_fin.md) to the Gaussian vacuum vector shows that $`W_u`$ commutes with this projection, so the projection also fixes $`W_uD`$. The [pairing of integrated vectors](grh_data_inner_integrated.md) therefore gives
```math
\langle f,\omega_{1,1}((x,u),1)f\rangle_V
=\langle v,\omega^\infty_{0,0}(x,1)v\rangle\,\langle D,W_uD\rangle_V.
```
There are no exceptional places, and the sharp datum's level subgroup is $`K_0`$ itself. Thus the [coefficient and mass identities for the sharp datum](grh_is_sharp_mod_datum.md) give $`\langle D,W_uD\rangle_V=\langle D,D\rangle_V=c`$, since the level index is one. Right translation by $`(1,u)`$ fixes the constant function, and $`K_0`$ has mass one for the Haar measure on the finite adelic group. Integrating first over $`u`$ gives the restricted integral as
```math
c\int_{G_{S,\infty}}\langle v,\omega^\infty_{0,0}(x,1)v\rangle\,\langle1,R((x,1))1\rangle_S\,dx ,
```
where $`dx`$ is the product of the archimedean Haar measures. Since $`c=1`$, the real integral vanishes. For each integration point $`x`$, right translation by $`x`$ fixes $`1`$. The [Petersson pairing](../definitions/grh_space_petersson.md) of the two constant functions is thus the volume of the adelic quotient $`[U(0,m)]`$. The source is [cocompact modulo its rational points](grh_exists_is_compact_of_definite.md) since its signs agree, and its quotient measure has [finite mass by part 5](grh_adelic_cutoff_finite_volume_level.md). To see positivity, apply [unfolding](grh_integral_quot_measure_tsum.md) to the indicator of a relatively compact open identity neighborhood. Its orbit sum integrates against the quotient measure to the positive Haar volume of the neighborhood.

Let $`v`$ be the carrier's [polynomial Fock vector](../definitions/grh_poly_vector.md). Its polynomial uses only positive pair-sign variables, since the source columns and the selected target rows both have sign $`-1`$. By the [linear substitution formula](../assets/grh_lin_subst_letter_minor.md), substitution multiplies each place's [determinant minor](../definitions/grh_letter_minor.md) by the principal minor of the source matrix at $`x`$ on the negative indices. Taking $`2m`$-th powers and multiplying over the infinite places gives the substitution identity for the [matrix coefficient factorization](../assets/grh_real_inner_real_pair_weil_eq_hol_minors_pi.md), with negative-minor exponent $`2m`$ and positive-minor exponent $`0`$. In the factorization, the first weight on the source indices is $`2m-2m-0=0`$, since the target has $`2m`$ positive indices and the second character has weight $`0`$. The other weight is $`0`$ because all source indices are negative. Both [holomorphic minor factors](../definitions/grh_hol_minors_pi.md) are evaluated at $`x`$ and equal $`1`$ for every $`x`$. The coefficient of the [real Weil action](../definitions/grh_real_pair_weil.md) against $`v`$ is therefore constant, equal to the [self-pairing](../definitions/grh_real_inner.md) $`\langle v,v\rangle`$.

The row map $`\mathrm{inr}`$ and the identity column map are injective, so each determinant minor is a nonzero polynomial, and so is the product of their $`2m`$-th powers. [Injectivity of the polynomial-to-Fock map](../assets/grh_poly_vector_injective.md) gives $`v\ne 0`$. By [definiteness of the vacuum model pairing](../assets/grh_heisenberg_is_vacuum_eq_zero_of_model_inner_self.md), $`\langle v,v\rangle\ne 0`$. At every infinite place the unitary group of the negative identity is the usual compact unitary group. Their finite product therefore has finite positive Haar volume. The integral is the nonzero self-pairing times this volume and the positive quotient volume, contradicting its vanishing.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/NaturalFormNear.lean#L39-L50)

```lean
lemma carrierForm_ne_zero : carrierForm E m ≠ 0 := by
  have c a := (realInner_realPairWeil_eq_holMinorsPi (E := E) (-1) (1 ⊕ᵥ -1) (∏ τ,
    letterMinor τ (@inr (Fin a) (Fin m)) id ^ a) (by aesop (add safe [prod_mem,
    sum_mem], simp [letterMinor, det_apply', pairSign])) (ν := 0) · 0 fun _ ↦ by
    simpa [linSubst_letterMinor (κ := -1) (elim_inr _ _) Function.injective_id, smul_pow] using
      prod_smul ..)
  have : CompactSpace (@USign (Fin m) _ (-1)) := (by simp [U] : USign _ = U 1).substr inferInstance
  apply mt (integral_eq_zero_of_lift_eq_zero (isSharp_modDatum _ 1 ?_ 0 (by subsingleton) ..)
    _ ?_ ?o ?_ · 0 ?o) <;> simp [Space.IsAutomorphic.mem_rapidFunctions, prod_eq_zero_iff, c,
    Space.petersson, holMinorsPi, holMinors, Heisenberg.IsVacuum.eq_zero_of_modelInner_self.mt,
    inr_injective, MeasureTheory.measureReal_univ_ne_zero, Function.injective_id,
    Space.isAutomorphic_const, NeZero.pos]
```
