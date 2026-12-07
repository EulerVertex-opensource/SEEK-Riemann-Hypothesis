---
type: definition
title: "Definition (sites, frames, shapes and the exponent B of ThmAOp)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §1, 'One function, several places', (III.81)–(III.83), pp. 86–87"
depends_on: [hypothesis_b_integrality, height_two_logarithm, flow_linear_program, p_adic_weight_classes]
tags: [part-iii, divisibility]
---

# Definition (sites, frames, shapes and the exponent B of ThmAOp)

Let $K$, $v$, $\ell$, $d$ even be as in hypothesis (B), $N_0,N_1\ge1$, variables $Z_{s,q,c}$, $X_{s,i,c}$ ($s$ a site, $q,i<N_0$, $c<N_1$). A *frame* is a family $\xi(s,i,q)\in K$ with $v\ge0$, giving $Z_{s,q,c}=\sum_i\xi(s,i,q)X_{s,i,c}$. The function is

$$
\Theta=U(g(Z))\cdot\exp\Big(\pm\sum_{q,c}\beta((Z_{s,q,c})_s)\Big),
$$

with $U$ integral, $g$ the inverse of the logarithm (III.85) with $\pi(s,q,c)=(s-2,q,c)$, and $\beta$ satisfying (B). A *shape* is, for each site $s$, column lengths $\mathrm{len}(s,1),\dots,\mathrm{len}(s,\nu_1(s))\in[1,N_0]$; $\nu_2(s)=\#\{c:\mathrm{len}(s,c)\ge2\}$, $\mathrm{size}(s)=\sum_c\mathrm{len}(s,c)$. With a set $\mathit{TT}$ of top sites and chosen columns $I_{s,c}(k)$, $P=\prod_s\prod_c\det(X_{s,i,I_{s,c}(k)})_{i,k<\mathrm{len}(s,c)}$; row $0$ at a top site is a *top row*. Put $\mathrm{cap}(s)=\nu_2(s)$ or $\nu_1(s)$ and $D(s)=\mathrm{size}(s)-\nu_1(s)$ or $\mathrm{size}(s)$ according as $s\in\mathit{TT}$ or not; $d_{\rm top}(s)$ the least odd $e\ge1$ with $s+e\in\mathit{TT}$ (or $\infty$); $W(s)$ the largest $\mathrm{cap}(s-i)$ over odd $i\ge1$ with $\ell^i\le\mathrm{size}(s-i)$ (or $0$). The exponent is

$$
B=\sum_{s\in\mathit{TT}}\big(\mathrm{top}(s)-\gamma W(s)\big)+F(D)-dN_0N_1(\log_\ell\bar a+1),\quad
\mathrm{top}(s)=\sum_{\substack{h\ \mathrm{odd}\\ h<d_{\rm top}(s)}}\Big(\frac{\nu_1(s)}{\ell^h}-\mathrm{cap}(s+h)\Big)_++\sum_{\substack{h\ \mathrm{odd}\\ h>d_{\rm top}(s)}}\frac{\nu_1(s)}{\ell^h},
$$

with $\gamma=\ell/(\ell^2-1)$, $\bar a\ge1$ an integer with $\mathrm{size}(s)\le\bar a$ for all $s$, and $F(D)=\gamma\sum_sD(s)-\mathrm{maxFlow}(D)$ the value of the flow linear program (§III.5 §5) at the function $D$ above. Sites stand for the places of one Frobenius orbit (an identification made in the source and assumed).
