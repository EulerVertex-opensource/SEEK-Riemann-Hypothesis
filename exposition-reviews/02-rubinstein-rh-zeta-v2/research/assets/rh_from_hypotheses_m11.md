---
type: theorem
title: "Corollary M11 (the Riemann hypothesis from the Hypotheses (H0)–(H12))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.11, Corollary M11, p. 214–216"
depends_on: [mean_over_translates_m9, theorem_m_from_hypotheses, rh_from_m_and_estimates_b_c, estimate_c_theorem, auxiliary_primes_theorem, mean_excess_equals_residue_sum, one_sided_criterion_on_intervals]
uses_definitions: [hypothesis_h12, mean_inequality_objects]
tags: [part-iii, assembly]
---

# Corollary M11 (the Riemann hypothesis from the Hypotheses (H0)–(H12))

Transcribed from the source:

*Assume (H12); it contains (H0)--(H11) for the data at each scale. Put $C_*=C_{\rm abs}+e_L+8$. Then for every $\varepsilon$ with $0<\varepsilon<\varepsilon_1$ and every real number $y$ there is $Z\ge y$ such that*
$$
G(x)\ \le\ x^{1/2+C_*\varepsilon}\qquad\text{for all }x\text{ with }Z\le x\le Z^{3/2}. \tag{III.363}
$$
 *Consequently $\zeta(s)\ne0$ for $\operatorname{Re}s>\frac12$: the Riemann hypothesis holds.*

## Proof

Transcribed from the source:

*Proof.* Fix $\varepsilon$ with $0<\varepsilon<\varepsilon_1$, and let $K$, $C_H$, $e_K$, $J$ be as in (H12). Below, "for large $x$" means: for $x\ge x_1(\varepsilon)$, where $x_1(\varepsilon)$ depends on $\varepsilon$, $K$, $C_H$, $e_K$ and on nothing else. There are finitely many such conditions. Given $y$, apply (H12) with $\max(y,x_1(\varepsilon))$ in place of $y$. This gives $Z$. Fix $x$ with $Z\le x\le Z^{3/2}$, and let $Y$, $q$, $d$, $n$ and the data be as in (a)--(e).

*Step 1: (M) at $x$.* By (c) and (d) the hypotheses of Corollary M9 hold, and (III.348) holds for large $x$. So, with $B=|T|mb\delta/2$,
$$
\frac1n\sum_{u\in H}\sum_{t\in T}\sum_{j=1}^m\big(P_{u,t,j}-M_{u,t,j}\big)\le\mathcal E,\qquad
\frac{\mathcal E}B\le x^{(C_{\rm abs}+e_L+6)\varepsilon}\Big(\frac xm+\frac{xm}k+m+\frac k{n^2}\Big). \tag{III.364}
$$
 By (e), $x/m\le x^{1/2+\varepsilon}$ and $k/n^2\le x^{1/2-\varepsilon}$. By (H0)(b), $m\le x^{1/2+\varepsilon/2}$ and $xm/k\le1$. So
 $$
 \mathcal E/B\ \le\ 4\,x^{1/2+(C_{\rm abs}+e_L+7)\varepsilon}. \tag{III.365}
 $$

*Step 2: Estimate B at $x$.* The primes $q\equiv3$ and $d\equiv7\bmod8$ are odd and different. So $\chi_q$, $\chi_d$ and $\eta=\chi_q\chi_d$ are primitive characters, different from the trivial one. By (b) with $y'=x$,
$$
|G_\chi(x)|\le x^{1/2+\varepsilon/2}\qquad\text{and}\qquad|c_\chi|\le4\log x\qquad(\chi=\chi_q,\ \chi_d,\ \eta), \tag{III.366}
$$
 where $c_\chi=\frac{L'}L(1,\chi)$. This is Estimate B (statement 2 of Part II, §3) at $x$.

*Step 3: Estimate C at $x$.* Apply Theorem III.2.1 with $Q=4n$, with the bound $1$ for the odd part of $Q$, and with $c'=1$. Its hypotheses hold. The number $Q=2^{e+2}$ is divisible by $8$ and prime to $qd$, and its odd part is $1$. By (a), (b) of Theorem III.1.1 and $1\le Y\le x$, $\log q\le x^{\varepsilon/5}$ and $\log d\le x^{\varepsilon/5}(\log x)^2$; and $\log(4n)\le\log8+(2+8\varepsilon)\log x$. So $\log(Qqd)\le2x^{\varepsilon/5}(\log x)^2$ for large $x$. Let $\chi\ne1$ be a real primitive character whose conductor divides $Qqd$ and is divisible by $q$ or by $d$. Then $\chi=\rho\,\chi_q^i\chi_d^j$ with $(i,j)\ne(0,0)$ and $\rho$ a real primitive character whose conductor is a power of $2$, hence $1$, $4$ or $8$. By (e) of Theorem III.1.1 with $M=1$, $L(\beta,\chi)\ne0$ for real $\beta>1-\frac1{400}$. So Theorem III.2.1 applies, for large $x$: for every primitive character $\chi$ whose conductor divides $4nqd$, the trivial one included with $G_1=G$,
$$
|G_\chi(y')|\le y'\exp\big(-x^{\varepsilon/8}\big)\qquad\text{for all }y'\ge\tfrac13\exp\big(x^{\varepsilon/3}\big). \tag{III.367}
$$
 This is (II.33) of Part II, with $\kappa=1$. The characters of the cell expansion of Part II, §5.2 and §5.4 are the primitive characters that induce $\xi\chi_q^i\chi_d^j$ with $\xi$ a character of $H$; their conductors divide $4nqd$.

*Step 4: Part II, §5 at $x$.* We go through §5 of Part II and say where each of its hypotheses comes from. The sums $P_{u,t,j}$ and $M_{u,t,j}$ of Definition M1 are (II.14) and (II.16) of Part II.

- *(II.21)--(II.24)* hold for any positive weights and any $a_t>0$. They use the prime number theorem for progressions to the fixed modulus $4nqd$, which is cited in Part II. The weights are positive by (H0)(e), and $a_t>0$ by (e). The result is $P_{u,t,j}-M_{u,t,j}=\sum_iw_iR_i(a_t/w_i)$, the sum over the $2n$ cells.

- *(II.29), (II.30)* need the mean over all $u\in H$, and that the distinguished cells of the translate $u$ are the cells $(1,s)$ with $s\in uT_2$. The first is in (c) and (d). The second is the way (e) names the cells.

- *The other cells* (Part II, §5.4, first part) need (III.367) at $y'=a_t/w_i$ and $a_t\le(x+1)b$. By (e) the argument is at least $\frac13\exp(x^{\varepsilon/3})$, and $a_t\le(x+1)b$. Each term is then at most $2a_t\exp(-x^{\varepsilon/8})$. There are $n\,|T|\,m$ triples $(u,t,j)$ and at most $2n$ cells. After division by $nB$ the total is at most $8n(x+1)\delta^{-1}\exp(-x^{\varepsilon/8})$. By (c) and (H0)(h), $n\le2x^{2+8\varepsilon}$ and $\delta^{-1}\le x^\varepsilon$. So the total is at most $1$ for large $x$.

- *The distinguished cells* (§5.4, second part) need $w_i=b+\Delta_i$ with $0\le\Delta_i\le b/(nx^2)$. This is in (e). Part II uses Chebyshev's bound, and the total after division by $nB$ is at most a constant times $1/x$.

- *The argument* (§5.4, third part) needs $|a_t/b-x|\le1$ and $|c_\chi|\le4\log x$ for the three characters. These are in (e) and in (III.366). The change is at most a constant times $1+\log x$.

The constants in the last two items are absolute. So (II.36) of Part II holds at $x$ in the form
$$
\frac1n\sum_{u\in H}\sum_{t\in T}\sum_{j=1}^m\big(P_{u,t,j}-M_{u,t,j}\big)\ \ge\ B\,R_{q,d}(x)-C_\varepsilon\,B\,(1+\log x), \tag{III.368}
$$
 where $R_{q,d}$ is the function of Part II, §3 and $C_\varepsilon$ depends on $\varepsilon$ only. With Step 1 and (III.365),
 $$
 R_{q,d}(x)\ \le\ 4\,x^{1/2+(C_{\rm abs}+e_L+7)\varepsilon}+C_\varepsilon(1+\log x). \tag{III.369}
 $$
  This is Estimate A at $x$.

*Step 5: the bound for $G(x)$.* The identity of Part II, §3 is $G(x)=R_{q,d}(x)-G_{\chi_q}(x)+G_{\chi_d}(x)+G_\eta(x)$. By Step 4 and (III.366),
$$
G(x)\ \le\ 4\,x^{1/2+(C_{\rm abs}+e_L+7)\varepsilon}+C_\varepsilon(1+\log x)+3\,x^{1/2+\varepsilon/2}
\ \le\ x^{1/2+(C_{\rm abs}+e_L+8)\varepsilon} \tag{III.370}
$$
 for large $x$, because $x^\varepsilon\ge8+C_\varepsilon(1+\log x)$ for large $x$.

*Step 6: one exponent on the whole interval.* Every condition "for large $x$" above holds for $x\ge x_1(\varepsilon)$, and $x_1(\varepsilon)$ does not depend on $x$, $Y$, $q$, $d$, $n$ or the data: this is where the uniformity of the constants in (H12) is used. Since $Z\ge x_1(\varepsilon)$, Step 5 holds for every $x$ of $[Z,Z^{3/2}]$. This is (III.363).

*Step 7: the Riemann hypothesis.* Let $\frac12<\theta<1$. Choose $\varepsilon$ with $0<\varepsilon<\varepsilon_1$ and $\frac12+C_*\varepsilon\le\theta$. For $x\ge1$, (III.363) gives $G(x)\le x^\theta$ on intervals $[Z,Z^{3/2}]$ with $Z$ arbitrarily large. By the Lemma of Part II, §1 (the [one-sided criterion on intervals](./one_sided_criterion_on_intervals.md)), $\zeta$ has no zero in $\operatorname{Re}s>\theta$. Since $\theta>\frac12$ is arbitrary, $\zeta$ has no zero in $\operatorname{Re}s>\frac12$. By the functional equation the zeros in $0<\operatorname{Re}s<1$ are symmetric about the line $\operatorname{Re}s=\frac12$. So all of them lie on it. 
