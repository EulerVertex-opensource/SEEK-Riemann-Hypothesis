---
type: lemma
title: "Mass missed by the good idempotent"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.4, p. 35"
depends_on: [good_type_identity_coefficient]
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [part2_determinant, section10_spreading]
---
With $\eta=(1+M_0+2r)/q$ and $M_0=q_2$,

$$
(1-e_i^{\rm pr})(1)\le1-(1-\eta)^f+
\exp[-f/(2r(2r\log q+1))]\le f\eta+b^{-9}\le b^{-8}/2.
$$
under the scale checks $0\le\eta\le1$, $f\ge 2r(2r\log q+1)\,9\log b$ and $f\eta+b^{-9}\le b^{-8}/2$. The tensor product $e_0=e_0^{\rm pr}\otimes e_1^{\rm pr}$ acts as $Q$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

There are $q^r$ monic polynomials of degree $r$; at most
$(1+M_0)q^{r-1}$ have forbidden roots. A nonsquarefree
polynomial is $p^2h$ with monic $p,h$ and $\deg h<r$;
for each possible degree of $h$ at most $q^{r-1}$ such
products occur. Hence the weighted count of allowed ones is
at least $1-\eta$, where $\eta=(1+M_0+2r)/q$.
There are $\varphi(q^r-1)/r$ primitive polynomials: a primitive
element cannot lie in a proper subfield and has an orbit of
size $r$ under Frobenius.
For an integer $u$ with $j$ distinct prime divisors, the
$i$-th smallest prime divisor is at least $i+1$, giving
$\varphi(u)/u\ge\prod_{i=1}^j i/(i+1)=1/(j+1)$;
also $2^j\le u$. Consequently
$u\le\varphi(u)(1+2\log u)$. With weight $w_q$ for each monic polynomial, the count of nonprimitive polynomials is at most
$\exp[-1/(2r(2r\log q+1))]$.
Taking the product of weighted counts over all $f$ fields
and subtracting the tuples with no primitive polynomial gives

$$
(1-e_i^{\rm pr})(1)\le1-(1-\eta)^f+
   \exp[-f/(2r(2r\log q+1))]\le f\eta+b^{-9}\le b^{-8}/2.
$$

The last two inequalities are the scale checks
$0\le\eta\le1$, $f\ge 2r(2r\log q+1)\,9\log b$ and
$f\eta+b^{-9}\le b^{-8}/2$. The tensor product
$e_0=e_0^{\rm pr}\otimes e_1^{\rm pr}$ acts as $Q$.
