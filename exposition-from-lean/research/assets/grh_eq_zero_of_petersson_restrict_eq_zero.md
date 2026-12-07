---
type: lemma
title: "Vanishing from Petersson orthogonality to translated restrictions"
status: draft
source:
  kind: note
depends_on: [grh_is_cusp_kernel_type_kernel, grh_principal_level_le_chosen_level, grh_norm_le_of_first_minimum_lt, grh_cyclo_conductor_mem_different, grh_pi_g_bar_mul_star, grh_norm_poincare_period_sub_le, grh_pi_g_bar_dvd_grid_level_gen, grh_one_le_cusp_const, grh_exists_kernel_form, grh_le_prod_op_norm, grh_norm_ds_coeff_le_one, grh_ds_coeff_inv, grh_formal_degree_pos, grh_norm_ds_coeff_le_pow, grh_gap_integral_tail_le, grh_gap_real_conv_translate, grh_gap_norm_ds_coeff_sub_le, grh_is_primitive_root_zeta, grh_ds_coeff_one, grh_k_type_norm_sq_pos, grh_is_haar_measure_haar_u, lib_fubini_tonelli, grh_gap_analytic_at_ds_coeff]
uses_definitions: [grh_parameters_2, grh_data_2, grh_space_2, grh_data_e, grh_hc_param_2, grh_data_f, grh_g_prod, grh_cusp_const, grh_cyclo_conductor, grh_grid_level_gen, grh_to_hc_param, grh_u_inl, grh_chosen_level, grh_space_sum, grh_space_petersson, grh_reindex, grh_haar_u, grh_ds_coeff, grh_type_kernel, grh_space_quot_measure, grh_first_minimum, grh_space_move, grh_form_rep, grh_u_sign, grh_parameters_n1, grh_stably_unram, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eq_zero_of_petersson_restrict_eq_zero"
  module: "New.Exchange.RowsReached"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/RowsReached.lean"
  lines: "67-135"
  statement_hash: "71960cb67f9b"
  proof_hash: "7dd33c3f5db9"
---

## Statement

Fix parameters $`P`$ and [admissible data](../definitions/grh_data_2.md) $`D`$ for $`P`$. Let $`E`$ be the CM field of $`D`$, let $`V_E^\infty`$ be its set of infinite places, and let $`f=|V_E^\infty|`$ be the number of infinite places stored in $`D`$. Write $`\Phi_w\colon E\to\mathbb C`$ for the chosen embedding at $`w`$. Let $`n`$ be a nonempty finite index set of cardinality $`k`$, let $`s\colon n\to\{\pm1\}`$, and let $`V`$ be a pointed Hermitian space over $`E`$ with index set $`n`$ and signs $`s`$, in the sense of the [space of adelic Gram points](../definitions/grh_space_2.md). Take $`A,L,N\in\mathbb N`$ and $`\beta,m\in\mathbb R`$. Let $`n^+=n\sqcup\{*\}`$, let $`t\colon n^+\to\{\pm1\}`$, and take families of doubled Harish–Chandra parameters $`l_w\in\mathbb Z^n`$ for $`s`$ and $`l'_w\in\mathbb Z^{n^+}`$ for $`t`$, indexed by $`w\in V_E^\infty`$. Assume $`e\colon s\oplus1=t`$, where the added sign is $`+1`$.

For a sign vector $`\epsilon`$ on $`q`$ indices, write $`U_\epsilon=U(\mathrm{diag}\epsilon)(\mathbb C)`$ and $`G_\infty(E,\epsilon)=\prod_{w\in V_E^\infty}U_\epsilon`$. Write $`G(E,\epsilon)=G_\infty(E,\epsilon)\times G_f(E,\mathrm{dom}\epsilon)`$, with the identity Hermitian matrix at the finite adeles. Use the operator norm on complex matrices and the [Cayley-chart Haar measure](../definitions/grh_haar_u.md) $`d\mu_{\mathrm{diag}\epsilon}`$ on each $`U_\epsilon`$. A parameter $`\ell`$ has large gap of order $`B`$ if its entries are distinct, each $`\ell_i+q-1`$ is even, and $`|\ell_i-\ell_j|\ge 2(500q^3+B)`$ whenever $`\epsilon_i\ne\epsilon_j`$.

Assume that for every $`w\in V_E^\infty`$, $`l_w`$ has large gap of order $`4A`$, $`l'_w`$ has large gap of order $`2A`$, and $`|l_w(i)|\le L`$ for every $`i\in n`$. Put $`a=\overline{\pi_G}^{\,b_1}\in\mathcal O_E`$, the [grid level generator](../definitions/grh_grid_level_gen.md), let $`M=g`$ be the [product of the two primes](../definitions/grh_g_prod.md) of $`D`$, and put $`C=C_{\mathrm{cusp}}(E,n,N_1d)`$, the [cusp constant](../definitions/grh_cusp_const.md) for the [cyclotomic conductor](../definitions/grh_cyclo_conductor.md) $`N_1d`$ of $`D`$. Assume

```math
\begin{gathered}
8(k+1)^2< A,\qquad N< A,\qquad 2f(k+1)+2\le A,\\
MC^2\le\beta,\qquad 2000(k+L+1)^6\le\beta,\qquad f\le\beta,\\
\beta^{20A(f+1)}\le m,\qquad m^{3k+2}\le |\Phi_w(a)|\quad(w\in V_E^\infty).
\end{gathered}
```

Write $`\psi_w`$ and $`\psi'_w`$ for the [normalized Flensted–Jensen coefficients](../definitions/grh_ds_coeff.md) of $`l_w`$ and $`l'_w`$, respectively. In the following integral, regard $`l'_w`$ as a parameter for $`s\oplus1`$ via $`e`$. Let $`j\colon U_s\to U_{s\oplus1}`$ be the block embedding $`r\mapsto\mathrm{diag}(r,1)`$, and let $`v`$ be the real-valued Haar volume of $`\{r\in U_s:\|r-I\|\le1\}`$. Assume that for each $`w\in V_E^\infty`$ there exists $`\omega_w\in U_{s\oplus1}`$ satisfying

```math
\|\omega_w\|^2\le\beta,\qquad
v\le\beta^N\left|\int_{U_s}\psi_w(r)\,\overline{\psi'_w(\omega_w^{-1}j(r)\omega_w)}\,dr\right|.
```

Let $`W`$ be the pointed direct sum of $`V`$ with the positive unit line, transported along the identity on $`n^+`$ and the sign equality $`e`$. Let $`\iota\colon G(E,s)\to G(E,t)`$ be the block embedding $`x\mapsto x\oplus1`$ followed by the same transport. A form of type $`l`$ or $`l'`$ means a form for the corresponding [type kernel](../definitions/grh_type_kernel.md), whose local factors are the formal degree times the conjugate of the local coefficient. Having level $`K`$ means invariance under right translation by $`\{1\}\times K`$. Write $`K_{n^+}(a)`$ for the principal congruence subgroup of level $`a`$ in the finite adelic unitary group indexed by $`n^+`$.

There exists $`h_\infty\in G_\infty(E,t)`$ such that, for every form $`y`$ on $`V`$ of type $`l`$ and level $`K_{\mathrm{chosen}}`$, the [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md), if

```math
\left\langle y,\ x\mapsto\phi\bigl(\iota(x)(h_\infty,1)\bigr)\right\rangle_V=0
```

for every form $`\phi`$ on $`W`$ of type $`l'`$ and level $`K_{n^+}(a)`$, then the underlying function $`y\colon G(E,s)\to\mathbb C`$ is identically zero. The Petersson pairing is the integral of the conjugate of its first argument times its second against the [cutoff-weighted quotient measure](../definitions/grh_space_quot_measure.md) $`d\mu_V`$. Integrals are Bochner integrals, with value zero for a nonintegrable integrand.

## Proof

Use $`e`$ to identify $`t`$ with $`s\oplus1`$. Write $`j`$ also for the placewise archimedean embedding, so that $`\iota((u,1))=(j(u),1)`$. Choose the witnesses $`\omega_w`$ in the coefficient hypothesis and set $`h_\infty=\omega=(\omega_w)_{w\in V_E^\infty}`$. Fix a form $`y`$ of the required type and level satisfying the stated orthogonality for this $`h_\infty`$. The proof will show that any nonnegative uniform bound $`S`$ for $`|y|`$ can be replaced by $`S/2`$.

Put $`G=G(E,s)`$ and $`G_\infty=G_\infty(E,s)`$. Let $`d_w>0`$ be the formal degree of $`l_w`$, positive by the [positivity of the formal degree](grh_formal_degree_pos.md), and let $`\kappa(u)=\prod_w d_w\overline{\psi_w(u_w)}`$ be the type kernel on $`G_\infty`$. Since [the product kernel is a cusp kernel](grh_is_cusp_kernel_type_kernel.md), the two type kernels are cusp kernels. In particular $`\kappa`$ is integrable and its right convolution fixes $`y`$. For an archimedean kernel $`b`$ write

```math
R(b)y(x)=\int_{G_\infty}b(u)y(x(u,1))\,du.
```

The radius-one closed ball in the definition of $`v`$ contains an open neighborhood of the identity by continuity of $`r\mapsto\|r-I\|`$. The ball is compact because $`U_s`$ is closed in the finite-dimensional matrix space. The Cayley-chart measure is [a left Haar measure](grh_is_haar_measure_haar_u.md) since the sign matrix is a Hermitian involution, so the ball has positive, finite measure. Its real volume $`v`$ is therefore positive by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

We have $`m\ge\beta\ge16`$ by the size hypotheses, since $`A\ge1`$. For $`u\in G_\infty`$ define

```math
Q_0(u)=\prod_w\left(\frac{2}{\|u_w\|}\right)^{2A},\qquad Q(u)=\left(\prod_w d_w\right)Q_0(u),\qquad B=\beta^N(2\beta)^{3A}.
```

The denominators are positive by the operator norm lower bound $`\|u_w\|\ge1`$. The [operator-norm decay of the coefficient](grh_norm_ds_coeff_le_pow.md), with exponent $`4A`$, yields

```math
|\kappa(u)|\le Q(u)Q_0(u).
```

Each $`l_w`$ has the required large gap and entry bound $`L`$. Since $`2A>8k^2`$, [the tail integral bound for such norm powers](grh_gap_integral_tail_le.md) gives integrability of each local factor of $`Q`$ and bounds its integral by $`8[2000(k+L+1)^6]^{2k^2}2^{2A}`$. The formula for integrals of products against a finite product measure gives integrability of $`Q`$ and, writing $`J=\int_{G_\infty}Q(u)\,du`$, gives

```math
J\le (8\beta^{2k^2}2^{2A})^f\le\frac{m}{16\beta B^f}.
```

For the second inequality, $`16\beta\le\beta^2`$, $`B\le\beta^{N+6A}`$, and $`8\beta^{2k^2}2^{2A}\le\beta^{1+2k^2+2A}`$. Thus $`16\beta B^f(8\beta^{2k^2}2^{2A})^f\le\beta^{2+f(1+2k^2+N+8A)}`$. The exponent is at most $`2+10Af\le20A(f+1)`$ by $`1+2k^2\le A`$ and $`N< A`$. This gives the bound by the hypothesis on $`m`$.

Since the level subspace of forms consists of the right-invariant forms and [the principal level of any multiple](grh_principal_level_le_chosen_level.md) of $`\overline{\pi_G}`$ lies in the chosen level, $`y`$ has principal level $`K_n(b)`$ for every $`b\in\mathcal O_E`$ divisible by $`\overline{\pi_G}`$. This applies to $`a`$ because $`\overline{\pi_G}`$ [divides the grid-level generator](grh_pi_g_bar_dvd_grid_level_gen.md), and to $`M`$ by the [conjugate-product identity](grh_pi_g_bar_mul_star.md). The grid generator $`a`$ is nonzero, being a power of $`\overline{\pi_G}\ne0`$. Also $`M\ne0`$ because it is the product of the two primes of the data. Put $`\delta=m^{-2}`$ and $`R_0=m^{3k+2}`$. For $`x\in G`$, write $`\lambda(x)=\lambda_{V\cdot x}`$ for the [first minimum](../definitions/grh_first_minimum.md) of the [translate](../definitions/grh_space_move.md) $`V\cdot x`$ of $`V`$ by $`x`$.

Suppose first that $`\lambda(x)\ge(\delta/(MC^2))^k`$. Then

```math
R_0\lambda(x)\ge \frac{m^{k+2}}{(MC^2)^k}\ge m^2,
```

using $`0< MC^2\le\beta\le m`$, since $`M>0`$ and [the cusp constant is at least one](grh_one_le_cusp_const.md). For $`\alpha\in G_\infty(E,s\oplus1)`$ set

```math
c_\alpha(r)=\prod_w\overline{\psi'_w(\alpha_w^{-1}j(r_w)\omega_w)},\qquad
L_\alpha=\prod_w \Bigl[\bigl(2(\|\alpha_w\|\|\omega_w\|)^2\bigr)^A16^A v\Bigr].
```

Let $`r`$ be the tower exponent of $`D`$. The parameters give $`18480\mid N_0`$, and the [cyclotomic order](../definitions/grh_parameters_n1.md) is $`N_1=N_0\,3^c2^r`$ with $`c\ge5`$. Thus $`3\cdot18480=11\cdot5040`$ divides $`N_1`$. For these parameters and this exponent, the [chosen cyclotomic element](grh_is_primitive_root_zeta.md) $`\zeta\in E`$ has order $`N_1`$. Since $`5040\mid N_1`$, the element $`\zeta^{N_1/5040}`$ has order $`5040`$, as required by the [field hypothesis](../definitions/grh_stably_unram.md) of the period estimate.

Apply the [approximation of a Poincaré period by archimedean convolution](grh_norm_poincare_period_sub_le.md) to $`y`$ at $`x`$, with level generator $`a`$, placewise lower bound $`R_0`$, and real parameter $`m`$. The automorphy is part of the form condition. The uniform bound is $`S`$, the level is $`K_n(a)`$, and the placewise lower bounds are assumed. The rank, gap, and first-minimum conditions follow from the hypotheses and the displayed inequality. The real parameter satisfies $`f\le m`$ and $`10\le m`$. This gives integrability of $`c_\alpha`$ and bounds the difference between the Poincaré period and $`\nu R(c_\alpha)y(x)`$ by $`\nu L_\alpha S(10/m)`$, where $`\nu`$ is the real Haar volume of $`K_n(a)`$.

To identify the period, write $`X_{\gamma,h}=\iota(x)^{-1}\gamma\iota(h)`$ for $`\gamma\in\Gamma_W`$ and $`h\in G`$. The period integrates $`y(h)`$ times the sum over $`\gamma`$ whose summand is the product of the indicator of $`K_{n^+}(a)`$ at $`(X_{\gamma,h})_f`$ and

```math
\prod_w\overline{\psi'_w\bigl(\alpha_w^{-1}(X_{\gamma,h})_{\infty,w}\omega_w\bigr)}.
```

Use the [existence of a level-fixed Poincaré series for a cusp kernel](grh_exists_kernel_form.md) on $`W`$ with the type kernel of $`l'`$, the level $`K_{n^+}(a)`$, and the parameter $`(\iota(x)(\alpha,1))^{-1}`$. The level is a level subgroup by nonvanishing of $`a`$. For the resulting test form $`\phi`$, evaluate its conjugate at $`\iota(h)(\omega,1)`$. The argument in its kernel sum is then $`(\alpha^{-1},1)X_{\gamma,h}(\omega,1)`$. The finite component is unchanged, and the archimedean factors are exactly those displayed above multiplied by the product of the formal degrees of $`l'_w`$. This product is positive by the positivity of the formal degree. Pulling this nonzero scalar out of the pointwise sum and the integral identifies the Poincaré period times that scalar with the conjugate of the Petersson pairing in the hypothesis. Here multiplication by a nonzero scalar preserves summability and integrability, so the identification holds in all cases by items 16 and 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The period is therefore zero. The subgroup $`K_n(a)`$ is compact and open because $`a\ne0`$, so its Haar measure is finite and positive. Thus $`\nu>0`$ by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md), and we obtain

```math
|R(c_\alpha)y(x)|\le L_\alpha S\frac{10}{m}.
```

Set $`c=c_\omega`$. For any $`u\in G_\infty`$ choose $`\alpha=j(u)\omega`$. Then $`c_\alpha(r)=c(u^{-1}r)`$, so left invariance of Haar measure gives $`R(c_\alpha)y(x)=R(c)y(x(u,1))`$. The operator norm of a block-diagonal matrix and $`\|u_w\|\ge1`$ give $`\|j(u_w)\|=\|u_w\|`$. Thus $`\|\alpha_w\|\|\omega_w\|\le\beta\|u_w\|`$. In consequence,

```math
\begin{aligned}
|\kappa(u) R(c)y(x(u,1))|
&\le Q(u)Q_0(u)\left(\prod_w\bigl[(32\beta^2)^A\|u_w\|^{2A}v\bigr]\right) S\frac{10}{m}\\
&\le Q(u)\bigl((2\beta)^{3A}v\bigr)^f S\frac{10}{m}.
\end{aligned}
```

Indeed each factor $`(2/\|u_w\|)^{2A}`$ cancels the corresponding norm power and leaves $`(128\beta^2)^A\le(2\beta)^{3A}`$, since $`\beta\ge16`$.

The integrand in the two convolution variables is measurable by continuity of the group operations and measurability of the kernels and $`y`$. It is dominated by $`S|\kappa(u)||c(r)|`$, which is integrable for the product measure. The archimedean Haar measure is $`\sigma`$-finite because the group is a finite product of closed matrix groups exhausted by compact norm balls. Thus [Fubini's theorem](../library/folland_real_analysis/assets/lib_fubini_tonelli.md) interchanges the $`u`$ and $`r`$ integrals. The inner $`u`$ integral after the interchange is $`\int\kappa(u)y(x(u,1)(r,1))\,du`$. Since $`y`$ is a form of type $`\kappa`$ and $`\kappa`$ is a cusp kernel, [the translation formula for convolutions of forms](grh_gap_real_conv_translate.md) gives $`\overline{\kappa(r)}y(x)/\kappa(1)`$.

At every $`w`$, $`l_w`$ is a doubled Harish–Chandra parameter on the finite signed index set $`n`$, so [the identity-value formula for the coefficient](grh_ds_coeff_one.md) gives $`\psi_w(1)=1`$. At the identity the quotient has the same squared $`K`$-type norm in numerator and denominator, and [positivity of the squared](grh_k_type_norm_sq_pos.md) $`K`$-type norm applies to the integral lowest $`K`$-type weight. Hence $`\kappa(1)=\prod_w d_w>0`$, and $`\overline{\kappa(r)}/\kappa(1)=\prod_w\psi_w(r_w)`$.

The [analyticity of the coefficients at unitary matrices](grh_gap_analytic_at_ds_coeff.md), applied to $`l_w`$ on $`U_s`$ and $`l'_w`$ on $`U_{s\oplus1}`$, makes each local product below continuous. The coefficient of $`l'_w`$ has modulus at most one by the [uniform bound for the coefficient](grh_norm_ds_coeff_le_one.md) and its assumed large gap. The decay bound with exponent $`4A`$ and $`\|r\|\ge1`$ give $`|\psi_w(r)|\le 2^{2A}(2/\|r\|)^{2A}`$, which is $`2^{2A}/d_w`$ times the integrable local factor of $`Q`$. Thus the local products are integrable, and the product-measure formula gives

```math
\int\kappa(u)R(c)y(x(u,1))\,du
=y(x)\prod_w\int_{U_s}\psi_w(r)\overline{\psi'_w(\omega_w^{-1}j(r)\omega_w)}\,dr.
```

Taking absolute values and applying the coefficient hypothesis place by place yields

```math
|y(x)|(v/\beta^N)^f
\le J\bigl((2\beta)^{3A}v\bigr)^f S\frac{10}{m}
\le (v/\beta^N)^f\frac{10}{16\beta}S.
```

The factor $`(v/\beta^N)^f`$ is positive. Canceling it gives $`|y(x)|\le S/2`$.

Now suppose $`\lambda(x)<(\delta/(MC^2))^k`$. Let $`u\in G_\infty`$ have distance at most $`\delta`$ from the identity. The induced matrix metrics and the product metric give $`\|u_w-I\|\le\delta`$ for every $`w`$. Since [inversion conjugates the coefficient](grh_ds_coeff_inv.md), the difference between $`\overline{\psi_w(u_w^{-1}r_w)}`$ and $`\overline{\psi_w(r_w)}`$ is the difference between $`\psi_w(r_w^{-1}u_w)`$ and $`\psi_w(r_w^{-1})`$. By [the bound for differences of values of the coefficient near the identity](grh_gap_norm_ds_coeff_sub_le.md) its absolute value is at most $`100(k+L+1)^5\delta\le\beta\delta`$. Each coefficient has modulus at most one. For $`p(r)=\prod_w\overline{\psi_w(r_w)}`$, telescoping the product one factor at a time therefore gives

```math
|p(u^{-1}r)-p(r)|\le f\beta\delta\le(\beta/m)^2.
```

The exponent-$`4A`$ decay bound also gives $`|p(z)|\le Q_0(z)^2`$. If $`D_r=|p(u^{-1}r)-p(r)|`$, the triangle inequality gives $`D_r\le Q_0(u^{-1}r)^2+Q_0(r)^2\le(Q_0(u^{-1}r)+Q_0(r))^2`$. Multiplying the two bounds for $`D_r`$ and taking square roots shows that

```math
|\kappa(u^{-1}r)-\kappa(r)|\le (\beta/m)\bigl(Q(u^{-1}r)+Q(r)\bigr).
```

Use $`R(\kappa)y=y`$ at $`x(u,1)`$ and $`x`$, and in the first integral substitute $`r=uz`$ for its integration variable $`z`$. Left invariance of Haar measure gives

```math
y(x(u,1))-y(x)=\int[\kappa(u^{-1}r)-\kappa(r)]y(x(r,1))\,dr.
```

Both terms are integrable by the integrability of $`\kappa`$, Haar invariance, and the bounded measurability of $`y`$. Applying the preceding bound and Haar invariance to the integrals of $`Q`$ gives

```math
|y(x(u,1))-y(x)|\le 2(\beta/m)JS\le\frac{S}{8B^f}\le\frac{S}{2}.
```

We can now apply the [bound for a form at a point with small first minimum](grh_norm_le_of_first_minimum_lt.md) with principal level $`M`$, cyclotomic conductor $`N_1d`$, radius $`\delta`$, and oscillation bound $`S/2`$. The conductor is nonzero and [belongs to the different](grh_cyclo_conductor_mem_different.md). The kernel is a cusp kernel, $`0<\delta\le1`$, and the strict minimum condition is the case under consideration. The lemma gives $`|y(x)|\le S/2`$.

The two cases cover every $`x`$, so each nonnegative uniform bound $`S`$ is halved. The form condition provides an initial finite bound, which can be taken nonnegative. Iterating the halving and letting the number of iterations tend to infinity gives $`|y(x)|=0`$ for every $`x`$, by the maximum principle by halving upper bounds. Hence the underlying function of $`y`$ is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/RowsReached.lean#L67-L135)

```lean
/-- Under gap, size and matrix coefficient bounds there is a real g such that a form y of type l,
principal level `Data.chosenLevel`, on V vanishes if orthogonal to x ↦ φ((x⊕1)g) for all φ of type
l′, level K(`Data.gridLevelGen`), on V ⊕ ⟨1⟩. -/
lemma eq_zero_of_petersson_restrict_eq_zero {P : Parameters} {D : Data P} (n : Type) [Fintype n]
  [Nonempty n] {s : n → ℤˣ} {V : Space D.E n s} (A : ℕ) {L N : ℕ} (β : ℝ) {m : ℝ} {t :
  n ⊕ Unit → ℤˣ} {l : _ → HCParam s} {l' : _ → HCParam t} {e : s ⊕ᵥ 1 = t} (hg : ∀ w,
  (l w).HasLargeGap (4 * A)) (hg' : ∀ w, (l' w).HasLargeGap (2 * A)) (hl : ∀ w i, |l w i| ≤ L)
  (hA : 8 * (Fintype.card n + 1) ^ 2 < A) (hN : N < A) (hA' : 2 * D.f * (Fintype.card n + 1) + 2 ≤
  A) (hc : D.gProd * cuspConst D.E n D.cycloConductor ^ 2 ≤ β) (hβ : 2000 *
  (Fintype.card n + L + 1) ^ 6 ≤ β) (fβ : D.f ≤ β) (hm : β ^ (20 * A * (D.f + 1)) ≤ m) (hR : ∀ w,
  m ^ (3 * Fintype.card n + 2) ≤ ‖Φ w D.gridLevelGen.val‖) (H : ∀ w, ∃ ω : USign _, ‖ω.1.1‖ ^ 2 ≤ β
  ∧ volume.real {r : USign s | ‖r.1.1 - 1‖ ≤ 1} ≤ β ^ N * ‖∫ r : USign s, (l w).dsCoeff r * conj
  ((toHCParam (s ⊕ᵥ 1) (l' w)).dsCoeff (ω⁻¹ * inl s 1 r * ω).1.1)‖) : ∃ g, ∀ y ∈ levelSpace
  (V.formRep (typeKernel l s)) D.chosenLevel, (∀ φ ∈ levelSpace (((V.sum (signedSpace ..)).reindex
  (.refl _) e).formRep (typeKernel l' t)) (principalLevel _ D.gridLevelGen), V.petersson y
  (fun x ↦ φ (G.reindex (.refl _) e (.sum (x, 1)) * (g, 1))) = 0) → y.1 = 0 := by
  choose ω c H using H
  obtain ⟨rfl, b : 16 ≤ β, ke⟩ := e, hβ.trans' (mod_cast by lia), isCuspKernel_typeKernel hg
  obtain ⟨bm : β ≤ m, r : 2 ≤ β⟩ := by grw [← hm]; bound, by bound
  set v := Measure.real ..
  choose p I J using fun w ↦ And.intro (norm_dsCoeff_le_pow (hg w) (by bound))
    (integral_tail_le (hl w) (2 * A) (by lia))
  obtain ⟨_, _ : 0 < v, I : Integrable _ volume, J⟩ := b.trans bm, ENNReal.toReal_pos
    (measure_sublevel_ne_zero _) (measure_ball_ne_top_of_isProperMap _ .monoidHom_id _),
    .fintype_prod I, ((integral_fintype_prod_volume_eq_prod _).trans_le
    (prod_le_prod₀ (by delta formalDegree; positivity [·, ·]) fun w _ ↦ J w)).trans (c :=
    m / (16 * β) / (β ^ N * (2 * β) ^ (3 * A)) ^ D.f) (by
    grw [← hm, hβ, b, (by bound : 8 ≤ β), r]
    simp [field, ← pow_mul, ← pow_add, ← pow_succ', ← sq]; gcongr <;> nlinarith)
  refine ⟨ω, fun ⟨y, hy⟩ hK h0 ↦ have k a (h : _ ∣ a) :=
      (mem_levelSpace_formRep_iff.1 hK · <| D.principalLevel_le_chosenLevel h ·)
    funext (norm_le_zero_iff.1 <| le_of_halving hy.2.choose_spec le_rfl (fun S _ hS x ↦ .inl
    ((le_or_gt ..).elim (fun z ↦ ?_)
      (IsForm.norm_le_of_firstMinimum_lt hy ke P.cycloConductor_mem_different NeZero.out (k _ ⟨_,
    D.piGBar_mul_star.symm⟩) (δ := m⁻¹ ^ 2) (by bound) (by bound) · fun u h ↦ ?_))) ·)⟩
  · have F α := (norm_poincare_period_sub_le hy.1 hS Fact.out (k _ D.piGBar_dvd_gridLevelGen) hR hA'
      hA hg' (by bound) x (by
      grw [← z, hc, bm] <;> simp [field, div_pow, NeZero.pos, (one_le_cuspConst ..).trans_lt']
      ring_nf; rfl) (fβ.trans bm) (by bound) ω α).imp_right (·.trans_eq' (congrArg (‖· - _‖)
      ((exists_kernel_form _ (isCuspKernel_typeKernel hg') (G.sum (x, 1) * (α, 1))⁻¹ _).elim fun Q
      hQ ↦ by simpa [↓conj_petersson, hQ, petersson, tsum_mul_left, ↓tsum_mul_right] using!
      congrArg conj (h0 _ Q.2))))
    have T := (congrArg _ (integral_mul_realConv hy.isBoundedMeasurable (F ω).1 ke.1.2
      (x * ⟨·, 1⟩))).ge.trans (norm_integral_le_of_norm_le
      (I.mul_const (((2 * β) ^ (3 * A) * v) ^ D.f * S * 10 / m)) (.of_forall fun u ↦ ?_))
    · simp_rw [hy.realConv_translate ke, ← mul_assoc, integral_mul_const, norm_mul] at T
      nth_grw 1 [J, (congrArg _ (funext ?_)).trans (integral_fintype_prod_volume_eq_prod _)] at T
      grw [norm_prod, ← (div_le_iff₀' (by bound)).2 (H _)] at T
      simp [field, mul_pow] at T; nlinarith
      simp [field]
    obtain ⟨F, _⟩ := (F (inl .. ∘ u * ω)).2, (le_prod_opNorm u).1
    rw [realConv, ← integral_mul_left_eq_self _ u] at F
    simp [measureReal_pos_of_isLevel, realConv, Subgroup.coe_mul] at F ⊢
    grw [F, p, b, norm_mul_le]; simp [← sq]; grw [c]
    simp [field, div_pow, prod_pow, one_le_norm]; linear_combination
  have j g := hy.isBoundedMeasurable.integrable_mul_comp ke.1.2 (g * ⟨·, 1⟩)
  grw [← hy.3 ke.1.2, realConv, realConv, ← integral_mul_left_eq_self _ u⁻¹, ← integral_sub
    ((j _).comp_mul_left _) (j _), norm_integral_le_of_norm_le (((I.comp_mul_left u⁻¹).add
    I).mul_const (β / m * S)) (.of_forall fun r ↦ ?_), integral_mul_const, integral_add'
    (I.comp_mul_left _) I, (integral_mul_left_eq_self ..).trans_le J, J, div_le_self]
  field_simp; linarith; any_goals bound
  simp [← mul_sub, ← sub_mul, ← mul_add]
  grw [hS, ← mul_assoc]; gcongr
  nth_grw 1 [← sq_le_sq₀, sq, (?_ : ‖_‖ ≤ β * (β * m⁻¹ ^ 2)), norm_sub_le]
  simp; grw [p, p, ← sub_nonneg]; simp_rw [prod_pow]; ring_nf
  any_goals positivity
  apply ((ContinuousMultilinearMap.mkPiAlgebra ℂ _ ℂ).norm_image_sub_le ..).trans
  gcongr
  grw [fβ, pow_le_one₀] <;> simp [pi_norm_le_iff_of_nonempty, norm_dsCoeff_le_one]
  simp_rw [pi_norm_le_iff_of_nonempty, Pi.sub_apply, ← dsCoeff_inv, _root_.mul_inv_rev, inv_inv]
  intro
  grw [norm_dsCoeff_sub_le (hl _), ← dist_eq_norm, ← hβ, ← h, ← dist_le_pi_dist u 1 ‹_›]; bound
```
