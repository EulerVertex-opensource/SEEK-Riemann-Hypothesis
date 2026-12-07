---
type: example
title: "Example (the multiplicative group)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Example, p. 234"
uses_definitions: [formal_group_def]
tags: [part-iii, lemniscate, illustration]
---

# Example (the multiplicative group)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

$F(X,Y)=X+Y+XY=(1+X)(1+Y)-1$ is a formal group law over $\mathbb Z$, with $l(X)=\log(1+X)=\sum_{n\ge1}(-1)^{n-1}X^n/n$ and $e(z)=e^z-1=\sum_{n\ge1}z^n/n!$. Here $[p](X)=(1+X)^p-1\equiv X^p$ modulo $p$: the height is $1$ at every prime. The logarithm has the denominator $p^j$ at the degree $p^j$, and the exponential has the denominators $n!$, with $v_p(n!)=\sum_{h\ge1}\lfloor n/p^h\rfloor$ by Legendre's formula: the factorial of §I.2. Multiplying the coefficient of $z^n$ by $n!$, as an $n$th derivative does, gives $1$. There is no divisibility left.
