---
type: lemma
title: "Integral lifts at opposed identifications pair integrally"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11, eq. (11.1), p. 42"
depends_on: [final_class_stabilizers_trivial]
uses_definitions: [admissible_datum, datum_spaces_and_maps, m_fold_twist_and_integrality, covolume_le, index_le]
tags: [part2_determinant, section11_lower_determinant]
---
For an allowed twist $\eta$ and $\bar\iota=\iota\circ\mathrm{conj}$,

$$
u\in\mathcal L_{\eta,\bar\iota},\ v\in\mathcal L_{\eta,\iota}
\quad\Longrightarrow\quad
|\langle u,v\rangle|_\iota\le1. \tag{11.1}
$$
At the trivial twist the class-sum metric is $G_{\rm cl}=I_{\rm classes}\otimes G_W$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Here is the local calculation for one term of this sum.
Let $F$ be the integral embedding of the Weyl module into its
column tensors with orthonormal filling basis. A row of $F$ is the
expansion of the product of minors for that filling in the standard
tableau basis. Standard fillings give linearly independent columns.
Cauchy--Binet gives $F S(a)=M(a)F$, where $S$ is the Schur action
and $M$ the tensor of the exterior-power matrices. Thus the positive
integral Gram matrix $G_W=F^tF$ satisfies
$G_WS(a)=S(a^t)^tG_W$, since $M(a^t)=M(a)^t$. Each determinant
character in the actual weight has the same value on $a^t$ and $a$,
so the relation holds for the full weight action $\pi$.

At a representative $g$, let $a$ be the tuple of its matrices for
$\iota$. The component of $g^{-1}$ for $\bar\iota$ is $a^t$, by
unitarity. For vectors integral at the opposed identifications,
$x=\pi(a^t)\bar\iota(u(g))$ and
$y=\pi(a^{-1})\iota(v(g))$ have integral coordinates by the gauge
definition. Their pairing $x^tG_W y$ equals
$\bar\iota(u(g))^tG_W\iota(v(g))$ by the transpose relation.
It is integral. The class weights are one, so summation gives

$$
 u\in\mathcal L_{\eta,\bar\iota},\ v\in\mathcal L_{\eta,\iota}
 \quad\Longrightarrow\quad
 |\langle u,v\rangle|_\iota\le1.
$$
The same class sum at the trivial twist has metric
$G_{\rm cl}=I_{\rm classes}\otimes G_W$, giving the squared conjugate norm
in (8.3). We use the single matrix from (8.2) at each identification.
