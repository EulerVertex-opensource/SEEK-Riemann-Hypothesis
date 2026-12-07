---
type: theorem
title: "Theorem III.3.2 (the set T, by a random choice)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.3, Theorem III.3.2, (III.33)–(III.34), pp. 70–71"
uses_definitions: [good_orbit_pattern]
tags: [part-iii, columns, combinatorics]
---

# Theorem III.3.2 (the set T, by a random choice)

Standing hypotheses of §III.3: $x$ is large, $0<\varepsilon<\frac1{52}$, and $n$ is an integer with $x^{2+8\varepsilon}\le n\le2x^{2+8\varepsilon}$. Let $A=\mathbb Z/n\mathbb Z$, $\delta_1=x^{-\varepsilon/8}$, $L_b>0$, $K=\lceil8(4+8\varepsilon)/\varepsilon\rceil$ and $r=K+1$. There are $C_b$ and $x_0$ such that for $x\ge x_0$: let $L_2\le L_b$; let $\mathcal P$ be a finite set of primes, and for $p\in\mathcal P$ let $h_p\in A$ have order $n_p\ge x^{\varepsilon/4}$; for each $p$ and each coset of $\langle h_p\rangle$ fix a base point $b$; for $t\in A$ let $W_p(t,T)=\{0\le i<n_p:\ b+ih_p\in T\}$, $b$ being the base point of the coset of $t$. Then there is $T\subset A$ with

$$
\tfrac12\delta_1n\le|T|\le2\delta_1n\qquad\text{and}\qquad
\sum_{p\in\mathcal P}\frac{\log p}p\,\#\{t\in T:\ W_p(t,T)\text{ is not good}\}
\le4C_bx^{-2}\,\delta_1n\sum_{p\in\mathcal P}\frac{\log p}p .
$$

## Proof

Transcribed from the source:

*Proof.* Choose $T$ at random: each element of $A$ belongs to $T$ independently with probability $\delta_1$. (For Dirichlet characters other than the trivial one the source uses two different probabilities, $\delta_1$ and $\frac34\delta_1$, on different cosets. For $\zeta$ there is one coset.)

*Size.* $|T|$ has mean $\delta_1n$ and variance at most $\delta_1n$.

*One orbit.* Fix $p$ and $t$, write $n'=n_p$, and condition on $t\in T$. The other points of the orbit remain independent. We bound the probability that $W=W_p(t,T)$ is not good.

(G1) fails only if some window of length $L_2$ contains $K$ points other than $t$. For one window this has probability at most $\binom{L_2}K\delta_1^K\le L_b^Kx^{-K\varepsilon/8}\le L_b^Kx^{-(4+8\varepsilon)}$. There are $n'$ windows.

(G2). A given tile not containing $t$ is marked with probability at least
$$
\big((1-\delta_1)^u\big)^{3r+1}\Big(\big\lfloor\tfrac u2\big\rfloor\delta_1(1-\delta_1)^{u-1}\Big)^{3r}\ge10^{-(6r+1)}, \tag{III.34}
$$
 since $u\delta_1$ is between $1$ and $1.01$. Among $M_0+1$ consecutive tiles at most one contains $t$; the other $M_0$ are disjoint, hence independent. The probability that none is marked is at most $(1-10^{-(6r+1)})^{M_0}\le x^{-(5+8\varepsilon)}$. There are at most $n'$ starting tiles. (Here and for (G1), (G3) one needs $L_2\le n'$ and $G'=(M_0+5)\ell\le n'$, so that windows and runs of tiles do not wrap around; this holds for large $x$ because $n'\ge x^{\varepsilon/4}$, $L_2\le L_b$ and $\ell\le2(6r+1)x^{\varepsilon/8}$.)

(G3) fails only if some window of length $G'$ contains $N_1$ points other than $t$; then it contains $j=N_1-1$ such points. Since $j\ge6eG'\delta_1$, the probability of the latter is at most $\binom{G'}{j}\delta_1^j\le(eG'\delta_1/j)^j\le6^{-j}$, which is at most $x^{-(5+8\varepsilon)}$. There are $n'$ windows.

Since $n'\le n\le2x^{2+8\varepsilon}$, the three bounds add up to at most $C_bx^{-2}$. So the expected number of $t\in T$ with $W_p(t,T)$ not good is at most $C_bx^{-2}\delta_1n$, for every $p$.

*Choice.* We may assume $\mathcal P$ is not empty. Let $V=(|T|-\delta_1n)^2/(2\delta_1n)$ and let $\mathcal B$ be the left side of the inequality of the theorem divided by four times its expected upper bound $C_bx^{-2}\delta_1n\sum_p\frac{\log p}p$. Then $\mathbb E(V)\le\frac12$ and $\mathbb E(\mathcal B)\le\frac14$. So some $T$ has $V+\mathcal B\le1$. For it $\mathcal B\le1$, which is the second assertion, and $\big||T|-\delta_1n\big|\le\sqrt{2\delta_1n}\le\frac12\delta_1n$, which gives the first. 
