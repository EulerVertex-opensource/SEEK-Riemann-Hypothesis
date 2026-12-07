---
type: definition
title: "Definition (the series beta from a twist of the lemniscate curve)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12 §9, (III.427), p. 244; first given in §III.5, 'An example', p. 93"
depends_on: [weierstrass_sigma_zeta_def]
tags: [part-iii, lemniscate, illustration]
---

# Definition (the series beta from a twist of the lemniscate curve)

Transcribed from the source (§III.12, §9, where the example of §III.5 is recalled precisely):

In this paragraph the inert prime is called $\ell$, as in §III.5, and $q=\ell^2$. We recall the example. Let $\ell\equiv3\bmod4$ and let $c\in\mathbb Z[i]$ with $c^{(q-1)/4}\equiv-1$ modulo $\ell$. Let $\wp_c$, $\sigma_c$ be the Weierstrass functions with $g_2=4c$, $g_3=0$, let $t(z)=-2\wp_c(z)/\wp_c'(z)$, which is the function $-X/Y$ on the curve $Y^2=X^3-cX$ when $X=\wp_c(z)$, $Y=\frac12\wp_c'(z)$, and
$$
m(z)=\log\frac{\sigma_c(z)}{t(z)},\qquad \tilde\beta(z,w)=m(z+w)-m(z)-m(w). \tag{III.427}
$$
The series $\beta(X_0,X_1)$ is the sum of the terms $b_{a,b}X_0^aX_1^b$ of $\tilde\beta$ with $a-\ell b\equiv0\bmod(q-1)$. Here $d=2$.
