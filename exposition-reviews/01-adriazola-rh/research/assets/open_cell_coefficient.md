---
type: lemma
title: "The coefficient in the open-cell estimate"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.5, \"The coefficient in the open-cell estimate\", pp. 39-40"
depends_on: [hermitian_genus_mass_ratio, filling_scalar_comparison, additive_sieve_error_bound, common_entry_sieve_iteration]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f6_open_reduction_moment]
tags: [part2_determinant, section10_spreading]
---
For a fixed vector choice at the places in $T$, take a finite
collection of nonzero open link blocks. The source's open-cell
parametrization assigns to each block a last entry $t'$, a
representative $\sigma$ in its floor group (the subgroup used in
the unipotent double-coset parametrization), and integral positions
with the prescribed fixer. It requires
$|t'|_v^2>N^2$ at every infinite place. With the first
$\varrho$ entries ranging over the finite entry set, the block
equals the sum of cut amplitudes of the double cosets represented
by $w(p,t')\sigma$, with $w(p,t')$ the Weyl representative
for this entry list. The class pair, reduction, and $\sigma$
determine the block, since $\sigma$ determines the link. Thus one
may sum squares without a labeling multiplicity.

Write $S_{\rm bl}$ for the sum of the block norm squares and
$R_{k-1}>0$ for the filling's normalizing constant at predecessor
rank. The Siegel estimate after grouping the blocks by $t'$ is

$$
R_{k-1}^2 S_{\rm bl}\le(1+b^{-6})C_{\rm S} Z.
$$
Here $C_{\rm S}$ is the scaled Siegel constant and $Z$ sums,
over distinct last entries and pairs of heads, the real part of the
product of archimedean band-limit kernels times the local
last-entry density divided by the intermediate group's mass ratio.
The Gram identity at fixed $t'$ supplies the kernel in this estimate.
For the intermediate group implementing the vector fixers, the
required sieve bound is

$$
Z\le\left(\prod_{j=0}^{\varrho}C_{{\rm Pois},j}\right)
\left[
\left(\prod_{v}\frac{1+b^{-10}}{\deg_v}\right)
\frac{1+b^{-6}}{b^{6k|T|}}+
b^{2403(\varrho+1)^9 f}C_{\rm dec}
\right],
$$
where $C_{{\rm Pois},j}$ are the stage Poisson constants,
$\deg_v$ are the local Bessel degrees, and $C_{\rm dec}$ is
the filling decay constant. In particular the sieve contributes one
factor $1+b^{-6}$ for the entire fixer set $T$, including $T=\varnothing$.

Under the measure and level identifications of Appendix F.1 these give F6: $\mathcal E(K_T\cap\text{open})\le(1+b^{-4})b^{-6k|T|}I_*\nu^2$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Under the measure and level identifications of §F.1, the scalar calculation there bounds the displayed right side times
$(1+b^{-6})C_{\rm S}$ by
$R_{k-1}^2(1+b^{-4})b^{-6k|T|}I_*\nu^2$.
Divide by $R_{k-1}^2$ and take the supremum over finite collections
of nonnegative summands to get F6. Section F.6 gives the rational parametrization.
The fitted Gram/Siegel estimate, remaining local transform estimates and
identification of the measures are needed in §F.7--F.8. The
formal open-cell bound
has leading coefficient $1+b^{-4}$ when $T=\varnothing$.
For $T\ne\varnothing$ it has the additional factor $b^{-6k|T|}$.
