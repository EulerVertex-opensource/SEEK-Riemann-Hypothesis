---
type: lemma
title: "Stable-range reproducing formula for theta kernels modulo a principal ideal"
status: draft
source:
  kind: note
depends_on: [grh_conj_model_inner, grh_fixes_left_lift, grh_is_sharp_mod_datum, grh_lift_mul_right, grh_model_inner_weil_rep, grh_pair_weil_integrated_right, grh_pair_weil_mod_datum_kf, grh_is_hol_of_weight_weight_minors, grh_gap_circle_mean_weight_minors, grh_weight_minors_add_ite, grh_mem_principal_level_iff, grh_adelic_cutoff_finite_volume_level, grh_integrable_theta_mul, grh_inner_product_formula, grh_exists_dual_datum, grh_pair_weil_integrated_all, grh_proj_real_of_mem_finite_part, grh_pair_weil_integrated_fin, grh_data_inner_integrated, lib_fubini_tonelli, grh_exists_height_le_mul, grh_mul_mod_kernel_mem_rapid_of_level, grh_weight_minors_eq_det_zpow_mul_prod, grh_exists_eq_map_mul_rep_mul, grh_heisenberg_is_vacuum_eq_zero_of_model_inner_self, grh_is_bounded_measurable_integrable_mul_comp, grh_real_conv_eq_zero_of_lift_eq_zero, grh_rep_apply_apply]
uses_definitions: [grh_weil_data, grh_space_2, grh_is_k_dominant, grh_hol_minors_pi, grh_poly_vector, grh_holomorphic_data, grh_std_classes, grh_principal_level, grh_real_pair_weil, grh_mod_kernel_i, grh_incl_matrix, grh_space_quot_measure, grh_std_space_2, grh_mod_datum, grh_pair_theta_ker, grh_real_action, grh_real_inner, grh_aut_char, grh_cm_type_2, grh_emb_fin, grh_g, grh_has_weight, grh_hol_coord, grh_integrated, grh_is_hol_of_weight, grh_is_sharp, grh_kf, grh_level_of_subgroup, grh_lift_bilin, grh_mod_kernel, grh_modulus_2, grh_modulus_lift_fn, grh_name, grh_pair_fock, grh_pair_weil, grh_rapid_functions, grh_rapid_of_level, grh_rat_embed, grh_space_height, grh_space_hom, grh_space_theta, grh_u_sign, grh_vac_elem, grh_vec_to_mat, grh_weight_minors, grh_haar_u, grh_space_petersson, grh_is_clean, grh_pair_hom_inf, grh_real_conv]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "reproducing_formula_modKernel"
  module: "Lib.Weil.Fock.ReproducingFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/ReproducingFormula.lean"
  lines: "100-129"
  statement_hash: "e595b6ba5dd5"
  proof_hash: "526810c92599"
---

## Statement

Let $`n,n'`$ be finite index sets, let $`s:n\to\{\pm1\}`$, and let $`O:n\to\mathbb Z`$ be injective with $`O(i)<O(j)`$ whenever $`s(i)=1`$ and $`s(j)=-1`$. Let $`E`$ be a CM number field with a chosen CM type and equipped with Weil data $`\mathcal W_E`$. Write $`W`$ for its set of infinite places and $`\mathcal O_E`$ for its ring of integers. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ coprime to its conjugate, and let $`N\in\mathcal O_E`$ be nonzero. Assume $`\mathfrak m=(N)`$ and that at least one finite place divides $`\mathfrak m`$.

Let $`S`$ be a Hermitian space with an adelic frame of type $`s`$. Thus $`S`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`A`$ with $`A^*JA`$ equal to $`\mathrm{diag}(s)`$ at every infinite place and to the identity at the finite adeles. Put $`G_\infty(s)=\prod_{w\in W}U(\mathrm{diag}(s))(\mathbb C)`$ and $`G(s)=G_\infty(s)\times G_f(E,n)`$, where $`G_f(E,n)`$ is the finite adelic unitary group for the identity form. Let $`dh`$ be the product of the prescribed compact-dual Haar measures on $`G_\infty(s)`$, and let $`d\mu_S`$ be the cutoff measure for adelic quotient integration, the measure on $`G(s)`$ that computes integration over the rational quotient for $`S`$.

Let $`c,b`$ be continuous circle-valued characters of the norm-one adeles, trivial on the rational norm-one points. Take $`\gamma',\gamma:W\to\mathbb Z`$ and $`u:W\to\mathbb Z^n`$. Assume $`c`$ has weight $`\gamma'`$ and $`b`$ has weight $`\gamma`$, both with trivial tame part. In particular, on a norm-one adele $`t`$ with integral finite part their values are $`\prod_{w\in W}t_w^{\gamma'(w)}`$ and $`\prod_{w\in W}t_w^{\gamma(w)}`$, respectively. Assume $`u(w)_j\le u(w)_i`$ whenever $`s(i)=s(j)`$ and $`O(i)<O(j)`$, for every $`w\in W`$. Assume that the product of holomorphic minor quotients $`m(h)=m^{\mathrm{hol}}(s,u)(h)=\prod_{w\in W}m^{\mathrm{hol}}_{\mathrm{loc}}(s,u(w))(h_w)`$ ([Definition A.596](../definitions/grh_hol_minors_pi.md)) is integrable for $`dh`$, and that $`2|n|<|n'|`$.

Fix an embedding $`e:n\hookrightarrow n'`$ and put $`T=I_{n'}`$, the standard definite Hermitian space with identity form and frame. Let $`\mathbf 1_{n'}`$ denote the all-positive sign vector. For a complex polynomial $`P`$ in variables indexed by $`W\times n'\times n`$, write $`v_P`$ for its vector in the pair Fock space for $`S,T`$. In coordinates, $`v_P(z)=P(\zeta(z))\exp(-\sum_{w,i',i}|z_{w,i',i}|^2/2)`$, where $`\zeta`$ conjugates a coordinate with $`s(i)=1`$ and leaves a coordinate with $`s(i)=-1`$ unchanged. Write $`\rho_{\eta,\nu}=\omega^{\infty,\mathrm{pair}}(\eta,\nu)`$ for this pair. Its action at $`(h,y)`$ is the Fock Weil action associated to $`z_w\mapsto y_wz_wh_w^{-1}`$ multiplied by $`\prod_{w\in W}\det(y_w)^{\eta(w)}\det(h_w)^{-\nu(w)}`$. Let $`Q_0`$ be a nonzero polynomial in these variables and assume $`v_{Q_0}\in\mathcal F^{\mathrm{hol}}(s,\mathbf 1_{n'},O,u,\gamma',\gamma)`$. This means that for every continuous complex-linear functional $`\ell`$ on the pair Fock space, the function $`h\mapsto\ell(\rho_{\gamma',\gamma}(h,1)v_{Q_0})`$ satisfies the holomorphic weight condition for $`s,O,u`$, with the all-positive auxiliary sign vector.

For $`r=n,n'`$, let $`K_r(N)`$ be the principal level subgroup of $`G_f(E,r)`$, consisting of elements in the standard integral subgroup whose difference from the identity has entries in $`N\widehat{\mathcal O}_E`$. Let $`\mathcal C=\Gamma_{T,f}\backslash G_f(E,n')/K_{n'}(N)`$, where $`\Gamma_{T,f}`$ is the image of the rational unitary group of $`T`$ in its finite adelic group. For $`p\in\mathcal C`$ write $`r_p`$ for the chosen representative. Let $`\iota`$ be a finite set and let $`Q(p,j)`$ be a polynomial in the same variables for each $`(p,j)\in\mathcal C\times\iota`$. Assume that for every $`p\in\mathcal C`$ and every $`y\in G_\infty(\mathbf 1_{n'})`$,

```math
\rho_{\gamma',0}(1,y)v_{Q_0}\in\mathrm{span}_{\mathbb C}\{v_{Q(p,j)}:j\in\iota\}.
```

Let $`M_e`$ be the $`n'\times n`$ matrix over $`R=\mathcal O_E/\mathfrak m`$ whose column $`i`$ is the standard basis vector at $`e(i)`$, and let $`\Psi_e`$ be the indicator of the singleton $`\{M_e\}`$ on this matrix space. Write $`\theta^{S,T}_{c,b}[\Psi_e,P](g,z)`$ for the pair theta kernel with the Schwartz datum attached to the modulus, formed from $`v_P`$ and $`\Psi_e`$ as in [Definition A.273](../definitions/grh_mod_kernel.md): the lift of $`\Psi_e`$ reduces entries at the set $`D`$ of places dividing $`\mathfrak m`$, its naming operator acts on the full adelic vacuum with finite translations and averaging confined to $`D\cup\overline D`$, and outside $`D\cup\overline D`$ the vacuum is unchanged. Evaluating at $`z=(1,r_p)`$ gives the modular theta kernel with standard definite target at $`r_p`$. Write $`\mathcal V=R^{\mathrm{lev}}(S,N)`$ for the continuous complex-valued automorphic functions on $`G(s)`$ for $`S`$ that are rapidly decreasing in the height of $`S`$ and right invariant under $`K_n(N)`$. Here rapid decrease means that $`|\psi(g)|\mathrm{ht}_S(g)^B`$ is bounded on $`G(s)`$ for each $`B\in\mathbb N`$.

For every $`x\in G(s)`$ there is a family $`a:\mathcal C\times\iota\to\mathbb C`$ such that for every $`\psi\in\mathcal V`$,

```math
\int_{G_\infty(s)}\psi(x(h,1))m(h)\,dh
=\sum_{(p,j)\in\mathcal C\times\iota}a(p,j)\int_{G(s)}\psi(g)\,\theta^{S,T}_{c,b}[\Psi_e,Q(p,j)](g,(1,r_p))\,d\mu_S(g).
```

## Proof

Fix $`x\in G(s)`$ and let $`K_x(\psi)`$ denote the integral on the left of the statement. Rapid decay with exponent zero gives boundedness of $`\psi`$. The map $`h\mapsto\psi(x(h,1))`$ is continuous, so its product with the integrable function $`m`$ is integrable. Linearity of integration makes $`K_x`$ a complex-linear functional on $`\mathcal V`$.

Put $`H=\mathrm{Hom}(S,T)`$. Let $`F`$ be the datum obtained by applying the naming operator at the places dividing $`\mathfrak m`$, with input $`\mathrm{infl}_{\mathfrak m}(\Psi_e\circ\mathrm{vec}^{-1})`$, to the adelic vacuum of $`H`$. Put $`D(v)=I_H^{\mathrm{int}}(v)(F)`$. By construction, $`D(v_P)`$ is the datum defining $`\theta^{S,T}_{c,b}[\Psi_e,P]`$ in [Definition A.273](../definitions/grh_mod_kernel.md). For a polynomial Fock vector $`v`$ and $`z\in G(\mathbf 1_{n'})`$, put

```math
B_\psi(v;z)=\int_{G(s)}\theta_H\bigl(\omega_{c,b}(g,z)D(v)\bigr)\,\psi(g)\,d\mu_S(g).
```

[Lemma A.274](grh_mul_mod_kernel_mem_rapid_of_level.md) applies because the tame part of $`b`$ is trivial. It gives a continuous integrand, bounded by rapid decay with exponent zero. The cutoff measure has finite mass by the *finite-volume result for the cutoff measure*, so the integral is absolutely convergent. Linearity of $`D`$, the theta functional, and integration gives complex bilinearity in $`v`$ and $`\psi`$. The pairings on the right are the functionals $`L_{p,j}(\psi)=B_\psi(v_{Q(p,j)};(1,r_p))`$. Since $`N\ne0`$, the result *Openness of the principal congruence subgroup of the finite adelic unitary group* applies in both ranks. The target principal subgroup is contained in the standard integral subgroup by definition. Part 6 of *Cutoffs, finite quotient volume, and adelic level subgroups* therefore gives finiteness of $`\mathcal C`$. The set $`\iota`$ is finite by hypothesis.

Suppose $`L_{p,j}(\psi)=0`$ for all $`(p,j)`$ and put $`v_0=v_{Q_0}`$. Given $`z\in G(\mathbf 1_{n'})`$, the lemma *Factorization through a chosen double coset representative* gives $`z_f=(x_T^{-1}\delta x_T)_f r_pk`$ with $`p\in\mathcal C`$, $`\delta\in U(I_{n'})(E)`$, and $`k\in K_{n'}(N)`$. Here $`x_T`$ is the identity frame. For $`y=((x_T^{-1}\delta x_T)^{-1}z)_\infty`$, this gives

```math
z=(x_T^{-1}\delta x_T)(1,r_p)(1,k)(y,1).
```

The first factor drops out by rational left invariance of the lift (*Theta lifts are left invariant under rational points*). By *Right translation of the theta lift* and *Equivariance of Heisenberg integration for the right archimedean factor*, $`(y,1)`$ acts on the datum by replacing $`v_0`$ with $`\rho_{\gamma',0}(1,y)v_0`$. The formula in *Action of integral finite adelic unitary elements on modulus data* shows that $`(1,k)`$ replaces $`\Psi_e(X)`$ by $`\Psi_e(\mathrm{red}_{\mathfrak m}(k)^{-1}X)`$ and multiplies the datum by $`c(\det(1,k))`$. Since $`\mathfrak m=(N)`$, the principal-level criterion (*Principal level membership is equivalent to reduction to the identity*) gives $`\mathrm{red}_{\mathfrak m}(k)=I_{n'}`$. The norm-one adele $`\det(1,k)`$ has integral finite part because $`k`$ belongs to the standard integral subgroup, and its infinite components are all $`1`$. The weight formula for $`c`$ gives $`c(\det(1,k))=\prod_{w\in W}1^{\gamma'(w)}=1`$. Thus $`(1,k)`$ fixes $`D(v)`$, and

```math
B_\psi(v_0;z)=B_\psi(\rho_{\gamma',0}(1,y)v_0;(1,r_p))=0.
```

The last equality follows because the translated vector belongs to the stipulated span of polynomial Fock vectors and $`B_\psi(\,\cdot\,;(1,r_p))`$ vanishes on each generator.

Let $`S_0`$ be the union of the places dividing $`\mathfrak m`$ and their conjugates, and let $`J_{\mathfrak m}`$ be the kernel of reduction on the source integral subgroup. The same principal-level criterion gives $`J_{\mathfrak m}=K_n(N)`$, so $`\psi`$ is right invariant under this open subgroup. Apply *Sharpness of modular Weil data at principal congruence level* with left multiplier $`M_e^{\mathsf T}`$. The support of $`\Psi_e`$ consists of $`M_e`$, and $`M_e^{\mathsf T}M_e=I_n`$ by injectivity of $`e`$. The sum of the squared absolute values of $`\Psi_e`$ is one. The residue ring $`R`$ is finite because $`\mathfrak m`$ is a nonzero ideal of $`\mathcal O_E`$, and the matrix space and general linear group have positive cardinalities. The tame characters of $`b`$ are trivial everywhere, and the set of places dividing $`\mathfrak m`$ is nonempty. Thus $`F`$ is sharp for $`(b,S_0,J_{\mathfrak m},\kappa)`$ with

```math
\kappa=\frac{1}{\#\mathrm{Mat}_{n'\times n}(R)\,\#\mathrm{GL}_n(R)}>0.
```

Set $`C(h)=\langle v_0,\rho_{\gamma',\gamma}(h,1)v_0\rangle`$. The pairing is continuous and linear in its second argument, so the holomorphic-data hypothesis gives $`C`$ a holomorphic extension of weight $`u`$ in the sense of [Definition A.586](../definitions/grh_is_hol_of_weight.md). The untwisted action comes from the *Gaussian multiplier action of the unitary group of a signed Hermitian form* with trivial cocycle. It preserves the pairing by the result *The Weil representation preserves the model sesquilinear form*. The determinant twists have modulus one. Conjugate symmetry and the representation law give

```math
\overline{C(h)}
=\langle\rho_{\gamma',\gamma}(h,1)v_0,v_0\rangle
=\langle v_0,\rho_{\gamma',\gamma}(h^{-1},1)v_0\rangle
=C(h^{-1}).
```

By *Injectivity of the polynomial-to-Fock-space map*, $`Q_0\ne0`$ gives $`v_0\ne0`$. By *Definiteness of the vacuum model pairing*, $`C(1)\ne0`$.

Write $`J_s=\mathrm{diag}(s)`$ and let $`\widetilde C`$ denote the extension of $`C`$. Use the order given by $`O`$ on the matrix indices. For a tuple $`B`$ of invertible upper triangular matrices, put $`\chi_u(B)=\prod_{w,i}(B_w)_{ii}^{u(w)_i}`$. The all-positive auxiliary signs allow every such $`B`$, so

```math
\widetilde C(hB)=\chi_u(B)C(h)
\qquad(h\in G_\infty(s)).
```

In particular, $`\widetilde C`$ is holomorphic near each $`h`$ and $`\widetilde C(h)=C(h)`$.

A holomorphic function near the identity tuple that vanishes on the nearby unitary group vanishes near the identity. Indeed, writing $`X^\sharp=(J_sX_w^*J_s)_w`$, the exponential maps the real Lie algebra $`X^\sharp=-X`$ into the group. By decomposing into the skew-adjoint and self-adjoint parts under $`\sharp`$, every complex matrix tuple is uniquely a sum of an element of this real Lie algebra and $`i`$ times another such element. Thus in the complex exponential chart the function vanishes on an open subset of the real coordinate subspace whose real dimension equals the ambient complex dimension. Restriction to these real coordinates shows that all Taylor coefficients vanish.

For $`B`$ close to $`1`$, the functions $`\widetilde C(ZB)`$ and $`\chi_u(B)\widetilde C(Z)`$ agree on the nearby group, so they agree for $`Z`$ near $`1`$ by this uniqueness argument. The neighborhood can be chosen uniformly for all $`B`$ sufficiently close to $`1`$. Choose a connected polydisc for $`Z`$ on which both arguments remain where $`\widetilde C`$ is holomorphic, and extend the equality to that polydisc by uniqueness. Also $`\widetilde C(Z)=\overline{\widetilde C(Z^\sharp)}`$ near $`1`$, since both functions are holomorphic there and agree on the group by $`h^\sharp=h^{-1}`$ and the conjugation identity for $`C`$. If $`L`$ is lower unitriangular and close to $`1`$, then $`L^\sharp`$ is upper unitriangular and $`\chi_u(L^\sharp)=1`$. The right covariance and reflection give

```math
\widetilde C(LZ)=\overline{\widetilde C(Z^\sharp L^\sharp)}=\widetilde C(Z)
```

for $`L,Z`$ sufficiently close to $`1`$.

Near $`1`$, Gaussian elimination without pivoting gives $`Z=LD_ZU`$, with $`L`$ lower unitriangular, $`U`$ upper unitriangular, and $`D_Z`$ diagonal, all close to $`1`$. At the identity every pivot is one, so the pivots in successive elimination remain nonzero nearby. The left and right covariance now give $`\widetilde C(Z)=\widetilde C(1)\chi_u(D_Z)`$.

To compute $`m`$ on this neighborhood, let $`P_+=\{i:s(i)=1\}`$ and put $`\lambda_w(i)=(2\sum_j|u(w)_j|)\mathbf 1_{P_+}(i)`$ for each $`w`$. Both $`\lambda_w`$ and $`u(w)+\lambda_w`$ are weakly decreasing in the order given by $`O`$. Within each sign block this follows from dominance and the constancy of $`\lambda_w`$ on that block. Across blocks, the positive indices come first and $`u(w)_j-u(w)_i\le 2\sum_k|u(w)_k|`$. The threshold sets of both weights are therefore initial segments. On each initial segment, the principal block of $`Z_w=L_w(D_Z)_wU_w`$ is the product of the restricted blocks of the three factors. Its determinant is the product of the corresponding entries of $`(D_Z)_w`$. By [Lemma A.66](grh_weight_minors_eq_det_zpow_mul_prod.md), for either weight $`q`$ the weighted principal-minor product is

```math
W(q,Z_w)=\prod_i\bigl((D_Z)_w\bigr)_{ii}^{q(i)}.
```

Indeed, for a lower bound $`a`$ on $`q`$, the determinant contributes exponent $`a`$ to the $`i`$th entry and the threshold factors contribute $`q(i)-a`$. The defining quotient in [Definition A.596](../definitions/grh_hol_minors_pi.md) thus gives $`m(h)=\chi_u(D_h)`$ on the group near $`1`$. Consequently $`C(h)=C(1)m(h)`$ there.

The identity extends to the whole group by real analyticity and connectedness. The thresholds of $`\lambda_w`$ give the local denominator

```math
W(\lambda_w,h_w)=\det\bigl(h_w[P_+,P_+]\bigr)^{2\sum_j|u(w)_j|}.
```

The positive block is invertible because a nonzero vector supported on $`P_+`$ has strictly positive sign norm, and its image under $`h_w`$ cannot have zero positive component. The denominator is therefore nonzero, and the finite minor formula makes $`m`$ real analytic on the group. The local holomorphic extensions make $`C`$ real analytic there as well. To see connectedness, write the polar decomposition $`h_w=k_wp_w`$ with $`p_w=(h_w^*h_w)^{1/2}`$. The unitary-form identity gives

```math
J_s(h_w^*h_w)J_s=(h_w^*h_w)^{-1},
\qquad J_sp_w^tJ_s=p_w^{-t}\quad(t\in\mathbb R).
```

Thus $`k_wp_w^t`$ joins $`h_w`$ to $`k_w`$ within $`U(J_s)`$. The ordinary unitary matrix $`k_w`$ preserves $`J_s`$ and commutes with it, so it belongs to the product of the two compact block unitary groups. Each block is path connected by diagonalizing its elements and varying their eigenvalue phases. This includes a trivial block or a trivial group. Hence the finite product $`G_\infty(s)`$ is connected. The set of points at which $`C-C(1)m`$ has zero germ is open and is closed by continuity of all derivatives in analytic charts. It contains the identity, so $`C=C(1)m`$ everywhere. In particular, $`C`$ is integrable.

Apply the theorem *Vanishing of archimedean convolution when the theta lift vanishes* to $`(S,T)`$ in the stated stable range, with characters $`c,b`$, sharp datum $`F`$, vector $`v_0`$, and the rapidly decreasing automorphic test $`\psi`$ of level $`J_{\mathfrak m}`$. By the definition of the theta lift (*Theta lift associated with a theta kernel*), the lift of $`D(v_0)`$ is $`B_\psi(v_0;\cdot)`$ with the cutoff measure $`d\mu_S`$, and we have shown that it vanishes identically. The second weight in the theorem is the weight $`\gamma`$ of $`b`$. Taking the free first weight to be $`\gamma'`$ gives the integrable coefficient $`C`$. The convolution uses exactly $`dh`$ (*Right convolution over the archimedean unitary group*). Pointwise vanishing at $`x`$ gives

```math
0=\int_{G_\infty(s)}C(h)\psi(x(h,1))\,dh=C(1)K_x(\psi).
```

Since $`C(1)\ne0`$, this proves $`\ker L\subseteq\ker K_x`$, where $`L:\mathcal V\to\mathbb C^{\mathcal C\times\iota}`$ has coordinates $`L_{p,j}`$. Hence $`L(\psi)\mapsto K_x(\psi)`$ is a well-defined linear functional on $`\mathrm{im}L`$. Extend it to the finite coordinate space by extending a basis of $`\mathrm{im}L`$ to a basis of that space. Its values $`a(p,j)`$ on the standard coordinate vectors give $`K_x(\psi)=\sum_{p,j}a(p,j)L_{p,j}(\psi)`$ for every $`\psi\in\mathcal V`$, as required.

*Results from the literature on which this result depends:* Fubini theorem for integrable functions on a product of sigma-finite measure spaces [Gerald B. Folland, *Real Analysis: Modern Techniques and Their Applications*, Theorem 2.37(b), §2.5] (Note: Misprint in Folland, *Real Analysis*, 2nd ed. (1999), Thm 2.37(b), p. 67 (Fubini): the text prints $`h(y)=\int f^y\,d\nu`$; it should read $`\int f^y\,d\mu`$.).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/ReproducingFormula.lean#L100-L129)

```lean
/-- Reproducing formula. Let 2n < n′, 𝔪 = (N) ≠ (1), c, b unramified, Q₀ ≠ 0 holomorphic of
dominant weight u, m = `holMinorsPi` s u integrable, Q spanning the U(n′)(ℝ)-translates of Q₀
at each class. For each x, ψ ↦ ∫ψ(xh)m(h)dh on rapid level-N ψ combines the pairings with
θ^{S,I_{n′}}_{c,b}[1_e,Q] linearly.

Known result: Basis problem in the stable range, as a reproducing formula. -/
lemma reproducing_formula_modKernel [WeilData E] {𝔪 N} [Fact (N ≠ 0)] (hN : 𝔪.ideal =
  .span {N}) (h𝔪 : Nonempty 𝔪.places) (S : Space E n s) {c b γ' γ u} (hc : c.HasWeight γ' 1) (hb :
  b.HasWeight γ 1) (hd : ∀ w, IsKDominant s O (u w)) (hi : Integrable (holMinorsPi s u)) (hn : 2 *
  card n < card n') (e : n ↪ n') {Q₀} (hQ : Q₀ ≠ 0 ∧ polyVector _ Q₀ ∈ holomorphicData s 1 O u γ' γ)
  {ι} [Fintype ι] (Q : StdClasses (principalLevel _ N) → ι → _) (hs : ∀ p y, realPairWeil (s :=
  s) (s' := 1) γ' 0 (1, y) (polyVector _ Q₀) ∈ span ℂ (.range (polyVector _ <| Q p ·))) x :
  ∃ a : _ × ι → ℂ, ∀ ψ ∈ rapidOfLevel S N, ∫ h, ψ (x * (h, 1)) * holMinorsPi s u h = ∑ i, a i * ∫ g,
  ψ g * modKernelI S c b 𝔪 (Pi.single (inclMatrix _ e) 1) (Q i.1 i.2) g i.1.out ∂S.quotMeasure := by
  let T := stdSpace E n'
  refine ((mem_span_range_iff_exists_fun _).1 (mem_span_of_iInf_ker_le_ker (L := fun i ↦ .proj
    (1, i.1.out) ∘ₗ (pairThetaKer S T ..).liftBilin _ ∘ₗ inclusion (p := rapidOfLevel S N)
    inf_le_left) (K := ⟨⟨(realConv (holMinorsPi s u) ·.1 x), ?_⟩, ?_⟩) fun ψ hψ ↦ ?_)).imp fun a e ψ
    l ↦ by simpa [mul_comm (ψ _)] using! congr($e.symm ⟨ψ, l⟩)
  on_goal 3 => have' := congrFun (realConv_eq_zero_of_lift_eq_zero
    (isSharp_modDatum T b _ (inclMatrix _ e)ᵀ ..) _
    (forall_mem_image.2 (congrFun <| ψ.2.2 ⟨·, (𝔪.mem_principalLevel_iff hN _).2 ·⟩)) ψ.2.1 _ (by
    ext y; choose p g w _ using
      exists_eq_map_mul_rep_mul T.embFin (principalLevel _ N) (·.out_eq) y.2
    rw [show y = T.ratEmbed g * ↑p.out * ↑w * ((T.ratEmbed g⁻¹ * y).1, 1) by aesop, lift_mul_right,
      lift_mul_right, ThetaKernel.fixesLeft_lift _ _ ⟨g, rfl⟩, pairWeil_integrated_right c,
      (by simpa [hc.apply_det_eq_one w.2.1, modDatum, (𝔪.mem_principalLevel_iff hN _).1] using
      (pairWeil_modDatum_Kf S T c b 𝔪 1 ⟨_, w.2.1⟩) :)]
    exact mem_span.1 (hs p _) (.proj _ ∘ₗ (pairThetaKer ..).liftBilin.flip _ ∘ₗ
      ((integrated _).flip _).1).ker (by aesop)) γ' _) x; revert this
  all_goals simp [*, (hQ.2 (realInner Q₀)).eq_holMinorsPi_mul ho hd (by
    rw [conj_modelInner, ← modelInner_weilRep (realAction _) <| pairHomInf ⟨·, 1⟩]
    simp [realPairWeil, rep_apply_apply, ← map_mul, inv_eq_conj]), hi.mul_const, mul_assoc, mul_add,
    eq_zero_of_modelInner_self.mt, mul_left_comm (holMinorsPi ..), integral_add,
    fun ψ : rapidOfLevel S N ↦
    IsBoundedMeasurable.integrable_mul_comp (.of ψ.2.1.2.bounded ψ.2.1.1.1) hi (x * ⟨·, 1⟩)]
```
