---
type: theorem
title: "Theorem Le18 (divisibility at inert primes)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Theorem Le18, p. 240–241"
depends_on: [lemniscate_le15_inverse_height_two_logarithm, lemniscate_le16_height_two_at_inert_primes, lemniscate_le17, lemniscate_le3]
uses_definitions: [lemniscate_sine_def, lemniscate_taylor_coefficients_a_n]
tags: [part-iii, lemniscate, illustration]
---

# Theorem Le18 (divisibility at inert primes)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $p\equiv3\bmod4$, and let $f(t)\in\mathbb Z_{(p)}[[t]]$. For $n\ge0$ let $D_n$ be the $n$th derivative of $f(\mathrm{sl}(z))$ at $z=0$. Then*
$$
v_p(D_n)\ \ge\ \Big\lfloor\frac{n\,p}{p^2-1}\Big\rfloor\quad\text{if }(p^2-1)\nmid n,\qquad
v_p(D_n)\ \ge\ \frac{n\,p}{p^2-1}-1\quad\text{if }(p^2-1)\mid n . \tag{III.419}
$$
 *If $f$ is odd, the first bound holds for all $n$. In particular, for every $n\ge1$,*
 $$
 v_p(A_n)\ \ge\ \Big\lfloor\frac{n\,p}{p^2-1}\Big\rfloor\ >\ n\Big(\frac1p+\frac1{p^3}+\frac1{p^5}+\cdots\Big)-1 . \tag{III.420}
 $$

## Proof

Transcribed from the source:

*Proof.* By Corollary Le16, $f(\mathrm{sl}(z))=(f\circ U_p)(g_-(z))$ and $f\circ U_p=\sum_{j\ge0}b_jT^j$ with $b_j\in\mathbb Z_{(p)}$. With $H$ and $\mathfrak r$ as in the proof of Proposition Le15, $g_-(z)^j=\mathfrak r^{-j}H(\mathfrak rz)^j$. By Lemma Le3, $H^j=j!\sum_nh_{j,n}x^n/n!$ with integers $h_{j,n}$, and $h_{j,n}=0$ unless $n\equiv j\bmod(q-1)$ and $n\ge j$. So
$$
D_n=\sum_j b_j\;j!\;p^{\,p(n-j)/(q-1)}\,h_{j,n}, \tag{III.421}
$$
 the sum over the $j$ with $0\le j\le n$ and $j\equiv n\bmod(q-1)$. For $n=0$ the claim (III.419) is trivial, because $D_0=f(0)\in\mathbb Z_{(p)}$. Let $n\ge1$. The term $j=0$ vanishes, because $H^0=1$ and so $h_{0,n}=0$. A term with $j\ge1$ has valuation at least $v_p(j!)+p(n-j)/(q-1)$, where $p(n-j)/(q-1)$ is an integer. If $j\ne q-1$, Lemma Le17 gives $v_p(j!)+p(n-j)/(q-1)\ge\lfloor jp/(q-1)\rfloor+p(n-j)/(q-1)=\lfloor np/(q-1)\rfloor$. The term $j=q-1$ occurs only if $(q-1)\mid n$, and then its valuation is at least $np/(q-1)-1$. If $f$ is odd then $f\circ U_p$ is odd, and $j=q-1$, an even number, does not occur. 
