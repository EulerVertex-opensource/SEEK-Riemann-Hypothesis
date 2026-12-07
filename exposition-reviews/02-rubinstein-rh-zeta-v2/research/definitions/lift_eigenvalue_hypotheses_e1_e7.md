---
type: definition
definition_kind: assumption
title: "Assumption (hypotheses (E1)–(E7) for the eigenvalues of a lift)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'The eigenvalues of a lift', hypotheses (E1)–(E7), p. 78"
depends_on: [cm_field_e]
tags: [part-iii, size, assumption, quoted]
---

# Assumption (hypotheses (E1)–(E7) for the eigenvalues of a lift)

Taken from the Lean development; not proved in the paper. Fix one step of the chain; $f=2n$, $r=k+m-1$, $\varrho=r+t$, $g_0,g_1$ the level primes, $b$ the weight bound, $L=\log(b\,\mathrm{rd}_E\,g_0g_1\varrho)$.

- (E1) At each weight place the polynomial in the theta lift is a product of two polynomials of the form $p_\lambda$ on disjoint sets of variables (diagrams $A_\rho^\pm$).
- (E2) On each non-empty simultaneous Hecke component of the target, the Rallis inner-product formula with the chosen local test functions gives $TT^*=\lambda I$ with $\lambda=D_0M_0\frac{E_0}{D_SD_{S^c}}\prod_\rho H(A_\rho^+)H(A_\rho^-)J_\rho$, where $D_0\ge1$, and the level index times the squared norm of the finite test function equals $1/D_S$.
- (E3) $1\le f\le\varrho$, $1\le r\le\varrho/2$, $t\ge r+5$, $\varrho\ge8$, $L\ge5.5$, $\log\varrho\le L$, $\log(d_\rho+2)\le2L$.
- (E4) $M_0\ge1/((8f^2)^\varrho\varrho!)$, $D_S,D_{S^c}\le e^{4rf}$, $-\log J_\rho\le2+r^2\log(2\sqrt2\,r^2\varrho(d_\rho+2))$.
- (E5) The unramified local parameters satisfy $|x|\le(\mathrm N\mathfrak p)^{(r-t-2)/2}$.
- (E6) The lift at the distinguished embedding is $S=PT$ with $P$ an orthogonal projection on the target, and the Hecke components span the target.
- (E7) At the other embeddings the lower bound of the conclusion holds as well.

*Notation* (transcribed from the source, §III.4, after the list; $p_\lambda$ is the product of leading minors and $H(\cdot)$ the hook product of §III.4, "The hook product"):

Fix one step of the chain. At each of the $f=2n$ weight places $\rho$, the polynomial in the theta lift is a product of two polynomials of the form $p_\lambda$ on disjoint sets of variables, by (E1). Write $A_\rho^+$ and $A_\rho^-$ for their diagrams; their row lengths are the column degrees of the two products of minors, arranged in decreasing order. Reversing rows or columns in a corner minor leaves its absolute value unchanged after the corresponding change of variables. The Gaussian integrals over disjoint coordinates factor, giving the squared norm $\prod_\rho H(A_\rho^+)H(A_\rho^-)$.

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
 where $d_\rho=|A_\rho^+|+|A_\rho^-|$ counts their boxes and $\log(d_\rho+2)\le2L$.
