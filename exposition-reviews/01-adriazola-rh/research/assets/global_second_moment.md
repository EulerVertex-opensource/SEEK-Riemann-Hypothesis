---
type: lemma
title: "The global second moment"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.4, eq. (10.13), p. 37"
depends_on: [all_place_fixer_moment, singular_minor_mass_bound]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f6_open_reduction_moment]
tags: [part2_determinant, section10_spreading]
---
Under F6 (with the notation of the all-place fixer lemma, $D_{\rm fix}=b^{6k}$, $C_T=D_{\rm fix}^{-|T|}I_*$, $x=b^{-4}$),

$$
\sum_{g\in G}\|q_g\|_{\rm HS}^2
\le D_{\rm fix}^{|T|}s_T\le(1+9b^{-4})I_* . \tag{10.13}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Choose the set of places and their frame vectors maximizing
$D_{\rm fix}^{|T|}s_T$; all choices are finite. At a place outside
$T$, the mass in the current fixer of every additional
vector or covector stabilizer is at most $s_T/D_{\rm fix}$, by
maximality. If $T$ is full the preceding all-place bound
already suffices. Otherwise apply (10.12) to each
leading minor at such a place; the relevant frame maps are
injective. The scale inequality $p_0^{j+r/2}\le D_{\rm fix}$ holds for
the minor sizes $1\le j\le\varrho+1$, and $p_0\ge b^{10}$.
Each singular-minor mass is therefore at most $3s_T/b^{10}$.
A non-open reduction has a vanishing relevant minor at this
place; $\varrho+1\le b$ implies the mass of all non-open
reductions is at most $xs_T$. Combining with the open estimate,

$$
s_T\le(1+4x)C_T+xs_T\quad\Longrightarrow\quad
s_T\le(1+9x)C_T
$$
because $0\le x\le1/10$ and
$(1-x)(1+9x)-(1+4x)=x(4-9x)\ge0$.
The empty set of places is an admissible competitor, hence *[the display that follows in the source is the one stated above]*
