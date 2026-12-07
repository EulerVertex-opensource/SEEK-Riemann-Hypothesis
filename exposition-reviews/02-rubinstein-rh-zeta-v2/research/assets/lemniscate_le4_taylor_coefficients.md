---
type: lemma
title: "Lemma Le4 (the Taylor coefficients)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Lemma Le4, p. 227"
depends_on: [lemniscate_le2_properties_of_sl]
uses_definitions: [lemniscate_sine_def, hurwitz_series_def, lemniscate_taylor_coefficients_a_n]
tags: [part-iii, lemniscate, illustration]
---

# Lemma Le4 (the Taylor coefficients)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $\mathrm{sl}(u)=\sum_{n\ge1}A_nu^n/n!$.*

1.  *$A_n\in\mathbb Z$, and $A_n=0$ unless $n\equiv1\bmod4$.*

2.  *$(-1)^kA_{4k+1}$ is a positive integer divisible by $4^k$. Equivalently $\mathrm{sl}^\flat(x)=(1+i)\,\mathrm{sl}(x/(1+i))$ is a Hurwitz series over $\mathbb Z$, with positive coefficients in the degrees $4k+1$.*

3.  *The inverse series of $\mathrm{sl}$ is* $\ \mathrm{arcsl}(t)=\displaystyle\int_0^t\frac{ds}{\sqrt{1-s^4}}=\sum_{k\ge0}\frac{\kappa_k}{4k+1}\,t^{4k+1}$, *where* $\kappa_k=\dbinom{2k}{k}4^{-k}$.

## Proof

Transcribed from the source:

*Proof.* (i) By Proposition Le2 (a) and $A_0=0$, $A_1=1$,
$$
A_{n+2}=-2\sum_{a+b+c=n}\frac{n!}{a!\,b!\,c!}\,A_aA_bA_c , \tag{III.375}
$$
 so all $A_n$ are integers. From $\mathrm{sl}(iu)=i\,\mathrm{sl}(u)$ we get $i^nA_n=iA_n$. (ii) Since $(1+i)^4=-4$, the function $\mathrm{sl}^\flat$ satisfies $(\mathrm{sl}^\flat)''=\frac12(\mathrm{sl}^\flat)^3$. Write $\mathrm{sl}^\flat=\sum G_nx^n/n!$; then $G_{4k+1}=(-4)^{-k}A_{4k+1}$, $G_0=0$, $G_1=1$ and $G_{n+2}=\frac12\sum_{a+b+c=n}\frac{n!}{a!b!c!}G_aG_bG_c$, the sum over $a,b,c\ge1$. Assume $G_a\in\mathbb Z$ and $G_a\ge0$ for $a\le n$. The ordered triples with $a,b,c$ distinct come in sets of six with equal terms. A triple $(a,a,c)$ with $c\ne a$ comes in three orders, each with the factor $\frac{n!}{a!a!c!}=\binom nc\binom{2a}a$, and $\binom{2a}{a}=2\binom{2a-1}{a-1}$ is even. For $(a,a,a)$ the factor is $\binom{3a}{a}\binom{2a}{a}$, again even. So the sum is an even integer $\ge0$, and $G_{n+2}$ is an integer $\ge0$. The triple $(1,1,4k-3)$ shows $G_{4k+1}>0$ by induction on $k$. (iii) By Proposition Le2 (b), $\mathrm{arcsl}(\mathrm{sl}(u))=u$ for small real $u$, and $(1-s^4)^{-1/2}=\sum_k\binom{-1/2}{k}(-s^4)^k=\sum_k\kappa_ks^{4k}$. 
