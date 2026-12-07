---
type: lemma
title: "Explicit matching and the quotient integral"
status: draft
source:
  kind: note
depends_on: [grh_exchange_theorem, grh_theta_kernel_exists_clm_lift, grh_pair_theta_mod_datum_decay, grh_mod_kernel_twist, grh_real_pair_weil_poly_vector, grh_dense_range_poly_vector, grh_mem_rapid_functions, grh_pair_weil_integrated, grh_theta_integral_pair_weil, grh_pair_weil_integrated_right, grh_pair_theta_mul, grh_weighted_norm_poly_vector_ne_top, grh_is_tame_for_inv, grh_splitting_char_u1_weights, grh_is_tame_for_mul, grh_mod_kernel_bilin_apply, grh_is_partner_left_mul, grh_apply_det_eq_char_of_tame_part, grh_is_probability_measure_haar_u]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_std_space_2, grh_g, grh_modulus_2, grh_aut_char, grh_is_tame_for, grh_l_value_prod, grh_modulus_places, grh_upsilon_u1, grh_is_partner, grh_std_class_sum, grh_kf, grh_mod_kernel_i, grh_mod_kernel, grh_space_quot_measure, grh_is_rapid_datum, grh_poly_vector, grh_rank_twist, grh_real_pair_weil, grh_mod_datum, grh_pair_weil, grh_fock_pairing]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "explicit_matching"
  module: "New.Rows.Carrier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/Carrier.lean"
  lines: "112-146"
---

## Statement

Let $`E`$ be a CM number field with a [chosen CM type](../definitions/grh_cm_type_2.md), given by a complex embedding inducing each infinite place $`\tau`$, and with [Weil data](../definitions/grh_weil_data.md). Let $`n,m,a,b,p,l`$ be finite index sets and fix bijections
```math
f\colon p\oplus l\simeq b,\qquad j\colon m\oplus l\simeq n,\qquad
\sigma\colon b\oplus a\simeq n,\qquad e\colon p\oplus a\simeq m.
```
Let $`W`$ on $`n`$ and $`V'`$ on $`b`$ be [Hermitian spaces with chosen adelic frames](../definitions/grh_space_2.md). In each frame the Gram form is the identity at the finite adeles. At every infinite place the frame of $`W`$ has signs $`+1`$ and $`-1`$ on the images of $`m`$ and $`l`$ under $`j`$, respectively, and the frame of $`V'`$ has signs $`+1`$ and $`-1`$ on the images of $`p`$ and $`l`$ under $`f`$, respectively. Let $`I_a`$ denote the [standard definite space](../definitions/grh_std_space_2.md) on $`a`$, and let $`G_S`$ be the [adelic unitary group in the frame](../definitions/grh_g.md) of a space $`S`$. Assume $`d\in\mathbb N`$, $`|a|=|b|+2d`$, and $`2|l|+2\le |n|`$. For each infinite place $`\tau`$, fix a finite index set $`\iota(\tau)`$.

There exists $`C\in\mathbb R`$ such that for every [modulus](../definitions/grh_modulus_2.md) $`\mathfrak m`$, [automorphic character of the norm-one adeles](../definitions/grh_aut_char.md) $`\alpha`$, integer-valued weight $`\gamma`$, and multiplicative character $`\chi`$ of $`R=\mathcal O_E/\mathfrak m`$, if $`\alpha`$ is [tame](../definitions/grh_is_tame_for.md) for $`(\mathfrak m,\gamma,\chi)`$ and $`\gamma(\tau)=|l|-|\iota(\tau)|`$ at every $`\tau`$, then there exists $`c\in\mathbb C`$ with
```math
|c|^2=\frac{C}{L_{\mathrm{prod}}\bigl(S_{\mathfrak m},\,\alpha^{-1}\upsilon_{U(1)}^{|b|+d},\,d\bigr)}.
```
Here $`L_{\mathrm{prod}}`$ is the $`L`$-value [product](../definitions/grh_l_value_prod.md), $`S_{\mathfrak m}`$ is the [set of finite places dividing the modulus](../definitions/grh_modulus_places.md), and $`\upsilon_{U(1)}`$ is the [restriction of the splitting character to the norm-one adeles](../definitions/grh_upsilon_u1.md).

The same $`c`$ works for every family of complex $`p`$-by-$`m`$ matrices $`\eta_{\tau,k}`$, indexed by the infinite places $`\tau`$ and $`k\in\iota(\tau)`$, every pair of functions $`\Phi\colon\mathrm{Mat}_{a\times n}(R)\to\mathbb C`$ and $`\Psi\colon\mathrm{Mat}_{n\times b}(R)\to\mathbb C`$ satisfying the [partner condition](../definitions/grh_is_partner.md) for $`\sigma`$ and $`\chi^{-1}`$ over the full residue ring $`R`$, every [automorphic character of the norm-one adeles](../definitions/grh_aut_char.md) $`\beta`$, and every $`g\in G_W`$. For $`K\in\mathrm{GL}_n(R)`$, write $`A_K`$ for the rows of $`K^{-1}`$ selected by $`a`$ via $`\sigma`$ and $`B_K`$ for the columns of $`K`$ selected by $`b`$ via $`\sigma`$. The partner condition requires $`\Phi`$ and $`\Psi`$ to vanish off the sets of $`A_K`$ and $`B_K`$, respectively, and $`\Phi(A_K)=\chi^{-1}(\det K)\Psi(B_K)`$ for each $`K`$.

Write $`j_+,j_-`$ for the restrictions of $`j`$ to $`m,l`$, and $`f_+,f_-`$ for the restrictions of $`f`$ to $`p,l`$. Write $`e_p,e_a`$ for the restrictions of $`e`$ to $`p,a`$. At each $`\tau`$, let $`X_\tau`$ be an $`a`$-by-$`n`$ matrix of variables and put $`Z_\tau(i,u)=X_\tau(i,j_+(u))`$ for $`u\in m`$. Stack $`\eta_{\tau,k}`$ above $`Z_\tau`$ and order the columns by $`e`$. Thus, writing $`[\,\cdot\,]_{:,e}`$ for this column reindexing, set
```math
P_\eta=\prod_\tau\prod_{k\in\iota(\tau)}
\det\!\left(\left[\begin{matrix}\eta_{\tau,k}\\ Z_\tau\end{matrix}\right]_{:,e}\right).
```

For $`Q_\eta`$, take a matrix of variables at each $`\tau`$ with rows indexed by $`n`$ and columns by $`b`$. Let $`Y_\tau`$ be its $`m`$-by-$`p`$ positive block with rows $`j_+(m)`$ and columns $`f_+(p)`$. Let $`D_\tau`$ be its $`l`$-by-$`l`$ negative block with rows $`j_-(l)`$ and columns $`f_-(l)`$. The polynomial is
```math
Q_\eta
=\prod_\tau \det(D_\tau)^{|\iota(\tau)|+|n|-2|l|}
 \prod_\tau\prod_{k\in\iota(\tau)}\det(\eta_{\tau,k}Y_\tau).
```

With these polynomials, the identity is
```math
\begin{aligned}
c\,\mathrm{CS}_{K_f(E,a)}
 \Bigl(h\mapsto\theta^{\mathrm{mod},I}_{W,\alpha,\beta,\mathfrak m}[\Phi,P_\eta](g,h)\Bigr)
&=\int_{G_{V'}}\theta^{\mathrm{mod}}_{V',W,\alpha/\beta,\alpha,\mathfrak m}
 [\Psi,Q_\eta](x,g)\,d\mu_{V'}(x).
\end{aligned}
```
Here $`\mathrm{CS}_{K_f(E,a)}`$ is the [standard class sum](../definitions/grh_std_class_sum.md) at the [integral level](../definitions/grh_kf.md) $`K_f(E,a)`$, and $`\theta^{\mathrm{mod},I}`$ and $`\theta^{\mathrm{mod}}`$ are the [kernel specialized](../definitions/grh_mod_kernel_i.md) to $`I_a`$ and the [pair modular theta kernel](../definitions/grh_mod_kernel.md). The measure $`\mu_{V'}`$ is the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on the framed adelic group $`G_{V'}`$ used to integrate functions on the rational left quotient.

## Proof

Write $`H_S`$ for the archimedean unitary group of $`S`$. Set $`\gamma_\ast(\tau)=|l|-|\iota(\tau)|`$, and let $`\Omega_L`$ and $`\Omega_R`$ be the [real Weil actions](../definitions/grh_real_pair_weil.md) with weights $`(\gamma_\ast,0)`$ for $`(W,I_a)`$ and $`(V',W)`$, respectively. Write $`v_P`$ for the Fock vector of a polynomial $`P`$ on either pair. Let $`A`$ be the $`p`$-by-$`m`$ matrix whose row at $`i\in p`$ is row $`e_p(i)`$ of the identity matrix on $`m`$. Use the constant family $`\eta^\circ_{\tau,k}=A`$ and set $`Q_0=Q_{\eta^\circ}`$. The archimedean matching lemma gives, for each vector $`v`$ in the left Fock space, a scalar $`\kappa(v)`$ with the following property. Let $`L_u`$, for $`u\in H_W`$, be continuous complex-linear functionals on that space, and let $`M`$ be a complex-linear functional on the polynomials for $`(V',W)`$. Suppose that
```math
\begin{aligned}
L_u\bigl(\Omega_L(x,y)w\bigr)&=L_{ux}(w)
&& (u,x\in H_W,\ y\in H_{I_a},\ w\text{ in the left Fock space}),\\
\Omega_R(1,u)v_{Q_0}=v_Q&\ \Longrightarrow\ L_u(v)=M(Q)
&& (u\in H_W,\ Q\text{ a polynomial}).
\end{aligned}
```
Then for every matrix family $`\eta`$,
```math
\kappa(v)L_1(v_{P_\eta})=M(Q_\eta).
```

To see why the scalar can be chosen before $`L,M,\eta`$, take $`\lambda`$ in the continuous complex dual of the left Fock space, with $`\lambda(\Omega_L(1,y)w)=\lambda(w)`$ for every $`y\in H_{I_a}`$ and every $`w`$. For $`|z|=1`$, let $`t_z`$ act on the positive $`m`$-block by $`z^{-2}`$ on $`e_p(p)`$ and $`z^{-1}`$ on $`e_a(a)`$, and by the identity on the negative block of $`W`$. On $`I_a`$ take $`o_z=z^{-1}I_a`$ at every place. Take the normalized circle average of $`\bigl(\prod_\tau\det(o_z)^{|\iota(\tau)|}\bigr)\lambda(\Omega_L(t_z,o_z)v)`$. For a polynomial vector the [block-diagonal action formula](grh_real_pair_weil_poly_vector.md) makes the integrand a polynomial in $`z`$. Its average is its constant term, obtained by retaining just the columns $`j_+(e_a(a))`$. Indeed, the weighted action multiplies every variable outside these columns by $`z`$ and fixes the variables in them. For $`v=v_P`$, write $`\widetilde P(B)`$ for the restriction of $`P`$ obtained by setting the discarded columns to zero, where $`B_\tau`$ is the surviving square block at $`\tau`$. Put $`q_\tau=|\iota(\tau)|`$. The circle average is $`\lambda(v_{\widetilde P})`$. Average $`v_{\widetilde P}`$ under $`\Omega_L(1,y)`$ over $`H_{I_a}`$ with normalized Haar measure. The action preserves the finite-dimensional space of polynomials in the blocks $`B_\tau`$ of degree at most $`\deg \widetilde P`$, so the average is a polynomial vector $`v_F`$. Invariance of $`\lambda`$ gives $`\lambda(v_F)=\lambda(v_{\widetilde P})`$. For $`y\in U(|a|)`$ acting at $`\tau`$ alone, the block-diagonal action substitutes $`y^{\mathsf T}B_\tau`$ and contributes $`\det(y)^{\gamma_\ast(\tau)-|l|}=\det(y)^{-q_\tau}`$. Thus invariance of $`v_F`$ gives
```math
F(\ldots,y^{\mathsf T}B_\tau,\ldots)=\det(y)^{q_\tau}F(\ldots,B_\tau,\ldots).
```
Both sides are polynomial in the entries of $`y`$, so Zariski density of the unitary group extends the identity to every complex square matrix $`y`$. Starting with identity blocks and taking $`y=B_\tau^{\mathsf T}`$ at each place gives $`F(B)=F(I,\ldots,I)D(B)`$, where $`D(B)=\prod_\tau\det(B_\tau)^{q_\tau}`$. For $`\eta^\circ`$ each stacked matrix has top row of blocks $`(I,0)`$ and bottom-right block $`B_\tau`$, so $`D=P_{\eta^\circ}`$. Hence the circle average is $`F(I,\ldots,I)\lambda(v_{P_{\eta^\circ}})`$ for every invariant $`\lambda`$. The bilinear [Fock pairing](../definitions/grh_fock_pairing.md) is $`\langle P,Q\rangle=(P(\partial)Q)(0)`$. Fix a place $`\tau`$ and let $`y\in U(|a|)`$ act only on $`B_\tau`$. Writing $`yB`$ for the tuple with $`B_\tau`$ replaced by $`yB_\tau`$, the chain rule gives $`\langle \widetilde P(y^{\mathsf T}B),D(B)\rangle=\langle \widetilde P(B),D(yB)\rangle`$. Since $`D(yB)=\det(y)^{q_\tau}D(B)`$, the twist $`\det(y)^{-q_\tau}`$ cancels this factor. Applying this identity at every place and averaging gives $`\langle \widetilde P,D\rangle=\langle F,D\rangle=F(I,\ldots,I)\langle D,D\rangle`$. Together with $`\lambda(v_{\widetilde P})=\lambda(v_F)=F(I,\ldots,I)\lambda(v_D)`$, this gives $`\langle \widetilde P,D\rangle\lambda(v_D)=\langle D,D\rangle\lambda(v_{\widetilde P})`$. Since $`D`$ has real coefficients and $`D(I,\ldots,I)=1`$, its self-pairing is positive, giving the common scalar $`\kappa(v_P)=\langle \widetilde P,D\rangle/\langle D,D\rangle`$. The multiples of $`\lambda\mapsto\lambda(v_{P_{\eta^\circ}})`$ form a closed subspace for pointwise convergence. The average is continuous in $`v`$ for each $`\lambda`$, so [density of polynomial vectors](grh_dense_range_poly_vector.md) extends the assertion to every $`v`$.

To pass from unitary translates to arbitrary $`\eta_{\tau,k}`$, we use the determinant polarization identity in the [Fock pairing](../definitions/grh_fock_pairing.md). Let $`N`$ and $`r_0`$ be finite index sets, let $`r\colon r_0\to N`$ be a map, let $`S`$ be a commutative complex algebra, let $`\mathcal M\colon S\to\mathbb C`$ be a complex-linear functional, and let $`(\widetilde Y_\tau)_\tau`$ be a family of $`N\times r_0`$ matrices over $`S`$. Let $`q`$ be a polynomial in fresh generic $`N\times r_0`$ matrix variables $`(U_\tau)_\tau`$ and let $`K`$ be a polynomial in fresh generic $`N\times N`$ matrix variables $`(W_\tau)_\tau`$. If $`\mathcal M(q(u^{\mathsf T}\widetilde Y))=K(u)`$ for every tuple $`u=(u_\tau)_\tau\in\prod_\tau U(N)`$ of unitary $`N\times N`$ matrices, then for every family of complex $`r_0\times N`$ matrices $`\eta_{\tau,k}`$ ($`k\in\iota(\tau)`$),
```math
\Bigl\langle q,\;\prod_\tau\det\bigl((U_\tau)_{r(\cdot),\cdot}\bigr)^{q_\tau}\Bigr\rangle\cdot\mathcal M\!\left(\prod_\tau\prod_{k\in\iota(\tau)}\det(\eta_{\tau,k}\widetilde Y_\tau)\right)=\Bigl\langle K,\;\prod_\tau\prod_{k\in\iota(\tau)}\det\bigl(\eta_{\tau,k}(W_\tau)_{\cdot,r(\cdot)}\bigr)\Bigr\rangle,
```
where $`(U_\tau)_{r(\cdot),\cdot}`$ is the $`r_0\times r_0`$ submatrix selecting rows via $`r`$ and $`(W_\tau)_{\cdot,r(\cdot)}`$ is the $`N\times r_0`$ submatrix selecting columns via $`r`$.

To form a single linear functional on a common commutative complex algebra, let $`S_1=\mathrm{Map}\bigl(\prod_\tau\mathrm{Mat}_{a\times m}(\mathbb C),\,\mathbb C\bigr)`$ be the commutative algebra of complex-valued functions of a tuple $`z=(z_\tau)_\tau`$ of $`a\times m`$ complex matrices, and let $`S_2`$ be the commutative algebra of complex polynomials in the matrix variables for $`(V',W)`$. Set $`S=S_1\times S_2`$. For each place $`\tau`$ and each $`a\times m`$ complex matrix $`z_\tau`$, the complementary-minor identity applied to $`e^{-1}\colon m\simeq p\oplus a`$ and $`z_\tau^{\mathsf T}`$ produces a complex $`m\times p`$ matrix $`M_\tau(z_\tau)`$ and a scalar $`c_\tau(z_\tau)\in\mathbb C`$, depending only on $`z_\tau`$, such that for every complex $`p\times m`$ matrix $`B`$,
```math
\det\!\left(\left[\begin{matrix}B\\ z_\tau\end{matrix}\right]_{:,e}\right)=c_\tau(z_\tau)\det\bigl(BM_\tau(z_\tau)\bigr).
```
Define the $`m\times p`$ matrix $`\widetilde Y_\tau`$ over $`S`$ entrywise by $`(\widetilde Y_\tau)_{i,s}=\bigl(z\mapsto(M_\tau(z_\tau))_{i,s},\,(Y_\tau)_{i,s}\bigr)`$, where $`Y_\tau`$ is the $`m\times p`$ positive block of variables in $`S_2`$. Polynomial evaluation $`\mathrm{ev}\colon\mathbb C[Z]\to S_1`$ on polynomials in the $`a\times m`$ positive-block variables $`(Z_\tau)_\tau`$ is injective (since $`\mathbb C`$ is infinite), so it admits a complex-linear left inverse $`\mathrm{ev}_L^{-1}\colon S_1\to\mathbb C[Z]`$. Write $`\iota_{\mathrm{pos}}\colon\mathbb C[Z]\to\mathbb C[X]`$ for the variable-renaming map embedding $`Z_\tau`$ into the positive columns $`j_+(m)`$ of the $`a\times n`$ variables $`X_\tau`$. Put $`c_0(z)=\prod_\tau c_\tau(z_\tau)^{q_\tau}\in S_1`$ and $`d_0=\prod_\tau\det(D_\tau)^{q_\tau+|n|-2|l|}\in S_2`$, and define the complex-linear functional $`\mathcal M\colon S\to\mathbb C`$ by multiplying $`(f_1,f_2)\in S`$ by $`(c_0,d_0)`$ and setting
```math
\mathcal M(f_1,f_2)=\kappa(v)\,L_1\!\left(v_{\,\iota_{\mathrm{pos}}(\mathrm{ev}_L^{-1}(c_0 f_1))}\right)-M(d_0 f_2).
```
For every matrix family $`\eta`$, write $`\Delta_\eta=\prod_\tau\prod_{k\in\iota(\tau)}\det(\eta_{\tau,k}\widetilde Y_\tau)\in S`$. By the complementary-minor identity, multiplying the first component of $`\Delta_\eta`$ by $`c_0`$ yields $`\mathrm{ev}(P_\eta^{\mathrm{pos}})`$, where $`P_\eta^{\mathrm{pos}}\in\mathbb C[Z]`$ is $`P_\eta`$ before renaming into $`X`$; applying $`\mathrm{ev}_L^{-1}`$ and $`\iota_{\mathrm{pos}}`$ recovers $`P_\eta`$. Multiplying the second component of $`\Delta_\eta`$ by $`d_0`$ yields $`Q_\eta`$. Hence $`\mathcal M(\Delta_\eta)=\kappa(v)\,L_1(v_{P_\eta})-M(Q_\eta)`$ for every $`\eta`$.

Now specialize polarization to $`N=m`$, $`r_0=p`$, $`r=e_p\colon p\hookrightarrow m`$, $`K=0`$, and the reference minor product $`q_0(U)=\prod_\tau\det\bigl((U_\tau)_{e_p(\cdot),\cdot}\bigr)^{q_\tau}`$ in fresh generic $`m\times p`$ matrix variables $`(U_\tau)_\tau`$ (distinct from the $`a\times n`$ matrices $`X_\tau`$ in the statement). For any tuple $`k=(k_\tau)_\tau\in\prod_\tau U(m)`$, since row $`i\in p`$ of $`A`$ is row $`e_p(i)`$ of $`I_m`$, we have $`(k_\tau^{\mathsf T}\widetilde Y_\tau)_{e_p(\cdot),\cdot}=Ak_\tau^{\mathsf T}\widetilde Y_\tau`$, so $`q_0(k^{\mathsf T}\widetilde Y)=\Delta_{\eta^k}`$ for $`\eta^k_{\tau,i}=Ak_\tau^{\mathsf T}`$. Let $`\widehat k\in H_W`$ act by $`k_\tau`$ on the positive $`m`$-block and by the identity on the negative $`l`$-block. By the stacked-determinant transformation law at $`(\widehat k^{-1},1)`$, $`\Omega_L(\widehat k^{-1},1)v_{P_{\eta^k}}=\bigl(\prod_\tau\det(k_\tau)^{q_\tau}\bigr)v_{P_{\eta^\circ}}`$, so equivariance $`L_{\widehat k}(\Omega_L(\widehat k^{-1},1)w)=L_1(w)`$ gives $`L_1(v_{P_{\eta^k}})=\bigl(\prod_\tau\det(k_\tau)^{q_\tau}\bigr)L_{\widehat k}(v_{P_{\eta^\circ}})`$. Applying the circle-average identity for $`\kappa(v)`$ to the $`H_{I_a}`$-invariant continuous functional $`\lambda_k(w)=\bigl(\prod_\tau\det(k_\tau)^{q_\tau}\bigr)L_{\widehat k}(w)`$ expresses $`\kappa(v)\,L_1(v_{P_{\eta^k}})`$ as the normalized circle average over $`|z|=1`$ of $`\bigl(\prod_\tau\det(k_\tau)^{q_\tau}\det(o_z)^{q_\tau}\bigr)L_{\widehat k t_z}(v)`$. On $`(V',W)`$, the block-diagonal action formula at $`(1,\widehat k t_z)`$ fixes $`D_\tau`$, sends $`AY_\tau\mapsto z^{-2}Ak_\tau^{\mathsf T}Y_\tau`$ (contributing $`z^{-2|p|q_\tau}`$ from the $`p\times p`$ determinants), and supplies the scalar factor $`\prod_\tau\det(k_\tau t_z)^{\gamma_\ast(\tau)-|l|}=\prod_\tau\det(k_\tau)^{-q_\tau}z^{(2|p|+|a|)q_\tau}`$. Since $`\det(o_z)=z^{-|a|}`$, we get $`\Omega_R(1,\widehat k t_z)v_{Q_0}=\bigl(\prod_\tau\det(k_\tau)^{-q_\tau}\det(o_z)^{-q_\tau}\bigr)v_{Q_{\eta^k}}`$. The comparison hypothesis at $`\widehat k t_z`$ therefore makes the integrand constant and equal to $`M(Q_{\eta^k})`$, so its circle average is $`M(Q_{\eta^k})`$. Thus $`\mathcal M(q_0(k^{\mathsf T}\widetilde Y))=\mathcal M(\Delta_{\eta^k})=\kappa(v)\,L_1(v_{P_{\eta^k}})-M(Q_{\eta^k})=0`$ for every $`k\in\prod_\tau U(m)`$. Determinant polarization now gives $`\langle q_0,q_0\rangle\cdot\mathcal M(\Delta_\eta)=0`$ for every $`\eta`$. Since $`q_0`$ has real coefficients and evaluates to $`1`$ when each $`(U_\tau)_{e_p(\cdot),\cdot}=I_p`$, its Fock self-pairing $`\langle q_0,q_0\rangle`$ is strictly positive. Cancelling $`\langle q_0,q_0\rangle`$ yields $`\mathcal M(\Delta_\eta)=0`$, that is, $`\kappa(v)\,L_1(v_{P_\eta})=M(Q_\eta)`$ for every $`\eta`$. This construction fixes $`Q_0`$ and permits one choice of $`v\mapsto\kappa(v)`$ using only the archimedean data and the index sets.

Apply the [exchange theorem](../assets/grh_exchange_theorem.md) to $`(W,I_a,V')`$ with the [rapid archimedean datum](../definitions/grh_is_rapid_datum.md) given by the [Fock vector](../definitions/grh_poly_vector.md) of $`Q_0`$, whose [weighted norms are finite](grh_weighted_norm_poly_vector_ne_top.md) because $`Q_0`$ is a polynomial in finitely many variables. The negative-sign counts are $`|l|,0,|l|`$, respectively, and $`\sigma`$ gives $`|n|=|a|+|b|=2(|b|+d)`$. Fix $`\mu(\tau)=|n|/2-\gamma_\ast(\tau)`$. The exchange weight bound follows from $`2\mu(\tau)+2|l|=|n|+2|\iota(\tau)|\ge |n|`$. Thus exchange gives a real constant $`C_0`$ and a rapid vector $`v_0`$ before the tame data are chosen. Now take tame data as in the statement. By [tameness under inversion](grh_is_tame_for_inv.md), $`\alpha^{-1}`$ has weight $`-\gamma_\ast`$ and residue character $`\chi^{-1}`$. The power $`\upsilon_{U(1)}^{|b|+d}`$ has weight $`|b|+d=|n|/2`$ and trivial tame part by [the splitting-character weight formula, part 3](grh_splitting_char_u1_weights.md). Hence [multiplication by this character](grh_is_tame_for_mul.md) gives $`\nu=\alpha^{-1}\upsilon_{U(1)}^{|b|+d}`$ tame with weight $`\mu`$ and residue character $`\chi^{-1}`$. For each such choice exchange gives a nonzero scalar $`c_0`$ with $`|c_0|^2=C_0 L_{\mathrm{prod}}(S_{\mathfrak m},\nu,d)`$. The exchange identity sends the theta integral with datum $`v_0`$ and finite function $`\Phi`$ on $`(W,I_a)`$ to $`c_0`$ times the integral with the Fock vector of $`Q_0`$ and finite function $`\Psi`$ on $`(V',W)`$. The [rank twist](../definitions/grh_rank_twist.md) of $`\nu^{-1}`$ is $`\alpha`$, so the characters in these two kernels are $`(\alpha,1)`$ and $`(\alpha,\alpha)`$, respectively.

Fix the partner data and $`g\in G_W`$. For each framed Hermitian space $`T`$ and $`u\in H_T`$, put $`\widehat u=(u,1)\in G_T`$. Write $`D_\Phi(w)`$ and $`D_\Psi(w)`$ for the [modulus data](../definitions/grh_mod_datum.md) obtained by integrating the archimedean vector $`w`$ against the fixed finite datum on the respective pair. Let $`I(D)(h)`$ denote the $`(W,I_a)`$ theta integral with characters $`(\alpha,1)`$ and datum $`D`$, evaluated at $`h\in G_W`$. Set $`L_u(w)=I(D_\Phi(w))(g\widehat u)`$. The constant automorphic function $`1`$ on $`I_a`$ is [rapidly decreasing](grh_mem_rapid_functions.md) since all its signs are positive. The [continuous linear dependence of the theta lift on its datum](../assets/grh_theta_kernel_exists_clm_lift.md) for the swapped pair, composed with the continuous linear map $`w\mapsto D_\Phi(w)`$, therefore makes each $`L_u`$ continuous and complex-linear. Tameness gives $`\alpha`$ weight $`\gamma=\gamma_\ast`$, and the trivial character has weight zero. Write $`\omega_{\xi_1,\xi_2}`$ for the [adelic pair Weil action](../definitions/grh_pair_weil.md) with characters $`(\xi_1,\xi_2)`$ on the modulus datum for the pair in question. By the [archimedean action on integrated vectors](grh_pair_weil_integrated.md), $`D_\Phi(\Omega_L(x,y)w)=\omega_{\alpha,1}(\widehat x,\widehat y)D_\Phi(w)`$. Hence [right translation of the theta integral](grh_theta_integral_pair_weil.md) gives
```math
L_u(\Omega_L(x,y)w)=I(D_\Phi(w))(g\widehat u\,\widehat x)=L_{ux}(w).
```
Define $`M(Q)`$ to be $`c_0`$ times the integral of the $`(\alpha,\alpha)`$ kernel with $`\Psi`$ and $`Q`$ over $`G_{V'}`$, evaluated at $`g`$. If $`\Psi(Y)\ne 0`$, then $`Y=B_K`$ for some $`K\in\mathrm{GL}_n(R)`$. The rows of $`K^{-1}`$ selected by $`b`$ multiply $`B_K`$ to the identity, so $`Y`$ has a left inverse. Tameness supplies nonempty $`S_{\mathfrak m}`$, and [rapid decay for modular data](../assets/grh_pair_theta_mod_datum_decay.md) applies to each $`v_Q`$ by finiteness of its weighted norms. The resulting kernel is continuous and rapidly decreasing in the first variable, hence integrable there. [Bilinearity of the modular kernel](grh_mod_kernel_bilin_apply.md) and linearity of integration therefore give the required polynomial functional.

For the comparison, take $`u\in H_W`$ and a polynomial $`Q`$ such that $`\Omega_R(1,u)v_{Q_0}=v_Q`$. Since $`\alpha`$ has weight $`\gamma_\ast`$, [equivariance for the right archimedean factor](grh_pair_weil_integrated_right.md) gives $`\omega_{\alpha,\alpha}(1,\widehat u)D_\Psi(v_{Q_0})=D_\Psi(v_Q)`$. The action $`\Omega_R(1,u)`$ includes the scalar $`\prod_\tau(\det u_\tau)^{\gamma_\ast(\tau)}=\alpha(\det\widehat u)`$, so that scalar is already included in $`v_Q`$. Write $`\theta[D](h,g)`$ for the $`(V',W)`$ kernel with characters $`(\alpha,\alpha)`$. Apply exchange at $`g\widehat u`$ with the given partners, then use [right translation of the theta kernel](grh_pair_theta_mul.md) at $`(h,g)(1,\widehat u)`$ to obtain
```math
L_u(v_0)
=c_0\int_{G_{V'}}\theta[D_\Psi(v_{Q_0})](h,g\widehat u)\,d\mu_{V'}(h)
=c_0\int_{G_{V'}}\theta[D_\Psi(v_Q)](h,g)\,d\mu_{V'}(h)
=M(Q).
```
Both functional identities now hold at $`v=v_0`$. Thus $`\kappa(v_0)L_1(v_{P_\eta})=M(Q_\eta)`$ for all $`\eta`$. In particular, $`\kappa(v_0)`$ was fixed before the tame data, and $`c_0`$ was fixed before the partners, $`\eta`$, $`\beta`$ and $`g`$.

For the $`(W,I_a)`$ integral, rational invariance is the theta kernel's invariance in the $`I_a`$ variable. For every $`y\in H_{I_a}`$ the stacked-determinant transformation law gives $`\Omega_L(1,y)v_{P_\eta}=v_{P_\eta}`$, since the positive-block transformation is the identity and its determinant is $`1`$. Moving this action onto the modulus datum shows that the kernel is constant in the archimedean $`I_a`$ variable. At the finite places, right translation by $`k_f\in K_f(E,a)`$ changes the datum at a residue matrix $`X`$ to $`\alpha(\det k_f)\Phi(\overline{k_f}^{-1}X)`$, where $`\overline{k_f}`$ is its reduction modulo $`\mathfrak m`$. Since the tame characters of $`\alpha`$ are trivial away from $`\mathfrak m`$ and their product character is $`\chi`$, the [tame determinant formula](grh_apply_det_eq_char_of_tame_part.md) at rank $`|a|`$ gives $`\alpha(\det k_f)=\chi(\det\overline{k_f})`$, and [partner equivariance](grh_is_partner_left_mul.md) for $`\chi^{-1}`$ at $`\overline{k_f}^{-1}\in\mathrm{GL}_a(R)`$ makes the changed datum equal to $`\Phi(X)`$. Thus the finite kernel is right invariant at level $`K_f(E,a)`$. The archimedean average of this continuous kernel is its value at the identity because the archimedean measure on the definite group $`H_{I_a}`$ is a product of [Cayley-chart measures of total mass one](grh_is_probability_measure_haar_u.md). The quotient-integral formula for a definite space now gives the standard class sum, with level index $`[K_f(E,a):K_f(E,a)]=1`$.

Set $`C=|\kappa(v_0)|^2/C_0`$ and $`c=\kappa(v_0)/c_0`$. The squared norm of $`c_0`$ gives the claimed squared norm of $`c`$, and the matching equality after division by $`c_0`$ gives the formula for $`\beta=1`$. Finally, [twisting the modular kernels](../assets/grh_mod_kernel_twist.md) multiplies both sides by $`\beta(\det g)^{-1}`$. On the left this changes the second character from $`1`$ to $`\beta`$, and on the right it changes the first character from $`\alpha`$ to $`\alpha/\beta`$.

## Formalization

- [Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/Carrier.lean#L112-L146)
- [Archimedean matching lemma](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/RealMatching.lean#L61-L113)
- [Stacked-determinant transformation law](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/RealMatching.lean#L52-L56)
- [Determinant polarization identity](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L106-L130)
- [Complementary-minor identity](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L304-L313)

```lean
lemma explicit_matching {E} [Field E] [CMType E] [WeilData E] {n m a b p l} [Fintype n] [Fintype m]
  [Fintype a] [Fintype b] [Fintype p] [Fintype l] {s} (W : Space E n s) (f : p ⊕ l ≃ b) (V' : Space
  E _ (blockSigns f)) σ e (j : m ⊕ l ≃ n) (hj : s = blockSigns j) {d} (hd : card a = card b + 2 * d)
  (hn : 2 * card l + 2 ≤ card n) ι [∀ τ, Fintype (ι τ)] : ∃ C, ∀ {𝔪 α γ χ}, IsTameFor 𝔪 α γ χ →
  (∀ τ, γ τ = card l - card (ι τ)) → ∃ c, ‖c‖ ^ 2 = C / lValueProd 𝔪.places
  (α⁻¹ * upsilonU1 ^ (card b + d)) d ∧ ∀ η {Φ Ψ}, IsPartner ⊤ σ χ⁻¹ Φ Ψ → ∀ β g, c * stdClassSum
  (Kf E a) (modKernelI W α β 𝔪 Φ (renameRowsCols id (j ∘ .inl) (stackedDetProd e η)) g ·) = ∫ x,
  modKernel V' W (α / β) α 𝔪 Ψ (matchedPoly (ι := ι) f j η) x g ∂V'.quotMeasure := by
  subst_vars
  choose Q₀ κ hκ using real_matching f j e (ι := ι) rfl; have := card_congr σ ▸ card_sum
  apply (exchange_theorem W _ V' σ _ hd _ _ (weightedNorm_polyVector_ne_top · Q₀)).elim
  rintro C ⟨x, -, H⟩; constructor
  intro 𝔪 α _ χ hα@⟨o, _, _, _⟩ hγ; cases funext hγ
  choose c _ q hc using H 𝔪 _ _ (hα.inv.mul (hasWeight_upsilonU1_pow _))
  use κ x / c, by rw [norm_div, div_pow, q, div_div], fun η Φ Ψ hP β g ↦ ?_
  obtain ⟨⟨L, hL⟩, hv⟩ := (pairThetaKer W (stdSpace E a) α 1).swap.exists_clm_lift
    (isAutomorphic_const _ 1).mem_rapidFunctions, realPairWeil_stackedDetProd j e rfl η 1
  simp [rankTwist, Space.lift, ↓mul_inv,
    (by omega : card n / 2 = card b + d), -Prod.forall] at hc hL hv
  change ∀ f g, thetaIntegral .. = _ at hL; specialize hκ x
    ((L · ∘L .flip (integrated _) _) ∘ (g * ⟨·, 1⟩)) (c • ⟨⟨(∫ x, modKernelBilin V' W α α 𝔪 x g
    Ψ · ∂V'.quotMeasure), by simp [integral_add, map_add, (isRapid_modKernel V' W α α
    o (hP.2 · · |>.elim (by grind [invFirstRows_mul_firstCols σ ·])) _ g).integrable
    (by fun_prop [modKernel])]⟩, by simp⟩) (by simp [← hL, ← pairWeil_integrated _ _ α 1,
    thetaIntegral_pairWeil, mul_assoc]) (fun x Q h ↦ (hL .. ▸ hc _ _ hP _).trans
    (by simp [modKernel, modDatum, ← h, ← pairWeil_integrated_right α α, ← pairTheta_mul])) η
  erw [← hL, thetaIntegral, integral_quotMeasure_eq_classSum (f :=
    modKernelI W α 1 𝔪 Φ _ g) (pairThetaKer ..).swap.theta_rat_mul
    (fun _ ↦ integral_eq_const (.of_forall fun x ↦ ?_)) (Kf ..) ?_] at hκ
  rw [division_def α, ← one_mul β, ← mul_one α]
  simpa [↓modKernel_twist, ← mul_classSum, field] using hκ
  intro k m _; rw [modKernelI, modKernel_mul_Kf_right (k := ⟨k, m⟩), hα.apply_det]; congr with
  simpa [χ.inv_apply, Ring.inverse_inverse] using hP.left_mul (inv_mem (by simp [mem_intGL]))
  rw [modKernelI, modKernel, modDatum, ← hv x, ← pairWeil_integrated_right α, ← pairTheta_mul]
  repeat simp [negCount] <;> lia
```
