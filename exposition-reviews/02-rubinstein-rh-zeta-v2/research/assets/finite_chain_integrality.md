---
type: lemma
title: "Integrality of a finite chain of weighted kernels"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §6.2, 'The integrality assertion for a finite chain', p. 43"
tags: [part-ii, divisibility, theta-lifts]
---

# Integrality of a finite chain of weighted kernels

Let $S$ be a subring of a commutative ring $R$. For a chain of maps $(T_jf)(i')=\sum_{i\in I_j}h_j(i)K_j(i,i')f(i)$, suppose all $K_j(i,i')$ and the starting values belong to $S$, and that scalars $D_j\in R$ satisfy $D_jh_j(i)\in S$ for every $i$. Then every final value multiplied by $\prod_{1\le j\le m}D_j$ belongs to $S$. (Vector version: replace $S$ by a lattice at each stage and require each $K_j(i,i')$ to carry the preceding lattice into the next.)

## Proof

Transcribed from the source (the passage that gives the argument):

**The integrality assertion for a finite chain.** Let $S$ be a subring of a commutative ring $R$. Suppose all $K_j(i,i')$ and starting values belong to $S$. If scalars $D_j\in R$ satisfy $D_j h_j(i)\in S$ for every $i$, then every final value multiplied by $\prod_{1\le j\le m}D_j$ belongs to $S$. For one map this follows by moving $D_1$ into its finite sum. Applying the same argument to the already cleared values proves the statement by induction. For vector values, replace $S$ by a lattice at each stage and require each $K_j(i,i')$ to carry the preceding lattice into the next. This is the assertion stated as $\mathrm{ChainInt}$, with its vector version, in \[14\] (a statement in the archive, not used by the final theorem).

For example, on one class let the successive weights be $1/2,1/3$, the kernel entries $5,7$, and the starting value $1$. The output is $35/6$, and clearing the two weights gives $35$. At the prime $5$, two entries divisible respectively by $5^2$ and $5^3$ would give a cleared output divisible by $5^5$. In a sum the exponent can increase through cancellation. It is always at least the common lower bound on the summands. This elementary induction explains how divisibility persists. It requires separate local estimates to put significant prime powers into each kernel entry.
