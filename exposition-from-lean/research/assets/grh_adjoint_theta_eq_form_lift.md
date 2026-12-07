---
type: lemma
title: "The Petersson adjoint of the auxiliary theta map is the algebraic theta lift"
status: draft
source:
  kind: note
depends_on: [grh_is_hc_param_param_v, grh_level_form_inner_eq_petersson, grh_of_alg_form_to_alg_form, grh_is_form_of_alg_form, grh_theta_eq_smul_star_lift_swap, grh_to_alg_form_form_rep, grh_star_highest_vector, grh_pair_weil_fock_datum, grh_form_rep_form_lift, grh_coe_form_lift, grh_lowest_k_type_eq, grh_staircase_harmonic_highest, grh_gap_exists_is_joint_harmonic, grh_gap_unique, grh_is_edge_of_is_joint_harmonic, grh_splitting_char_u1_weights, grh_pair_weil_integrated, grh_exists_level_pair_weil, grh_pair_weil_integrated_all, grh_lift_mul_right, grh_gap_mem_rapid_functions, grh_integral_lift_eq_integral_descent, grh_to_poly_weyl_eval]
uses_definitions: [grh_fits_params, grh_aux_pair_theta, grh_std_space_2, grh_form_lift, grh_pair_theta_kernel, grh_type_kernel, grh_fock_datum, grh_highest_vector, grh_param_v, grh_aux_pair_a, grh_aux_pair_b, grh_aux_datum, grh_weil_data, grh_aux_pair_2, grh_aux_pair_level_group, grh_level_char, grh_form_v, grh_params_correspond, grh_to_alg_form, grh_harmonic_poly, grh_is_arrow, grh_of_alg_form, grh_weyl_index, grh_std_level_index, grh_space_lift, grh_mixed_cartan_embedding, grh_poly_vector, grh_integrated, grh_real_pair_weil, grh_theta_kernel_swap, grh_is_half_edge, grh_rapid_functions, grh_space_is_form, grh_space_petersson, grh_weyl_eval, grh_tensor_poly]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.adjoint_theta_eq_formLift"
  module: "New.Exchange.CharacterLiftNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CharacterLiftNorm.lean"
  lines: "36-44"
  statement_hash: "1729c41e397a"
  proof_hash: "2e8fae12cf2e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`r`$ and $`n`$ be finite index sets, let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$, and assume $`r`$ is nonempty. Write $`W`$ for the space of $`O`$, $`s=\varepsilon_O`$ for its signs, and $`V=I_n`$ for the [standard definite space](../definitions/grh_std_space_2.md). Put $`N=|n|`$. The algebraic weight $`(\kappa,e)`$ on $`V`$ is given by

```math
\kappa(w,i)=k^+_O(w,i)+k^-_O(w,\max(N-i,0)),\qquad e(w)=-\sum_{1\le i< N}k^-_O(w,i).
```

Let $`l_V`$ be the corresponding [doubled Harish–Chandra parameter](../definitions/grh_param_v.md). Write $`K_O`$ for the [congruence subgroup](../definitions/grh_aux_pair_level_group.md) of $`O`$ and $`\chi_O`$ for its [level character](../definitions/grh_level_char.md). Thus the space $`\mathcal F_V`$ of [algebraic forms at auxiliary level](../definitions/grh_form_v.md) is the space of smooth algebraic forms of weight $`(\kappa,e)`$ on $`V`$ whose right translates by $`k\in K_O`$ are given by multiplication by $`\chi_O(k)`$. Write $`\underline z`$ for the underlying algebraic form of a level form $`z`$, and $`\langle\ ,\ \rangle_{\mathrm{lev}}`$ for the complex inner product on $`\mathcal F_V`$.

Let $`l\colon V_E^\infty\times r\to\mathbb Z`$ be a parameter that [fits](../definitions/grh_fits_params.md) $`O`$. This requires that $`l`$ and $`l_V`$ [correspond](../definitions/grh_params_correspond.md) with signs $`(s,\mathbf 1)`$ and weights $`r_-`$ and $`\lfloor N/2\rfloor+\mathrm{wt}_O(w)`$, where $`r_\pm`$ is the number of indices of sign $`\pm1`$. It also requires the numbering $`\mathrm{ord}_O(c)`$, at every infinite place $`w`$, to equal the number of $`c'\in r`$ of the same sign as $`c`$ with $`s(c)l(w,c)< s(c)l(w,c')`$, and requires $`k^+_O(w,i)=0`$ for $`i>r_+`$ and $`k^-_O(w,i)=0`$ for $`i>r_-`$. Put $`b_W=e_{l,s}`$ and $`b_V=e_{l_V,\mathbf 1}`$, the respective [products of the local type kernels](../definitions/grh_type_kernel.md) over the infinite places.

Let $`y\in\mathcal A(W,b_W)`$, a form of type $`b_W`$ on $`W`$, and $`z\in\mathcal F_V`$. Write $`P_W`$ for the Petersson pairing with the quotient measure of $`W`$, conjugate-linear in its first argument, and $`\theta_O`$ for the class-sum map, the [theta transform](../definitions/grh_aux_pair_theta.md), from $`\mathcal F_V`$ to complex-valued functions on the adelic unitary group of $`W`$. Suppose that for every $`\Xi\in\mathcal F_V`$,

```math
\langle z,\Xi\rangle_{\mathrm{lev}}=P_W(y,\theta_O\Xi).
```

Let $`\mathcal K_O`$ be the [theta kernel](../definitions/grh_pair_theta_kernel.md) of $`O`$ and $`\phi=\phi_O(v^+)`$ the [Fock datum](../definitions/grh_fock_datum.md), where $`v^+=v^+_{\kappa,l_V}`$ is the [highest weight coordinate vector](../definitions/grh_highest_vector.md). Let $`T\colon F\mapsto\phi_F`$ be the [isomorphism to algebraic forms](../definitions/grh_to_alg_form.md) for $`V`$, which is available by the [Harish–Chandra parameter property](grh_is_hc_param_param_v.md) of $`l_V`$. Then the following equality holds in the space of algebraic forms on $`V`$ of weight $`(\kappa,e)`$, where $`\Theta^{\mathrm{form}}_{\mathcal K_O}`$ is the [form lift](../definitions/grh_form_lift.md) from type $`b_W`$ to type $`b_V`$.

```math
\underline z=T\bigl(\Theta^{\mathrm{form}}_{\mathcal K_O}(\phi,y)\bigr).
```

## Proof

Fix an infinite place $`w`$ and put $`\beta_w=\lfloor N/2\rfloor+\mathrm{wt}_O(w)`$. Fitting matches $`l_V(w)`$ and $`-l(w)`$ for the standard Fock dual pair with signs $`(\mathbf 1,s)`$ and weights $`(r_-,-\beta_w)`$. Form the staircase polynomial $`\Phi_w`$ using $`k^\pm_O(w,p)`$ copies of the minor on the first $`p`$ columns of sign $`\pm`$ in the order $`\mathrm{ord}_O`$, taking the first $`p`$ rows for $`+`$ and the last $`p`$ rows in reverse order for $`-`$, with rows ordered by decreasing $`l_V(w)`$. Matching gives injectivity of $`-l(w)`$, and the Harish–Chandra parameter property gives injectivity of $`l_V(w)`$. Fitting gives the required column order and height bounds. Opposite-sign heights occurring with positive multiplicity sum to at most $`r_++r_-=|r|< N`$. Substituting $`\kappa`$ and $`e`$ into the [lowest](grh_lowest_k_type_eq.md) $`K`$-type formula for $`l_V`$ gives the required row weight, with the positive columns counted in decreasing row order and the negative columns in reverse order. The [staircase theorem](grh_staircase_harmonic_highest.md) therefore makes $`\Phi_w`$ nonzero, harmonic on both sides and highest on both sides, with row weight the lowest $`K`$-type of $`l_V(w)`$.

The [existence theorem for matched parameters](grh_gap_exists_is_joint_harmonic.md) gives a joint harmonic for this same pair. Both it and $`\Phi_w`$ are pre-joint harmonic, since both are nonzero, are harmonic on both sides, have the prescribed row highest weight and are killed by the compact column raising operators. By [uniqueness up to scalar](grh_gap_unique.md) they are proportional. Comparing the diagonal column operators on these nonzero polynomials identifies the staircase column weight with the lowest $`K`$-type of $`-l(w)`$. Thus $`\Phi_w`$ is itself a joint harmonic for the matched parameters.

Let $`\alpha\colon n\xrightarrow{\sim}\{0,\ldots,N-1\}`$ be the fixed enumeration used in the definition of $`l_V`$, write $`a_p=\alpha^{-1}(p)`$ for $`0\le p< N`$, and let $`\iota\colon n\xrightarrow{\sim}\{0,\ldots,N-1\}`$ be the fixed enumeration used in the top-vector identity of the [mixed Cartan embedding](../definitions/grh_mixed_cartan_embedding.md) $`M`$. By the definition of $`l_V`$, consecutive entries satisfy $`l_V(w,a_p)-l_V(w,a_{p+1})=2(\kappa(w,p+1)+1)>0`$ for $`p+1< N`$, so $`l_V(w,a_0)>\cdots>l_V(w,a_{N-1})`$. Hence the decreasing-rank position of $`a\in n`$ in $`l_V(w)`$ is $`\alpha(a)`$, and $`v^+`$ is the [Weyl evaluation vector](../definitions/grh_weyl_eval.md) $`b^{n,\kappa}(\delta_\alpha)`$ at the indicator array $`\delta_\alpha`$ (whose entry at $`((w,a),q)`$ is $`1`$ if $`q=\alpha(a)`$ and $`0`$ otherwise). Let $`P\in\mathrm{GL}_n(\mathbb C)`$ be the permutation matrix with $`P_{a,b}=1`$ if $`\iota(b)=\alpha(a)`$ and $`0`$ otherwise (repeated at every infinite place $`w`$). Then $`P\delta_\iota=\delta_\alpha`$ and $`P\delta_{\iota^{\mathrm{rev}}}=\delta_{\alpha^{\mathrm{rev}}}`$, where $`\iota^{\mathrm{rev}}(a)=N-1-\iota(a)`$ and $`\alpha^{\mathrm{rev}}(a)=N-1-\alpha(a)`$. Moreover, $`(P^{-1})^{\mathsf T}=P`$ and $`\det(P)\in\{\pm 1\}`$, so $`\lambda=\prod_w(\det P)^{e(w)}\in\{\pm 1\}`$ satisfies $`\lambda^{-1}=\lambda`$. By definition of the Schur matrices $`S_\kappa(P)`$ and $`S_{k^\pm_O}(P)`$, left multiplication carries each Weyl evaluation vector $`b^{n,\mu}(Y_0)`$ to $`b^{n,\mu}(PY_0)`$, for any evaluation array $`Y_0`$. Applying the intertwining identity of $`M`$ over $`\mathbb C`$ at $`g=(P)_w`$ and $`v=b^{n,\kappa}(\delta_\iota)`$, together with the top-vector identity $`(M_{\mathbb C}b^{n,\kappa}(\delta_\iota))_{(u,u')}=b^{n,k^+_O}(\delta_\iota)_u\,b^{n,k^-_O}(\delta_{\iota^{\mathrm{rev}}})_{u'}`$, yields

```math
M_{\mathbb C}(\lambda v^+)=\bigl(S_{k^+_O}(P)\otimes S_{k^-_O}(P)\bigr)\bigl(b^{n,k^+_O}(\delta_\iota)\otimes b^{n,k^-_O}(\delta_{\iota^{\mathrm{rev}}})\bigr)=b^{n,k^+_O}(\delta_\alpha)\otimes b^{n,k^-_O}(\delta_{\alpha^{\mathrm{rev}}}),
```

and hence $`(M_{\mathbb C}v^+)_{(u,u')}=\lambda\,b^{n,k^+_O}(\delta_\alpha)_u\,b^{n,k^-_O}(\delta_{\alpha^{\mathrm{rev}}})_{u'}`$. By definition of the [harmonic polynomial](../definitions/grh_harmonic_poly.md), $`P^{\mathrm{harm}}_O(v^+)`$ applies the [tensor polynomial map](../definitions/grh_tensor_poly.md) to $`M_{\mathbb C}v^+`$, which is linear, applies the Gram-matrix polynomial map $`\mathrm{poly}_{k^\pm_O}`$ to each factor, multiplies the resulting polynomials, and substitutes the signed Fock variables. Applying [the Gram polynomial of a Weyl evaluation vector is the Weyl kernel](grh_to_poly_weyl_eval.md) to both factors yields $`\mathrm{poly}_{k^+_O}(b^{n,k^+_O}(\delta_\alpha))=f^+_{k^+_O}(\delta_\alpha^{\mathsf T}Y)`$ and $`\mathrm{poly}_{k^-_O}(b^{n,k^-_O}(\delta_{\alpha^{\mathrm{rev}}}))=f^+_{k^-_O}(\delta_{\alpha^{\mathrm{rev}}}^{\mathsf T}Y)`$. At each place $`w`$, row $`p`$ of $`\delta_\alpha^{\mathsf T}Y`$ is row $`a_p`$ of $`Y`$ (so the leading $`h\times h`$ minors take the first $`h`$ rows in decreasing $`l_V(w)`$-order) and row $`p`$ of $`\delta_{\alpha^{\mathrm{rev}}}^{\mathsf T}Y`$ is row $`a_{N-1-p}`$ of $`Y`$ (so the leading $`h\times h`$ minors take the last $`h`$ rows in reverse order). Substituting the signed and $`\mathrm{ord}_O`$-ordered Fock variables $`Y_{w,a,q}\mapsto\sum_{c\in r,\,s(c)=\pm 1,\,\mathrm{ord}_O(c)=q}X_{w,(a,c)}`$ into the product of the two Weyl kernels therefore gives

```math
P^{\mathrm{harm}}_O(v^+)=\lambda\prod_w\iota_w(\Phi_w)=\prod_w\iota_w\bigl((\det P)^{e(w)}\Phi_w\bigr),\qquad \iota_w(X_{i,c})=X_{w,(i,c)}.
```

Since $`(\det P)^{e(w)}\in\{\pm 1\}`$ is nonzero, each $`(\det P)^{e(w)}\Phi_w`$ is still a joint harmonic for the matched parameters at $`w`$. The set $`r`$ is nonempty, and its injection into $`n`$ makes $`n`$ nonempty as well. The [edge theorem for local joint harmonics](grh_is_edge_of_is_joint_harmonic.md) therefore applies to the [Fock vector](../definitions/grh_poly_vector.md) of this product with real Weil weights $`(r_-,\beta_w)`$. It supplies the half-edge from $`b_W`$ to $`b_V`$ and the half-edge for the swapped action from $`\overline{b_V}`$ to $`\overline{b_W}`$, including the source cusp-kernel property, nonzero Fock integral, lift type at open level and convolution identity in each direction.

The [character](../definitions/grh_aux_pair_a.md) $`a`$ is the $`r_-`$-th power of the restricted splitting character. The [character](../definitions/grh_aux_pair_b.md) $`b`$ is the rank twist of $`\mu_O`$, whose weight is $`\mathrm{wt}_O`$ by the auxiliary-pair hypothesis. Parts 3 and 5 of the [splitting-character weight formulas](grh_splitting_char_u1_weights.md) give $`a`$ constant weight $`\gamma(w)=r_-`$ (with trivial tame part) and $`b`$ weight $`\gamma'(w)=\beta_w`$ (with the tame part of $`\mu_O`$). Write $`G_W=G_{W,\infty}\times G_{W,f}`$ and $`G_V=G_{V,\infty}\times G_{V,f}`$ for the adelic unitary groups of $`W`$ and $`V`$ in their frames, put $`H=\mathrm{Hom}(W,V)`$, let $`I_H`$ be its [integrated archimedean Heisenberg action](../definitions/grh_integrated.md), and let $`v`$ be the Fock vector of $`P^{\mathrm{harm}}_O(v^+)`$. The [finite datum](../definitions/grh_aux_datum.md) $`\Upsilon_O`$ belongs to the finite part $`\mathcal W_f(H)`$ by its definition, and $`\phi=I_H(v)\Upsilon_O`$ by the definition of $`\phi_O`$. Write $`\Omega=\omega^\infty_{\gamma,\gamma'}`$ for the [determinant-twisted real Weil representation](../definitions/grh_real_pair_weil.md), $`\Omega^{\mathrm{sw}}(y_\infty,x_\infty)=\Omega(x_\infty,y_\infty)`$ for its swap, and $`\mathcal K_O^{\mathrm{sw}}`$ for the [swapped theta kernel](../definitions/grh_theta_kernel_swap.md), whose representation satisfies $`\omega_{\mathcal K_O^{\mathrm{sw}}}(h,g)=\omega_{\mathcal K_O}(g,h)`$.

Since $`\omega_{\mathcal K_O}`$ is the determinant-twisted adelic Weil representation $`\omega_{a,b}`$ for $`(W,V)`$ and $`a,b`$ have weights $`\gamma,\gamma'`$, the [archimedean action of the adelic Weil representation on integrated vectors](grh_pair_weil_integrated.md) gives

```math
\omega_{\mathcal K_O}\bigl((x_\infty,1),(y_\infty,1)\bigr)I_H(u)f_0=I_H\bigl(\Omega(x_\infty,y_\infty)u\bigr)f_0
```

for all $`x_\infty\in G_{W,\infty}`$, $`y_\infty\in G_{V,\infty}`$, all Fock vectors $`u`$, and all $`f_0\in\mathcal S(H)`$. Exchanging the two group arguments yields the corresponding intertwining for $`\mathcal K_O^{\mathrm{sw}}`$ and $`\Omega^{\mathrm{sw}}`$:

```math
\omega_{\mathcal K_O^{\mathrm{sw}}}\bigl((y_\infty,1),(x_\infty,1)\bigr)I_H(u)f_0=I_H\bigl(\Omega^{\mathrm{sw}}(y_\infty,x_\infty)u\bigr)f_0.
```

Because $`\Upsilon_O\in\mathcal W_f(H)`$, [open-subgroup invariance of finite-part vectors in the dual-pair Weil representation](grh_exists_level_pair_weil.md) supplies open subgroups $`K_W\le G_{W,f}`$ and $`K_V\le G_{V,f}`$ such that $`\omega_{\mathcal K_O}((1,k),(1,k'))\Upsilon_O=\Upsilon_O`$ for all $`k\in K_W`$ and $`k'\in K_V`$. Applying the [archimedean and finite factorization of the integrated Weil action](grh_pair_weil_integrated_all.md) with trivial archimedean components and using $`\Omega(1,1)=\mathrm{id}`$ gives

```math
\omega_{\mathcal K_O}\bigl((1,k),(1,k')\bigr)\phi=I_H\bigl(\Omega(1,1)v\bigr)\bigl(\omega_{\mathcal K_O}((1,k),(1,k'))\Upsilon_O\bigr)=I_H(v)\Upsilon_O=\phi
```

for all $`k\in K_W`$ and $`k'\in K_V`$. Taking $`k=1\in K_W`$, [right translation of the theta lift](grh_lift_mul_right.md) shows that for every function $`h_1\colon G_W\to\mathbb C`$, every $`g'\in G_V`$, and every $`k'\in K_V`$, we have $`\Theta_{\mathcal K_O}(\phi,h_1)(g'(1,k'))=\Theta_{\mathcal K_O}(\omega_{\mathcal K_O}(1,(1,k'))\phi,h_1)(g')=\Theta_{\mathcal K_O}(\phi,h_1)(g')`$, so $`\Theta_{\mathcal K_O}(\phi,h_1)`$ is right $`K_V`$-invariant. Likewise, taking $`k'=1\in K_V`$, right translation of the theta lift for $`\mathcal K_O^{\mathrm{sw}}`$ shows that for every function $`h_2\colon G_V\to\mathbb C`$, every $`g\in G_W`$, and every $`k\in K_W`$, we have $`\Theta_{\mathcal K_O^{\mathrm{sw}}}(\phi,h_2)(g(1,k))=\Theta_{\mathcal K_O^{\mathrm{sw}}}(\omega_{\mathcal K_O}((1,k),1)\phi,h_2)(g)=\Theta_{\mathcal K_O^{\mathrm{sw}}}(\phi,h_2)(g)`$, so $`\Theta_{\mathcal K_O^{\mathrm{sw}}}(\phi,h_2)`$ is right $`K_W`$-invariant.

Now apply the [half-edge](../definitions/grh_is_half_edge.md) properties obtained above in each direction (choosing the zero polynomial vector in the convolution clause). For every $`h_1\in\mathcal A(W,b_W)`$, the source kernel $`b_W`$ is a cusp kernel of order zero, so [forms of a cusp-kernel type are rapidly decreasing](grh_gap_mem_rapid_functions.md) places $`h_1`$ in the space $`\mathcal A^{\mathrm{rd}}(W)`$ of [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md); since $`\mathcal K_O`$ intertwines $`\Omega`$ on integrated vectors and $`\Theta_{\mathcal K_O}(\phi,h_1)`$ is right $`K_V`$-invariant, the forward half-edge shows that $`\Theta_{\mathcal K_O}(\phi,h_1)`$ is a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`b_V`$ on $`V`$. Hence $`\phi`$ is an [arrow](../definitions/grh_is_arrow.md) from $`b_W`$ to $`b_V`$ for $`\mathcal K_O`$. Symmetrically, for every $`h_2\in\mathcal A(V,\overline{b_V})`$, the source kernel $`\overline{b_V}`$ is a cusp kernel of order zero, so the same rapid-decay lemma gives $`h_2\in\mathcal A^{\mathrm{rd}}(V)`$; since $`\mathcal K_O^{\mathrm{sw}}`$ intertwines $`\Omega^{\mathrm{sw}}`$ on integrated vectors and $`\Theta_{\mathcal K_O^{\mathrm{sw}}}(\phi,h_2)`$ is right $`K_W`$-invariant, the swapped half-edge shows that $`\Theta_{\mathcal K_O^{\mathrm{sw}}}(\phi,h_2)`$ is a bounded automorphic form of type $`\overline{b_W}`$ on $`W`$. Hence $`\phi`$ is an arrow from $`\overline{b_V}`$ to $`\overline{b_W}`$ for $`\mathcal K_O^{\mathrm{sw}}`$, where the bars denote pointwise complex conjugation. Write $`F=\Theta^{\mathrm{form}}_{\mathcal K_O}(\phi,y)`$.

To put $`T(F)`$ in the level space, take $`k\in K_O`$. Apply the [Weil equivariance of the auxiliary Fock datum](grh_pair_weil_fock_datum.md) with the identity at the infinite places of $`V`$ and the vector $`v^+`$. Since $`\overline{v^+}=v^+`$ by the [conjugation invariance of the highest vector](grh_star_highest_vector.md) and the archimedean representation acts trivially at the identity, the kernel representation satisfies

```math
\omega_{\mathcal K_O}(1,(1,k))\phi=\chi_O(k)\phi.
```

By the [equivariance of the theta lift under finite-adelic right translation](grh_form_rep_form_lift.md) for the forward arrow and the identity finite adelic element on $`W`$, the right translate $`R_V(k)F`$ is the lift of $`y`$ with datum $`\omega_{\mathcal K_O}(1,(1,k))\phi`$. Linearity of $`\Theta^{\mathrm{form}}_{\mathcal K_O}`$ in the datum gives $`R_V(k)F=\chi_O(k)F`$. The map $`T`$ [intertwines finite adelic right translations](grh_to_alg_form_form_rep.md). Hence $`T(F)`$ satisfies the required level relation and defines a vector $`z_\phi\in\mathcal F_V`$ with underlying algebraic form $`T(F)`$.

Fix $`\Xi\in\mathcal F_V`$ and put $`X_\Xi=F_{\underline\Xi}`$, the [highest-vector coefficient](../definitions/grh_of_alg_form.md) of $`\underline\Xi`$ for $`(l_V,\mathbf 1)`$. By [the adelic form attached to an algebraic form](grh_is_form_of_alg_form.md) this is a form of type $`b_V`$ on $`V`$. Let $`d=|I_{n,\kappa}|`$ be the size of the [Weyl index set](../definitions/grh_weyl_index.md) and $`I=[K_0:K_O\cap K_0]`$ the [standard level index](../definitions/grh_std_level_index.md), a natural number with value zero for infinite index. Write $`P_V`$ for the [Petersson pairing](../definitions/grh_space_petersson.md) on $`V`$ with its quotient measure. The [level pairing formula](grh_level_form_inner_eq_petersson.md) and the [recovery of the automorphic form from its algebraic coefficient](grh_of_alg_form_to_alg_form.md) give

```math
\langle z_\phi,\Xi\rangle_{\mathrm{lev}}=I d\,P_V(F,X_\Xi),
```

where $`I`$ and $`d`$ are viewed as complex numbers. Pointwise complex conjugation preserves continuity, left $`\Gamma_V`$-invariance, open finite-adelic right invariance, and uniform boundedness. Moreover, if $`\overline{b_V}`$ is integrable on $`G_{V,\infty}`$, then so is $`b_V`$, and conjugating the convolution identity $`R_\infty(b_V)X_\Xi=X_\Xi`$ yields $`R_\infty(\overline{b_V})\overline{X_\Xi}=\overline{X_\Xi}`$. Hence $`\overline{X_\Xi}\in\mathcal A(V,\overline{b_V})`$. By the two arrow properties established above, the underlying functions of $`y\in\mathcal A(W,b_W)`$ and $`\overline{X_\Xi}\in\mathcal A(V,\overline{b_V})`$ belong to $`\mathcal A^{\mathrm{rd}}(W)`$ and $`\mathcal A^{\mathrm{rd}}(V)`$, respectively. Applying [the transpose identity for theta lifts](grh_integral_lift_eq_integral_descent.md) to $`\mathcal K_O`$, $`\phi`$, $`y`$, and $`\overline{X_\Xi}`$ gives

```math
\int_{G_V}\overline{X_\Xi(h)}\,\Theta_{\mathcal K_O}(\phi,y)(h)\,d\mu_V(h)
=\int_{G_W}y(g)\,\Theta_{\mathcal K_O^{\mathrm{sw}}}(\phi,\overline{X_\Xi})(g)\,d\mu_W(g),
```

where $`\Theta_{\mathcal K_O}`$ and $`\Theta_{\mathcal K_O^{\mathrm{sw}}}`$ denote the function-valued [theta lifts](../definitions/grh_space_lift.md) and $`\mu_V,\mu_W`$ are the quotient measures on $`G_V,G_W`$. By [the agreement of the form lift with the theta lift on arrow data](grh_coe_form_lift.md) for the forward arrow, the underlying function of $`F=\Theta^{\mathrm{form}}_{\mathcal K_O}(\phi,y)`$ equals $`\Theta_{\mathcal K_O}(\phi,y)`$. Taking complex conjugates on both sides of the transpose identity—which commutes with Bochner integration and preserves integrability—and applying the definition of the [Petersson product](../definitions/grh_space_petersson.md) yields

```math
P_V(F,X_\Xi)
=\int_{G_V}\overline{F(h)}\,X_\Xi(h)\,d\mu_V(h)
=\int_{G_W}\overline{y(g)}\,\overline{\Theta_{\mathcal K_O^{\mathrm{sw}}}(\phi,\overline{X_\Xi})(g)}\,d\mu_W(g)
=P_W\bigl(y,\overline{\Theta_{\mathcal K_O^{\mathrm{sw}}}(\phi,\overline{X_\Xi})}\bigr).
```

The [expression of the auxiliary theta lift as a normalized conjugate theta integral](grh_theta_eq_smul_star_lift_swap.md) gives

```math
\theta_O\Xi=dI\,\overline{\Theta_{\mathcal K_O^{\mathrm{sw}}}(\phi,\overline{X_\Xi})}.
```

Since the Petersson inner product is linear in its second argument and $`Id=dI`$ as scalar products of $`I`$ and $`d`$, the three identities give $`\langle z_\phi,\Xi\rangle_{\mathrm{lev}}=P_W(y,\theta_O\Xi)=\langle z,\Xi\rangle_{\mathrm{lev}}`$. This holds for every $`\Xi`$ in the level space. Taking $`\Xi=z-z_\phi`$ gives $`\|z-z_\phi\|^2=0`$, hence $`z=z_\phi`$. Passing to the underlying algebraic forms proves the equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L36-L44)

```lean
/-- Let l fit O, W be nonzero and y a form on W. If ⟨z, Ξ⟩ = ⟨y, θΞ⟩ for all Ξ (θ = `AuxPair.θ`),
then z is the algebraic form of the lift of y to I_n with datum `AuxPair.fockDatum` at
`highestVector`. -/
lemma AuxPair.adjoint_theta_eq_formLift [Nonempty r] {l} (h : O.FitsParams l) {y :
  O.W.Form _} {z} (a : ∀ Ξ, inner ℂ z Ξ = O.W.petersson y (O.θ Ξ)) : z.1 =
  (stdSpace ..).toAlgForm O.isHCParam_paramV (formLift O.pairThetaKernel (typeKernel l _) _
  (O.fockDatum (highestVector _ O.paramV)) y) := (h.isEdge.isArrow O.a O.b O.auxDatum.2).elim fun A
  B ↦ congrArg _ (ext_inner_right ℂ fun Ξ ↦ by erw [a, LevelForm.inner_eq_petersson (stdSpace ..)
  O.isHCParam_paramV, ofAlgForm_toAlgForm, ← inner_eq_petersson _ ⟨_, isForm_ofAlgForm
  O.isHCParam_paramV Ξ.1⟩, A.inner_formLift_adjoint B rfl (by simp), ← inner_smul_right,
  O.theta_eq_smul_star_lift_swap, mul_comm, ← B.coe_formLift ⟨_, _⟩]; rfl : z = ⟨_, fun k ↦ by
  erw [← toAlgForm_formRep, A.formRep_formLift, ← star_highestVector, O.pairWeil_fockDatum]; simp⟩)
```
