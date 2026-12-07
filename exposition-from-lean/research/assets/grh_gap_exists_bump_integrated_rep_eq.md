---
type: lemma
title: "Polynomial vectors in the discrete-series projection are reached by the second group"
status: draft
source:
  kind: note
depends_on: [grh_howe_argument, grh_exists_integration_by_parts, grh_integrated_rep_eq_zero_of_not_mem_root_cone, grh_gap_integrated_rep_fix, grh_has_deriv_at_smear, grh_is_k_highest_ds_generator, grh_has_gap_neg, grh_lowest_k_type_neg, grh_exists_smear_ds_coeff_smooth_eq, grh_ds_coeff_inv, grh_gap_integrable_norm_pow_smul_ds_kernel, grh_is_haar_measure_haar_u, grh_weil_model_complete_schwartz_bruhat, lib_bochner_integral_basic, lib_bochner_integral_bounded_operator, lib_haar_measure_uniqueness]
uses_definitions: [grh_fock_dual_pair, grh_fock_space, grh_oscillator_pair, grh_is_joint_harmonic, grh_ds_kernel, grh_poly_vector, grh_fock_dual_pair_swap, grh_is_match_2, grh_osc_rows, grh_lowest_k_type, grh_root_cone, grh_ds_module, grh_ds_generator, grh_ds_action, grh_ds_coeff, grh_ds_coeff_smooth, grh_has_large_gap, grh_hc_param_has_gap, grh_hc_param_2, grh_is_unitary_rep_2, grh_exp_u_2, grh_haar_u, grh_smooth_u, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "OscillatorPair.exists_bump_integratedRep_eq"
  module: "Lib.DiscreteSeries.Theta.LocalThetaCorrespondence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/LocalThetaCorrespondence.lean"
  lines: "72-89"
---

## Statement

Let $`R`$, $`C`$, $`\iota`$ be finite index sets with $`R`$ and $`C`$ nonempty, with sign functions $`\varepsilon\colon R\to\{\pm1\}`$, $`\varepsilon'\colon C\to\{\pm1\}`$ and $`\eta\colon\iota\to\{\pm1\}`$. Let $`T`$ be a [Fock dual pair](../definitions/grh_fock_dual_pair.md) and $`(\pi,\pi')`$ an [oscillator pair](../definitions/grh_oscillator_pair.md) for $`T`$ on the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\eta`$, with $`\pi`$ a representation of $`U(J_\varepsilon)`$ and $`\pi'`$ one of $`U(J_{\varepsilon'})`$. Let $`l`$, $`l'`$ be parameters and $`\Phi\in\mathbb C[X_i]_{i\in\iota}`$ [jointly harmonic](../definitions/grh_is_joint_harmonic.md) for $`(T,l,l')`$, and let $`e_\lambda`$ be the [discrete-series kernel](../definitions/grh_ds_kernel.md) of $`l`$. For $`\Psi=\pi`$ or $`\pi'`$ acting on $`U(J_\delta)`$, write $`\Psi(f)x=\int_{U(J_\delta)}f(g)\,\Psi(g)x\,d\mu_{J_\delta}(g)`$ for the integrated operator at the function arguments used below. The integral is the Bochner integral for the [Cayley-chart measure](../definitions/grh_haar_u.md). Write $`v_P`$ for the [polynomial vector](../definitions/grh_poly_vector.md) of a polynomial $`P`$. Then for every complex polynomial $`P`$ in the variables indexed by $`\iota`$ there is $`\alpha`$ in the space $`C_c^\infty(U(J_{\varepsilon'}))`$ of compactly supported [smooth complex-valued functions](../definitions/grh_smooth_u.md) such that

```math
\pi(e_\lambda)\,v_P=\pi'(\check\alpha)\,\pi(e_\lambda)\,v_\Phi,\qquad\check\alpha(g)=\alpha(g^{-1}).
```

## Proof

**Conventions.** As in the definition of joint harmonicity, $`\Phi`$ is a polynomial in $`\mathbb C[X_i]_{i\in\iota}`$. In this proof, $`\pi(e_\lambda)\Phi`$ means $`\pi(e_\lambda)v_\Phi`$. Put $`m=|R|`$, $`n=|C|`$ and $`N=|\iota|`$. Since the variable bijection of $`T`$ identifies $`\iota`$ with $`R\times C`$, $`N=mn`$. On each group $`U(J_\delta)`$ the measure $`dg`$ is the [Cayley-chart measure](../definitions/grh_haar_u.md), and $`\mathfrak u(J_\delta)=\{Y:Y^*J_\delta+J_\delta Y=0\}`$, with $`\exp`$ [↗](../definitions/grh_exp_u_2.md) mapping it into $`U(J_\delta)`$. Write $`\rho_T`$ for the [row oscillator action](../definitions/grh_osc_rows.md) of $`T`$, $`\rho'=\rho_{T^{\mathrm{swap}}}`$ for that of the [swapped pair](../definitions/grh_fock_dual_pair_swap.md), $`E^R_{ab}=\rho_T(E_{ab})`$, and $`\Lambda`$ for the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$. For $`\sigma\in\{\pi,\pi'\}`$ and $`f`$ a function on its group, the integrated representation $`\sigma(f)`$ is the bounded operator $`x\mapsto\int f(g)\sigma(g)x\,dg`$ when this map is a bounded operator (and an unspecified bounded operator otherwise), by items 16 and 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md) for the integral and choice of operator. Finally put

```math
w=\pi(e_\lambda)v_\Phi,\qquad \mathscr E(P)=\pi(e_\lambda)v_P\quad(P\in\mathbb C[X_i]_{i\in\iota}).
```

Then $`\mathscr E`$ is complex linear, because $`P\mapsto v_P`$ is linear and $`\pi(e_\lambda)`$ is a linear operator.

**Step 0 (standing facts).**

(a) *Gaps.* By the definition of an [oscillator pair](../definitions/grh_oscillator_pair.md), $`\pi`$ and $`\pi'`$ are [unitary representations](../definitions/grh_is_unitary_rep_2.md) for the Fock form $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ with growth exponent $`N`$. Since $`\Phi`$ is jointly harmonic, $`(l,l')`$ is [matched](../definitions/grh_is_match_2.md). The row-gap condition gives three facts: $`l`$ is injective, $`l_r+m-1`$ is even for every $`r`$, and $`|l_a-l_b|\ge2\cdot500(m+n)^3`$ whenever $`\varepsilon_a\ne\varepsilon_b`$. Since $`n\ge1`$, we have $`(m+n)^3-m^3\ge3mn^2\ge mn=N`$, so $`500(m+n)^3\ge500m^3+N`$. Hence $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h=500m^3+N`$, which means $`l`$ has a [large gap relative](../definitions/grh_has_large_gap.md) to $`N`$. The column-gap condition gives in the same way that $`l'`$ has gap $`500n^3+N`$, a large gap relative to $`N`$. By [the negation lemma for gaps](grh_has_gap_neg.md), $`-l`$ also has gap $`h`$, and by [the negation lemma for lowest](grh_lowest_k_type_neg.md) $`K`$-types, $`\Lambda(-l)=-\Lambda`$.

(b) *Complex matrices from the Lie algebra.* Let $`J=\mathrm{diag}(\delta)`$ with $`\delta`$ a sign vector, so $`J^*=J=J^{-1}`$. For a complex matrix $`X`$ put $`u(X)=\tfrac12(X-JX^*J)`$. Then $`u(X)^*J+Ju(X)=\tfrac12(X^*J-JX)+\tfrac12(JX-X^*J)=0`$, so $`u(X)\in\mathfrak u(J)`$. Moreover $`u(X)+i\,u(-iX)=\tfrac12(X-JX^*J)+\tfrac12(X+JX^*J)=X`$. So every $`X`$ equals $`U_1+iU_2`$ with $`U_1,U_2\in\mathfrak u(J)`$. The actions $`\rho_T`$ and $`\rho'`$ are complex linear in the matrix, so $`\rho_T(X)=\rho_T(U_1)+i\rho_T(U_2)`$, and likewise for $`\rho'`$. For $`U\in\mathfrak u(J)`$ the matrix curve $`t\mapsto\exp(tU)`$ has derivative $`\exp(tU)\,U`$ at every $`t`$ (termwise differentiation of the exponential series), and in particular the derivative $`U=\exp(0)\,U`$ at $`t=0`$.

(c) *Completeness of the Fock space.* Part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md) applies to $`\mathcal F_\eta`$, the model of the Gaussian vacuum on the second-countable group $`\mathbb C^\iota`$ with its Borel structure and measure $`\mu_\iota`$. The kernel of the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\eta`$ is $`K(x,y)=\exp\bigl(\tfrac12(x^*J_\eta y-y^*J_\eta x)\bigr)\exp(-\tfrac12\|x-y\|^2)`$. Since $`y^*J_\eta x=\overline{x^*J_\eta y}`$, the first factor has modulus $`1`$, so $`|K|\le1`$. Hence the reproducing identity gives $`|u(x)|\le\|u\|`$ for all $`u\in\mathcal F_\eta`$ and $`x`$. Let $`(u_k)`$ be Cauchy in $`\mathcal F_\eta`$. Then $`(u_k)`$ is uniformly Cauchy, so it converges pointwise to a function $`u`$. It is also Cauchy in $`L^1(\mu_\iota)`$, so it has an $`L^1`$ limit, and a subsequence converges to that limit almost everywhere. Therefore $`u`$ is integrable and $`\|u_k-u\|_{L^1}\to0`$. Finally $`\bigl|\int(u_k-u)(y)K(x,y)\,d\mu_\iota(y)\bigr|\le\|u_k-u\|_{L^1}\to0`$ and $`u_k(x)\to u(x)`$, so $`u`$ satisfies the reproducing identity. Thus $`u\in\mathcal F_\eta`$ and $`u_k\to u`$, and $`\mathcal F_\eta`$ is a Banach space.

**Claim 1 (integrated representations).** Let $`\sigma\in\{\pi,\pi'\}`$ act on the group $`H`$, and let $`f\colon H\to\mathbb C`$ be such that $`g\mapsto f(g)\|g\|^N`$ is integrable. Then for every $`x\in\mathcal F_\eta`$ the function $`g\mapsto f(g)\sigma(g)x`$ is Bochner integrable, and $`\sigma(f)x=\int f(g)\sigma(g)x\,dg`$. Moreover, for every bounded linear operator $`S`$ on $`\mathcal F_\eta`$,

```math
S\,\sigma(f)x=\int_H f(g)\,S\sigma(g)x\,dg .
```

*Proof.* The map $`g\mapsto\sigma(g)x`$ is continuous by strong continuity. The scalar function $`f`$ is almost everywhere strongly measurable because it is the product of the integrable function $`g\mapsto f(g)\|g\|^N`$ and the continuous scalar function $`g\mapsto \|g\|^{-N}`$, defined on $`H`$ since every matrix in $`H`$ is invertible and the matrix size is positive. The matrix topology makes $`H`$ second countable, so the product $`g\mapsto f(g)\sigma(g)x`$ is almost everywhere strongly measurable by part 1 of the [basic properties of the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md). By the growth bound $`\|\sigma(g)\|\le c\|g\|^N`$, its norm is at most $`|c|\,|f(g)|\,\|g\|^N\|x\|`$, which is integrable. Since $`\mathcal F_\eta`$ is complete (Step 0(c)), the Bochner integral exists. The map $`x\mapsto\int f(g)\sigma(g)x\,dg`$ is linear, with norm at most $`|c|\int|f(g)|\|g\|^N\,dg`$, so it is a bounded operator. By definition, it is therefore $`\sigma(f)`$. Since $`S`$ is bounded and $`g\mapsto f(g)\sigma(g)x`$ is Bochner integrable in the Banach space $`\mathcal F_\eta`$, [Hille's theorem](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_bounded_operator.md) lets $`S`$ pass through the integral, giving the last identity.

Both $`J_\varepsilon`$ and $`J_{\varepsilon'}`$ are Hermitian involutions because their diagonal entries are real signs. The [Cayley-chart Haar measure lemma](grh_is_haar_measure_haar_u.md) therefore identifies the chosen measure on each group as left Haar. On the row group the [weighted-kernel estimate](grh_gap_integrable_norm_pow_smul_ds_kernel.md) uses this very measure. The estimate also transfers from any other left Haar normalization by [Haar uniqueness](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md), since the row group is a closed subgroup in the finite-dimensional matrix space and hence locally compact Hausdorff. Multiplication of the measure by a finite positive scalar preserves integrability. The estimate gives the hypothesis of Claim 1 for $`f=e_\lambda`$, since $`R`$ is nonempty and Step 0(a) gives the large gap relative to $`N`$, with the norm power equal to $`N`$.

On the column group the Cayley-chart Haar measure $`\mu_{J_{\varepsilon'}}`$ is finite on compact sets by part 1 of the same lemma. Inversion is a homeomorphism, so for $`\alpha\in C_c^\infty(U(J_{\varepsilon'}))`$ the continuous function $`\check\alpha`$ has compact support $`K=\mathrm{supp}(\check\alpha)`$. The weighted bump $`g\mapsto\check\alpha(g)\|g\|^N`$ is continuous, bounded in absolute value by some $`M<\infty`$ on $`K`$, and zero off $`K`$. Its absolute integral is at most $`M\mu_{J_{\varepsilon'}}(K)<\infty`$, giving the hypothesis of Claim 1 for $`f=\check\alpha`$.

**Claim 2 (the second group acts on the projection).** For every $`h\in U(J_{\varepsilon'})`$, $`\pi'(h)\pi(e_\lambda)=\pi(e_\lambda)\pi'(h)`$. For every $`U\in\mathfrak u(J_{\varepsilon'})`$ and every polynomial $`P`$, the map $`t\mapsto\pi'(\exp tU)\,\mathscr E(P)`$ has derivative $`\mathscr E(\rho'(U)P)`$ at $`t=0`$.

*Proof.* Let $`x\in\mathcal F_\eta`$. Claim 1 for $`\sigma=\pi`$ and $`f=e_\lambda`$, once with $`S=\pi'(h)`$ and once with $`S=\mathrm{id}`$ applied to $`\pi'(h)x`$, together with condition 3 of an oscillator pair, gives

```math
\pi'(h)\pi(e_\lambda)x=\int e_\lambda(g)\,\pi'(h)\pi(g)x\,dg=\int e_\lambda(g)\,\pi(g)\pi'(h)x\,dg=\pi(e_\lambda)\pi'(h)x .
```

The map $`\pi'`$ is an oscillator representation for $`T^{\mathrm{swap}}`$. So $`t\mapsto\pi'(\exp tU)v_P`$ has derivative $`v_{\rho'(U)P}`$ at $`0`$. Applying the bounded linear operator $`\pi(e_\lambda)`$ preserves derivatives. By the commutation just shown, $`\pi(e_\lambda)\pi'(\exp tU)v_P=\pi'(\exp tU)\mathscr E(P)`$. So this map has derivative $`\pi(e_\lambda)v_{\rho'(U)P}=\mathscr E(\rho'(U)P)`$ at $`0`$.

**Claim 3 (the smoothing map).** Put $`F(g)=\pi'(g)w`$ for $`g\in U(J_{\varepsilon'})`$. $`F`$ is continuous by strong continuity. For $`\alpha\in C_c^\infty(U(J_{\varepsilon'}))`$, let $`S_F(\alpha)(g)=\int\alpha(y^{-1})F(gy)\,dy`$ be the smear of [the smear lemma](grh_has_deriv_at_smear.md), and put $`\Gamma(\alpha)=S_F(\alpha)(1)`$. Then $`\Gamma`$ is complex linear. Moreover $`\pi'(\check\alpha)w=\Gamma(\alpha)`$, and $`\pi'(h)\Gamma(\alpha)=S_F(\alpha)(h)`$ for every $`h`$.

*Proof.* Linearity follows from linearity of the integral; the integrands are continuous with compact support, as in Claim 1. Claim 1 for $`\sigma=\pi'`$ and $`f=\check\alpha`$ with $`S=\mathrm{id}`$ gives $`\pi'(\check\alpha)w=\int\alpha(y^{-1})\pi'(y)w\,dy=\Gamma(\alpha)`$. With $`S=\pi'(h)`$, using that $`\pi'`$ is multiplicative, it gives $`\pi'(h)\Gamma(\alpha)=\int\alpha(y^{-1})\pi'(hy)w\,dy=S_F(\alpha)(h)`$.

**Claim 4 (a bump reproducing $`e_{\lambda'}`$).** There is $`\alpha\in C_c^\infty(U(J_{\varepsilon'}))`$ such that for every $`g`$

```math
\int_{U(J_{\varepsilon'})}\alpha(x^{-1})\,e_{\lambda'}(x^{-1}g)\,dx=e_{\lambda'}(g).
```

*Proof.* $`C`$ is nonempty and $`l'`$ has a large gap relative to $`N`$ (Step 0(a)). The [smooth coefficient](../definitions/grh_ds_coeff_smooth.md) $`\psi_{\lambda'}`$ lies in its [module](../definitions/grh_ds_module.md) $`D_{\lambda'}`$ as the [generating vector](../definitions/grh_ds_generator.md). So [the smear lemma for the module](grh_exists_smear_ds_coeff_smooth_eq.md) gives $`\alpha\in C_c^\infty`$ with $`\int\alpha(y^{-1})\psi_{\lambda'}(gy)\,dy=\psi_{\lambda'}(g)`$ for all $`g`$. On the group, $`\psi_{\lambda'}`$ agrees with the [coefficient](../definitions/grh_ds_coeff.md). By [inversion of the coefficient](grh_ds_coeff_inv.md) (with the gap of $`l'`$), $`\overline{\psi_{\lambda'}(u)}=\psi_{\lambda'}(u^{-1})`$. Hence, by the definition of the [discrete-series kernel](../definitions/grh_ds_kernel.md), $`e_{\lambda'}(x^{-1}g)=\deg_{\lambda'}\psi_{\lambda'}(g^{-1}x)`$. Since $`\deg_{\lambda'}`$ is a constant,

```math
\int\alpha(x^{-1})e_{\lambda'}(x^{-1}g)\,dx=\deg_{\lambda'}\int\alpha(x^{-1})\psi_{\lambda'}(g^{-1}x)\,dx=\deg_{\lambda'}\psi_{\lambda'}(g^{-1})=\deg_{\lambda'}\overline{\psi_{\lambda'}(g)}=e_{\lambda'}(g).
```

**Step 5 (Howe's hypotheses).** Let

```math
\mathcal G=\{P\in\mathbb C[X_i]_{i\in\iota}:\ \mathscr E(P)\in\Gamma(C_c^\infty(U(J_{\varepsilon'})))\}.
```

This is a complex subspace, the preimage under the linear map $`\mathscr E`$ of the image of the linear map $`\Gamma`$. Note that $`0=\Gamma(0)`$ lies in that image. We verify the five hypotheses of [Howe's argument](grh_howe_argument.md) for $`\mathcal G`$ and the joint harmonic $`\Phi`$.

(1) *Column stability.* Let $`y\in\mathcal G`$, so $`\mathscr E(y)=\Gamma(\beta)`$ for some $`\beta\in C_c^\infty`$, and let $`U\in\mathfrak u(J_{\varepsilon'})`$. By Claim 3, $`\pi'(\exp tU)\mathscr E(y)=S_F(\beta)(\exp tU)`$. The curve $`\gamma(t)=\exp(tU)`$ has matrix derivative $`\gamma(0)U`$ at $`0`$ (Step 0(b)). So [the smear lemma](grh_has_deriv_at_smear.md) shows that this function of $`t`$ has derivative $`S_F(dR(U)\beta)(1)=\Gamma(dR(U)\beta)`$ at $`0`$, where $`dR`$ is the right-derivative action, which maps $`C_c^\infty`$ into itself. By Claim 2, the same function has derivative $`\mathscr E(\rho'(U)y)`$ at $`0`$. Derivatives are unique, so $`\mathscr E(\rho'(U)y)=\Gamma(dR(U)\beta)`$. Now let $`X`$ be any complex $`C\times C`$ matrix and write $`X=U_1+iU_2`$ as in Step 0(b). The complexified action satisfies $`dR(X)=dR(U_1)+i\,dR(U_2)`$, so

```math
\mathscr E(\rho'(X)y)=\Gamma(dR(U_1)\beta)+i\,\Gamma(dR(U_2)\beta)=\Gamma(dR(X)\beta).
```

Hence $`\rho'(X)y\in\mathcal G`$.

(2) *$`\Phi\in\mathcal G`$.* Take $`\alpha`$ from Claim 4 and $`f=\check\alpha`$. The column compact-support argument after Claim 1 gives integrability of $`f(g)\|g\|^N`$, and Claim 4 gives $`\int f(y)e_{\lambda'}(y^{-1}g)\,dy=e_{\lambda'}(g)`$ for all $`g`$. Since $`R,C`$ are nonempty and $`\Phi`$ is jointly harmonic, [the fixing lemma](grh_gap_integrated_rep_fix.md) gives $`\pi'(\check\alpha)w=w`$. By Claim 3, $`w=\Gamma(\alpha)`$. Since $`\mathscr E(\Phi)=w`$, we get $`\Phi\in\mathcal G`$.

(3) *Weights outside the root cone.* Let $`\nu\colon R\to\mathbb Z`$ and let $`P`$ satisfy $`E^R_{aa}P=\nu_aP`$ for all $`a`$, and $`E^R_{ab}P=0`$ whenever $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$. Assume $`\nu-\Lambda\notin C_l`$. Apply [the root-cone vanishing lemma](grh_integrated_rep_eq_zero_of_not_mem_root_cone.md) with the nonempty index set $`R`$, the large gap of $`l`$ relative to $`A=N`$ from Step 0(a), $`X=\mathcal F_\eta`$ (complete by Step 0(c)), $`B`$ the Fock form, the representation $`\pi`$, $`M=\mathbb C[X_i]_{i\in\iota}`$ with $`\rho=\rho_T`$, and the map $`P\mapsto v_P`$. The derivative condition is part of $`\pi`$ being an oscillator representation. The lemma gives $`\pi(e_\lambda)\pi(y)v_P=0`$ for all $`y\in U(J_\varepsilon)`$. For $`U\in\mathfrak u(J_\varepsilon)`$, the map $`t\mapsto\pi(\exp tU)v_P`$ has derivative $`v_{\rho_T(U)P}`$ at $`0`$. Applying the bounded operator $`\pi(e_\lambda)`$, the identically zero map $`t\mapsto\pi(e_\lambda)\pi(\exp tU)v_P`$ has derivative $`\mathscr E(\rho_T(U)P)`$ at $`0`$, so $`\mathscr E(\rho_T(U)P)=0`$. By Step 0(b) and linearity, $`\mathscr E(\rho_T(X)P)=0=\Gamma(0)`$ for every complex $`R\times R`$ matrix $`X`$. Hence $`\rho_T(X)P\in\mathcal G`$.

(4), (5) *Compact lowerings and the weight relations.* Apply [integration by parts](grh_exists_integration_by_parts.md) with the same data as in (3). It gives a linear map $`\mathcal P\colon D_{-\lambda}\to\mathcal L(\mathcal F_\eta)`$ such that $`\mathcal P(\psi_{-\lambda})=\pi(e_\lambda)`$ and $`\mathcal P(f)(v_{\rho_T(Y)Q})=-\mathcal P(dR(Y)f)(v_Q)`$ for all matrices $`Y`$, all $`f\in D_{-\lambda}`$ and all polynomials $`Q`$. Since $`-l`$ has gap $`h`$ (Step 0(a)), the $`K`$-highest [property of the generator](grh_is_k_highest_ds_generator.md), applied to $`-l`$, gives the following. First, $`dR(E_{aa})\psi_{-\lambda}=\Lambda(-l)_a\psi_{-\lambda}=-\Lambda_a\psi_{-\lambda}`$ for every $`a`$. Second, $`dR(E_{a'b'})\psi_{-\lambda}=0`$ whenever $`\varepsilon_{a'}=\varepsilon_{b'}`$ and $`(-l)_{b'}<(-l)_{a'}`$.

For (4), let $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$. With $`(a',b')=(b,a)`$ we have $`\varepsilon_b=\varepsilon_a`$ and $`(-l)_a<(-l)_b`$, so $`dR(E_{ba})\psi_{-\lambda}=0`$. For every polynomial $`P`$,

```math
\mathscr E(E^R_{ba}P)=\mathcal P(\psi_{-\lambda})\bigl(v_{\rho_T(E_{ba})P}\bigr)=-\mathcal P\bigl(dR(E_{ba})\psi_{-\lambda}\bigr)(v_P)=-\mathcal P(0)(v_P)=0 .
```

For (5), let $`a\in R`$ and let $`P`$ be a polynomial. Then

```math
\mathscr E(E^R_{aa}P-\Lambda_aP)=-\mathcal P(-\Lambda_a\psi_{-\lambda})(v_P)-\Lambda_a\,\pi(e_\lambda)v_P=\Lambda_a\,\pi(e_\lambda)v_P-\Lambda_a\,\pi(e_\lambda)v_P=0 .
```

In both cases the value is $`0=\Gamma(0)`$, so $`E^R_{ba}P\in\mathcal G`$ and $`E^R_{aa}P-\Lambda_aP\in\mathcal G`$.

**Step 6 (conclusion).** By [Howe's argument](grh_howe_argument.md), $`\mathcal G=\mathbb C[X_i]_{i\in\iota}`$. Let $`P`$ be any polynomial. Then $`P\in\mathcal G`$, so there is $`\alpha\in C_c^\infty(U(J_{\varepsilon'}))`$ with $`\pi(e_\lambda)v_P=\mathscr E(P)=\Gamma(\alpha)`$. By Claim 3, $`\Gamma(\alpha)=\pi'(\check\alpha)w=\pi'(\check\alpha)\pi(e_\lambda)\Phi`$, which is the assertion. $`\blacksquare`$

## Formalization

```lean
lemma exists_bump_integratedRep_eq P : ∃ α : Bumps ε', integratedRep π l.dsKernel (polyVector η P) =
  integratedRep π' (α.1.1 ·⁻¹) (integratedRep π l.dsKernel Φ) :=
```
