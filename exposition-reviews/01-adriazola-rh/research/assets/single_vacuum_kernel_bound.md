---
type: lemma
title: "Norm of a single translated vacuum kernel"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.3, \"A single kernel\", eq. (9.6), pp. 21-22"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, main_height, hypothesis_aloc_seesaw_kernels]
tags: [part2_determinant, section9_short_forms]
---
Let $n=n_i$, $n'=n_{i+1}$, $q_1=q_0\,\mathrm{towerDeg}$ be the cyclotomic modulus, and write $C$ for the fixed parameter bound. If $\ell_{\tau h}$ are the row lengths and $\lambda=a+1$, the logarithm of the Weyl operator norm for one translated vacuum is at most

$$
C(q_1nn'+1)^2+fnn'\log(2\lambda+2)
+\tfrac12\sum_{\tau,h}\ell_{\tau h}/\lambda+\tfrac12 J_i. \tag{9.6}
$$
At the admissible scales the first three terms sum to at most $x^{50}$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

To see the origin of the factorials, test the Schur jet against a unit vector in the dual Gram norm. A matrix argument with squared singular values $\rho_{\tau h}$ contributes at most the square root of $\prod\rho_{\tau h}^{\ell_{\tau h}}$, times the input and test norms. Put $u=\log(M/\Omega)$. Applying $t^j\le j!e^t$ with $t=\rho_{\tau h}e^{-u-1/\lambda}$ bounds this square root by

$$
\exp\left(\tfrac12\sum_{\tau,h}
[\log(\ell_{\tau h}!)+\ell_{\tau h}u+\ell_{\tau h}/\lambda]
+\tfrac12 e^{-u-1/\lambda}\sum_{\tau,h}\rho_{\tau h}\right).
$$
The trace bound $\sum\rho\le e^u(2\lambda+2)R$ and $e^{1/\lambda}\ge1+1/\lambda$ make the last term at most $\lambda R$ at the Gaussian radius $R$ of the jet estimate. In the Gaussian integral representation for the jet, the residual Gaussian of exponent $-\|y\|^2/(2\lambda+2)$ has normalized mass $(2\lambda+2)^{fnn'}$. The translated theta vacuum contributes the first term of (9.6) by its uniform growth bound. The jet scale has squared modulus $M$ at every conjugate, which gives $u$ in the formula. These vacuum and Schur estimates hold for every conjugate. For one translated vacuum the conjugate coefficient sum is at most one.

The uniform estimate on a moved vacuum in (9.6) can be reduced further. In rank $n_*=nn'$ let $h=2fn_*$ be the real dimension of its archimedean coordinate space and put $D_*=h+1$. The theta matrix-coefficient identity bounds the square of the absolute vacuum value by a sum of $\exp(-\pi|x|^2/\sqrt d)$ over the support lattice in the moved definite space. The Heisenberg translation contributes a phase. For two lattice points the squared distance is the trace to the imaginary quadratic base of the hermitian norm of their difference. The factors of the inverse different in the finite lattice make this trace integral. A real algebraic integer of the imaginary quadratic field is a rational integer, so distinct points are at distance at least one. Disjoint balls of radius $1/2$ then bound the number at distance at most $R$ by $(1+2R)^h$. Completing the square gives

$$
e^{-\pi R^2/\sqrt d}\le e^{\sqrt d D_*^2}e^{-D_* R},\quad
\sum_x e^{-D_*|x|}
\le D_*\int_0^\infty(1+2R)^h e^{-D_* R}\,dR
\le D_*3^h\le e^{3h}.
$$
Here $1+2R\le3e^R$ and $D_*=h+1$. Thus the logarithm of the vacuum norm is at most $(\sqrt d\,D_*^2+3h)/2\le(2d+6)(q_1n_*+1)^2$. To pass to the conjugate integral vacuum, use the semilinear conjugation of the vacuum to a scalar $a_*$ times a unitary central translate. Evaluating at finite points bounds its squared invariant inner product by $\exp(2C_{\rm vac}n_*q_1^2)$, using the finite-point conjugate theta bound. With the vacuum normalized to squared norm one this gives $|a_*|\le\exp(C_{\rm vac}n_*q_1^2)$. The sum of the two exponents is at most $C(q_1n_*+1)^2$ by the definition of $C$. The matrix-coefficient identity, semilinear conjugation, finite-point theta bound and the Gaussian representation of the Schur jet are the analytic inputs in this deduction.

For an explicit comparison put $X_*=\log x$, $Z=\log L$. The size conditions give $C\le X_*/10^{14}$, $100Z\le X_*$, $q_1\le C e^{11X_*+Z/5}$, $f\le e^{C+11X_*+Z/5}$ and $n,n'\le e^{11X_*/2+12}$. The first term is bounded by $4C^3e^{48+44X_*+2Z/5}\le x^{45}$. The second is bounded by $2e^{C+24+22X_*+6Z/5}\le x^{23}$ using $\log(2a+4)\le2L$. Since $\ell\le2a$, the third is at most $fn\le x^{17}$. Their sum is at most $x^{50}$.
