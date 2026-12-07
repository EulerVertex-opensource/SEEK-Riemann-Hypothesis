---
type: lemma
title: "Fourier coefficients of a theta lift as a sum of unfolded terms"
status: draft
source:
  kind: note
depends_on: [grh_gap_is_dual_family_rat_matrices, grh_gap_has_sum_theta_mixed_term, grh_gap_source_term_radical_elt, grh_gram_at_point_eq_map, grh_continuous_pair_weil, lib_adele_fundamental_domain_volume]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_aut_char, grh_space_hom, grh_g, grh_pair_theta, grh_theta_term, grh_space_quot_measure, grh_quot_mean, grh_std_add_char, grh_is_dual_family_2, grh_pair_weil, grh_heis_rep, grh_splitting_zero_term, grh_space_theta, grh_to_adele_2, grh_std_form_2, grh_k_adelic, grh_mat_to_vec]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.centreCoeff_integral_eq_tsum"
  module: "Lib.Weil.DualPair.FourierCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/FourierCoefficient.lean"
  lines: "147-158"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ with distinguished element $`\jmath`$. Let $`n,n_0,m,p`$ be finite index sets, $`W`$, $`W_0`$, $`V`$ [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$, $`s_0`$, $`t`$ on $`n`$, $`n_0`$, $`m`$, with Gram matrices $`J_W`$, $`J_V`$, and $`D\in\mathrm{Spl}_p(W,W_0)`$ a [splitting](../definitions/grh_splitting.md). Let $`a,b\in\widehat{[U(1)]}`$ be [automorphic characters](../definitions/grh_aut_char.md), $`f\in\mathcal S(\mathrm{Hom}(W,V))`$ a vector in the vacuum model of the [Hom space](../definitions/grh_space_hom.md), $`g\in G(E,s)`$, and $`y\colon G(E,t)\to\mathbb C`$, where $`G(E,\cdot)`$ is the [adelic unitary group](../definitions/grh_g.md). Write $`\theta^{W,V}_{a,b}(f)`$ for the [pair theta kernel](../definitions/grh_pair_theta.md), $`\theta^D(x;g,h)`$ for the [theta kernel term](../definitions/grh_theta_term.md) of a rational $`m\times p`$ matrix $`x`$, and $`\mu_V`$ for the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G(E,t)`$. For a function $`F`$ on $`G(E,s)`$ and a $`p\times p`$ matrix $`T`$ over $`E`$, write $`F^D_T(g)`$ for the Fourier coefficient of $`F`$ along the centre of the radical of $`D`$: the [mean](../definitions/grh_quot_mean.md) over adelic $`p\times p`$ matrices $`u`$ modulo the rational matrices of $`\psi_E(\mathrm{tr}(Tu))\,F(\mathsf z_D(u)g)`$, where $`\psi_E`$ is the [standard additive character](../definitions/grh_std_add_char.md) and $`\mathsf z_D(u)`$ is the element of the centre of the unipotent radical of the stabiliser of the isotropic frame $`k`$ of $`D`$ whose matrix is $`1+k_{\mathbb A}(u-u^*)\,C_l`$ (with $`k_{\mathbb A}`$ and $`C_l`$ the adelic frame and coordinate matrices of $`D`$). Write

```math
\Theta(y)(g')=\int_{G(E,t)}\theta^{W,V}_{a,b}(f)(g',h)\,y(h)\,d\mu_V(h)\qquad(g'\in G(E,s))
```

for the lift of $`y`$. Assume that $`y`$ is continuous and that $`D`$ has integrable terms for $`(V,a,b,f,g,y)`$, that is,

```math
\int_{G(E,t)}\sum_{x\in\mathrm{Mat}_{m\times p}(E)}\bigl|\theta^D(x;g,h)\,y(h)\bigr|\,d\mu_V(h)<\infty.
```

Then for every $`p\times p`$ matrix $`\beta`$ over $`E`$,

```math
\Theta(y)^D_{\jmath\beta}(g)=\sum_{\substack{x\in\mathrm{Mat}_{m\times p}(E)\\ x^*J_Vx=\beta}}\int_{G(E,t)}\theta^D(x;g,h)\,y(h)\,d\mu_V(h),
```

where the sum is the unconditional sum (zero if the family is not summable) and each integral is zero if its integrand is not integrable.

## Proof

**Notation.** Write $`\iota\colon E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md), applied entrywise, and $`x_{\mathbb A}=\iota(x)`$. Let $`L=\mathrm{Mat}_p(E)\subseteq B=\mathrm{Mat}_p(\mathbb A_E)`$, and let $`Q=B/L`$. For $`M\in\mathrm{Mat}_p(E)`$ and $`u\in B`$ put

```math
\chi_M(u)=\psi_E\bigl(\mathrm{tr}(M_{\mathbb A}u)\bigr).
```

By the definition of the Fourier coefficient, $`F^D_T(g)`$ is the [mean](../definitions/grh_quot_mean.md) over $`Q`$ of $`u\mapsto\chi_T(u)F(\mathsf z_D(u)g)`$. By [the dual-family lemma for trace characters](grh_gap_is_dual_family_rat_matrices.md) (with both index sets equal to $`p`$), $`(\chi_M)_{M\in\mathrm{Mat}_p(E)}`$ is a [dual family](../definitions/grh_is_dual_family_2.md) for $`L`$. In particular each $`\chi_M`$ is continuous, $`L`$-periodic and of modulus one; $`\chi_{M+M'}=\chi_M\chi_{M'}`$; and $`\chi_M\equiv1`$ only for $`M=0`$. The quotient $`Q\cong(\mathbb A_E/E)^{p\times p}`$ is compact, because $`\mathbb A_E/E`$ is compact by [the fundamental-domain theorem for the adeles](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md). We write $`\mu_Q`$ for its Haar probability measure. The set $`X=\mathrm{Mat}_{m\times p}(E)`$ is countable. Put

```math
c_x=\int_{G(E,t)}\theta^D(x;g,h)\,y(h)\,d\mu_V(h)\qquad(x\in X).
```

**Claim 1 (exchange of sum and integral).** Let $`\mu`$ be a measure, $`Y`$ a countable set and $`(k_x)_{x\in Y}`$ measurable complex functions with $`\int\sum_x|k_x|\,d\mu<\infty`$. Then each $`k_x`$ is integrable, $`\sum_x\int k_x\,d\mu`$ converges absolutely, and $`\sum_x\int k_x\,d\mu=\int\sum_xk_x\,d\mu`$.

*Proof.* By monotone convergence, $`\sum_x\int|k_x|\,d\mu=\int\sum_x|k_x|\,d\mu<\infty`$. So each $`k_x`$ is integrable and $`\sum_x|\int k_x|\le\sum_x\int|k_x|<\infty`$. The function $`K=\sum_x|k_x|`$ is integrable, hence finite $`\mu`$-a.e., and there $`\sum_xk_x`$ converges absolutely. Enumerate $`Y`$ as $`x_1,x_2,\dots`$ (finite $`Y`$ is trivial). The partial sums $`\sum_{i\le N}k_{x_i}`$ are dominated by $`K`$ and converge a.e. to $`\sum_xk_x`$. Dominated convergence gives $`\sum_{i\le N}\int k_{x_i}\to\int\sum_xk_x`$. Absolute convergence makes the sum independent of the enumeration. $`\square`$

**Claim 2 (expansion of the theta kernel).** For all $`g'\in G(E,s)`$ and $`h\in G(E,t)`$, the family $`(\theta^D(x;g',h))_{x\in X}`$ is summable, with

```math
\theta^{W,V}_{a,b}(f)(g',h)=\sum_{x\in X}\theta^D(x;g',h).
```

*Proof.* Put $`H=\mathrm{Hom}(W,V)`$ and $`H_0=\mathrm{Hom}(W_0,V)`$. By the definition of the [theta kernel term](../definitions/grh_theta_term.md), $`\mathrm{Hom}(D,V)`$ is a splitting of $`H`$ over $`H_0`$ indexed by $`m\times p`$, and its $`\ell`$-frame is $`\ell_H=1\otimes(l^*J_W)^{\mathsf T}`$. By the definition of the [Hom space](../definitions/grh_space_hom.md), $`x_H^{-1}=x_V^{-1}\otimes x_W^{\mathsf T}`$. Hence

```math
\tilde\ell_H=x_H^{-1}(\ell_H)_{\mathbb A}=x_V^{-1}\otimes\bigl((l^*J_W)_{\mathbb A}x_W\bigr)^{\mathsf T}.
```

With the Kronecker convention $`(A\otimes B)_{(i,j),(k,l)}=A_{ik}B_{jl}`$ and the [vectorization](../definitions/grh_mat_to_vec.md) $`\mathrm{vec}(Y)_{(i,j)}=Y_{ij}`$, one has $`(A\otimes B)\mathrm{vec}(Y)=\mathrm{vec}(AYB^{\mathsf T})`$. Hence, for $`x\in X`$,

```math
\tilde\ell_H\mathrm{vec}(x_{\mathbb A})=\mathrm{vec}\bigl(x_V^{-1}x_{\mathbb A}\,(l^*J_W)_{\mathbb A}x_W\bigr).
```

From $`x_W^*(J_W)_{\mathbb A}x_W=J_{s,\mathbb A}`$ we get $`(x_W^{-1})^*J_{s,\mathbb A}=(J_W)_{\mathbb A}x_W`$. Therefore $`\tilde k^\vee=\tilde\ell^{\,*}J_{s,\mathbb A}=l_{\mathbb A}^*(x_W^{-1})^*J_{s,\mathbb A}=(l^*J_W)_{\mathbb A}x_W`$, and so $`\tilde\ell_H\mathrm{vec}(x_{\mathbb A})=\mathrm{vec}(x_V^{-1}x_{\mathbb A}\tilde k^\vee)`$. Now apply [the mixed-term expansion of the theta functional](grh_gap_has_sum_theta_mixed_term.md) to the splitting $`\mathrm{Hom}(D,V)`$ and the vector $`\phi=\omega_{a,b}(g',h)f\in\mathcal S(H)`$, identifying $`E^{m\times p}`$ with $`X`$ through $`\mathrm{vec}`$. The family

```math
x\longmapsto\theta_{H_0}\Bigl(Z_{\mathrm{Hom}(D,V)}\bigl(\varrho_H(\mathrm{vec}(x_V^{-1}x_{\mathbb A}\tilde k^\vee))\phi\bigr)\Bigr)=\theta^D(x;g',h)
```

is summable with sum $`\theta_H(\phi)`$. By the definition of the [pair theta kernel](../definitions/grh_pair_theta.md), $`\theta_H(\phi)=\theta^{W,V}_{a,b}(f)(g',h)`$. $`\square`$

**Claim 3 (action of the radical centre).** For $`u\in B`$, $`x\in X`$, $`g'\in G(E,s)`$ and $`h\in G(E,t)`$,

```math
\theta^D(x;\mathsf z_D(u)g',h)=\chi_{-\jmath\,x^*J_Vx}(u)\,\theta^D(x;g',h).
```

*Proof.* Let $`\mathsf n_D(c,z)`$ be the radical element of [the radical-element lemma](grh_gap_source_term_radical_elt.md), and put $`z=-\iota(2\jmath)u`$. The [Weil datum](../definitions/grh_weil_data.md) gives $`\bar\jmath=-\jmath`$, so $`z^*=-\iota(2\bar\jmath)u^*=\iota(2\jmath)u^*`$ and $`\tfrac12\iota(\jmath)^{-1}(z+z^*)=u^*-u`$. With $`c=0`$ the matrix of $`\mathsf n_D(0,z)`$ is therefore $`1-\tilde k(u^*-u)\tilde\ell^\vee=1+\tilde k(u-u^*)\tilde\ell^\vee`$. This is the matrix of $`\mathsf z_D(u)`$, since $`k_{\mathbb A}`$ and $`C_l`$ in the statement are the adelic frame $`\tilde k`$ and the coordinate matrix $`\tilde\ell^\vee`$ of $`D`$. Elements of $`G(E,s)`$ are determined by their matrices, so $`\mathsf z_D(u)=\mathsf n_D(0,z)`$. The [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) is multiplicative and $`(\mathsf z_D(u),1)(g',h)=(\mathsf z_D(u)g',h)`$, so

```math
\omega_{a,b}(\mathsf z_D(u)g',h)f=\omega_{a,b}(\mathsf z_D(u),1)\,\phi,\qquad\phi=\omega_{a,b}(g',h)f.
```

Put $`x'=x_V^{-1}x_{\mathbb A}`$. The radical-element lemma with $`c=0`$ and $`T=V`$ (signs $`t`$) gives

```math
(\omega_{a,b}(\mathsf n_D(0,z),1)\phi)[x']_{D,V}=\psi_E\bigl(\tfrac12\mathrm{tr}(z\,x'^*J_{t,\mathbb A}x')\bigr)\,\varrho(0)\bigl(\phi[x']_{D,V}\bigr).
```

The [Heisenberg operator](../definitions/grh_heis_rep.md) $`\varrho(0)`$ is the identity, since, writing $`\beta_{\mathrm{Heis}}`$ for the Heisenberg bicharacter, we have $`\varrho(y)\phi_0(w)=\beta_{\mathrm{Heis}}(y,w)\phi_0(w-y)`$ and $`\beta_{\mathrm{Heis}}(0,\cdot)=1`$. By [the Gram identity in adelic coordinates](grh_gram_at_point_eq_map.md), $`x'^*J_{t,\mathbb A}x'=(x^*J_Vx)_{\mathbb A}`$. Since $`\tfrac12\cdot(-2\jmath)=-\jmath`$ and $`\mathrm{tr}(PR)=\mathrm{tr}(RP)`$,

```math
\tfrac12\mathrm{tr}\bigl(z\,(x^*J_Vx)_{\mathbb A}\bigr)=-\mathrm{tr}\bigl(\iota(\jmath)\,u\,(x^*J_Vx)_{\mathbb A}\bigr)=\mathrm{tr}\bigl((-\jmath\,x^*J_Vx)_{\mathbb A}\,u\bigr).
```

So $`(\omega_{a,b}(\mathsf z_D(u)g',h)f)[x']_{D,V}=\chi_{-\jmath x^*J_Vx}(u)\,\phi[x']_{D,V}`$. The [theta functional](../definitions/grh_space_theta.md) $`\theta_{H_0}`$ is linear. Applying it and the definition of $`\theta^D`$ gives the claim. $`\square`$

**Claim 4 (mean of a trigonometric series).** Let $`\xi\colon X\to\mathrm{Mat}_p(E)`$, let $`S=\{x:\xi(x)=0\}`$, and let $`(c_x)_{x\in X}`$ be absolutely summable. Then the mean over $`Q`$ of $`u\mapsto\sum_x\chi_{\xi(x)}(u)c_x`$ equals $`\sum_{x\in S}c_x`$.

*Proof.* Each $`\chi_M`$ is continuous and $`L`$-periodic, so it descends to a continuous function $`\bar\chi_M`$ on $`Q`$. First, $`\int_Q\bar\chi_M\,d\mu_Q`$ is $`1`$ if $`M=0`$ and $`0`$ otherwise. If $`M=0`$, then $`\chi_0=\chi_0\chi_0`$ with $`|\chi_0|=1`$, so $`\chi_0\equiv1`$. If $`M\ne0`$, pick $`a\in B`$ with $`\chi_M(a)\ne1`$. Translation invariance of $`\mu_Q`$ and the identity $`\chi_M(q+a)=\chi_M(q)\chi_M(a)`$ for $`q\in B`$ give $`\int\bar\chi_M=\chi_M(a)\int\bar\chi_M`$, so $`\int\bar\chi_M=0`$. The series $`\sum_x\chi_{\xi(x)}c_x`$ is $`L`$-periodic and converges uniformly (it is dominated by $`\sum_x|c_x|`$), so the mean is the integral over $`Q`$ of the descended series. Moreover $`\sum_x\int_Q|\bar\chi_{\xi(x)}c_x|\,d\mu_Q=\sum_x|c_x|<\infty`$, so by Claim 1 (for $`\mu_Q`$) the integral may be taken termwise:

```math
\int_Q\sum_x\bar\chi_{\xi(x)}c_x\,d\mu_Q=\sum_xc_x\int_Q\bar\chi_{\xi(x)}\,d\mu_Q=\sum_{x\in S}c_x.\qquad\square
```

**Assembly.** For $`h\in G(E,t)`$ and $`x\in X`$, put $`k_x(h)=\theta^D(x;g,h)\,y(h)`$. By [continuity of the Weil action](grh_continuous_pair_weil.md), $`h\mapsto\omega_{a,b}(g',h)f`$ is continuous into $`\mathcal S(H)`$. The maps $`\varrho_H(\cdot)`$, $`Z_{\mathrm{Hom}(D,V)}`$ and $`\theta_{H_0}`$ are continuous linear. So $`h\mapsto\theta^D(x;g',h)`$ is continuous, and since $`y`$ is continuous, $`h\mapsto\theta^D(x;g',h)y(h)`$ is continuous and hence measurable, for every $`g'`$. By hypothesis, $`\int\sum_x|k_x|\,d\mu_V<\infty`$. So by Claim 1 every $`c_x=\int k_x\,d\mu_V`$ is a genuine integral and $`(c_x)_{x\in X}`$ is absolutely summable.

Fix $`u\in B`$ and put $`g_u=\mathsf z_D(u)g`$. By Claim 3 and $`|\chi_M|=1`$, $`|\theta^D(x;g_u,h)y(h)|=|k_x(h)|`$, so

```math
\int\sum_x\bigl|\theta^D(x;g_u,h)\,y(h)\bigr|\,d\mu_V(h)=\int\sum_x|k_x|\,d\mu_V<\infty.
```

By Claim 2, for every $`h`$ the family $`(\theta^D(x;g_u,h))_x`$ is summable with sum $`\theta^{W,V}_{a,b}(f)(g_u,h)`$. Multiplying by $`y(h)`$ and then applying Claim 1 and Claim 3, we get

```math
\Theta(y)(g_u)=\int\sum_x\theta^D(x;g_u,h)\,y(h)\,d\mu_V(h)=\sum_x\int\theta^D(x;g_u,h)\,y(h)\,d\mu_V(h)=\sum_x\chi_{-\jmath x^*J_Vx}(u)\,c_x .
```

Put $`\xi(x)=-\jmath\,x^*J_Vx+\jmath\beta`$. Multiplying by $`\chi_{\jmath\beta}(u)`$ and using $`\chi_{M+M'}=\chi_M\chi_{M'}`$, we get, for every $`u\in B`$,

```math
\chi_{\jmath\beta}(u)\,\Theta(y)(\mathsf z_D(u)g)=\sum_{x\in X}\chi_{\xi(x)}(u)\,c_x .
```

The two functions of $`u`$ are equal everywhere, so they have the same mean over $`Q`$. The mean of the left side is $`\Theta(y)^D_{\jmath\beta}(g)`$ by definition. Since $`\jmath\ne0`$ (Weil datum), $`\xi(x)=\jmath(\beta-x^*J_Vx)`$ vanishes if and only if $`x^*J_Vx=\beta`$. So Claim 4 shows that the mean of the right side is $`\sum_{x^*J_Vx=\beta}c_x`$, which is the right side of the statement. $`\blacksquare`$

## Formalization

```lean
lemma centreCoeff_integral_eq_tsum β (hy : Continuous y := by fun_prop) :
  D.centreCoeff (H.j • β) (∫ h, pairTheta W V a b f ⟨·, h⟩ * y h ∂V.quotMeasure) g = ∑' x :
  {x | xᴴ * V.J * x = β}, ∫ h, (delta% D.thetaTerm V a b f g x.1 h) * y h ∂V.quotMeasure :=
```
