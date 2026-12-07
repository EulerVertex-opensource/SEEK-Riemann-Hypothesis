---
type: conjecture
title: "Theorem G (the bound for Galois cohomology; quoted)"
status: draft
schema_version: 3
source:
  kind: paper
  paper_id: alpoge_claude_rh_zeta_v2
  location: "§III.9 §1, Theorem G, (III.254)–(III.256), p. 152"
uses_definitions: [sha_groups_and_lengths, cm_field_e]
tags: [part-iii, galois-cohomology, quoted]
---

# Theorem G (the bound for Galois cohomology; quoted)

Let $0<\varepsilon<1/52$ and for $x\ge1$ let $n(x)$ be a power of $2$ with $x^{2+8\varepsilon}\le n(x)\le2x^{2+8\varepsilon}$. There are $J\ge1$ and $X_0$ such that: for $X\ge X_0$, $Y_0=X^{1/J}$, and primes $q\equiv3\bmod8$, $d\equiv7\bmod16$ with $\frac12Y_0^{\varepsilon/5}<\log q\le Y_0^{\varepsilon/5}$, $\frac12Y_0^{\varepsilon/5}\log^2Y_0<\log d\le Y_0^{\varepsilon/5}\log^2Y_0$, $q\mid d+1$, and every odd prime $p\le Y_0^{\varepsilon/5}$ dividing $d+1$, there is $Y$ with $Y_0\le Y$, $Y^2\le X$ such that for every $x\in[Y,Y^2]$ and $E=\mathbb Q(\zeta_{4n}+\zeta_{4n}^{-1},\sqrt{-q},\sqrt{-d})$ with $n=n(x)$,

$$
\mathrm{VVle}\big(E,\lfloor x^{401}\rfloor,\sqrt b\big)\ \text{holds},\qquad b=\exp(x^\varepsilon).
$$

By a change of scale $x=\kappa x'$ ($\kappa^{2+8\varepsilon}=c_\psi$) the source passes to $\mathrm{VVle}(E,\lfloor x^{400}\rfloor,\sqrt b)$, the bound (II.63), on windows $[Z,Z^{3/2}]$, $Z=\kappa Y$.

## Motivation

Quoted from the Lean (`VWinAt` for the trivial character, proved as `vwin_of_row`); no proof is given in the paper. The announcement calls it a weakening of Vandiver's conjecture. §III.9 §4 describes the structure of its Lean proof (minus part via Bernoulli numbers, Kolyvagin/Euler-system style arguments and Poitou–Tate duality; plus part via congruences on $U(3)$ à la Ribet with modularity lifting; prismatic $F$-crystals; Iwasawa $\mu=0$), and §III.9 §6 lists steps without a known published counterpart.
