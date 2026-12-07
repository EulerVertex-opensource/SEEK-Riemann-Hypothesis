---
type: lemma
title: "Near the Bessel subgroup"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.4, eqs. (10.8)-(10.10), pp. 34-35"
depends_on: [bessel_intertwining, cutoff_error_bound, link_pair_count_bound]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f2_near_pair_lattice, hypothesis_f3_expansion_by_links, hypothesis_f4_cutoff_frame_box]
tags: [part2_determinant, section10_spreading]
---
Let $E_g=q_g-r_\psi(g)$; thus $E_{sg}=r_\psi(s)E_g$ and
$E_{gs}=E_gr_\psi(s)$ for $s\in R$. Write
$\Omega_i=R G_i$, where $G_i$ is embedded as one factor.
The quantitative estimate needed is

$$
\sum_{g\in\Omega_i}\|E_g\|_{\rm HS}^2\le b^{-12}I_0
\qquad(i=0,1). \tag{10.8}
$$
Consequently

$$
\|{\Pi_{\rm sc}}^*{\Pi_{\rm sc}}-1\|_{\rm HS}^2\le b^{-12}d_X . \tag{10.9}
$$
For every subspace $Z\subset X$,

$$
\|{\Pi_{\rm sc}}\operatorname{pr}_Z\|_{\rm HS}^2
=\dim Z+\operatorname{tr}(\operatorname{pr}_Z({\Pi_{\rm sc}}^*{\Pi_{\rm sc}}-1))
\ge\dim Z-b^{-6}d_X\ge\dim Z-b^{-4}d_X.
$$
and $\|q_1\|_{\rm HS}^2\le2d_X$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For $g\in R$, $E_g=({\Pi_{\rm sc}}^*{\Pi_{\rm sc}}-1)r_\psi(g)$, so its squared
Hilbert--Schmidt norm is constant. Restricting (10.8)
to $R$ and dividing by $|R|>0$ yields

$$
 \|{\Pi_{\rm sc}}^*{\Pi_{\rm sc}}-1\|_{\rm HS}^2\le b^{-12}d_X .
$$
Also $\|q_1\|_{\rm HS}^2\le(1+b^{-6})^2 d_X\le 2d_X$.

To prove (10.8), group the terms by links.
For a subset of reductions $\Omega$,
let $\mathcal E(\Omega)$ be the sum of squared cut-amplitude norms, taken
link by link for terms of nonzero frame discriminant. A link
is the submodule of pairs of classes of $v,\gamma^{-1}v$ in
the quotient of the orthogonal complement of the isotropic frame
span by that span, with $v$ orthogonal to the frame span and
its $\gamma$-translate. Let $\operatorname{meetNorm}(g)$
be the product of the norms of places where the frame span
meets its translate nontrivially. The near-pair count gives the following bound. If $0<z\le\operatorname{meetNorm}(g)$ throughout $\Omega$,

$$
\mathcal E(\Omega)/\nu^2\le (b^{2f}/z)^k I_*;
$$
the error from different link classes/zero discriminant is
$b^{-kf}I_0$ in the normalized cut second moment and the
error of removing the cut is at most $b^{-40}I_0$ in squared
norm (F2--F4). On a region avoiding nontrivial root-of-unity
scalar cosets the off-Bessel terms equal the remaining terms.
Expanding squares by links, then taking the triangle inequality
in the space of all blocks, gives

$$
\sqrt{\sum_{g\in\Omega}\|E_g\|_{\rm HS}^2}
\le\sqrt{\mathcal E(\Omega)/\nu^2}+ b^{-15}\sqrt{I_0}, \tag{10.10}
$$
since $kf\ge40$, and $2b^{-20}\le b^{-15}$.
For $\Omega_i$ the reductions match a Bessel element at the
other prime and its conjugate; the scalar-coset avoidance
follows from the first frame vector, and
$z\ge(M/b)^f$ by the comparability of the level primes.
The filling bounds $I_*\le(M/b^6)^{kf}I_0$ and $kf\ge40$
give

$$
(b^{2f}/z)^k I_*\le b^{-3kf}I_0\le b^{-30}I_0.
$$
Thus the right side of (10.10) is at most
$2b^{-15}\sqrt{I_0}$; squaring and using $4b^{-30}\le b^{-12}$
proves (10.8).
