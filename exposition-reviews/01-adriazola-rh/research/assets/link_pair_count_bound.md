---
type: lemma
title: "Pairs with equal and unequal links"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.5, \"Pairs with equal and unequal links\", p. 38"
depends_on: [sublattice_weight_at_level_prime, class_pair_multiplicity_reduction]
uses_definitions: [admissible_datum, datum_spaces_and_maps, spreading_filling_data, hypothesis_f2_near_pair_lattice, hypothesis_f3_expansion_by_links]
tags: [part2_determinant, section10_spreading]
---
Let $\tau=b^{kf/4}$, let $C_p>0$ be the pair-count scale of the filling, and for a pair of near representatives $\gamma,\gamma'$ let $d$ be the pair discriminant, $j=k-\dim_E(\text{common link})$ its corank, $G_\gamma$ the level gauge and $H_\gamma$ the cell-rank moment. Assume:

- (geometric input) for parameters $\eta,D',B>0$, the product of the two term sizes of a pair of corank $j$ is at most
$$
\frac{B}{\tau^{j+2}C_p d^k}
\quad\text{whenever}\quad
(d\eta)^2\le G_\gamma G_{\gamma'},\quad
D'\ge\max(H_\gamma,H_{\gamma'}),\quad
\tau^{j+6}D'/\eta^k\le B ;
$$
- (individual term sizes) the gauge and cell-rank bounds on the individual term sizes;
- (reciprocal-discriminant count) $\sum_{\text{pairs of corank }j}d^{-k}\le\tau^{j+2}C_p$ for every $j$;
- the number of coranks is at most $h^3+1\le\tau$ ($h=\varrho+1$).

Then, with the factor $\nu^2$ from the two amplitude majorants:

- for pairs in the same nonzero-discriminant link, taking $j\le1$, $\eta=z$ and $D'=I_*$, where $z$ is a positive integer with $z\le\operatorname{meetNorm}(g)$ on the set of reductions considered (as in F2), the contribution is at most $\nu^2\tau^8I_*/z^k=\nu^2(b^{2f}/z)^kI_*$;
- for the remaining pairs (including the whole square of the zero-discriminant block), taking the budget $B=I_0/\tau^{10}$, the contribution is at most $\nu^2\tau B\le\nu^2b^{-kf}I_0$.

## Proof

Source argument; the source notes the gauge and cell-rank bounds on individual term sizes are also required:

A block squared is bounded by the corresponding sum over ordered
pairs of terms. For a pair in the same nonzero-discriminant link,
its first representative determines both the reduction and the
link, so summing all link squares incurs no extra multiplicity.
For the remaining terms expand the square after partition into the
nonzero-discriminant link blocks and one zero-discriminant block.
Keep the squares of the former and bound the remaining products by
the products of the term sizes, including the entire square of the
zero-discriminant block. The factor from two amplitude majorants
is $\nu^2$ in either case.

For the arithmetic count let $d$ be the pair discriminant,
$j=k-\dim_E(\mathrm{common\ link})$, $\tau=b^{kf/4}$, and
$C_p>0$ the pair-count scale of the filling. The geometric
inputs bound the product of term sizes by

$$
\frac{B}{\tau^{j+2}C_p d^k}
\quad\text{if}\quad
(d\eta)^2\le G_\gamma G_{\gamma'},\quad
D'\ge\max(H_\gamma,H_{\gamma'}),\quad
\tau^{j+6}D'/\eta^k\le B .
$$
Here $G_\gamma$ is the level gauge and $H_\gamma$ the cell-rank
moment, both for the indicated near representative. The
reciprocal-discriminant count is
$\sum_{\text{pairs of corank }j}d^{-k}\le\tau^{j+2}C_p$.
There are at most $h^3+1\le\tau$ coranks, so summation gives
$\tau B$. For equal links one has $j\le1,\ \eta=z,\ D'=I_*$:
the result is $\tau^8 I_*/z^k=(b^{2f}/z)^k I_*$.
For the other pairs the required bound on the budget is
$B=I_0/\tau^{10}$, giving $\tau B\le b^{-kf}I_0$.
Section F.3 proves the weighted lattice count and reduces the
pair count to the one-term multiplicity over a prescribed lattice.
The gauge and cell-rank bounds on individual term sizes are also required.
