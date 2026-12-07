---
type: proposition
title: "Proposition Le21 (the cube function)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Proposition Le21, p. 245–246"
depends_on: [lemniscate_le10_formal_group, lemniscate_le5_euler_addition_theorem, lemniscate_le5a_sigma_and_zeta, lemniscate_le6_identity_of_i41, lemniscate_le2_properties_of_sl]
uses_definitions: [lemniscate_sine_def, gaussian_theta_series_def]
tags: [part-iii, lemniscate, illustration]
---

# Proposition Le21 (the cube function)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*For $M(u)=\int_0^u\!\int_0^y\mathrm{sl}^2=\log(\sigma(u)/\mathrm{sl}(u))$ put*
$$
\mathcal K(x,y,w)=\exp\Big(M(x+y+w)-M(x+y)-M(x+w)-M(y+w)+M(x)+M(y)+M(w)\Big). \tag{III.428}
$$
 *Then $\mathcal K$, written as a power series in $t_x=\mathrm{sl}(x)$, $t_y=\mathrm{sl}(y)$, $t_w=\mathrm{sl}(w)$, has coefficients in $\mathbb Z[\frac12]$ and the constant term $1$. Explicitly, with $t_{x+y}=F(t_x,t_y)$ and so on, $s=x+y+w$, and $t'=\sqrt{1-t^4}$,*
 $$
 \frac1{\mathcal K}=\frac{t_s\,t_xt_yt_w}{t_{x+y}\,t_{x+w}\,t_{y+w}}
 \Big(\frac{t_x'}{t_x}+\frac{t_y'}{t_y}+\frac{t_w'}{t_w}-\frac{t_s'}{t_s}-t_xt_y\,t_{x+y}-t_{x+y}\,t_w\,t_s\Big). \tag{III.429}
 $$

## Proof

Transcribed from the source:

*Proof.* The functions $\sigma$, $\zeta_{\rm w}$ are those of the lattice $\mathcal P$, and $M=\log(\sigma/\mathrm{sl})$ near $0$ by (III.382).

*Step 1: $\zeta_{\rm w}=\mathrm{sl}'/\mathrm{sl}+J$.* By (III.383) the derivative of $\mathrm{sl}'/\mathrm{sl}+J$ is $-\mathrm{sl}^{-2}=-\wp$, which is the derivative of $\zeta_{\rm w}$ (Lemma Le5a (b)); and both $\zeta_{\rm w}(u)-1/u$ and $\mathrm{sl}'(u)/\mathrm{sl}(u)+J(u)-1/u$ tend to $0$ as $u\to0$ (Lemma Le5a (a), and $\mathrm{sl}(u)=u+O(u^5)$).

*Step 2: $J(x+y)=J(x)+J(y)+\mathrm{sl}(x)\,\mathrm{sl}(y)\,\mathrm{sl}(x+y)$.* Let $\delta(x,y)$ be the difference of the two sides, and $s_1=\mathrm{sl}(x)$, $s_2=\mathrm{sl}(y)$ as in the proof of Lemma Le5. By (III.376),
$$
\mathrm{sl}(x+y)\,(s_1's_2-s_1s_2')=\frac{s_2^2s_1'^2-s_1^2s_2'^2}{1+s_1^2s_2^2}
=\frac{s_2^2(1-s_1^4)-s_1^2(1-s_2^4)}{1+s_1^2s_2^2}=s_2^2-s_1^2 . \tag{III.430}
$$
 Hence $(\partial_x-\partial_y)\,\delta=-s_1^2+s_2^2-(s_1's_2-s_1s_2')\,\mathrm{sl}(x+y)=0$. So $\delta$ depends on $x+y$ only, and $\delta(x,0)=0$.

*Step 3: a classical identity.* For $x,y,w\in\mathbb C$ in general position,
$$
\zeta_{\rm w}(x)+\zeta_{\rm w}(y)+\zeta_{\rm w}(w)-\zeta_{\rm w}(x+y+w)
=\frac{\sigma(x+y)\,\sigma(x+w)\,\sigma(y+w)}{\sigma(x)\,\sigma(y)\,\sigma(w)\,\sigma(x+y+w)} . \tag{III.431}
$$
 Fix $x,y$ and regard both sides as functions of $w$. By Lemma Le5a (d) the left side is elliptic for $\mathcal P$: under $w\mapsto w+\omega$ the two terms that contain $w$ change by $\eta(\omega)$ and $-\eta(\omega)$. By Lemma Le5a (a) it has simple poles at $w\in\mathcal P$ (residue $1$) and at $w\in-x-y+\mathcal P$ (residue $-1$); it vanishes at $w=-x$ and at $w=-y$, since $\zeta_{\rm w}$ is odd (Lemma Le5a (c)). By (III.379) the right side is elliptic in $w$: under $w\mapsto w+\omega$ numerator and denominator are multiplied by the same factor $C_\omega^2e^{\eta(\omega)(x+y+2w)}$. By Lemma Le5a (a) it has simple poles at the same points, simple zeros at $-x+\mathcal P$, $-y+\mathcal P$, and no other zero. So the quotient of the left side by the right side is an elliptic function of $w$ without poles; it is constant in $w$ ([Apo90], Theorem 1.4). As $w\to0$ both sides are $1/w+O(1)$, because $\sigma(w)/w\to1$. So the constant is $1$.

*Step 4.* Since $M=\log(\sigma/\mathrm{sl})$ by (III.382), the function $\mathcal K$ is the reciprocal of the right side of (III.431) times $t_{x+y}t_{x+w}t_{y+w}/(t_st_xt_yt_w)$. Insert Step 1 in the left side of (III.431), and use Step 2 twice: $J(s)-J(x)-J(y)-J(w)=t_{x+y}t_wt_s+t_xt_yt_{x+y}$. This is (III.429).

*Step 5: integrality.* By Proposition Le10 the series $t_{x+y}$, $t_s$, $t_x'$, $t_s'=\sqrt{1-t_s^4}$ have coefficients in $\mathbb Z[\frac12]$, and $t_{x+y}=(t_x+t_y)V(t_x,t_y)$ with $V$ invertible. Multiply (III.429) by $t_{x+y}t_{x+w}t_{y+w}$: the result is $t_st_xt_yt_w$ times the bracket, a power series with coefficients in $\mathbb Z[\frac12]$. So $(t_x+t_y)(t_x+t_w)(t_y+t_w)/\mathcal K$ has coefficients in $\mathbb Z[\frac12]$. Now $1/\mathcal K$ is a power series with rational coefficients and constant term $1$. If $(t_x+t_y)B$ has coefficients in $\mathbb Z[\frac12]$ for a power series $B$, so has $B$: substitute $t_y=Y_1-t_x$ with a new variable $Y_1$, which is an invertible change of variables over $\mathbb Z$, and divide by $Y_1$. Three such steps show that $1/\mathcal K$, and then $\mathcal K$, has coefficients in $\mathbb Z[\frac12]$. 
