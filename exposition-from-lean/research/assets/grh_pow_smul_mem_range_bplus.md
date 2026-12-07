---
type: lemma
title: "Crystalline periods with Frobenius iterates in a fixed filtration step have bounded poles"
status: draft
source:
  kind: note
depends_on: [grh_algebra_map_mem_hodge_fil_one_iff, grh_algebra_map_mem_hodge_fil_iff_xi_pow_dvd, lib_ker_theta_generated_by_xi, lib_mu_ideal_intersection, lib_frobenius_xi_p_unit_amax]
uses_definitions: [grh_the_prime, lib_ainf, lib_ainf_cyclotomic_elements, lib_amax_bmax, grh_frob_gal, grh_bd_r_plus_2, grh_hodge_fil, lib_tilt_oc, lib_fontaine_theta, lib_bdr_plus, lib_bdr, grh_eps_root, grh_t_period, grh_t_unit_2, grh_theta_amax, grh_theta_b_plus, grh_theta_bd_r]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "pow_smul_mem_range_BPlus"
  module: "Lib.PadicHodge.PeriodRings.FundamentalKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/FundamentalKernel.lean"
  lines: "14-23"
---

## Statement

Let $`p`$ be [the fixed prime](../definitions/grh_the_prime.md), let $`A_{\inf}`$ be the [period ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md), let $`\mu=[\varepsilon]-1`$ be the [cyclotomic element](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), and let $`B^+=A_{\max}[1/p]`$ and $`B_{\mathrm{cris}}=B^+[1/\mu]`$ be the [period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md). For $`n\in\mathbb N`$ write $`\varphi^n`$ for the action on $`B_{\mathrm{cris}}`$ of the element $`(\varphi^n,1)`$ of the [Frobenius–Galois monoid](../definitions/grh_frob_gal.md). Let $`\mathrm{Fil}^\bullet B_{\mathrm{dR}}`$ be the [de Rham filtration](../definitions/grh_hodge_fil.md) of $`B_{\mathrm{dR}}=\mathrm{Frac}B_{\mathrm{dR}}^+`$, with $`B_{\mathrm{dR}}^+`$ the [positive de Rham ring](../definitions/grh_bd_r_plus_2.md), and view elements of $`B_{\mathrm{cris}}`$ in $`B_{\mathrm{dR}}`$ through the canonical map.

Let $`y\in B_{\mathrm{cris}}`$, $`a\in\mathbb N`$, and $`\nu\in A_{\inf}`$ with $`\mu\mid\nu`$ in $`A_{\inf}`$. If

```math
\varphi^n(y)\in\mathrm{Fil}^{-a}B_{\mathrm{dR}}\qquad\text{for every }n\in\mathbb N,
```

then there is $`c\in B^+`$ whose image in $`B_{\mathrm{cris}}`$ is $`\nu^a\,y`$, with $`\nu`$ acting through the canonical map $`A_{\inf}\to B_{\mathrm{cris}}`$.

## Proof

**Notation and standing facts.** Write $`\iota_A\colon A_{\inf}\to A_{\max}`$ for the structure map, and $`X\in A_{\max}`$ for the image of the variable of $`A_{\inf}[X]/(pX-\xi)`$, so that $`pX=\iota_A(\xi)`$. Write $`\lambda\colon B^+\to B_{\mathrm{cris}}`$ for the localization map, $`\kappa\colon B^+\to B_{\mathrm{dR}}^+`$ for the completion map, $`j\colon B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$ for the inclusion into the fraction field, and $`\iota_{\mathrm{cris}}\colon B_{\mathrm{cris}}\to B_{\mathrm{dR}}`$ for the canonical map. Images of elements of $`A_{\inf}`$ in $`A_{\max}`$, $`B^+`$, $`B_{\mathrm{cris}}`$ or $`B_{\mathrm{dR}}^+`$ are written with the same letter when no confusion can arise. In particular $`\mu`$ also denotes its image in $`B^+`$ and in $`B_{\mathrm{cris}}`$. We use the following facts, all part of the constructions.

- (F1) The canonical map $`\iota_{\mathrm{cris}}`$ is, by construction, the extension of $`j\circ\kappa`$ to the localization $`B^+[1/\mu]`$. The extension exists because the image $`j(\kappa(\mu))`$ of $`\mu`$ is a nonzero element, hence a unit, of the field $`B_{\mathrm{dR}}`$. Hence $`\iota_{\mathrm{cris}}\circ\lambda=j\circ\kappa`$.
- (F2) By the definition of $`\theta_{\mathrm{dR}}`$ [↗](../definitions/grh_theta_bd_r.md), $`\theta_{\mathrm{dR}}(\kappa(b))=\bar\theta(b+I)=\theta_{B^+}(b)`$ for $`b\in B^+`$. By the definitions of $`\theta_{B^+}`$ [↗](../definitions/grh_theta_b_plus.md) and $`\theta_{\max}`$ [↗](../definitions/grh_theta_amax.md), $`\theta_{B^+}`$ is a ring homomorphism $`B^+\to\mathbb C_p`$ with $`\theta_{B^+}(a)=\theta(a)`$ for $`a\in A_{\inf}`$.
- (F3) Each element of the [Frobenius–Galois monoid](../definitions/grh_frob_gal.md) acts on $`A_{\inf}`$, $`A_{\max}`$, $`B^+`$ and $`B_{\mathrm{cris}}`$ by ring endomorphisms. The canonical maps $`A_{\inf}\to A_{\max}\to B^+\to B_{\mathrm{cris}}`$ are equivariant. The element $`(\varphi^n,1)`$ acts on $`A_{\inf}`$ as $`\varphi^n`$, the $`n`$-th iterate of the Witt vector Frobenius of $`A_{\inf}`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md). On $`A_{\max}`$ and $`B^+`$ this is the unique extension of $`\varphi`$ from [Frobenius of ξ is p times a unit of A_max](../library/colmez_theorie_iwasawa_representations/assets/lib_frobenius_xi_p_unit_amax.md). On $`B_{\mathrm{cris}}=B^+[1/\mu]`$ it is the extension to the localization, which exists because $`\varphi(\mu)=\varphi(\xi)\mu`$ with $`\varphi(\xi)=p\cdot(\text{unit})`$ invertible in $`B^+`$. We write $`\varphi^n`$ for the action of $`(\varphi^n,1)`$ on each of these rings.
- (F4) By the definitions of $`A_{\inf}`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) and $`A_{\max}`$ [↗](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), both rings are $`p`$-adically complete and separated. Moreover, every $`w\in A_{\max}`$ is a $`p`$-adically convergent sum $`\sum_{n\ge0}a_nX^n`$ with $`a_n\in A_{\inf}`$ and $`a_n\to0`$. In particular, there is a polynomial $`P\in A_{\inf}[X]`$ with $`w-P(X)\in pA_{\max}`$: take a partial sum $`P(X)=\sum_{n< M}a_nX^n`$ with $`M`$ large enough.

**Claim 1.** For every $`n\in\mathbb N`$ we have $`\theta(\varphi^n(\mu))=0`$, and hence $`\xi\mid\varphi^n(\mu)`$ in $`A_{\inf}`$.

*Proof.* By the [definition of the cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) and of $`\varepsilon^{1/p}`$ [↗](../definitions/grh_eps_root.md), $`\mu=[\varepsilon]-1`$ with $`\varepsilon=(\varepsilon^{1/p})^p`$ and $`\varepsilon^\sharp=1`$. The Witt vector Frobenius sends $`[x]`$ to $`[x^p]`$, so $`\varphi^n(\mu)=[\varepsilon^{p^n}]-1`$. Since [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) satisfies $`\theta([x])=x^\sharp`$ and $`x\mapsto x^\sharp`$ is multiplicative, $`\theta(\varphi^n(\mu))=(\varepsilon^\sharp)^{p^n}-1=0`$. By [the kernel of θ is generated by ξ](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md), $`\ker\theta=\xi A_{\inf}`$, so $`\xi\mid\varphi^n(\mu)`$. $`\square`$

**Claim 2.** Put $`\tau=[\varepsilon^{1/p}]-1\in A_{\inf}`$. Then $`\mu=\xi\tau`$, and $`\xi=p+\tau g`$ for some $`g\in A_{\inf}`$.

*Proof.* Teichmüller lifts are multiplicative, so $`[\varepsilon^{1/p}]^p=[\varepsilon]`$. The geometric sum gives $`\xi\tau=\bigl(\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i\bigr)\bigl([\varepsilon^{1/p}]-1\bigr)=[\varepsilon]-1=\mu`$. Moreover $`[\varepsilon^{1/p}]^i=(1+\tau)^i=1+\tau\sum_{k=1}^{i}\binom ik\tau^{k-1}`$. Summing over $`0\le i\le p-1`$ gives $`\xi=p+\tau g`$ with $`g=\sum_{i=0}^{p-1}\sum_{k=1}^{i}\binom ik\tau^{k-1}\in A_{\inf}`$. $`\square`$

**Claim 3.** For every $`w\in A_{\max}`$ there are $`a\in A_{\inf}`$ and $`z\in A_{\max}`$ with $`p^2w=\iota_A(a)+\iota_A(\mu)z`$.

*Proof.* *(a) Expansion.* Using (F4) repeatedly, choose $`w_0=w`$ and, for $`j\ge0`$, polynomials $`P_j\in A_{\inf}[X]`$ and elements $`w_{j+1}\in A_{\max}`$ with $`w_j=P_j(X)+pw_{j+1}`$. By induction,
```math
w=\sum_{j< J}p^jP_j(X)+p^Jw_J\qquad\text{for every }J.
```

*(b) A limit lemma.* Let $`w`$ and $`P_j`$ be as in (a). Suppose that $`e,\delta\in A_{\inf}`$ and $`q_j\in A_{\max}`$ ($`j\ge0`$) satisfy
```math
pP_j(X)=p\,\iota_A(P_j(e))+\iota_A(\delta)\,q_j\qquad\text{in }A_{\max},\ \text{for every }j\ge0 .
```
Then
```math
pw=p\,\iota_A(\alpha)+\iota_A(\delta)\,\zeta,\qquad \alpha=\sum_{j\ge0}p^jP_j(e)\in A_{\inf},\quad \zeta=\sum_{j\ge0}p^jq_j\in A_{\max},
```
where both series converge by $`p`$-adic completeness (F4). To see this, multiply the identity in (a) by $`p`$ and insert the hypothesis for each $`j< J`$. For every $`J`$ the difference $`pw-p\iota_A(\alpha)-\iota_A(\delta)\zeta`$ then equals
```math
p^{J+1}w_J-p\,\iota_A\Bigl(\sum_{j\ge J}p^jP_j(e)\Bigr)-\iota_A(\delta)\sum_{j\ge J}p^jq_j .
```
Each tail $`\sum_{j\ge J}p^j(\cdot)`$ equals $`p^J\sum_{j\ge J}p^{j-J}(\cdot)`$, and $`\iota_A(p^JA_{\inf})\subseteq p^JA_{\max}`$. So the difference lies in $`p^JA_{\max}`$ for every $`J`$, and it vanishes because $`A_{\max}`$ is $`p`$-adically separated.

*(c) First step: $`pw\in\iota_A(A_{\inf})+\iota_A(\tau)A_{\max}`$.* For $`P\in A_{\inf}[X]`$ write $`P(X)-P(1)=(X-1)Q(X)`$ with $`Q\in A_{\inf}[X]`$ (division by the monic $`X-1`$). By Claim 2, in $`A_{\max}`$ we have $`p(X-1)=\iota_A(\xi)-p=\iota_A(\tau g)`$. Hence $`pP(X)=p\iota_A(P(1))+\iota_A(\tau)\,\iota_A(g)Q(X)`$. Applying (b) with $`e=1`$, $`\delta=\tau`$ and $`q_j=\iota_A(g)Q_j(X)`$, where $`Q_j`$ is the quotient attached to $`P_j`$, gives $`pw=\iota_A(a_1)+\iota_A(\tau)z_1`$ with $`a_1=p\alpha\in A_{\inf}`$ and $`z_1\in A_{\max}`$.

*(d) Second step: $`pz_1\in\iota_A(A_{\inf})+\iota_A(\xi)A_{\max}`$.* Expand $`z_1`$ as in (a), with polynomials $`P'_j`$. For $`P\in A_{\inf}[X]`$ write $`P(X)=P(0)+XR(X)`$ with $`R\in A_{\inf}[X]`$. Then $`pP(X)=p\iota_A(P(0))+\iota_A(\xi)R(X)`$, because $`pX=\iota_A(\xi)`$. Applying (b) to $`z_1`$ and the $`P'_j`$, with $`e=0`$, $`\delta=\xi`$ and $`q_j=R_j(X)`$ where $`P'_j(X)=P'_j(0)+XR_j(X)`$, gives $`pz_1=\iota_A(a_2)+\iota_A(\xi)z_2`$ with $`a_2\in A_{\inf}`$ and $`z_2\in A_{\max}`$.

*(e) Combination.* By Claim 2,
```math
p^2w=p\iota_A(a_1)+\iota_A(\tau)\bigl(\iota_A(a_2)+\iota_A(\xi)z_2\bigr)=\iota_A(pa_1+\tau a_2)+\iota_A(\mu)z_2 .
```
So $`a=pa_1+\tau a_2`$ and $`z=z_2`$ work. $`\square`$

**Claim 4.** Every $`c\in B^+`$ can be written $`c=p^{-d}a+\mu w`$ with $`d\in\mathbb N`$, $`a\in A_{\inf}`$ and $`w\in B^+`$.

*Proof.* Since $`B^+=A_{\max}[1/p]`$, we have $`c=p^{-m}w'`$ for some $`m\in\mathbb N`$ and $`w'\in A_{\max}`$. By Claim 3, $`p^2w'=a+\mu z`$. Hence $`c=p^{-(m+2)}a+\mu\cdot p^{-(m+2)}z`$. $`\square`$

**Claim 5.** Let $`c\in B^+`$ satisfy $`\theta_{B^+}(\varphi^n(c))=0`$ for every $`n\in\mathbb N`$. Then $`\mu\mid c`$ in $`B^+`$.

*Proof.* Write $`c=p^{-d}a+\mu w`$ as in Claim 4. By (F3), $`\varphi^n`$ is a ring endomorphism of $`B^+`$ extending $`\varphi^n`$ on $`A_{\inf}`$. In particular it fixes $`p`$ and hence $`p^{-d}`$, so $`\varphi^n(c)=p^{-d}\varphi^n(a)+\varphi^n(\mu)\varphi^n(w)`$. Apply the ring homomorphism $`\theta_{B^+}`$ and use (F2):
```math
0=\theta_{B^+}(\varphi^n(c))=p^{-d}\,\theta(\varphi^n(a))+\theta(\varphi^n(\mu))\,\theta_{B^+}(\varphi^n(w))=p^{-d}\,\theta(\varphi^n(a)),
```
where the last step is Claim 1. Thus $`\theta(\varphi^n(a))=0`$ in $`\mathcal O_C\subseteq\mathbb C_p`$ for every $`n\ge0`$. By [the μ-ideal as an intersection of Frobenius twists of ker θ](../library/bhatt_integral_padic_hodge/assets/lib_mu_ideal_intersection.md), $`\mu\mid a`$ in $`A_{\inf}`$, say $`a=\mu a'`$. Then $`c=\mu\,(p^{-d}a'+w)`$ in $`B^+`$. $`\square`$

**Claim 6.** For $`m,k\in\mathbb Z`$ we have $`\mathrm{Fil}^m B_{\mathrm{dR}}\cdot\mathrm{Fil}^kB_{\mathrm{dR}}\subseteq\mathrm{Fil}^{m+k}B_{\mathrm{dR}}`$. For $`k\ge1`$ we have $`\mathrm{Fil}^kB_{\mathrm{dR}}\subseteq\mathrm{Fil}^1B_{\mathrm{dR}}`$.

*Proof.* By the [definition of the filtration](../definitions/grh_hodge_fil.md), $`\mathrm{Fil}^k B_{\mathrm{dR}}=\{j(b)t^k: b\in B_{\mathrm{dR}}^+\}`$, where $`t=j(t_+)`$ is the image of [Fontaine's period](../definitions/grh_t_period.md) $`t_+\in B_{\mathrm{dR}}^+`$, and powers are taken in the [unit group](../definitions/grh_t_unit_2.md). For the first inclusion, $`j(b)t^m\cdot j(b')t^k=j(bb')t^{m+k}`$. For the second, with $`k\ge1`$, $`j(b)t^k=j(b)j(t_+)^{k-1}t=j(bt_+^{k-1})t\in\mathrm{Fil}^1B_{\mathrm{dR}}`$. $`\square`$

**Main argument.** Choose $`s\in A_{\inf}`$ with $`\nu=\mu s`$, and put $`x=\nu^ay=\mu^as^ay\in B_{\mathrm{cris}}`$. We prove by induction on $`N\in\mathbb N`$:

> $`(\mathrm P_N)`$ If some $`c\in B^+`$ satisfies $`\lambda(c)=\mu^Nx`$ in $`B_{\mathrm{cris}}`$, then $`x\in\lambda(B^+)`$.

Since $`B_{\mathrm{cris}}=B^+[1/\mu]`$, every element of $`B_{\mathrm{cris}}`$ has the form $`\lambda(c)\mu^{-N}`$. Hence such $`N`$ and $`c`$ exist for $`x`$, and $`(\mathrm P_N)`$ for all $`N`$ gives the statement.

*Base case.* For $`N=0`$, $`\lambda(c)=x`$ and there is nothing to prove.

*Induction step.* Assume $`(\mathrm P_N)`$, and let $`c\in B^+`$ satisfy $`\lambda(c)=\mu^{N+1}x=\mu^{a+N+1}s^ay`$. Fix $`n\in\mathbb N`$ and put
```math
e_n=\varphi^n(\mu)^{a+N+1}\varphi^n(s)^a\in A_{\inf}.
```
By (F3), $`\varphi^n`$ is a ring endomorphism of $`B_{\mathrm{cris}}`$, commutes with $`\lambda`$, and acts on images of $`A_{\inf}`$ through $`\varphi^n`$ on $`A_{\inf}`$. Applying it gives
```math
\lambda(\varphi^n(c))=\varphi^n(\lambda(c))=e_n\cdot\varphi^n(y)\qquad\text{in }B_{\mathrm{cris}}.
```
Apply $`\iota_{\mathrm{cris}}`$ and use (F1), together with $`e_n=\lambda(e_n)`$ (image of $`A_{\inf}`$ in $`B_{\mathrm{cris}}`$ through $`B^+`$):
```math
j(\kappa(\varphi^n(c)))=j(\kappa(e_n))\cdot\iota_{\mathrm{cris}}(\varphi^n(y)).
```
By Claim 1, $`\xi^{a+N+1}\mid\varphi^n(\mu)^{a+N+1}`$, hence $`\xi^{a+N+1}\mid e_n`$ in $`A_{\inf}`$. Mapping to $`B_{\mathrm{dR}}^+`$ gives $`\xi_+^{a+N+1}\mid\kappa(e_n)`$. By [Hodge filtration membership and divisibility by powers of ξ](grh_algebra_map_mem_hodge_fil_iff_xi_pow_dvd.md), $`j(\kappa(e_n))\in\mathrm{Fil}^{a+N+1}B_{\mathrm{dR}}`$. By hypothesis, $`\iota_{\mathrm{cris}}(\varphi^n(y))\in\mathrm{Fil}^{-a}B_{\mathrm{dR}}`$. Claim 6 then gives
```math
j(\kappa(\varphi^n(c)))\in\mathrm{Fil}^{(a+N+1)-a}B_{\mathrm{dR}}=\mathrm{Fil}^{N+1}B_{\mathrm{dR}}\subseteq\mathrm{Fil}^1B_{\mathrm{dR}}.
```
By [membership in the first de Rham filtration step and vanishing under θ](grh_algebra_map_mem_hodge_fil_one_iff.md), applied to $`\kappa(\varphi^n(c))\in B_{\mathrm{dR}}^+`$, we get $`\theta_{\mathrm{dR}}(\kappa(\varphi^n(c)))=0`$. By (F2) this is $`\theta_{B^+}(\varphi^n(c))=0`$.

This holds for every $`n\in\mathbb N`$, so Claim 5 gives $`c=\mu d`$ for some $`d\in B^+`$. Then $`\mu\lambda(d)=\lambda(c)=\mu^{N+1}x`$ in $`B_{\mathrm{cris}}`$. Since $`\mu`$ is a unit of $`B_{\mathrm{cris}}=B^+[1/\mu]`$, cancelling gives $`\lambda(d)=\mu^Nx`$. By $`(\mathrm P_N)`$, $`x\in\lambda(B^+)`$. This proves $`(\mathrm P_{N+1})`$.

Hence there is $`c\in B^+`$ with $`\lambda(c)=x=\nu^a\,y`$, as claimed. $`\blacksquare`$

## Formalization

```lean
lemma pow_smul_mem_range_BPlus (y : Bcris) (a : ℕ) {ν} (hν : mu ∣ ν) (h : ∀ n,
  ↑((⟨.ofAdd n, 1⟩ : FrobGal) • y) ∈ hodgeFil (-a)) : ∃ c : BPlus, c = ν ^ a • y :=
```
