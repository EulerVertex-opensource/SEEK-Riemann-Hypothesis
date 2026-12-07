---
type: lemma
title: "Target dimension and the moment estimate (10.3)"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.4, \"The target dimension\", p. 37"
depends_on: [global_second_moment, trace_comparison_consequences]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f7_trace_and_degree]
tags: [part2_determinant, section10_spreading]
---
Under F7, $d_T\le|G|\delta\mu$, and consequently

$$
d_T\sum_{g\in G}\|\Pi_{\rm sc}^*\rho(g)\Pi_{\rm sc}\|_{\rm HS}^2\le |G|(1+9b^{-4})d_X^2. \tag{10.3}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The source cites the Weyl degree formula [fultonharris, Lecture 24]. Source argument:

By F7 the good forms on $Y_0$ have the same dimension as those on
the terminal definite comparison space $W_m$. The precise input is the
cuspidal trace comparison for the two inner forms with matching
Harish--Chandra parameters (F7 below): the rank is at least two,
the number of infinite places is even, and the required parameter
gaps hold. Appendix C proves the reduction to the trace comparison
and its local inputs for all permitted Hecke operators. Taking the identity
operator there and summing over the good types gives this dimension
equality. Thus $d_T$ is at most the dimension of all
principal-level forms on the definite $W_m$.
The level is free: a rational stabilizer element is integral at every place up to conjugacy and congruent to the identity at the chosen places above $p_0$. The norm of its trace minus $r$ is at most $(2r)^{2f}<p_0^f$. Divisibility by all the chosen primes forces trace $r$, hence the identity by archimedean unitarity. Its index
in the maximal level is $|G|$, so the class-mass formula (or
counting the free fibers of the double coset map with stabilizer
weights) gives $|G|\mu$ classes.
Each contributes the dimension of the weight representation,
which is $\delta$ by the Weyl degree formula [fultonharris, Lecture 24] and the
parameter match in the admissible Bessel system:
for a definite rank-$r$ representation of highest weight
$\lambda$, the local degree is
$\prod_{i<j}(\lambda_i-\lambda_j+j-i)/(j-i)$;
the discrete-series formal degree here has the same parameter
product at each place. Consequently
$d_T\le |G|\delta\mu$.
Multiplying (10.13) by this upper bound cancels the
denominator $\delta\mu$ in $I_*$, proving (10.3).
