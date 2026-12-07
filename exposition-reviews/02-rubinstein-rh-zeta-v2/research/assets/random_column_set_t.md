---
type: theorem
title: "Theorem III.3.2 (the set T, by a random choice)"
status: deprecated
schema_version: 3
source:
  kind: paper
  paper_id: alpoge_claude_rh_zeta_v2
  location: "§III.3, Theorem III.3.2, (III.33)–(III.34), pp. 70–71"
uses_definitions: [good_orbit_pattern]
tags: [part-iii, columns, combinatorics]
---

# Theorem III.3.2 (the set T, by a random choice)

Let $A=\mathbb Z/n\mathbb Z$, $\delta_1=x^{-\varepsilon/8}$, $L_b>0$, $K=\lceil8(4+8\varepsilon)/\varepsilon\rceil$ and $r=K+1$. There are $C_b$ and $x_0$ such that for $x\ge x_0$: let $L_2\le L_b$; let $\mathcal P$ be a finite set of primes, and for $p\in\mathcal P$ let $h_p\in A$ have order $n_p\ge x^{\varepsilon/4}$; for each $p$ and each coset of $\langle h_p\rangle$ fix a base point $b$; for $t\in A$ let $W_p(t,T)=\{0\le i<n_p:\ b+ih_p\in T\}$. Then there is $T\subset A$ with

$$
\tfrac12\delta_1n\le|T|\le2\delta_1n\qquad\text{and}\qquad
\sum_{p\in\mathcal P}\frac{\log p}p\,\#\{t\in T:\ W_p(t,T)\text{ is not good}\}
\le4C_bx^{-2}\,\delta_1n\sum_{p\in\mathcal P}\frac{\log p}p .
$$

## Proof

Source, §III.3: choose $T$ at random with each element in $T$ independently with probability $\delta_1$. Conditioned on $t\in T$, (G1) fails with probability $\le n'L_b^Kx^{-(4+8\varepsilon)}$; a tile is marked with probability $\ge10^{-(6r+1)}$ (III.34), so (G2) fails with probability $\le n'x^{-(5+8\varepsilon)}$; (G3) fails with probability $\le n'6^{-j}$. These add to $\le C_bx^{-2}$. With $V=(|T|-\delta_1n)^2/(2\delta_1n)$ and $\mathcal B$ the normalised bad sum, $\mathbb E(V+\mathcal B)\le\frac34$, so some $T$ has $V+\mathcal B\le1$.
