---
type: proposition
title: "Lower bound for the eigenvalues of a lift (conditional on (E1)–(E7))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'The eigenvalues of a lift', (III.62)–(III.65), pp. 78–79"
depends_on: [hook_product_gaussian_norm]
uses_definitions: [lift_eigenvalue_hypotheses_e1_e7]
tags: [part-iii, size, conditional]
---

# Lower bound for the eigenvalues of a lift (conditional on (E1)–(E7))

Under (E1)–(E7) every positive eigenvalue of $SS^*$ is at least

$$
\exp\Big(\sum_\rho\log H(A_\rho^+)-8f\varrho^2L\Big).
$$

## Proof

Transcribed from the source (the passage that gives the argument):

**The eigenvalues of a lift: what the inner-product formula contributes.** *This paragraph is conditional on the following hypotheses, which are taken from the source and not proved here.* The notation is explained below the list.

1.  At each weight place the polynomial in the theta lift is a product of two polynomials of the form $p_\lambda$ on disjoint sets of variables.

2.  On each non-empty simultaneous Hecke component of the target, the Rallis inner-product formula, evaluated with the chosen local test functions, gives $TT^*=\lambda I$ with the scalar $\lambda$ of the form displayed below; in it $D_0\ge1$, and the level index times the squared norm of the finite test function equals $1/D_S$.

3.  The parameter conditions: $1\le f\le\varrho$, $1\le r\le\varrho/2$, $t\ge r+5$, $\varrho\ge8$, $L\ge5.5$, $\log\varrho\le L$, and $\log(d_\rho+2)\le2L$.

4.  The bound for the mass $M_0$, the bounds for the normalising factors $D_S$, $D_{S^c}$, and the formal-degree estimate for $J_\rho$, as displayed below.

5.  The local parameter bound $|x|\le(\mathrm N\mathfrak p)^{(r-t-2)/2}$ for the parameters of the unramified Euler factors.

6.  The lift used at the distinguished embedding is $S=PT$ with $P$ an orthogonal projection on the target, and the Hecke components span the target.

7.  At the other embeddings the lower bound of the conclusion holds as well.

*Conclusion.* Under (E1)--(E7) every positive eigenvalue of $SS^*$ is at least
$$
\exp\Big(\sum_\rho\log H(A_\rho^+)-8f\varrho^2L\Big). \tag{III.62}
$$

The lower bound for these eigenvalues is one of the inputs listed at the end of this section. Fix one step of the chain. At each of the $f=2n$ weight places $\rho$, the polynomial in the theta lift is a product of two polynomials of the form $p_\lambda$ on disjoint sets of variables, by (E1). Write $A_\rho^+$ and $A_\rho^-$ for their diagrams; their row lengths are the column degrees of the two products of minors, arranged in decreasing order. Reversing rows or columns in a corner minor leaves its absolute value unchanged after the corresponding change of variables. The Gaussian integrals over disjoint coordinates factor, giving the squared norm $\prod_\rho H(A_\rho^+)H(A_\rho^-)$.

Let $T$ be the full theta lift between its finite-dimensional complex inner-product spaces. On each non-empty simultaneous Hecke component of the target the Rallis inner-product formula, evaluated with the chosen local test functions, gives $TT^*=\lambda I$, by (E2). In the normalisation of the source its scalar has the form
$$
\lambda= D_0\,M_0\,
\frac{E_0}{D_S D_{S^c}}\,
\prod_\rho H(A_\rho^+)H(A_\rho^-)J_\rho . \tag{III.63}
$$
 Here $D_0\ge1$ is a product of representation dimensions, $M_0$ is the mass (the sum of reciprocal stabilizer orders), $E_0$ is the absolute value of the unramified Euler product, and $D_S,D_{S^c}$ are the positive normalising factors at the exceptional finite places and their complement. The level index times the squared norm of the finite test function equals $1/D_S$. The factor $J_\rho$ is the integral of the squared absolute value of a unit vector's matrix coefficient on the real unitary group at $\rho$, for the measure of the formula; it is defined in the source.

Here are the bounds on these factors that suffice. Here $k$, $m$ and $t$ are parameters of the construction (in Part II, §6.2: the initial rank $k$, the number $m$ of lifts, and the odd parameter written $\tau_0$ there), and $f=2n$ is the number of weight places. Write $r=k+m-1$, $\varrho=r+t$ for the rank parameter, $g_0,g_1$ for the two level primes, $b$ for the weight bound, and $L=\log(b\,\mathrm{rd}_E\,g_0g_1\varrho)$. (In Part II, §6.6 the letter $h$ denotes $k+m-1$, which is $r$ here.) By (E3) the parameter conditions give $1\le f\le\varrho$, $1\le r\le\varrho/2$, $t\ge r+5$, $\varrho\ge8$, $L\ge5.5$ and $\log\varrho\le L$. The mass bound, the finite Euler factor estimates and the formal-degree estimate used in the source give
$$
M_0\ge\frac1{(8 f^2)^\varrho\,\varrho!},\qquad E_0\ge e^{-2rf},
\qquad D_S,D_{S^c}\le e^{4rf},\qquad
-\log J_\rho\le2+r^2\log\bigl(2\sqrt2\,r^2\varrho(d_\rho+2)\bigr), \tag{III.64}
$$
 where $d_\rho=|A_\rho^+|+|A_\rho^-|$ counts their boxes and $\log(d_\rho+2)\le2L$. The bounds for $M_0$, $D_S$, $D_{S^c}$ and $J_\rho$ are (E4). The bound for $E_0$ follows from (E5): the factors of $E_0$ are $|1-x|^{-1}$ with $r$ parameters at each unramified prime ideal $\mathfrak p$ of $E$. Their absolute values satisfy $|x|\le(\mathrm N\mathfrak p)^{(r-t-2)/2}
\le(\mathrm N\mathfrak p)^{-2}$, by the local parameter bound and $t\ge r+5$. At most $[E:\mathbb Q]=2f$ prime ideals lie above any rational prime $p$, and each has norm at least $p$, so $\sum_{\mathfrak p}(\mathrm N\mathfrak p)^{-2}
\le2f\sum_{p}p^{-2}\le2f$, the last sum being over the rational primes. Taking logarithms and using $\log|1-x|\le|x|$ proves the stated bound for $E_0$. The logarithmic losses are at most $4\varrho L$ from the mass, $10rf$ from the finite factors, and $f(2+6r^2L)$ from the real integrals. Their sum is at most $8f\varrho^2L$ by the preceding inequalities. Since every hook length is at least one, this gives
$$
\log\lambda\ge
\sum_\rho\log H(A_\rho^+)-8f\varrho^2L . \tag{III.65}
$$
 This deduction uses the stated arithmetic and analytic estimates for the test functions.

Finally, by (E6), the lift used at the distinguished embedding is $S=PT$ with $P$ an orthogonal projection on the target, and the Hecke components span the target. Since $TT^*$ is self-adjoint, the scalar bounds on those components give $TT^*\ge cI$, where $c$ is the exponential of the last lower bound. On the range of $P$ one has $\langle SS^*x,x\rangle=\|T^*x\|^2\ge c\|x\|^2$. This bounds every positive eigenvalue of $SS^*$. At the other embeddings the same bound is taken from the Lean development; this is (E7).
