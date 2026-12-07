---
type: lemma
title: "Field, class-number and group-order bounds"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix D.4, \"Field and class counts\", pp. 78-79"
depends_on: []
uses_definitions: [admissible_datum]
tags: [appendix, appendix_d_finite]
---
On the scales of an [admissible datum](../definitions/admissible_datum.md): $q_1\le x^{23/2}$; $E$ embeds in the cyclotomic field of conductor $C=q_1d\le x^{13}$ with root discriminant at most $C$;

$$
\log h_E\le(n_E+1)n_E\log(2C)\le x^{28},
$$
and

$$
\log N_0\le x^{28}+22 n_E L\le x^{30}.
$$
and $\log G_0\le x^{32}$, where $N_0$ is the number of chosen-level rank-one classes and $G_0$ the product of the orders of $\mathrm{GL}_{rt}$ ($t=5r$) over the residue fields at the chosen places.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument (cites Hilbert's Theorem 90 [milneCFT, II, Corollary 1.23]):

The elementary field-size bounds can be taken directly from the
parameterization. With tower exponent $s\ge1$, the root order is
$q_1=q_0\,3^{\lfloor\log_3s\rfloor+5}2^s$, where $2^s=m^{22}$,
$s\le32\log x$, $m\le2\sqrt{x}$, and $q_0,d\le\log x$.
Thus $q_1\le 2^{36}x^{11}(\log x)^2\le x^{23/2}$; the latter
inequality follows from $\log x\ge100\log L$ and
$\log L\ge64\cdot10^{12}$.
The field $E=\mathbb Q(\sqrt{-d},\zeta_{q_1})$ has
degree $n_E=2f\le2q_1$ and embeds in the cyclotomic field of
conductor $C=q_1d\le x^{13}$. Here the quadratic field is contained
in the $d$-th cyclotomic field by the quadratic Gauss sum
($d\equiv3\bmod4$). The discriminant formula for cyclotomic fields
gives root discriminant at most $C$; the relative discriminant
formula gives the same upper bound for the subfield $E$.

Minkowski's ideal-class bound gives an integral ideal of norm
$k_0\le B=2^{n_E}|\operatorname{disc}E|$ in every class.
An ideal $I$ of norm $k_0$ contains $(k_0)$; the ideal
$I/(k_0)$ in $\mathcal O_E/(k_0)$ is principal, since this
ring is a product of quotients of DVRs. Hence $I=(k_0,a)$ and
there are at most $k_0^{n_E}$ choices of $a\bmod k_0$. We obtain

$$
\log h_E\le(n_E+1)n_E\log(2C)\le x^{28}.
$$
Let $N_0$ be the number of chosen-level classes of the rank-one
unitary group of $E/E^+$. The map from finite ideles of $E$
to the norm-one finite ideles given by $z\mapsto z/\bar z$ is
onto. Locally this is Hilbert's Theorem 90 [milneCFT, II, Corollary 1.23] (at a split pair, take
$(z,1)$). At an unramified nonsplit place one can make an antecedent
a unit by multiplying by a power of a base-field uniformizer,
so one obtains a finite idele. For the quadratic local assertion
one may explicitly take the antecedent $1+y$ for a norm-one
$y\ne-1$, and a nonzero element of trace zero for $y=-1$.
The image of $E^\times$ is rational and an integral unit idele
congruent to $1$ modulo $M\mathcal O_E$ maps into the chosen
level: it reduces to $1$ at each chosen place above $p_0,p_1$.
Thus the ray class group modulo $M\mathcal O_E$ surjects onto
the indicated unitary class quotient. Its order is at most
$h_E|(\mathcal O_E/M)^\times|\le h_E M^{n_E}$. In particular

$$
\log N_0\le x^{28}+22 n_E L\le x^{30}.
$$
Finally, at the chosen places the group defining $G_0$ is a
product of $\operatorname{GL}_{rt}$ over residue fields,
$t=5r$. At all chosen places over $p_i$ the sum of residue
degrees is at most $n_E$. Counting all matrices gives
$\log G_0\le (rt)^2 n_E\log M\le x^{32}$, since
$rt\le45x^{10}$, $n_E\le2x^{23/2}$, and $L\le x^{1/100}$.
These estimates also apply to every finite sum of prime valuations
of the three integers with logarithmic weights.
