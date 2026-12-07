---
type: lemma
title: "Class and pair multiplicities in the reciprocal-discriminant count"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.3, \"Class and pair multiplicities\", p. 92"
depends_on: [sublattice_weight_at_level_prime]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f3_expansion_by_links]
tags: [appendix, appendix_f_open_cell]
---
Write $h=\varrho+1$, $H_0=b^{h^3f}$ and $\tau=b^{kf/4}$. Assume a free source level (so the classes have equal quotient measure) whose row quotient has size $Y\ge(N^k/b)^f$, and that the translated class lattice is identified by a rational unitary isometry with the kernel of the corresponding row in $\Lambda$ modulo $\mathfrak n$. Then, at the fitted scales, the sum of $d(B)^{-k}$ over classes and their eligible lattices is at most $\#\{c\}\tau^{j+1}/N^{kf}$.

Suppose moreover that each near pair determines a common label and a rank-$(k-j)$ common lattice of discriminant at most $H_0$ contained in both term lattices, with pair discriminant equal to the discriminant of the common lattice, and that at fixed first class, label and such lattice there are at most $b^{2000h^6(j+1)f}$ possible terms (the second class counted as part of the term). If $j\le h^3$ and $k\ge512000h^9$, then

$$
\sum_{\text{pairs of corank }j}d^{-k}\le C_p\tau^{j+2},\qquad C_p=\#\{\text{labels}\}\#\{c\}/N^{kf}.
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For a free source level the classes have equal quotient measure.
Suppose its row quotient has size $Y\ge(N^k/b)^f$, and the translated
class lattice is identified by a rational unitary isometry with the
kernel of the corresponding row in $\Lambda$ modulo $\mathfrak n$.
Integrate the uniform row bound of Lemma F.2
over the compact adelic quotient with probability measure. Right
translation preserves the measure, so division by $Y$ bounds the
average over classes. At the fitted scales

$$
b^f H_0^{2\varrho+6}2^k\le\tau,\qquad
N^f(200fk\delta_E)^{f(k+1)}\le\tau .
$$
For the first comparison use $k\le f$, $b\ge2$ and
$2+h^3(2\varrho+6)\le k/4$. For the second use $N\le b^{60h}$,
$(200fk\delta_E)^{1000}\le b$ and $60h+(k+1)/1000\le k/4$.
Consequently the sum of $d(B)^{-k}$ over classes and their eligible
lattices is at most $\#\{c\}\tau^{j+1}/N^{kf}$.

Finally suppose each near pair determines a common label and a rank-$(k-j)$
common lattice of discriminant at most $H_0$ contained in both term lattices, with pair discriminant
equal to the discriminant of the common lattice. The single-term estimate
needed is that, at fixed first class, label and such lattice, there are at
most $b^{2000h^6(j+1)f}$ possible terms, counting the second class as
part of the term. Thus the number of ordered pairs in a fibre is at most
the square of this bound. For $j\le h^3$ and $k\ge512000 h^9$ that square
is at most $\tau$. Summing over labels and multiplying by the preceding
class sum gives $C_p\tau^{j+2}$, where
$C_p=\#\{\text{labels}\}\#\{c\}/N^{kf}$.
This proves the reciprocal-discriminant reduction in §10.5
given the indicated fitting data and single-term multiplicity. The use of this
bounded-discriminant count for all the near pairs requires the geometric
bound $d\le H_0$ in addition to $j\le h^3$; the source derives these together
in the gauge comparison. The local
cell-rank and gauge estimates that bound the weights of individual pairs
are separate inputs. The
row count,
subspace sum and
pair estimate
specify the same normalizations.
