---
type: definition
definition_kind: assumption
title: "Assumption (trace input (iii): elliptic orbital integrals and sign change)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Appendix C.2, input (iii), p. 72"
depends_on: [admissible_datum, datum_spaces_and_maps, hypothesis_trace_pretrace_expansion]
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

- **(iii)** For irreducible $R$ with all roots on the unit circle at
every infinite place, each elliptic class integral factors into a finite
factor and the product of real orbital integrals. Changing the signs
attached to the eigenlines, with total sign product fixed at $1$, gives
a bijection of the corresponding frame classes preserving the finite factor.
For regular $z=(z_i)$ on the compact torus, the real kernels obey

$$
(-1)^{n_+n_-}\sum_{\sigma\in S_r} O_s(z\circ\sigma)
=|S_{n_+}\times S_{n_-}|\,\overline{\chi_{l,\mathrm{cpt}}(z)}.
$$

Here $n_+,n_-$ count the two signs, $O_s$ uses the
formal-degree-normalized discrete-series kernel of $l$, and the right side
uses the lowest $K$-type on the compact form at that place.

*Notation:* $R\in E[X]$ and the class orbital integrals $I_s(R)$ are those of the pretrace expansion in input (i); $O_s$ is the real orbital integral at a given infinite place for signature $s$. The frame classes and the signs attached to the eigenlines are those of the elliptic class decomposition in the source (Appendix C.2), fixed there only by reference.
