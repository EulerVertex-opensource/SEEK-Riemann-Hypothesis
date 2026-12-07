---
type: lemma
title: "Generators of the ramified source"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Lemma 9.2, p. 19"
depends_on: [short_basis_at_free_level]
uses_definitions: [datum_spaces_and_maps, m_fold_twist_and_integrality, main_height, hypothesis_aloc_weyl_model, hypothesis_aloc_seesaw_kernels, hypothesis_aloc_small_and_marked_primes, hypothesis_aloc_level_prime, ramified_source_operators, b0_short_form]
tags: [part2_determinant]
---
The forms $R\psi$ for $\psi\in\mathcal V_0$ span $S$. Each belongs to $\mathcal I$ and satisfies $|R\psi(u)|_{\sigma,\mathrm w}^2\le e^U$ for every $u,\sigma$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

$S_w(1-T_w)=0$ gives $R(X)\subset S$. Conversely $r_0-S_w=\sum_i(1-T_w^i)$ is divisible by $1-T_w$ in the commutative algebra of translations. On $S$ it acts by $r_0$. Hence $r_0^f S\subset R(X)$ and $R(X)=S$. Applying $R$ to the spanning set gives the assertion about its image.

Each $T_w$ acts by an integral adelic translation and preserves the integral gauge. Thus $(1-T_w)\psi$ is integral. If both terms have pointwise norm at most $\sqrt{B_0}$ after conjugation, their difference has squared norm at most $4B_0$. Iterating over $f$ places multiplies the bound $e^U/4^f$ by $4^f$. For a form in $S$ the resulting finite-place integrality is precisely membership of $\mathcal I$.
