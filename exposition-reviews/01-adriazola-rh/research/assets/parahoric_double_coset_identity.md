---
type: lemma
title: "A parahoric double-coset identity"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix C.3, eq. (C.2), p. 73"
depends_on: []
uses_definitions: []
tags: [appendix, appendix_c_trace]
---
Fix a group-algebra representative $a$ of $T e_c$. Choose a split
place $v$ away from $w,\bar w$, the finite support of the level, and
all nonintegral components of the finitely many elements occurring in
$a$. There are infinitely many split places. At $v$ cut $K$ to the
inverse image of the stabilizer $J$ of the first coordinate line in
$\mathrm{GL}_r(\mathbb F_q)$. Write $E_0$ for averaging over the full
local compact and $A$ for the action of the part of $a$ away from $v$
on this finer level. On the range of $E_0$, $A$ is precisely the old
action of $a$ because the removed components are integral.
Let $P,Q$ denote the unnormalized double-coset operators for
$\operatorname{diag}(\varpi,1,\ldots,1)$ and its inverse at level $J$.
They commute with $A$, and $Q=P^*$ since the inverse double cosets
have the same degree $q^{r-1}$.

Then for every $J$-fixed vector $u$,

$$
PP^*u=q^{r-2}\{u+(q^r-1)E_0u\}. \tag{C.2}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Here is the local count. The right cosets for $P$ are indexed by
linear forms $\xi$ with $\xi(e_1)=1$, and those for $Q$ by columns
whose first coordinate is $1$. Representatives are the inverse lift of
the identity with first row replaced by $\xi$, times the diagonal matrix,
and the inverse diagonal matrix times a lift of the identity with first
column replaced by the column, respectively. Multiplying cancels the two
diagonal matrices. For fixed $\xi$ the resulting column $z$ ranges
once over $\xi(z)=1$, since the first row of the row matrix is $\xi$.
The resulting translate of a $J$-fixed vector $u$ depends only on the
line of $z$; write it $u_z$. For $z=e_1$ the count is $q^{r-1}$,
for other multiples of $e_1$ it is zero, and for $z$ off the first
line it is $q^{r-2}$ by two independent affine equations. Since
$\sum_{z\ne0}u_z=(q^r-1)E_0u$, we obtain *[the display that follows in the source is the one stated above]*
