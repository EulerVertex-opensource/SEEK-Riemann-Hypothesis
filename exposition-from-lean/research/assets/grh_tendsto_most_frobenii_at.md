---
type: lemma
title: "Convergence of continuous functions along the Frobenius filter at a Galois element"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_most_frobenii_at, grh_frobenius_datum, grh_most_frobenii]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "tendsto_mostFrobeniiAt"
  module: "Lib.ClassField.Chebotarev.FrobeniusFilter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Chebotarev/FrobeniusFilter.lean"
  lines: "63-65"
  statement_hash: "342af48c847b"
  proof_hash: "afafc6e4c897"
---

## Statement

Let $`E`$ be a number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Give $`G=\mathrm{Gal}(\Omega/E)`$ its given topology. Let $`X`$ be a topological space, let $`g\in G`$, and let $`f:G\to X`$ be continuous.

Write $`D_E=\mathsf{Frob}(E)`$ for the set of [Frobenius data](../definitions/grh_frobenius_datum.md) $`(w,A,s)`$. Here $`w`$ is a finite place of $`E`$, viewed as a nonzero prime ideal of $`\mathcal O_E`$, and its residue field has prime cardinality $`q_w`$. The valuation subring $`A`$ of $`\Omega`$ lies over $`w`$, meaning that an element of $`\mathcal O_E`$ has image in the maximal ideal $`\mathfrak m_A`$ exactly when it belongs to $`w`$. The element $`s\in G`$ is a geometric Frobenius at $`A`$, meaning that $`s^{-1}`$ stabilizes $`A`$ and $`s^{-1}(x)-x^{q_w}\in\mathfrak m_A`$ for every $`x\in A`$. Let $`\pi:D_E\to G`$ send $`(w,A,s)`$ to $`s`$.

A subset $`S\subseteq D_E`$ belongs to the [filter](../definitions/grh_most_frobenii.md) $`\mathcal F_E`$ of most Frobenius data if every nonempty open set $`V\subseteq G`$ contains a nonempty open subset $`O\subseteq V`$ such that, for all but finitely many finite places $`w`$ of $`E`$, every datum $`(w,A,s)\in D_E`$ with $`s\in O`$ belongs to $`S`$. Write $`\mathcal N(y)`$ for the neighborhood filter of $`y`$ and let $`\mathcal F_{E,g}`$ be the [filter of most Frobenius data tending](../definitions/grh_most_frobenii_at.md) to $`g`$,

```math
\mathcal F_{E,g}=\mathcal F_E\wedge\mathrm{comap}(\pi,\mathcal N(g)).
```

Then $`f\circ\pi`$ tends to $`f(g)`$ along $`\mathcal F_{E,g}`$. Equivalently, $`\mathrm{map}(f\circ\pi,\mathcal F_{E,g})\le\mathcal N(f(g))`$.

## Proof

Since $`\mathcal F_{E,g}\le\mathrm{comap}(\pi,\mathcal N(g))`$, the map $`\pi`$ tends to $`g`$ along $`\mathcal F_{E,g}`$. Composing with the continuity of $`f`$ at $`g`$ gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Chebotarev/FrobeniusFilter.lean#L63-L65)

```lean
lemma tendsto_mostFrobeniiAt {X g} [TopologicalSpace X] (f : _ → X) (h :
  Continuous f := by fun_prop) : Tendsto (f ·.frob) (mostFrobeniiAt E g) (𝓝 (f g)) :=
  (h.tendsto g).comp (by simp [tendsto_iff_comap])
```
