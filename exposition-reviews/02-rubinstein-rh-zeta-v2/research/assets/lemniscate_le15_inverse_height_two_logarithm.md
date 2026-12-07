---
type: proposition
title: "Proposition Le15 (the inverse of the height-two logarithm)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Proposition Le15, p. 238–239"
depends_on: [lemniscate_le3]
uses_definitions: [formal_group_def, hurwitz_series_def, model_logarithms_height_two]
tags: [part-iii, lemniscate, illustration]
---

# Proposition Le15 (the inverse of the height-two logarithm)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $p$ be any prime, $q=p^2$, and let $g=\sum_{n\ge1}g_nz^n$ be the inverse series of $L_+$ or of $L_-$. Then $g_n=0$ unless $n\equiv1\bmod(q-1)$, and for $n=1+j(q-1)$ the number*
$$
\frac{n!\,g_n}{p^{\,pj}}\qquad\text{is an integer.\quad Thus } v_p(n!\,g_n)\ge\frac{p\,(n-1)}{p^2-1}. \tag{III.413}
$$

## Proof

Transcribed from the source:

*Proof.* Let $\varepsilon=\pm1$ be the sign. The equation $L_\varepsilon(g(z))=z$ is $g=z-\sum_{e\ge1}\varepsilon^ep^{-e}g^{q^e}$. It determines $g_n$ from the $g_j$ with $j<n$, and by induction $g$ has terms only in the degrees $\equiv1\bmod(q-1)$, since $q^e\equiv1$. Let $\mathfrak r=p^{p/(q-1)}$, a positive real number, and put $H(x)=\mathfrak r\,g(x/\mathfrak r)=\sum_ng_n\mathfrak r^{1-n}x^n$. Its coefficients are the rational numbers $g_np^{-pj}$, $n=1+j(q-1)$. Substituting $z=x/\mathfrak r$ and multiplying by $\mathfrak r$,
$$
H=x-\sum_{e\ge1}\varepsilon^e\,\frac{H^{q^e}}{p^{d_e}},\qquad d_e=e+\frac{p\,(q^e-1)}{q-1} . \tag{III.414}
$$
 By Legendre's formula, $v_p(q^e!)=\frac{q^e-1}{p-1}=(p+1)\frac{q^e-1}{q-1}=d_e+\big(1+q+\cdots+q^{e-1}\big)-e\ge d_e$. So $w_e=q^e!/p^{d_e}$ is an integer, and
 $$
 H=x-\sum_{e\ge1}\varepsilon^e\,w_e\,\frac{H^{q^e}}{q^e!} . \tag{III.415}
 $$
  We show by induction on $n$ that the coefficient of $x^n$ in $H$ is an integer divided by $n!$. Let $H_{<n}$ be the sum of the terms of $H$ of degree $<n$. By induction it is a Hurwitz series over $\mathbb Z$. The coefficient of $x^n$ on the right of (III.415) is the same for $H$ and for $H_{<n}$, because $q^e\ge2$ and $H$ has no constant term. By Lemma Le3 each $H_{<n}^{\,q^e}/q^e!$ is a Hurwitz series over $\mathbb Z$. 
