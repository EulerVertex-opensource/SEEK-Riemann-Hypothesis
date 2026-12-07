---
type: lemma
title: "The product of tau and E divides a multiple of a Teichmüller power minus one"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_ainf, lib_ainf_cyclotomic_elements, grh_the_prime, grh_lift_chart, grh_chart_e, grh_chart_z, grh_eps_tilt]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Chart.exists_tau_mul_E_eq_mul_epsTilt_pow_sub"
  module: "Lib.PadicHodge.WachKisin.PeriodMatrixBasis"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/PeriodMatrixBasis.lean"
  lines: "40-46"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`c`$ be a [chart](../definitions/grh_lift_chart.md), and let $`n\in\mathbb N`$ with $`n\ne0`$. Then there are $`\alpha,\beta\in A_{\inf}`$ (the [period ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md)) such that

```math
\tau\,E\,\bigl(p^{v_p(n)}+\beta z\bigr)=\alpha\bigl([\varepsilon]^n-1\bigr)
```

in $`A_{\inf}`$. Here $`\tau`$ is the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), $`E`$ and $`z`$ are the [element](../definitions/grh_chart_e.md) $`E`$ and the [variable](../definitions/grh_chart_z.md) $`z`$ of $`c`$, viewed in $`A_{\inf}`$, $`v_p(n)`$ is the $`p`$-adic valuation of $`n`$, and $`[\varepsilon]`$ is the Teichmüller lift of the [distinguished element](../definitions/grh_eps_tilt.md) $`\varepsilon`$ of the tilt.

## Proof

Put $`x=[\varepsilon]`$, $`\mu=x-1`$ and $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i`$, so that $`\tau=[\varepsilon^{1/p}]-1`$ and $`\mu=\xi\tau`$ by the [cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) of $`A_{\inf}`$. Recall that $`A_{\inf}=W(\mathcal O^\flat)`$ is a local ring, an element being a unit exactly when its image in $`\mathcal O^\flat`$ is; in particular $`\tau`$ is not a unit (its image $`\varepsilon^{1/p}-1`$ has positive valuation), every integer prime to $`p`$ is a unit, and $`\xi`$ is not a unit since $`\theta(\xi)=\sum_{i< p}\zeta_p^i=0`$, where $`\theta\colon A_{\inf}\to\mathcal O_C`$ is Fontaine's map. By the axioms of the chart, $`E`$ is associated to $`\xi`$; hence $`E\tau=w\mu`$ for a unit $`w`$. Write $`k=v_p(n)`$ and $`n=p^km`$ with $`p\nmid m`$.

**Step 1: $`\xi=pb+zc`$ for some $`b,c\in A_{\inf}`$.** By [definition](../definitions/grh_chart_e.md), $`E=z^e u+p`$, where $`u\in A_{\inf}`$ is the image of the unit series of the chart, a unit. If $`e=0`$, then $`E=u+p`$ would be a unit, as $`p`$ lies in the maximal ideal; but $`E`$ is associated to the nonunit $`\xi`$. So $`e\ge1`$, and writing $`\xi=w'E`$ with $`w'`$ a unit gives $`\xi=pw'+z\,(w'z^{e-1}u)`$.

**Step 2: reduction modulo $`z\mu`$.** Let $`\pi\colon A_{\inf}\to R=A_{\inf}/z\mu A_{\inf}`$ be the quotient map and put $`a_0=\pi(\mu)`$, $`t=\pi(\tau)`$. Then $`t\mid a_0`$. Moreover $`p\,a_0t\mid a_0^p`$ in $`R`$: by Step 1, $`\mu=\xi\tau=pb\tau+zc\tau`$, so $`\mu^2=pb\tau\mu+z\mu\cdot c\tau\in p\tau\mu A_{\inf}+z\mu A_{\inf}`$, and $`\mu^p=\mu^{p-2}\mu^2`$ since $`p\ge2`$.

**Claim.** Let $`R`$ be a commutative ring and $`a,t\in R`$ with $`t\mid a`$ and $`p\,at\mid a^p`$. Then for every $`j\ge0`$ there is $`r\in R`$ with $`(1+a)^{p^j}=1+p^ja(1+tr)`$.

The case $`j=0`$ is trivial. Suppose $`(1+a)^{p^j}=1+a'`$ with $`a'=p^ja(1+tr)`$. Then $`t\mid a'`$ and $`p\,a't\mid a'^p`$: writing $`a^p=p\,at\,s`$, we have $`a'^p=p^{jp}a^p(1+tr)^p=p\,a't\cdot p^{j(p-1)}s(1+tr)^{p-1}`$. In

```math
(1+a')^p=1+pa'+\sum_{i=2}^{p-1}\binom pi a'^i+a'^p,
```

each middle term lies in $`p\,a'tR`$, since $`p\mid\binom pi`$ and $`t\mid a'^{i-1}`$, and so does $`a'^p`$. Hence $`(1+a)^{p^{j+1}}=(1+a')^p=1+pa'(1+tr')=1+p^{j+1}a(1+tr)(1+tr')`$ for some $`r'`$, and $`(1+tr)(1+tr')`$ has the form $`1+tr''`$.

**Step 3: lifting the exponent.** Let $`\sigma=\sum_{i< m}x^i`$, so $`x^m-1=\mu\sigma`$, and put $`a_1=\pi(x^m-1)=a_0\pi(\sigma)`$. Then $`t\mid a_1`$ and, by Step 2, $`a_1^p=a_0^p\pi(\sigma)^p\in p\,a_1tR`$. The Claim with $`j=k`$ gives $`r\in R`$ with

```math
\pi(x^n-1)=(1+a_1)^{p^k}-1=p^k\,a_0\,\pi(\sigma)(1+tr).
```

Choose $`\rho\in A_{\inf}`$ with $`\pi(\rho)=r`$ and put $`u_1=\sigma(1+\tau\rho)`$. Since $`\sigma\equiv m`$ modulo $`\mu`$, hence modulo $`\tau`$, we have $`u_1\equiv m`$ modulo the nonunit $`\tau`$, so $`u_1`$ is a unit. Thus $`\pi(p^k\mu)=\pi(u_1^{-1})\,\pi(x^n-1)`$, that is, there is $`\gamma\in A_{\inf}`$ with

```math
p^k\mu=u_1^{-1}(x^n-1)+\gamma z\mu .
```

**Step 4.** Hence $`\mu\,(p^k-\gamma z)=u_1^{-1}(x^n-1)`$, and multiplying by $`w`$ and using $`w\mu=\tau E`$,

```math
\tau\,E\,\bigl(p^{v_p(n)}+\beta z\bigr)=\alpha\bigl([\varepsilon]^n-1\bigr),\qquad \alpha=wu_1^{-1},\quad\beta=-\gamma .
```

## Formalization

```lean
lemma exists_tau_mul_E_eq_mul_epsTilt_pow_sub {n} (hn : n ≠ 0) : ∃ α β, tau * c.E * (p ^ padicValNat
  p n + β * c.z) = α * (.teichmuller p epsTilt ^ n - 1) :=
```
