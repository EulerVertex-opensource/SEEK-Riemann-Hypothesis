---
type: theorem
title: "Theorem III.2.1 (Estimate C at the large scale)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.2, Theorem III.2.1, p. 66; proof pp. 66–68"
depends_on: [integral_formula_for_g_chi, zero_free_region_as_used, psi_zero_bound_in_zero_free_region, large_scale_integration_bound]
uses_definitions: [twisted_prime_sum_g_chi, smoothed_prime_sum_g]
tags: [part-iii, estimate-c]
---

# Theorem III.2.1 (Estimate C at the large scale)

Let $B\ge1$, $0<\varepsilon<\frac1{52}$ and $c'>0$. There is $x_0=x_0(B,\varepsilon,c')$ such that for $x\ge x_0$: let $q\ne d$ be odd primes and $Q$ a positive integer prime to $qd$, divisible by $8$, with odd part at most $B$, and with $\log(Qqd)\le2x^{\varepsilon/5}(\log x)^2$. Suppose that for every real primitive character $\chi\ne1$ whose conductor divides $Qqd$ and is divisible by $q$ or by $d$, $L(\beta,\chi)\ne0$ for real $\beta>1-\frac1{400}$. Then for every primitive character $\chi$ whose conductor divides $Qqd$,

$$
|G_\chi(y)|\le y\exp\!\big(-c'x^{\varepsilon/8}\big)\qquad\text{for all }y\ge\tfrac13\exp\!\big(x^{\varepsilon/3}\big).
$$

## Proof

Transcribed from the source (the passage that gives the argument):

**Step 6: exceptional zeros.** It remains to produce $c_0>0$, depending only on $B$, such that every real primitive $\chi\ne1$ with conductor $N\mid Qqd$ has no zero in $(1-c_0,1)$.

*(i) $N$ divisible by $q$ or $d$.* This is the hypothesis of the theorem, with $\frac1{400}$.

*(ii) $N$ prime to $qd$.* Then $N\mid Q$. The conductor of a real primitive character is not divisible by $16$ or by the square of an odd prime. (If $p^2\mid N$ with $p$ odd, each $u\equiv1\bmod N/p$ is a square modulo $N$: $1+\frac Npt\equiv\big(1+\frac Npt\frac{p+1}2\big)^2$. So $\chi(u)=1$ and $\chi$ is defined modulo $N/p$. Similarly $1+\frac N2t\equiv(1+\frac N4t)^2$ when $16\mid N$.) So $N$ divides $8$ times the odd part of $Q$, and $N\le8B$. There are finitely many characters of conductor at most $8B$. For each, $L(1,\chi)\ne0$ and $L(s,\chi)$ is continuous, so $L(\beta,\chi)\ne0$ on some interval $(1-c_\chi,1]$. Let $c_0$ be the smallest of the $c_\chi$ and of $\frac1{400}$. (For $\zeta$ only the real characters of conductor $4$ and $8$ occur. The constant can be made explicit in $B$ by (Q1) of §III.1: a real zero $\beta$ of a character of conductor $N\le8B$ has $1-\beta\ge\min(c_1/\log(3N),\,c/N)$.)

*How part (e) of Theorem III.1.1 gives (i).* A real primitive character $\chi$ of conductor $N\mid Qqd$ divisible by $q$ or $d$ factors as $\rho\,\chi_q^i\chi_d^j$ with $(i,j)\ne(0,0)$ and $\rho$ real primitive of conductor dividing $8$ times the odd part of $Q$. Part (e), on the real axis, says $L(\beta,\chi)\ne0$ for $\beta>1-\frac1{400}$.

**Conclusion.** Let $\chi$ be primitive of conductor $N\mid Qqd$, and $\lambda=\max(1,\log N)\le3x^{\varepsilon/5}(\log x)^2$. By Step 6 the assumption of Step 2 holds with $c_0$. So (III.28) holds for all $u\ge e$, and Steps 1 and 5 give the theorem. 0◻
