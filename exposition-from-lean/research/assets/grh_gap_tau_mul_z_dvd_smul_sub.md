---
type: lemma
title: "tau z divides the Galois difference of a bicommutant element"
status: draft
source:
  kind: note
depends_on: [grh_z_dvd_sub, grh_tau_dvd_of_theta_frob_end, grh_gap_frob_end_mem_bicommutant, lib_ker_theta_generated_by_xi, grh_period_ring_actions]
uses_definitions: [lib_ainf_cyclotomic_elements, lib_amax_bmax, grh_lift_chart, grh_chart_s, grh_chart_z, grh_chart_e, grh_fixes_theta_z, grh_bicommutant, lib_ainf, lib_fontaine_theta, grh_fixes_lambda, grh_amax_image, grh_theta_amax, grh_theta_b_plus, grh_extend_to_b_plus, grh_coord0, grh_frob_gal]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Chart.tau_mul_z_dvd_smul_sub"
  module: "Lib.PadicHodge.Comparison.CrystallineLimit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Comparison/CrystallineLimit.lean"
  lines: "45-53"
---

## Statement

Let $`p`$ be a prime and let $`c=(f,\alpha,A(X),\varpi^\flat,e)`$ be a [chart](../definitions/grh_lift_chart.md), with [image subalgebra](../definitions/grh_chart_s.md) $`S\subseteq A_{\inf}`$, coordinate $`z=\alpha(X)`$ [↗](../definitions/grh_chart_z.md) and [element](../definitions/grh_chart_e.md) $`E=z^e\alpha(A)+p\in S`$. Write $`\tau=[\varepsilon^{1/p}]-1\in A_{\inf}`$ for the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), $`B^+`$ for the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`A_{\max}[1/p]`$, and $`\iota=\iota_{B^+/A_{\inf}}\colon A_{\inf}\to B^+`$ for the structure homomorphism.

Let $`t\in G_p`$ (the absolute Galois group of $`\mathbb Q_p`$) [fix](../definitions/grh_fixes_theta_z.md) $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$. Then for every $`y`$ in the [bicommutant](../definitions/grh_bicommutant.md) $`S_B\subseteq B^+`$, the element $`\iota(\tau z)`$ divides $`t\cdot y-y`$ in $`B^+`$.

## Proof

**Setup.** We use the following structure.

- $`A_{\inf}=W(\mathcal O^\flat)`$ is $`p`$-adically [complete](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md); its Witt vector Frobenius $`\varphi`$ satisfies $`\varphi([x])=[x^p]`$, and $`G_p`$ acts on it by ring automorphisms commuting with $`\varphi`$. [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta\colon A_{\inf}\to\mathcal O_C`$ is a $`G_p`$-equivariant ring homomorphism with $`\theta([x])=x^\sharp`$.
- By [the definition](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`A_{\max}`$, every $`b\in A_{\max}`$ is a $`p`$-adically convergent sum $`b=\sum_{n\ge0}a_nx^n`$ with $`x=\xi/p\in A_{\max}`$, $`a_n\in A_{\inf}`$, $`a_n\to0`$ $`p`$-adically; $`A_{\max}`$ is $`p`$-adically complete, and $`B^+=A_{\max}[1/p]`$, so for every $`y\in B^+`$ some $`p^ky`$ lies in the [image](../definitions/grh_amax_image.md) $`I`$ of $`A_{\max}`$. We write $`\iota`$ also for the maps $`A_{\inf}\to A_{\max}\to B^+`$; ring homomorphisms between these rings preserve $`p`$-adic convergence.
- By [parts 3 and 5 of the period-ring actions](grh_period_ring_actions.md), the [product monoid](../definitions/grh_frob_gal.md) $`\varphi^{\mathbb N}\times G_p`$ (identifying $`\varphi^n`$ with $`n\in\mathbb N`$, with componentwise multiplication $`(\varphi^n,g)(\varphi^k,h)=(\varphi^{n+k},gh)`$) acts on $`B^+`$ by unital ring endomorphisms compatibly with $`A_{\inf}`$-scalars. In this action, the Frobenius $`\varphi`$ is the action of $`(\varphi,1)`$, and by [parts 7 and 8](grh_period_ring_actions.md) (applied to the commutative rings $`A_{\inf}`$ and $`B^+`$ with their compatible $`\varphi^{\mathbb N}\times G_p`$-actions) each $`g\in G_p`$ acts via $`(\varphi^0,g)`$ as a unital ring endomorphism compatible with $`A_{\inf}`$-scalars. Evaluating the scalar-compatibility identity $`m\cdot(\iota(a)u)=\iota(m\cdot a)(m\cdot u)`$ at $`u=1`$ gives $`\varphi(\iota(a))=\iota(\varphi(a))`$ and $`g\cdot\iota(a)=\iota(g\cdot a)`$; since each $`g`$ acts by a unital ring endomorphism, $`g\cdot p=p`$. In $`\varphi^{\mathbb N}\times G_p`$, the elements $`(\varphi,1)`$ and $`(\varphi^0,g)`$ satisfy $`(\varphi^0,g)(\varphi,1)=(\varphi,g)=(\varphi,1)(\varphi^0,g)`$, so $`g\cdot\varphi(u)=\varphi(g\cdot u)`$ for all $`u\in B^+`$, and hence by induction $`g\cdot\varphi^n(u)=\varphi^n(g\cdot u)`$ for every $`n\ge0`$.
- [The map](../definitions/grh_theta_b_plus.md) $`\theta_{B^+}\colon B^+\to\mathbb C_p`$ is a ring homomorphism with $`\theta_{B^+}(\iota(a))=\theta(a)`$ for $`a\in A_{\inf}`$, since $`\theta_{\max}`$ [↗](../definitions/grh_theta_amax.md) extends $`\theta`$.
- Let $`\lambda_0\colon A_{\inf}\to S`$ be the [distinguished coordinate](../definitions/grh_coord0.md): $`S`$-linear with $`\lambda_0(s)=s`$ for $`s\in S`$. Let $`\widehat\lambda_0\colon B^+\to B^+`$ be the [chosen extension](../definitions/grh_extend_to_b_plus.md) of $`\lambda_0`$ (followed by $`S\subseteq A_{\inf}`$): it is $`S`$-linear ($`S`$ acting through $`\iota`$), satisfies $`\widehat\lambda_0(\iota(a))=\iota(\lambda_0(a))`$, and maps $`I`$ into $`I`$.

Let $`|\cdot|`$ be the absolute value of $`\mathbb C_p`$, with $`|p|=p^{-1}`$ and $`\mathcal O_C=\{|u|\le1\}`$. The action of $`G_p`$ on $`\mathbb C_p`$ preserves $`|\cdot|`$ (uniqueness of the extension of $`|\cdot|_p`$ to $`\overline{\mathbb Q}_p`$, Neukirch, *Algebraic Number Theory*, Ch. II, Thm. 4.8, and continuity), hence preserves $`\mathcal O_C`$.

**Claim 1.** $`\theta(E)=0`$, $`e\ge1`$, and $`0<|\theta(z)|<1`$.

*Proof.* By [the chart axioms](../definitions/grh_lift_chart.md) and [the definition](../definitions/grh_chart_e.md) of $`E`$, $`Ev=\xi`$ for a unit $`v`$ of $`A_{\inf}`$. By [the description](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md) of $`\ker\theta`$, $`\theta(\xi)=0`$, so $`\theta(E)\theta(v)=0`$ with $`\theta(v)`$ a unit, and $`\theta(E)=0`$. The element $`\alpha(A)`$ is a unit of $`A_{\inf}`$, as $`A(X)`$ is a unit. If $`e=0`$, then $`E=\alpha(A)\bigl(1+p\,\alpha(A)^{-1}\bigr)`$ is a unit, because $`1+pA_{\inf}\subseteq A_{\inf}^\times`$ by $`p`$-adic completeness (geometric series); then $`\theta(E)`$ is a unit of $`\mathcal O_C`$, contradicting $`\theta(E)=0`$. So $`e\ge1`$. Applying $`\theta`$ to $`E=z^e\alpha(A)+p`$ gives $`\theta(z)^e\,\theta(\alpha(A))=-p`$ with $`\theta(\alpha(A))\in\mathcal O_C^\times`$, so $`|\theta(z)|^e=p^{-1}`$, and $`0<|\theta(z)|<1`$ since $`e\ge1`$.

**Claim 2.** For every $`s\in S`$, $`t\cdot\theta(s)=\theta(s)`$.

*Proof.* Write $`\iota_\Lambda\colon W(\mathbb F_{p^f})\to A_{\inf}`$ for the coefficient map, and $`s=\alpha(F)`$ with $`F=\sum_na_nX^n`$. For $`N\ge0`$ write $`F=P_N+X^NG_N`$ with $`P_N=\sum_{n< N}a_nX^n`$ and $`G_N\in W(\mathbb F_{p^f})[[X]]`$. Since $`\alpha`$ is a $`W(\mathbb F_{p^f})`$-algebra homomorphism,

```math
\theta(s)=\sum_{n< N}\theta(\iota_\Lambda(a_n))\,\theta(z)^n+\theta(z)^N\theta(\alpha(G_N)).
```

By equivariance of $`\theta`$ and the hypothesis that $`t`$ [fixes](../definitions/grh_fixes_lambda.md) $`\iota_\Lambda(W(\mathbb F_{p^f}))`$ pointwise, $`t\cdot\theta(\iota_\Lambda(a_n))=\theta(\iota_\Lambda(a_n))`$; and $`t\cdot\theta(z)=\theta(z)`$ by hypothesis. Hence $`t\cdot\theta(s)-\theta(s)=\theta(z)^N\bigl(t\cdot\theta(\alpha(G_N))-\theta(\alpha(G_N))\bigr)`$. The bracket lies in $`\mathcal O_C`$, so $`|t\cdot\theta(s)-\theta(s)|\le|\theta(z)|^N`$ for every $`N`$. By Claim 1 this tends to $`0`$, so $`t\cdot\theta(s)=\theta(s)`$.

**Claim 3.** Let $`b\in B^+`$ with $`\theta_{B^+}(\varphi^{n}(b))=0`$ for every $`n\ge1`$. Then $`\iota(\tau)\mid b`$ in $`B^+`$.

*Proof.* Put $`\mu=[\varepsilon]-1`$. Then $`\mu=\xi\tau`$ ([the cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md)). Also $`\xi-p=\sum_{i=0}^{p-1}\bigl([\varepsilon^{1/p}]^i-1\bigr)`$, and each summand is divisible by $`[\varepsilon^{1/p}]-1=\tau`$; so $`\xi-p=\tau c`$ with $`c\in A_{\inf}`$, and $`\mu c=\xi(\xi-p)`$.

First, for every $`b_0\in A_{\max}`$ there are $`a\in A_{\inf}`$ and $`w\in A_{\max}`$ with $`p^2b_0=a+\mu w`$. Indeed, with $`x=\xi/p`$ and $`S_n=\sum_{i=0}^{n-2}x^i\in A_{\max}`$ for $`n\ge1`$ (so $`S_1=0`$), we have in $`A_{\max}`$

```math
\mu c\,S_n=\xi(\xi-p)S_n=p^2x(x-1)S_n=p^2(x^n-x),\qquad\text{so}\qquad p^2x^n=p\xi+\mu c\,S_n\quad(n\ge1).
```

Write $`b_0=\sum_na_nx^n`$ as in the setup. Since $`a_n\to0`$ $`p`$-adically, $`\sum_{n\ge1}a_n`$ converges in $`A_{\inf}`$ and $`\sum_{n\ge1}a_nS_n`$ converges in $`A_{\max}`$. Summing termwise, $`p^2b_0=a+\mu w`$ with $`a=p^2a_0+p\xi\sum_{n\ge1}a_n\in A_{\inf}`$ and $`w=c\sum_{n\ge1}a_nS_n\in A_{\max}`$.

Now choose $`k`$ with $`p^kb=\iota(b_0)`$, $`b_0\in A_{\max}`$, and write $`p^2b_0=a+\mu w`$ as above. Then $`p^{k+2}b=\iota(a)+\iota(\mu)\iota(w)`$ in $`B^+`$. For $`n\ge1`$, applying $`\theta_{B^+}\circ\varphi^n`$ and using $`\varphi^n\circ\iota=\iota\circ\varphi^n`$,

```math
0=p^{k+2}\theta_{B^+}(\varphi^nb)=\theta(\varphi^na)+\theta(\varphi^n\mu)\,\theta_{B^+}(\varphi^n\iota(w)).
```

Here $`\varphi^n\mu=[\varepsilon^{p^n}]-1`$, so $`\theta(\varphi^n\mu)=(\varepsilon^\sharp)^{p^n}-1=0`$, as $`\varepsilon^\sharp=1`$. Hence $`\theta(\varphi^{j+1}(a))=0`$ for every $`j\ge0`$. By [divisibility](grh_tau_dvd_of_theta_frob_end.md) by $`\tau`$ from Frobenius iterates, $`\tau\mid a`$ in $`A_{\inf}`$. Also $`\tau\mid\mu`$. So $`\iota(\tau)\mid p^{k+2}b`$, and since $`p`$ is a unit in $`B^+`$, $`\iota(\tau)\mid b`$.

**Claim 4.** For every $`y'\in S_B`$ there are $`k\ge0`$, $`s\in S`$ and $`w\in B^+`$ with $`p^ky'=\iota(s)+\iota(E)\,w`$.

*Proof.* Since $`\widehat\lambda_0`$ is $`S`$-linear and maps $`I`$ into $`I`$, the [definition of the bicommutant](../definitions/grh_bicommutant.md) gives $`\widehat\lambda_0(y'u)=y'\widehat\lambda_0(u)`$ for all $`u\in B^+`$; with $`u=1`$, $`\widehat\lambda_0(y')=y'\,\iota(\lambda_0(1))=y'`$. Choose $`k`$ with $`p^ky'=\iota(b_0)`$, $`b_0=\sum_na_nx^n\in A_{\max}`$. The series $`c'=\sum_{n\ge1}a_nx^{n-1}`$ converges in $`A_{\max}`$ and $`b_0=a_0+xc'`$, so $`p^ky'=\iota(a_0)+\iota(\xi)\,w'`$ with $`w'=p^{-1}\iota(c')\in B^+`$. With $`\xi=Ev`$ (Claim 1) and $`S`$-linearity of $`\widehat\lambda_0`$ (note $`p,E\in S`$),

```math
p^ky'=\widehat\lambda_0(p^ky')=\widehat\lambda_0(\iota(a_0))+\iota(E)\,\widehat\lambda_0(\iota(v)w')=\iota(\lambda_0(a_0))+\iota(E)\,w,
```

with $`s=\lambda_0(a_0)\in S`$ and $`w=\widehat\lambda_0(\iota(v)w')`$.

**Step 1.** By [divisibility of Galois differences](grh_z_dvd_sub.md) by $`z`$, applicable because $`t`$ fixes $`W(\mathbb F_{p^f})`$ pointwise, there is $`b\in B^+`$ with $`t\cdot y-y=\iota(z)\,b`$.

**Step 2.** Fix $`n\ge1`$ and put $`y'=\varphi^n(y)`$. By [Frobenius stability of the bicommutant](grh_gap_frob_end_mem_bicommutant.md), applied $`n`$ times, $`y'\in S_B`$. Take $`k,s,w`$ as in Claim 4. Since $`t\cdot p=p`$ and $`t\cdot\iota(a)=\iota(t\cdot a)`$,

```math
p^k(t\cdot y'-y')=\bigl(\iota(t\cdot s)-\iota(s)\bigr)+\iota(t\cdot E)\,(t\cdot w)-\iota(E)\,w.
```

Apply $`\theta_{B^+}`$. By equivariance of $`\theta`$ and Claim 2, $`\theta(t\cdot s)=t\cdot\theta(s)=\theta(s)`$; by Claim 1, $`\theta(t\cdot E)=t\cdot\theta(E)=0`$ and $`\theta(E)=0`$. Hence $`p^k\theta_{B^+}(t\cdot y'-y')=0`$, and $`\theta_{B^+}(t\cdot y'-y')=0`$. On the other hand, as $`t`$ commutes with $`\varphi`$ and $`\varphi(\iota(z))=\iota(\varphi(z))=\iota([(\varpi^\flat)^p])=\iota(z)^p`$ (chart axiom $`z=[\varpi^\flat]`$),

```math
t\cdot y'-y'=\varphi^n(t\cdot y-y)=\varphi^n(\iota(z))\,\varphi^n(b)=\iota(z)^{p^n}\varphi^n(b).
```

Therefore $`\theta(z)^{p^n}\theta_{B^+}(\varphi^n(b))=0`$ in the field $`\mathbb C_p`$, and $`\theta(z)\ne0`$ (Claim 1) gives $`\theta_{B^+}(\varphi^n(b))=0`$.

**Step 3.** By Step 2 and Claim 3, $`b=\iota(\tau)b'`$ for some $`b'\in B^+`$. Then $`t\cdot y-y=\iota(z)\iota(\tau)b'=\iota(\tau z)\,b'`$, so $`\iota(\tau z)`$ divides $`t\cdot y-y`$ in $`B^+`$. $`\blacksquare`$

## Formalization

```lean
lemma tau_mul_z_dvd_smul_sub {y} (hy : y ∈ c.bicommutant) : ainfToBPlus (tau * c.z) ∣ t • y - y :=
```
