---
type: lemma
title: "Preservation of tameness under an intertwining ring homomorphism"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_tame_at_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsTameAtLevel.of_map"
  module: "Lib.GaloisRep.Hilbert90.TameDescent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Hilbert90/TameDescent.lean"
  lines: "77-79"
  statement_hash: "2615e59a5d7c"
  proof_hash: "0d44bf8a9185"
---

## Statement

Let $`R`$ and $`B`$ be commutative rings, let $`\sigma\colon R\to R`$ and $`\theta\colon B\to B`$ be ring endomorphisms, and let $`p\in\mathbb N`$ and $`m\in R`$. Suppose $`\sigma`$ is [tame](../definitions/grh_is_tame_at_level.md) of order $`p`$ at level $`m`$. For every ring homomorphism $`f\colon R\to B`$ satisfying $`f\circ\sigma=\theta\circ f`$, if $`\theta^p=\mathrm{id}_B`$, then $`\theta`$ is tame of order $`p`$ at level $`f(m)`$.

Here powers of endomorphisms are iterates, with zeroth power the identity. For a commutative ring $`A`$, an endomorphism $`\alpha\colon A\to A`$ is tame of order $`p`$ at level $`a\in A`$ when $`\alpha(a)=a`$, there exists $`e\in A`$ such that $`a\mid\bigl(\sum_{j=0}^{p-1}\alpha^j(e)-1\bigr)`$, $`\alpha^p=\mathrm{id}_A`$, $`0< p`$, and for every $`i\in\mathbb N`$ with $`0< i< p`$ and every prime ideal $`P`$ of $`A`$, the condition $`\alpha^i(x)-x\in P`$ for all $`x\in A`$ implies $`a\in P`$. The sum is over the natural numbers $`j< p`$, with the empty sum equal to zero.

## Proof

Applying $`f`$ to the conditions for $`\sigma`$ gives those for $`\theta`$: $`\theta(f(m))=f(\sigma(m))=f(m)`$, and with $`e'=f(e)`$ the element $`\sum_j\theta^j(e')-1=f\bigl(\sum_j\sigma^j(e)-1\bigr)`$ is divisible by $`f(m)`$, while $`\theta^p=\mathrm{id}_B`$ is assumed and $`0< p`$ is inherited. If $`P\subseteq B`$ is prime with $`\theta^i(y)-y\in P`$ for all $`y`$, then $`f^{-1}(P)`$ is a prime ideal of $`R`$ containing every $`\sigma^i(x)-x`$, so $`m\in f^{-1}(P)`$ and $`f(m)\in P`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Hilbert90/TameDescent.lean#L77-L79)

```lean
lemma of_map (f : R →+* B) (hf : Semiconj f σ θ) : θ ^ p = 1 → IsTameAtLevel θ p (f m) :=
    (⟨by rw [← hf, t.1], t.2.1.imp' f fun _ ↦ (by simpa [hf.iterate_right ..] using map_dvd f ·), ·,
    t.2.2.2.imp_right (fun P _ _ ↦ · · · (P.comap f) (by simp_all [hf.iterate_right ..]))⟩)
```
