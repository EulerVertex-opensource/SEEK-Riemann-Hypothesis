---
type: example
title: "Worked example: Taylor coefficients of the lemniscate sine"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.3, (II.42)–(II.44), p. 44"
uses_definitions: [lemniscate_taylor_coefficients_a_n]
tags: [part-ii, example, lemniscate, numerical]
---

# Worked example: Taylor coefficients of the lemniscate sine

Let $s(z)$ be the inverse near $0$ of $t\mapsto\int_0^t(1-u^4)^{-1/2}du$ and $A_j=s^{(j)}(0)$. Then $s(0)=0$, $s'(0)=1$, $(s')^2=1-s^4$, $s''=-2s^3$, and

$$
A_{j+2}=-2\sum_{a+b+c=j}\frac{j!}{a!\,b!\,c!}A_aA_bA_c ,
$$

with $A_j=0$ unless $j\equiv1\bmod4$ (from $s(iz)=is(z)$). For example $A_5=-12$, $A_9=3024$, $A_{17}=21224560896=2^8\,3^6\,7^2\,11\,211$. At $j=201$ the valuations at $3,7$ are $75,29$ (computed). The source uses this to show that these numbers are too large by a factor $2$ in the leading term for (M) (defect (D3)).

## Proof

Transcribed from the source (the passage that gives the argument):

Let $s(z)$ be the inverse near $0$ of $t\mapsto\int_0^t(1-u^4)^{-1/2}\,du$, and let $A_j=s^{(j)}(0)$. The lemniscate curve $y^2=1-x^4$ has the symmetry $(x,y)\mapsto(ix,y)$ fixing the origin $(0,1)$. This yields complex multiplication by $\mathbb Z[i]$. Differentiating the inverse function gives
$$
s(0)=0,\quad s'(0)=1,\quad (s')^2=1-s^4,\quad s''=-2s^3. \tag{II.42}
$$
 The product rule gives an integer recursion, with $A_0=0,A_1=1$,
 $$
 A_{j+2}=-2\!\sum_{a+b+c=j}\frac{j!}{a!\,b!\,c!}\,A_a A_b A_c. \tag{II.43}
 $$
  For $j=3$, only $(1,1,1)$ contributes, giving $A_5=-12$. For $j=7$ there are three permutations of $(5,1,1)$, giving $A_9=-2\cdot3\cdot42\cdot(-12)=3024$. Uniqueness of the series solution gives $s(iz)=is(z)$, so only indices $j\equiv1\bmod4$ can contribute. The exact computation gives
 $$
 A_{17}=21224560896=2^8\,3^6\,7^2\,11\,211 . \tag{II.44}
 $$
  The primes $3,7,11$ remain prime in $\mathbb Z[i]$. Their exponents are $6,2,1$; the model in section 2 predicts the respective leading terms $17\cdot3/8$, $17\cdot7/48$, $17\cdot11/120$. At the split primes $5,13$ the exponents here are zero. At $j=201$ the computed valuations at $3,7$ are $75,29$. These valuations are computed, not proved in general; section 2 proves the bound only for its model series.

There is a quantitative gap between this example and (II.14). At $j=101$ the contribution to $\log|A_j|$ from inert primes at most $j$ is $167.67$ out of $306.77$. At $j=121$ it is $203.58$ out of $388.67$. The density calculation explains the scale: $\sum_{p\le j,\ p\equiv3\bmod4}(\log p)/p\sim\tfrac12\log j$, so the model exponents $j/p$ at these primes give about $\tfrac12 j\log j$. The main inequality (M) requires agreement even to the term proportional to $j$. So the numbers $A_j$ cannot serve in (M): they are too large by a factor $2$ in the leading term (defect (D3) of §I.3).
