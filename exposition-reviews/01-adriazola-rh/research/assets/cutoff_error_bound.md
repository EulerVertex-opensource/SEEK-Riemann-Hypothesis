---
type: lemma
title: "The cutoff error and absolute summability"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.5, pp. 37-38"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f0_admissible_filling, hypothesis_f4_cutoff_frame_box]
tags: [part2_determinant, section10_spreading]
---
Under F0 and F4, with $h=\varrho+1$, $i=r^3f$, $d_0=2hrf$: the weighted count of cutoff terms satisfies $C(R)\le(b^{6h^2}R^2)^{d_0}$; the row sum of norms of the differences between full and cut kernels is at most $\tfrac12\nu b^{-k^3f}$; the amplitude integrals are absolutely summable; and the error of removing the cut is at most $b^{-40}I_0$ in normalized squared norm.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The following calculation reduces the analytic cutoff error and
absolute convergence to a single geometric separation estimate, with
the fitted Bessel majorants of F0. Write $h=\varrho+1$, $i=r^3f$
and $d_0=2hrf$. For an archimedean tuple $y$ put
$u(y)=\prod_v\max(1,\ell(y_v)/b^{6h})$, with $\ell(y_v)$ the
infimum of $1+\|s y_v\|$ over the Bessel subgroup. Fix the class
$c$, reduction $g$, and point $y$. Give a term leading to
class $c'$ the weight $\beta_{c'}(z)$, $z=\gamma^{-1}y$.
If $u(z)\le R$, $R\ge1$, the frames in the support of this
cutoff lie in a ball of radius $\rho=b^{37h}R$ in the
$d_0$-dimensional real space of their coordinates. The box property
and rigidity input F4 state that unequal rational frames have
coordinate distance at least $(N\rho)^{-1}$ in this ball.
A fixed frame has total weight at most one: two terms with the same
frame and reduction differ within a single class by a rational
unipotent stabilizer element, and its translates of the cutoff sum
to one. Translating one frame to the origin, and comparing disjoint
balls of radius $(2N\rho)^{-1}$ with the ball of radius
$2\rho+(2N\rho)^{-1}$, gives weighted count

$$
C(R)\le(1+4N\rho^2)^{d_0}
\le (b^{6h^2}R^2)^{d_0}.
$$
Indeed $N\le b^{60h}$, $h\ge23$, and $134h+1\le6h^2$.
Since $4d_0<i$, layer integration gives

$$
\sum_{c',\gamma}\beta_{c'}(z)u(z)^{-i}
=i\int_1^\infty C(R)R^{-i-1}\,dR
\le 2b^{12h^3rf}.
$$
For the local full and cut functions, the fitted majorants give
$\|W_v^{\rm side}(x)\|u_v(x)^{3i}\le w_v(x)\le a_v$ and
$a_v\int_{U_{\rm Bes}\backslash G_\infty(v)}w_v\le
b^{400r^2}\dim V_v$. Each $w_v$ is unipotent invariant.
On the locus where the two kernels differ,
$u(y)u(z)\ge b$: some local cutoff acts at length
$>b^{6h+2}/2$. For either kernel use $2i$ of its spare powers at
each argument and $i$ more at $z$. The triangle inequality bounds
the difference by

$$
2 b^{-2i}\prod_v w_v(y_v)a_v\ u(z)^{-i}.
$$
Multiply by $\beta_c(y)\beta_{c'}(z)$, sum, and integrate. The
sum over $c',\gamma$ costs at most $2b^{12h^3rf}$, and integrating
$\beta_c\prod_v w_v$ unfolds the unipotent variable with factor
$\nu$. The row sum of norms of the differences is at most

$$
4\nu b^{-2r^3 f+12h^3rf+400r^2 f}\prod_v\dim V_v
\le \tfrac12\nu b^{-k^3f}.
$$
Indeed $\prod_v\dim V_v\le b^{2kf}$, $8\le b$, and

$$
12h^3rf+1+400r^2f+2kf+k^3f\le 2r^3f.
$$
For the latter use $12h^3+500\le k<r$: the terms other than
$k^3f$ are at most $402r^2f\le r^3f$. Without restricting to
the changed locus, the same majorant without the factor
$2b^{-2i}$ bounds the full kernel and the cut kernel, proving
absolute summability of the integrals. Finally, row squared norms
are bounded by squared row sums, the number of classes is at most
$I_0$, and $|G|b^{40}\le4b^{2k^3f}$. The last estimate follows
from $|G|\le M^{r^2 f}$, $M\le b^{23}$ and
$23r^2f+40\le2k^3f$. Summing rows and dividing by $\nu^2$ gives
the error $b^{-40}I_0$ used in (10.10).
