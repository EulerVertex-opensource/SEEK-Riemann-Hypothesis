---
type: lemma
title: "A complex number bounded at all 2-adic identifications is algebraic"
status: draft
source:
  kind: note
depends_on: [grh_exists_ring_equiv_extend_2]
uses_definitions: [grh_complex_to_cp]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "isAlgebraic_of_padic"
  module: "Lib.CM.Genus.QuadraticZeta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Genus/QuadraticZeta.lean"
  lines: "17"
---

## Statement

Let $`x\in\mathbb C`$ and $`c\in\mathbb R`$. Suppose that for every ring isomorphism $`\iota\colon\mathbb C\to\overline{\mathbb Q}_2`$ onto the fixed algebraic closure of $`\mathbb Q_2`$,
```math
\bigl|j_\iota(x)\bigr|_2\le c,
```
where $`j_\iota\colon\mathbb C\to\mathbb C_2`$ is the [ring homomorphism](../definitions/grh_complex_to_cp.md) $`\iota`$ followed by the canonical map $`\overline{\mathbb Q}_2\to\mathbb C_2`$. Then $`x`$ is algebraic over $`\mathbb Q`$.

## Proof

Throughout, $`\kappa_2\colon\overline{\mathbb Q}_2\to\mathbb C_2`$ is the canonical map, so $`j_\iota=\kappa_2\circ\iota`$. We use two standard facts about $`\mathbb C_2`$, the completion of $`\overline{\mathbb Q}_2`$ for the unique extension of the 2-adic absolute value. Its absolute value $`|\cdot|_2`$ is non-archimedean, and along $`\mathbb Q_2\subset\overline{\mathbb Q}_2\xrightarrow{\kappa_2}\mathbb C_2`$ it restricts to the usual 2-adic absolute value of $`\mathbb Q_2`$.

**Step 1 (reduction).** Suppose, for contradiction, that $`x`$ is not algebraic over $`\mathbb Q`$. Then no nonzero $`P\in\mathbb Q[X]`$ satisfies $`P(x)=0`$. So the evaluation map $`f=\mathrm{ev}_x\colon\mathbb Q[X]\to\mathbb C`$, $`P\mapsto P(x)`$, is an injective unital ring homomorphism, because its kernel is zero.

**Step 2 (countability).** The ring $`\mathbb Q[X]`$ is countable. It is the union over $`n`$ of the sets of polynomials of degree $`< n`$, and each of these is in bijection with $`\mathbb Q^n`$, which is countable. Let $`A\subset\overline{\mathbb Q}_2`$ be the set of elements algebraic over $`\mathbb Q`$. Then $`A=\bigcup_{0\ne P\in\mathbb Q[X]}\{w\in\overline{\mathbb Q}_2: P(w)=0\}`$. This is a countable union of finite sets, since a nonzero polynomial over a field has finitely many roots. Hence $`A`$ is countable.

**Step 3 (a transcendental element of large norm).** Choose an integer $`m\ge1`$ with $`2^m>c`$ and put $`z=2^{-m}\in\mathbb Q\subset\mathbb Q_2\subset\overline{\mathbb Q}_2`$. Then $`|\kappa_2(z)|_2=2^m`$. For every $`a\in\mathbb Z_2\subset\overline{\mathbb Q}_2`$ we have $`|\kappa_2(a)|_2\le1<2^m`$. Since the absolute value is non-archimedean, it follows that
```math
|\kappa_2(z+a)|_2=|\kappa_2(z)+\kappa_2(a)|_2=2^m>c .
```
The map $`\mathbb Z_2\to\overline{\mathbb Q}_2`$, $`a\mapsto z+a`$, is injective, and $`\mathbb Z_2`$ is uncountable: it is in bijection with $`\{0,1\}^{\mathbb N}`$ via 2-adic digits. Since $`A`$ is countable by Step 2, there is some $`a\in\mathbb Z_2`$ with $`y:=z+a\notin A`$. Thus $`y`$ is transcendental over $`\mathbb Q`$ and $`|\kappa_2(y)|_2>c`$. This is a concrete form of the density, in $`\overline{\mathbb Q}_2`$, of the complement of the countable set $`A`$, applied to the nonempty open set of elements of norm $`>c`$.

**Step 4 (cardinality).** We have $`|\mathbb C|=|\overline{\mathbb Q}_2|`$. Indeed, $`|\mathbb C|=2^{\aleph_0}`$. Also $`2^{\aleph_0}=|\mathbb Z_2|\le|\mathbb Q_2|\le|\overline{\mathbb Q}_2|`$. Conversely, every element of $`\overline{\mathbb Q}_2`$ is a root of a nonzero polynomial over $`\mathbb Q_2`$, and each such polynomial has finitely many roots. There are $`|\mathbb Q_2[X]|=2^{\aleph_0}`$ such polynomials, since $`|\mathbb Q_2|\le|\mathbb Q^{\mathbb N}|=2^{\aleph_0}`$. Hence $`|\overline{\mathbb Q}_2|\le2^{\aleph_0}\cdot\aleph_0=2^{\aleph_0}`$.

**Step 5 (an isomorphism sending $`x`$ to $`y`$).** Let $`g=\mathrm{ev}_y\colon\mathbb Q[X]\to\overline{\mathbb Q}_2`$, $`P\mapsto P(y)`$. It is a unital ring homomorphism, and it is injective because $`y`$ is transcendental over $`\mathbb Q`$ (Step 3). Now apply [extending compatible embeddings to an isomorphism from the complex field](grh_exists_ring_equiv_extend_2.md). Here $`L=\overline{\mathbb Q}_2`$ is an algebraically closed field, $`K=\mathbb Q[X]`$ is a countable commutative ring (Step 2), $`|\mathbb C|=|L|`$ (Step 4), and $`f`$ (Step 1) and $`g`$ are injective. This gives a ring isomorphism $`\iota\colon\mathbb C\to\overline{\mathbb Q}_2`$ with $`\iota(f(P))=g(P)`$ for all $`P\in\mathbb Q[X]`$. Taking $`P=X`$ gives $`\iota(x)=y`$.

**Step 6 (contradiction).** The hypothesis applied to this $`\iota`$ gives
```math
c\ \ge\ |j_\iota(x)|_2=|\kappa_2(\iota(x))|_2=|\kappa_2(y)|_2\ >\ c,
```
using Step 3 for the last inequality. This is a contradiction. Hence $`x`$ is algebraic over $`\mathbb Q`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Genus/QuadraticZeta.lean#L17-L17)

```lean
lemma isAlgebraic_of_padic {x c} (h : ∀ ι, ‖complexToCp (p := 2) ι x‖ ≤ c) : IsAlgebraic ℚ x := by
```
