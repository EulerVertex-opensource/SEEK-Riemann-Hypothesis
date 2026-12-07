---
type: lemma
title: "Tail of the series for -L'/L(1, chi) in a zero-free box (Step 4 of III.1)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.1, Step 4, (III.14)–(III.17) and consequences (a), (b), p. 64"
depends_on: [log_derivative_in_zero_free_box_q4]
uses_definitions: [twisted_prime_sum_g_chi]
tags: [part-iii, estimate-b, l-functions]
---

# Tail of the series for -L'/L(1, chi) in a zero-free box (Step 4 of III.1)

For a primitive $\chi\ne1$ and $w\ge1$ put $t_\chi(w)=-\frac{L'}L(1,\chi)-\sum_{n\le w}\Lambda(n)\chi(n)/n$. Let $\chi$ have conductor at most $Q$ and suppose $L(s,\chi)\ne0$ for $\operatorname{Re}s>1-\frac1{400}$, $|\operatorname{Im}s|\le Q$. Then for $Q\ge2$, $w\ge2$, $0<\eta\le1$ and $0<\delta\le\frac1{800}$,

$$
|t_\chi(w)|\le K'_\delta\Big((\log Q)^2w^{-1/400+\delta}+\frac{w\log Q}{\eta\,Q}\Big)+\frac{2(w\eta+1)\log(2w)}{w}.
$$

Consequences, when $Y^{\varepsilon/6}\le\log Q\le Y^{\varepsilon/4}$: (a) $Y^A|t_\chi(Z)|\le Y^\varepsilon$; (b) if moreover $\log Q\le3z'$ and $\varepsilon<\frac1{52}$, then $|\frac{L'}L(1,\chi)|\le4\log Y$.

## Proof

Transcribed from the source:

*Proof.* Let $G_\chi$ be as above. For $h=w\eta$ one has directly from the definitions
 $$
 G_\chi(w+h)-G_\chi(w)=-h\,t_\chi(w)+\sum_{w<n\le w+h}\Lambda(n)\chi(n)\Big(\frac{w+h}n-1\Big), \tag{III.16}
 $$
  and the last sum is at most $h(h+1)\log(2w)/w$ in absolute value. On the other hand, by Perron's formula with the kernel $y^s/(s(s-1))$,
 $$
 G_\chi(y)-y\frac{L'}L(1,\chi)=\frac1{2\pi i}\int_{\operatorname{Re}s=2}-\frac{L'}L(s,\chi)\frac{y^s}{s(s-1)}ds . \tag{III.17}
 $$
  Move the part $|\mathrm{Im}\,s|\le Q/2$ of the contour to the line $\operatorname{Re}s=\sigma_1=1-\frac1{400}+\delta$. No zero is crossed. The pole at $s=1$ has residue $-y\frac{L'}L(1,\chi)$, which cancels the term on the left. So $G_\chi(y)$ is the integral over the new contour. Take the difference at $y=w+h$ and $y=w$. On the line $\operatorname{Re}s=\sigma_1$ we have $|(w+h)^s-w^s|\le4\eta|s|w^{\sigma_1}$, which cancels one factor $|s|$, and (Q4) bounds the logarithmic derivative; this part is at most $K_\delta\log Q\cdot\eta\,w^{\sigma_1}\log Q$. The horizontal segments and the remaining parts of the line $\operatorname{Re}s=2$ contribute at most $K_\delta\log Q\cdot w^2/Q$. Divide by $h=w\eta$. 
