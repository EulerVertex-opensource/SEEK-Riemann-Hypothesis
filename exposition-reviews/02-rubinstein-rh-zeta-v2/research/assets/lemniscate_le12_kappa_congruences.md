---
type: theorem
title: "Theorem Le12 (congruences for $\\kappa_k=\\binom{2k}{k}4^{-k}$)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Theorem Le12, p. 235–236"
depends_on: [lemniscate_le11_wilson_prime_powers]
tags: [part-iii, lemniscate, illustration]
---

# Theorem Le12 (congruences for $\kappa_k=\binom{2k}{k}4^{-k}$)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $p\equiv3\bmod4$, let $k\ge0$, and let $a=v_p(4k+1)$.*

1.  *If $a\ge1$ then $v_p(\kappa_k)\ge1$.*

2.  *If $a\ge2$, write $4k+1=p^2(4k'+1)$. Then*
    $$
    \kappa_k\equiv-p\,\kappa_{k'}\pmod{p^{a}} . \tag{III.401}
    $$

## Proof

Transcribed from the source:

*Proof.* (i) Let $4k+1=pm_1$. Then $m_1\equiv3\bmod4$; write $m_1=4j+3$. One checks
$$
2k=p(2j+1)+\tfrac{p-1}2,\qquad k=pj+\tfrac{3p-1}4,\qquad 0\le\tfrac{p-1}2,\ \tfrac{3p-1}4<p, \tag{III.402}
$$
 so $\lfloor2k/p\rfloor=2j+1$ and $\lfloor k/p\rfloor=j$. By (III.400) applied to $(2k)!$ and to $k!$,
 $$
 \binom{2k}{k}=p\,(2j+1)\binom{2j}{j}\,\frac{(2k)!'}{(k!')^2}. \tag{III.403}
 $$
  The last factor is a quotient of integers prime to $p$. This proves (i).

(ii) Now $p\mid m_1$; write $m_1=pm_2$ with $m_2=4k'+1$. Then $2j=p\cdot2k'+\frac{p-3}2$ and $j=pk'+\frac{p-3}4$, so $\lfloor2j/p\rfloor=2k'$, $\lfloor j/p\rfloor=k'$, and (III.400) gives $\binom{2j}{j}=\binom{2k'}{k'}(2j)!'/(j!')^2$. With (III.403),
$$
\kappa_k=p\,\kappa_{k'}\cdot(2j+1)\cdot4^{k'-k}\cdot\frac{(2k)!'\,(2j)!'}{(k!'\,j!')^2}. \tag{III.404}
$$
 Let $b=a-1\ge1$ and $P=p^b$. Since $\kappa_{k'}\in\mathbb Z_{(p)}$, it suffices to show that the product of the last three factors of (III.404) is $\equiv-1$ modulo $P$. Note that $P$ divides $m_1=4j+3$; write $m_1=Ps$ with $s$ odd.

*The factor $2j+1$.* $2(2j+1)=m_1-1\equiv-1$, so $2j+1\equiv-\frac12\pmod P$.

*The power of $4$.* $4(k-k')=(q-1)m_2$, so $4^{k-k'}=2^{(q-1)m_2/2}$. Here $p^{b-1}$ divides $m_2$, so the exponent is a multiple of $(p-1)p^{b-1}$, and $4^{k-k'}\equiv1\pmod P$ by Euler's theorem.

*The numerator.* $2k=\frac12(pPs-1)=P\cdot\frac{ps-1}2+\frac{P-1}2$ and $2j+1=\frac12(Ps-1)=P\cdot\frac{s-1}2+\frac{P-1}2$. By Lemma Le11 (i),
$$
(2k)!'\,(2j+1)!'\equiv(-1)^{\frac{ps-1}2+\frac{s-1}2}\Big(\big(\tfrac{P-1}2\big)!'\Big)^2 \pmod P. \tag{III.405}
$$
 The exponent is $\frac{(p+1)s}2-1$, which is odd because $4\mid p+1$. By Lemma Le11 (ii) with $N=\frac{P-1}2=P-1-N$, the square is $\equiv(-1)^{N+1-\lfloor N/p\rfloor}$, and $N+1-\lfloor N/p\rfloor=\frac{p^b+1}2-\frac{p^{b-1}-1}2=p^{b-1}\cdot\frac{p-1}2+1$ is even. So $(2k)!'(2j+1)!'\equiv-1$, and $(2k)!'(2j)!'\equiv-1/(2j+1)\equiv2\pmod P$.

*The denominator.* $k+j=\frac14(pPs+Ps)-1=Pw-1$ with $w=\frac{(p+1)s}4\in\mathbb Z$. Write $k=Pk_1+k_0$ with $0\le k_0<P$; then $j=P(w-1-k_1)+(P-1-k_0)$. By Lemma Le11, $k!'\,j!'\equiv\pm k_0!'\,(P-1-k_0)!'\equiv\pm1$, so $(k!'j!')^2\equiv1\pmod P$.

The product of the three factors is therefore $\equiv(-\frac12)\cdot1\cdot2=-1\pmod P$. 
