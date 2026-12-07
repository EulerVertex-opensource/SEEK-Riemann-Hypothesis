---
type: lemma
title: "The square law for modular theta lifts and descents"
status: draft
source:
  kind: note
depends_on: [grh_exchange_theorem, grh_weighted_norm_poly_vector_ne_top, grh_exists_integrable_kernel_bound, grh_pair_theta_decay_of_onto, grh_is_primitive_matrix_of_lift_fn_ne_zero, grh_exists_tendsto_weighted_norm, grh_exists_lift_eq_real_conv, grh_is_arrow_mod_datum, grh_mod_kernel_sum_left, grh_pair_weil_mod_datum_single, grh_pair_theta_mod_datum_decay, grh_mod_datum_eq_sum, grh_inner_eq_petersson, grh_integral_lift_eq_integral_descent, grh_mod_kernel_sum_right, grh_gap_petersson_real_conv_real_conv, grh_is_tame_for_inv, grh_is_tame_for_mul, grh_apply_det, grh_form_mem_rapid_functions, grh_disjoint_places_star, grh_coe_form_lift, grh_reduction_k0_lift_mod, grh_weil_model_complete_schwartz_bruhat, grh_adelic_cutoff_finite_volume_level, grh_lift_equivariant, grh_form_rep_form_lift, grh_splitting_char_u1_weights]
uses_definitions: [grh_is_edge_family, grh_is_tame_for, grh_rank_twist, grh_mod_descent, grh_mod_lift, grh_l_value_prod, grh_square_law, grh_space_sum, grh_space_form, grh_vec_to_mat, grh_space_quot_measure, grh_space_petersson, grh_mod_kernel, grh_upsilon_u1, grh_aut_char, grh_lift_mod, grh_theta_integral, grh_pair_theta, grh_mod_datum, grh_weil_data, grh_is_edge_2, grh_real_pair_weil, grh_aut_char_l, grh_pair_char, grh_weighted_norm, grh_is_arrow, grh_neg_count, grh_modulus_lift_fn, grh_is_schwartz_bruhat_2, grh_form_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "one_square"
  module: "New.Exchange.OneSquare"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/OneSquare.lean"
  lines: "59-134"
  statement_hash: "106d1c45ee08"
  proof_hash: "342a4c7dd091"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for its set of infinite places and $`\upsilon_{U(1)}`$ for its Weil splitting character [restricted to the norm-one ideles](../definitions/grh_upsilon_u1.md). Let $`A',A,U_1,U_2`$ be pointed Hermitian spaces over $`E`$, indexed by finite sets $`D,B,J_1,J_2`$, respectively, with sign functions $`s',s,s_1,s_2`$ on those respective sets. Here a pointed space with sign function $`t`$ consists of a Gram matrix over $`E`$ and an invertible adelic frame in which the Gram matrix is $`\mathrm{diag}(t)`$ at every infinite place and the identity at the finite places. Put $`J=J_1\sqcup J_2`$, $`N=|J|`$, and $`q=\#(s_1\sqcup s_2)^{-1}(-1)`$, the number of entries equal to $`-1`$.

Let $`k',k,k_1,k_2`$ each be a pair of complex-valued functions on the archimedean unitary group of the corresponding space, indexed by Booleans. For a Boolean $`d`$ write $`\bar d=\neg d`$. Let $`\Phi_1,\Phi_2,\Phi'_1,\Phi'_2`$ be complex polynomials with variables indexed, respectively, by $`V_E^\infty\times(B\times J_1)`$, $`V_E^\infty\times(B\times J_2)`$, $`V_E^\infty\times(J_1\times D)`$, and $`V_E^\infty\times(J_2\times D)`$.

Let $`I`$ be an arbitrary index set. For each $`i\in I`$ let $`a_i,b_i`$ assign an [automorphic character](../definitions/grh_aut_char.md) of the norm-one ideles to each finite index set, let $`\nu_i`$ be such a character, and let $`\mathfrak m_i`$ be a nonzero ideal of $`\mathcal O_E`$ prime to its complex conjugate. Write $`S_i`$ for the set of finite places dividing $`\mathfrak m_i`$, put $`R_i=\mathcal O_E/\mathfrak m_i`$, and let $`\chi_i`$ be a multiplicative character of $`R_i`$ with values in $`\mathbb C`$, vanishing on nonunits. The automorphic characters here are continuous and circle-valued and are trivial on rational norm-one points.

Assume that the following four tuples are [edge families](../definitions/grh_is_edge_family.md):

```math
(b,k_2,k,d,\Phi_2),\quad
(a,k_1,k,\bar d,\Phi_1),\quad
(a,k',k_2,\bar d,\Phi'_2),\quad
(b,k',k_1,d,\Phi'_1).
```

For an ordered pair of spaces indexed by $`P,Q`$, the condition that $`(r,k_S,k_T,\epsilon,\Phi)`$ is an edge family requires both kernel pairs to consist of cusp kernels of order zero with $`k_V(\neg t)=\overline{k_V(t)}`$ for each Boolean $`t`$. It also requires weights $`\gamma,\gamma':V_E^\infty\to\mathbb Z`$ and a family of local residue characters $`\psi_i`$ such that $`r_i(P)`$ has weight $`\gamma`$ and tame part $`\psi_i`$, and $`r_i(Q)`$ has weight $`\gamma'`$ and the same tame part $`\psi_i`$, for every $`i`$. Finally, the polynomial Fock vector $`v_\Phi`$ must be an [edge](../definitions/grh_is_edge_2.md) for the [real pair Weil representation](../definitions/grh_real_pair_weil.md) $`\omega^\infty_{\gamma,\gamma'}`$ from $`k_S(\epsilon)`$ to $`k_T(\epsilon)`$. This is the half-edge condition in the displayed direction and in the exchanged direction with the conjugate kernels in reverse order.

Let $`\sigma:D\sqcup B\xrightarrow{\sim}J`$ be a bijection and let $`e\in\mathbb N`$. Assume

```math
q=\#s^{-1}(-1)+\#s'^{-1}(-1),\qquad
|B|=|D|+2e,\qquad 2q+2\le N.
```

Let $`\lambda:V_E^\infty\to\mathbb Z`$ satisfy $`N\le 2\lambda(w)+2q`$ in $`\mathbb Z`$ at every infinite place $`w`$. For each $`i`$, assume that $`\nu_i`$ is [tame](../definitions/grh_is_tame_for.md) for the modulus $`\mathfrak m_i`$, the weight $`\lambda`$ and the character $`\chi_i`$. Thus $`S_i`$ is nonempty and there are residue-field characters $`\psi_{i,w}`$ giving $`\nu_i`$ weight $`\lambda`$ and tame part $`(\psi_{i,w})_w`$, nontrivial exactly at $`S_i`$, with $`\chi_i(x)=\prod_{w\in S_i}\psi_{i,w}(x\bmod w)`$. Having a given weight and tame part means that the local characters are trivial at almost all finite places and the character on norm-one ideles with integral finite component is the product of the archimedean powers and these residue characters. Assume also that for every $`i`$ and every pair of finite index sets $`P,Q`$ with $`|P|+|Q|=N`$,

```math
a_i(P)b_i(Q)=\gamma_i,\qquad \gamma_i=\nu_i^{-1}\upsilon_{U(1)}^{\lfloor N/2\rfloor}.
```

Write $`\mathcal A(V,h)`$ for the [complex vector space of bounded automorphic forms](../definitions/grh_space_form.md) of type $`h`$ on $`V`$, fixed by right convolution with $`h`$ when $`h`$ is integrable. For an edge with ordered spaces $`(S,T)`$, its [modular lift](../definitions/grh_mod_lift.md) uses the pair theta kernel with characters $`r_i(\mathrm{ind} S),r_i(\mathrm{ind} T)`$ and the indicated polynomial at infinity and residue function modulo $`\mathfrak m_i`$. Its [modular descent](../definitions/grh_mod_descent.md) uses the same datum and the exchanged kernel. Write $`\delta_z`$ for the function equal to $`1`$ at the matrix $`z`$ and $`0`$ elsewhere.

For $`x\in\mathrm{Mat}_{B,J}(R_i)`$ let $`x_1,x_2`$ be its column blocks indexed by $`J_1,J_2`$. Define $`u_i(x)`$ by lifting from $`U_1`$ to $`A`$ on $`(U_1,A)`$ with $`(a_i,\Phi_1,\delta_{x_1})`$, then descending from $`A`$ to $`U_2`$ on $`(U_2,A)`$ with $`(b_i,\Phi_2,\delta_{x_2})`$. For $`y\in\mathrm{Mat}_{J,D}(R_i)`$ let $`y_1,y_2`$ be its row blocks indexed by $`J_1,J_2`$. Define $`v_i(y)`$ by descending from $`U_1`$ to $`A'`$ on $`(A',U_1)`$ with $`(b_i,\Phi'_1,\delta_{y_1})`$, then lifting from $`A'`$ to $`U_2`$ on $`(A',U_2)`$ with $`(a_i,\Phi'_2,\delta_{y_2})`$. Both compositions go from $`\mathcal A(U_1,k_1(\bar d))`$ to $`\mathcal A(U_2,k_2(\bar d))`$, through $`\mathcal A(A,k(\bar d))`$ and $`\mathcal A(A',k'(\bar d))`$, respectively.

There exist $`C\in\mathbb R`$ and $`\kappa\in\mathbb C`$ such that for every $`i\in I`$ there exists $`c\in\mathbb C\setminus\{0\}`$ satisfying

```math
|c|^2=C\left(\prod_{w\in S_i}Nw\right)^{e^2}\prod_{j=1}^{e}|L^{S_i}(\nu_i,j)|^2,
```

where $`Nw`$ is the residue-field cardinality and $`L^{S_i}`$ is the [partial Hecke](../definitions/grh_aut_char_l.md) $`L`$-function for $`x\mapsto\nu_i(x/\bar x)`$ with Euler factors at $`S_i\cup\overline{S_i}`$ omitted. The product over $`j`$ is empty when $`e=0`$.

For this same $`c`$, every $`f\in\mathcal A(U_1,k_1(\bar d))`$ and every complex-linear functional $`\ell:\mathcal A(U_2,k_2(\bar d))\to\mathbb C`$ give functions $`L(x)=\ell(u_i(x)f)`$ and $`L'(y)=\ell(v_i(y)f)`$ satisfying

```math
L(Mx)=\chi_i(\det M)L(x),\qquad L'(yH)=\chi_i(\det H)L'(y)
```

for all $`M\in\mathrm{GL}_B(R_i)`$, $`H\in\mathrm{GL}_D(R_i)`$, and all $`x,y`$ in their respective matrix domains. For $`G\in\mathrm{GL}_J(R_i)`$, let $`x_G`$ be the rows of $`G^{-1}`$ indexed by $`B`$ through $`\sigma`$, and let $`y_G`$ be the columns of $`G`$ indexed by $`D`$ through $`\sigma`$. For all functions $`F:\mathrm{Mat}_{B,J}(R_i)\to\mathbb C`$ and $`Q:\mathrm{Mat}_{J,D}(R_i)\to\mathbb C`$ with $`F`$ vanishing off the $`x_G`$, $`Q`$ vanishing off the $`y_G`$, and $`F(x_G)=\chi_i(\det G)Q(y_G)`$ for every $`G\in\mathrm{GL}_J(R_i)`$, one has

```math
\sum_y Q(y)L'(y)=\frac{\kappa}{c}\sum_x F(x)L(x).
```

Both sums range over the full indicated matrix sets. The scalar $`\kappa`$ may be zero.

## Proof

Put $`W=U_1\oplus U_2`$, the [direct sum](../definitions/grh_space_sum.md), and write $`g=g_1\oplus g_2`$ for the block diagonal embedding of their adelic unitary groups. All integrals on the group of a space $`V`$ use its [quotient measure](../definitions/grh_space_quot_measure.md) $`d\mu_V`$. For fixed $`i`$ put

```math
T_i(g_1,g_2)=\bigl(a_i(B)(\det g_1)b_i(B)(\det g_2)\bigr)^{-1}.
```

Use $`K_{A,i}(t,F;g,h)`$ for the [pair theta kernel](../definitions/grh_pair_theta.md) $`\theta^{W,A}_{\gamma_i,1}`$ on $`(W,A)`$ with characters $`(\gamma_i,1)`$, evaluated on the [modulus datum](../definitions/grh_mod_datum.md) $`t\otimes F\otimes\varphi^\circ`$ with real Fock vector $`t`$ and residue datum $`F`$. Use $`K_{A',i}(t',Q;h',g)`$ for the pair theta kernel on $`(A',W)`$ with characters $`(\gamma_i,\gamma_i)`$, real vector $`t'`$, and residue datum $`Q`$. Both use the modulus $`\mathfrak m_i`$. The modulus datum is linear in each of the real and residue data.

The kernel on the large side factors as follows. In the polynomial ring on $`V_E^\infty\times(B\times J)`$, write $`P_1P_2`$ for the product after inserting the variables of the two column blocks. Then $`T_iK_{A,i}(v_{P_1P_2},\delta_x;g,h)`$ is the product of the modular kernels on $`(U_1,A)`$ and $`(U_2,A)`$ with character families $`a_i,b_i`$, polynomials $`P_1,P_2`$, and residue data $`\delta_{x_1},\delta_{x_2}`$. Indeed, $`\delta_x`$ is the product of the two block indicators, and the [factorization of the modular theta kernel under a direct sum in the source](grh_mod_kernel_sum_left.md) gives the factorization with characters $`(a_i(J_1),1)`$ and $`(b_i(J_2),1)`$ because $`a_i(J_1)b_i(J_2)=\gamma_i`$. The twist $`T_i`$ inserts the two missing characters by the formula $`\chi_{a,b}(g,h)=a(\det h)b(\det g)^{-1}`$ for the [pair character](../definitions/grh_pair_char.md).

On the small side, let $`P'`$ be the product of $`\Phi'_1,\Phi'_2`$ after inserting the variables of the two row blocks in the polynomial ring on $`V_E^\infty\times(J\times D)`$. Then $`T_iK_{A',i}(v_{P'},\delta_y;h',g)`$ is the product of the modular kernels on $`(A',U_1)`$ and $`(A',U_2)`$ with character families $`b_i,a_i`$ and data $`(\Phi'_1,\delta_{y_1})`$, $`(\Phi'_2,\delta_{y_2})`$. In fact the [factorization under a direct sum in the second space](grh_mod_kernel_sum_right.md) factors the combined kernel with characters $`(\gamma_i,b_i(J_1))`$ and $`(\gamma_i,a_i(J_2))`$, since $`a_i(J_2)b_i(J_1)=\gamma_i`$. The actual first characters of the two factors are $`b_i(D)`$ and $`a_i(D)`$. Since $`|D|+|B|=N`$ by $`\sigma`$, the character hypothesis gives $`a_i(B)b_i(D)=\gamma_i`$ and $`a_i(D)b_i(B)=\gamma_i`$. Consequently the ratios of actual to factored characters on the two determinants of $`g_1,g_2`$ give exactly $`T_i`$. The residue indicator factors because the two row blocks determine $`y`$.

The vector $`v_{P'}`$ is rapid because [polynomial Fock vectors have finite weighted norms](grh_weighted_norm_poly_vector_ne_top.md). Apply the [exchange of theta integrals for complementary ranks](grh_exchange_theorem.md) to $`W,A,A',\sigma`$ and $`v_{P'}`$. The sign and size hypotheses are exactly its hypotheses. It gives $`C`$ and a rapid real Fock vector $`t_*`$ on the large side, both chosen before any modulus or character in the family. For each $`i`$ it gives a nonzero $`c_i`$ with the asserted norm formula and, for every partner pair $`(F,Q)`$ and every $`g\in G_W`$,

```math
\int K_{A,i}(t_*,F;g,h)\,d\mu_A(h)
=c_i\int K_{A',i}(v_{P'},Q;h',g)\,d\mu_{A'}(h').
```

We next compare the large-side kernel with the lifts through $`A`$. Index coordinates by quadruples $`j=(f,z,i,x)`$ with $`f\in\mathcal A(U_1,k_1(\bar d))`$, $`z\in\mathcal A(U_2,k_2(d))`$, and $`x\in\mathrm{Mat}_{B,J}(R_i)`$ such that $`x^{\mathsf T}`$ has a left inverse over $`R_i`$. Define

```math
\begin{aligned}
B_j&=\int z(g_2)(u_i(x)f)(g_2)\,d\mu_{U_2}(g_2),\\
J_j(t)&=\int f(g_1)z(g_2)T_i(g_1,g_2)K_{A,i}(t,\delta_x;g_1\oplus g_2,h)\,d(\mu_{U_1}\otimes\mu_{U_2}\otimes\mu_A).
\end{aligned}
```

The forms $`f,z`$ are rapid by the [rapid decay of forms attached to a conjugate pair of cusp kernels](grh_form_mem_rapid_functions.md). For $`y:B\times J\to R_i`$, take the residue function $`y\mapsto\delta_x((y(b,j))_{b\in B,\,j\in J})`$. Since $`B\times J`$ is finite and $`S_i`$ is the set of places dividing $`\mathfrak m_i`$, [part 6 of the Schwartz–Bruhat result for lifted residue functions](grh_weil_model_complete_schwartz_bruhat.md) shows that its [adelic lift](../definitions/grh_modulus_lift_fn.md) is [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`S_i`$. By tameness choose $`w\in S_i`$ and evaluate finite adeles at $`w`$ in the local field $`E_w`$. Wherever the residue function is nonzero, its matrix equals $`x`$, so the transpose has the left inverse over $`R_i`$ required in the choice of the coordinate. Apply [local primitivity wherever the adelic lift is nonzero](grh_is_primitive_matrix_of_lift_fn_ne_zero.md) with the indices in transposed order. At every finite adelic argument where the lift is nonzero, the transpose of the evaluated matrix then has a left inverse over $`\mathcal O_w`$. Viewed over $`E_w`$ and transposed, this inverse is a right inverse of the evaluated matrix. Since $`S_i`$ [is disjoint from its conjugate](grh_disjoint_places_star.md), the [right-invertibility bound for the unitary theta kernel](grh_pair_theta_decay_of_onto.md) applies with exponent zero in the $`A`$ variable. The kernel is continuous for each $`t`$. With the two rapid forms and the two determinant characters in $`T_i`$, the result that [rapid decay gives integrability and a uniform bound for a twisted kernel](grh_exists_integrable_kernel_bound.md) now supplies $`m_j`$ and a finite bound $`D_j`$ such that whenever the [weighted norm](../definitions/grh_weighted_norm.md) $`\|t\|_{(m_j)}`$ is finite, the integrand defining $`J_j(t)`$ is integrable and its absolute value is bounded everywhere by $`D_j\|t\|_{(m_j)}`$. For each $`V\in\{U_1,U_2,A\}`$, [part 5 of the finite quotient volume result](grh_adelic_cutoff_finite_volume_level.md) gives $`M_V=\mu_V(G_V)<\infty`$, since $`V`$ is a pointed Hermitian space for the chosen CM type and $`\mu_V`$ is its cutoff-weighted measure on the adelic group $`G_V`$. The product measure in $`J_j`$ has mass $`M_{U_1}M_{U_2}M_A`$, so integrating the pointwise bound gives $`|J_j(t)|\le D_j M_{U_1}M_{U_2}M_A\|t\|_{(m_j)}`$. In particular these integrals exist for polynomial vectors and for $`t_*`$.

For a polynomial product in the two column blocks, Fubini and the large-side factorization identify $`J_j(v_{P_1P_2})`$ with the integral over $`A`$ of the product of the raw lifts of $`f`$ and $`z`$ with polynomials $`P_1`$ and $`P_2`$. In detail, interchange the $`A`$ integration with the product integration on $`(U_1,U_2)`$ and integrate each of the two factors in its own variable. Call the corresponding prescribed modular lifts $`F_1`$ of type $`k(\bar d)`$ and $`F_2`$ of type $`k(d)`$ on $`A`$, using $`\Phi_1,\Phi_2`$ in place of $`P_1,P_2`$. By the [uniform archimedean convolution for polynomial theta lifts in an edge family](grh_exists_lift_eq_real_conv.md), the raw lifts are $`R_\infty(\alpha)F_1`$ and $`R_\infty(\beta)F_2`$, with $`R_\infty`$ the right convolution over the archimedean unitary group, for integrable archimedean convolution kernels $`\alpha,\beta`$ depending on the two edge families and $`P_1,P_2`$, respectively. These kernels are chosen uniformly in $`i`$, the residue data, and the forms.

Conjugation makes the complex conjugate $`\overline{F_1}`$ a form of type $`k(d)`$. With the [Petersson pairing](../definitions/grh_space_petersson.md) conjugate-linear in its first variable, the integral of the two raw lifts is the Petersson pairing of $`R_\infty(\overline\alpha)\overline{F_1}`$ and $`R_\infty(\beta)F_2`$. Apply [the Petersson pairing formula for two archimedean convolutions of forms](grh_gap_petersson_real_conv_real_conv.md) with the cusp kernel $`k(d)`$. The resulting scalar is

```math
\eta(P_1,P_2)=\int\!\!\int
\alpha(r)\beta(s)\frac{\overline{k(d)(r^{-1}s)}}{k(d)(1)}\,dr\,ds,
```

where the two variables range over the archimedean group of $`A`$ with its Haar measure. The denominator is nonzero by the cusp-kernel property. It follows that

```math
J_j(v_{P_1P_2})=\eta(P_1,P_2)\int F_1(h)F_2(h)\,d\mu_A(h)=\eta(P_1,P_2)B_j.
```

For the last equality use the adjointness of lift and descent along an [arrow](../definitions/grh_is_arrow.md) on $`(U_2,A)`$ with its forward arrow on $`z`$ and its exchanged arrow on $`F_1`$, furnished by the [forward and reverse theta lifts for a modulus datum along an edge](grh_is_arrow_mod_datum.md). It moves the lift of $`z`$ to the descent of $`F_1`$, which is exactly the second map in $`u_i(x)`$.

Each polynomial in the large-side variables is a finite sum of products of polynomials in the two column blocks, since each monomial splits by its column indices. This is the spanning property of the product of renaming ranges for a cover of the variables. The integral is linear on polynomial vectors by the integrability just proved. Thus $`(J_j(v_P))_j`$ lies in the complex span of $`(B_j)_j`$ for every polynomial $`P`$. By [polynomial approximation in every weighted Fock norm](grh_exists_tendsto_weighted_norm.md), there is a single sequence of polynomials $`P_m`$ with $`\|t_*-v_{P_m}\|_{(r)}\to 0`$ for every $`r\in\mathbb N`$. At coordinate $`j`$, apply the integral bound to $`t_*-v_{P_m}`$, whose $`m_j`$-th weighted norm is eventually finite and tends to zero. The factor $`D_j M_{U_1}M_{U_2}M_A`$ is independent of $`m`$. Linearity of the kernel and of integration then gives $`J_j(v_{P_m})\to J_j(t_*)`$. Hence there is convergence in the product topology of the space of all coordinates. The span of $`(B_j)_j`$ is closed, by the closedness of finite-dimensional subspaces of a Hausdorff topological vector space. So some single $`\kappa\in\mathbb C`$ satisfies $`J_j(t_*)=\kappa B_j`$ for every $`j`$. This also holds when the vector $`(B_j)_j`$ is zero, since its span is then the zero subspace.

Fix $`i,f`$ and a partner pair $`(F,Q)`$. For every $`x`$ with $`F(x)\ne0`$, the support condition and the fact that the transpose of the last row block of an inverse matrix has a left inverse give a left inverse of $`x^{\mathsf T}`$. For every $`y`$ with $`Q(y)\ne0`$, the support condition and the fact that the selected rows of the inverse are a left inverse of the selected columns give a left inverse of $`y`$. On this small-side support, the [rapid decay in the first variable of the theta kernel for modular data](grh_pair_theta_mod_datum_decay.md) for $`(A',W)`$ at exponent zero in the $`A'`$ variable gives a bound by a power of the height on $`W`$ times a weighted Fock norm of the real vector. The same integrability and bound result, with $`A'`$ as the intermediate space and the two kernel arguments placed in the order $`(g,h')`$ for integration, gives integrability after multiplication by $`f(g_1)z(g_2)T_i(g_1,g_2)`$. Here $`z`$ is any form of type $`k_2(d)`$, and the required weighted norm of $`v_{P'}`$ is finite. The corresponding large-side terms are integrable by the bounds for $`J_j`$. Thus on each side we may expand the datum into its finite sum of indicators by the [expansion of the modular datum in point masses](grh_mod_datum_eq_sum.md) and interchange the finite sum and the quotient integrals. Only terms whose coefficients are nonzero require the integrability check.

Integrate the exchange identity at $`g_1\oplus g_2`$ against $`f(g_1)z(g_2)T_i(g_1,g_2)`$. The large side becomes $`\kappa\sum_x F(x)\int z\,(u_i(x)f)\,d\mu_{U_2}`$ by the preceding span argument. For a term on the small side, use its row factorization and Fubini to integrate first over $`U_1\times U_2`$. This gives the integral over $`A'`$ of the product of the descent of $`f`$ on $`(A',U_1)`$ and the descent of $`z`$ on $`(A',U_2)`$. The descents equal the raw integrals because [the form lift agrees with the theta lift on arrow data](grh_coe_form_lift.md), applied to the exchanged arrows. The two resulting forms have types $`k'(\bar d)`$ and $`k'(d)`$, respectively. The forward arrow on $`(A',U_2)`$ makes the first form rapid, and $`z`$ is rapid by the exchanged arrow. The [transpose identity for the raw lifts](grh_integral_lift_eq_integral_descent.md) therefore moves the descent of $`z`$ back to the lift of the first form. Thus the resulting integral equals $`\int z\,(v_i(y)f)\,d\mu_{U_2}`$. We obtain

```math
c_i\sum_y Q(y)\int z\,(v_i(y)f)\,d\mu_{U_2}
=\kappa\sum_x F(x)\int z\,(u_i(x)f)\,d\mu_{U_2}.
```

By conjugation of forms, as $`z`$ ranges over the forms of type $`k_2(d)`$ it ranges over the conjugates of all forms of type $`k_2(\bar d)`$. The integrals therefore test against the entire Petersson space, since [the inner product on forms of type](grh_inner_eq_petersson.md) $`e`$ is the Petersson product. In particular, testing against the conjugate of the difference of the two form-valued sums gives its squared norm as zero. This proves equality of the form-valued sums. Divide by $`c_i\ne0`$ and apply $`\ell`$ to get the asserted partner identity.

To prove the two transformation laws, the [action of integral finite unitary elements on a single residue-class datum](grh_pair_weil_mod_datum_single.md) gives the action of integral finite adelic group elements $`(k_S,k_T)`$ on the delta datum at $`Z`$. The resulting delta datum is at $`\overline{k_T}Z\overline{k_S}^{-1}`$, where the bars on $`k_S,k_T`$ in this formula denote reduction modulo $`\mathfrak m_i`$. For an edge with character family $`r_i`$ the scalar is $`r_i(\mathrm{ind}S)(\det k_T)r_i(\mathrm{ind}T)(\det k_S)^{-1}`$. Write $`\phi_Z`$ for the datum, $`Z'=\overline{k_T}Z\overline{k_S}^{-1}`$ for the new residue matrix, and $`\alpha`$ for the scalar above, so that $`\omega(k_S,k_T)\phi_Z=\alpha\phi_{Z'}`$. Write $`R_V(k)f(g)=f(gk)`$ for [finite right translation on forms](../definitions/grh_form_rep.md), with $`k`$ embedded with identity archimedean component. This translation conjugates the open level subgroup and commutes with archimedean convolution, so it preserves the form type. For a source form $`f`$, the [right-translation identity for the raw theta lift](grh_lift_equivariant.md) gives

```math
\Theta(\phi_Z,f)(h k_T)=\Theta(\omega(k_S,k_T)\phi_Z,R_S(k_S)f)(h).
```

Indeed, $`f`$ and the theta factor are left invariant under the rational subgroup, so the substitution $`g'=gk_S`$ is valid for the right-invariant quotient integral represented by the cutoff. For each of the four edge families, the [modulus-arrow result](grh_is_arrow_mod_datum.md) applies to both point indicators $`\delta_Z,\delta_{Z'}`$ with the prescribed polynomial. It gives forward arrows for the indicated types and swapped arrows for their conjugate types. Thus [the form lift agrees with the raw lift](grh_coe_form_lift.md) at both data. For a residue matrix $`Y`$, write $`L_Y`$ for the modular lift from $`S`$ to $`T`$ and $`D_Y`$ for the modular descent from $`T`$ to $`S`$, both with the prescribed polynomial and residue datum $`\delta_Y`$. Applying [equivariance of the form lift](grh_form_rep_form_lift.md) and linearity in the datum gives the first identity below. Applying the same result to the swapped kernel, whose action at $`(k_T,k_S)`$ is $`\omega(k_S,k_T)`$, gives the second.

```math
R_T(k_T)L_Z=\alpha L_{Z'}R_S(k_S),\qquad
R_S(k_S)D_Z=\alpha D_{Z'}R_T(k_T).
```

For $`M\in\mathrm{GL}_B(R_i)`$ choose the integral finite adelic lift $`m=\widetilde M`$ of $`M`$ given by the [chosen lift of a residue-ring matrix](../definitions/grh_lift_mod.md), which reduces to $`M`$ because [reduction recovers the matrix from its chosen lift](grh_reduction_k0_lift_mod.md), and let $`\rho_A`$ denote right translation on the intermediate form space. If $`L_{x_1}`$ and $`D_{x_2}`$ are the two maps in $`u_i(x)`$, taking $`(k_S,k_T)=(1,m)`$ gives

```math
L_{Mx_1}=a_i(J_1)(\det m)^{-1}\rho_A(m)L_{x_1},\qquad
D_{Mx_2}\rho_A(m)=b_i(J_2)(\det m)^{-1}D_{x_2}.
```

The translations cancel on composition, giving $`u_i(Mx)=\gamma_i(\det m)^{-1}u_i(x)`$. For $`H\in\mathrm{GL}_D(R_i)`$ choose its integral finite adelic lift $`h=\widetilde H`$. Write $`D'_{y_1},L'_{y_2}`$ for the two maps in $`v_i(y)`$ and $`\rho_{A'}`$ for right translation on its intermediate form space. Taking $`(k_S,k_T)=(h^{-1},1)`$ gives

```math
\rho_{A'}(h)D'_{y_1H}=b_i(J_1)(\det h)^{-1}D'_{y_1},\qquad
L'_{y_2H}=a_i(J_2)(\det h)^{-1}L'_{y_2}\rho_{A'}(h).
```

Their composition is $`v_i(yH)=\gamma_i(\det h)^{-1}v_i(y)`$. Finally, [part 3 of the splitting-character weight formula](grh_splitting_char_u1_weights.md) gives $`\upsilon_{U(1)}^{\lfloor N/2\rfloor}`$ constant weight $`\lfloor N/2\rfloor`$ and trivial tame part. This and the [stability of tameness under inverses](grh_is_tame_for_inv.md) and [products](grh_is_tame_for_mul.md) show that $`\gamma_i^{-1}=\nu_i\upsilon_{U(1)}^{-\lfloor N/2\rfloor}`$ is tame for $`\mathfrak m_i`$, the weight $`\lambda-\lfloor N/2\rfloor`$ and the character $`\chi_i`$. By [the evaluation of a tame character on finite adelic determinants](grh_apply_det.md), its values on the finite adelic determinants of $`m,h`$ are $`\chi_i(\det M),\chi_i(\det H)`$, respectively. Evaluating the two map identities on $`f`$ and applying $`\ell`$ gives both transformation laws. Together with the partner identity and the norm formula for $`c_i`$, these are all the required conclusions with the same $`C,\kappa`$ for the family.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/OneSquare.lean#L59-L134)

```lean
/-- One square. Let rk A = rk A′ + 2e, q = q(U₁) + q(U₂) = q(A) + q(A′) negative signs,
2q + 2 ≤ n = rk U₁ + rk U₂ ≤ 2μ + 2q, ν tame of weight μ, and the four products of characters equal
ν⁻¹υ^⌊n/2⌋ (`rankTwist`).
Send f from U₁ to U₂ along edges, through A (lift, descent) or A′ (descent, lift), with
point data at the blocks of x or y. For every functional l the resulting functions of x and y
satisfy `SquareLaw` with constant κ/c (κ may be 0), c ≠ 0, |c|² = C·`lValueProd`, with C, κ uniform
in the
family.

Lift then descent is proportional to descent then lift. -/
lemma one_square {k₁ k₂ d k Φ₁ Φ₂ k' Φ₁' Φ₂' I} {a b ν 𝔪 χ : ∀ _ : I, _} (h₂ : IsEdgeFamily b k₂ k d
  Φ₂) (h₁ : IsEdgeFamily a k₁ k (!d) Φ₁) (h₃ : IsEdgeFamily a k' k₂ (!d) Φ₂') (h₄ : IsEdgeFamily b
  k' k₁ d Φ₁') σ (hs : negCount (s₁ ⊕ᵥ s₂) = negCount s' + negCount s) e (he : card n' =
  card n + 2 * e) (hn : 2 * negCount (s₁ ⊕ᵥ s₂) + 2 ≤ card (n₁ ⊕ n₂)) {μ : _ → ℤ} (hμ : ∀ v, card
  (n₁ ⊕ n₂) ≤ 2 * μ v + 2 * negCount (s₁ ⊕ᵥ s₂)) (ht : ∀ i, IsTameFor (𝔪 i) (ν i) μ (χ i)) (hE :
  ∀ i {p q} [Fintype p] [Fintype q], card p + card q = card n₁ + card n₂ → a i p * b i q = rankTwist
  (ν i)⁻¹ (n₁ ⊕ n₂)) : let u i x := modDescent _ A (b i) Φ₂ (Pi.single x.toCols₂ 1) _ _ ∘ₗ modLift
                         U₁ A (a i) Φ₁ (Pi.single x.toCols₁ 1) _ (k !d)
  let v i y := modLift A' U₂ (a i) Φ₂' (Pi.single y.toRows₂ 1) _ (k₂ !d) ∘ₗ
    modDescent _ _ (b i) Φ₁' (Pi.single y.toRows₁ 1) (k₁ !d) (k' !d)
  ∃ C κ, ∀ i, ∃ c ≠ 0, ‖c‖ ^ 2 = C * lValueProd (𝔪 i).places (ν i) e ∧
    ∀ f (l : _ →ₗ[ℂ] ℂ), SquareLaw (χ i) σ (κ / c) (l <| u i · f) (l <| v i · f) := by
  intro u v; obtain ⟨C, _, h₀, H⟩ :=
    exchange_theorem (U₁.sum U₂) A A' σ hs he hn hμ (weightedNorm_polyVector_ne_top · _)
  choose N D hi hF using fun j : (_ × U₂.Form (k₂ d)) × Σ i, {x // HasLeftInv (R :=
    (𝔪 i).ResRing) xᵀ} ↦ exists_integrable_kernel_bound (h₁.1.form_mem_rapidFunctions j.1.1)
    (h₂.1.form_mem_rapidFunctions j.1.2) (pairTheta_decay_of_onto _ A (rankTwist _ (n₁ ⊕ n₂)) 1
    (evalAt _) (𝔪 _).disjoint_places_star ((𝔪 _).isSchwartzBruhat_liftFn
    (Pi.single j.2.2.1 1 ∘ vecToMat)) (fun _ c ↦ (isPrimitiveMatrix_of_liftFn_ne_zero _ (by
    simpa using fun _ ↦ (· ▸ j.2.2.2)) (ht _).1.some.2 c).2.imp (by tauto)) 0)
  obtain ⟨⟨P, hP⟩, hp, S⟩ := exists_tendsto_weightedNorm h₀, (hi · _ <|
    weightedNorm_polyVector_ne_top _ ·), mem_rename_range_mul _ _
  refine ⟨C, ((LinearMap.toSpanSingleton ℂ _ fun j ↦ ∫ g, j.1.2 g * u _ j.2.2.1 j.1.1 g
    ∂U₂.quotMeasure).range.closed_of_finiteDimensional.isSeqClosed (fun n ↦ ?_) (tendsto_pi_nhds.2
    fun j ↦ tendsto_sub_nhds_zero_iff.1 (squeeze_zero_norm' (((hP _).eventually_ne bot_ne_top).mono
    fun n h ↦ integral_sub (hp j (P n)) (by tauto) ▸ norm_integral_le_of_norm_le_const <| .of_forall
    (hF j _ h · |>.trans_eq' <| by rw [norm_sub_rev]; simp [mul_sub])) ((((ENNReal.tendsto_toReal
    bot_ne_top).comp (hP _)).const_smul_zero (D j)).zero_smul_const _)))).imp fun κ hκ i ↦ ?_⟩
  refine Submodule.mul_induction_on (S ?x (P n)) ?_ fun P Q ↦ (Set.mem_of_eq_of_mem
    (by ext; simpa [mul_add] using integral_add (hp ..) (hp ..)) <| add_mem · ·)
  swap; rintro _ ⟨P, rfl⟩ _ ⟨Q, rfl⟩
  obtain ⟨⟨α, e₁⟩, β, e₂⟩ := h₁.exists_lift_eq_realConv P, h₂.exists_lift_eq_realConv Q
  have e F (F' : A.Form _) := by
    simpa [petersson, realConv, ← integral_conj] using (conjForm (eq_star_of_eq_star (h₂.2.1 d).2)
      F).2.petersson_realConv_realConv (h₁.2.1 _).1 F'.2 (star α).integrable β.integrable
  refine ⟨_, funext fun _ ↦ ((integral_prod_symm _ (hp ..)).trans (.trans ?_ ((e ..).trans (congrArg
    _ (h₂.isArrow_modDatum.elim (·.integral_mul_formLift_swap · ..)))))).symm⟩
  simp_rw [← realConv.eq_1, ← e₁, ← e₂, lift, ← integral_prod_mul]
  congr! 4; erw [← modKernel, (?_ : Pi.single _ _ = _), ← hE _ rfl,
    modKernel_sum_left]; simp [field]
  grind [fromCols_toCols]
  simp
  obtain ⟨⟨c, c₀, c₁, H⟩, e, o, t⟩ := H _ _ _ (ht i), (mul_comm ..).trans (hE i (add_comm ..)), by
    simpa using card_congr σ,
    (((ht i).inv.mul (hasWeight_upsilonU1_pow _)).inv (ν := rankTwist _ (n₁ ⊕ n₂)))
  use c, c₀, c₁, fun f l ↦ ⟨fun u x ↦ apply_eq_mul_of_formRep_one
    (h₁.isArrow_modDatum.1.formRep_formLift_of_eq_smul (pairWeil_modDatum_single 1 _) _)
    (h₂.isArrow_modDatum.2.formRep_formLift_of_eq_smul (pairWeil_modDatum_single 1 (liftMod u)⁻¹) _)
    (by simpa [← hE i rfl, ← map_inv] using t.apply_det (liftMod u)), fun u x ↦
    apply_eq_mul_of_formRep_one
    (h₄.isArrow_modDatum.2.formRep_formLift_of_eq_smul (pairWeil_modDatum_single (liftMod u) 1) _)
    (h₃.isArrow_modDatum.1.formRep_formLift_of_eq_smul (pairWeil_modDatum_single _ 1) _)
    (by simpa [← e] using t.apply_det (liftMod u)), fun Φ Ψ hP ↦ ?_⟩
  simp only [← smul_eq_mul, ← map_smul, ← map_sum]
  refine congrArg l (ext_inner_left ℂ fun z ↦ ?_); let f' := conjForm (d.not_not ▸ (h₂.1 _).2) z
  obtain ⟨L, R, K⟩ := fun x ↦ integral_integral_sum_eq fun y hy ↦ (⟨·, integral_prod_symm _ ‹_›⟩)
    ((exists_integrable_kernel_bound (h₁.1.form_mem_rapidFunctions f) (h₂.1.form_mem_rapidFunctions
    f') (pairTheta_modDatum_decay A' _ x x (Ψ := Pi.single y 1) (ht i).1 (by simpa using ⟨_,
    (hP.2 y hy).choose_spec.2 ▸ invFirstRows_mul_firstCols ..⟩) 0)).choose_spec.choose_spec _
    (weightedNorm_polyVector_ne_top _ _)).1, integral_integral_sum_eq fun x hx ↦ by
    simpa +instances only using (fun j ↦ (⟨hi j _ (h₀ _), congr($hκ j).symm⟩ : _ ∧ _ = κ * _)) ⟨(f,
      f'), i, x, (hP.1 x hx).choose_spec.2 ▸ hasLeftInv_invLastRows_transpose ..⟩, by
    simpa only [thetaIntegral, pairTheta, modDatum_eq_sum _ _ Φ, modDatum_eq_sum _ _ Ψ, map_sum,
      map_smul] using H Φ Ψ hP
  simp only [← mul_smul_comm, ← Finset.mul_sum, pairTheta, mul_left_comm _ c, ← modDatum.eq_1, K,
    integral_const_mul] at *
  simp [inner_smul_right, inner_sum, field]
  erw [← R, L, mul_comm]; congr!
  erw [(?_ : Pi.single _ _ = _), ← e, inner_eq_petersson, petersson,
    h₃.isArrow_modDatum.1.coe_formLift, ThetaKernel.integral_lift_eq_integral_descent _
    (h₃.1.form_mem_rapidFunctions _) (h₂.1.form_mem_rapidFunctions f')]; simp_rw
    [h₄.isArrow_modDatum.2.coe_formLift, lift, ← integral_prod_mul]
  congr! 4; nth_rw 1 [← pairTheta, ← modKernel, modKernel_sum_right, e,
    ← hE i (o ▸ add_comm ..).symm]
  simp [e, ← hE i o, field]
  clear * -; grind [fromRows_toRows]
```
