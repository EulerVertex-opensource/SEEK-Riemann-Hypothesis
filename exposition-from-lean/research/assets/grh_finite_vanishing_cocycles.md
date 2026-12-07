---
type: lemma
title: "Finiteness of cyclotomic-character cocycles with prescribed vanishing"
status: draft
source:
  kind: note
depends_on: [lib_hermite_minkowski_unramified_outside_s, grh_finite_unramified_cocycles]
uses_definitions: [grh_vanishing_cocycles, grh_places_dividing]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "finite_vanishingCocycles"
  module: "Lib.Cyclotomic.Kolyvagin.ComponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/ComponentBound.lean"
  lines: "209-216"
  statement_hash: "73ca9c417d38"
  proof_hash: "c97d1f7e3167"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and give $`G=\mathrm{Gal}(\Omega/\mathbb Q)`$ its profinite topology. For a positive integer $`d`$, let $`G_d=\mathrm{Gal}(\Omega/\mathbb Q(\zeta_d))`$ be the subgroup fixing every $`d`$th root of unity in $`\Omega`$. For a set $`T`$ of finite places of $`\mathbb Q`$, let $`I(T)`$ be the union of the inertia subgroups in $`G`$ of all valuation subrings of $`\Omega`$ lying over a place in $`T`$. Here a valuation subring lies over a finite place $`v`$ when its maximal ideal contracts to the prime ideal of $`v`$ in $`\mathbb Z`$. Write $`S_l`$ for the set of finite places whose prime ideals contain $`l`$, and take its complement $`S_l^c`$ among the finite places of $`\mathbb Q`$.

Let $`O`$ be a commutative ring, let $`M`$ be a finite $`O`$-module with additive abelian group structure, and let $`n,N,l\in\mathbb N`$, where $`N\ne 0`$ and $`l`$ is prime. Let $`\chi:G\to O^\times`$ be a homomorphism and let $`s\subseteq G`$. Suppose that for every $`g\in G_{Nl^n}`$ and every $`y\in M`$, one has $`\chi(g)\cdot y=y`$, where a unit acts by its underlying scalar in $`O`$. Suppose also that $`G_N\cap I(S_l^c)\subseteq s`$.

Then there are only finitely many locally constant maps $`f:G\to M`$ satisfying $`f(gh)=f(g)+\chi(g)\cdot f(h)`$ for every $`g,h\in G`$ and $`f(g)=0`$ for every $`g\in s`$.

## Proof

Let $`G`$ act on $`M`$ through $`\chi`$, by $`g\cdot y=\chi(g)y`$, and give $`M`$ the discrete topology. This action is $`O`$-linear, and it is continuous because every element of the open subgroup $`G_{Nl^n}`$ acts trivially, so all stabilizers are open. For maps $`G\to M`$, locally constant is the same as continuous. Let $`T`$ be the finite set of finite places of $`\mathbb Q`$ dividing $`Nl`$.

Let $`f`$ be a locally constant map satisfying the cocycle identity and vanishing on $`s`$. Let $`v\notin T`$, let $`A`$ be a valuation subring of $`\Omega`$ lying over $`v`$, and let $`i\in I_A`$. Since $`v\nmid N`$, we have $`|N|_A=1`$ by the valuation of natural numbers at a place over $`v`$, so $`\bar\chi_N(i)=1`$ by the cyclotomic character modulo $`N`$ on inertia, that is, $`i\in G_N`$. Since $`v\nmid l`$, $`v\in S_l^c`$ and $`i\in I(S_l^c)`$. Hence $`i\in G_N\cap I(S_l^c)\subseteq s`$ and $`f(i)=0`$.

So every such $`f`$ is a continuous cocycle that vanishes on the inertia groups of all valuation subrings lying over places outside $`T`$. By [finiteness of unramified cocycles](grh_finite_unramified_cocycles.md), applied with $`K=\mathbb Q`$, the ring $`O`$ and the module $`M`$, there are only finitely many such cocycles.

The linked finiteness statement is the cohomological form of [Hermite–Minkowski finiteness](../library/neukirch_algebraic_number_theory/assets/lib_hermite_minkowski_unramified_outside_s.md) in this project; the only change here is that the cocycles are described by their vanishing on $`s`$, which contains all inertia groups at places away from $`Nl`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/ComponentBound.lean#L209-L216)

```lean
lemma finite_vanishingCocycles [Finite M] (h : ∀ g : cycloGalGroup (N * l ^ n), ∀ {y : M},
  (χ g).1 • y = y) (hs : ↑(cycloGalGroup N) ∩ inertiaAbove (placesDividing ℚ l)ᶜ ⊆ s) :
  Finite (vanishingCocycles χ M s) := have := discreteTopology_bot
  let : TopologicalSpace M := ⊥; let := MulAction.compHom M χ; (selmerZ1.finite_unramified_cocycles
      (.of (charRep ..) (continuousSMul_iff_stabilizer_isOpen.2 fun _ ↦ Subgroup.isOpen_mono
      (h ⟨·, ·⟩) Fact.out).1) ((finite_natCast_mem N).union (placesDividing ℚ l).toFinite)).subset
      fun _ ⟨a, b, _⟩ ↦ ⟨⟨a.continuous, b⟩, by simp_all [inertiaAbove, Set.subset_def]; grind
      [IsPlaceOver.valuation_natCast_eq_one_iff, cycCharMod_of_mem_inertiaGroup]⟩
```
