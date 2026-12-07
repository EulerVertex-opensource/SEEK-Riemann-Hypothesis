---
type: lemma
title: "Varying a local condition"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Lemma G.1, p. 101"
depends_on: []
uses_definitions: []
tags: [appendix]
---
Let $C$ have finite length over $O$, and let $A,B:C\to(O/\pi^h)^d$ be linear.
There is a set of at most $d$ elements of $k$ such that for every $a\in O$
outside those residue classes,

$$
\lambda_O\ker(aA-B)\ \leq \lambda_O\{z\in\ker A:Bz\in A(C)\}.
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Put $C'=\sum_{u\in O}\ker(uA-B)$. On each summand $Bz=A(uz)$, so
$B(C')\subseteq A(C')$. Let $L$ be the inverse image of $A(C')$ in $O^d$.
It is free of rank at most $d$. Write $p:L\twoheadrightarrow A(C')$ for reduction.
By freeness lift $p$ to $s:L\to C'$ through $A$, then lift $Bs$ through $p$
to an endomorphism $U$ of $L$. Thus $(aA-B)s=p(a-U)$. Away from the roots
in $k$ of the characteristic polynomial of $U\bmod\pi$, $a-U$ is invertible.
Consequently $(aA-B)(C')$ contains $A(C')$. Subtracting the image lengths
from $\lambda_O C'$ bounds the length of the kernel on $C'$ by
$\lambda_O(C'\cap\ker A)$. The entire kernel of $aA-B$ belongs to $C'$,
and $B(C')\subseteq A(C)$. This proves the assertion.
