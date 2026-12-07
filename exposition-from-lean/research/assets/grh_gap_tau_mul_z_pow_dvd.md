---
type: lemma
title: "Divisibility by tau times a power of z descends from B+ to A_inf"
status: draft
source:
  kind: note
depends_on: [grh_tau_dvd_of_theta_frob_end, grh_z_dvd_of_dvd_e_pow_mul, grh_b_plus_is_domain, lib_frobenius_xi_p_unit_amax]
uses_definitions: [lib_ainf_cyclotomic_elements, lib_amax_bmax, grh_lift_chart, grh_chart_s, grh_chart_z, grh_chart_e, lib_ainf, lib_fontaine_theta, grh_theta_amax, grh_theta_b_plus, grh_eps_root]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Chart.tau_mul_z_pow_dvd"
  module: "Lib.PadicHodge.Comparison.CrystallineLimit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Comparison/CrystallineLimit.lean"
  lines: "28-35"
---

## Statement

Let $`p`$ be a prime and let $`c=(f,\alpha,A(X),\varpi^\flat,e)`$ be a [chart](../definitions/grh_lift_chart.md), with [image subalgebra](../definitions/grh_chart_s.md) $`S\subseteq A_{\inf}`$, coordinate $`z=\alpha(X)`$ [↗](../definitions/grh_chart_z.md) and [element](../definitions/grh_chart_e.md) $`E=z^e\alpha(A)+p\in S`$. Write $`\tau=[\varepsilon^{1/p}]-1\in A_{\inf}`$ for the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), $`B^+`$ for the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`A_{\max}[1/p]`$, and $`\iota=\iota_{B^+/A_{\inf}}\colon A_{\inf}\to B^+`$ for the structure homomorphism.

Let $`n,h\in\mathbb N`$ and $`a\in A_{\inf}`$. If $`\iota(\tau z^n)`$ divides $`\iota(E^ha)`$ in $`B^+`$, then $`\tau z^n`$ divides $`a`$ in $`A_{\inf}`$.

## Proof

**Step 0 (standing facts).** Write $`\varphi`$ for the Witt vector Frobenius of $`A_{\inf}`$, a ring automorphism with $`\varphi([x])=[x^p]`$, and $`\theta\colon A_{\inf}\to\mathcal O_C\subseteq\mathbb C_p`$ for [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md), a ring homomorphism with $`\theta([x])=x^\sharp`$. We use the following facts.

(a) *Frobenius on $`B^+`$.* By [the extension of Frobenius](../library/colmez_theorie_iwasawa_representations/assets/lib_frobenius_xi_p_unit_amax.md) to $`A_{\max}`$, $`\varphi`$ extends to a ring endomorphism $`\Phi`$ of $`B^+`$, so $`\Phi\circ\iota=\iota\circ\varphi`$, and hence $`\Phi^k\circ\iota=\iota\circ\varphi^k`$ for every $`k\in\mathbb N`$.

(b) *Theta on $`B^+`$.* [Fontaine's map](../definitions/grh_theta_b_plus.md) on $`B^+`$ is a ring homomorphism $`\theta_{B^+}\colon B^+\to\mathbb C_p`$. Since [its restriction](../definitions/grh_theta_amax.md) to $`A_{\max}`$ extends $`\theta`$, we have $`\theta_{B^+}\circ\iota=\theta`$.

(c) *Values of $`\theta`$ on Frobenius twists.* Write $`\varepsilon^{1/p}=(\zeta_p,\zeta_{p^2},\dots)`$, so $`(\varepsilon^{1/p})^\sharp=\zeta_p\ne1`$ and $`\varepsilon^\sharp=1`$. For $`j\in\mathbb N`$,

```math
\varphi^{j+1}(\tau)=[\varepsilon^{p^j}]-1,\qquad \varphi^{j+1}(\xi)=\sum_{i=0}^{p-1}[\varepsilon^{p^j}]^i .
```

Because $`\sharp`$ is multiplicative, $`(\varepsilon^{p^j})^\sharp=1`$. Hence $`\theta(\varphi^{j+1}(\tau))=0`$ and $`\theta(\varphi^{j+1}(\xi))=p`$. Also $`\theta(\tau)=\zeta_p-1\ne0`$ and $`\theta(\xi)=\sum_{i=0}^{p-1}\zeta_p^i=0`$.

(d) *$`E`$ and $`\xi`$.* By axiom 7 of the [chart](../definitions/grh_lift_chart.md), there is a unit $`v\in A_{\inf}^\times`$ with $`Ev=\xi`$, where $`E=\alpha(X^eU+p)`$ is the [chart element](../definitions/grh_chart_e.md). So $`E=\xi w`$ with $`w=v^{-1}\in A_{\inf}^\times`$.

(e) *$`\theta(z)\ne0`$.* First, $`e\ge1`$. Indeed, if $`e=0`$ then $`E=\alpha(U)+p=\alpha(U)\bigl(1+p\,\alpha(U)^{-1}\bigr)`$, where $`\alpha(U)`$ is a unit because $`U`$ is a unit and $`\alpha`$ is a ring homomorphism. Since $`A_{\inf}`$ is $`p`$-adically complete, $`1+pA_{\inf}\subseteq A_{\inf}^\times`$, so $`E`$ would be a unit and then so would $`\xi=Ev`$. But $`\theta(\xi)=0`$ and $`\theta(1)=1\ne0`$, so $`\xi`$ is not a unit. Hence $`e\ge1`$, and $`E-p=z\cdot z^{e-1}\alpha(U)`$. Now $`\theta(E)=\theta(\xi)\theta(w)=0`$ by (c) and (d), so

```math
\theta(z)\,\theta\bigl(z^{e-1}\alpha(U)\bigr)=\theta(E)-p=-p\ne0
```

in $`\mathcal O_C`$. Hence $`\theta(z)\ne0`$.

(f) *Nonzero divisors.* By (b), (c) and (e), $`\theta_{B^+}(\iota(\tau))=\theta(\tau)\ne0`$ and $`\theta_{B^+}(\iota(z))=\theta(z)\ne0`$, so $`\iota(\tau)\ne0`$ and $`\iota(z)\ne0`$. Since $`B^+`$ [is an integral domain](grh_b_plus_is_domain.md), these elements can be cancelled: if $`\iota(\tau)x\mid\iota(\tau)y`$ in $`B^+`$ then $`x\mid y`$, and likewise for $`\iota(z)`$.

**Step 1 ($`\tau`$ divides $`a`$).** Fix $`j\in\mathbb N`$ and let $`\psi_j=\theta_{B^+}\circ\Phi^{j+1}\colon B^+\to\mathbb C_p`$, a ring homomorphism. Ring homomorphisms preserve divisibility, so the hypothesis gives $`\psi_j(\iota(\tau z^n))\mid\psi_j(\iota(E^ha))`$ in $`\mathbb C_p`$. By (a) and (b), $`\psi_j\circ\iota=\theta\circ\varphi^{j+1}`$. By (c),

```math
\psi_j(\iota(\tau z^n))=\theta(\varphi^{j+1}(\tau))\,\theta(\varphi^{j+1}(z))^n=0 .
```

An element divisible by $`0`$ is $`0`$, so $`\theta(\varphi^{j+1}(E^ha))=0`$. By (c) and (d),

```math
\theta(\varphi^{j+1}(E^ha))=p^h\,\theta(\varphi^{j+1}(w))^h\,\theta(\varphi^{j+1}(a)).
```

Here $`p^h\ne0`$ in the field $`\mathbb C_p`$ of characteristic $`0`$, and $`\theta(\varphi^{j+1}(w))`$ is the image of a unit under a ring homomorphism, hence a unit. Therefore $`\theta(\varphi^{j+1}(a))=0`$ for every $`j\in\mathbb N`$. By [divisibility](grh_tau_dvd_of_theta_frob_end.md) by $`\tau`$ from vanishing under Fontaine's map at all positive Frobenius iterates, $`\tau\mid a`$. Write $`a=\tau a'`$ with $`a'\in A_{\inf}`$.

**Step 2 (cancelling $`\tau`$).** The hypothesis now reads $`\iota(\tau)\iota(z)^n\mid\iota(\tau)\iota(E^ha')`$. By (f), $`\iota(z)^n\mid\iota(E^ha')`$ in $`B^+`$.

**Claim.** For every $`m\in\mathbb N`$ and every $`x\in A_{\inf}`$, if $`\iota(z)^m\mid\iota(E^hx)`$ in $`B^+`$ then $`z^m\mid x`$ in $`A_{\inf}`$.

*Proof.* Induction on $`m`$. For $`m=0`$ there is nothing to prove. Suppose the claim holds for $`m`$, and let $`\iota(z)^{m+1}\mid\iota(E^hx)`$. Then $`\iota(z)\mid\iota(E^hx)`$. By [the descent of divisibility](grh_z_dvd_of_dvd_e_pow_mul.md) by $`z`$ past powers of $`E`$ with $`k=h`$, $`z\mid x`$; write $`x=zy`$. Then $`\iota(z)\iota(z)^m\mid\iota(z)\iota(E^hy)`$. By (f), $`\iota(z)^m\mid\iota(E^hy)`$, so the induction hypothesis gives $`z^m\mid y`$. Hence $`z^{m+1}\mid zy=x`$.

**Conclusion.** The claim with $`m=n`$ and $`x=a'`$ gives $`a'=z^nb`$ for some $`b\in A_{\inf}`$. Hence $`a=\tau a'=\tau z^n b`$, so $`\tau z^n\mid a`$ in $`A_{\inf}`$.

## Formalization

```lean
lemma tau_mul_z_pow_dvd {n h a} (H : ainfToBPlus (tau * c.z ^ n) ∣ ainfToBPlus (c.E ^ h * a)) :
  tau * c.z ^ n ∣ a :=
```
