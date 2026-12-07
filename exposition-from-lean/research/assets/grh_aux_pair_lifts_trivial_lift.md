---
type: lemma
title: "The trivial lift has the constant rank-one Hecke system"
status: draft
source:
  kind: note
depends_on: [grh_hecke_transfer_of_equivariant, grh_proj_on_name_vac_elem, grh_trivial_lift_eq_std_class_sum_translate, grh_char_unramified_at, grh_places_level_modulus, lib_finite_class_number_definite_groups, grh_is_compact_kf, grh_is_open_level_of, grh_is_spherical_with_trivial_hecke, grh_level_of_le_kf, grh_rep_apply_apply]
uses_definitions: [grh_l_value_data_aux_pair, grh_trivial_lift, grh_is_spherical_with, grh_hecke_poly_eval, grh_upsilon_u1, grh_aut_char, grh_std_class_sum, grh_l_value_data_chosen_level, grh_kernel_value, grh_cm_type_2, grh_weil_data, grh_l_value_data, grh_kernel_form, grh_frob_value, grh_aux_pair_a, grh_aux_pair_b, grh_hecke_poly_op, grh_hecke_split, grh_aux_pair_lifts, grh_aux_datum, grh_pair_weil, grh_trivial_hecke, grh_level_places, grh_level_modulus, grh_proj_on, grh_rank_twist, grh_has_weight, grh_formalization_conventions, grh_form_v, grh_jet_series, grh_pair_theta_kernel, grh_space_char, grh_std_space_2, grh_right_regular]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "LValueData.auxPair_lifts_trivialLift"
  module: "New.Exchange.CharacterLiftNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CharacterLiftNorm.lean"
  lines: "174-184"
  statement_hash: "ce062c76857c"
  proof_hash: "e83fcbda326b"
---

## Statement

Let $`E`$ be a field equipped with a CM type and Weil data $`\mathcal W_E`$, let $`n`$ be a finite type, and let $`X`$ be an element of $`\mathcal X^{\mathrm{lift}}(E,n)`$, the type of level, jet, and character data for a definite unitary lift over $`E`$ indexed by $`n`$. Put $`N=|n|`$, $`O=O_{\mathcal X}`$, and $`y=\Xi_X=\mathrm{class\,sum}(K_{\mathcal X,\mathrm{chosen}},K_{\mathcal X})`$. Here $`O`$ has source index set $`\{*\}`$, and $`N>1`$ is part of the data of $`X`$. Set $`k=N-1`$ and let $`\Sigma_O`$ be the set of chosen and twist places of $`O`$.

For every finite place $`w`$ of $`E`$ with $`\bar w\ne w`$, if $`w\notin \Sigma_O\cup\overline{\Sigma_O}`$, then the underlying function of $`y`$ is spherical at $`w`$ for the right regular representation $`R`$ on functions on $`G_f(E,n)`$, and, for every $`T\in\mathbb C`$,

```math
\mathcal H_{\mathrm{split}}(R,w,T)y
=
\left[\prod_{\ell=0}^{k-1}(1-q_w^{\ell}\alpha_w T)\right]
\left(1-\frac{q_w^k\alpha_w}{\beta_w}T\right)y,
```

where $`q_w`$ is the absolute norm of $`w`$, $`\alpha_w=\mathrm{frob\,value}_{a_O}(\{*\},w)`$, and $`\beta_w=\mathrm{frob\,value}_{b_O}(n,w)`$. Spherical means fixed by the subgroup $`K_w`$. The right regular action is $`(R(h)v)(x)=v(xh)`$. The Hecke polynomial operator is defined by

```math
\mathcal H_{\mathrm{split}}(R,w,T)
=\sum_{i=0}^{N}(-T)^i q_w^{\binom{i}{2}}\,T_{\mathrm{split}}(R,w,i).
```

Division is complex field division, with inverse of zero defined to be zero. No nonvanishing condition on $`y`$ is asserted. Equivalently, $`\mathrm{Lifts}_O(y,1)`$, where $`1`$ is the system whose value at every place and every coefficient index is $`1`$.

## Proof

Fix a finite place $`w`$ with $`\bar w\ne w`$ and $`w\notin\Sigma_O\cup\overline{\Sigma_O}`$. The source and target of $`O`$ are the standard definite spaces $`I_1`$ and $`I_n`$ ([Definitions A.484](../definitions/grh_l_value_data_aux_pair.md) and [A.121](../definitions/grh_std_space_2.md)). Put $`V=\mathrm{Hom}(I_1,I_n)`$, and let $`f\in\mathcal S(V)`$ be the underlying vector of $`\Upsilon_O`$ ([Auxiliary finite datum on the Hermitian space of homomorphisms](../definitions/grh_aux_datum.md)). The source and target ranks are $`1`$ and $`N=1+k`$.

If a norm-one adele $`u`$ has integral finite part, then so does $`u^{-1}=\bar u`$, since conjugation carries each local ring of integers to the corresponding conjugate local ring. Thus $`u_f`$ is an integral unit, all its residues are nonzero, and $`|u_\tau|=1`$ at every infinite place $`\tau`$. The only source sign is $`+1`$, so $`a_O=\upsilon_{U(1)}^0=1`$ ([Definition A.414](../definitions/grh_aux_pair_a.md) and [Continuous characters of the norm-one adeles trivial on diagonal field elements](../definitions/grh_aut_char.md)). The archimedean factors with exponent zero and the trivial tame characters evaluated on these residues all equal $`1`$. Hence $`a_O`$ has weight zero with the constant family of trivial tame characters ([Definition A.200](../definitions/grh_has_weight.md)), and the finite part of its base change is unramified at $`w`$ by [Unramifiedness of base change when both conjugate residue characters are trivial](grh_char_unramified_at.md).

Put $`j=\lfloor N/2\rfloor`$ and let $`d(\tau)`$ be the jet degree at $`\tau`$. The theta kernel uses the rank twist $`b_O=\mu_O\upsilon_{U(1)}^j`$ ([Theta kernel of the auxiliary pair with the standard definite space](../definitions/grh_pair_theta_kernel.md) and [Rank twist of an automorphic character of the norm-one torus](../definitions/grh_rank_twist.md)). For the same $`u`$, the Weil datum gives $`\upsilon_{U(1)}(u)=\prod_\tau u_\tau`$ ([Definition A.85](../definitions/grh_weil_data.md)). The weight formula for $`\mu_O`$ in [Definition A.484](../definitions/grh_l_value_data_aux_pair.md) therefore gives

```math
b_O(u)=\left(\prod_\tau u_\tau^{-d(\tau)}\right)
\prod_{v:\,\psi_v\ne1}\psi_v(\mathrm{red}_v u_f).
```

Indeed the exponent at $`\tau`$ changes from $`-(d(\tau)+j)`$ to $`-d(\tau)`$, and the finite support of the tame family stays the same. Conjugation is an involution, so both $`w`$ and $`\bar w`$ lie outside the level places of $`O`$, which are those of $`X`$. Thus $`\psi_w=\psi_{\bar w}=1`$, and the same unramifiedness criterion applies to the finite part of the base change of $`b_O`$.

By the definition of $`\Upsilon_O`$, the vector $`f`$ is the named vacuum for the modulus $`\mathfrak m_S(2)`$ of the level-place data $`S`$ of $`O`$. Its prime divisors are exactly $`\Sigma_O`$ by [Lemma A.230](grh_places_level_modulus.md). Since $`(\Sigma_O\cup\overline{\Sigma_O})\cap\{w\}=\varnothing`$, the projection identity $`P_V^{\{w\}}f=f`$ follows from [Projections away from the conjugation closure fix named vacuum vectors](grh_proj_on_name_vac_elem.md).

Let $`G_1=G_f(E,\{*\})`$, let $`\Gamma`$ be the finite adelic image of the rational points of the unitary group of $`I_1`$, and put $`K_0=K_f(E,\{*\})`$ and $`K=K_{\mathcal X,\mathrm{chosen}}`$. In rank one, $`K`$ is the inverse image of the trivial subgroup under the family of reductions on $`K_0`$ at the chosen places ([Principal congruence subgroup of finite adelic U(1) at the chosen places](../definitions/grh_l_value_data_chosen_level.md)). [Lemmas A.147](grh_level_of_le_kf.md) and [A.148](grh_is_open_level_of.md) give $`K\subseteq K_0`$ and show that $`K`$ is open in $`G_1`$. An open subgroup is closed, so $`K`$ is compact as a closed subgroup of the compact group $`K_0`$ (Compactness of the integral subgroup $`K_0`$ of the finite adelic unitary group. [↗](grh_is_compact_kf.md)). The quotient $`K_0/K`$ is compact and discrete, hence finite.

Apply Borel's class-number theorem to the norm-one torus of $`E/E^+`$, viewed over $`\mathbb Q`$ by restriction of scalars [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, §5, p. 19]. In its multiplication representation on $`E`$ in a $`\mathbb Z`$-basis of $`\mathcal O_E`$, the finite integral subgroup is $`K_0`$, because multiplication preserves the lattice $`\widehat{\mathcal O}_E`$ exactly for the integral units. The archimedean group $`G_\infty`$ is the compact product of the unit circles for the definite line. The full adelic group is therefore $`G_\infty\times G_1`$, and the standard open subgroup in the class-number theorem is $`G_\infty\times K_0`$. Inversion and projection to the finite factor identify the double cosets of the theorem with $`\Gamma\backslash G_1/K_0`$. If $`g_i`$ represent these finitely many classes and $`u_j`$ represent $`K_0/K`$, then the elements $`g_i u_j`$ meet every double coset in $`\Gamma\backslash G_1/K`$.

For each $`g\in G_1`$, the compact subgroup $`G_\infty\times gKg^{-1}`$ meets the diagonal rational subgroup in a finite set by Borel's discreteness argument [Borel, *Some finiteness properties of adele groups over number fields*, §4.1, p. 17]. Projection to the finite factor identifies this intersection with $`\Gamma\cap gKg^{-1}`$, since the rational embedding into the finite adeles is injective. Thus the chosen-level class set and all its stabilizers are finite.

Let $`W=\{F\colon G_f(E,n)\to C_\kappa\}`$ with pointwise operations, where $`C_\kappa`$ is the Weyl coordinate space of [Definition A.411](../definitions/grh_form_v.md), and denote the underlying function of $`y`$ by $`Y`$. For $`v\in\mathcal S(V)`$, define

```math
\Lambda(v)(x)=
\sum_{c\in\Gamma\backslash G_1/K}
\frac{\mathsf K_{\mathcal X,1}(v;g_c,x)}
 {\#(\Gamma\cap g_cKg_c^{-1})},
```

using the representatives in [Class sum for the standard definite unitary space](../definitions/grh_std_class_sum.md). Each kernel evaluation is complex-linear in $`v`$. The Weil operator and the scale-one Taylor-series map are complex-linear, and the kernel formula is a fixed linear combination of Taylor coefficients ([Scaled formal theta Taylor series](../definitions/grh_jet_series.md) and [One-row Schur-jet kernel value at finite adelic points](../definitions/grh_kernel_value.md)). The sum is finite, and its weights are fixed rational scalars. Hence $`\Lambda\colon\mathcal S(V)\to W`$ is complex-linear. The kernel form at $`g_c`$ has value $`\mathsf K_{\mathcal X,1}(f;g_c,x)`$ at $`x`$, so the definition of the trivial lift gives $`\Lambda(f)=Y`$ ([Definition A.485](../definitions/grh_trivial_lift.md)).

Let $`\pi`$ be the trivial representation of $`G_1`$ on $`W`$, and let $`R`$ be the right regular representation of $`G_f(E,n)`$ on $`W`$. Write $`\Omega(g,h)=\omega_{a_O,b_O}((1,g),(1,h))`$ for the finite action in the pair theta kernel ([Determinant-twisted Weil representation on the Hom space](../definitions/grh_pair_weil.md)). For all $`t,g\in G_1`$ and $`x,h\in G_f(E,n)`$, the representation law gives $`\Omega(t,x)\Omega(g,h)=\Omega(tg,xh)`$ ([Composition law for a monoid representation by bounded linear operators](grh_rep_apply_apply.md)). Since the kernel evaluation applies the same Taylor and Schur operations after the action, it follows that

```math
\mathsf K_{\mathcal X,1}(\Omega(g,h)f;t,x)
=\mathsf K_{\mathcal X,1}(f;tg,xh).
```

Summing over $`t=g_c`$ with the fixed class weights evaluates the class sum of the right-translated kernel form at $`xh`$ ([Algebraic theta-kernel form at a fixed finite adelic point](../definitions/grh_kernel_form.md)). The right-translation identity identifies that sum of forms with $`y`$ ([Trivial lift equals the class sum of the right-translated kernel form](grh_trivial_lift_eq_std_class_sum_translate.md)). Consequently

```math
\Lambda(\Omega(g,h)f)(x)
=Y(xh)
=\bigl[\pi(g)R(h)\Lambda(f)\bigr](x).
```

The rank condition, unramifiedness, projection identity, linearity, and equivariance give the hypotheses of [Spherical Hecke transfer under finite adelic equivariance](grh_hecke_transfer_of_equivariant.md). Its Frobenius scalars are $`\alpha_w`$ and $`\beta_w`$ by the ranks and the definition of the Frobenius value ([Definition A.295](../definitions/grh_frob_value.md) and [Twisted base change of an automorphic character](../definitions/grh_space_char.md)). In particular, $`\beta_w\ne0`$ because it is a unitary character value times the positive scalar $`q_w^{N/2}`$. The transfer gives sphericality of $`Y`$ for $`R`$ at $`w`$ and the identity

```math
\mathcal H_{\mathrm{split}}(R,w,T)Y
=\left[\prod_{\ell=0}^{k-1}(1-q_w^\ell\alpha_wT)\right]
\mathcal H_{\mathrm{split}}\!\left(\pi,\bar w,\frac{q_w^k\alpha_w}{\beta_w}T\right)Y
\qquad (T\in\mathbb C).
```

Every vector is $`\pi`$-invariant, and $`\bar w`$ is split because its conjugate is $`w\ne\bar w`$. On invariant vectors the Hecke polynomial at $`\bar w`$ is the trivial polynomial, which in rank one is $`1-U`$ ([Definition A.291](../definitions/grh_is_spherical_with.md), [The Hecke polynomial on finite adelic unitary invariants](grh_is_spherical_with_trivial_hecke.md), and $`\left((q,m,X)\mapsto\prod_{l=0}^{m-1}(1-q^{l}X)\right)`$ [↗](../definitions/grh_trivial_hecke.md)). Therefore $`\mathcal H_{\mathrm{split}}(\pi,\bar w,U)Y=(1-U)Y`$ for every $`U\in\mathbb C`$. Substituting $`U=q_w^k\alpha_wT/\beta_w`$ into the transfer identity gives the claimed scalar action on $`Y`$.

Finally, for the constant coefficient system $`1`$ in source rank one, [Definition A.290](../definitions/grh_hecke_poly_eval.md) gives

```math
\mathrm{Hecke\,evaluation}(\{*\},w,1,U)
=\sum_{i=0}^{1}(-U)^i q_w^{\binom{i}{2}}=1-U.
```

At $`U=q_w^k\alpha_wT/\beta_w`$, this is the second factor of the scalar just obtained. The first factor is the rank-$`k`$ trivial Hecke polynomial at $`\alpha_w T`$. Since $`w`$ was arbitrary under the split and level conditions, sphericality and the scalar identity give $`\mathrm{Lifts}_O(y,1)`$ by [Definition A.419](../definitions/grh_aux_pair_lifts.md). The identities also hold for $`Y=0`$.

*Results from the literature on which this result depends:* Finite class numbers and finite stabilizers for definite groups [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, §5, p. 19; §4.1, p. 17].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L174-L184)

```lean
lemma LValueData.auxPair_lifts_trivialLift : X.auxPair.Lifts X.trivialLift 1 := fun _ hw h ↦ by
  have := hecke_transfer_of_equivariant (k :=
    X.auxPair.rankDiff) (by simp [X.one_lt_card.le]) (X.a_hasWeight.charUnramifiedAt rfl rfl) (by
    apply X.b_hasWeight.charUnramifiedAt <;> grind [unramified]) hw (f :=
    X.auxPair.auxDatum.1) (projOn_name_vacElem _ (by aesop)) (stdClassSum X.chosenLevel
    fun g ↦ by use ⟨(X.kernelValue 1 · g), ?_⟩ <;> simp [kernelValue, funext_iff]) 1 (rightRegular
    ..) fun g _ ↦ by ext1; simpa [trivialLift, kernelValue,
    rep_apply_apply] using! congr($(X.trivialLift_eq_stdClassSum_translate g) _).symm
  rw [show (_ : _ →ₗ[ℂ] _) _ = ↑X.trivialLift by ext1; simp [trivialLift]; rfl] at this
  simpa [IsSphericalWith, (isSphericalWith_trivialHecke _ _).2, heckePolyEval, smul_smul,
    sum_range_succ]
```
