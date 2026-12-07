---
type: lemma
title: "Prime count in a progression on (U^{1/2}, U] with relative error"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.1, 'The form of (Q2) that is used', (III.6), p. 61"
depends_on: [primes_in_progressions_large_moduli_q2, zero_free_region_exceptional_zero_q1]
tags: [part-iii, primes-in-progressions, estimate-b]
---

# Prime count in a progression on (U^{1/2}, U] with relative error

Let $U\ge m^{24}$, and let $\pi^*(U;m,b)$ be the number of primes $p\equiv b\bmod m$ with $U^{1/2}<p\le U$. Then

$$
\big|\pi^*(U;m,b)-\mathcal M_b\big|\le k\,\mathcal M_b,\qquad
\mathcal M_b=\frac1{\varphi(m)}\int_{U^{1/2}}^U\big(1-\chi_1(b)t^{\beta_1-1}\big)\frac{dt}{\log t},
$$

with $k=A_0\big(e^{-c_4\log U/\log m}+e^{-\sqrt{c_4\log U}}\big)$ for suitable constants $A_0,c_4$.

## Proof

Transcribed from the source (the passage that gives the argument):

*The form of (Q2) that is used.* Let $U\ge m^{24}$, and let $\pi^*(U;m,b)$ be the number of primes $p\equiv b\bmod m$ with $U^{1/2}<p\le U$. Then
$$
\big|\pi^*(U;m,b)-\mathcal M_b\big|\le k\,\mathcal M_b,\qquad
\mathcal M_b=\frac1{\varphi(m)}\int_{U^{1/2}}^U\big(1-\chi_1(b)t^{\beta_1-1}\big)\frac{dt}{\log t}, \tag{III.6}
$$
 with $k=A_0\big(e^{-c_4\log U/\log m}+e^{-\sqrt{c_4\log U}}\big)$. *Proof.* On $[U^{1/2},U]$ we have $t\ge m^{12}$, and $(\log t)^{3/5}(\log\log t)^{-1/5}\ge\frac12\sqrt{\log U}$, so that the relative error in (Q2), with its implied constant, is at most $k/20$ for suitable $A_0$, $c_4$. Write $\theta(t)$ for the sum in (Q2). By partial summation $\pi^*=\theta(U)/\log U-\theta(U^{1/2})/\log U^{1/2}+\int_{U^{1/2}}^U\theta(t)\,dt/(t\log^2t)$. Replacing $\theta$ by $\Lambda_b$ gives exactly $\mathcal M_b$, because $\Lambda_b'(t)=(1-\chi_1(b)t^{\beta_1-1})/\varphi(m)$. The function $\Lambda_b$ is positive and increasing, so the error is at most $\frac k{20}\Lambda_b(U)\big(\frac1{\log U}+\frac2{\log U}+\frac2{\log U}\big)$. Finally $\Lambda_b(U)\le4\int_{U/2}^U\Lambda_b'\le4\log U\cdot\mathcal M_b$: if $\chi_1(b)=1$ the derivative $\Lambda_b'$ is increasing, and otherwise it lies between $1/\varphi(m)$ and $2/\varphi(m)$. 0◻

The Lean development proves all four. For (Q2) and (Q3) it has its own proofs: (Q2) from a zero-density estimate and the Deuring--Heilbronn phenomenon, (Q3) by a mollifier and the Halász--Montgomery inequality. In (Q3) the published theorem is much stronger than what is used.
