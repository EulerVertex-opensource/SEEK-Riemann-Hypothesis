---
type: lemma
title: "Residue dimension estimate at an exceptional prime"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.7, pp. 29-30"
depends_on: [exceptional_orbit_size_conditions]
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [part2_determinant, section9_short_forms]
---
Here is the numerical part of the residue dimension estimate. In the cycle of $\nu$ letters take polynomials of degree $a$ in each group of $k$ variables. Denote their monomial count by $D_a=\binom{a+k-1}{k-1}^{\nu}$. Put $t$ equal to the defect threshold for the congruence precision, and $E'=4tP_0^{2r}$. Let $s_r$ be the parahoric index, and $S_{\rm res}$ the residue subspace whose translates by the block Levi group have vanishing coefficients at exponents of defect exceeding $3t$. The lattice-point estimate bounds $\dim S_{\rm res}$ by a Levi flag factor times the volume of the defect cone in a product of degree slabs with upper degrees at most $a+E'$.
Assume the geometric inputs that the source leaves to its concordance: the lattice points counted by $\dim S_{\rm res}$ are enclosed by the enlarged slabs (upper degrees at most $a+E'$), the fraction of a slab in the defect cone is

$$
\prod_{j=1}^k \frac{q-1}{q^j-1},
$$
and the choice of the distinguished $r$-space and flags in its two blocks contributes at most the corresponding number of flags. Assume also $8\nu ktP_0^{2r}\le\theta a$ and $0<\theta\le1$ (with $\theta=1/(m^2f)$ at an exceptional prime). Then

$$
s_r\dim S_{\rm res}
\le \exp\bigl(\nu(k-1)E'/a\bigr)
\left(\frac{a^{k-1}}{(k-1)!}\right)^\nu
\le (1+\theta)D_a.
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

$$
\prod_{j=1}^k \frac{q-1}{q^j-1}.
$$
Its reciprocal counts complete flags. A choice of the distinguished $r$-space and flags in its two blocks contributes at most this many flags. Thus after multiplying by $s_r$, the flag factor and the cone fraction cancel. Bounding each enlarged slab by the volume of a simplex slice gives

$$
s_r\dim S_{\rm res}
\le \exp\bigl(\nu(k-1)E'/a\bigr)
\left(\frac{a^{k-1}}{(k-1)!}\right)^\nu
\le (1+\theta)D_a.
$$
Indeed, $8\nu ktP_0^{2r}\le\theta a$ gives $2\nu(k-1)E'/a\le\theta\le1$, and $e^z\le1+2z$ for $0\le z\le1/2$. This explains how a proportion $\theta$, rather than a full dimension per edge, reaches the colength bound. The geometric input in this calculation is the enclosure of the admissible lattice points by the enlarged slab together with the stated cone fraction. Its exact statements are in the concordance.
