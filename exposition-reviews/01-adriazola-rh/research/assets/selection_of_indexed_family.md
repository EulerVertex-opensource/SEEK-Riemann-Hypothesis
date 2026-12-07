---
type: lemma
title: "Selection of one indexed family"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.7, eq. (10.14), p. 41"
depends_on: [short_forms_and_index, spreading_theorem_b]
uses_definitions: [datum_spaces_and_maps, m_fold_twist_and_integrality]
tags: [part2_determinant]
---
Under the hypotheses of Theorems A and B, let $t\subseteq G$ be the translate set of Theorem B and $\mathcal S$ the short set of Theorem A. There are $y_i=P_{g_i}\phi_i$ with $g_i\in t$, $\phi_i\in\mathcal S$ ($1\le i\le n$), forming a basis of $F_t=\sum_{g\in t}P_g(S)$, with

$$
(1-4/b^2)d_T\le n=\dim F_t\le d_T,\qquad 0<d_T\le 2n. \tag{10.14}
$$
Each $\phi_i$ is integral and satisfies the shortness bound for every translate and conjugation, so the same witnesses meet both clauses of Theorem A for the family $y$.

## Proof

By Theorem 9.1, $\mathcal S\subset\mathcal I$ spans $S$.
Fix the translate set $t$ obtained above. Linearity gives

$$
F_t=\sum_{g\in t}P_g(S)
=\operatorname{span}_{\mathbb C}\bigcup_{g\in t}P_g(\mathcal S).
$$
Successively choose an element of this union outside the span of the
elements already chosen until their span equals $F_t$. Its finite
dimension ensures that the procedure ends. Retain a preimage and a
translate for each of the resulting basis vectors:

$$
y_i=P_{g_i}\phi_i,\quad g_i\in t,\quad \phi_i\in\mathcal S,\quad
1\le i\le n,\qquad (1-4/b^2)d_T\le n=\dim F_t\le d_T . \tag{10.14}
$$
Since $1-4/b^2\ge 1/2$ and $d_T>0$, this gives $n>0$ and
$d_T\le2n$. Each chosen preimage belongs to the integral lattice
and satisfies the shortness bound for every translate and conjugation.
Consequently the same witnesses meet both clauses of
Theorem 9.1 for the family $y$.
