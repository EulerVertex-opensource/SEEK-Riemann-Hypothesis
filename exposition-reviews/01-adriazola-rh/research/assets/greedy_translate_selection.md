---
type: lemma
title: "Greedy selection of translates with a cardinality bound"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.2, eqs. (10.5)-(10.6), p. 32"
depends_on: [translate_from_two_hs_estimates]
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [part2_determinant, section10_spreading]
---
Assume the conclusion (10.4) of the Hilbert–Schmidt translate lemma for every $F\subset Y_T$, with $\epsilon=(8b^2)^{-1}$. Then there is a finite set $t\subseteq G$ with

$$
\begin{aligned}|t|d_X&\le\tfrac52(1+\log(1/(16\epsilon)))d_T
\le5d_T\log(1+2b^2),\\
\dim\sum_{g\in t} B_g(X)&\ge(1-16\epsilon)d_T
=(1-2/b^2)d_T.\end{aligned} \tag{10.5, 10.6}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

If $c=d_T-\dim F>16\epsilon d_T$, apply (10.4)
to $F$. The map to $Y_T/F$ induced by $B_g$ has kernel
$B_g^{-1}F$; therefore

$$
\dim(F+B_g(X))-\dim F
\ge (\tfrac12(1-\alpha)-\tfrac32\epsilon)d_X
\ge \tfrac25(1-\alpha)d_X.
$$
Indeed $\tfrac12-\tfrac3{32}=\tfrac{13}{32}>\tfrac25$.
Write $\lambda=2d_X/(5d_T)>0$. Starting with $F=0$, the first
step is possible, and its gain cannot exceed $d_T$, so $\lambda\le1$.
At each step where the codimension exceeds $16\epsilon d_T$, a
translate reduces it to at most $(1-\lambda)c\le e^{-\lambda}c$.
Such a translate cannot have been selected previously (the gain is
positive). Stop if the threshold is reached, otherwise use at most

$$
j=\left\lceil\lambda^{-1}\log(1/(16\epsilon))\right\rceil
$$
steps. After $j$ steps the missing share is at most
$e^{-j\lambda}\le16\epsilon$; stopping earlier also suffices.
Since $j\lambda\le1+\log(1/(16\epsilon))$, the set $t$
so obtained satisfies simultaneously

$$
\begin{aligned}
|t|d_X&\le\tfrac52(1+\log(1/(16\epsilon)))d_T
 \le5d_T\log(1+2b^2),\\
 \dim\sum_{g\in t} B_g(X)&\ge(1-16\epsilon)d_T
 =(1-2/b^2)d_T.
\end{aligned}
$$

For the second inequality of (10.5), use
$1/(16\epsilon)=b^2/2\le1+2b^2$ and
$\log(1+2b^2)\ge1$. The argument works for the stated dimension
ratios; no implicit rounding of the number of translates is used.
