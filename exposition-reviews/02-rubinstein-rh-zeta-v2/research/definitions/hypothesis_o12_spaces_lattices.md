---
type: definition
title: "Definition (Hypothesis O12: the spaces and lattices)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Hypothesis O12, p. 178"
depends_on: [hermitian_lattices_duals_slopes, hypothesis_o23_parameters]
tags: [part-iii, objects, hypothesis, quoted]
---

# Definition (Hypothesis O12: the spaces and lattices)

Assumed in the paper, taken from the Lean development (not proved). Transcribed from the source:

*Fix $x$, a translate $u\in H$ and the parameters of O23. There are Hermitian spaces over $E$ as follows.*

1.  *$\mathsf X_j$ for $0\le j\le m$, positive definite of rank $N_j$.*

2.  *$\mathsf X'$, the orthogonal complement in $\mathsf X_m$ of a vector $y_0$ with $h(y_0,y_0)\ne0$; it is positive definite of rank $N_m-1$.*

3.  *$\mathsf Y_j$ for $0\le j\le m$, of rank $r+jt_0$ and of signature $\big(r+jt_0-\lfloor\frac{m-j}2\rfloor,\lfloor\frac{m-j}2\rfloor\big)$ at every $\tau\in\Phi$, with an $E$-linear map $\mathsf X_j\to\mathsf Y_j$ preserving the forms for $j<m$, and a bijective such map $\mathsf X'\to\mathsf Y_m$. The space $\mathsf Y_0$ is the orthogonal sum of $\mathsf X_0$, a line spanned by a vector $y$ with $h(y,y)=-\mathrm{Lv}$, and $\frac m2-1$ hyperbolic planes; here $\mathrm{Lv}=\mathrm{Lv}(\mathsf w_0)$ for a base word $\mathsf w_0$.*

4.  *$\mathsf Z_j$ for $1\le j\le m$, of rank $r$ and signature $(k+j-1,m-j)$ at every $\tau\in\Phi$, isometric to $\mathsf Y_0$ over $F_{\mathfrak p}$ for every prime $\mathfrak p$ of $F$.*

5.  *$\mathsf V_j$ for $1\le j\le m$, definite of rank $\varrho=r+t_0$, containing a free lattice with a basis that is orthonormal for $h$ or for $-h$.*

6.  *For every word $\mathsf w\in\mathsf W_u$ and every $0\le j\le m$ there are a finite set $\mathrm{Cl}_j(\mathsf w)$ of lattices in $\mathsf X_j$, and for $L\in\mathrm{Cl}_j(\mathsf w)$ a finite group $\Gamma_L$.*

7.  *For $j=0$: there is a lattice $L_{\rm b}$ in $\mathsf X_0$ with $L_{\rm b}\subset L_{\rm b}^\#$, $\mathrm{Lv}(\mathsf w)L_{\rm b}^\#\subset L_{\rm b}$ and $[L_{\rm b}^\#:L_{\rm b}]=\mathrm{Lv}(\mathsf w)^{2f}$; the set $\mathrm{Cl}_0(\mathsf w)$ is a set of representatives of the classes in the genus of $L_{\rm b}$ with a level structure at the primes above $g_0$, $g_1$ and $\mathrm{Lv}(\mathsf w)$; and $\Gamma_L$ is the group of the automorphisms of $L$ that respect it.*

8.  *For $1\le j\le m$: $\mathrm{Cl}_j(\mathsf w)$ is a set of representatives of the classes of a set $\mathcal G_j(\mathsf w)$ of lattices with level structure in $\mathsf X_j$ that is a union of classes, and $\Gamma_L$ is the group of the automorphisms of $L$ that respect the level structure.*

*The level structure at stage $0$.* A prime of $F$ above $g_0$ or $g_1$ splits into two primes $\mathfrak P,\overline{\mathfrak P}$ of $E$ (Lemma O3). The structure there contains a *full flag* in the vector space $L/\mathfrak PL$ over $\mathfrak o_E/\mathfrak P$: a chain of subspaces $0\subset V_1\subset\dots\subset V_{N_0}=L/\mathfrak PL$ with $\dim V_i=i$; we did not unfold the rest. At a prime above $\mathrm{Lv}(\mathsf w)$ it is a nonzero linear form on $L_{\rm b}^\#/L_{\rm b}$. We use no more of it.

*How O12 compares with the source* (§9, row 16). In (i) the record requires "definite"; that the spaces are positive definite is a further statement of the source (`X_posDef`, which is in the dependency lists). In (iv) the source has one statement for all $\mathfrak p$ together, which implies the one here. Clause (vii) is not part of the record of a translate; it is a separate datum, assumed in later statements of the source. Clause (viii) *was not found in the source*: for $j\ge1$ the record has the groups $\Gamma_L$ only as abstract finite groups, and a level datum only at the primes above $\mathrm{Lv}(\mathsf w)$. We assume (viii) because Definition O14 and the chain (III.291) use $1/|\Gamma_L|$ as the inverse of an order of automorphisms. Only the spaces $\mathsf X_j$, $\mathsf X'$ and $\mathsf Y_0$ are used below; $\mathsf Z_j$ and $\mathsf V_j$ occur in statements quoted in §III.7--III.9.
