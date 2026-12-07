---
type: definition
title: "Union of inertia groups above a set of finite places"
status: draft
depends_on: [grh_fin_place, grh_closure_place, grh_is_place_over_2, grh_inertia_group]
uses_definitions: [grh_closure_place, grh_fin_place, grh_inertia_group, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "inertiaAbove"
  module: "Lib.ClassField.Local.ArtinMapAtPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Local/ArtinMapAtPlace.lean"
  lines: "38-39"
  statement_hash: "799a5ddaa130"
  proof_hash: "830a286c9288"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a field equipped with a $`K`$-algebra structure on $`\Omega`$ given by $`\iota\colon K\to\Omega`$. Write $`\mathcal O_K`$ for the ring of integers of $`K`$. Let $`S`$ be any subset of $`\Sigma_f(K)`$, [the height-one spectrum](./grh_fin_place.md) of $`\mathcal O_K`$. For each finite place $`v`$, write $`\mathfrak p_v`$ for its corresponding nonzero prime ideal.

A [valuation subring](./grh_closure_place.md) $`A\subseteq\Omega`$ [lies over](./grh_is_place_over_2.md) $`v`$ if, for every $`x\in\mathcal O_K`$, the multiplicative valuation associated with $`A`$ satisfies $`v_A(\iota(x))<1`$ if and only if $`x\in\mathfrak p_v`$. Here $`x`$ is viewed in $`K`$ when applying $`\iota`$. The [inertia subgroup](./grh_inertia_group.md) $`I_A`$ consists of the $`K`$-algebra automorphisms $`g`$ of $`\Omega`$ such that $`g(A)=A`$ and $`g(x)-x\in\mathfrak m_A`$ for every $`x\in A`$, where $`\mathfrak m_A`$ is the maximal ideal of $`A`$.

The definition gives the following subset of $`\mathrm{Aut}_K(\Omega)`$:

```math
\bigcup_{v\in S}\ \bigcup_{A\text{ lies over }v} I_A=\{g\in\mathrm{Aut}_K(\Omega)\mid \exists v\in S,\ \exists A\text{ a valuation subring of }\Omega,\ A\text{ lies over }v\ \land\ g\in I_A\}.
```

The quantifier over valuation subrings includes $`\Omega`$ itself, with the trivial valuation. For $`S=\varnothing`$ the defining set is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Local/ArtinMapAtPlace.lean#L38-L39)

```lean
/-- The union of the inertia groups in Gal(Ω/K) of all valuation subrings of Ω lying over a
prime of the set S of primes of K. -/
def inertiaAbove (S : Set (FinPlace K)) :=
  {g | ∃ v ∈ S, ∃ A : ClosurePlace, IsPlaceOver A v ∧ g ∈ inertiaGroup Gal(Ω/K) A}
```
