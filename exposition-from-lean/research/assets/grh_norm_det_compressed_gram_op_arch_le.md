---
type: lemma
title: "Archimedean bound for the compressed Gram determinant on the range of the good lift"
status: draft
source:
  kind: note
depends_on: [grh_is_split_of_q_prime, lib_degree_one_primes_density_one, grh_hecke_poly_on_forms_eq_smul, grh_range_good_lift_le, grh_range_tuple_idem_le, grh_lifts_aux_lift, grh_is_central_proj_e0, grh_inner_at_group_alg_action, grh_hecke_poly_op_adjoint, grh_smooth_pairing_form_translation, grh_mem_spherical_at, grh_hecke_split_comm, grh_inner_at_eq_std_class_sum, grh_weyl_gram_pos_def, grh_coe_weyl_norm_sq, grh_weyl_norm_sq_nonneg, grh_gap_finite_form_translation_level_space, lib_finite_class_number_definite_groups, lib_schur_unitary_triangularization, grh_frequently_is_split_not_mem_places, grh_card_row_index, grh_exists_comparison_forms, grh_hecke_poly_on_forms_comm, grh_is_open_level_of, grh_is_compact]
uses_definitions: [grh_parameters_2, grh_data_2, grh_lift_index, grh_data_twist, grh_good_lift, grh_aux_pair, grh_form_v, grh_is_tested, grh_data_e0, grh_norm_sq_at, grh_weyl_norm_sq, grh_weyl_gram, grh_weyl_index, grh_hook_number, grh_inner_at, grh_smooth_pairing, grh_class_sum, grh_std_class_sum, grh_hecke_poly_on_forms, grh_hecke_poly_op, grh_hecke_split, grh_aux_pair_lifts, grh_test_value, grh_frob_value, grh_trivial_hecke, grh_gram_form, grh_level_form, grh_good_forms, grh_aux_lift, grh_hecke_operator, grh_good_tuple_families, grh_form_action, grh_principal_forms, grh_weil_data, grh_compressed_gram_op, grh_f_natural, grh_kf, grh_level_of_2, grh_member_index, grh_small_classes, grh_small_index, grh_std_classes, grh_std_space_2, grh_tables, grh_untwisted_aux_pair, grh_spherical_at, grh_small_hook_number, grh_small_form_values]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.norm_det_compressedGramOp_arch_le"
  module: "New.Rows.LiftVolumeHeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LiftVolumeHeight.lean"
  lines: "76-95"
---

## Statement

Let $`P`$ be a parameter set, $`D`$ admissible data for $`P`$, $`j\in\{1,\ldots,m_D\}\subseteq\mathbb N`$, and $`\vartheta`$ a twist of $`D`$. Thus $`\vartheta`$ is a tame character whose tame part is nontrivial at every place in its set $`Q`$. With $`\vartheta^{\mathrm{tame}}`$ denoting the underlying tame character of $`\vartheta`$, write $`O=O_D(\vartheta^{\mathrm{tame}},j)`$ and $`V=\mathcal F_V(O)`$, the complex inner-product space of algebraic forms on the definite space $`I_{r+t}`$ with the auxiliary level, character, and weight of $`O`$.

Let $`I=\mathcal A_j\times \mathcal C^\circ`$ and $`T=\mathrm{Tables}_D(j)`$, where $`\mathcal A_j`$ is the set of member choices of $`D`$ at lift index $`j`$ and $`\mathcal C^\circ`$ is the set of double cosets of the small definite space at principal level $`\overline{\pi_G}^{\,2}`$. This is the $`\ell^2`$ direct sum over $`I`$ of the complex coordinate spaces on the chosen standard fillings for the minus weight of the untwisted auxiliary pair at $`j`$, with row index set $`\mathcal I^\circ=I_{Y_0}\sqcup\mathrm{Fin}(\max(t-9m_D-1-r_D,0))`$, where $`t=5r_D`$. Each coordinate space has the inner product from its integer Weyl Gram matrix $`G`$. Write $`q(\xi)=\mathrm{Re}(\xi^*G\xi)`$ for the Weyl squared norm, using the Gram matrix for the coordinate space in question, and let $`k=H^\circ(j)`$ be the hook number for the table coordinate space. For $`f\in V`$ and a field automorphism $`\tau`$ of $`\mathbb C`$, write $`N_\tau(f)`$ for the squared Gram norm of $`f`$ at $`\tau`$. This is the class sum of $`q(\tau\circ f(g))`$ over the level double cosets, with each term weighted by the reciprocal of the stabilizer order of the chosen representative $`g`$.

Let $`g:T\to V`$ be complex linear, let $`L\subseteq V`$ be a complex linear subspace, and let $`\beta\in\mathbb R`$. Use $`g^*`$ for the adjoint and $`\Pi_L`$ for the orthogonal projection. Set $`B=\widetilde{\rho}_O({e^{\mathrm{good}}}_0)`$. For a split finite place $`w`$ of $`E_D`$ outside $`\Sigma_O\cup\overline{\Sigma_O}`$, let $`H_w`$ be $`H_{O,w}`$ evaluated at the test value $`X_O(w)`$ of $`O`$ at $`w`$ (see [Definition A.531](../definitions/grh_is_tested.md)). Assume that $`g^*z=0`$ implies $`z=0`$ for every $`z\in L`$. Assume also that for every $`z\in L`$ and every such $`w`$,

```math
gg^*z\in\bigl(\mathrm{im}B\cap\ker H_w\cap L^\perp\bigr)^\perp.
```

Assume that $`L=\mathrm{im}\theta_D^{*,\mathrm{good}}(\vartheta^{\mathrm{tame}},j)`$, where the good lift is the auxiliary lift restricted to the good forms on $`W_j`$. Suppose that for every $`\zeta\in T`$ and every field automorphism $`\tau`$ of $`\mathbb C`$,

```math
kN_\tau(g\zeta)\le e^\beta\sum_{a\in I}q(\tau\circ\zeta_a).
```

Then for every field automorphism $`\sigma`$ of $`\mathbb C`$, the endomorphism $`A`$ of $`L`$ given by $`Az=k\Pi_Lgg^*z`$ satisfies

```math
\bigl|\sigma(\det A)\bigr|\le \exp\bigl((\dim_{\mathbb C}L)\beta\bigr).
```

## Proof

Fix $`\sigma`$. Use the auxiliary pair $`O=O_D(\vartheta^{\mathrm{tame}},j)`$ of [Definition A.443](../definitions/grh_aux_pair.md). Equip $`E=E_D`$ with the prescribed CM type and Weil datum as in [Definition A.448](../definitions/grh_f_natural.md). Let $`R=I_{Y_0}`$ and let $`n`$ be the target index set of $`O`$. By [Lemma A.312](grh_card_row_index.md), $`|R|=r_D`$, so $`|n|=r_D+t`$. By [Lemma A.504](grh_frequently_is_split_not_mem_places.md), choose a split finite place $`w`$ outside $`S=\Sigma_O\cup\overline{\Sigma_O}`$. The set $`S`$ is conjugation-stable and $`\overline{\bar w}=w\ne\bar w`$, so $`\bar w`$ is also split and outside $`S`$.

Use the level-form pairing at the identity on $`V`$. Let $`G_f`$ be the finite adelic unitary group of $`I_n`$ and let $`K_0`$ be its standard integral subgroup, both as in [Definition A.132](../definitions/grh_kf.md). Let $`\Gamma`$ be the image of the rational unitary group in $`G_f`$ ([Definition A.167](../definitions/grh_std_classes.md)). The auxiliary level $`K_O`$ is the inverse image in $`K_0`$ of the auxiliary residue subgroup, as in [Definitions A.411](../definitions/grh_form_v.md) and [A.146](../definitions/grh_level_of_2.md). By [Lemma A.148](grh_is_open_level_of.md), $`K_O`$ is open in $`G_f`$. Since $`K_0`$ contains $`K_O`$, it is a union of translates of $`K_O`$ and is also open. [Lemma A.138](grh_is_compact.md) applies to both subgroups. The open cosets $`kK_O`$ cover the compact group $`K_0`$, so finitely many of them suffice and $`[K_0:K_O]<\infty`$.

Let $`G_\infty`$ be the compact archimedean unitary group of the positive definite space $`I_n`$, and let $`\Gamma_{\mathbb A}`$ be the diagonal rational unitary group in $`G_\infty\times G_f`$. Borel's class-number theorem, with the double cosets inverted, gives finiteness at the standard level $`G_\infty\times K_0`$ [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, §5, p. 19]. In the rational matrix realization on $`E^n`$ using a $`\mathbb Z`$-basis of $`\mathcal O_E^n`$, the finite integral subgroup of the theorem is the stabilizer of the completed lattice $`\widehat{\mathcal O}_E^n`$, namely $`K_0`$. Projection to the finite factor identifies the class set with $`\Gamma\backslash G_f/K_0`$ because the right level contains the whole archimedean factor. For each standard class represented by $`x`$, choose coset representatives $`k_i`$ with $`K_0=\bigcup_i k_iK_O`$. The classes of $`xk_i`$ cover its preimage. Thus there are at most $`[K_0:K_O]`$ auxiliary-level classes above each standard class, and $`\Gamma\backslash G_f/K_O`$ is finite.

For each auxiliary-level representative $`x`$, its stabilizer $`\Gamma\cap xK_Ox^{-1}`$ is the image under projection to $`G_f`$ of

```math
\Gamma_{\mathbb A}\cap (G_\infty\times xK_Ox^{-1}).
```

The diagonal rational group is discrete, hence closed in this Hausdorff group [Borel, *Some finiteness properties of adele groups over number fields*, §1.2, p. 7]. The product $`G_\infty\times xK_Ox^{-1}`$ is compact, so the intersection is finite [Borel, *Some finiteness properties of adele groups over number fields*, §4.1, p. 17]. Each stabilizer contains the identity.

Write $`x_\delta`$ for the chosen class representatives and $`\omega_\delta=|\Gamma\cap x_\delta K_Ox_\delta^{-1}|^{-1}\in\mathbb Q_{>0}`$. Evaluation on the $`x_\delta`$ is injective because every point of $`G_f`$ has the form $`\gamma x_\delta k`$ with $`\gamma\in\Gamma`$ and $`k\in K_O`$, and the rational equivariance and level character laws of [Definition A.411](../definitions/grh_form_v.md) determine the value there. The Weyl coefficient space is finite-dimensional because its indices are “families of chosen standard tableaux”, with finitely many choices at each of finitely many infinite places. Hence $`V`$ and $`L`$ are finite-dimensional. The index set $`I`$ of $`T`$ is finite by the definitions “Member choices: a matrix modulo the square of the chosen modulus and a line choice” and “Classes of the small definite space at principal level given by the square of the conjugate generator”.

For each field automorphism $`\tau`$, write $`c_\tau=\tau^{-1}\circ c\circ\tau`$, where $`c`$ is ordinary complex conjugation. The “index-normalized twisted Weyl pairing on level forms” $`\langle\cdot,\cdot\rangle_\tau`$ is $`c_\tau`$-semilinear in the first variable and linear in the second. For the integer Weyl Gram matrix $`G_V`$ of the auxiliary weight, the “class-sum formula for the automorphism-twisted pairing of level forms” and [Definition A.168](../definitions/grh_norm_sq_at.md) give

```math
\begin{aligned}
\tau(\langle f,h\rangle_\tau)
 &=\sum_\delta\omega_\delta\,
 \bigl(\tau\circ f(x_\delta)\bigr)^*G_V
 \bigl(\tau\circ h(x_\delta)\bigr),\\
N_\tau(f)&=\tau(\langle f,f\rangle_\tau).
\end{aligned}
```

The diagonal is real after applying $`\tau`$. The positive class weights, the “positive definiteness of the complex Weyl Gram matrix”, and injectivity of evaluation give $`N_\tau(f)\ge0`$, with equality only for $`f=0`$. The class-sum formula also gives $`\tau(\langle h,f\rangle_\tau)=\overline{\tau(\langle f,h\rangle_\tau)}`$. At $`\tau=\mathrm{id}`$ the pairing is $`\langle\cdot,\cdot\rangle_V`$.

Apply [Lemma A.436](grh_range_good_lift_le.md) with target subspace $`\mathrm{im}B\cap\ker H_w`$. Let $`y`$ be a good principal-level form in the Hecke eigenspace for a system $`p`$ whose auxiliary lift $`v`$ belongs to the image of a good tuple idempotent. [Lemma A.406](grh_range_tuple_idem_le.md), applied to the auxiliary group-algebra homomorphism, gives $`v\in\mathrm{im}B`$. The eigenspace condition gives the lifting relation of [Lemma A.466](grh_lifts_aux_lift.md). Its scalar polynomial at $`w`$ contains the factor $`1-q_w^{d-1}a_wX`$, where $`d=|n|-|R|>0`$ and $`a_w=\mathrm{frob\,value}(a_O,I_{Y_0},w)`$ ([Definition A.295](../definitions/grh_frob_value.md)). Here $`a_w\ne0`$ because the Hecke character given by “twisted base change of an automorphic character” takes values in the unit circle on ideles, and $`q_w>0`$. The “test value of an auxiliary pair at a finite place” in [Definition A.531](../definitions/grh_is_tested.md) is $`X_w=X_O(w)=(q_w^{d-1}a_w)^{-1}`$. At $`X_w`$ the scalar polynomial vanishes, so $`H_wv=0`$ by [Lemma A.417](grh_hecke_poly_on_forms_eq_smul.md). This verifies the criterion, and the assumed description of $`L`$ gives $`L\subseteq\mathrm{im}B\cap\ker H_w`$.

By [Lemma A.403](grh_is_central_proj_e0.md), the good idempotent has conjugation-invariant coefficients. Thus $`B^2=B`$, and the “self-adjointness of central idempotents on auxiliary level forms” gives $`\langle Bf,h\rangle_\tau=\langle f,Bh\rangle_\tau`$ for every $`\tau`$. By “Level forms are spherical outside the level places and their conjugates”, forms in $`V`$ are spherical at both $`w`$ and $`\bar w`$ in the sense of [Definition A.286](../definitions/grh_spherical_at.md). Set $`H'_\tau=H_{O,\bar w}(c_\tau X_w)`$. The twisted Hecke adjoint identity “Adjoint of a split-place Hecke polynomial for the $`\sigma`$-conjugate pairing” gives

```math
\langle H_w f,h\rangle_\tau=\langle f,H'_\tau h\rangle_\tau,
\qquad
\langle H'_\tau f,h\rangle_\tau=\langle f,H_w h\rangle_\tau.
```

For the second equality apply the identity at $`\bar w`$ and use $`c_\tau^2=\mathrm{id}`$. [Lemma A.506](grh_hecke_poly_on_forms_comm.md) applies directly to $`w,\bar w`$, so $`H_wH'_\tau=H'_\tau H_w`$. Thus

```math
\langle H_w f,H_w f\rangle_\tau
=\langle f,H'_\tau H_w f\rangle_\tau
=\langle f,H_wH'_\tau f\rangle_\tau
=\langle H'_\tau f,H'_\tau f\rangle_\tau.
```

Positivity gives $`\ker H_w=\ker H'_\tau`$.

Fix $`z\in L`$ and put $`y=gg^*z`$. With orthogonality at the identity, let $`\mathcal M=L+\ker B+\mathrm{im}H_w`$. Since $`B`$ is a self-adjoint idempotent and $`H'_{\mathrm{id}}`$ is the adjoint of $`H_w`$,

```math
\mathcal M^\perp
=L^\perp\cap\mathrm{im}B\cap\ker H'_{\mathrm{id}}
=L^\perp\cap\mathrm{im}B\cap\ker H_w.
```

The testedness hypothesis and finite-dimensionality give $`y\in(\mathcal M^\perp)^\perp=\mathcal M`$. Write $`y=z_0+x`$ with $`z_0\in L`$ and $`x=y_1+H_wv'`$, where $`By_1=0`$ and $`v'\in V`$. For $`z'\in L`$, write $`z'=Bu'`$ and use $`H'_\tau z'=0`$ to obtain

```math
\langle x,z'\rangle_\tau
=\langle By_1,u'\rangle_\tau+\langle v',H'_\tau z'\rangle_\tau=0.
```

Twisted conjugate symmetry gives $`\langle z',x\rangle_\tau=0`$. At $`\tau=\mathrm{id}`$ this gives $`z_0=\Pi_Ly`$. For every $`\tau`$, expanding the diagonal gives

```math
N_\tau(\Pi_Lgg^*z)=N_\tau(z_0)
\le N_\tau(z_0)+N_\tau(x)=N_\tau(gg^*z).
```

By [Definition A.444](../definitions/grh_small_hook_number.md), $`k=\left.f(\partial)f(X)\right|_{X=0}`$, where $`f`$ is a product of powers of leading principal minors over $`\mathbb Z`$. Every minor equals $`1`$ when the block matrix is specialized to the identity, so $`f\ne0`$. In its finitely many indeterminates, write $`f(X)=\sum_\nu a_\nu X^\nu`$. Differentiating monomials and evaluating at zero gives

```math
k=\sum_\nu a_\nu^2\,\nu!,\qquad \nu!=\prod_i\nu_i!.
```

At least one term is strictly positive, including when $`f`$ is constant. Thus $`k\in\mathbb Z_{>0}`$ and $`\sigma(k)=k`$.

If $`\dim_{\mathbb C}L=0`$, both sides are $`1`$. Otherwise take an eigenvalue $`\alpha`$ of $`A`$ and a corresponding eigenvector $`0\ne z\in L`$. Put $`\zeta=g^*z`$, $`y=g\zeta`$, and $`u=\Pi_Ly`$. Then $`\zeta\ne0`$ by hypothesis and $`ku=\alpha z`$. Put $`\sigma'=c\circ\sigma\circ c`$ and apply $`(\sigma')^{-1}\circ\sigma`$ to every scalar coordinate of $`\zeta`$ to obtain a table $`\eta`$. Then $`\sigma'\circ\eta_a=\sigma\circ\zeta_a`$ for every $`a\in I`$, and

```math
M=\sum_{a\in I}q(\sigma\circ\zeta_a)>0
```

by positive definiteness and injectivity of $`\sigma`$. The table pairing of [Definition A.446](../definitions/grh_tables.md) is linear in the second variable. Since $`\sigma`$ fixes the integer Gram entries and $`\sigma(\bar x)=\overline{\sigma'(x)}`$, the block formula gives $`\sigma(\langle\eta,\zeta\rangle_T)=M`$, by the result “The squared Weyl norm equals the complex Gram quadratic form”. By the adjoint identity, $`\langle g\eta,z\rangle_V=\langle\eta,\zeta\rangle_T`$. Pairing $`ku=\alpha z`$ with $`g\eta`$ in the first variable, applying $`\sigma`$, and taking absolute values yields

```math
|\sigma(\alpha)|M=k\,|\sigma(\langle g\eta,u\rangle_V)|.
```

Apply $`\sigma`$ to the class-sum formula at the identity. The weights are rational and the Gram entries are integers, so

```math
\sigma(\langle g\eta,u\rangle_V)
=\sum_\delta\omega_\delta\,
 \bigl(\sigma'\circ(g\eta)(x_\delta)\bigr)^*G_V
 \bigl(\sigma\circ u(x_\delta)\bigr).
```

Cauchy–Schwarz for the weighted direct sum of the Gram forms bounds its absolute value by $`\sqrt{N_{\sigma'}(g\eta)N_\sigma(u)}`$. The projection estimate and the size hypothesis give

```math
kN_\sigma(u)\le kN_\sigma(g\zeta)\le e^\beta M,\qquad
kN_{\sigma'}(g\eta)\le e^\beta M.
```

The last inequality uses the equality of the transformed tables. Hence $`|\sigma(\alpha)|M\le e^\beta M`$. Dividing by $`M>0`$ and taking the product over the characteristic roots of $`A`$, counted with multiplicity, gives

```math
\bigl|\sigma(\det A)\bigr|\le \exp\bigl((\dim_{\mathbb C}L)\beta\bigr),
```

since the product of those roots is $`\det A`$.

*Results from the literature on which this result depends:* Primes of degree one have density one [Neukirch, *Algebraic Number Theory*, Ch. VII, §13, p. 543]; Finite class numbers and finite stabilizers for definite groups [Borel, *Some finiteness properties of adele groups over number fields*, Theorem 5.1, §5, p. 19; §4.1, p. 17]; Schur's unitary triangularization theorem [Horn and Johnson, *Matrix Analysis*, Theorem 2.3.1, §2.3, p. 79].

## Formalization

```lean
include sep tst in
lemma norm_det_compressedGramOp_arch_le (e : L = (D.goodLift ϑ j).range) (S : ∀ ζ σ,
  smallHookNumber j * (gl ζ).normSqAt σ ≤ exp β * ∑ a, weylNormSq (σ ∘ ζ a)) (σ : ℂ ≃+* ℂ) : ‖σ
  (compressedGramOp (smallHookNumber j) L gl).det‖ ≤ exp (finrank ℂ L * β)
```

Here `sep : ∀ z : L, gl.adjoint z = 0 → z = 0` and `tst : ∀ z, (D.auxPair ϑ.toTameChar j).IsTested D.e₀ Lᗮ (gl ((adjoint gl) z))` are section variables, and `compressedGramOp k L gl = k • (L.orthogonalProjectionOnto ∘ₗ gl) ∘ₗ gl.adjoint.domRestrict L`.
