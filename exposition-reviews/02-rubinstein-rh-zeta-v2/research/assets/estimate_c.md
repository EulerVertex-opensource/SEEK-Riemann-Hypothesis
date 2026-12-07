---
type: theorem
title: "Estimate C (characters of the table at the large scale)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §I.6(e), Estimate C, p. 18; Part II, §5.4, (II.33), p. 41"
depends_on: [estimate_c_theorem, auxiliary_primes_theorem]
uses_definitions: [twisted_prime_sum_g_chi, prime_power_table, auxiliary_prime_pair]
tags: [part-i, estimate-c]
---

# Estimate C (characters of the table at the large scale)

For the primes $q,d$ of Estimate B and every $x\in[Y,Y^{3/2}]$, $Y$ large, every one of the $4n$ primitive Dirichlet characters $\chi$ that occur when the cells of the table are expanded in characters (conductors dividing $4nqd$) satisfies

$$
|G_\chi(y)|\le y\exp(-\kappa x^{\varepsilon/8})\qquad\text{for all } y\ge\tfrac13\exp(x^{\varepsilon/3}),
$$

with a constant $\kappa>0$ independent of $x,q,d$ (for $x\ge x_0(\varepsilon,\kappa)$); $G_\chi=G$ for the trivial character.

## Proof

Transcribed from the source (the passage that gives the argument):

Divisibility uses all the cells, but only the distinguished cells should measure primes near $x$. Small weights at the other cells push their cutoffs far enough out for the prime number theorem to control them. The fixed-modulus limit $R_i(y)/y\to0$ gives no rate uniform in $q,d,N$. For the moduli of section 3 one has, for each primitive character in the cell expansion and for $y\ge \exp(x^{\varepsilon/3})/3$,
$$
|G_\chi(y)|\le y\,\vartheta,\qquad
\vartheta=\exp(-\kappa x^{\varepsilon/8}),\qquad \kappa>0, \tag{II.33}
$$
 with $G$ for the trivial character. The constant $\kappa$ does not depend on $x$, $q$ or $d$, and the bound is for $x\ge x_0(\varepsilon,\kappa)$. This is Estimate C. It is proved in Part III, §III.2 (Theorem III.2.1), where $\kappa$ is called $c'$. At any nondistinguished cell $i$ use (II.33) at $y=a/w_i$. Each remainder is a combination $R_i=\sum_\chi f_\chi G_\chi$ of the functions $G_\chi$ for the characters of the table, with $\sum_\chi|f_\chi|=2$: the sum of the absolute values of the $4n$ Fourier coefficients is $4n/(2n)=2$. Therefore
 $$
 |w_i R_i(a/w_i)|\le2a\vartheta,\qquad
 \frac1{B n}\sum_{u,t,j}\sum_{i\ {\rm nondistinguished}}
 |w_i R_i(a_t/w_i)|\ll \frac{nx}{\delta}\,\vartheta=o(1). \tag{II.34}
 $$
  Indeed there are at most $2n$ cells per table, $a_t/b\le x+1$, and $nx/\delta$ grows polynomially in $x$. Exponential decay in (II.33) absorbs this factor.

For a distinguished cell let $w_i=b+\Delta_i$ with $0\le\Delta_i\ll b/(nx^2)$. The function $w\mapsto(a/r-w)_+$ changes by at most $\Delta_i$ and only $r\le a/b$ can contribute. Since $0\le c(r)\le2\Lambda(r)$, Chebyshev's estimate bounds the total change in the prime sum by $O(x\Delta_i)$. In its main term $aC_i$ is unchanged, and $\mu a\log(w_i/b)\le\mu a\Delta_i/b$. Consequently
$$
|w_i R_i(a/w_i)-b R_i(a/b)|\ll x\Delta_i,\qquad
\frac{1}{\delta b/2}\sum_{i\ {\rm distinguished}} x\Delta_i\ll 1/x. \tag{II.35}
$$
 For the second bound, there are $\delta n=|T_2|$ distinguished cells in each table. Summing over $u,t,j$ and dividing by $Bn$ gives $O(1/x)$.

Finally $|a_t/b-x|\le1$. When $y$ moves by at most $1$ from $x$, $S_{q,d}(y)$ and $y\log y$ change by $O(1+\log x)$, since $\sum_{r\le x+1}\Lambda(r)/r\ll\log x$. For $\chi=\chi_q,\chi_d,\eta$, Theorem III.1.1(d) of Part III gives $|c_\chi|\le4\log x$ (it also follows from Estimate B and the definition of $G_\chi$). The same estimate for the variation thus holds for the centering terms. Combining (II.24), (II.30), and the two error bounds gives
$$
\frac1n\sum_{u,t,j}(P_{u,t,j}-M_{u,t,j})
=B\,R_{q,d}(x)+O_\varepsilon\big(B(1+\log x)\big). \tag{II.36}
$$
 With (M), this gives $R_{q,d}(x)\le\mathcal E/B+O_\varepsilon(1+\log x)$, proving (A). Only an upper bound follows. In the finite example the changes of distinguished weight and argument are both zero, so before estimation (II.36) is the numerical split of the mean excess into $-2.703354$ and $0.148847$. \[6, 11\]
