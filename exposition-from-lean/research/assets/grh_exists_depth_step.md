---
type: lemma
title: "A Galois step of prescribed cost at a Frobenius iterate of the chart element"
status: draft
source:
  kind: note
depends_on: [grh_z_tau_mul_e_dvd_smul_sub, grh_frob_e_dvd_iff, grh_not_frob_e_dvd_z_tau, grh_frob_e_eq, grh_smul_phi_pow_comm, grh_phi_pow_smul, grh_phi_pow_smul_z, lib_weierstrass_division, lib_witt_vectors_finite_field, lib_ainf_p_teichmuller_adic_complete, lib_ker_theta_generated_by_xi, lib_tilt_cp_valuation_ring_alg_closed]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_gal_monoid, grh_frob_e, grh_chart_s, grh_z_tau, grh_different_exp, grh_lift_chart, grh_chart_z, grh_chart_e, grh_eps_root, grh_eps_tilt, grh_fixes_theta_z, lib_ainf, lib_fontaine_theta, lib_ainf_cyclotomic_elements]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.exists_depth_step"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "32-64"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$ with homomorphism $`j\colon\Gamma\to G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with distinguished subgroup $`\Gamma'`$ and [different exponent](../definitions/grh_different_exp.md) $`\delta_k`$. Write $`A_{\inf}=W(\mathcal O^\flat)`$, let $`\mathcal S_k\subseteq A_{\inf}`$ be the [image subalgebra](../definitions/grh_chart_s.md) of the chart map, let $`E\in\mathcal S_k`$ be the chart element and, for $`a\in\mathbb N`$, let $`\varphi^a(E)`$ be its [Frobenius iterate](../definitions/grh_frob_e.md), viewed in $`A_{\inf}`$. Let $`\tau z`$ be the [Kummer chart element](../definitions/grh_z_tau.md). An element $`g=(\varphi^0,\gamma)`$ of the [Galois monoid](../definitions/grh_gal_monoid.md) $`\Gamma'`$ acts on $`A_{\inf}`$ through $`j(\gamma)`$.

For $`a\in\mathbb N`$ and $`n\in\mathbb Z`$ put $`\mathrm{cost}(a,n)=v_p(n)+\delta_k+3a`$, where $`v_p`$ is the $`p`$-adic valuation with $`v_p(0)=0`$.

Let $`a\in\mathbb N`$ and let $`n\in\mathbb Z`$ with $`n\ne0`$. Then there are $`g`$ in the Galois monoid $`\Gamma'`$, a unit $`\omega\in A_{\inf}^\times`$ and elements $`\upsilon,X\in A_{\inf}`$ such that

```math
g\cdot\varphi^a(E)=\omega\,\varphi^a(E),\qquad \varphi^a(E)\mid g\cdot s-s\ \text{ for every }s\in\mathcal S_k,
```

```math
\varphi^a(E)\mid\upsilon X-p^{\mathrm{cost}(a,n)},\qquad \tau z\cdot X=\omega^n-1,
```

where the divisibilities are in $`A_{\inf}`$ and $`\omega^n`$ is the $`n`$-th power of $`\omega`$ in the unit group $`A_{\inf}^\times`$.

## Proof

**Notation and standard facts.** Write $`\mathcal O_C`$ for the ring of integers of $`\mathbb C_p`$ and $`v`$ for the $`p`$-adic valuation on $`\mathcal O_C`$, normalized by $`v(p)=1`$, with values in $`\mathbb Q_{\ge0}\cup\{\infty\}`$. Standard facts: $`\mathcal O_C`$ is a valuation ring. For $`x,y\in\mathcal O_C`$ with $`x\ne0`$, $`x\mid y`$ iff $`v(x)\le v(y)`$. Units are the elements of valuation $`0`$. $`v(xy)=v(x)+v(y)`$, and $`v(x+y)\ge\min(v(x),v(y))`$; so a finite sum of nonzero terms with pairwise distinct valuations is nonzero and has valuation the least of them. Let $`c=(f,\alpha,U,\varpi^\flat,e)`$ be the underlying [chart](../definitions/grh_lift_chart.md) of $`k`$. Here $`\Lambda=W(\mathbb F_{p^f})`$, $`\iota\colon\Lambda\to A_{\inf}`$ is the coefficient map, $`\alpha\colon\Lambda[[X]]\to A_{\inf}`$ is the chart map, and $`U\in\Lambda[[X]]^\times`$ is the unit series. Then $`z=\alpha(X)=[\varpi^\flat]`$ is the [coordinate](../definitions/grh_chart_z.md) and $`E=z^e\alpha(U)+p=\alpha(X^eU+p)`$ is the [chart element](../definitions/grh_chart_e.md). Put $`\mathcal S=\mathcal S_k`$. By [the description](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) of $`A_{\inf}`$, $`A_{\inf}`$ has the following properties. Every element is uniquely $`\sum_{n\ge0}p^n[x_n]`$. $`A_{\inf}`$ is $`p`$-torsion free with $`A_{\inf}/p=\mathcal O^\flat`$. The Frobenius $`\varphi`$ is a ring automorphism with $`\varphi([x])=[x^p]`$. $`G_p`$ acts by ring automorphisms commuting with $`\varphi`$. [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta\colon A_{\inf}\to\mathcal O_C`$ is a surjective, $`G_p`$-equivariant ring homomorphism with $`\theta([x])=x^\sharp`$. With the [cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) $`\tau=[\varepsilon^{1/p}]-1`$, $`\mu=[\varepsilon]-1`$ and $`\xi=\sum_{i< p}[\varepsilon^{1/p}]^i`$, $`\ker\theta=\xi A_{\inf}`$ and $`\theta(\varphi(\xi))=p`$ [↗](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md). For $`\gamma\in\Gamma'`$, $`g=(\varphi^0,\gamma)`$ acts on $`A_{\inf}`$ by $`\sigma_\gamma=j(\gamma)`$. By the [Kummer chart](../definitions/grh_kummer_chart.md) axioms, $`\sigma_\gamma`$ fixes $`\iota(\Lambda)`$ pointwise and fixes $`\theta(z)`$ ([definition](../definitions/grh_fixes_theta_z.md)). Throughout, $`m=|n|\ge1`$, $`c_{a,n}=\mathrm{cost}(a,n)=v_p(m)+\delta_k+3a`$, and $`\varphi^{-a}=(\varphi^a)^{-1}`$.

**Claim 0 (standing facts).**

(a) *$`A_{\inf}`$ is an integral domain.* $`\mathcal O^\flat`$ is a valuation ring, hence a domain, [by the structure of the tilt](../library/fontaine_padic_galois_representations/assets/lib_tilt_cp_valuation_ring_alg_closed.md). If $`x\in\bigcap_kp^kA_{\inf}`$, then uniqueness of the expansion $`\sum p^n[x_n]`$ forces $`x_n=0`$ for all $`n`$, so $`x=0`$. Hence every nonzero $`x`$ is $`p^Nx'`$ with $`p\nmid x'`$. For nonzero $`x=p^Nx'`$ and $`y=p^My'`$, the images of $`x',y'`$ in $`A_{\inf}/p=\mathcal O^\flat`$ are nonzero, hence so is that of $`x'y'`$. So $`x'y'\ne0`$ and, $`p`$ being a non-zero-divisor, $`xy=p^{N+M}x'y'\ne0`$.

(b) *$`E`$.* By chart axiom 7 there is a unit $`w`$ with $`Ew=\xi`$. Then $`\xi\ne0`$ because $`\theta(\varphi(\xi))=p\ne0`$, so $`E\ne0`$. By [the divisibility criterion](grh_frob_e_dvd_iff.md) with $`n=0`$: for $`x\in A_{\inf}`$, $`E\mid x`$ iff $`\theta(x)=0`$. In particular $`\theta(E)=0`$.

(c) *Cyclotomic identities.* Put $`t=[\varepsilon^{1/p}]`$. Since $`\varepsilon=(\varepsilon^{1/p})^p`$ ([definition](../definitions/grh_eps_tilt.md)) and $`[\cdot]`$ is multiplicative, $`t^p=[\varepsilon]`$. Hence $`\xi\tau=(\sum_{i< p}t^i)(t-1)=t^p-1=\mu`$. Put $`\zeta=\theta(t)=(\varepsilon^{1/p})^\sharp`$. By the [definition](../definitions/grh_eps_root.md) of $`\varepsilon^{1/p}`$, $`\zeta^p=\theta([\varepsilon])=\varepsilon^\sharp=1`$ and $`\zeta\ne1`$. So $`\theta([\varepsilon])=1`$ and $`\theta(\mu)=0`$. Also $`\varphi^a([\varepsilon])=[\varepsilon^{p^a}]=[\varepsilon]^{p^a}`$.

(d) *The value $`\pi=\theta(z)`$.* The series $`U`$ is a unit and $`\alpha`$ is a ring homomorphism, so $`\alpha(U)`$ is a unit of $`A_{\inf}`$ and $`\theta(\alpha(U))`$ is a unit of $`\mathcal O_C`$. By (b), $`0=\theta(E)=\pi^e\theta(\alpha(U))+p`$. If $`e=0`$, this says $`p=-\theta(\alpha(U))`$ is a unit, which is false. So $`e\ge1`$ and $`\pi^e\theta(\alpha(U))=-p`$. Hence $`\pi\ne0`$, $`v(\pi)=1/e>0`$, and $`\pi\mid p`$.

(e) *The value $`y=\theta(\tau)=\zeta-1`$.* We have $`y\ne0`$. By (b) and (c), $`0=\theta(\xi)=\sum_{i< p}(1+y)^i=p+y\,r`$ for some $`r\in\mathcal O_C`$ (expand by the binomial theorem), so $`y\mid p`$. From $`(1+y)^p=1`$ we get $`y^p=-\sum_{i=1}^{p-1}\binom piy^i`$. Each term on the right has valuation $`\ge1+v(y)`$, so $`pv(y)\ge1+v(y)`$, that is $`v(y)\ge1/(p-1)`$.

(f) *Integral valuations on $`\Lambda`$.* $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$ is a finite field. It is closed under sums (characteristic $`p`$) and products, and for $`x\ne0`$, $`x^{-1}=x^{p^f-2}`$. So, by [Witt vectors of a perfect field](../library/serre_local_fields/assets/lib_witt_vectors_finite_field.md), $`\Lambda`$ is a complete discrete valuation ring with maximal ideal $`p\Lambda`$, namely the ring of integers of the unramified extension of $`\mathbb Q_p`$ of degree $`f`$. Every nonzero $`\lambda\in\Lambda`$ is $`p^N\lambda'`$ with $`\lambda'\in\Lambda^\times`$. Then $`\theta(\iota(\lambda'))`$ is a unit, so $`\theta(\iota(\lambda))\ne0`$ and $`v(\theta(\iota(\lambda)))=N\in\mathbb Z_{\ge0}`$.

(g) *Completeness.* $`z=[\varpi^\flat]`$ is not a unit (chart axioms 4 and 8), so $`\varpi^\flat`$ is not a unit of $`\mathcal O^\flat`$, since $`[\cdot]`$ is multiplicative. And $`\varpi^\flat\ne0`$ since $`(\varpi^\flat)^\sharp=\pi\ne0`$. By [the adic completeness](../library/fontaine_corps_periodes_padiques/assets/lib_ainf_p_teichmuller_adic_complete.md) of $`A_{\inf}`$, $`A_{\inf}`$ is separated and complete for $`J=(p,z)`$.

**Claim 1 (Galois differences on $`\mathcal S`$).** Let $`\sigma\in G_p`$ fix $`\iota(\Lambda)`$ pointwise, and let $`d\in A_{\inf}`$ with $`d\mid\sigma(z)-z`$. Then $`d\mid\sigma(s)-s`$ for every $`s\in\mathcal S`$.

*Proof.* Write $`\sigma(z)-z=dh`$ and $`\Phi(x)=\sigma(x)-x`$, an additive map with $`\Phi(\iota(\lambda))=0`$. Let $`s=\alpha(F)`$ with $`F=\sum_if_iX^i`$. Put $`F_k=\sum_{i\ge k}f_iX^{i-k}`$ and $`s_k=\alpha(F_k)`$. Then $`F_k=f_k+XF_{k+1}`$, so $`s_k=\iota(f_k)+zs_{k+1}`$ and

```math
\Phi(s_k)=\sigma(z)\sigma(s_{k+1})-zs_{k+1}=dh\,\sigma(s_{k+1})+z\,\Phi(s_{k+1}).
```

By induction, $`\Phi(s)=dh\,Y_N+z^N\Phi(s_N)`$ with $`Y_N=\sum_{k< N}z^k\sigma(s_{k+1})`$. Since $`Y_{N+1}-Y_N\in z^NA_{\inf}\subseteq J^N`$, Claim 0(g) gives $`Y\in A_{\inf}`$ with $`Y-Y_N\in J^N`$ for all $`N`$. Then $`\Phi(s)-dhY=dh(Y_N-Y)+z^N\Phi(s_N)\in J^N`$ for every $`N`$. By separatedness $`\Phi(s)=d\,(hY)`$. $`\square`$

**Claim 2.** For $`\gamma\in\Gamma'`$ and $`s\in\mathcal S`$, $`\theta(\sigma_\gamma(s))=\theta(s)`$.

*Proof.* $`\theta(\sigma_\gamma(z)-z)=\sigma_\gamma(\theta(z))-\theta(z)=0`$, so $`E\mid\sigma_\gamma(z)-z`$ by Claim 0(b). By Claim 1 with $`d=E`$, $`E\mid\sigma_\gamma(s)-s`$, so $`\theta(\sigma_\gamma(s)-s)=0`$. $`\square`$

**Claim 3 (a polynomial multiple of $`E`$ with controlled derivative).** There are $`P\in\Lambda[X]`$ and $`G\in\mathcal S`$ with $`P(z)=EG`$ and $`\theta(P'(z))\mid p^{\delta_k}`$ in $`\mathcal O_C`$. Here polynomials over $`\Lambda`$ are evaluated at $`z`$ through $`\iota`$, and $`P'`$ is the formal derivative.

*Proof.* By Claim 0(d), $`e\ge1`$. The series $`X^eU+p`$ has constant coefficient $`p`$, coefficients $`0`$ in degrees $`1,\dots,e-1`$, and the unit $`U(0)`$ in degree $`e`$. By Claim 0(f), $`\Lambda`$ is the ring of integers of a finite extension of $`\mathbb Q_p`$ with uniformizer $`p`$. So [Weierstrass division](../library/washington_cyclotomic_fields/assets/lib_weierstrass_division.md) gives $`q\in\Lambda[[X]]`$ and $`R=\sum_{i=0}^{e-1}r_iX^i\in\Lambda[X]`$ with $`X^e=q\,(X^eU+p)+R`$. Put $`P=X^e-R=q(X^eU+p)`$. Applying $`\alpha`$ gives $`P(z)=\alpha(q)E`$, and we take $`G=\alpha(q)\in\mathcal S`$.

If $`e=1`$, then $`R=r_0`$, $`P'=1`$ and $`\theta(P'(z))=1\mid p^0=p^{\delta_k}`$. Let $`e\ge2`$, so $`\delta_k=v_p(e)+1`$. Then

```math
\theta(P'(z))=e\pi^{e-1}-\sum_{i=1}^{e-1}i\,\theta(\iota(r_i))\,\pi^{i-1}.
```

The first term has valuation $`v_p(e)+\tfrac{e-1}e`$. By Claim 0(d) and (f), a nonzero term $`i\,\theta(\iota(r_i))\pi^{i-1}`$ has valuation in $`\mathbb Z+\tfrac{i-1}e`$. The fractional parts $`\tfrac{i-1}e`$, $`1\le i\le e`$, are pairwise distinct in $`[0,1)`$, so the nonzero terms have pairwise distinct valuations. Hence $`\theta(P'(z))\ne0`$ and $`v(\theta(P'(z)))\le v_p(e)+\tfrac{e-1}e<\delta_k`$, so $`\theta(P'(z))\mid p^{\delta_k}`$. $`\square`$

**Claim 4 (Taylor expansion).** For a commutative ring $`B`$, $`F\in B[X]`$ and $`x,h\in B`$ there is $`r\in B`$ with $`F(x+h)=F(x)+F'(x)h+rh^2`$.

*Proof.* By $`B`$-linearity it suffices to treat the monomials $`F=X^\ell`$ ($`\ell\in\mathbb N`$). For $`\ell=0`$, $`F=1`$ and $`F'=0`$, so $`(x+h)^0=1=F(x)+F'(x)h+0\cdot h^2`$ and we take $`r=0`$. For $`\ell\ge1`$, $`F'=\ell X^{\ell-1}`$ and the binomial expansion gives

```math
(x+h)^\ell=x^\ell+\ell x^{\ell-1}h+h^2\sum_{i=2}^\ell\binom\ell ix^{\ell-i}h^{i-2},
```

where the sum is zero when $`\ell=1`$. $`\square`$

**Claim 5 (lifting the exponent in $`\mathcal O_C`$).** Let $`A\in\mathcal O_C`$ with $`A=0`$ or $`v(A)>1/(p-1)`$. Then $`(1+A)^m-1\mid p^{v_p(m)}A`$ for every integer $`m\ge1`$.

*Proof.* For $`A=0`$ both sides vanish. Let $`A\ne0`$, so $`v(A)`$ is finite and $`v(A)>1/(p-1)>0`$. (i) If $`m'\ge1`$ with $`p\nmid m'`$ and $`b\ne0`$ with $`v(b)>0`$, then $`(1+b)^{m'}-1=m'b+\sum_{i=2}^{m'}\binom{m'}ib^i`$ (empty sum for $`m'=1`$). Here $`v(m'b)=v(b)<\infty`$ and every remaining term has valuation $`\ge2v(b)>v(b)`$, so $`v((1+b)^{m'}-1)=v(b)<\infty`$ and in particular $`(1+b)^{m'}-1\ne0`$. (ii) If $`b\ne0`$ and $`v(b)>1/(p-1)`$, then $`(1+b)^p-1=pb+\sum_{i=2}^{p-1}\binom pib^i+b^p`$ (empty sum for $`p=2`$). Since $`0< v(b)<\infty`$, we have $`v(pb)=1+v(b)<\infty`$, every middle term has valuation $`\ge1+2v(b)>1+v(b)`$, and $`v(b^p)=v(b)+(p-1)v(b)>1+v(b)`$; hence $`v((1+b)^p-1)=1+v(b)<\infty`$ and $`(1+b)^p-1\ne0`$. Write $`m=p^km'`$ with $`k=v_p(m)`$ and $`m'\ge1`$, $`p\nmid m'`$. Put $`b_0=(1+A)^{m'}-1`$ and $`b_{j+1}=(1+b_j)^p-1`$. Then $`1+b_j=(1+A)^{p^jm'}`$, so $`(1+A)^m-1=b_k`$. By (i), $`b_0\ne0`$ and $`v(b_0)=v(A)>1/(p-1)`$; by (ii) and induction, $`b_j\ne0`$ and $`v(b_j)=v(A)+j>1/(p-1)`$ for all $`0\le j\le k`$. In particular $`b_k\ne0`$ and $`v(b_k)=v(A)+k=v(p^kA)`$, so $`(1+A)^m-1=b_k\mid p^{v_p(m)}A`$. $`\square`$

**Step 1 (choice of $`g`$).** By the Kummer chart axiom with $`\ell=p^a`$, there is $`\gamma\in\Gamma'`$ with $`\sigma(z)=[\varepsilon]^{p^a}z`$, where $`\sigma=\sigma_\gamma`$. Put $`g=(\varphi^0,\gamma)`$, an element of the [Galois monoid](../definitions/grh_gal_monoid.md).

**Step 2 (the unit $`\omega_0`$).** We have $`\theta(\sigma(E))=\sigma(\theta(E))=0`$ and $`\theta(\sigma^{-1}(E))=0`$. By Claim 0(b), $`\sigma(E)=E\omega_0`$ and $`\sigma^{-1}(E)=E\omega_1`$ for some $`\omega_0,\omega_1`$. Applying $`\sigma`$ to the second relation gives $`E=\sigma(E)\sigma(\omega_1)=E\omega_0\sigma(\omega_1)`$. Since $`E\ne0`$ in the domain $`A_{\inf}`$, $`\omega_0\sigma(\omega_1)=1`$, so $`\omega_0\in A_{\inf}^\times`$.

**Step 3.** By [the divisibility of Galois differences](grh_z_tau_mul_e_dvd_smul_sub.md) by $`z\tau E`$ with $`s=E`$, $`z\tau E\mid\sigma(E)-E=E(\omega_0-1)`$. Cancelling $`E\ne0`$ gives $`d\in A_{\inf}`$ with $`\omega_0-1=z\tau d`$.

**Step 4 (the unit $`\omega`$ and the element $`X`$).** Put $`\omega=\varphi^a(\omega_0)\in A_{\inf}^\times`$. We have $`\varphi^a(z)=z^{p^a}`$ ([iterated Frobenius](grh_phi_pow_smul_z.md) on $`z`$, with [powers of the Frobenius element acting](grh_phi_pow_smul.md) as $`\varphi^{\circ a}`$) and $`\varphi^a(\tau)=t^{p^a}-1=(1+\tau)^{p^a}-1\in\tau A_{\inf}`$. Hence $`z\tau\mid\varphi^a(z\tau)`$. Applying $`\varphi^a`$ to Step 3 gives $`\varphi^a(z\tau)\mid\varphi^a(\omega_0-1)`$. Next, $`\omega_0-1\mid\omega_0^m-1`$, and $`\omega_0^n-1=\epsilon_n(\omega_0^m-1)`$ with $`\epsilon_n=1`$ if $`n>0`$ and $`\epsilon_n=-\omega_0^n`$ if $`n<0`$. So $`\omega_0-1\mid\omega_0^n-1`$, and $`\varphi^a(\omega_0-1)\mid\varphi^a(\omega_0^n-1)=\omega^n-1`$. Altogether $`z\tau\mid\omega^n-1`$; choose $`X\in A_{\inf}`$ with

```math
\tau z\cdot X=\omega^n-1 .
```

**Step 5 (bound for $`\theta(\omega_0-1)`$).** Put $`h=\sigma(z)-z=([\varepsilon]^{p^a}-1)z=\mu\Sigma z`$ with $`\Sigma=\sum_{i< p^a}[\varepsilon]^i`$. By Claim 0(b),(c), $`\mu=\xi\tau=Ew\tau`$, so $`h=E\,w\tau z\Sigma`$. Take $`P,G`$ from Claim 3. The automorphism $`\sigma`$ fixes the coefficients $`\iota(\lambda)`$ of $`P`$, so

```math
P(z+h)=P(\sigma(z))=\sigma(P(z))=\sigma(E)\sigma(G)=E\,\omega_0\,\sigma(G).
```

By Claim 4, $`P(z+h)=EG+P'(z)\,Ew\tau z\Sigma+r\,E^2w^2\tau^2z^2\Sigma^2`$. Cancelling $`E`$ gives

```math
\omega_0\sigma(G)=G+P'(z)\,w\tau z\Sigma+E\,r\,w^2\tau^2z^2\Sigma^2 .
```

Apply $`\theta`$. We have $`\theta(E)=0`$, $`\theta(\sigma(G))=\theta(G)`$ by Claim 2 (as $`G\in\mathcal S`$), and $`\theta(\Sigma)=p^a`$ by Claim 0(c). Hence

```math
\theta(\omega_0-1)\,\theta(G)=\theta(P'(z))\,\theta(w)\,y\,\pi\,p^a .
```

So $`\theta(\omega_0-1)`$ divides the right side. Since $`\theta(P'(z))\mid p^{\delta_k}`$ and $`\theta(w)`$ is a unit, $`\theta(\omega_0-1)\mid p^{\delta_k+a}\pi y`$.

**Step 6 (bound for $`\theta(\omega_0^n-1)`$).** Put $`A=\theta(\omega_0)-1=\theta(\omega_0-1)=\pi\,y\,\theta(d)`$ (Step 3). If $`A\ne0`$, then by Claim 0(d),(e), $`v(A)\ge v(\pi)+v(y)\ge\frac1e+\frac1{p-1}>\frac1{p-1}`$. Claim 5 gives $`\theta(\omega_0^m-1)=(1+A)^m-1\mid p^{v_p(m)}A`$. With Step 4 ($`\omega_0^n-1=\epsilon_n(\omega_0^m-1)`$) and Step 5,

```math
\theta(\omega_0^n-1)\mid p^{v_p(m)+\delta_k+a}\,\pi y .
```

**Step 7 (the key divisibility $`\theta(\varphi^{-a}(X))\mid p^{c_{a,n}}`$).** Put $`\beta=\theta(\varphi^{-a}(z\tau))`$. By [no Frobenius iterate](grh_not_frob_e_dvd_z_tau.md) of $`E`$ divides $`z\tau`$ and [the divisibility criterion](grh_frob_e_dvd_iff.md), $`\beta\ne0`$. Since $`\omega^n-1=\varphi^a(\omega_0^n-1)`$,

```math
\beta\,\theta(\varphi^{-a}(X))=\theta\bigl(\varphi^{-a}(z\tau X)\bigr)=\theta(\omega_0^n-1).
```

Next, $`\pi y\mid\beta p^{2a}`$. For $`a=0`$ we have $`\beta=\pi y`$. For $`a\ge1`$, $`\pi\mid p`$ and $`y\mid p`$ (Claim 0(d),(e)), so $`\pi y\mid p^2\mid p^{2a}`$. With Step 6, $`\beta\,\theta(\varphi^{-a}(X))\mid\beta\,p^{v_p(m)+\delta_k+3a}=\beta\,p^{c_{a,n}}`$. Cancelling $`\beta\ne0`$ in the domain $`\mathcal O_C`$ gives $`\theta(\varphi^{-a}(X))\mid p^{c_{a,n}}`$.

**Step 8 (the four properties).** By Step 7 and the surjectivity of $`\theta`$, there is $`\upsilon_0\in A_{\inf}`$ with $`\theta(\varphi^{-a}(X))\,\theta(\upsilon_0)=p^{c_{a,n}}`$. Put $`\upsilon=\varphi^a(\upsilon_0)`$, and take $`g,\omega,X`$ from Steps 1 and 4. By the [compatibility of the iterated chart Frobenius](grh_frob_e_eq.md) and [powers of the Frobenius element](grh_phi_pow_smul.md), $`\varphi^a(E)`$ viewed in $`A_{\inf}`$ is $`\varphi^{\circ a}(E)`$.

1. By [the commutation](grh_smul_phi_pow_comm.md) of $`g`$ with Frobenius powers and Step 2, $`g\cdot\varphi^a(E)=\varphi^a(\sigma(E))=\varphi^a(\omega_0E)=\omega\,\varphi^a(E)`$.
2. By Claim 0(c), $`\varphi^{-a}([\varepsilon]^{p^a})=[\varepsilon]`$, so $`\theta(\varphi^{-a}(\sigma(z)-z))=\theta(\mu)\,\theta(\varphi^{-a}(z))=0`$. By [the divisibility criterion](grh_frob_e_dvd_iff.md), $`\varphi^a(E)\mid\sigma(z)-z`$. Since $`\sigma`$ fixes $`\iota(\Lambda)`$, Claim 1 with $`d=\varphi^a(E)`$ gives $`\varphi^a(E)\mid g\cdot s-s`$ for every $`s\in\mathcal S`$.
3. $`\theta(\varphi^{-a}(\upsilon X-p^{c_{a,n}}))=\theta(\upsilon_0)\,\theta(\varphi^{-a}(X))-p^{c_{a,n}}=0`$, so $`\varphi^a(E)\mid\upsilon X-p^{\mathrm{cost}(a,n)}`$ by the divisibility criterion.
4. $`\tau z\cdot X=\omega^n-1`$ by Step 4.

This proves the lemma. $`\blacksquare`$

## Formalization

Here `Lift.KummerChart.cost a n := padicValInt p n + (differentExp + 3 * a)`, and `a` is an explicit section variable.

```lean
lemma Lift.KummerChart.exists_depth_step (hn : n ≠ 0) : ∃ g : galMonoid, ∃ ω : _ˣ, ∃ υ X,
  g • (k.frobE a).1 = ↑ω * k.frobE a ∧ (∀ s : k.S, (k.frobE a).1 ∣ g • s - s) ∧
  (k.frobE a).1 ∣ υ * X - p ^ cost a n ∧ zTau * X = (ω ^ n).1 - 1
```
