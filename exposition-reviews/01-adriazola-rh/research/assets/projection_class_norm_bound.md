---
type: lemma
title: "Projection to good types and the class norm"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.4, eq. (9.10), p. 24"
depends_on: [single_kernel_norm_bound, normalized_seesaw_identity, ramified_source_generators]
uses_definitions: [admissible_datum, datum_spaces_and_maps, main_height, signed_excess, covolume_le]
tags: [part2_determinant, section9_short_forms]
---
For the generator $\phi$ of Lemma 9.2 and $z_\phi=c_{\rm ss}^{-1}\Pi\phi$, the lift satisfies the pointwise squared bound $e^{B_1}$ with $B_1=H-m\mathcal T_D+2\mathfrak g+2U$, and for $s\in G$

$$
N_\sigma(Q_s z_\phi)\le \#\{[y]\}\,|G|^4 e^{B_1}\le e^{x^{99}+B_1}. \tag{9.10}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Applying (9.9) and (9.4) to the generator of Lemma 9.2 gives the pointwise squared bound $e^{B_1}$ for $I_1(z_\phi)$, where

$$
B_1=H-m\mathcal T_D+2\mathfrak g+2U.
$$
One $U$ comes from the generator and one from the chain.

The squared norm of a target level form $F$ at $\sigma$ is

$$
\|F\|_\sigma^2=\sum_{[y]}\frac{|F(y)|_{\sigma,\mathrm w}^2}{|\operatorname{Aut}([y])|},
$$
with the sum over double cosets. The target lattice of Section 8 uses this norm on $F=\Theta_1 z$. Compatibility of the lift with good projection and translation expresses the lifted value of $Q_s z$ at $y$ as

$$
I_1(Q_s z)(y)=\sum_{t\in G}|G|e_0(t)\,I_1(z)(y\,\widetilde{ts}),
$$
where the tilde denotes the lift of the translate in the first block. The central idempotent is a sum of isotypic projectors. The character formula bounds $|G|\,|\sigma(e_0(t))|$ by the sum of the squares of their dimensions: every character value is a sum of roots of unity and the sum of dimension squares over the full regular representation is $|G|$. Thus $|\sigma(e_0(t))|\le1$. For $z=z_\phi$, taking the triangle inequality, squaring and summing over classes therefore gives

$$
N_\sigma(Q_s z_\phi)\le \#\{[y]\}\,|G|^4 e^{B_1}\le e^{x^{99}+B_1}.
 
$$
Here the inverse stabilizer weights are at most one, the class count is at most $e^{x^{30}}$, and the group order bound gives $x^{30}+4\log|G|\le x^{99}$. This is the first passage from a pointwise bound to a class norm.
