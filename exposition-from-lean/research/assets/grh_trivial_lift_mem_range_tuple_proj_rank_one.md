---
type: lemma
title: "The rank-one trivial lift lies in the image of the projector with all labels X − 1"
status: draft
source:
  kind: note
depends_on: [grh_reduce_family_lift_residue, grh_is_symmetric_tuple_proj, grh_is_apt_rank_one, grh_theta_mul_eq_theta_form_action, grh_inner_trivial_lift, grh_as_algebra_hom_eq_sum, grh_aux_pair_lifts_trivial_lift, grh_conj_gram_form, grh_dot_product_schur_jet_mul_vec, grh_gram_form_apply, grh_inner_at_eq_std_class_sum, grh_is_open_level_of, grh_is_std_tableau_set_epsilon, grh_jet_jet_series_eq_theta, grh_pair_weil_integrated_all, grh_real_pair_weil_poly_vector, grh_scalar_of_commute_schur, grh_trivial_lift_eq_std_class_sum_translate, grh_weyl_gram_pos_def, grh_is_compact, grh_eval_gl_det_char, grh_label_char_x_sub_c]
uses_definitions: [grh_tuple_proj, grh_data_e, grh_faithful_char, grh_parameters_2, grh_data_2, grh_data_pair, grh_is_rank_one, grh_rank_one_index, grh_trivial_lift, grh_form_v, grh_form_action, grh_std_class_sum, grh_lift_residue, grh_label_char, grh_fin_place, grh_label_idem, grh_tuple_idem, grh_hall_green_cuspidal, grh_brauer_lift, grh_moebius, grh_green_tau, grh_theta_char_2, grh_formalization_conventions, grh_aux_datum, grh_aux_level, grh_aux_level_char, grh_aux_pair_2, grh_aux_pair_a, grh_aux_pair_level_group, grh_aux_pair_theta, grh_class_sum, grh_cm_type_2, grh_det_pow_2, grh_fock_datum, grh_gram_form, grh_harmonic_poly, grh_inner_at, grh_is_apt, grh_is_std_tableau_set, grh_jet_series, grh_kernel_form, grh_kernel_value, grh_l_value_data, grh_l_value_data_aux_pair, grh_l_value_data_chosen_level, grh_letter_poly, grh_level_form, grh_mixed_cartan, grh_mixed_cartan_embedding, grh_nabla_basis, grh_pair_theta_kernel, grh_pair_weil, grh_perm_array, grh_rank_twist, grh_real_pair_weil, grh_res_field, grh_schur_2, grh_schur_coeff_poly, grh_schur_det_exp, grh_schur_jet, grh_space_theta, grh_std_tableau, grh_to_poly, grh_upsilon_u1, grh_weil_data, grh_weyl_eval, grh_weyl_gram, grh_weyl_gram_over, grh_weyl_index_fam, grh_weyl_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "trivialLift_mem_range_tupleProj_rank_one"
  module: "New.Selmer.HeckeStableSubspaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/HeckeStableSubspaces.lean"
  lines: "42-54"
  statement_hash: "d3e1d1837d13"
  proof_hash: "3ad15e9716f5"
---

## Statement

Let $`P`$ be a choice of admissible parameters, let $`D`$ be an admissible datum for $`P`$, and let $`\vartheta`$ be a twist in $`\mathrm{Twist}`$ for $`D`$. Let $`p\in \mathrm{Pair}`$ have character $`\nu`$, rank parameter $`z`$, weight $`-c`$, and tame part $`\psi_p`$. Let $`j\in\mathbb N`$ and let $`H`$ witness that $`p`$ is rank one at $`j`$. With $`N_z=\mathcal I^{(1)}_z`$, this means that

```math
|N_z|=2z,\qquad 2\le z,\qquad m_D<z\le r_D,\qquad 1\le j\le m_D,\qquad \psi_p=\omega_D^j,
```

and that, at every infinite place $`\tau`$ of $`E=E_D`$,

```math
c(\tau)\le w^{\mathrm{stage}}(j,\tau),\qquad w^{\mathrm{stage}}(j,\tau)+r_D\le c(\tau)+t_{\mathrm{aux},D}.
```

Here the power of the residue character family $`\omega_D`$ of $`D`$ is pointwise, and $`N_z`$ is the disjoint union of blocks of sizes $`12`$, $`4`$, $`4`$, and $`\max(2z-20,0)`$.

Let $`Y`$ be the $`L`$-value datum for $`p`$, formed using the first conjunct of $`H`$ and the underlying tame character of $`\vartheta`$. Its jet degree at $`\tau`$ is $`c(\tau)-z`$, which is nonnegative by the pair condition $`z\le c(\tau)`$. Put $`O=O_Y`$, and let $`\Xi=\Xi_Y\in \mathcal F_V(O)`$ be the lift of the trivial character from the definite $`U(1)`$ to the definite $`U(2z)`$. For each $`i`$ in $`I_{\mathrm{ch}}(O)`$, put $`w_i=w^{\mathrm{ch}}(i)`$, $`k_i=k_{w_i}`$, and $`a_i=X-1\in k_i[X]`$, where $`k_{w_i}`$ is the residue field at $`w_i`$. Then

```math
\Xi\in\mathrm{im}\bigl(e^{\mathrm{pr}}(O,(a_i)_i)\bigr).
```

## Proof

Write $`I=I_{\mathrm{ch}}(O)`$, $`G_i=\mathrm{GL}_1(k_i)`$, $`G=\prod_{i\in I}G_i`$, and $`V=\mathcal F_V(O)`$. The representation $`\rho=\rho_O`$ acts on $`V`$ through $`G`$. Let $`K=K_{Y,\mathrm{chosen}}`$ and let $`\mathcal S_K`$ be the [Class sum for the standard definite unitary space](../definitions/grh_std_class_sum.md) at level $`K`$ on $`G_1=G_f(E,\{*\})`$, the finite adelic unitary group of the standard definite line $`I_1`$. Equip $`V`$ with the inner product $`\langle\cdot,\cdot\rangle=\langle\cdot,\cdot\rangle_{\mathrm{id}}`$ of [Lemma A.530](grh_is_symmetric_tuple_proj.md). It is conjugate-linear in the first argument and complex-linear in the second, by [Class-sum formula for the automorphism-twisted pairing of level forms](grh_inner_at_eq_std_class_sum.md) and [Index-normalized twisted Weyl pairing on level forms](../definitions/grh_inner_at.md).

We first prove that for every $`g\in G_1`$ and $`y\in V`$,

```math
\langle\Xi,y\rangle=\mathcal S_K\bigl[x\mapsto\theta_O(y)(1,xg)\bigr],
```

where $`1`$ is the identity of $`G_\infty(E,+1)`$.

*Step 1. Class sets and translation of $`\Xi`$.*
Let $`\Gamma_1=\Gamma_{I_1,f}\le G_1`$ be the image of the rational points of $`U(I_1)`$ in $`G_1`$. The subgroup $`K=K^{\mathrm{cong}}(w^{\mathrm{ch}},\{1\})\le K_0(E,\{*\})`$ is the congruence level attached to the finite chosen-place family of $`Y`$ and the trivial residue subgroup (Principal congruence subgroup of finite adelic $`U(1)`$ at the chosen places [↗](../definitions/grh_l_value_data_chosen_level.md)). [Lemmas A.148](grh_is_open_level_of.md) and [A.138](grh_is_compact.md) show that $`K`$ is compact open in $`G_1`$.

For both definite unitary groups, take the maximal totally real subfield of $`E`$ as the base field ([Definition A.96](../definitions/grh_cm_type_2.md)) and write the full adelic group as $`U_\infty\times U_f`$. Borel's class-number theorem gives finitely many double cosets for the diagonal rational group and $`U_\infty\times K_{\mathrm B}`$, where $`K_{\mathrm B}`$ is the standard compact open subgroup in Borel's matrix realization [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, §5, p. 19].
For any compact open $`L\le U_f`$, the intersection $`K_{\mathrm B}\cap L`$ has finite index in $`K_{\mathrm B}`$, so each such double coset splits into finitely many at $`U_\infty\times(K_{\mathrm B}\cap L)`$. Passing to $`U_\infty\times L`$ and projecting to $`U_f`$ gives finiteness of the finite adelic class set. The rational elements with finite component in $`xLx^{-1}`$ lie in the compact set $`U_\infty\times xLx^{-1}`$ because the group is definite. The diagonal rational group is closed and discrete [Borel, *Some finiteness properties of adele groups over number fields*, §1.2, p. 7], so its intersection with this compact set is finite. Its finite images form the stabilizer, which contains the identity.

In particular, $`C=\Gamma_1\backslash G_1/K`$ is finite, and its fixed representatives $`g_c`$ have stabilizers $`\Gamma_{1,c}=\Gamma_1\cap g_cKg_c^{-1}`$ of positive finite order. For any function $`F\colon G_1\to W`$ into a $`\mathbb Q`$-vector space $`W`$, the finitary class sum is therefore the ordinary sum

```math
\mathcal S_K(F)=\sum_{c\in C}(\#\Gamma_{1,c})^{-1}\cdot F(g_c)
```

([Class sum for the standard definite unitary space](../definitions/grh_std_class_sum.md) and [Stabilizer-weighted sum over double cosets](../definitions/grh_class_sum.md)). For our fixed $`g\in G_1`$, the translation identity [Trivial lift equals the class sum of the right-translated kernel form](grh_trivial_lift_eq_std_class_sum_translate.md), with [Definition A.485](../definitions/grh_trivial_lift.md) at $`g=1`$, gives

```math
\Xi=\mathcal S_K\bigl[x\mapsto K_{Y,xg}\bigr]
=\sum_{c\in C}(\#\Gamma_{1,c})^{-1}K_{Y,g_cg},
```

where $`K_{Y,g'}\in V`$ is the [Algebraic theta-kernel form at a fixed finite adelic point](../definitions/grh_kernel_form.md). The pairing $`\langle\cdot,y\rangle`$ is additive and $`\mathbb Q`$-linear by conjugate-linearity, since rational scalar multiplication on $`V`$ is the restriction of complex scalar multiplication (Algebraic forms of weight $`(\kappa,e)`$ with a prescribed level character [↗](../definitions/grh_level_form.md)). Applying it to the finite sum gives

```math
\langle\Xi,y\rangle=\sum_{c\in C}(\#\Gamma_{1,c})^{-1}
\langle K_{Y,g_cg},y\rangle.
```

*Step 2. Unfolding the kernel pairing and the theta transform.*
Fix $`g'\in G_1`$. Put $`N=|N_z|=2z\ge4>1`$, $`G'_f=G_f(E,N_z)`$, and $`\Gamma'=\Gamma_{I_{N_z},f}`$. Let $`K_O\le G'_f`$ be the [Congruence subgroup attached to an auxiliary pair](../definitions/grh_aux_pair_level_group.md) for $`O=O_Y`$. The same openness and compactness results apply to $`K_O`$, since it is the inverse image of the auxiliary residue subgroup in the standard integral subgroup at the finite combined family of places ([Definition A.409](../definitions/grh_aux_pair_2.md)). By Step 1, $`C_V=\Gamma'\backslash G'_f/K_O`$ is finite. Use the same fixed representatives $`h_d`$ in both class sums and set $`b_d=\#(\Gamma'\cap h_dK_Oh_d^{-1})>0`$. Put $`\kappa=\kappa_O`$ and $`I_{\mathrm{Weyl}}=I_{N_z,\kappa}`$ ([Families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md)).

The combined place family of $`O`$ is conjugate-apart by [Definition A.484](../definitions/grh_l_value_data_aux_pair.md) and [Level, jet, and character data for a definite unitary lift](../definitions/grh_l_value_data.md). By [Definition A.411](../definitions/grh_form_v.md) and [Algebraic theta-kernel form at a fixed finite adelic point](../definitions/grh_kernel_form.md), both $`K_{Y,g'}`$ and $`y`$ lie in the space $`V=\mathcal F_V(O)`$ of algebraic forms of weight $`(\kappa,e)`$ with a prescribed level character [↗](../definitions/grh_level_form.md) for $`O`$'s level-place data, [Auxiliary level subgroup at chosen and twist places](../definitions/grh_aux_level.md), [Auxiliary level character from twist-place block determinants](../definitions/grh_aux_level_char.md) $`\bar\chi_O`$, and weight $`(\kappa,e_O)`$. Applying the [Class-sum formula for the automorphism-twisted pairing of level forms](grh_inner_at_eq_std_class_sum.md) at $`\sigma=\mathrm{id}`$, together with [Evaluation of the complex Weyl Gram form](grh_gram_form_apply.md) and [Conjugate symmetry of the Weyl Gram form](grh_conj_gram_form.md), gives

```math
\begin{aligned}
\langle K_{Y,g'},y\rangle
&=\sum_{d\in C_V}b_d^{-1}\cdot
 \overline{K_{Y,g'}(h_d)}^{\mathsf T}G_{N_z,\kappa}\,y(h_d)\\
&=\sum_{d\in C_V}b_d^{-1}\cdot
 \langle K_{Y,g'}(h_d),y(h_d)\rangle_{G_{N_z,\kappa}}\\
&=\sum_{d\in C_V}b_d^{-1}\cdot
 \overline{\langle y(h_d),K_{Y,g'}(h_d)\rangle_{G_{N_z,\kappa}}}.
\end{aligned}
```

By [Definition A.415](../definitions/grh_aux_pair_theta.md),

```math
(\theta_Oy)(1,g')=\sum_{d\in C_V}b_d^{-1}\cdot
\overline{\theta_H\Bigl(
\omega_{a_O,b_O}\bigl((1,g'),(1,h_d)\bigr)\,
\phi_O\bigl(\overline{y(h_d)}\bigr)\Bigr)},
```

where $`H=\mathrm{Hom}(I_1,I_{N_z})`$, $`\theta_H`$ is [The theta functional of a framed Hermitian space](../definitions/grh_space_theta.md), and $`\omega_{a_O,b_O}`$ is the pair theta representation ([Theta kernel of the auxiliary pair with the standard definite space](../definitions/grh_pair_theta_kernel.md) and [Determinant-twisted Weil representation on the Hom space](../definitions/grh_pair_weil.md)). The Fock datum gives $`\phi_O(\eta)=I_H^{\mathrm{int}}(v_{P_O^{\mathrm{harm}}(\eta)})(\Upsilon_O)`$ ([The adelic Fock datum of an auxiliary pair](../definitions/grh_fock_datum.md)). To compare the sums over $`C_V`$ term by term, set $`\eta=\overline{y(h_d)}\in\mathbb C^{I_{\mathrm{Weyl}}}`$. Since $`\overline\eta=y(h_d)`$, it suffices to prove

```math
\theta_H\Bigl(\omega_{a_O,b_O}\bigl((1,g'),(1,h_d)\bigr)\,\phi_O(\eta)\Bigr)
=\langle\overline\eta,K_{Y,g'}(h_d)\rangle_{G_{N_z,\kappa}}.
```

*Step 3. Archimedean factorization.*
By [Definitions A.484](../definitions/grh_l_value_data_aux_pair.md) and [A.411](../definitions/grh_form_v.md), the pair $`O=O_Y`$ has source index set $`\{*\}`$, sign $`\varepsilon_O(*)=+1`$, and order $`\mathrm{ord}_O(*)=0`$. At $`\tau\in\Phi=V_E^\infty`$, the jet degree is $`d(\tau)=c(\tau)-z\in\mathbb N`$. We have $`k^+_O(\tau,1)=d(\tau)`$, $`k^+_O(\tau,h)=0`$ for $`h\ne1`$, and $`k^-_O\equiv0`$. Thus $`\kappa(\tau,1)=d(\tau)`$, $`\kappa(\tau,h)=0`$ for $`h\ne1`$, and $`e_O\equiv0`$.

Since $`\varepsilon_O(*)=+1`$, the character $`a_O=\upsilon_{U(1)}^0=1`$ has weight $`0`$ and trivial tame characters ([Definition A.414](../definitions/grh_aux_pair_a.md)). The character $`b_O=\mu_Y\,\upsilon_{U(1)}^{\lfloor N/2\rfloor}`$ is the [Rank twist of an automorphic character of the norm-one torus](../definitions/grh_rank_twist.md). On a norm-one adele $`u`$ with integral finite part, $`u^{-1}=\bar u`$ also has integral finite part, so $`\upsilon_{U(1)}(u)=\prod_{\tau\in\Phi}u_\tau`$ by [Definition A.85](../definitions/grh_weil_data.md) and [Restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md). Multiplying by its $`\lfloor N/2\rfloor`$-th power changes the weight of $`\mu_Y`$ from $`-(d+\lfloor N/2\rfloor)`$ to $`-d`$ and preserves the tame part $`\psi^Y`$, as in the proof of [Lemma A.486](grh_aux_pair_lifts_trivial_lift.md).

The space $`H=\mathrm{Hom}(I_1,I_{N_z})`$ has coordinate index set $`N_z\times\{*\}`$ with all signs $`+1`$ ([Theta kernel of the auxiliary pair with the standard definite space](../definitions/grh_pair_theta_kernel.md) and [The adelic Fock datum of an auxiliary pair](../definitions/grh_fock_datum.md)). We have $`\Upsilon_O\in\mathcal S(H)`$ by [Auxiliary finite datum on the Hermitian space of homomorphisms](../definitions/grh_aux_datum.md). Apply [Archimedean and finite factorization of the integrated Weil action for a unitary dual pair](grh_pair_weil_integrated_all.md) at $`(x,k)=(1,g')`$, $`(y,k')=(1,h_d)`$ with weights $`(0,-d)`$ for the archimedean action ([Definition A.255](../definitions/grh_real_pair_weil.md)). At $`(1,1)`$, all principal minors equal $`1`$ and the generator substitution is the identity, so $`\omega^\infty_{0,-d}(1,1)v_Q=v_Q`$ by [Archimedean Weil action of a block-diagonal unitary pair on polynomial vectors](grh_real_pair_weil_poly_vector.md). This gives

```math
\begin{aligned}
\omega_{a_O,b_O}\bigl((1,g'),(1,h_d)\bigr)\,\phi_O(\eta)
&=I_H^{\mathrm{int}}\bigl(v_{P_O^{\mathrm{harm}}(\eta)}\bigr)(F),\\
F&=\omega_{a_O,b_O}\bigl((1,g'),(1,h_d)\bigr)\Upsilon_O\in\mathcal S(H).
\end{aligned}
```

By [Jet pairing of the scaled theta series](grh_jet_jet_series_eq_theta.md), with scale $`a=1`$ in the [Scaled formal theta Taylor series](../definitions/grh_jet_series.md),

```math
\theta_H\Bigl(\omega_{a_O,b_O}\bigl((1,g'),(1,h_d)\bigr)\,\phi_O(\eta)\Bigr)
=P_O^{\mathrm{harm}}(\eta)(\partial)(T_{H,1}F)\big\rvert_0.
```

*Step 4. Identification with a Schur coefficient polynomial.*
For $`(m,r,k)=(N_z,N,0)`$ and for $`(m,r,k)=(\{*\},1,\kappa_\tau)`$ at each $`\tau\in\Phi`$, there are no positions $`(h,j,a)`$ satisfying $`0\le h<r`$, $`0\le j<k(h)`$, and $`0\le a<h`$. Thus each has a unique filling $`T_\varnothing`$ with minor product $`1`$ over every commutative ring $`R`$ ([Finite Type of Tableaux in the Chosen Standard Set](../definitions/grh_std_tableau.md)). By the [standard tableau spanning result](grh_is_std_tableau_set_epsilon.md) and the spanning property in [Standard tableau sets](../definitions/grh_is_std_tableau_set.md) over $`\mathbb Z`$, each chosen set equals $`\{T_\varnothing\}`$. Hence $`I_{N_z,0}=\{q_0\}`$ with $`b_{q_0}^{R,N_z,0}=1`$ and $`J=I_{\{*\},\kappa}=\{j_0\}`$ with $`b_{j_0}^{R,\{*\},\kappa}=1`$. Consequently the [Weyl kernel polynomial](../definitions/grh_weyl_kernel.md) is $`f^+_0(y^{\mathsf T}X)=1`$ and $`G_{N_z,0}=(1)`$ ([weylGram](../definitions/grh_weyl_gram.md)), since both coefficient extractions in the Gram construction take the unique coordinate of the constant polynomial $`1`$.

For the square zero-weight [Schur matrix](../definitions/grh_schur_2.md), both tableau index sets are $`\{q_0\}`$ and $`e^{\mathrm{sch}}_\tau=0`$ at each $`\tau`$ ([Schur determinant exponent at a place](../definitions/grh_schur_det_exp.md)). Thus the coordinate map $`L\colon R^{\{q_0\}}\to P_n`$ sends $`v`$ to the constant polynomial $`v(q_0)`$. It is injective with image the constants in the full polynomial ring $`P_n`$. Row substitution fixes $`b_{q_0}^{R,n',0}=1`$, and its unique preimage under $`L`$ has coordinate $`1`$. The section in the Schur matrix definition therefore gives $`S_0(Z)=(1)`$ for every family $`Z`$ of $`N_z\times N_z`$ matrices.

The mixed weight is $`\kappa`$ because $`k^+_O=\kappa`$ and $`k^-_O=0`$. Use the row identification $`(p,q_0)\leftrightarrow p`$ to define the integral matrix $`M^{(0)}_{(p,q_0),t}=\mathbf 1_{p=t}`$. It satisfies the four axioms of the [Integral mixed Cartan embedding of Weyl lattices](../definitions/grh_mixed_cartan_embedding.md).

1. The reverse identification has integral matrix $`L_{t,(p,q_0)}=\mathbf 1_{t=p}`$, and $`LM^{(0)}=\mathrm{Id}_{I_{\mathrm{Weyl}}}`$.

2. Under this identification, $`G_{N_z,\kappa}\otimes G_{N_z,0}=G_{N_z,\kappa}\otimes(1)=G_{N_z,\kappa}`$. Thus

   $`\displaystyle (M^{(0)})^{\mathsf T}(G_{N_z,\kappa}\otimes G_{N_z,0})M^{(0)} =G_{N_z,\kappa}.`$

3. Over every characteristic-zero field $`R`$, the zero-weight evaluation has sole coordinate $`1`$ on every array, including the reverse permutation array. For the identity and reverse maps $`p_1(t)=t`$ and $`p_{w_0}(t)=N-1-t`$ of the definition, this gives

   $`\displaystyle (M^{(0)}_Rv_{\kappa,R}(p_1))_{(p,q_0)} =v_{\kappa,R}(p_1)_p =v_{\kappa,R}(p_1)_p\,v_{0,R}(p_{w_0})_{q_0}.`$

4. For every such $`R`$ and every invertible matrix family $`g=(g_\tau)_\tau`$, the determinant factor is $`1`$ since $`k^-_O=0`$, and $`S_0(((g_\tau^{-1})^{\mathsf T})_\tau)=(1)`$. Both sides of the intertwining identity therefore act as $`v\mapsto S_\kappa(g)v`$ under the identification.

Thus the choice defining the integral mixed Cartan matrix $`M`$ in the harmonic polynomial map has a witness, and the chosen matrix satisfies the four axioms. [Definition A.412](../definitions/grh_harmonic_poly.md) identifies $`M`$ as the chosen embedding, with the choice rule in [Chosen integral mixed Cartan embedding](../definitions/grh_mixed_cartan.md).

Define $`M'\in\mathrm{Mat}_{I_{\mathrm{Weyl}}\times I_{\mathrm{Weyl}}}(\mathbb C)`$ by $`M'_{p,t}=(M_{\mathbb C})_{(p,q_0),t}`$. For any unitary family $`g_{\mathrm{u}}\in\prod_{\tau\in\Phi}U(N_z)`$, apply the intertwining identity of the mixed Cartan embedding at $`R=\mathbb C`$. Since $`k^-_O\equiv0`$ and $`S_0(((g_{\mathrm{u},\tau}^{-1})^{\mathsf T})_\tau)=(1)`$, it gives $`M'S_\kappa(g_{\mathrm{u}})=S_\kappa(g_{\mathrm{u}})M'`$. The [Schur commutant lemma for unitary matrices](grh_scalar_of_commute_schur.md) gives $`M'=c\,\mathrm{Id}_{I_{\mathrm{Weyl}}}`$ for some $`c\in\mathbb C`$.

Use the enumeration $`\iota\colon N_z\to\{0,\dots,N-1\}`$ and $`p_1(t)=t`$ in the definition of the mixed Cartan embedding, and let $`v=b^{N_z,\kappa}(\delta_{p_1})\in\mathbb C^{I_{\mathrm{Weyl}}}`$ ([Indicator array of a family of maps to the natural numbers](../definitions/grh_perm_array.md) and [Evaluation of Weyl basis minor products](../definitions/grh_weyl_eval.md)). The evaluation identity gives $`M'v=v`$, so $`cv=v`$. To show $`v\ne0`$, put $`a_0=\iota^{-1}(0)\in N_z`$ and, at each $`\tau\in\Phi`$, take the filling $`T_0`$ with $`T_0(1,j,0)=a_0`$ for $`0\le j<d(\tau)`$. This filling is valid since $`1<N`$ and $`\kappa(\tau,h)=0`$ for $`h\ne1`$. The [standard tableau spanning result](grh_is_std_tableau_set_epsilon.md) and [Standard tableau sets](../definitions/grh_is_std_tableau_set.md) give that the minor product $`\prod_{j=0}^{d(\tau)-1}Y_{a_0,0}`$ lies in the $`\mathbb C`$-span of $`\{\Delta_U:U\in\mathcal T^{\mathrm{std}}(N_z,N,\kappa_\tau)\}`$. Multiplying over $`\tau\in\Phi`$ expresses $`\prod_{\tau\in\Phi}\prod_{j=0}^{d(\tau)-1}Y_{(\tau,a_0),0}`$ in the $`\mathbb C`$-span of $`\{b_i^{\mathbb C,N_z,\kappa}:i\in I_{\mathrm{Weyl}}\}`$. At $`\delta_{p_1}`$ we have $`\delta_{p_1}((\tau,a_0),0)=1`$, so this expression writes $`1`$ as a linear combination of the entries $`v_i=b_i^{\mathbb C,N_z,\kappa}(\delta_{p_1})`$. Hence $`v\ne0`$, $`c=1`$, and $`M'=\mathrm{Id}_{I_{\mathrm{Weyl}}}`$.

By [Definition A.412](../definitions/grh_harmonic_poly.md), using $`M'=\mathrm{Id}_{I_{\mathrm{Weyl}}}`$, $`G_{N_z,0}=(1)`$, and $`b_{q_0}^{\mathbb C,N_z,0}=1`$ so that $`L_{-1,0,q_0}=1`$, the Gram polynomial map ([Definition A.34](../definitions/grh_to_poly.md)) and the [Letter substitution map for Weyl coordinates](../definitions/grh_letter_poly.md) give

```math
\begin{aligned}
P_O^{\mathrm{harm}}(\eta)
&=\sum_{p\in I_{\mathrm{Weyl}}}\eta_p\,\Lambda_+\!\left(
 \sum_{i\in I_{\mathrm{Weyl}}}(G_{N_z,\kappa})_{i,p}\,b_i^{\mathbb C,N_z,\kappa}\right)\\
&=\sum_{i\in I_{\mathrm{Weyl}}}(G_{N_z,\kappa}\eta)_i\,
 \Lambda_+\bigl(b_i^{\mathbb C,N_z,\kappa}\bigr).
\end{aligned}
```

Here $`\Lambda_+`$ sends $`Y_{\tau,a,0}`$ to $`X_{(\tau,(a,*))}`$ and $`Y_{\tau,a,h}`$ to $`0`$ for $`h\ge1`$, since $`\varepsilon_O(*)=+1`$ and $`\mathrm{ord}_O(*)=0`$. As $`\kappa(\tau,1)=d(\tau)`$ and $`\kappa(\tau,h)=0`$ for $`h\ne1`$, [Blockwise product of tableau minors](../definitions/grh_nabla_basis.md) gives $`b_i^{\mathbb C,N_z,\kappa}=\prod_{\tau\in\Phi}\prod_{j=0}^{d(\tau)-1}Y_{\tau,i_\tau(1,j,0),0}`$. Therefore

```math
P_O^{\mathrm{harm}}(\eta)
=\sum_{i\in I_{\mathrm{Weyl}}}(G_{N_z,\kappa}\eta)_i
\prod_{\tau\in\Phi}\prod_{j=0}^{d(\tau)-1}X_{(\tau,(i_\tau(1,j,0),*))}.
```

Consider the [Schur matrix coefficient polynomial](../definitions/grh_schur_coeff_poly.md) and [Schur matrix](../definitions/grh_schur_2.md) for $`(n,n')=(\{*\},N_z)`$ over $`R=\mathbb C[X_{(\tau,(a,*))}]`$, with $`\mathcal X_\tau(a,*)=X_{(\tau,(a,*))}`$. Since $`1=|\{*\}|<N`$, the Schur determinant exponent is $`d(\tau)`$, $`B_{j_0}^{(\{*\})}=1`$, and $`D=\prod_{\tau\in\Phi}(y^{(\{*\})}_{\tau,*,0})^{d(\tau)}`$ ([Schur determinant exponent at a place](../definitions/grh_schur_det_exp.md) and [Product of powers of block determinants](../definitions/grh_det_pow_2.md)). The map $`L\colon R^{\{j_0\}}\to R[y^{(\{*\})}]`$ given by $`q\mapsto q(j_0)D`$ is injective, so its section $`s_L`$ satisfies $`s_L(L(q))=q`$. Row substitution $`\sigma_{\mathcal X}`$ sends

```math
B_i^{(N_z)}=\prod_{\tau\in\Phi}\prod_{j=0}^{d(\tau)-1}
y^{(N_z)}_{\tau,i_\tau(1,j,0),0}
```

to $`q_i(j_0)D=L(q_i)`$, where $`q_i(j_0)=\prod_{\tau\in\Phi}\prod_{j=0}^{d(\tau)-1}X_{(\tau,(i_\tau(1,j,0),*))}`$. Hence $`S_\kappa(\mathcal X)_{i,j_0}=q_i(j_0)`$. With $`A=G_{N_z,\kappa}\eta`$ and $`\mathbf 1\colon J\to\mathbb C`$ given by $`\mathbf 1(j_0)=1`$, this yields

```math
P_O^{\mathrm{harm}}(\eta)
=\sum_{i\in I_{\mathrm{Weyl}}}(G_{N_z,\kappa}\eta)_i\,S_\kappa(\mathcal X)_{i,j_0}
=(G_{N_z,\kappa}\eta)^{\mathsf T}S_\kappa(\mathcal X)\mathbf 1.
```

Apply [Contraction of the Schur Jet Matrix](grh_dot_product_schur_jet_mul_vec.md) with [Algebraic theta-kernel form at a fixed finite adelic point](../definitions/grh_kernel_form.md) and [One-row Schur-jet kernel value at finite adelic points](../definitions/grh_kernel_value.md), which give $`\mathcal J_\kappa(T_{H,1}F)\mathbf 1=K_{Y,g'}(h_d)`$ for [The entrywise jet map for the Schur matrix](../definitions/grh_schur_jet.md). The matrix $`G_{N_z,\kappa}`$ over $`\mathbb C`$ is Hermitian by [Positive definiteness of the complex Weyl Gram matrix](grh_weyl_gram_pos_def.md) with real integer entries by [Weyl's Gram Matrix over a Commutative Ring](../definitions/grh_weyl_gram_over.md), hence symmetric. By [Evaluation of the complex Weyl Gram form](grh_gram_form_apply.md) and [Sesquilinear Gram form on Weyl coordinates](../definitions/grh_gram_form.md),

```math
\begin{aligned}
\theta_H\Bigl(\omega_{a_O,b_O}\bigl((1,g'),(1,h_d)\bigr)\,\phi_O(\eta)\Bigr)
&=(G_{N_z,\kappa}\eta)\cdot K_{Y,g'}(h_d)\\
&=\sum_{j\in I_{\mathrm{Weyl}}}\overline{\overline{\eta_j}}
 \sum_{i\in I_{\mathrm{Weyl}}}(G_{N_z,\kappa})_{j,i}K_{Y,g'}(h_d)_i\\
&=\langle\overline\eta,K_{Y,g'}(h_d)\rangle_{G_{N_z,\kappa}}.
\end{aligned}
```

Substituting this into Step 2 gives $`\langle K_{Y,g'},y\rangle=(\theta_Oy)(1,g')`$ for all $`g'\in G_1`$. Substituting $`g'=g_cg`$ into Step 1 proves the adjointness identity $`\langle\Xi,y\rangle=\mathcal S_K[x\mapsto\theta_O(y)(1,xg)]`$ for every $`g\in G_1`$ and $`y\in V`$.

*Step 5. Invariance of the pairing with $`\Xi`$.*
Fix $`s\in G`$ and $`u\in V`$. The chosen places are distinct, and none is the conjugate of another or of itself, by the conjugate-apart condition in [Definition A.484](../definitions/grh_l_value_data_aux_pair.md) and [Level, jet, and character data for a definite unitary lift](../definitions/grh_l_value_data.md). Thus the chosen residue lift ([Definition A.293](../definitions/grh_lift_residue.md)) gives $`k_s=\widetilde{s}\in K_f(E,1)`$, the integral subgroup of $`G_1`$, whose tuple of reductions is $`s`$ by [Lemma A.294](grh_reduce_family_lift_residue.md). Evaluating [Finite adelic equivariance of the auxiliary theta lift](grh_theta_mul_eq_theta_form_action.md) at $`(1,x)`$ gives

```math
\theta_O(\rho(s)u)(1,x)=\theta_O(u)(1,xk_s)
```

for every $`x\in G_1`$. Apply the adjointness identity first to $`(g,y)=(1,\rho(s)u)`$ and then to $`(g,y)=(k_s,u)`$. The pointwise identity gives equality of the class sums, so

```math
\begin{aligned}
\langle\Xi,\rho(s)u\rangle
&=\mathcal S_K\bigl[x\mapsto\theta_O(\rho(s)u)(1,x)\bigr]\\
&=\mathcal S_K\bigl[x\mapsto\theta_O(u)(1,xk_s)\bigr]
=\langle\Xi,u\rangle.
\end{aligned}
```

*Step 6. The rank-one character and the symmetric projector.*
For each $`i\in I`$, the label $`a_i`$ is valid in degree one by [Lemma A.548](grh_is_apt_rank_one.md) and the label condition in [Definition A.545](../definitions/grh_is_apt.md). Write $`\chi_i`$ for the restriction to $`G_i`$ of the Hall function obtained from $`\Xi_{\mathrm{Hall}}`$ at $`a_i`$ ([The multiplicative Hall map attached to polynomial labels](../definitions/grh_label_char.md)) using the chosen multiplicative character $`\omega_{k_i}`$ of $`\overline{k_i}`$ ([Choice of a multiplicative character, injective when possible](../definitions/grh_faithful_char.md) and [Residue field at a finite place of a number field](../definitions/grh_res_field.md)). The label $`X-1`$ has a single monic irreducible factor of degree one and multiplicity one, with root $`1`$. Put $`q=|k_i|`$ and $`\zeta=\exp(2\pi\mathrm{i}/(q-1))`$. The character attached to the root is $`\omega_{k_i}^a`$ ([Multiplicative character from a chosen exponent](../definitions/grh_theta_char_2.md)), where the chosen exponent $`a\in\mathbb N`$ satisfies $`\zeta^a=\omega_{k_i}(1)=1`$ because $`0`$ is a solution of the exponent equation. Since $`\zeta`$ has order $`q-1`$, we have $`q-1\mid a`$. For each $`x\in k_i^\times`$, we have $`x^{q-1}=1`$, so $`\omega_{k_i}(x)^{q-1}=\omega_{k_i}(x^{q-1})=1`$ and $`\omega_{k_i}^a(x)=1`$.

The degree-one sign in [Green's class function associated with a polynomial](../definitions/grh_green_tau.md) and [The multiplicative Hall map attached to polynomial labels](../definitions/grh_label_char.md) gives $`\chi_i(g)=-C(g)`$, where $`C`$ is [Green's cuspidal class function](../definitions/grh_hall_green_cuspidal.md) for $`\omega_{k_i}^a`$. For $`g\in G_i`$, the only $`g`$-stable subspaces are zero and the whole line. The [Brauer Lift on Similarity Classes of Endomorphisms](../definitions/grh_brauer_lift.md) is $`0`$ on the zero space and $`\omega_{k_i}^a(\det g)=1`$ on the line. [The Möbius function for the Hall induction product](../definitions/grh_moebius.md) is $`1`$ on the zero space, and its inverse identity gives $`-1`$ on the line. Thus $`C(g)=0\cdot1+1\cdot(-1)=-1`$ and $`\chi_i(g)=1`$.

The coefficient of $`g\in G_i`$ in the label idempotent for $`a_i`$ ([Definition A.180](../definitions/grh_label_idem.md)) is consequently $`\chi_i(1)\overline{\chi_i(g)}/|G_i|=1/|G_i|`$. By the coefficient formula for an elementary tensor in the product group algebra ([Definition A.181](../definitions/grh_tuple_idem.md)), the coefficient of $`s\in G`$ in the tuple idempotent $`e^{\otimes}`$ is the product of the local coefficients, namely $`1/|G|`$. This includes the empty product, for which $`G`$ has order $`1`$. By [Lemma A.15](grh_as_algebra_hom_eq_sum.md), the operator $`T=e^{\mathrm{pr}}(O,(a_i)_i)`$ ([Definition A.527](../definitions/grh_tuple_proj.md)) therefore satisfies

```math
T=\frac{1}{|G|}\sum_{s\in G}\rho(s).
```

By [Lemma A.530](grh_is_symmetric_tuple_proj.md), $`T`$ is symmetric for the inner product on $`V`$. The pairing identity for each $`s`$ now gives, for every $`u\in V`$,

```math
\langle T\Xi,u\rangle
=\langle\Xi,Tu\rangle
=\frac{1}{|G|}\sum_{s\in G}\langle\Xi,\rho(s)u\rangle
=\langle\Xi,u\rangle.
```

Taking $`u=T\Xi-\Xi`$ gives squared norm zero. The inner product is positive definite on $`V`$ because the class-sum weights $`b_d^{-1}`$ are positive, $`G_{N_z,\kappa}`$ is positive definite ([Positive definiteness of the complex Weyl Gram matrix](grh_weyl_gram_pos_def.md)), and a form vanishing at all $`h_d`$ vanishes everywhere by the two equivariance laws in [Definition A.411](../definitions/grh_form_v.md). Hence $`T\Xi=\Xi`$, so $`\Xi\in\mathrm{im}T`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/HeckeStableSubspaces.lean#L42-L54)

```lean
/-- For a pair p = (ν, z) satisfying `Data.Pair.IsRankOne` with z ≥ 2 and a twist ϑ, the lift Ξ_p
from U(1) to U(2z) lies in the image of the idempotent with all labels X − 1. -/
lemma trivialLift_mem_range_tupleProj_rank_one :
  (p.lValueData H.1 ϑ).trivialLift ∈ (tupleProj _ fun _ ↦ X - 1).range := by
  set Y := p.lValueData H.1 ϑ
  have K s Ξ := (Y.inner_trivialLift 1 (Y.auxPair.formAction s Ξ)).trans (.trans (by
    simp [← AuxPair.theta_mul_eq_theta_formAction _ _ (reduceFamily_liftResidue s)]; rfl)
    (Y.inner_trivialLift ..).symm)
  have (w : FinPlace D.E)
    (g : GL Unit (ResField w)) := congr($(labelChar_X_sub_C (faithfulChar (ResField w)) 1).evalGL
    g).trans ((ite_eq_left (by simp)).trans ((evalGL_detChar ..).trans
      (MulChar.one_apply_coe g.det)))
  use Y.trivialLift, ext_inner_right ℂ (by simp_all [↓IsApt.isSymmetric_tupleProj _ _,
    asAlgebraHom_eq_sum, tupleIdem, inner_sum, inner_smul_right, labelIdem,
    prod_ne_zero_iff, ↓(isApt_rank_one _ H).isLabel])
```
