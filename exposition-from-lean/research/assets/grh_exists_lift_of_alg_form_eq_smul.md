---
type: lemma
title: "The theta lift for a definite unitary pair as a scaled algebraic class integral"
status: draft
source:
  kind: note
depends_on: [grh_params_correspond_iff, grh_staircase_harmonic_highest, grh_lowest_k_type_eq, grh_diagram_weight_apply, grh_eval_schur_coeff_poly, grh_schur_mul_vec_weyl_eval, grh_eval_to_poly, grh_exists_level_pair_weil, grh_integral_mul_eq_class_integral, grh_pair_weil_integrated_fin, grh_pair_weil_integrated_all, grh_real_pair_weil_schur_coeff_poly, grh_gram_form_apply, grh_star_highest_vector, grh_schur_jet_jet_series_eq_smul, grh_dot_product_schur_jet_mul_vec, grh_gap_exists_is_joint_harmonic, grh_gap_unique, grh_jet_jet_series_eq_theta, lib_finite_class_number_definite_groups, grh_to_poly_weyl_eval, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_is_hc_param_2, grh_is_lift_weight, grh_aut_char, grh_has_weight, grh_theta_kernel_2, grh_pair_theta_ker, grh_std_space_2, grh_integrated, grh_joint_harmonic, grh_of_alg_form, grh_std_level_index, grh_fits_ranks, grh_schur_coeff_poly, grh_highest_vector, grh_weyl_gram_over, grh_perm_array, grh_highest_poly, grh_tableau_poly, grh_weyl_kernel, grh_row_subst, grh_minor_2, grh_boxes, grh_weyl_index, grh_gram_form, grh_conj_weyl_rep, grh_alg_form_coeff, grh_kernel_lift, grh_space_finite_part, grh_fock_dual_pair_std, grh_poly_vector, grh_alg_form, grh_kernel_2, grh_space_quot_measure, grh_params_correspond, grh_weyl_eval, grh_det_pow_2, grh_schur_det_exp, grh_to_poly, grh_jet_series, grh_schur_jet, grh_class_integral, grh_is_level_2, grh_class_sum, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_lift_ofAlgForm_eq_smul"
  module: "Lib.Weil.CompactLift.RallisFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/RallisFormula.lean"
  lines: "58-87"
  statement_hash: "47d5fbb332a1"
  proof_hash: "86665dbbf6e0"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets of cardinalities $`N,N'`$, and let $`I_n,I_{n'}`$ be the corresponding standard definite Hermitian spaces with their standard lattices. Write $`V_E^\infty`$ for the infinite places of $`E`$. Fix $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$, $`e_a,e_b,e_c:V_E^\infty\to\mathbb Z`$, and integer parameters $`l:V_E^\infty\to(n\to\mathbb Z)`$ and $`l':V_E^\infty\to(n'\to\mathbb Z)`$. Assume that $`l`$ is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e_c)`$ and that $`l'`$ is twice the Harish–Chandra parameter of $`(\kappa,e_a)`$. In rank $`M`$, with $`e=e_c`$ for $`l`$ and $`e=e_a`$ for $`l'`$, this means that at each $`w`$ the parameter vector is injective and that each of its entries is of the form

```math
2\left(e(w)+\sum_{p< h< M}\kappa_w(h)\right)+M-1-2p\qquad\text{for some }p\in\{0,\ldots,M-1\}.
```

Assume that $`(\kappa,e_b,e_c)`$ is a [lift weight](../definitions/grh_is_lift_weight.md) from $`n`$ to $`n'`$, meaning that $`N< N'`$, that $`\kappa_w(h)=0`$ whenever $`N< h< N'`$ at every $`w`$, and that $`e_c(w)=e_b(w)+\kappa_w(N)`$ at every $`w`$. Fix $`c\in\mathbb C`$ with $`c\ne0`$.

Write $`G_n=G_{n,\infty}\times G_{n,f}`$ for the adelic unitary group of $`I_n`$, and use the analogous notation for $`I_{n'}`$. Let $`V=\mathrm{Hom}(I_n,I_{n'})`$ and let $`\mathcal W_f=\mathcal W_f(V)`$ be the [finite part](../definitions/grh_space_finite_part.md), the complex span in the adelic Weil model $`\mathcal S(V)`$ of the finite Heisenberg translates of the vacuum. Let $`P=P^{\mathrm{harm}}_{l,l'}`$ be the [joint harmonic polynomial](../definitions/grh_joint_harmonic.md) for the weights $`e_a,e_b`$ and signs $`1,1`$. This is the product, in the separate variable blocks $`w`$, of the chosen joint harmonic polynomials for the parameters $`l'_w,-l_w`$ and the [standard Fock dual pair](../definitions/grh_fock_dual_pair_std.md) $`T^{\mathrm{std}}_{e_a(w),-e_b(w)}`$ with signs $`1,1`$. The definition uses an arbitrary polynomial at a place where the joint harmonic predicate has no witness. Write $`v_P`$ for its image under the [polynomial vector map](../definitions/grh_poly_vector.md), and $`I_V(v_P)f`$ for the [integrated Heisenberg action](../definitions/grh_integrated.md) on the underlying Weil-model vector of $`f`$.

For a finite index set $`m`$ and any weight map $`e:V_E^\infty\to\mathbb Z`$, let $`W_m=\mathbb C^{I_{m,\kappa}}`$, with $`I_{m,\kappa}`$ the [Weyl index set](../definitions/grh_weyl_index.md), and let $`B_m`$ be its Weyl Gram matrix. Write $`\overline\rho^{\,m}_{\kappa,e}`$ for the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) on $`W_m`$. An element of $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(m)`$, the space of [algebraic forms](../definitions/grh_alg_form.md), is a $`W_m`$-valued function on $`G_{m,f}`$ with open right stabilizer, equivariant for left translation by rational points through the archimedean restriction of $`\overline\rho^{\,m}_{\kappa,e}`$. For such an element $`\varphi`$ and any parameter $`\ell:V_E^\infty\to(m\to\mathbb Z)`$, its [highest-vector coefficient](../definitions/grh_of_alg_form.md) $`F^{\ell,e}_\varphi`$ is given by

```math
F^{\ell,e}_\varphi(x,g)=v_\ell^* B_m\overline\rho^{\,m}_{\kappa,e}(x^{-1})\varphi(g),\qquad v_\ell=v^+_{\kappa,\ell},
```

where $`v^+_{\kappa,\ell}`$ is the [highest weight coordinate vector](../definitions/grh_highest_vector.md).

There exists $`\beta\in\mathbb C`$ with the following property. For every pair $`a,b`$ of continuous circle-valued characters of the norm-one ideles of $`E`$ trivial on rational points, for every pair $`\psi,\psi'`$ of families of complex multiplicative characters of the residue fields at the finite places of $`E`$, and for every pair of witnesses that $`a`$ [has weight](../definitions/grh_has_weight.md) $`e_a`$ with tame residue characters $`\psi`$ and that $`b`$ has weight $`e_b`$ with tame residue characters $`\psi'`$, take any open subgroup $`K\le K_0\le G_{n,f}`$, where $`K_0`$ is the standard lattice stabilizer. The weight condition requires that all but finitely many residue characters be trivial and that on norm-one ideles with integral finite part the character equal the product of the archimedean powers of the specified weight and the specified residue characters of the reductions. Take any finite-data [abstract theta kernel](../definitions/grh_kernel_2.md) $`k\in\mathcal K^{n,n'}_{\kappa,e_c,e_a}(K,\mathcal W_f)`$, and suppose that $`k=k^\theta_c`$ is the [theta kernel of the standard definite pair](../definitions/grh_theta_kernel_2.md) for the indicated lift-weight and character-weight witnesses. Then, for every $`f\in\mathcal W_f`$ and $`\varphi\in\mathcal A^{\mathrm{sm}}_{\kappa,e_c}(n)`$, one has the following equality of complex-valued functions on $`G_{n'}`$.

```math
\mathrm{Lift}_{a,b}\bigl(I_V(v_P)f,F^{l,e_c}_{\varphi}\bigr)
=\frac{\beta}{[K_0:K]}\,F^{l',e_a}_{\Theta_k(f)\varphi}.
```

Here $`\mathrm{Lift}_{a,b}(u,F)(h)`$ is the integral of $`\theta_V(\omega_{a,b}(g,h)u)F(g)`$ against the standard [quotient measure](../definitions/grh_space_quot_measure.md) $`\mu_{I_n}`$. The pair Weil action $`\omega_{a,b}`$ uses the action on matrices $`X\mapsto hXg^{-1}`$ and the twist $`a(\det h)b(\det g)^{-1}`$. The finite [theta lift](../definitions/grh_kernel_lift.md) $`\Theta_k(f)\varphi`$ uses the class integral at level $`K`$ of $`g\mapsto \mathcal J_k(\omega_k(g,z)f)\varphi(g)`$ at each $`z\in G_{n',f}`$, where $`\omega_k`$ and $`\mathcal J_k`$ are the representation and jet matrix of $`k`$. The index $`[K_0:K]`$ is the [standard level index](../definitions/grh_std_level_index.md) $`[K_0:K\cap K_0]`$, viewed as a complex number in the formula. It is finite and positive by nonvanishing of the relative index of a level subgroup.

## Proof

At each infinite place $`w`$, the two Harish–Chandra hypotheses and the lift-weight hypothesis show, by [the theta correspondence for Harish–Chandra parameters with all signs positive](grh_params_correspond_iff.md), that $`l`$ and $`l'`$ [correspond](../definitions/grh_params_correspond.md) for the weights $`e_a,e_b`$ and signs $`1,1`$. Thus $`l'_w,-l_w`$ match for the dual-pair datum in the definition of $`P`$. Since [matched parameters admit a joint harmonic polynomial](grh_gap_exists_is_joint_harmonic.md), the chosen factor $`P_w`$ of $`P`$ satisfies the joint harmonic predicate by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Its joint highest-weight property implies pre-joint harmonicity.

Order the row indices $`a_0,\ldots,a_{N'-1}`$ by decreasing $`l'_w`$, and the column indices $`b_0,\ldots,b_{N-1}`$ by decreasing $`l_w`$, separately at each $`w`$. These orders exist by injectivity. For a matrix of variables $`Z_w`$, set

```math
Q_w(Z_w)=\prod_{0\le h\le N}\det\bigl((Z_{w,a_i,b_j})_{0\le i,j< h}\bigr)^{\kappa_w(h)}.
```

Use the empty determinant $`1`$ at $`h=0`$. To apply [the joint harmonicity of staircase products of minors](grh_staircase_harmonic_highest.md), take all signs positive, the column positions given by the decreasing order of $`l_w`$, and the multiplicities $`k_w(+1,h)=\kappa_w(h)`$ and $`k_w(-1,h)=0`$. The two injectivity hypotheses follow from the two gap conditions of the matching condition. The same-sign column position is precisely the number of larger entries of $`l_w`$. The multiplicity condition for heights above the number of columns and below $`N'`$ follows from the rank-fit vanishing for the positive sign and from the zero multiplicities for the negative sign. The mixed-sign condition holds because every negative-sign multiplicity is zero. The row vacuum weight is $`e_a(w)`$, since every column has positive sign and the dual-pair sign is positive. The required row weight at $`a_i`$ is therefore $`e_a(w)+\sum_{i< h< N'}\kappa_w(h)`$, which is the lowest $`K`$-type of $`l'_w`$ by [the lowest](grh_lowest_k_type_eq.md) $`K`$-type of a doubled Harish–Chandra parameter and [the coordinate formula for the diagram weight](grh_diagram_weight_apply.md). In the staircase polynomial, each entry of the positive-sign determinant at height $`h\le N`$ selects the single variable with the prescribed row and column positions. All heights strictly between $`N`$ and $`N'`$ have zero multiplicity. Hence the staircase polynomial is exactly $`Q_w`$. It is pre-joint harmonic by the same implication from joint highest weight to pre-joint harmonicity. The [uniqueness of pre-joint harmonic polynomials for matched parameters, up to scalars](grh_gap_unique.md), applied to $`P_w`$ and $`Q_w`$ gives $`P_w=u_w Q_w`$ for a complex scalar $`u_w`$.

Put $`v=v_l`$, $`v'=v_{l'}`$, and $`A=(v')^*B_{n'}`$, regarded as a row. Let $`C(A,\xi)=AS_\kappa(Z)\xi`$ be the [Schur coefficient polynomial](../definitions/grh_schur_coeff_poly.md). We identify the product of the staircase polynomials with a constant multiple of $`C(A,v)`$. Let $`Y,Y'`$ be the arrays with a $`1`$ in column $`j`$ of row $`b_j`$ and column $`i`$ of row $`a_i`$, respectively, at each place, and zero in all other entries. By definition of the highest vector, $`v=b^{n,\kappa}(Y)`$ and $`v'=b^{n',\kappa}(Y')`$, where $`b^{m,\kappa}`$ is the [Weyl evaluation vector](../definitions/grh_weyl_eval.md). In particular $`v'`$ is real, as also expressed by [invariance of the highest vector under complex conjugation](grh_star_highest_vector.md). Let $`D=\Delta_n^{e^{\mathrm{sch}}}(Y)`$ be the [product of powers of block determinants](../definitions/grh_det_pow_2.md) for the source ranks and the [Schur determinant exponents](../definitions/grh_schur_det_exp.md) $`e^{\mathrm{sch}}`$, evaluated at $`Y`$. This is the product over $`w`$ of the determinants of the first $`N`$ columns of $`Y_w`$ in the fixed row enumeration, raised to $`\kappa_w(N)`$.

For any family $`Z`$ of complex $`n'\times n`$ matrices, [evaluation of the Schur coefficient polynomial](grh_eval_schur_coeff_poly.md) gives $`C(A,v)(Z)=A S_\kappa(Z)v`$, where $`S_\kappa`$ is the Schur matrix. Applying [the Schur matrix action on Weyl evaluation vectors](grh_schur_mul_vec_weyl_eval.md) with the rank-fit hypothesis gives

```math
D\,C(A,v)(Z)=A\,b^{n',\kappa}(ZY).
```

Since $`v'=b^{n',\kappa}(Y')`$ is real, $`(v')^*=(v')^{\mathsf T}`$, so by [evaluation of a Weyl polynomial in Gram matrix coordinates](grh_eval_to_poly.md), the right hand side is the evaluation at $`Y'`$ of $`\mathrm{poly}_\kappa(b^{n',\kappa}(ZY))`$, with $`\mathrm{poly}_\kappa`$ the [map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md). Since [the Gram polynomial of a Weyl evaluation vector is the Weyl kernel](grh_to_poly_weyl_eval.md) (applied over $`\mathbb C`$ with the finite place set $`V_E^\infty`$, constant row sets $`n'`$, multiplicities $`\kappa`$, and array $`ZY`$), $`\mathrm{poly}_\kappa(b^{n',\kappa}(ZY))`$ equals the [Weyl kernel](../definitions/grh_weyl_kernel.md) $`f^+_\kappa`$ for the array $`ZY`$, so its evaluation at $`Y'`$ is this Weyl kernel evaluated at $`Y'`$. By definition, the Weyl kernel is computed by taking the product of the leading minors of $`(ZY)^T Y'`$ block by block, using the first $`N'`$ columns of $`ZY`$. For $`i,j< h\le N`$, the $`(i,j)`$ entry of this product matrix at $`w`$ is $`Z_{w,a_j,b_i}`$. The determinant of the leading $`h\times h`$ block is consequently the determinant in $`Q_w`$ by invariance under transpose. The rank-fit vanishing removes every factor with $`N< h< N'`$. This proves $`D\,C(A,v)(Z)=\prod_w Q_w(Z_w)`$ at every complex matrix family $`Z`$. Polynomial extensionality over $`\mathbb C`$ gives

```math
P=\beta_0 C(A,v),\qquad \beta_0=D\prod_w u_w.
```

Define $`B=\sum_w\sum_{0\le h< N'}h\kappa_w(h)`$, $`d=\beta_0/c^B`$, and $`r=|I_{n,\kappa}|`$. We take $`\beta=d/r`$, with the cardinality cast to $`\mathbb C`$ and division as in items 1–2 of the [total-function conventions](../definitions/grh_formalization_conventions.md). These scalars are fixed before choosing the characters, level, kernel, datum, or algebraic form.

Fix those choices and identify $`k`$ with the indicated canonical kernel. For a target point $`(y,z)\in G_{n',\infty}\times G_{n',f}`$ and $`g\in G_{n,f}`$, put $`f_{g,z}=\omega_k(g,z)f`$. Its underlying vector is $`\omega_{a,b}((1,g),(1,z))f`$ by definition of the kernel representation. Use the notation

```math
A_y=A\overline\rho^{\,n'}_{\kappa,e_a}(y^{-1}),\qquad
M_t(u)=\mathcal J_\kappa\bigl(T_{V,t}u\bigr),
```

where $`T_{V,t}`$ is the [scaled theta jet series](../definitions/grh_jet_series.md) and $`\mathcal J_\kappa`$ the [Schur jet matrix](../definitions/grh_schur_jet.md). By the definition of $`k^\theta_c`$, its jet matrix $`\mathcal J_k(u)`$ acts by the matrix $`M_c(u)`$. Given a source archimedean point $`x`$, put $`\xi_x=\overline\rho^{\,n}_{\kappa,e_c}(x)v`$. The Fock map and the integrated action are complex linear in the polynomial input. Thus [the archimedean and finite factorization of the integrated Weil action](grh_pair_weil_integrated_all.md), the polynomial identity for $`P`$, and [the definite real Weil action on Schur coefficient vectors](grh_real_pair_weil_schur_coeff_poly.md) give

```math
\theta_V\bigl(\omega_{a,b}((x,g),(y,z))(I_V(v_P)f)\bigr)
=\beta_0\,\theta_V\bigl(I_V(v_{C(A_y,\xi_x)})f_{g,z}\bigr)
=\beta_0 A_y M_1(f_{g,z})\xi_x.
```

The second equality uses the [expression of the theta functional as a jet of the jet series at scale](grh_jet_jet_series_eq_theta.md) $`1`$ and [the contraction of the Schur jet matrix](grh_dot_product_schur_jet_mul_vec.md) to express that jet as the matrix contraction. By [the scaling of Schur jets of the formal Taylor series](grh_schur_jet_jet_series_eq_smul.md), $`M_c(u)=c^B M_1(u)`$. Since $`c^B\ne0`$, the displayed coefficient is $`d A_y M_c(f_{g,z})\overline\rho^{\,n}_{\kappa,e_c}(x)v`$.

The datum $`f`$ is fixed by a product of finite open levels by [open-subgroup invariance of finite-part vectors](grh_exists_level_pair_weil.md). Restrict to the first factor. The vector $`I_V(v_P)f`$ is fixed there because [finite adelic Weil operators commute with archimedean integration](grh_pair_weil_integrated_fin.md). Therefore, for the fixed target point, the source theta coefficient is automorphic by the automorphy of theta kernels. Its expression just obtained has the form required by [the integral of an automorphic function against an algebraic form](grh_integral_mul_eq_class_integral.md), with the family of linear functionals $`\xi\mapsto d A_y M_c(f_{g,z})\xi`$ indexed by $`g`$. If $`\mathcal C_K(F)=\int_{\Gamma\backslash G_{n,f}}F(g)\,dg_K`$ denotes the [class integral](../definitions/grh_class_integral.md) for the image $`\Gamma`$ of the rational points in $`G_{n,f}`$ at level $`K`$, the lift at this point is consequently

```math
\bigl(r[K_0:K]\bigr)^{-1}\mathcal C_K\bigl(g\mapsto d A_y M_c(f_{g,z})\varphi(g)\bigr).
```

Put $`U(g)=M_c(f_{g,z})\varphi(g)`$ and $`L=d A_y`$. The rational equivariance of the kernel and of $`\varphi`$ gives $`U(\gamma g)=U(g)`$ for $`\gamma\in\Gamma`$. Its right stabilizer contains the intersection of two open subgroups, the right stabilizer of $`\varphi`$ and the subgroup of source elements $`u`$ for which $`\omega_k(u,1)f=f`$. Let $`H=K\cap\mathrm{Stab}_R(U)`$ and $`J=K\cap\mathrm{Stab}_R(L\circ U)`$. Then $`H\le J`$ because every right translation fixing $`U`$ also fixes $`L\circ U`$. Both are open subgroups of $`K`$, hence levels. Since $`I_n`$ has all signs positive, [part 6 of the definite-level finiteness result](grh_adelic_cutoff_finite_volume_level.md) applies to $`K,H,J`$, giving compact open levels, [finite class sets and finite stabilizers](../library/borel_finiteness_properties/assets/lib_finite_class_number_definite_groups.md).

Over a class $`\Gamma gJ`$, the classes $`\Gamma gjH`$ are indexed by the orbits of $`S=\Gamma\cap gJg^{-1}`$ on $`J/H`$, where $`s\in S`$ acts by left multiplication by $`g^{-1}sg`$. The stabilizer of $`jH`$ is $`\Gamma\cap gjH(gj)^{-1}`$. Thus each orbit contributes its size divided by $`|S|`$ to the sum of reciprocal stabilizer orders, and these weights sum to $`[J:H]/|S|`$. The scalar integrand is constant on $`\Gamma gJ`$, so refining from $`J`$ to $`H`$ multiplies its [weighted class sum](../definitions/grh_class_sum.md) by $`[J:H]`$. Since $`[K:H]=[K:J][J:H]`$, the normalized scalar integral can be computed at $`H`$. There it uses the same finite sum and rational weights as the vector integral. Complex linearity of $`L`$ therefore gives $`\mathcal C_K(L\circ U)=L(\mathcal C_K(U))`$. By the definition of the theta lift $`\Theta_k`$, the resulting value is

```math
\bigl(r[K_0:K]\bigr)^{-1}d A_y\bigl((\Theta_k(f)\varphi)(z)\bigr)
=\frac{\beta}{[K_0:K]}F^{l',e_a}_{\Theta_k(f)\varphi}(y,z).
```

The last equality uses the formula for the highest-vector coefficient and multiplicativity of inversion in the complex field with the totalized inverse. Since $`(y,z)`$ was arbitrary, the equality holds on all of $`G_{n'}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/RallisFormula.lean#L58-L87)

```lean
/-- For I_n, I_{n'} with fitting weights, corresponding parameters l, l' and scale c ≠ 0 there
is β such that, for every theta kernel at a level K of finite index in K₀ and φ with open
stabiliser, harmonic ⊗ f lifts F_φ to β[K₀:K]⁻¹F_{φ'}, φ' the algebraic lift.

Known result: Theta lift for a definite unitary pair as a class sum on algebraic modular forms. -/
lemma exists_lift_ofAlgForm_eq_smul [CMType E] [Fintype n] [Fintype n'] {κ l l' ea eb ec}
  [WeilData E] (h : IsHCParam κ ec l) (h' : IsHCParam κ ea l') (hκ :
  IsLiftWeight n n' κ eb ec) {c} (hc : c ≠ 0) : ∃ β : ℂ, ∀ {a b : AutChar E} {ψ ψ'} {ha :
  a.HasWeight ea ψ} {hb : b.HasWeight eb ψ'} K [IsLevel K] k, thetaKernel hκ c ha hb K = k → ∀ f φ,
  lift (pairThetaKer (stdSpace ..) _ a b) (integrated _ (jointHarmonic ea eb l l' 1 1) f.1)
  (ofAlgForm l 1 φ) = (β / stdLevelIndex K) • ofAlgForm l' 1 (k.lift f φ) := by
  choose u U using fun w ↦ have m :=
      (h.paramsCorrespond_iff hκ).2 h' w; m.unique (Classical.epsilon_spec
    m.exists_isJointHarmonic).2.isPreJointHarmonic (staircase_harmonic_highest m.2.1 m.1.1
      (by tauto) (Pi.single 1 (κ w)) (by fin_cases · <;> simp_all [IsLiftWeight, FitsRanks])
      (by simp) (by simp [h'.lowestKType_eq, diagramWeight_apply, vacuumWeight])).isPreJointHarmonic
  have ⟨β, e⟩ : ∃ c : ℂ, c • schurCoeffPoly (highestVector κ l' ᵥ* weylGramOver)
    (highestVector κ l) = jointHarmonic ea eb l l' 1 1 := ⟨_, MvPolynomial.funext (by
    rw [MvPolynomial.smul_eval, eval_schurCoeffPoly hκ ·, ← smul_eq_mul, mul_smul,
      ← dotProduct_smul]
    erw [schur_mulVec_weylEval hκ.1, ← dotProduct_mulVec, ← PolyRep.eval_toPoly]
    simp [*, jointHarmonic, RingHom.map_det, Matrix.map, _root_.permArray, highestPoly, tableauPoly,
      ite_and,
     apply_ite, weylKernel, AlgHom.map_det, rowSubst, minor]; congr! 4; apply det_transpose)⟩
  let d := β / c ^ boxes κ (card n')
  use d / card (WeylIndex n κ); introv i
  choose J _ H using exists_level_pairWeil a b f.2; ext ⟨y, z⟩
  let L := d • gramForm (highestVector κ l') ∘ₗ conjWeylRep κ ea y⁻¹
  rw [lift, integral_mul_eq_classIntegral h K ((pairThetaKer ..).isAutomorphic J
    (by erw [pairWeil_integrated_fin, H · ·]; simp) _) (L.comp <| k.jetMatrix
    <| k.ω ⟨·, z⟩ f), map_classIntegral L 1 (k.integrand_mem_smoothInvariants f φ z)]
  iterate 2 simp [L, algFormCoeff, Kernel.lift, field]
  simp [← e, pairWeil_integrated_all, realPairWeil_schurCoeffPoly hκ, gramForm_apply, ← i,
    thetaKernel, star_highestVector, field, conjWeylRep,
    schurJet_jetSeries_eq_smul hκ c, ↓dotProduct_schurJet_mulVec, dotProduct_mulVec, -mulVec_mulVec]
```
