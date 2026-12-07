---
type: lemma
title: "Orbital integral formula for K-type multiplicities"
status: draft
source:
  kind: note
depends_on: [grh_is_unitary_rep_right_regular_l2, grh_is_k_highest_ds_generator, grh_filtration_mono, grh_e_mem_filtration, grh_weight_minors_unitary_inv, grh_fderiv_eq_on_block_diag_alg, grh_fderiv_eq_of_borel_equivariant, grh_mem_orthogonal_filtration_of_casimir_k, grh_ds_coeff_inv, grh_integral_conj_weight_minors_mul_ds_coeff, grh_ds_coeff_schur_orthogonality, grh_k_type_norm_sq_pos, grh_gap_to_l2_spec, grh_gap_finite_filtration, grh_gap_is_unitary_casimir_ge_ds_action, grh_gap_casimir_k_eq_smul, grh_gap_coeff_map_eq_zero, grh_gap_integral_conj_weight_minors_smul, grh_gap_has_large_gap_mem_lp, grh_ds_coeff_one, grh_is_haar_measure_haar_u, grh_measure_preserving_haar_u, grh_integrable_of_compact_space]
uses_definitions: [grh_has_large_gap, grh_ds_coeff, grh_k_type_char, grh_haar_k, grh_formal_degree, grh_lowest_k_type, grh_root_cone, grh_casimir_k_value, grh_ds_action, grh_ds_generator, grh_weight_minors, grh_haar_u, grh_filtration, grh_is_unitary_casimir_ge, grh_is_k_dominant, grh_max_compact_u, grh_u_sign, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Orbital.exists_kType_multiplicity"
  module: "Lib.DiscreteSeries.Character.KTypeMultiplicity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/KTypeMultiplicity.lean"
  lines: "128-183"
  statement_hash: "821f9dcd3bf6"
  proof_hash: "275fc2e745bd"
---

## Statement

Let $`I`$ be a finite nonempty index set of cardinality $`N`$, let $`\varepsilon:I\to\{1,-1\}`$ and $`\nu:I\to\mathbb Z`$, let $`A\in\mathbb N`$, and let $`l:I\to\mathbb Z`$. Assume that $`l`$ is injective, that $`l_i+N-1`$ is even for every $`i\in I`$, and that

```math
|l_i-l_j|\ge 2(500N^3+A)\qquad\text{whenever }\varepsilon_i\ne\varepsilon_j.
```

Assume also that $`\nu`$ is $`K`$-dominant for the order $`-l`$, meaning that $`\nu_j\le\nu_i`$ whenever $`\varepsilon_i=\varepsilon_j`$ and $`l_j< l_i`$.

Put $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, the diagonal sign matrix, $`U(J_\varepsilon)=\{g\in\mathrm{GL}_I(\mathbb C):g^*J_\varepsilon g=J_\varepsilon\}`$, and $`K_\varepsilon=\{k\in U(J_\varepsilon):k^*k=1\}`$, the maximal compact subgroup. Use the fixed [Cayley-chart measure](../definitions/grh_haar_u.md) $`dg=d\mu_{J_\varepsilon}`$ on $`U(J_\varepsilon)`$ and Haar probability measure $`dk`$ on $`K_\varepsilon`$. Write $`2\rho=\sum_{l_i>l_j}(e_i-e_j)`$, where the $`e_i`$ are the coordinate vectors, and let $`2\rho_c`$ be the same sum restricted to $`\varepsilon_i=\varepsilon_j`$. Set $`\eta=(l+2\rho)/2`$ and $`\Lambda=\eta-2\rho_c`$, the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$. Define

```math
C_l=\left\{\beta\in\mathbb Z^I:\ \sum_{i\in I}o_i\beta_i\le 0\ \text{for every }o\in\mathbb Z^I\text{ such that }l_j< l_i\Rightarrow o_i< o_j\text{ for all }i,j\in I\right\}.
```

For an integral weight $`w`$ and an invertible matrix $`B`$, let $`m_w(B)`$ be the product over $`t\in\mathbb Z`$ of the principal minor on $`\{i:w_i\ge t\}`$, with each factor for $`t\le 0`$ divided by $`\det B`$. The empty principal minor is $`1`$, and all but finitely many factors are $`1`$. Put $`c_w=\int_{K_\varepsilon}|m_w(k)|^2\,dk`$ and $`\chi_\nu(k)=c_\nu^{-1}\int_{K_\varepsilon} m_\nu(y^{-1}ky)\,dy`$, where $`dy`$ on $`K_\varepsilon`$ is the same Haar probability measure as $`dk`$. For $`g\in U(J_\varepsilon)`$, let $`a(g)`$ be the matrix obtained from $`g`$ by retaining the entries with $`\varepsilon_i=\varepsilon_j`$ and setting the others to zero. Put $`\lambda=l/2`$. The [coefficient](../definitions/grh_ds_coeff.md) $`\psi_\lambda`$ on $`U(J_\varepsilon)`$ and its [formal degree](../definitions/grh_formal_degree.md) $`\deg_\lambda`$ are

```math
\psi_\lambda(g)=\frac{1}{c_\Lambda}\int_{K_\varepsilon}\frac{m_\Lambda(a(g)k)\,\overline{m_\Lambda(k)}}{m_{-\eta}(k^*a(g)^{-1}gk)}\,dk,
\qquad \deg_\lambda=\left(\int_{U(J_\varepsilon)}|\psi_\lambda(g)|^2\,dg\right)^{-1}.
```

Scalar reciprocals, division and Bochner integrals use items 1, 2 and 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). For $`g\in U(J_\varepsilon)`$, define

```math
Q(g)=\int_{K_\varepsilon}\psi_\lambda(g^{-1}kg)\,\overline{\chi_\nu(k)}\,dk.
```

Then $`Q`$ is integrable with respect to $`dg`$, and there exists $`m\in\mathbb N`$ such that, with $`\deg_\lambda`$ and $`m`$ viewed in $`\mathbb C`$ for the integral identity,

```math
\deg_\lambda\int_{U(J_\varepsilon)} Q(g)\,dg=m,\qquad (\nu=\Lambda\Rightarrow m=1),\qquad (m\ne0\Rightarrow \nu-\Lambda\in C_l).
```

## Proof

For each $`i`$, $`2\rho_i`$ is the number of entries $`l_j`$ below $`l_i`$ minus the number above it. The counts sum to $`N-1`$ by injectivity. Thus $`l_i+2\rho_i`$ is even, and $`(l_i+2\rho_i)/2`$ is exactly the value of the integer division in the shifted parameter $`\lambda+\rho`$. To see that $`a(g)`$ is invertible, write $`g`$ in sign blocks with diagonal blocks $`a_+,a_-`$ and off-diagonal blocks $`B,C`$, with $`B`$ in the upper-right block. The equation $`g^*J_\varepsilon g=J_\varepsilon`$ gives $`a_+^*a_+=1+C^*C`$ and $`a_-^*a_-=1+B^*B`$. Each nonempty diagonal block is therefore invertible. The matrices at which the weight minors are evaluated in the formula for $`\psi_\lambda`$ are consequently invertible. The [positivity of the squared](grh_k_type_norm_sq_pos.md) $`K`$-type norm gives $`c_w>0`$ for every integral weight $`w`$.

Let $`D`$ be the module of smooth functions generated by $`v_0=\psi_\lambda`$ under the [complexified right derivatives](../definitions/grh_ds_action.md) $`dR`$. Write $`E_{ab}=dR(e_{ab})`$, with $`e_{ab}`$ the matrix unit. Let $`\mathcal H=L^2(U(J_\varepsilon),dg)`$, let $`\pi`$ be its right regular representation, and let $`\iota:D\to\mathcal H`$ be the map sending $`y`$ to $`\sqrt{\deg_\lambda}`$ times its $`L^2`$ class. Equip $`D`$ with the inner product induced by $`\iota`$, conjugate-linear in the first argument. By the [unitarity of the right regular representation](grh_is_unitary_rep_right_regular_l2.md), $`\pi`$ is strongly continuous and unitary. [The first two parts of the specification](grh_gap_to_l2_spec.md) of $`\iota`$ identify $`dR`$ as the derived action of $`\pi`$ along $`\iota`$ and give the evaluation identity

```math
\langle\iota v_0,\pi(g)\iota y\rangle_{\mathcal H}=y(g)\qquad(y\in D,\ g\in U(J_\varepsilon)).
```

The last part of the same specification, with the group argument equal to $`1`$ and both vectors equal to $`y`$, gives

```math
\|\iota y\|^2=\deg_\lambda\int_{U(J_\varepsilon)}|y(g)|^2\,dg.
```

For $`t\in\mathbb N`$, let $`(W_t)_{t\in\mathbb N}`$ be the [filtration](../definitions/grh_filtration.md) associated with $`(dR,\varepsilon,v_0)`$. The space $`W_0`$ is the least subspace containing $`v_0`$ and stable under the $`E_{ab}`$ with $`\varepsilon_a=\varepsilon_b`$. Each successive space adds the images of the preceding space under all $`E_{ab}`$. The filtration is increasing, and each $`W_t`$ is stable under the same-sign operators by the [invariance of the filtration under same-sign matrix units](grh_e_mem_filtration.md). The generator $`v_0`$ is $`K`$-highest of weight $`\Lambda`$ by the [highest-weight property of the discrete-series generator](grh_is_k_highest_ds_generator.md). Applying [the finite-dimensionality of the filtration](grh_gap_finite_filtration.md) of a $`K`$-highest vector, with the [unitarity and Casimir inequality](../definitions/grh_is_unitary_casimir_ge.md) [satisfied](grh_gap_is_unitary_casimir_ge_ds_action.md) by $`dR`$ for a large-gap parameter, shows that every $`W_t`$ is finite-dimensional.

Write $`\mathrm{cas}_{\mathfrak k,l}(w)`$ for the [compact Casimir value](../definitions/grh_casimir_k_value.md) of $`w`$. Choose $`s\in\mathbb N`$ with $`s\ge\mathrm{cas}_{\mathfrak k,l}(\nu)-\mathrm{cas}_{\mathfrak k,l}(\Lambda)`$ and let $`V\subseteq W_s`$ be the subspace of $`K`$-highest vectors of weight $`\nu`$. Its defining equations are $`E_{aa}z=\nu_a z`$ for all $`a`$ and $`E_{ab}z=0`$ whenever $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$. Choose an orthonormal basis $`b_1,\ldots,b_m`$ of $`V`$, where $`m=\dim_{\mathbb C}V`$, and define $`F(x)=\sum_{r=1}^m|b_r(x)|^2`$. For $`m=0`$ this is the empty sum.

Fix $`x\in U(J_\varepsilon)`$. Define linear functionals on $`\mathcal H`$ by

```math
T(w)=\langle\iota v_0,\pi(x)w\rangle_{\mathcal H},\qquad
\phi(w)=\int_{K_\varepsilon}\overline{m_\nu(k)}\,T(\pi(k)w)\,dk.
```

For each $`w`$, strong continuity and continuity of weight minors give a continuous scalar integrand on the compact group $`K_\varepsilon`$. Unitarity gives the bound $`|\phi(w)|\le\|T\|\|w\|\int_{K_\varepsilon}|m_\nu(k)|\,dk`$. Thus the integral defines a bounded functional, as in the evaluation of the strong integral. For each $`t`$, finite-dimensional Riesz representation on $`W_t`$ gives $`z_t\in W_t`$ with

```math
\langle z_t,y\rangle_D=\phi(\iota y)\qquad(y\in W_t).
```

To determine the weight of $`z_t`$, fix $`y\in W_t`$ and consider the matrix-variable function

```math
\Phi_y(B)=\int_{K_\varepsilon} m_\nu(Bk^{-1})\,y(xk)\,dk.
```

This function is complex analytic near $`1`$. Indeed, the pair $`(k^{-1},y(xk))`$ depends continuously on $`k\in K_\varepsilon`$, and the function $`(B,P,q)\mapsto m_\nu(BP)q`$ is analytic at each $`(1,k^{-1},y(xk))`$ by analyticity of weight minors at invertible matrices. This gives a compactly parametrized analytic family by joint analyticity along a compact parameter family, so the analyticity of the integral of an analytic family applies. For $`j\in K_\varepsilon`$, the evaluation identity expresses $`\phi(\pi(j)\iota y)`$ as the integral of $`\overline{m_\nu(k)}y(xkj)`$. Substituting $`h=kj`$ by right invariance of $`dk`$ and using the [weight minors of a sign-unitary inverse](grh_weight_minors_unitary_inv.md) gives $`\overline{m_\nu(hj^{-1})}=m_\nu(jh^{-1})`$. Hence $`\phi(\pi(j)\iota y)=\Phi_y(j)`$ and, in particular, $`\Phi_y(1)=\phi(\iota y)`$.

For a skew-Hermitian sign-block-diagonal matrix $`Y`$, the curve $`u\mapsto\exp(uY)`$ for real $`u`$ lies in $`K_\varepsilon`$. Its derivative at zero is $`Y`$. Differentiating $`\Phi_y(\exp(uY))=\phi(\pi(\exp(uY))\iota y)`$ at zero by the derived-action identity yields $`D\Phi_y(1)[Y]=\phi(\iota dR(Y)y)`$. Every complex sign-block-diagonal matrix is a complex linear combination of such $`Y`$, by decomposing it into skew-Hermitian and Hermitian parts. Both sides of the derivative identity are complex linear, so the equality extends to the entire sign-block algebra. This is the [agreement of the derivative with a linear map on the sign-block diagonal algebra](grh_fderiv_eq_on_block_diag_alg.md).

Let $`B`$ be invertible, sign-block-diagonal and upper triangular for the order $`l`$. Fix $`k\in K_\varepsilon`$ and put $`X=k^{-1}`$. For each threshold $`S_t=\{i:\nu_i\ge t\}`$, a row $`i\in S_t`$ of $`BX`$ uses only rows $`j\in S_t`$ of $`X`$. Indeed, if $`B_{ij}\ne0`$ and $`j\ne i`$, then $`\varepsilon_i=\varepsilon_j`$ and $`l_i< l_j`$ by triangularity and injectivity, so dominance gives $`\nu_j\ge\nu_i\ge t`$. Thus $`(BX)_{S_t,S_t}=B_{S_t,S_t}X_{S_t,S_t}`$, and triangularity multiplies the threshold minor by $`\prod_{i\in S_t}B_{ii}`$. For $`t\le0`$ the normalizing determinant also acquires the factor $`\det B=\prod_i B_{ii}`$. In the [product of normalized minors](../definitions/grh_weight_minors.md), the net exponent of each nonzero $`B_{ii}`$ is therefore $`\sum_{t\in\mathbb Z}(\mathbf 1_{t\le\nu_i}-\mathbf 1_{t\le0})=\nu_i`$. Integrating $`m_\nu(Bk^{-1})=(\prod_i B_{ii}^{\nu_i})m_\nu(k^{-1})`$ gives $`\Phi_y(B)=(\prod_i B_{ii}^{\nu_i})\Phi_y(1)`$.

Now take $`\varepsilon_a=\varepsilon_b`$ and $`l_b\le l_a`$. For small complex $`u`$, $`B=1+u e_{ba}`$ satisfies these hypotheses. If $`a\ne b`$, the row addition preserves every threshold minor and the diagonal factor is $`1`$. If $`a=b`$, scaling row $`a`$ gives the net factor $`(1+u)^{\nu_a}`$. Applying the [directional derivative from local Borel equivariance](grh_fderiv_eq_of_borel_equivariant.md) at $`1`$ with order $`-l`$ and the identity matrix map gives

```math
\phi(\iota E_{ba}y)=D\Phi_y(1)[e_{ba}]=\delta_{ab}\nu_b\,\phi(\iota y).
```

The same-sign adjoint relation in the [unitarity with a Casimir lower bound](../definitions/grh_is_unitary_casimir_ge.md) gives $`\langle E_{ab}z_t,y\rangle_D=\langle z_t,E_{ba}y\rangle_D`$. Since $`E_{ba}y\in W_t`$, the Riesz identity and the derivative formula make this equal to $`\delta_{ab}\nu_b\langle z_t,y\rangle_D`$. The scalar is real and equals $`\delta_{ab}\nu_a`$. Since $`E_{ab}z_t\in W_t`$, nondegeneracy of the inner product on $`W_t`$ gives $`E_{ab}z_t=\delta_{ab}\nu_a z_t`$. By the criterion for $`K`$-highest vectors in terms of the operators $`E_{ab}`$, each $`z_t`$ is $`K`$-highest of weight $`\nu`$.

For any $`t`$, put $`q=\max(s,t)`$. The Riesz identities for $`z_q`$ and $`z_s`$ agree on $`W_s`$, so $`z_q-z_s`$ is orthogonal to $`W_s`$. Both vectors [satisfy the compact Casimir equation](grh_gap_casimir_k_eq_smul.md) with eigenvalue $`\mathrm{cas}_{\mathfrak k,l}(\nu)`$, as $`K`$-highest vectors of weight $`\nu`$, so their difference satisfies the same equation. The bound on $`s`$ allows the [orthogonality to the filtration](grh_mem_orthogonal_filtration_of_casimir_k.md) to be applied to this difference using the highest generator $`v_0`$ of weight $`\Lambda`$. The difference is orthogonal to every filtration space. In particular, for $`y\in W_t\subseteq W_q`$, we have $`\phi(\iota y)=\langle z_q,y\rangle_D=\langle z_s,y\rangle_D`$.

Set $`L=\phi-\langle\iota z_s,\cdot\rangle_{\mathcal H}`$. Since $`dR`$ is the derived action of $`\pi`$ along $`\iota`$, the maps $`y\mapsto L(\pi(g)\iota y)`$ form a coefficient map for $`dR`$. Their values are bounded by $`\|L\|\|y\|`$ uniformly in $`g`$ by unitarity and the induced norm. At $`g=1`$ they vanish on every $`W_t`$ by the preceding argument. Applying [the vanishing criterion for coefficient maps](grh_gap_coeff_map_eq_zero.md) at a $`K`$-highest vector to $`v_0`$ shows that $`L(\pi(g)\iota v_0)=0`$ for all $`g\in U(J_\varepsilon)`$. Take $`g=x^{-1}`$. Using the evaluation identity, the representation law, and unitarity, we obtain

```math
\begin{aligned}
\int_{K_\varepsilon}\overline{m_\nu(k)}\,\psi_\lambda(xkx^{-1})\,dk
&=\phi(\pi(x^{-1})\iota v_0)\\
&=\langle\iota z_s,\pi(x^{-1})\iota v_0\rangle_{\mathcal H}\\
&=\overline{z_s(x)}.
\end{aligned}
```

We have $`z_s\in V`$. For each $`b_r`$, [the averaging identity](grh_gap_integral_conj_weight_minors_smul.md) for $`K`$-highest vectors against $`\overline{m_\nu}`$ applies with $`\pi,\iota,dR`$, the assumed dominance of $`\nu`$, and the functional $`T`$. It gives $`\langle z_s,b_r\rangle_D=\phi(\iota b_r)=c_\nu T(\iota b_r)=c_\nu b_r(x)`$. With the inner product conjugate-linear in its first argument, the basis expansion is $`z_s=c_\nu\sum_r\overline{b_r(x)}b_r`$. Evaluating at $`x`$ and using $`c_\nu>0`$ gives the pointwise identity

```math
\frac{1}{c_\nu}\int_{K_\varepsilon}\overline{m_\nu(k)}\,\psi_\lambda(xkx^{-1})\,dk=F(x)\qquad(x\in U(J_\varepsilon)).
```

Each $`b_r`$ lies in $`L^2(U(J_\varepsilon),dg)`$, by [square integrability of the elements](grh_gap_has_large_gap_mem_lp.md) of $`D`$ for a large-gap parameter, so each $`|b_r|^2`$ is integrable. The norm identity for $`\iota`$ and the orthonormality of the basis give

```math
\deg_\lambda\int_{U(J_\varepsilon)} F(x)\,dx=\sum_{r=1}^m \deg_\lambda\int_{U(J_\varepsilon)}|b_r(x)|^2\,dx=m.
```

Fix $`g\in U(J_\varepsilon)`$. Since $`c_\nu>0`$ is real and complex conjugation commutes with the Bochner integral, the definition of $`\chi_\nu`$ gives

```math
\overline{\chi_\nu(k)}=c_\nu^{-1}\int_{K_\varepsilon}\overline{m_\nu(y^{-1}ky)}\,dy\qquad(k\in K_\varepsilon).
```

Inserting this into $`Q(g)`$ yields

```math
Q(g)=c_\nu^{-1}\int_{K_\varepsilon}\int_{K_\varepsilon}\psi_\lambda(g^{-1}kg)\,\overline{m_\nu(y^{-1}ky)}\,dy\,dk.
```

Because $`\psi_\lambda\in D`$ is smooth, hence continuous, and $`m_\nu`$ is continuous on invertible matrices, the integrand $`(y,k)\mapsto\psi_\lambda(g^{-1}kg)\,\overline{m_\nu(y^{-1}ky)}`$ is continuous on the compact product $`K_\varepsilon\times K_\varepsilon`$, hence integrable for the product probability measure $`dy\times dk`$. By Fubini's theorem we may reverse the order of integration:

```math
Q(g)=\int_{K_\varepsilon}\left(c_\nu^{-1}\int_{K_\varepsilon}\overline{m_\nu(y^{-1}ky)}\,\psi_\lambda(g^{-1}kg)\,dk\right)dy.
```

For each fixed $`y\in K_\varepsilon`$, substitute $`k=yhy^{-1}`$. Since the Haar probability measure $`dk`$ on the compact group $`K_\varepsilon`$ is left and right invariant, conjugation $`h\mapsto yhy^{-1}`$ preserves $`dk`$. As $`y^{-1}ky=h`$ and $`g^{-1}(yhy^{-1})g=(g^{-1}y)h(g^{-1}y)^{-1}`$, the inner integral becomes

```math
c_\nu^{-1}\int_{K_\varepsilon}\overline{m_\nu(h)}\,\psi_\lambda\bigl((g^{-1}y)h(g^{-1}y)^{-1}\bigr)\,dh=F(g^{-1}y)
```

by the pointwise identity at $`x=g^{-1}y`$. Thus $`Q(g)=\int_{K_\varepsilon} F(g^{-1}y)\,dy`$ for every $`g\in U(J_\varepsilon)`$.

Because $`J_\varepsilon`$ is a Hermitian involution, the [Cayley-chart measure is a left Haar measure](grh_is_haar_measure_haar_u.md) on $`U(J_\varepsilon)`$ and is right invariant by [measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md) (taking $`J'=J_\varepsilon`$, scalar $`1`$, and right multiplier $`h\in U(J_\varepsilon)`$). Inversion $`g\mapsto g^{-1}`$ is an involutive homeomorphism carrying a right-invariant Haar measure to a left Haar measure, hence to $`c\,dg`$ for some $`c>0`$ by uniqueness of Haar measure with $`c^2=1`$, so $`c=1`$ and inversion preserves $`dg`$. Composing with right translation by $`y\in K_\varepsilon`$ shows that $`g\mapsto g^{-1}y`$ preserves $`dg`$ for every $`y\in K_\varepsilon`$. The group $`U(J_\varepsilon)=\{g\in\mathrm{Mat}_{I\times I}(\mathbb C):g^*J_\varepsilon g=J_\varepsilon\}`$ is closed in the finite-dimensional matrix space (since $`g^*J_\varepsilon g=J_\varepsilon`$ forces $`|\det g|=1`$ and hence invertibility), so it is $`\sigma`$-compact and $`dg`$ is $`\sigma`$-finite, as is the probability measure $`dy`$ on $`K_\varepsilon`$. The skew-product map $`\Psi(y,g)=(y,g^{-1}y)`$ is a homeomorphism of $`K_\varepsilon\times U(J_\varepsilon)`$ onto itself with inverse $`(y,u)\mapsto(y,yu^{-1})`$. By Tonelli's theorem and the invariance of $`dg`$ under each slice $`g\mapsto g^{-1}y`$, $`\Psi`$ preserves the product measure $`dy\times dg`$. Since $`F`$ is integrable on $`U(J_\varepsilon)`$ and $`K_\varepsilon`$ has total mass $`1`$, the function $`(y,u)\mapsto F(u)`$ is integrable for $`dy\times dg`$ with integral $`\int_{U(J_\varepsilon)} F(u)\,du`$. Composing with the measure-preserving map $`\Psi`$ shows that $`(y,g)\mapsto F(g^{-1}y)`$ is integrable for $`dy\times dg`$ with the same integral. By Fubini's theorem, $`Q(g)=\int_{K_\varepsilon} F(g^{-1}y)\,dy`$ is integrable with respect to $`dg`$ and

```math
\int_{U(J_\varepsilon)} Q(g)\,dg=\int_{U(J_\varepsilon)}\int_{K_\varepsilon} F(g^{-1}y)\,dy\,dg=\int_{K_\varepsilon}\int_{U(J_\varepsilon)} F(u)\,du\,dy=\int_{U(J_\varepsilon)} F(u)\,du.
```

Multiplying by $`\deg_\lambda`$ gives $`\deg_\lambda\int_{U(J_\varepsilon)} Q(g)\,dg=\deg_\lambda\int_{U(J_\varepsilon)} F(u)\,du=m`$.

If $`\nu=\Lambda`$, apply the [lowest](grh_integral_conj_weight_minors_mul_ds_coeff.md) $`K`$-type projection of the coefficient with group arguments $`x,x^{-1}`$. The normalized integral in the pointwise identity is then $`\psi_\lambda(x)\psi_\lambda(x^{-1})=|\psi_\lambda(x)|^2`$ by [inversion conjugates the coefficient](grh_ds_coeff_inv.md). [Schur orthogonality](grh_ds_coeff_schur_orthogonality.md) at group arguments $`1,1`$, together with the [identity value](grh_ds_coeff_one.md) $`\psi_\lambda(1)=1`$ for this integral parameter, gives $`\deg_\lambda\int_{U(J_\varepsilon)}|\psi_\lambda(x)|^2\,dx=1`$. Hence $`m=1`$.

If $`\nu-\Lambda\notin C_l`$, then $`\nu\ne\Lambda`$ because $`0\in C_l`$. In this case the [lowest](grh_integral_conj_weight_minors_mul_ds_coeff.md) $`K`$-type projection, with the same group arguments, gives zero for the pointwise integral. Thus $`F`$ vanishes everywhere and $`m=0`$. The contrapositive gives $`m\ne0\Rightarrow\nu-\Lambda\in C_l`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/KTypeMultiplicity.lean#L128-L183)

```lean
/-- Multiplicity of a K-type. Let l = 2λ have gap 500n³+A, n ≥ 1, ν be K-dominant. Then g ↦ ∫_K
χ̄_ν(k)ψ_λ(g⁻¹kg)dk is integrable, and deg_λ times its integral is some m∈ℕ; m = 1 for ν =
Λ = `HCParam.lowestKType` l, and m ≠ 0 forces ν−Λ∈`HCParam.rootCone` l. -/
lemma Orbital.exists_kType_multiplicity [Nonempty n] [hg : l.HasLargeGap A] (hν :
  IsKDominant ε (-l) ν) : let R (g : USign ε) := (∫ k : maxCompactU ε, l.dsCoeff
    (g⁻¹ * k * g :) * conj (ν.kTypeChar k) ∂haarK ε); Integrable R ∧ ∃ m : ℕ, l.formalDegree *
    ∫ g, R g = m ∧ (ν = l.lowestKType → m = 1) ∧ (m ≠ 0 → ν - l.lowestKType ∈ l.rootCone) := by
  obtain ⟨⟨d, k, j⟩, _, hw, hi, s, hs⟩ := hg.toL2_spec, (@isUnitaryRep_rightRegularL2 _ _ ε).1,
    isKHighest_dsGenerator hg, hg.isUnitaryCasimirGe_dsAction.1,
    exists_nat_ge (l.casimirKValue ν - l.casimirKValue l.lowestKType : ℝ)
  have := hw.finite_filtration hi; let W := l.dsAction.filtration ε dsGenerator
  let V := .ofLinearComb {v | l.IsKHighest dsAction ν v} ⟨0, by simp⟩ (by
    simp +contextual [smul_smul, mul_comm]) ⊓ W s; let b := stdOrthonormalBasis ℂ V
  -- `key x`: `ν.kTypeNormSq⁻¹ * ∫ k, conj (weightMinors ν k) * l.dsCoeff (x * k * x⁻¹) = ∑ i, |b i
  -- x| ^ 2`
  have key x := by
    let T := innerSL ℂ (hg.toL2 dsGenerator) ∘L rightRegularL2 x
    let φ := strongIntegral (haarK ε) fun k ↦ conj (weightMinors ν k) • T ∘L rightRegularL2 k
    have F : ∀ w, φ w = _ :=
      strongIntegral_apply _ _ fun _ ↦ by simpa using integrable_of_compactSpace
    let z t := ((φ.1 ∘ₗ hg.toL2).domRestrict (W t)).adjoint 1
    have H {s t y} hy (o : s ≤ t) : ⟪(z t).1, y⟫_ℂ = φ (hg.toL2 y) :=
      (LinearMap.adjoint_inner_left _ (⟨y, filtration_mono o hy⟩ : W t) 1).trans (by simp)
    have hZ t : l.IsKHighest _ ν (z t).1 := .of_E_eq_smul fun f c e h ↦
      Subtype.mk.inj (ext_inner_right ℂ (x :=
      ⟨_, E_mem_filtration (z t).2 e⟩) (y := (_ : ℂ) • z t) fun ⟨y, hy⟩ ↦ by
      let Φ b := ∫ k, weightMinors ν (b * k⁻¹) * y.1.1 (x * k) ∂haarK ε
      have a : HasFDerivAt Φ _ 1 := (IsAnalyticFamily.analyticAt_integral _
        (by apply IsAnalyticFamily.of_analyticAt (.prodMk ..) (fun (b, p, q) ↦
        weightMinors ν (b * p) * q) <;> fun_prop (disch := simp))).differentiableAt.hasFDerivAt
      have u (j : maxCompactU ε) : φ (rightRegularL2 j (hg.toL2 y)) = Φ j := .trans (by simp [F,
        ← weightMinors_unitary_inv, T, -map_mul, k]) (integral_mul_right_eq_self _ j)
      simpa +contextual [hi.1 f, e, H (E_mem_filtration hy e.symm), ↓inner_smul_left, H hy,
        @eq_comm _ c, apply_ite conj, by simpa using u 1] using (fderiv_eq_on_blockDiagAlg a
        (φ.1 ∘ₗ hg.toL2 ∘ₗ dsAction.ρ.flip y) (fun Y h ↦ by simpa [u ⟨_, h _⟩] using
        ((d Y y).map_clm φ).deriv) (by clear * - e; grind [mem_blockDiagAlg])
        ).symm.trans <| fderiv_eq_of_borel_equivariant ε a (o := -l) (by simpa) e.symm id (by
        simp +contextual [Φ, hν.weightMinors_oppBorel_mul hg.neg.1]))
    simpa [← congr(hg.toL2 $(b.sum_repr' ⟨_, hZ s, (z s).2⟩)), H (b _).2.2, ← mul_sum, F, T,
      -map_mul, ↓fun i ↦
      (F _).trans ((b i).2.1.integral_conj_weightMinors_smul isUnitaryRep_rightRegularL2 d hν T), k,
      ← inner_conj_symm (rightRegularL2 x _), ← inv_mul_eq_iff_eq_mul₀, by
      simpa using isUnitaryRep_rightRegularL2.form_apply_eq_form_inv_apply x⁻¹]
      using hw.coeffMap_eq_zero hi (d.isCoeffMap (φ - innerSL ℂ (hg.toL2 (z s)))) (fun g a ↦
      (φ - _).le_opNorm_of_le (by simp [rightRegularL2]; rfl)) (fun t a
      o ↦ by simpa [H o] using! (congrArg conj (mem_orthogonal_filtration_of_casimirK s hi hw
      (z (s ⊔ t) - z s) (by simp [(hZ _).casimirK_eq_smul,
      smul_sub]) hs (by simp +contextual [Submodule.mem_orthogonal', @H s]) t a o))) x⁻¹
  have I y := by simpa [Pi.mul_def] using (hg.memLp y).integrable_mul (hg.memLp y).star
  have M := by simpa [← mul_sum, ← integral_finsetSum, I, show ∀ a, ‖hg.toL2 (b a)‖ = 1 from
    b.norm_eq_one] using congr(∑ i, $(j (b i) (b i) 1))
  intro R; exact (funext fun g ↦ .trans integral_mul_conj_kTypeChar (by simp [← key,
    div_eq_inv_mul]) : R = _).symm.rec ((integral_skew_product
    (Measure.map_mul_right_inv_eq_self _ ·.1⁻¹) ((integrable_finsetSum ⊤ fun j _ ↦
    I (b j)).comp_snd (haarK ε))).imp_right fun t ↦ ⟨_, .trans (by simp [↓t]) M.symm,
    have N q x := by simpa [↓dsCoeff_inv] using integral_conj_weightMinors_mul_dsCoeff hg x x⁻¹ hν q
    ⟨by rintro rfl; simpa [← key, N, by simpa using dsCoeff_schur_orthogonality hg 1 1] using M,
      Function.mtr fun q ↦ by
    simpa [← key, N, q, (mt (by simp [·, rootCone]) q : ν ≠ l.lowestKType)] using M⟩⟩)
```
