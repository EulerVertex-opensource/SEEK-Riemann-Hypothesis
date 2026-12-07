---
type: lemma
title: "The count identity: mass ratios times Weyl dimensions"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.6, (II.55)–(II.57), p. 49"
tags: [part-ii, size, counts]
---

# The count identity: mass ratios times Weyl dimensions

Let $D_r(z)=V_r(z)/\prod_{j=0}^{r-1}j!$ with $V_r(z)=\prod_{1\le i<j\le r}(z_i-z_j)$ (Weyl's dimension for strictly decreasing shifted weights), $f=2n$ the number of weight places, $v=\mathrm{rd}_E/2$, and suppose the masses satisfy the recurrence $M_r/M_{r-1}=((r-1)!(v/\pi)^r)^f(2v)^{-f/2}\kappa_r$ with $\kappa_r>0$. Then for ranks $r_0<r_1$ and decreasing weight lists $u_\rho$ (rank $r_0$), $w_\rho$ (rank $r_1$) at the $f$ places,

$$
\frac{M_{r_1}\prod_\rho D_{r_1}(w_\rho)}{M_{r_0}\prod_\rho D_{r_0}(u_\rho)}
=\prod_\rho\frac{V_{r_1}(w_\rho)}{V_{r_0}(u_\rho)}(v/\pi)^{f\sum_{r=r_0+1}^{r_1} r}(2v)^{-(r_1-r_0)f/2}\prod_{r=r_0+1}^{r_1}\kappa_r .
$$

## Proof

Transcribed from the source (the passage that gives the argument):

The other source of linear terms is a count of forms. The mass of a definite genus is the sum of reciprocal stabilizer orders over its lattice classes, as in section 6.1. The dimension of a representation with strictly decreasing shifted integral weights $z_1,\ldots,z_r$ is
$$
D_r(z)=\frac{V_r(z)}{\prod_{j=0}^{r-1}j!},\qquad
V_r(z)=\prod_{1\le i<j\le r}(z_i-z_j). \tag{II.55}
$$
 The scale factor in the normalized mass changes from rank $r-1$ to $r$ according to the mass formula. Write $f=2n$ for the number of weight places. In the algebraic identity stated in \[17\] (the statement of \[17\] is not used by the final theorem; a statement of the same name elsewhere in the archive is), $M_r$ denotes the mass and $\kappa_r>0$ collects the extra local factors:
 $$
 \frac{M_r}{M_{r-1}}=
 \big((r-1)!(v/\pi)^r\big)^f(2v)^{-f/2}\kappa_r . \tag{II.56}
 $$
  Here $v=\mathrm{rd}_E/2$, as in (II.54), and $M_r$ is unrelated to the subtracted main term $M_{u,t,j}$. For two ranks $r_0<r_1$ (for instance two consecutive ranks $N_j$, $N_{j+1}$ of the chain of section 6.2), let $u_\rho,w_\rho$ be their decreasing weight lists at each of the $f$ places $\rho$. Multiplying the mass ratios and the $f$ dimension ratios gives precisely
 $$
 \frac{M_{r_1}\prod_\rho D_{r_1}(w_\rho)}{M_{r_0}\prod_\rho D_{r_0}(u_\rho)}
 =\prod_\rho\frac{V_{r_1}(w_\rho)}{V_{r_0}(u_\rho)}
 (v/\pi)^{f\sum_{r=r_0+1}^{r_1} r}(2v)^{-(r_1-r_0)f/2}
 \prod_{r=r_0+1}^{r_1}\kappa_r . \tag{II.57}
 $$
  Indeed the extra $(r-1)!$ in the mass cancels the extra $(r-1)!$ in each dimension denominator. Taking logarithms is the count identity on ordered weights. For a numerical algebra check take one place, $r_0=2$, $r_1=3$, and $u=(3,1),w=(5,3,0)$. The two dimensions are $2$ and $15$. The ratio of dimensions is $15/2$. The factorial from the mass is $2$, leaving $15=V_3(w)/V_2(u)=30/2$ before the scale and local factors. Equation (II.57) follows directly from the displayed mass recurrence. The automorphic mass formula supplying that recurrence is quoted. The passage from the count identity (II.57) to the second line of (II.58) below (the definition of the level $\mathcal T$, the factors $\kappa_r$, the error $E_{\rm cnt}$) is also quoted.
