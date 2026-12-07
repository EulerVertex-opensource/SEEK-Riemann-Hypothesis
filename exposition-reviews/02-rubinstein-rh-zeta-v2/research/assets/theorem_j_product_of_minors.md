---
type: theorem
title: "Theorem J of III.5 (a product of minors applied to the theta kernel)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §5, Theorem J, (III.99), pp. 92–93; single top site: §III.5 §1, (III.84), p. 87"
depends_on: [weighted_taylor_coefficient_bound_finite_vars, top_radius_lemma, lp_strong_duality, lp_orbit_length_two, lp_weak_duality]
uses_definitions: [hypothesis_b_integrality, theta_kernel_shape_data, flow_linear_program]
tags: [part-iii, divisibility, conditional]
---

# Theorem J of III.5 (a product of minors applied to the theta kernel)

Assume (B), with $\ell$ an odd prime and $d\ge2$ even. Let a shape, $\mathit{TT}$, $P$ and $\bar a$ be as in the definition of the exponent $B$. A row $(s,i)$ is *ordinary* if it is not a top row. A top site $s_0$, an odd integer $j$ and an ordinary row $(s,i)$ are *linked* if $s=s_0+j$, and $\ell^j\le\nu_1(s_0)$ if $j>0$, $\ell^{-j}\le\mathrm{size}(s)$ if $j<0$. Let $\mathrm{spec}$ be an injective map from a set of ordinary rows to pairs $(s_0,j)$ (labels) with $s_0,j,(s,i)$ linked whenever $\mathrm{spec}(s,i)=(s_0,j)$. Suppose that whenever $s_0,j,(s,i)$ are linked and $(s_0,j)$ is not the label of $(s,i)$,

$$
v\Big(\sum_q\xi(s_0,0,q)^{\ell^j}\xi(s,i,q)\Big)\ge1\ (j>0),\qquad v\Big(\sum_q\xi(s_0,0,q)\xi(s,i,q)^{\ell^{-j}}\Big)\ge1\ (j<0).
$$

Then $v(P(\partial)\Theta(0))\ge B'=\sum_{s\in\mathit{TT}}(\mathrm{top}(s)-\gamma W(s))+F(D)-\max_\kappa\sum_y\lambda(\kappa_y)\ge B$. With one top site $s_0$, $A=\nu_1(s_0)$, $w_h=\nu_1(s_0+h)$, this gives $v\ge\sum_{h\ \mathrm{odd}}(A/\ell^h-w_h)_+-\gamma W(s_0)+F(D)-dN_0N_1(\log_\ell\bar a+1)$, i.e. (I.19).

For $d=2$ the source proves this; for $d\ge4$ the proof uses the cited strong duality (not tested end to end).

## Proof

Transcribed from the source:

*Proof.* Since $P$ has integer coefficients, it suffices to prove $v(\kappa!\Theta_\kappa)\ge B'$ for each monomial $X^\kappa$ of $P$. A determinant is linear in each row. So the degree of $X^\kappa$ in the variables of the row $(s,i)$ is the number of $c$ with $\mathrm{len}(s,c)>i$. It is $\nu_1(s)$ for $i=0$, and at most $\nu_2(s)$ for $i\ge1$. Hence the degree is $\nu_1(s)$ in a top row, at most $\mathrm{cap}(s)$ in an ordinary row, and $D(s)$ in all ordinary rows at $s$ together; and each $\kappa_y\le\bar a$.

*Radii.* Let $\sigma$ be an optimal dual for $D$, as above. For $s\in\mathit{TT}$ let $\omega(s)$ be given by Lemma 6 with $A=\nu_1(s)$, $c_j=\mathrm{cap}(s+j)$ and $J=d_{\rm top}(s)$ (and by the remark after it if $d_{\rm top}(s)=\infty$). Give the variables of a top row the radius $\omega(s)$. Give the variables of an ordinary row $(s,i)$ the radius $\sigma(s)$ if the row has no label; $\max(\sigma(s),1-\ell^j\omega(s_0))$ if its label is $(s_0,j)$ with $j>0$; and $\max(\sigma(s),\ell^{-|j|})$ if $j<0$. (Lean: `rowRad`.)

*The condition (III.90).* With $Z_{s,q,c}=\sum_i\xi(s,i,q)X_{s,i,c}$, a monomial $X_y^{\ell^\alpha}X_{y'}^{\ell^{\alpha'}}$, $y=(s,i,c)$, $y'=(s',i',c')$, has in $\mathcal B$ the coefficient $c_n\sum_q\xi(s,i,q)^{\ell^\alpha}\xi(s',i',q)^{\ell^{\alpha'}}$ if $c=c'$, and $0$ otherwise, where $c_n$ is the coefficient of $X_s^{\ell^\alpha}X_{s'}^{\ell^{\alpha'}}$ in $\beta$ (it is $0$ by (B3) if $s$ and $s'$ have the same parity). By (III.89) the condition concerns only the case $s+\alpha=s'+\alpha'$, $\alpha+\alpha'$ odd, and only if the sum over $q$ has valuation $<1$. If both rows are ordinary, their radii are at least $\sigma(s)$, $\sigma(s')$, and (III.97) applies. If both are top rows, say with $\alpha>\alpha'$, then $d_{\rm top}(s)\le\alpha-\alpha'$, so $\ell^\alpha\omega(s)\ge\ell^\alpha\ell^{-(\alpha-\alpha')}\ge1$. There remains the case of a top row and an ordinary row; by symmetry let $(s,0)$ be the top row and $(s',i')$ the ordinary row, and $j=\alpha-\alpha'$, so $s'=s+j$. Let $j>0$. Since the monomial divides $X^\kappa$, $\ell^j\le\ell^\alpha\le\nu_1(s)$. If the label of $(s',i')$ is $(s,j)$, then $\ell^\alpha\omega(s)+\ell^{\alpha'}(1-\ell^j\omega(s))=\ell^{\alpha'}\ge1$. If not, (III.99) holds, and $\sum_q\big(\xi(s,0,q)^{\ell^j}\xi(s',i',q)\big)^{\ell^{\alpha'}}\equiv
\big(\sum_q\xi(s,0,q)^{\ell^j}\xi(s',i',q)\big)^{\ell^{\alpha'}}$ modulo $\ell$ has valuation $\ge1$: the condition is void. Let $j<0$. Then $\ell^{|j|}\le\ell^{\alpha'}\le\mathrm{size}(s')$. If the label is $(s,j)$ then $\ell^{\alpha'}\ell^{-|j|}=\ell^\alpha\ge1$. If not, (III.99) applies in the same way.

*The sum.* By Proposition 5 it remains to show $\sum_y\kappa_y(\gamma-r_y)\ge
\sum_{s\in\mathit{TT}}(\mathrm{top}(s)-\gamma W(s))+F(D)$. Use $\max(\sigma,u)\le\sigma+u_+$. The terms with $\sigma$ give $\sum_sD(s)(\gamma-\sigma(s))=F(D)$. The labels $(s_0,j)$ with $j>0$ cost at most $\mathrm{cap}(s_0+j)(1-\ell^j\omega(s_0))_+$ each, because $\mathrm{spec}$ is injective and one row has degree at most $\mathrm{cap}$; with the top row this gives $\mathrm{top}(s_0)$ by (III.94). The labels $(s_0,j)$ with $j<0$ cost at most $\mathrm{cap}(s_0-|j|)\,\ell^{-|j|}\le W(s_0)\,\ell^{-|j|}$, and $\sum_{j\ \mathrm{odd}}\ell^{-j}=\gamma$. The loss in (III.91) is $\sum_y\lambda(\kappa_y)$, as in $B'$. It is at most $dN_0N_1(\log_\ell\bar a+1)$, because there are $dN_0N_1$ variables and each $\kappa_y\le\bar a$. 
