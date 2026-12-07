---
type: lemma
title: "The factorial count (digit inequality)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.4, 'The factorial count, with proof', (II.48), pp. 45–46"
tags: [part-ii, divisibility]
---

# The factorial count (digit inequality)

Let $p$ be prime, $\gamma_p=p/(p^2-1)$, $\rho_p=1/(p^2-1)$ (so $\gamma_p+\rho_p=1/(p-1)$), and let $\lambda(n)$ be the number of base-$p$ digits of $n$ ($\lambda(0)=0$). Let $S_0\subset S$ be finite sets and suppose given nonnegative integers:

1. $\alpha_s,\ell_s$ for $s\in S$, with $\alpha_s=0$ outside $S_0$;
2. lists $e_{s,1},\dots,e_{s,r_1}$ with sum $\alpha_s$;
3. lists $a_{s,1},\dots,a_{s,r_0r_1}$ with sum at most $\ell_s$;
4. $i_{s,h}$ for $h$ in a finite set of nonnegative integers, zero outside $S_0$, with $p^{2h+1}i_{s,h}\le\alpha_s$;
5. with $A=\sum_s\alpha_s$, $\Lambda=\sum_s\ell_s$: $\sum_s\sum_ja_{s,j}+\sum_{s,h}i_{s,h}=\Lambda$.

Let $V$ be the sum of $v_p(n!)$ over all the $e_{s,j}$, $a_{s,j}$, $i_{s,h}$. Then for every integer $i_2$ with $pi_2\le\Lambda$,

$$
V\ \ge\ \gamma_pA+\rho_p(A+\Lambda)+i_2-\Delta,\qquad
\Delta=\sum_{s\in S}\big(r_1\lambda(\alpha_s)+r_0r_1\lambda(\ell_s)\big)+\sum_{s\in S_0}\lambda(\alpha_s)^2 .
$$

## Proof

Transcribed from the source:

*Proof.* Legendre's formula is $v_p(n!)=(n-\sigma_p(n))/(p-1)$, where $\sigma_p(n)$ is the sum of the digits of $n$ in base $p$. Each digit is at most $p-1$, so $v_p(n!)\ge n/(p-1)-\lambda(n)$. The integers in the three families add up to $A+\Lambda$, by the two hypotheses on sums. Hence $V\ge(A+\Lambda)/(p-1)-\sum\lambda(n)$. Now count digits. Each $e_{s,j}$ is at most $\alpha_s$, and there are $r_1$ of them: at most $r_1\lambda(\alpha_s)$. Each $a_{s,j}$ is at most $\ell_s$, and there are $r_0r_1$ of them: at most $r_0r_1\lambda(\ell_s)$. If $i_{s,h}\ge1$ then $p^{2h+1}\le\alpha_s$, so $h<\lambda(\alpha_s)$ and at most $\lambda(\alpha_s)$ values of $h$ occur; each such $i_{s,h}$ is at most $\alpha_s$. These contribute at most $\lambda(\alpha_s)^2$, and only for $s\in S_0$. Thus $\sum\lambda(n)\le\Delta$. Finally $(A+\Lambda)/(p-1)=\gamma_pA+\gamma_p\Lambda+\rho_p(A+\Lambda)$, and $\gamma_p\Lambda\ge\Lambda/p\ge i_2$.
