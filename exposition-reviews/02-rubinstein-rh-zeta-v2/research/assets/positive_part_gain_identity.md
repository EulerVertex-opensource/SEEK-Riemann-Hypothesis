---
type: lemma
title: "Charging capped terms produces the positive parts (a/p^h - w_h)_+"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.4, (II.46)–(II.47), p. 45"
tags: [part-ii, divisibility]
---

# Charging capped terms produces the positive parts (a/p^h - w_h)_+

For an inert prime $p$ let $\gamma_p=p/(p^2-1)=\sum_{h\ \text{odd}}p^{-h}$. If a local expansion of derivative order $a$ supplies a valuation lower bound $\gamma_pa-\sum_hi_h-D_0$, and the nonvanishing terms have $0\le i_h\le\min(a/p^h,w_h)$ for odd $h$, then the gain is at least

$$
\sum_{h\ {\rm odd}}\left(a/p^h-\min(a/p^h,w_h)\right)-D_0=\sum_{h\ {\rm odd}}(a/p^h-w_h)_+-D_0 .
$$

## Proof

Transcribed from the source (the passage that gives the argument):

For an inert prime $p$, write $\gamma_p=p/(p^2-1)=\sum_{h\ge1,\ h\ {\rm odd}}p^{-h}$. Suppose a local expansion of derivative order $a$ supplies a valuation lower bound $\gamma_p a-\sum_h i_h-D_0$, where $D_0$ is a loss, and the nonvanishing terms have
$$
0\le i_h\le \min(a/p^h,w_h)\qquad (h\ {\rm odd}). \tag{II.46}
$$
 Then the gain after charging these terms is at least
 $$
 \sum_{h\ {\rm odd}}\left(a/p^h-\min(a/p^h,w_h)\right)-D_0
 =\sum_{h\ {\rm odd}}(a/p^h-w_h)_+-D_0. \tag{II.47}
 $$
  The first bound $p^hi_h\le a$ is a degree bound. The second is supplied by column and minor capacities in the translated weight data. For example $p=3$, $a=81$, $w_h=2$ gives $25$ at $h=1$, $1$ at $h=3$, and zero thereafter. Obtaining all these bounds together is the arithmetic content. In the source the factorial valuations in the polynomial substitution give the initial lower bound, other terms have to be paid for, and a local lattice index must also be subtracted. \[19, 21\]
