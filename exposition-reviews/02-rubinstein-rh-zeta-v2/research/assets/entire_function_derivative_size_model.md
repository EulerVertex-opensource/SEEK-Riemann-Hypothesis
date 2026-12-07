---
type: lemma
title: "Size of a derivative of a function of Gaussian growth"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.6, first paragraph, p. 49; §III.4 'The model', (III.35)–(III.37), p. 71"
tags: [part-ii, size]
---

# Size of a derivative of a function of Gaussian growth

Let $f$ be entire with $|f(z)|\le S\,e^{|z|^2/2}$ for all $z$, $S>0$. Then $|f^{(a)}(0)|\le S\,a!\,(e/a)^{a/2}$ for $a\ge1$, and if $f^{(a)}(0)\ne0$,

$$
\log|f^{(a)}(0)|^2\le a\log a-a+2\log S+O(\log(a+1)).
$$

## Proof

Transcribed from the source:

*Proof.* By Cauchy's formula on the circle $|z|=r$, $|F^{(n)}(0)|\le n!\,S\,e^{r^2/2}r^{-n}$. Take $r=\sqrt n$. The second form follows from Stirling's formula, $\log n!=n\log n-n+O(\log(n+1))$. 
