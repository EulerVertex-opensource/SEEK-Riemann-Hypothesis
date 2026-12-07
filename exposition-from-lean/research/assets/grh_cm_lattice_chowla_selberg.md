---
type: lemma
title: "Chowla–Selberg normalization of the conjugate CM lattices"
status: draft
source:
  kind: note
depends_on: [grh_gal_conjugate, grh_class_group_sq_bijective, grh_exists_lattice_module_eq_scaled_ideal_mul, grh_cm_lattice_exists_lattice_module_eq_scaled_ideal, grh_norm_disc_eq_one, grh_cm_lattice_norm_le_one_of_isogeny, grh_conj_isogeny_mem_lattice, grh_kronecker_limit, lib_weierstrass_wp_prime_zeros, lib_weierstrass_differential_equation, lib_weierstrass_discriminant_nonzero, lib_decomposition_primes_quadratic_field, lib_ideal_lattice_covolume, lib_norm_of_principal_ideal, lib_dirichlet_l_log_derivative, lib_quadratic_reciprocity]
uses_definitions: [grh_cm_lattice, grh_chowla_selberg_const, grh_scaled_ideal, grh_is_isogeny, grh_entire_l, grh_padic_place]
tags: [lean, filled-from-lean, cm-theta]
formal:
  system: lean4
  decl: "CMLattice.chowla_selberg"
  module: "Lib.CM.FormalGroup.FormalHeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/FormalGroup/FormalHeight.lean"
  lines: "82-84"
---

## Statement

Let $`d`$ be a prime with $`d\equiv7\pmod 8`$, let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, and let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$. Then there is $`u\in\mathbb C`$ such that

1. $`|\iota_p(u)|=1`$ for every prime $`p`$ and every ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$, and
2. for every field automorphism $`\sigma`$ of $`\mathbb C`$ fixing $`K`$ pointwise,

   $`\displaystyle \mathrm{area}(C^\sigma)\,|\sigma(u)|^2=\pi\exp\bigl(C_{\mathrm{CS}}(d)\bigr)\,\frac{2\pi}{\sqrt d},`$

where $`C^\sigma`$ is the [chosen Galois conjugate](grh_gal_conjugate.md) of $`C`$, the area is that of a fundamental parallelogram of its period lattice, and $`C_{\mathrm{CS}}(d)`$ is the [Chowla–Selberg constant](../definitions/grh_chowla_selberg_const.md).

## Proof

Throughout, $`\mathcal O_K`$ is the ring of integers of $`K`$, $`\mathrm{Cl}`$ its ideal class group, $`h=|\mathrm{Cl}|\ge1`$ its class number, and $`\mathrm N`$ the absolute norm of (fractional) ideals. For a CM lattice $`X`$ write $`\Lambda_X`$ for its period lattice (an $`\mathcal O_K`$-submodule of $`\mathbb C`$), $`t_X`$ for its point of order two, $`a_1(X)`$ for its parameter, $`\mathrm{area}(X)>0`$ for the area of its period pair, and $`\Delta(X)=g_2(X)^3-27g_3(X)^2`$ for its discriminant. For $`v\in\mathbb C^\times`$ and an invertible fractional ideal $`\mathfrak a`$, $`v\,\mathfrak a=\{vy:y\in\mathfrak a\}`$ is the [scaled ideal](../definitions/grh_scaled_ideal.md); products of $`\mathcal O_K`$-submodules of $`\mathbb C`$ consist of finite sums of pairwise products. The scaling $`(v,\mathfrak a)\mapsto v\,\mathfrak a`$ is a monoid homomorphism from the group $`\mathbb C^\times\times I_K^\times`$, so

```math
(v\,\mathfrak a)(v'\,\mathfrak a')=(vv')\,(\mathfrak a\mathfrak a'),\qquad (v\,\mathfrak a)(v^{-1}\mathfrak a^{-1})=1\cdot\mathcal O_K, \qquad\text{(0)}
```

and $`1\cdot\mathcal O_K`$ is the identity for the product of submodules.

**Step 0 (two preliminary facts).**

(a) *Discriminant.* For every CM lattice $`X`$ for $`d`$, $`\Delta(X)=a_1(X)^4-64\ne0`$. Indeed put $`P=\wp_X(t_X)`$. Since $`t_X\notin\Lambda_X`$ and $`2t_X\in\Lambda_X`$, the [zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$ give $`\wp_X'(t_X)=0`$, so the [Weierstrass differential equation](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_differential_equation.md) gives $`g_3=4P^3-g_2P`$. With $`g_2=12P^2-4`$ (a defining condition of a [CM lattice](../definitions/grh_cm_lattice.md)) this is $`g_3=4P-8P^3`$, and with $`x=P^2`$,

```math
g_2^3-27g_3^2=64(3x-1)^3-432x(1-2x)^2=144x-64=a_1(X)^4-64,
```

using $`a_1(X)^2=12P`$. It is nonzero by the [nonvanishing of the discriminant of a lattice](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_discriminant_nonzero.md) (the invariants of a period pair are $`g_2=60G_4`$, $`g_3=140G_6`$).

(b) *Analytic facts on $`\zeta`$ and $`\Lambda_{\psi_d}`$.* Let $`Z(s)=(s-1)\zeta(s)`$ for $`s\ne1`$ and $`Z(1)=1`$. The Riemann zeta function is holomorphic on $`\mathbb C\setminus\{1\}`$ and $`\zeta(s)-1/(s-1)\to\gamma`$ as $`s\to1`$ (Laurent expansion $`\zeta(s)=\frac1{s-1}+\gamma+O(s-1)`$; Titchmarsh, *The Theory of the Riemann Zeta-Function*, (2.1.16); Mathlib `tendsto_riemannZeta_sub_one_div`). By Riemann's removable singularity theorem $`G(s)=\zeta(s)-1/(s-1)`$ extends holomorphically to $`s=1`$ with $`G(1)=\gamma`$; since $`Z(s)=1+(s-1)G(s)`$, $`Z`$ is entire with $`Z(1)=1`$ and $`Z'(1)=\gamma`$. The [entire](../definitions/grh_entire_l.md) $`L`$-function $`\Lambda_{\psi_d}`$ is entire: the character $`\psi_d`$ modulo $`d`$ agrees with the Legendre symbol modulo $`d`$ on integers prime to $`d`$, so it takes the value $`-1`$ at a quadratic non-residue and is not principal; hence $`\Lambda_{\psi_d}=L(\psi_d,\cdot)`$, the $`L`$-function of a non-principal Dirichlet character, which is entire (Davenport, *Multiplicative Number Theory*, Ch. 9; Mathlib `DirichletCharacter.differentiable_LFunction`).

**Step 1 (class representatives and the CM lattices $`D_c`$).** For each $`c\in\mathrm{Cl}`$ choose an invertible fractional ideal $`\mathfrak a_c`$ in the class $`c`$, and put $`\mathfrak b'_c=\mathfrak a_{c^2}\mathfrak a_c^{-1}`$; its class is $`c^2c^{-1}=c`$. By [genus theory](grh_class_group_sq_bijective.md), $`c\mapsto c^2`$ is a bijection of $`\mathrm{Cl}`$, so $`\prod_c\mathfrak a_{c^2}=\prod_c\mathfrak a_c`$ in the commutative group $`I_K^\times`$, hence

```math
\prod_{c\in\mathrm{Cl}}\mathfrak b'_c=\mathcal O_K,\qquad \prod_{c\in\mathrm{Cl}}\mathrm N(\mathfrak b'_c)=\mathrm N(\mathcal O_K)=1, \qquad\text{(1)}
```

the second by multiplicativity of the absolute norm on invertible fractional ideals. By the [realization of fractional-ideal multiples of a CM lattice](grh_exists_lattice_module_eq_scaled_ideal_mul.md) applied to $`\mathfrak b'_c`$ and $`C`$, choose for each $`c`$ a CM lattice $`D_c`$ for $`d`$ and $`\mu_c\in\mathbb C^\times`$ with

```math
\Lambda_{D_c}=(\mu_c\,\mathfrak b'_c)\,\Lambda_C,\qquad\text{hence}\qquad (\mu_c^{-1}\mathfrak b'^{-1}_c)\,\Lambda_{D_c}=\Lambda_C \qquad\text{(2)}
```

by multiplying with $`\mu_c^{-1}\mathfrak b'^{-1}_c`$ and using (0). Since $`\mathbb C`$ is algebraically closed and $`12h\ge1`$, choose $`u\in\mathbb C`$ with

```math
u^{12h}=\prod_{c\in\mathrm{Cl}}\mu_c^{12}\bigl(a_1(D_c)^4-64\bigr). \qquad\text{(3)}
```

We show that $`u`$ has both properties.

**Step 2 (property 1).** Fix a prime $`p`$ and a ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$. The set $`R=\{z\in\mathbb C:|\iota_p(z)|_p\le1\}`$ is a subring of $`\mathbb C`$ (preimage of the valuation ring of $`\mathbb C_p`$, by the ultrametric inequality). If $`M,M'`$ are $`\mathcal O_K`$-submodules of $`\mathbb C`$ contained in $`R`$, then so is $`MM'`$, whose elements are finite sums of products.

If $`z\in\mu_c\mathfrak b'_c`$, then for every $`x\in\Lambda_C`$ the product $`zx`$ lies in $`(\mu_c\mathfrak b'_c)\Lambda_C=\Lambda_{D_c}`$, so the $`p`$-adic [integrality of multipliers](grh_cm_lattice_norm_le_one_of_isogeny.md) (for $`C`$, $`D_c`$, $`z`$) gives $`z\in R`$. Likewise, by the second relation in (2), every $`z\in\mu_c^{-1}\mathfrak b'^{-1}_c`$ satisfies $`z\Lambda_{D_c}\subseteq\Lambda_C`$, hence $`z\in R`$. Therefore, by (0) and (1),

```math
\Bigl(\prod_c\mu_c\Bigr)\mathcal O_K=\prod_c(\mu_c\,\mathfrak b'_c)\subseteq R,\qquad \Bigl(\prod_c\mu_c^{-1}\Bigr)\mathcal O_K=\prod_c(\mu_c^{-1}\mathfrak b'^{-1}_c)\subseteq R .
```

Since $`1\in\mathcal O_K`$, $`|\iota_p(\prod_c\mu_c)|_p\le1`$ and $`|\iota_p(\prod_c\mu_c)^{-1}|_p\le1`$, so $`|\iota_p(\prod_c\mu_c)|_p=1`$. By (3) and the fact that [the CM discriminant has](grh_norm_disc_eq_one.md) $`p`$-adic norm one, $`\|\iota_p(a_1(D_c))^4-64\|_p=1`$ for every $`c`$, so

```math
|\iota_p(u)|_p^{12h}=\Bigl|\iota_p\Bigl(\prod_c\mu_c\Bigr)\Bigr|_p^{12}\prod_c\bigl|\iota_p(a_1(D_c))^4-64\bigr|_p=1,
```

and $`|\iota_p(u)|_p=1`$ because $`12h\ge1`$ and the norm is nonnegative.

**Step 3 (conjugating lattice relations).** Fix $`\sigma\in\mathrm{Aut}(\mathbb C/K)`$. For a CM lattice $`X`$ for $`d`$ let $`X^\sigma`$ be its [chosen Galois conjugate](grh_gal_conjugate.md), so $`a_1(X^\sigma)=\sigma(a_1(X))`$.

*Claim B (multipliers are isogenies).* Let $`L,M`$ be period pairs, with periods $`\omega_1,\omega_2`$ and $`\omega_1',\omega_2'`$ respectively, and let $`a\in\mathbb C`$ satisfy $`ax\in\Lambda_M`$ for every $`x\in\Lambda_L`$. Then there is $`N\in\mathbb N`$ such that multiplication by $`a`$ is an [isogeny](../definitions/grh_is_isogeny.md) $`L\to M`$ of degree $`N`$.

Proof. For $`\alpha,\beta\in\mathbb C`$ and real $`m,n,m',n'`$, the map $`(z,z')\mapsto\mathrm{Im}(\overline z z')`$ is $`\mathbb R`$-bilinear with $`\mathrm{Im}(\overline\alpha\alpha)=\mathrm{Im}(\overline\beta\beta)=0`$ and $`\mathrm{Im}(\overline\beta\alpha)=-\mathrm{Im}(\overline\alpha\beta)`$, so

```math
\mathrm{Im}\bigl(\overline{(m\alpha+n\beta)}\,(m'\alpha+n'\beta)\bigr)=(mn'-nm')\mathrm{Im}(\overline\alpha\beta). \qquad(\ast)
```

Since $`\omega_1,\omega_2\in\Lambda_L`$ and $`\Lambda_M=\mathbb Z\omega_1'+\mathbb Z\omega_2'`$, there are integers $`m,n,m',n'`$ with $`a\omega_1=m\omega_1'+n\omega_2'`$ and $`a\omega_2=m'\omega_1'+n'\omega_2'`$. By ($`\ast`$),

```math
a\overline a\,\mathrm{Im}(\overline{\omega_1}\omega_2)=\mathrm{Im}\bigl(\overline{a\omega_1}\,a\omega_2\bigr)=(mn'-nm')\mathrm{Im}(\overline{\omega_1'}\omega_2').
```

Taking absolute values and using $`a\overline a=|a|^2\ge0`$ gives $`a\overline a\mathrm{area}(L)=N\mathrm{area}(M)`$ with $`N=|mn'-nm'|\in\mathbb N`$. Together with $`a\Lambda_L\subseteq\Lambda_M`$ this is the claim. $`\square`$

*Claim A.* Let $`X,Y`$ be CM lattices for $`d`$, $`v\in\mathbb C^\times`$ and $`\mathfrak c`$ an invertible fractional ideal with $`(v\,\mathfrak c)\Lambda_X\subseteq\Lambda_Y`$. Then $`(\sigma(v)\,\mathfrak c)\Lambda_{X^\sigma}\subseteq\Lambda_{Y^\sigma}`$.

Proof. Let $`y\in\mathfrak c`$ and $`a=vy`$. For $`m\in\Lambda_X`$, $`am\in(v\,\mathfrak c)\Lambda_X\subseteq\Lambda_Y`$. By Claim B (for the period pairs of $`X`$ and $`Y`$) there is $`N\in\mathbb N`$ such that multiplication by $`a`$ is an [isogeny](../definitions/grh_is_isogeny.md) $`X\to Y`$ of degree $`N`$. Part 1 of the [conjugation of isogenies](grh_conj_isogeny_mem_lattice.md), applied with $`C,D,C',D'=X,Y,X^\sigma,Y^\sigma`$ (and $`d'=d`$; its hypotheses $`a_1(X^\sigma)=\sigma(a_1(X))`$, $`a_1(Y^\sigma)=\sigma(a_1(Y))`$ hold), gives $`\sigma(a)l\in\Lambda_{Y^\sigma}`$ for all $`l\in\Lambda_{X^\sigma}`$. Since $`y\in K`$ is fixed by $`\sigma`$, $`\sigma(a)=\sigma(v)y`$. Thus every product $`(\sigma(v)y)\,l`$ lies in $`\Lambda_{Y^\sigma}`$, and as $`\Lambda_{Y^\sigma}`$ is an $`\mathcal O_K`$-submodule, so does every finite sum of such products. $`\square`$

Applying Claim A to the first relation in (2) gives $`(\sigma(\mu_c)\mathfrak b'_c)\Lambda_{C^\sigma}\subseteq\Lambda_{D_c^\sigma}`$. Applying it to the second relation in (2) (with $`v=\mu_c^{-1}`$, $`\mathfrak c=\mathfrak b'^{-1}_c`$, and $`\sigma(\mu_c^{-1})=\sigma(\mu_c)^{-1}`$) gives $`(\sigma(\mu_c)^{-1}\mathfrak b'^{-1}_c)\Lambda_{D_c^\sigma}\subseteq\Lambda_{C^\sigma}`$; multiplying by $`\sigma(\mu_c)\mathfrak b'_c`$ (multiplication of submodules is monotone) and using (0) gives $`\Lambda_{D_c^\sigma}\subseteq(\sigma(\mu_c)\mathfrak b'_c)\Lambda_{C^\sigma}`$. Hence

```math
\Lambda_{D_c^\sigma}=(\sigma(\mu_c)\,\mathfrak b'_c)\,\Lambda_{C^\sigma}\qquad(c\in\mathrm{Cl}). \qquad\text{(4)}
```

**Step 4 (the lattices as scaled ideals; areas; classes).** Since [a CM lattice is a scaled fractional ideal](grh_cm_lattice_exists_lattice_module_eq_scaled_ideal.md), choose $`x_1\in\mathbb C^\times`$ and an invertible fractional ideal $`\mathfrak x`$ with $`\Lambda_{C^\sigma}=x_1\mathfrak x`$. By (4) and (0), $`\Lambda_{D_c^\sigma}=v_c\,\mathfrak b_c`$ with

```math
v_c=\sigma(\mu_c)\,x_1,\qquad \mathfrak b_c=\mathfrak b'_c\,\mathfrak x .
```

*Claim C (area of a scaled ideal).* If $`X`$ is a CM lattice for $`d`$, $`x\in\mathbb C^\times`$ and $`\mathfrak a`$ is an invertible fractional ideal with $`\Lambda_X=x\,\mathfrak a`$, then $`\mathrm{area}(X)=|x|^2\,\mathrm N(\mathfrak a)\,\sqrt d/2`$.

Proof. As $`d`$ is prime with $`d\equiv7\pmod8`$, $`-d`$ is squarefree and $`-d\equiv1\pmod4`$, so $`K=\mathbb Q(\sqrt{-d})`$ has discriminant $`d_K=-d`$ (see the [decomposition of primes in a quadratic field](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_primes_quadratic_field.md)). Since $`\mathfrak a`$ is a fractional ideal there is $`0\ne r\in\mathcal O_K`$ with $`r\mathfrak a\subseteq\mathcal O_K`$; complex conjugation preserves $`K`$ and $`\mathcal O_K`$, so $`m:=r\overline r=\mathrm N_{K/\mathbb Q}(r)`$ is a positive integer and $`m\mathfrak a=\overline r(r\mathfrak a)\subseteq\mathcal O_K`$. Thus $`\mathfrak b:=m\mathfrak a`$ is a nonzero ideal of $`\mathcal O_K`$ ($`\mathfrak a\ne0`$, being invertible). By the [covolume of ideal lattices](../library/neukirch_algebraic_number_theory/assets/lib_ideal_lattice_covolume.md) for $`K`$ (degree $`2`$, no real and one pair of complex embeddings, $`|d_K|=d`$), identifying the Minkowski space with $`\mathbb C`$ through the coordinate of the inclusion $`K\subseteq\mathbb C`$ (or of its conjugate; complex conjugation does not change covolumes), $`\mathfrak b`$ is a lattice in $`\mathbb C`$ of Lebesgue covolume $`\tfrac12\sqrt d\,(\mathcal O_K:\mathfrak b)=\tfrac{\sqrt d}2\mathrm N(\mathfrak b)`$. For a $`\mathbb Z`$-basis $`\beta_1,\beta_2`$ of $`\mathfrak b`$ this covolume is $`|\mathrm{Re}\beta_1\mathrm{Im}\beta_2-\mathrm{Im}\beta_1\mathrm{Re}\beta_2|=|\mathrm{Im}(\overline{\beta_1}\beta_2)|`$. Since $`\mathfrak a=m^{-1}\mathfrak b`$ and $`x\,\mathfrak a=\{xy:y\in\mathfrak a\}`$, the numbers $`x\beta_1/m,\ x\beta_2/m`$ form a $`\mathbb Z`$-basis of $`\Lambda_X`$. The periods $`\omega_1,\omega_2`$ of $`X`$ form another $`\mathbb Z`$-basis of $`\Lambda_X`$, so they are obtained from $`x\beta_1/m,x\beta_2/m`$ by an integer matrix with integer inverse, hence of determinant $`\pm1`$; by ($`\ast`$) of Claim B,

```math
\mathrm{area}(X)=|\mathrm{Im}(\overline{\omega_1}\omega_2)|=\frac{|x|^2}{m^2}\,|\mathrm{Im}(\overline{\beta_1}\beta_2)|=\frac{|x|^2}{m^2}\,\mathrm N(\mathfrak b)\,\frac{\sqrt d}2 .
```

Finally, by multiplicativity of $`\mathrm N`$ on fractional ideals and the [norm of a principal ideal](../library/neukirch_algebraic_number_theory/assets/lib_norm_of_principal_ideal.md), $`\mathrm N(\mathfrak b)=\mathrm N(m\mathcal O_K)\,\mathrm N(\mathfrak a)=|\mathrm N_{K/\mathbb Q}(m)|\,\mathrm N(\mathfrak a)=m^2\,\mathrm N(\mathfrak a)`$. $`\square`$

By Claim C, $`\mathrm{area}(C^\sigma)=|x_1|^2\mathrm N(\mathfrak x)\sqrt d/2`$ and, with multiplicativity of $`\mathrm N`$,

```math
A_c:=\mathrm{area}(D_c^\sigma)=|v_c|^2\,\mathrm N(\mathfrak b_c)\,\frac{\sqrt d}2=|\sigma(\mu_c)|^2\,\mathrm N(\mathfrak b'_c)\,\mathrm{area}(C^\sigma). \qquad\text{(5)}
```

The class of $`\mathfrak b_c`$ is $`c\,[\mathfrak x]`$, so every ideal class is the class of $`\mathfrak b_c`$ for exactly one $`c`$, namely $`c=\kappa[\mathfrak x]^{-1}`$ for the class $`\kappa`$.

**Step 5 (Kronecker's limit formula for each class).** Put $`k=2/\sqrt d>0`$ and $`\Delta_c=\Delta(D_c^\sigma)`$. By Step 0(a) and $`a_1(D_c^\sigma)=\sigma(a_1(D_c))`$,

```math
\Delta_c=\sigma(a_1(D_c))^4-64=\sigma\bigl(a_1(D_c)^4-64\bigr)\ne0. \qquad\text{(6)}
```

By [Kronecker's limit formula](grh_kronecker_limit.md) for the period pair of $`D_c^\sigma`$ and $`k`$, choose $`F_c\colon\mathbb R\to\mathbb R`$ with $`F_c(1)=\pi k`$, right derivative $`\pi k\,E_c`$ at $`1`$ (derivative within $`(1,\infty)`$), where

```math
E_c=2\gamma-\log\frac{A_c}{k\pi^2}-\frac16\log|\Delta_c|,
```

and $`F_c(s)=\sum_{l\in\Lambda_{D_c^\sigma}}(s-1)\bigl(|l|^2/(kA_c)\bigr)^{-s}`$ for $`s\in(1,2)`$. Let $`\Phi=\sum_cF_c`$. Then $`\Phi(1)=h\pi k`$ and $`\Phi`$ has right derivative $`\pi k\sum_cE_c`$ at $`1`$ (finite sums of derivatives within a set).

**Step 6 ($`\Phi`$ is the Dedekind zeta function on $`(1,2)`$).** Fix $`s\in(1,2)`$ and let $`f_s(t)=(s-1)|t|^{-s}`$ for rational $`t`$ (real power, $`f_s(0)=0`$ since $`-s\ne0`$); only its values at $`t\ge0`$ are used below. For $`y\in\mathfrak b_c\subseteq K\subseteq\mathbb C`$, writing $`y=\alpha+\beta i\sqrt d`$ with $`\alpha,\beta\in\mathbb Q`$, we have $`\mathrm N_{K/\mathbb Q}(y)=\alpha^2+d\beta^2=|y|^2`$. The map $`y\mapsto v_cy`$ is a bijection $`\mathfrak b_c\to\Lambda_{D_c^\sigma}`$ (onto because $`\Lambda_{D_c^\sigma}=v_c\mathfrak b_c`$, injective because $`v_c\ne0`$), and by (5)

```math
\frac{|v_cy|^2}{kA_c}=\frac{|v_c|^2|y|^2}{|v_c|^2\mathrm N(\mathfrak b_c)}=\frac{|\mathrm N_{K/\mathbb Q}(y)|}{\mathrm N(\mathfrak b_c)} .
```

Reindexing the summable family of Step 5 along this bijection, $`\bigl(f_s(|\mathrm N_{K/\mathbb Q}(y)|/\mathrm N(\mathfrak b_c))\bigr)_{y\in\mathfrak b_c}`$ is summable with sum $`F_c(s)`$. Let $`w`$ be the number of units of $`\mathcal O_K`$. It is finite: a unit $`\varepsilon`$ has $`|\varepsilon|^2=\varepsilon\overline\varepsilon=\mathrm N_{K/\mathbb Q}(\varepsilon)\in\{\pm1\}`$, so $`|\varepsilon|=1`$, and $`\mathcal O_K`$ is a lattice in $`\mathbb C`$ (the covolume theorem used in Claim C, for the ideal $`\mathcal O_K`$), which meets the unit circle in finitely many points. For every ideal $`I`$ of $`\mathcal O_K`$ write $`\mathrm N(I)`$ for its absolute norm, with $`\mathrm N(0)=0`$.

*Claim D (splitting by ideal classes).* The family $`\bigl(w\,f_s(\mathrm N(I))\bigr)_I`$, indexed by all ideals $`I`$ of $`\mathcal O_K`$, is summable with sum $`\Phi(s)`$.

Proof. For $`y\in K^\times`$ write $`y=\alpha/m`$ with $`\alpha\in\mathcal O_K`$ and $`m\in\mathbb Z_{>0}`$; by multiplicativity of $`\mathrm N`$ and the [norm of a principal ideal](../library/neukirch_algebraic_number_theory/assets/lib_norm_of_principal_ideal.md), $`\mathrm N(y\mathcal O_K)=|\mathrm N_{K/\mathbb Q}(\alpha)|/m^2=|\mathrm N_{K/\mathbb Q}(y)|`$. For $`c\in\mathrm{Cl}`$ and $`0\ne y\in\mathfrak b_c`$ put $`I_{c,y}=y\,\mathfrak b_c^{-1}`$; as $`y\mathcal O_K\subseteq\mathfrak b_c`$, $`I_{c,y}\subseteq\mathfrak b_c\mathfrak b_c^{-1}=\mathcal O_K`$ is a nonzero ideal of $`\mathcal O_K`$, of class $`[\mathfrak b_c]^{-1}`$ and norm $`\mathrm N(I_{c,y})=|\mathrm N_{K/\mathbb Q}(y)|/\mathrm N(\mathfrak b_c)`$. Put $`I_{c,0}=0`$. Then, on the disjoint union $`T=\bigsqcup_c\mathfrak b_c`$, the term $`g(c,y)=f_s\bigl(|\mathrm N_{K/\mathbb Q}(y)|/\mathrm N(\mathfrak b_c)\bigr)`$ equals $`f_s(\mathrm N(I_{c,y}))`$ for all $`(c,y)`$ (for $`y=0`$ both are $`f_s(0)`$). The family $`g`$ is a finite union of the summable families above, so it is summable with sum $`\sum_cF_c(s)=\Phi(s)`$; its terms are nonnegative, so its sum is also the sum over all ideals $`I`$ of the sums of $`g`$ over the fibres $`T_I=\{(c,y)\in T:I_{c,y}=I\}`$ (associativity for nonnegative families, whose sums are suprema of finite partial sums). The fibre $`T_0=\{(c,0):c\in\mathrm{Cl}\}`$ contributes $`hf_s(0)=0=w\,f_s(\mathrm N(0))`$. Let $`I\ne0`$. If $`(c,y)\in T_I`$ then $`y\ne0`$ and $`[\mathfrak b_c]=[I]^{-1}`$, and by Step 4 there is exactly one such $`c`$. For it, $`I\mathfrak b_c`$ lies in the trivial class, so $`I\mathfrak b_c=z\mathcal O_K`$ with $`z\in K^\times`$, and $`z\in I\mathfrak b_c\subseteq\mathfrak b_c`$. For $`0\ne y\in\mathfrak b_c`$ we have $`I_{c,y}=I`$ iff $`y\mathcal O_K=I\mathfrak b_c=z\mathcal O_K`$ iff $`y/z\in\mathcal O_K^\times`$. Hence $`T_I=\{(c,\varepsilon z):\varepsilon\in\mathcal O_K^\times\}`$ has exactly $`w`$ elements, on each of which $`g=f_s(\mathrm N(I))`$; its contribution is $`w\,f_s(\mathrm N(I))`$. $`\square`$

*Claim E (Dedekind zeta function of $`K`$).* For real $`s>1`$, the family $`\bigl(\mathrm N(I)^{-s}\bigr)_I`$ over all ideals of $`\mathcal O_K`$ (real powers, the zero ideal contributing $`0`$) is summable with sum $`\zeta(s)\Lambda_{\psi_d}(s)`$.

Proof. By Step 0(b), $`\Lambda_{\psi_d}(s)=L(\psi_d,s)=\sum_{n\ge1}\psi_d(n)n^{-s}`$, and $`\zeta(s)=\sum_{n\ge1}n^{-s}`$ is the $`L`$-function of the trivial character modulo $`1`$; by the [Euler products of Dirichlet](../library/davenport_multiplicative_number_theory/assets/lib_dirichlet_l_log_derivative.md) $`L`$-functions,

```math
\zeta(s)\Lambda_{\psi_d}(s)=\lim_{X\to\infty}\prod_{p\le X}E_p,\qquad E_p:=\bigl(1-p^{-s}\bigr)^{-1}\bigl(1-\psi_d(p)p^{-s}\bigr)^{-1},
```

with $`p`$ running over primes. Here $`\psi_d(d)=0`$, and $`\psi_d(p)=\bigl(\frac pd\bigr)`$ for $`p\ne d`$ (Step 0(b)). Each nonzero prime ideal $`\mathfrak p`$ of $`\mathcal O_K`$ contains exactly one rational prime $`p`$ (namely $`\mathfrak p\cap\mathbb Z=p\mathbb Z`$), and then $`\mathfrak p`$ is one of the prime factors of $`p\mathcal O_K`$. By the [decomposition of primes in a quadratic field](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_primes_quadratic_field.md) for $`D=-d`$ (squarefree, $`D\equiv1\pmod8`$, $`d_K=-d`$) we get, for every prime $`p`$,

```math
\prod_{\mathfrak p\ni p}\bigl(1-\mathrm N\mathfrak p^{-s}\bigr)^{-1}=E_p . \qquad\text{(E)}
```

Indeed: $`p=d`$ ramifies, giving one prime of norm $`d`$ and the factor $`(1-d^{-s})^{-1}=E_d`$ as $`\psi_d(d)=0`$. The prime $`p=2`$ splits since $`D\equiv1\pmod8`$, giving $`(1-2^{-s})^{-2}=E_2`$ because $`\psi_d(2)=\bigl(\frac2d\bigr)=1`$ for $`d\equiv7\pmod8`$ (second supplementary law; Ireland–Rosen, *A Classical Introduction to Modern Number Theory*, Ch. 5). For odd $`p\ne d`$, [quadratic reciprocity](../library/ireland_classical_introduction/assets/lib_quadratic_reciprocity.md) with $`d\equiv3\pmod4`$ gives $`\bigl(\frac{-d}p\bigr)=\bigl(\frac{-1}p\bigr)\bigl(\frac dp\bigr)=(-1)^{(p-1)/2}\bigl(\frac dp\bigr)=\bigl(\frac pd\bigr)=\psi_d(p)`$. So if $`\psi_d(p)=1`$, $`p`$ splits into two primes of norm $`p`$ and the left side of (E) is $`(1-p^{-s})^{-2}=E_p`$; if $`\psi_d(p)=-1`$, $`p\mathcal O_K`$ is prime of norm $`p^2`$ and the left side is $`(1-p^{-2s})^{-1}=(1-p^{-s})^{-1}(1+p^{-s})^{-1}=E_p`$.

For $`X\ge2`$ let $`\mathcal P_X`$ be the finite set of prime ideals containing a prime $`p\le X`$, and $`\mathcal J_X`$ the set of nonzero ideals all of whose prime ideal factors lie in $`\mathcal P_X`$. Since $`\mathrm N\mathfrak p\ge2`$, each factor $`(1-\mathrm N\mathfrak p^{-s})^{-1}=\sum_{k\ge0}\mathrm N\mathfrak p^{-ks}`$ is a convergent series of positive terms; multiplying out the finitely many of them, unique factorization of nonzero ideals into prime ideals and multiplicativity of $`\mathrm N`$ give, with (E),

```math
\sum_{I\in\mathcal J_X}\mathrm N(I)^{-s}=\prod_{\mathfrak p\in\mathcal P_X}\bigl(1-\mathrm N\mathfrak p^{-s}\bigr)^{-1}=\prod_{p\le X}E_p .
```

Each $`E_p\ge1`$ (each factor on the left of (E) exceeds $`1`$), so $`\prod_{p\le X}E_p`$ increases with $`X`$ to its limit $`M:=\zeta(s)\Lambda_{\psi_d}(s)`$. Every finite set $`F`$ of ideals has its nonzero members in some $`\mathcal J_X`$, so $`\sum_{I\in F}\mathrm N(I)^{-s}\le M`$; the nonnegative family is therefore summable, with sum $`S\le M`$ and $`S\ge\sum_{I\in\mathcal J_X}\mathrm N(I)^{-s}`$ for every $`X`$, whence $`S\ge M`$. $`\square`$

By Claim D, since $`f_s(\mathrm N(I))=(s-1)\mathrm N(I)^{-s}`$ for every ideal $`I`$ (both sides are $`0`$ for $`I=0`$),

```math
\sum_{I}w\,(s-1)\,\mathrm N(I)^{-s}=\Phi(s),
```

the sum over all ideals $`I`$ of $`\mathcal O_K`$. On the other hand, Claim E gives $`\sum_I\mathrm N(I)^{-s}=\zeta(s)\Lambda_{\psi_d}(s)`$. Comparing the two (unique) sums,

```math
\Phi(s)=w\,(s-1)\,\zeta(s)\,\Lambda_{\psi_d}(s)=w\,Z(s)\,\Lambda_{\psi_d}(s)=:\Psi(s)\qquad(1< s<2). \qquad\text{(7)}
```

**Step 7 (comparison at $`s=1`$).** By Step 0(b), $`\Psi`$ is entire, so $`s\mapsto\Psi(s)`$ on $`\mathbb R`$ is continuous and differentiable at $`1`$ with derivative $`\Psi'(1)=w\bigl(Z'(1)\Lambda_{\psi_d}(1)+Z(1)\Lambda'_{\psi_d}(1)\bigr)=w\bigl(\gamma\Lambda_{\psi_d}(1)+\Lambda'_{\psi_d}(1)\bigr)`$. Since $`\Phi`$ has a right derivative at $`1`$, it is right-continuous at $`1`$. Letting $`s\downarrow1`$ in (7) gives $`\Phi(1)=\Psi(1)`$, i.e.

```math
h\pi k=w\,\Lambda_{\psi_d}(1). \qquad\text{(8)}
```

Hence $`\Phi=\Psi`$ on $`[1,2)`$, the difference quotients $`(\Phi(s)-\Phi(1))/(s-1)`$ and $`(\Psi(s)-\Psi(1))/(s-1)`$ agree for $`s\in(1,2)`$, and their limits as $`s\downarrow1`$ give

```math
\pi k\sum_cE_c=w\bigl(\gamma\Lambda_{\psi_d}(1)+\Lambda'_{\psi_d}(1)\bigr). \qquad\text{(9)}
```

**Step 8 (solving for the areas).** By (8), $`w\Lambda_{\psi_d}(1)=h\pi k>0`$; dividing (9) by (8),

```math
\frac1h\sum_cE_c=\gamma+\lambda,\qquad \lambda:=\frac{\Lambda'_{\psi_d}(1)}{\Lambda_{\psi_d}(1)} .
```

The left side is real, so $`\lambda`$ is real. As $`\Lambda_{\psi_d}`$ is differentiable at $`1`$, $`\lambda`$ is the value at $`1`$ of its logarithmic derivative, so by definition of the [Chowla–Selberg constant](../definitions/grh_chowla_selberg_const.md), $`C_{\mathrm{CS}}(d)=\gamma-\mathrm{Re}\lambda=\gamma-\lambda`$. Since $`A_c>0`$, $`k\pi^2>0`$ and $`|\Delta_c|>0`$ by (6), $`\log(A_c/(k\pi^2))=\log A_c-\log(k\pi^2)`$, and therefore

```math
\sum_c\Bigl(\log A_c+\frac16\log|\Delta_c|\Bigr)=h\bigl(2\gamma+\log(k\pi^2)\bigr)-h(\gamma+\lambda)=h\log Q,\qquad Q:=\pi\,e^{C_{\mathrm{CS}}(d)}\,\frac{2\pi}{\sqrt d},
```

because $`k\pi^2=\pi\cdot2\pi/\sqrt d`$. Multiplying by $`12`$ and exponentiating,

```math
\prod_cA_c^{12}\,|\Delta_c|^2=Q^{12h}. \qquad\text{(10)}
```

**Step 9 (property 2).** Applying the field automorphism $`\sigma`$ to (3) and using (6),

```math
\sigma(u)^{12h}=\prod_c\sigma(\mu_c)^{12}\,\Delta_c .
```

By (5) and (1), $`\prod_cA_c^{12}=\mathrm{area}(C^\sigma)^{12h}\prod_c|\sigma(\mu_c)|^{24}`$. Hence, with (10),

```math
\bigl(\mathrm{area}(C^\sigma)\,|\sigma(u)|^2\bigr)^{12h}=\mathrm{area}(C^\sigma)^{12h}\prod_c|\sigma(\mu_c)|^{24}|\Delta_c|^2=\prod_cA_c^{12}|\Delta_c|^2=Q^{12h}.
```

Both $`\mathrm{area}(C^\sigma)|\sigma(u)|^2`$ and $`Q`$ are nonnegative reals and $`12h\ge1`$, so $`t\mapsto t^{12h}`$ is injective on $`[0,\infty)`$ and

```math
\mathrm{area}(C^\sigma)\,|\sigma(u)|^2=\pi\exp\bigl(C_{\mathrm{CS}}(d)\bigr)\frac{2\pi}{\sqrt d}.
```

Together with Step 2 this proves the statement. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/FormalGroup/FormalHeight.lean#L82-L84)

```lean
lemma CMLattice.chowla_selberg {d} [PrimeSevenModEight d] (C : CMLattice d) : ∃ u,
  (∀ p [Fact p.Prime] [PadicPlace p], ‖ιₚ u‖ = 1) ∧
  ∀ σ, (C.galConjugate σ).area * ‖σ u‖ ^ 2 = π * rexp (chowlaSelbergConst d) * (2 * π / √d) := by
```
