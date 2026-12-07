---
type: lemma
title: "Theta values of translated Fock data of the auxiliary pair as Gram pairings with the kernel form"
status: draft
source:
  kind: note
depends_on: [grh_pair_weil_integrated_all, grh_real_pair_weil_schur_coeff_poly, grh_jet_jet_series_eq_theta, grh_dot_product_schur_jet_mul_vec, grh_gram_form_apply, grh_l_value_data_is_lift_weight, grh_eval_schur_coeff_poly, grh_schur_mul_vec_weyl_eval, grh_eval_to_poly, grh_weyl_gram_is_symm, grh_scalar_of_commute_schur, grh_to_poly_weyl_eval, grh_is_std_tableau_set_epsilon, grh_nonempty_mixed_cartan_embedding]
uses_definitions: [grh_l_value_data, grh_l_value_data_aux_pair, grh_weil_data, grh_std_space_2, grh_space_hom, grh_pair_theta_kernel, grh_space_theta, grh_fock_datum, grh_kernel_form, grh_aux_pair_kappa, grh_aux_pair_det_exp, grh_weyl_index, grh_gram_form, grh_conj_weyl_rep, grh_g_inf_2, grh_aux_pair_2, grh_pair_weil, grh_harmonic_poly, grh_mixed_cartan, grh_mixed_cartan_embedding, grh_mixed_weight, grh_to_poly, grh_letter_poly, grh_fock_letters, grh_tensor_poly, grh_schur_jet, grh_jet_series, grh_aux_pair_a, grh_aux_pair_b, grh_upsilon_u1, grh_rank_twist, grh_has_weight, grh_weyl_gram, grh_weyl_gram_over, grh_conj_weyl_matrix, grh_schur_2, grh_schur_det_exp, grh_schur_coeff_poly, grh_weyl_eval, grh_nabla_basis, grh_tableau_poly, grh_tableau, grh_std_tableau, grh_is_std_tableau_set, grh_weyl_kernel, grh_highest_poly, grh_perm_array, grh_poly_vector, grh_integrated, grh_real_pair_weil, grh_aux_datum]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "LValueData.theta_pairWeil_fockDatum"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "185-190"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$, let $`n`$ be a finite index set, and let $`\mathcal X`$ be a [level, jet, and character datum](../definitions/grh_l_value_data.md) over $`E`$ indexed by $`n`$. Write $`O=O_{\mathcal X}`$ for its [auxiliary pair](../definitions/grh_l_value_data_aux_pair.md), whose space is the standard definite line $`W=I_1`$, with sign function $`\varepsilon_O`$, and whose target is the [standard definite space](../definitions/grh_std_space_2.md) $`I_n`$. Let $`H=\mathrm{Hom}(I_1,I_n)`$ be the [Hom space](../definitions/grh_space_hom.md), let $`\omega`$ be the representation of the [theta kernel of the auxiliary pair](../definitions/grh_pair_theta_kernel.md) $`\mathcal K_O`$ on $`\mathcal S(H)`$, and let $`\theta_H`$ be the [theta functional](../definitions/grh_space_theta.md) of $`H`$. Write $`\kappa_O`$ for the [mixed weight](../definitions/grh_aux_pair_kappa.md) and $`e_O`$ for the [determinant exponent](../definitions/grh_aux_pair_det_exp.md) of $`O`$, $`I_{n,\kappa_O}`$ for the [Weyl index set](../definitions/grh_weyl_index.md), $`\phi_O(\eta)\in\mathcal S(H)`$ for the [Fock datum](../definitions/grh_fock_datum.md) of $`O`$ at $`\eta\in\mathbb C^{I_{n,\kappa_O}}`$, and $`\langle\cdot,\cdot\rangle_G`$ for the [Weyl Gram form](../definitions/grh_gram_form.md) on $`\mathbb C^{I_{n,\kappa_O}}`$, conjugate-linear in the first variable. Write $`\overline\rho_{\kappa_O,e_O}`$ for the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) of the archimedean unitary group $`G_\infty(E,1_n)=\prod_{\tau}U(n)`$ of $`I_n`$ on $`\mathbb C^{I_{n,\kappa_O}}`$. For $`g\in G_f(E,\{*\})`$ let $`K_{\mathcal X,g}`$ be the [kernel form](../definitions/grh_kernel_form.md) of $`\mathcal X`$ at $`g`$, a function on $`G_f(E,n)`$ with values in $`\mathbb C^{I_{n,\kappa_O}}`$.

Fix $`x\in G_\infty(E,\varepsilon_O)`$, the [archimedean factor](../definitions/grh_g_inf_2.md) of the adelic unitary group of $`I_1`$. Then for every $`\eta\in\mathbb C^{I_{n,\kappa_O}}`$, every $`y\in G_\infty(E,1_n)`$, every $`g\in G_f(E,\{*\})`$ and every $`h\in G_f(E,n)`$,

```math
\theta_H\Bigl(\omega\bigl((x,g),(y,h)\bigr)\,\phi_O(\eta)\Bigr)=\Bigl\langle\,\overline{\eta}\,,\ \overline\rho_{\kappa_O,e_O}(y^{-1})\,K_{\mathcal X,g}(h)\Bigr\rangle_G ,
```

where $`\overline\eta`$ is the coordinatewise complex conjugate of $`\eta`$.

## Proof

**Setup.** Write $`\Phi`$ for the set of infinite places of $`E`$, $`N=|n|`$, and $`d(\tau)\in\mathbb N`$ for the jet degree of $`\mathcal X`$. By the definition of the [auxiliary pair](../definitions/grh_l_value_data_aux_pair.md):
- the source index set of $`O`$ is $`\{*\}`$, with $`\varepsilon_O(*)=+1`$ and $`\mathrm{ord}_O(*)=0`$;
- $`k^+_O(\tau,1)=d(\tau)`$, $`k^+_O(\tau,h)=0`$ for $`h\ne1`$, and $`k^-_O\equiv0`$.

Hence the [mixed weight](../definitions/grh_mixed_weight.md) is $`\kappa:=\kappa_O=k^+_O`$, that is, $`\kappa(\tau,1)=d(\tau)`$ and $`\kappa(\tau,h)=0`$ for $`h\ne1`$. The determinant exponent is $`e_O(\tau)=-\sum_{1\le i< N}0=0`$. Put $`I=I_{n,\kappa}`$ and $`J=I_{\{*\},\kappa}`$, and let $`G=G_{n,\kappa}`$ be the [Weyl Gram matrix](../definitions/grh_weyl_gram.md) with entries cast to $`\mathbb C`$ (the matrix of the [Gram form](../definitions/grh_gram_form.md)). By the [lift-weight property of the auxiliary pair](grh_l_value_data_is_lift_weight.md):

```math
1< N,\qquad \kappa(\tau,h)=0\ \ (1< h< N),\qquad 0=-d(\tau)+\kappa(\tau,1).
```

The coordinates of $`H=\mathrm{Hom}(I_1,I_n)`$ are indexed by $`n\times\{*\}`$, all with sign $`+1`$. The polynomial variables are indexed by $`\Lambda=\Phi\times(n\times\{*\})`$. For a polynomial $`P`$ in these variables, $`v_P`$ denotes its [polynomial vector](../definitions/grh_poly_vector.md) for the all-positive signs, $`v_P(w)=P(\overline w)\exp(-\tfrac12\|w\|^2)`$. Write $`\mathbb 1\in\mathbb C^{J}`$ for the all-ones vector. For a row $`A\in\mathbb C^{I}`$ and $`\xi\in\mathbb C^J`$, write $`P_{A,\xi}=A^{\mathsf T}S_\kappa(\mathbf X)\xi`$ for the [Schur coefficient polynomial](../definitions/grh_schur_coeff_poly.md), where $`\mathbf X=(\mathbf X_\tau)_\tau`$ is the family of formal matrices with entries $`\mathbf X_\tau(i,*)=X_{(\tau,(i,*))}`$.

**Claim 1 (degenerate standard sets).** Let $`m`$ be a finite set, $`N'\in\mathbb N`$, and $`k\colon\mathbb N\to\mathbb N`$ with $`k(h)=0`$ for every $`1\le h< N'`$. Then the chosen standard set for $`(m,N',k)`$ consists of exactly one filling $`T_\varnothing`$, and its [tableau polynomial](../definitions/grh_tableau_poly.md) is $`\Delta_{T_\varnothing}=1`$ over every commutative ring.

*Proof.* A [filling](../definitions/grh_tableau.md) assigns an entry $`T(h,j,a)`$ to each $`h< N'`$, $`j< k(h)`$, $`a< h`$. For $`h=0`$ there is no $`a`$, and for $`1\le h< N'`$ there is no $`j`$. So the domain is empty and there is exactly one filling $`T_\varnothing`$. Its tableau polynomial is a product of $`h\times h`$ minors over $`h< N'`$, $`j< k(h)`$. Only $`h=0`$ can contribute, and it contributes determinants of $`0\times0`$ matrices, equal to $`1`$. Hence $`\Delta_{T_\varnothing}=1`$. By [the chosen set is a standard tableau set](grh_is_std_tableau_set_epsilon.md), the chosen set $`S_*`$ is a [standard tableau set](../definitions/grh_is_std_tableau_set.md). In particular, over $`\mathbb Z`$ the polynomial $`\Delta_{T_\varnothing}=1`$ lies in the span of $`\{\Delta_U:U\in S_*\}`$. Since $`1\ne0`$, $`S_*`$ is nonempty, so $`S_*=\{T_\varnothing\}`$. $`\square`$

We use two consequences.
- (a) For the zero multiplicity function on the rows $`n`$, every factor of $`I_{n,0}`$ is $`\{T_\varnothing\}`$. So $`I_{n,0}=\{q_0\}`$ is a single family, and its [minor product](../definitions/grh_nabla_basis.md) is $`b_{q_0}=1`$.
- (b) For the row set $`\{*\}`$ the height bound is $`|\{*\}|=1`$, so the condition on $`1\le h<1`$ is vacuous. Hence $`J=\{j_0\}`$ with $`b_{j_0}=1`$. Consequently every [Weyl evaluation vector](../definitions/grh_weyl_eval.md) $`b^{\{*\},\kappa}(y)`$ equals $`\mathbb 1`$, and every $`b^{n,0}(y)`$ equals the value $`1`$ at $`q_0`$.

**Claim 2 (trivial matrices).**
- (i) $`G_{n,0}=(1)`$.
- (ii) For every commutative ring $`R`$ and every family $`z`$ of $`n\times n`$ matrices over $`R`$, the [Schur matrix](../definitions/grh_schur_2.md) of weight $`0`$ is $`S_0(z)=(1)`$, indexed by $`\{q_0\}`$.
- (iii) For every family $`z`$ of $`\{*\}\times\{*\}`$ matrices, $`S_\kappa(z)=(1)`$, indexed by $`\{j_0\}`$.
- (iv) For every $`x\in G_\infty(E,\varepsilon_O)`$ one has $`\overline\rho_{\kappa,0}(x)\mathbb 1=\mathbb 1`$.

*Proof.* (i) In weight $`0`$ every exponent in the [Weyl kernel](../definitions/grh_weyl_kernel.md) is $`0`$, so the kernel equals $`1`$. On functions $`\{q_0\}\to S`$ the linear-combination map is $`\xi\mapsto\xi(q_0)b_{q_0}=\xi(q_0)`$, which is injective. So both chosen sections in the definition of $`G_{n,0}`$ return the unique preimage, and $`(G_{n,0})_{q_0q_0}=1`$.

(ii) Source and target row sets are both $`n`$, so the [Schur determinant exponent](../definitions/grh_schur_det_exp.md) vanishes and the determinant factor is $`1`$. Then $`L(v)=v_{q_0}b_{q_0}=v_{q_0}`$ is injective. The row substitution is an algebra map, so it sends $`b_{q_0}=1`$ to $`1`$, and $`S_0(z)_{q_0q_0}=1`$.

(iii) This is the same argument with rows $`\{*\}`$ and $`b_{j_0}=1`$.

(iv) By the definition of the [conjugate Weyl matrix](../definitions/grh_conj_weyl_matrix.md), $`\overline\rho_{\kappa,0}(x)=\prod_\tau\det(\overline{x_\tau})^0\,S_\kappa(\overline x)=S_\kappa(\overline x)`$, which is $`(1)`$ by (iii). $`\square`$

**Claim 3 (weights of the characters).**
- (i) The [auxiliary character](../definitions/grh_aux_pair_a.md) $`a=a_O`$ is the constant character $`1`$. It [has weight](../definitions/grh_has_weight.md) $`e_O\equiv0`$ with trivial tame residue characters.
- (ii) The [rank twist](../definitions/grh_aux_pair_b.md) $`b=b_O`$ has weight $`-d`$ with tame residue characters $`\psi=\psi^{\mathcal X}`$.

*Proof.* Let $`u\in U(1)(\mathbb A_E)`$ have $`u_f\in\widehat{\mathcal O}_E`$. The involution of $`\mathbb A_E`$ is induced by complex conjugation of $`E`$. That automorphism preserves $`\mathcal O_E`$ and permutes the finite places, so $`(u^*)_f\in\widehat{\mathcal O}_E`$. From $`u^*u=1`$ we get that $`(u^*)_f`$ inverts $`u_f`$, so $`u_f\in\widehat{\mathcal O}_E^\times`$ and every reduction $`\mathrm{red}_w(u_f)`$ is nonzero. At an infinite place the involution acts on $`u_\tau\in\mathbb C`$ by complex conjugation, so $`|u_\tau|=1`$. The idele underlying $`u`$ has finite part in $`\widehat{\mathcal O}_E^\times`$. By the formula for the splitting character in the [Weil data](../definitions/grh_weil_data.md),

```math
\upsilon_{U(1)}(u)=\prod_\tau\frac{u_\tau}{|u_\tau|}=\prod_\tau u_\tau .
```

(i) $`\varepsilon_O`$ has no entry $`-1`$, so $`a=\upsilon_{U(1)}^0=1`$. The set of places with nontrivial tame character is empty. For $`u`$ as above, every factor $`1(\mathrm{red}_w u_f)`$ equals $`1`$, so the finitary product is $`1`$, and $`\prod_\tau u_\tau^0=1=a(u)`$.

(ii) By the weight condition of $`\mathcal X`$ (the weight condition of $`O`$), the set $`\{w:\psi_w\ne1\}`$ is finite and

```math
\mu(u)=\prod_\tau u_\tau^{-(d(\tau)+\lfloor N/2\rfloor)}\prod_w^{\mathrm{fin}}\psi_w(\mathrm{red}_wu_f).
```

Hence $`b(u)=\mu(u)\bigl(\prod_\tau u_\tau\bigr)^{\lfloor N/2\rfloor}=\prod_\tau u_\tau^{-d(\tau)}\prod_w^{\mathrm{fin}}\psi_w(\mathrm{red}_wu_f)`$, since $`u_\tau\ne0`$ and integer exponents add. $`\square`$

**Claim 4 (the mixed Cartan matrix is the identity).** Let $`M=M_{k^+,k^-}`$ be the [chosen mixed Cartan matrix](../definitions/grh_mixed_cartan.md), over $`\mathbb C`$. Its rows are indexed by $`I_{n,k^+}\times I_{n,0}=I\times\{q_0\}`$ (Claim 1(a), and $`k^+=\kappa`$), and its columns by $`I_{n,\ell}=I`$, where $`\ell=\kappa`$ is the mixed weight. Define $`M'\in\mathrm{Mat}_{I\times I}(\mathbb C)`$ by $`M'_{p,t}=M_{(p,q_0),t}`$. Then $`M'=\mathrm{Id}_I`$.

*Proof.* Mixed Cartan embeddings [exist](grh_nonempty_mixed_cartan_embedding.md), so the chosen one satisfies all the laws of a [mixed Cartan embedding](../definitions/grh_mixed_cartan_embedding.md). We use them with $`R=\mathbb C`$.

*Commutation.* Let $`g=(g_\tau)`$ satisfy $`g_\tau^*g_\tau=1`$, so each $`g_\tau`$ is invertible. The intertwining law has determinant exponent $`-\sum_{1\le i< N}k^-(\tau,i)=0`$. So for all $`x\in\mathbb C^I`$,

```math
M\,S_\kappa(g)x=\bigl[S_\kappa(g)\otimes S_0\bigl(((g_\tau^{-1})^{\mathsf T})_\tau\bigr)\bigr]Mx .
```

By Claim 2(ii) the second Kronecker factor is $`(1)`$, so $`(S_\kappa(g)\otimes(1))_{(p,q_0),(p',q_0)}=S_\kappa(g)_{pp'}`$. The $`(p,q_0)`$-coordinate of the identity therefore reads $`(M'S_\kappa(g)x)_p=(S_\kappa(g)M'x)_p`$. As $`x`$ is arbitrary, $`M'S_\kappa(g)=S_\kappa(g)M'`$ for every unitary family $`g`$. By [Schur's lemma for Schur matrices](grh_scalar_of_commute_schur.md) (constant row family $`n`$), $`M'=c\,\mathrm{Id}_I`$ for some $`c\in\mathbb C`$.

*Normalization.* Let $`\iota\colon n\to\{0,\dots,N-1\}`$ be the enumeration used in the top-vector law. Let $`\delta`$ be the [indicator array](../definitions/grh_perm_array.md) with $`\delta((\tau,a),i)=1`$ if $`\iota(a)=i`$ and $`0`$ otherwise, and put $`v=b^{n,\kappa}(\delta)\in\mathbb C^I`$. The top-vector law gives $`(Mv)_{(p,q_0)}=v_p\cdot b_{q_0}(\delta')`$, where $`\delta'`$ is the reversed indicator array. Since $`b_{q_0}=1`$ (Claim 1(a)), $`M'v=v`$, that is, $`cv=v`$.

We show $`v\neq0`$. By [the polynomial of a Weyl evaluation vector](grh_to_poly_weyl_eval.md) with $`R=\mathbb C`$,

```math
\mathrm{poly}_\kappa(v)=\prod_\tau\prod_{0\le h< N}\det\bigl((Y_\tau^{\mathsf T}X_\tau)_{i,j}\bigr)_{i,j< h}^{\kappa(\tau,h)},
```

where $`Y_\tau`$ has entries $`\delta((\tau,a),i)`$. Only $`h=1`$ has $`\kappa(\tau,h)\neq0`$, and $`1< N`$, so this equals $`\prod_\tau\bigl((Y_\tau^{\mathsf T}X_\tau)_{0,0}\bigr)^{d(\tau)}`$. Moreover

```math
(Y_\tau^{\mathsf T}X_\tau)_{0,0}=\sum_{a\in n}\delta((\tau,a),0)X_{(\tau,a),0}=X_{(\tau,a_0),0},\qquad a_0=\iota^{-1}(0).
```

Thus $`\mathrm{poly}_\kappa(v)=\prod_\tau X_{(\tau,a_0),0}^{d(\tau)}`$ is a monomial with coefficient $`1`$, hence nonzero. Since $`\mathrm{poly}_\kappa`$ [↗](../definitions/grh_to_poly.md) is linear, $`v\ne0`$. Hence $`c=1`$. $`\square`$

**Claim 5 (the harmonic polynomial as a Schur coefficient).** For every $`\eta\in\mathbb C^I`$,

```math
P^{\mathrm{harm}}_O(\eta)=P_{\eta G,\mathbb 1},\qquad (\eta G)_j=\sum_{i\in I}\eta_iG_{ij}.
```

*Proof.* (a) By the definition of the [harmonic polynomial](../definitions/grh_harmonic_poly.md) and Claims 1(a) and 4,

```math
P^{\mathrm{harm}}_O(\eta)=\sum_{p\in I}(M\eta)_{(p,q_0)}\,L_{1,\kappa,p}\,L_{-1,0,q_0}=\sum_{p\in I}\eta_p\,L_{1,\kappa,p}\,L_{-1,0,q_0}.
```

Here $`L_{-1,0,q_0}=\Lambda_-(\mathrm{poly}_0(\delta_{q_0}))`$, where $`\Lambda_-`$ is a [Fock letters substitution](../definitions/grh_fock_letters.md), an algebra map. Also $`\mathrm{poly}_0(\delta_{q_0})=(G_{n,0}\delta_{q_0})_{q_0}b_{q_0}=1`$ by Claims 1(a) and 2(i), so $`L_{-1,0,q_0}=1`$. Further, $`L_{1,\kappa,p}=\Lambda_+(\mathrm{poly}_\kappa(\delta_p))`$, where $`\Lambda_+`$ is the Fock letters substitution for $`(\varepsilon_O,\mathrm{ord}_O,+1)`$. Since the only index $`*`$ has sign $`+1`$ and order $`0`$, $`\Lambda_+`$ sends $`Y_{\tau,i,0}\mapsto X_{(\tau,(i,*))}`$ and $`Y_{\tau,i,h}\mapsto0`$ for $`h\ge1`$. By linearity of $`\mathrm{poly}_\kappa`$ and $`\Lambda_+`$, $`P^{\mathrm{harm}}_O(\eta)=\Lambda_+(\mathrm{poly}_\kappa(\eta))`$.

(b) Fix $`z\colon\Lambda\to\mathbb C`$, and put $`Z_\tau(i,*)=z(\tau,(i,*))`$. Define an array $`w`$ by $`w((\tau,i),0)=z(\tau,(i,*))`$ and $`w((\tau,i),h)=0`$ for $`h\ge1`$. The algebra maps $`\mathrm{ev}_z\circ\Lambda_+`$ and $`\mathrm{ev}_w`$ agree on generators, so they are equal. By [evaluation](grh_eval_to_poly.md) of $`\mathrm{poly}_\kappa`$,

```math
\mathrm{ev}_z\bigl(P^{\mathrm{harm}}_O(\eta)\bigr)=\sum_{i\in I}b_i(w)\,(G\eta)_i .
```

(c) Apply [evaluation of Schur coefficient polynomials](grh_eval_schur_coeff_poly.md) with its $`(n,n')`$ equal to $`(\{*\},n)`$. Its hypotheses hold: $`1< N`$, $`\kappa(\tau,h)=0`$ for $`1< h< N`$, and $`e=\bar e+\kappa(\tau,1)`$ with $`\bar e=-d`$, $`e=0`$. It gives $`\mathrm{ev}_z(P_{\eta G,\mathbb 1})=(\eta G)^{\mathsf T}S_\kappa(Z)\mathbb 1`$.

Next apply the [Schur evaluation identity](grh_schur_mul_vec_weyl_eval.md) with source rows $`\{*\}`$ (rank $`1`$), target rows $`n`$ (rank $`N`$), matrices $`Z_\tau`$, and the array $`y\equiv1`$. Its hypotheses are $`1\le N`$ and $`\kappa(\tau,h)=0`$ for $`1< h< N`$. The square matrix $`Y_\tau`$ is $`(1)`$ with determinant $`1`$, and $`b^{\{*\},\kappa}(y)=\mathbb 1`$ by Claim 1(b). So $`S_\kappa(Z)\mathbb 1=b^{n,\kappa}(Zy)`$, where $`(Zy)((\tau,i),c)=z(\tau,(i,*))`$ for all $`c`$. Each $`b_i`$ is a product of minors attached to columns of height $`h`$ with $`\kappa(\tau,h)>0`$, that is $`h=1`$. Each such minor is a single entry in array column $`0`$. Since $`Zy`$ and $`w`$ agree in column $`0`$, $`b_i(Zy)=b_i(w)`$. Hence $`\mathrm{ev}_z(P_{\eta G,\mathbb 1})=\sum_{j}\sum_i\eta_iG_{ij}\,b_j(w)`$.

(d) By [symmetry of the Weyl Gram matrix](grh_weyl_gram_is_symm.md), which survives the cast to $`\mathbb C`$, $`\sum_ib_i(w)\sum_jG_{ij}\eta_j=\sum_j\sum_i\eta_iG_{ij}b_j(w)`$. So $`D=P^{\mathrm{harm}}_O(\eta)-P_{\eta G,\mathbb 1}`$ satisfies $`\mathrm{ev}_z(D)=0`$ for every $`z`$.

(e) A complex polynomial $`D`$ in finitely many variables that vanishes at every point is zero. We argue by induction on the number of variables. With none, $`D`$ is a constant equal to its value. Otherwise pick a variable $`X_\lambda`$ and write $`D=\sum_{k=0}^KD_kX_\lambda^k`$, with $`D_k`$ in the remaining variables. For each assignment $`z'`$ of the remaining variables, the univariate polynomial $`\sum_k\mathrm{ev}_{z'}(D_k)t^k`$ vanishes on the infinite set $`\mathbb C`$. A nonzero polynomial of degree at most $`K`$ has at most $`K`$ roots, so every $`\mathrm{ev}_{z'}(D_k)=0`$. By induction every $`D_k=0`$, so $`D=0`$. Since $`\Lambda`$ is finite, $`D=0`$. $`\square`$

**Step 1 (the Fock datum).** Put $`\Upsilon=\Upsilon_O`$ and $`A=\eta G`$. By the definition of the [Fock datum](../definitions/grh_fock_datum.md) and Claim 5,

```math
\phi_O(\eta)=I_H\bigl(v_{P^{\mathrm{harm}}_O(\eta)},\Upsilon\bigr)=I_H(v_{P_{A,\mathbb 1}},\Upsilon),
```

where $`I_H`$ is the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md).

**Step 2 (splitting off the archimedean part).** By the definition of the [theta kernel of the auxiliary pair](../definitions/grh_pair_theta_kernel.md), $`\omega`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$ of the pair $`(I_1,I_n)`$. Apply the [archimedean and finite factorization of the integrated Weil action](grh_pair_weil_integrated_all.md) with:
- $`S=I_1`$ (index set $`\{*\}`$, sign $`+1`$) and $`T=I_n`$ (signs $`1`$);
- weights $`\gamma=0`$ and $`\gamma'=-d`$, with tame parts trivial and $`\psi`$, which is legitimate by Claim 3;
- $`k=g`$, $`k'=h`$, $`v=v_{P_{A,\mathbb 1}}`$, and $`f=\Upsilon`$.

Here $`\mathrm{Hom}(S,T)=H`$ with all signs $`+1`$. This gives

```math
\omega\bigl((x,g),(y,h)\bigr)\phi_O(\eta)=I_H\bigl(\omega^\infty_{0,-d}(x,y)v_{P_{A,\mathbb 1}},\,F\bigr),\qquad F=\omega\bigl((1,g),(1,h)\bigr)\Upsilon .
```

**Step 3 (the archimedean action).** Apply the [real pair Weil action on Schur coefficient polynomials](grh_real_pair_weil_schur_coeff_poly.md) with its $`(n,n')`$ equal to $`(\{*\},n)`$. Its hypotheses hold:
- $`1< N`$, and $`\kappa(\tau,h)=0`$ for $`1< h< N`$;
- $`e_b=-d`$ and $`e=0`$, with $`e=e_b+\kappa(\tau,1)`$;
- $`e_a=0`$;
- $`x\in\prod_\tau U(1)=G_\infty(E,\varepsilon_O)`$ (as $`\varepsilon_O=+1`$) and $`y\in\prod_\tau U(n)=G_\infty(E,1_n)`$.

Its polynomial vectors are those of the all-positive model used here. With $`M_y=[\overline\rho_{\kappa,0}(y^{-1})]=[\overline\rho_{\kappa,e_O}(y^{-1})]`$ and Claim 2(iv), it gives

```math
\omega^\infty_{0,-d}(x,y)v_{P_{A,\mathbb 1}}=v_{P_{AM_y,\overline\rho_{\kappa,0}(x)\mathbb 1}}=v_{Q},\qquad Q=P_{AM_y,\mathbb 1},\quad (AM_y)_j=\sum_lA_l(M_y)_{lj}.
```

**Step 4 (theta value as a jet).** By [the jet of the theta Taylor series](grh_jet_jet_series_eq_theta.md) with $`V=H`$, scale $`a=1`$ (so $`Q(1\cdot X)=Q`$), and datum $`F`$, we get $`\theta_H(I_H(v_Q,F))=Q(\partial)(T_{H,1}F)\rvert_0`$. With Steps 2 and 3, the left side of the claim equals $`Q(\partial)(T_{H,1}F)\rvert_0`$.

**Step 5 (the Schur jet).** By the [Schur jet pairing identity](grh_dot_product_schur_jet_mul_vec.md) with its $`(n,n')`$ equal to $`(\{*\},n)`$, row $`AM_y`$, column $`\mathbb 1`$, and series $`T_{H,1}F`$ in the variables $`\Lambda=\Phi\times(n\times\{*\})`$,

```math
Q(\partial)(T_{H,1}F)\rvert_0=(AM_y)\cdot\bigl(\mathcal J_\kappa(T_{H,1}F)\mathbb 1\bigr).
```

By the definition of the [kernel form](../definitions/grh_kernel_form.md), $`\mathcal J_\kappa\bigl(T_1(\omega((1,g),(1,h))\Upsilon)\bigr)\mathbb 1=K_{\mathcal X,g}(h)=:K`$. Hence the left side equals $`\sum_j\sum_l\sum_i\eta_iG_{il}(M_y)_{lj}K_j`$.

**Step 6 (the Gram form).** By definition $`\overline\rho_{\kappa_O,e_O}(y^{-1})K=M_yK`$. By [the formula for the Gram form](grh_gram_form_apply.md), the right side equals

```math
\sum_i\overline{\overline{\eta_i}}\sum_lG_{il}(M_yK)_l=\sum_i\eta_i\sum_lG_{il}\sum_j(M_y)_{lj}K_j .
```

This is the same finite sum as in Step 5, which proves the identity. $`\blacksquare`$

## Formalization

```lean
lemma LValueData.theta_pairWeil_fockDatum η y g h :
  θ _ (X.auxPair.pairThetaKernel.ω ((x, g), y, h) (X.auxPair.fockDatum η)) = gramForm (star η)
  (conjWeylRep _ X.auxPair.detExp y⁻¹ (X.kernelForm g h)) := by
  erw [pairWeil_integrated_all, gramForm_apply, mulVec_mulVec, dotProduct_mulVec,
    dotProduct_schurJet_mulVec]
  simp [harmonicPoly_eq_schurCoeffPoly, realPairWeil_schurCoeffPoly X.isLiftWeight]
```
