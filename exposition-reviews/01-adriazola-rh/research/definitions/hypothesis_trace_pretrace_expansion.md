---
type: definition
definition_kind: assumption
title: "Assumption (trace input (i): kernel decay and pretrace expansion)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Appendix C.2, input (i), p. 72"
depends_on: [admissible_datum, datum_spaces_and_maps]
tags: [appendix, appendix_c_trace, hypothesis]
---
A hypothesis of the reconstruction (Appendix C.2). Let $V_s,V_{s'}$ be two of the rank-$r$ hermitian spaces $Y_0,W_j$
with the prescribed finite frames. These frames identify their groups of
finite adelic points and their principal level $K$. They have a common
doubled Harish--Chandra parameter $l$ and possibly different real
signatures $s,s'$. Write $M_s$ for the space of forms of type $l$ at
level $K$, $e_0$ for the good projector and $M_s^g=e_0M_s$. The Hecke
algebra $\mathcal H$ used here consists of the spherical operators away
from the chosen places, acting simultaneously on the different spaces.
For its elements the desired equality is

$$
\operatorname{tr}(T\mid M_s^g)=\operatorname{tr}(T\mid M_{s'}^g)
\qquad(T\in\mathcal H). \tag{C.1}
$$

We derive this under the geometric inputs specified below. The spreading
argument needs $T=1$ at $j=m$. The chain determinant also needs a common
Hecke operator at each $j$.

- **(i)** At a common compact open level $K'$ for either signature,
the kernel for $l$ has cusp decay of order $10r^5$, and the convergent
pretrace expansion for a level-preserving test is
$\operatorname{vol}(K')\operatorname{tr}=\sum_R I_s(R)$.
Here $I_s(R)$ is the contribution of the characteristic polynomial
$R\in E[X]$ of rational elements. The expansions unfold to class
orbital integrals for irreducible $R$, with absolutely integrable cyclic
triple-kernel integrals also after weighting by a one-step logarithmic
norm increment.
