---
type: proposition
title: "Precision needed for completing the determinant family"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Proposition 12.3, pp. 55-56"
depends_on: [short_forms_and_index, admissible_data_every_scale, determinant_comparison_theorem_c, auxiliary_spanning_set, translate_from_two_hs_estimates, greedy_translate_selection, ramified_restriction_loss, chain_height_bound, auxiliary_scalar_height, signed_determinant_comparison, main_height_nonnegative]
uses_definitions: [permissible_pair, admissible_datum, determinant_bound_d, signed_excess, hypothesis_c_aux_auxiliary_path]
tags: [part2_determinant]
---
Fix the permissible parameters and $0<\eta<1/100$. Work at the scales
of Theorem 3.1 for sufficiently large integer $x$.
Suppose $d_X>0$. Retain the shortness and index conclusions of Theorem A,
the restriction bound (10.7), and the pairing and chain-height
estimates used in Theorem C. Assume the auxiliary spanning estimates
of §11.5, including the bound $x^{99}+x^{202}b^2$
there for the logarithm of the conjugate squared norm after projection.
Set

$$
e=\frac{1}{32b x^{202}} .
$$
In (10.2) replace $5b^{-4}$ by $e$, and in
(10.3) replace $9b^{-4}$ by $e$. If both inequalities hold
for the same normalized map, then $m\mathcal T_D\le fa(\log b)^5$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The projected lower bound with $Z=X$ gives $d_T>0$. If $F$ is a
subspace of the good target and $\alpha=\dim F/d_T$, the trace
average in §10.1 gives some translate with projected trace
at most $d_X\sqrt{\alpha(1+e)}\le d_X(1+\alpha+e)/2$.
Applying the lower estimate to the inverse image of $F$ loses
at most $ed_X$, so (10.4) holds with $\epsilon=e$.
The greedy argument of §10.2 stops at codimension at
most $16e d_T$ and uses a set $t$ with

$$
|t|d_X\le \tfrac52\bigl(1+\log(1/(16e))\bigr)d_T
\le5\log(1+2b^2)d_T .
$$
Indeed $x^{202}\le b$ eventually because $\log b>x^\eta$.
Restricting to $S$ costs at most $5b^{-8}\log(1+2b^2)d_T$
more dimensions by (10.7). This cost is at most
$d_T/(2b x^{202})$ for large $b$, since $x^{202}\le b$.
The short-vector basis extraction therefore produces an independent
family of size $n$ with $n'=d_T-n\le d_T/(b x^{202})$.

Apply the block determinant argument of §11.6 to this
family before its last rank estimate. The original columns contribute
$c+2\Delta$. Each added column costs at most $x^{99}+x^{202}b^2$
at infinity by §11.5 and at most $b$ at the finite
places by (11.15). Together with (11.12)
the height inequality reads

$$
0\le c+2\Delta+n'(x^{99}+x^{202}b^2+b)+d_T(b+V-H).
$$
The cost of the added columns divided by $d_T$ is at most
$b+x^{-103}/b+x^{-202}\le V$ eventually, since
$V=f x b(\log b)^4$. Also $b\le V$, so $d_T(H-3V)\le c+2\Delta$.
The cardinality bound for $t$ gives the index budget (12.3),
and $n\ge d_T/2$. Substitution of (12.2) and the sign
$H\ge0$ prove (D) by (12.4).
