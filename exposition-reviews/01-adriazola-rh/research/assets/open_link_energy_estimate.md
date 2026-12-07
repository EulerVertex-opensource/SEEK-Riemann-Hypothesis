---
type: conjecture
title: "Open link energy estimate on the actual filling"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.7, \"The outstanding estimate on the actual filling\", p. 97"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f6_open_reduction_moment]
tags: [appendix, appendix_f_open_cell, open_problem]
---
For every fixer $K_T$ (with every allowed choice of fixed frame vectors) and every finite collection of distinct open blocks $B_j$ in it (sums of cut double-coset amplitudes over heads),

$$
\sum_j\|B_j\|^2
\le (1+e/2)b^{-6k|T|} I_*\nu^2.
$$
where $e=(32bx^{202})^{-1}$.

## Motivation

The source calls this 'the unresolved analytic assertion at this point': by the transfer of Appendix F.7 it would give the second normalized inequality of Proposition 12.3 (with the other inputs), and the source's own stronger argument (Section 10.5 and Appendix F.1) derives F6 from fitted orbital and sieve bounds that still need an independent derivation. Source text:

Its quantifiers include every allowed choice of fixed vectors. The
source's stronger argument groups by $t$; the Gram matrix of the
scaled archimedean orbital vectors and the finite last-entry density
then give a bound for $R_{k-1}^2\sum_j\|B_j\|^2$. The next inequality
bounds the real part of the sum over last entries and pairs of heads,
with that density divided by the intermediate group's mass ratio.
Compare archimedean Gram identification,
the fixed-tail Siegel estimate,
intermediate group,
global sieve, and
assembly of the fixed-fixer estimate.
The manuscript's Appendix F.1 computes the numerical comparison
conditional on the fitted measures and inequalities. The rational
normal form and the error transfer above supply two intermediate
arguments; an independent derivation of the fitted orbital and sieve
bounds is still required.
