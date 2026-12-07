---
type: proposition
title: "The Mellin transform of G and its poles ((I.3), (II.1))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §I.1 'Why this statistic', (I.3), p. 5; Part II, §1, (II.1), p. 30"
uses_definitions: [smoothed_prime_sum_g]
tags: [part-i, part-ii, explicit-formula]
---

# The Mellin transform of G and its poles ((I.3), (II.1))

Transcribed from the source: for $\operatorname{Re}s>1$, termwise integration gives

$$
F(s)=\int_1^\infty G(x)x^{-s-1}\,dx
=-\frac{\zeta'(s)}{s(s-1)\zeta(s)}
-\frac1{(s-1)^2}+\frac{1+\gamma}{s-1}. \tag{II.1}
$$

(The same identity is (I.3) of §I.1.) The right side continues $F$ meromorphically; $F$ is regular at $s=1$, a zero $\rho$ of $\zeta$ of multiplicity $\nu$ in the critical strip gives $F$ a simple pole of residue $-\nu/[\rho(\rho-1)]$, and the poles of $F$ in the critical strip are nonreal.

## Proof

Transcribed from the source (the passage that gives the argument):

Indeed, the transform of $(x/n-1)_+$ is $n^{-s}/[s(s-1)]$, where $v_+=\max(v,0)$. The Laurent expansion of $\zeta$ at $1$ cancels both terms of the principal part there. A zero $\rho$ of multiplicity $\nu$ in the critical strip gives $F$ a simple pole of residue $-\nu/[\rho(\rho-1)]$. The poles at $s=0$ and at the trivial zeros $-2,-4,\ldots$ lie outside the half-plane $\operatorname{Re}s>\theta$ used below. The poles in the critical strip are nonreal, since the alternating zeta series gives $\zeta(\sigma)<0$ for $0<\sigma<1$.
