---
type: lemma
title: "Quadratic symbols summed over the primes of P (Step 1 of III.1)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.1, Step 1, (III.9)–(III.10), pp. 62–63"
depends_on: [prime_count_in_progression_relative_error, zero_free_region_exceptional_zero_q1]
uses_definitions: [admissible_prime_set_p]
tags: [part-iii, estimate-b]
---

# Quadratic symbols summed over the primes of P (Step 1 of III.1)

Let $(m_0,a_0,U)$ be admissible, let $B>0$, and let $Y$ be large in terms of $B$ as well. Then $|P|\ge U^{9/10}$. Moreover, among the odd squarefree $s$ with $1<s\le Z^2$ and $(s,m_0)=1$, at most one (called $n^*$) fails to satisfy

$$
\Big|\sum_{q\in P}\Big(\frac qs\Big)\Big|\le Y^{-B}|P| .
$$

## Proof

Transcribed from the source:

*Proof.* Apply (III.6) with modulus $m=m_0s$. By (III.8), $\log m\le\log m_0+800A\log Y$ and $\log U/\log m\ge c(\log Y)^2$ (if $\log m_0\le\log Y$ use $\log U\ge Y^{\varepsilon/6}$). So $U\ge m^{24}$ and $k\le Y^{-B-1}$. Every $q\in P$ exceeds $Z^2\ge s$, since $\log q>\frac12Y^{\varepsilon/6}$, so $q\nmid s$. Split $P$ into residue classes $b$ modulo $m_0s$ with $b\equiv a_0\bmod m_0$, $(b,s)=1$; the symbol $(\frac bs)$ is constant on each, and the class contains $\pi^*(U;m,b)$ elements of $P$. So
 $$
 \sum_{q\in P}\Big(\frac qs\Big)=\sum_b\Big(\frac bs\Big)\mathcal M_b+O\Big(k\sum_b\mathcal M_b\Big). \tag{III.10}
 $$
  *The error.* Since $k\le\frac12$, (III.6) gives $\mathcal M_b\le2\pi^*(U;m,b)$, so $\sum_b\mathcal M_b\le2|P|$. (This is why a relative error is needed: $P$ may be small if the modulus $m_0$ itself has an exceptional zero.)

*The main terms.* The part of $\mathcal M_b$ without $\chi_1$ is the same for all $b$, and $b\mapsto(\frac bs)$ is a nontrivial character on the classes $b\equiv a_0\bmod m_0$ ($s$ is squarefree, odd, prime to $m_0$ and greater than $1$). So these parts cancel. The parts with $\chi_1$ cancel in the same way unless $\chi_1(b)(\frac bs)$ is constant on those classes. In that case call $s$ *bad* if in addition $\beta_1>1-\frac{c_1}{3\log(m_0Z^2)}$.

*At most one $s$ is bad.* If $s_1$, $s_2$ are both bad, apply (Q1) to the modulus $m_0s_1s_2$; since $\log(3m_0s_1s_2)\le3\log(m_0Z^2)$, both exceptional zeros lie in its region, so the two exceptional characters are induced by the same character. Hence $(\frac u{s_1})=(\frac u{s_2})$ for $u\equiv1\bmod m_0$ prime to $s_1s_2$, and $s_1=s_2$. So at most one $s=n^*$ is bad.

*The other $s$.* If $s$ is not bad and the parts with $\chi_1$ do not cancel, then $t^{\beta_1-1}\le U^{-(1-\beta_1)/2}\le U^{-c_1/(6\log(m_0Z^2))}\le Y^{-B-1}$ on the range of integration, so the part with $\chi_1$ is at most $Y^{-B-1}$ times the part without it, hence at most $2Y^{-B-1}\mathcal M_b$. Altogether $|\sum_{q\in P}(\frac qs)|\le(2k+4Y^{-B-1})|P|\le Y^{-B}|P|$.

*The size of $P$.* Apply (III.6) with $m=m_0$, $b=a_0$: $|P|\ge\frac12\mathcal M_{a_0}$. By (Q1), $1-\beta_1\ge c/m_0$, so $1-t^{\beta_1-1}\ge c'/m_0$ for $t\ge U/2$, and $\mathcal M_{a_0}\ge c'U/(2m_0^2\log U)$. Since $\log m_0\le4\log U/(\log Y)^2$, this exceeds $2U^{9/10}$. 
