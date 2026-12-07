---
type: lemma
title: "Restriction at the block embedding and the branching denominator"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.3, pp. 22-23"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [part2_determinant, section9_short_forms]
---
Restricting the last form at the block embedding $Y_m\hookrightarrow X_m$ multiplies the squared norm bound by at most $\exp(x^{70}-(Aa-fmh_0)\log N)$. The integral branching intertwiner $B$ has highest coefficient $c$ times the product of the two Weyl kernels for the kept and shortened columns, where $c$ is the hook number of the diagram below the top $k-1$ rows, with $1\le c\le l^{3l}$, $l=fn_m^2\,\mathrm{gap}$, and satisfies $\|B\xi\|\le c\|\xi\|$; the data scales give $6l\log l\le x^{70}$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Write $e_\tau$ for the difference of the total weights at $X_m$ and $Y_m$. Summing the branch weights gives $\sum_\tau e_\tau=Aa-fmh_0$. The branch map at the block embedding is an integral matrix times $\prod_\tau\tau(\bar\pi_N)^{-e_\tau}$. The squared modulus of this scalar is $N^{-\sum e_\tau}$ since $\pi_N\bar\pi_N=N$. The squared operator norm of the integral branching matrix is at most $e^{x^{70}}$ by the branch estimate. Restricting the last form at the block embedding $Y_m\hookrightarrow X_m$ therefore multiplies the squared norm bound by at most $\exp(x^{70}-(Aa-fmh_0)\log N)$.

The special feature of the branching matrix is the size of its denominator. Separate the columns at each place into those which keep their height and those which lose their bottom box. If their counts are $u_h,v_h$, the output has $u_h+v_{h+1}$ columns of height $h$, up to the determinant powers at full height. The prescribed interlacing has $u_h=0$ for $h<k$. In the extremal filling of the output diagram the top $k-1$ rows can therefore be wedged on unchanged (with the usual cap at the rank). The signed product of its minors after a row permutation is the product of the two Weyl kernels for the kept and shortened columns. The integral Weyl straightening identity clears this polynomial by the hook number $c$ of the diagram below those rows. If $l$ bounds the number of output boxes in columns of height at least $k$ and below the rank, the hook estimate gives $1\le c\le l^{3l}$. Large strings of low columns contribute no boxes to this estimate. Coefficient extraction in the integral polynomial identity supplies the intertwiner $B$ with highest coefficient $c$ times that product of kernels.

For the norm estimate the two minor identities associated with this construction realize the Gram matrix of the output evaluation vectors as that of ordinary tensor vectors $m(y)$, and give
$\langle v(y),B\xi\rangle=\langle m(y),c E\xi\rangle$, where $E$ embeds the input isometrically in that tensor space. Evaluation vectors at nonsingular arrays span by polynomial identity. Writing $B\xi=\sum_y a_yv(y)$ gives $\|B\xi\|^2=\|\sum a_y m(y)\|^2=\langle\sum a_y m(y),cE\xi\rangle$, hence $\|B\xi\|\le c\|\xi\|$. For these diagrams take $l=fn_m^2\,\mathrm{gap}$: there are at most $n_m$ contributing heights, at most $\mathrm{gap}$ columns at each such height and place, and at most $n_m$ boxes per column. The data scales give $6l\log l\le x^{70}$. This proves the asserted numerical bound from the integral straightening, hook and tensor identities. Those identities are the representation-theoretic input to this use of $\mathsf A_{\rm loc}$.
