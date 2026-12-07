---
type: lemma
title: "Lemma 6 of III.5 (the top radius)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §5, Lemma 6, (III.93)–(III.94), p. 91"
tags: [part-iii, divisibility]
---

# Lemma 6 of III.5 (the top radius)

Let $A\ge0$, $c_j\ge0$ for odd $j\ge1$, and $J\ge1$ odd. There is $\omega\ge\ell^{-J}$ with

$$
A\omega+\sum_{\substack{j\ \mathrm{odd}\\ j<J}}c_j(1-\ell^j\omega)_+\le\sum_{\substack{j\ \mathrm{odd}\\ j<J}}\min\Big(c_j,\frac A{\ell^j}\Big)+\frac A{\ell^J},
$$

and consequently

$$
A(\gamma-\omega)-\sum_{\substack{j\ \mathrm{odd}\\ j<J}}c_j(1-\ell^j\omega)_+\ge\sum_{\substack{j\ \mathrm{odd}\\ j<J}}\Big(\frac A{\ell^j}-c_j\Big)_++\sum_{\substack{j\ \mathrm{odd}\\ j>J}}\frac A{\ell^j}.
$$

If $J=\infty$ and only $j$ with $\ell^j\le A$ occur, the same choice (with $\omega=0$ if no $j_0$) gives $\sum_{j\ \mathrm{odd}}(A/\ell^j-c_j)_+$.

## Proof

Transcribed from the source:

*Proof.* Let $j_0$ be the least odd $j<J$ with $c_j\ge A/\ell^j$, and $j_0=J$ if there is none. Take $\omega=\ell^{-j_0}$. On the left of (III.93) the terms with $j\ge j_0$ vanish, and each term with $j<j_0$ is at most $c_j=\min(c_j,A/\ell^j)$. The term $A\omega=A/\ell^{j_0}$ equals $\min(c_{j_0},A/\ell^{j_0})$ if $j_0<J$, and is the last term on the right if $j_0=J$. For (III.94) use $\gamma A=\sum_{j\ \mathrm{odd}}A/\ell^j$ and $x-\min(c,x)=(x-c)_+$. 
