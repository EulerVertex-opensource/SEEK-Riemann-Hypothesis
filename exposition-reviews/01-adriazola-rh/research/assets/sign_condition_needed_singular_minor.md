---
type: example
title: "The sign condition in the singular-minor bound cannot be dropped"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.4, p. 36"
depends_on: [singular_minor_mass_bound]
uses_definitions: []
tags: [part2_determinant, section10_spreading]
---
There is a finite group $\Gamma$ with a real function $\beta$ of positive type (not pointwise nonnegative), a representation in $\mathrm{GL}_4(\mathbb F_2)$ and injective frame maps $A_0,A_1:\mathbb F_2^2\to\mathbb F_2^4$, with all vector and covector stabilizer masses $0$ (so $Y_0=0$), for which the inequality (10.12) fails ($4\le0$).

## Proof

Construction from the source:

The sign condition is necessary in the general statement. Let $S_3$ act on
$\mathbb F_2^4$ by permuting the first three coordinates, and take its sign
character as $\beta$. This one-dimensional character is of positive type.
Every vector and covector stabilizer contains a transposition, because two of
its first three coordinates agree. All their signed masses vanish. Set
$j=2$, choose $\operatorname{im} A_0=V=\langle e_1,e_2+e_4\rangle$,
and choose $A_1$ so that $\ker A_1^t=(12)V$.
The minor is singular exactly when $gV\cap(12)V\ne0$.
Comparing the three nonzero vectors of each plane gives
$g=1,(12),(123),(132)$. Their signs sum to two, whereas the total signed
mass is zero. With $Y_0=0$, the claimed inequality without the sign
condition would read $4\le0$.
