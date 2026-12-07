---
type: lemma
title: "The fitted label character is a parabolic induction of cuspidal characters"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.4, p. 93"
depends_on: [fitted_primary_character]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f7_trace_and_degree]
tags: [appendix, appendix_f_open_cell]
---
For a squarefree label the fitted character is the Hall product, hence the parabolic induction, of the primary factors $\tau_P$; distinct irreducible polynomials give distinct cuspidal labels. Consequently the squarefree-label argument and flag count of Section 10.4 apply to the fitted character with the positive sign, discharging the finite primary-character identification within F7.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Let $k=\mathbb F_q$. In this subsection $P$ denotes a monic irreducible
polynomial over $k$, with $P(0)\ne0$, of degree $d\ge1$.
Fix an injective character $T:\overline{k}^{\times}\to\mathbb C^{\times}$
and a root $\alpha$ of $P$ in $k_d=\mathbb F_{q^d}$. Write
$T(\alpha)=\exp(2\pi i a/(q^d-1))$ and put $\eta=T^a$.
On $k_d^\times$ the result depends only on $a\bmod (q^d-1)$.
The assignment $\alpha\mapsto\eta|_{k_d^\times}$ is an isomorphism
from a cyclic group to its dual and commutes with the $q$-power map.
Thus $\eta|_{k_d^\times}$ is regular, meaning that its Frobenius orbit
has size $d$.

Here is the Hall formula defining the primary factor. For
$g\in\operatorname{GL}_d(k)$, let $V=k^d$ be the $k[X]$-module with
$X$ acting as $g$. Write $\mu(0,W)$ for the M\"obius function of its
submodule lattice. If $\beta_\eta(h)$ sums $\eta$ on the eigenvalues
of $h$, with algebraic multiplicities, then

$$
\tau_P(g)=(-1)^d\sum_{W\subseteq V\,\text{a submodule}}
\beta_\eta(g|_W)\mu(0,W).
$$
Indeed the Hall product with the constant function one sums over invariant
subspaces, and its Hall inverse evaluated on a module gives
the M\"obius function by the defining recursion. These are the
eigenvalue sum and Hall product
and the rank and sign convention
used in the projector.

For a squarefree label the fitted character is, by definition, the Hall
product of these primary factors, hence their parabolic induction.
Distinct irreducible polynomials give distinct cuspidal labels (their
degrees differ or their Frobenius orbits differ). Thus the squarefree-label
argument and flag count of §10.4 apply directly to the fitted character
with the positive sign. This discharges the finite primary-character
identification within F7. The comparison of inner forms and the matching
of archimedean formal degrees in F7 concern different objects.
