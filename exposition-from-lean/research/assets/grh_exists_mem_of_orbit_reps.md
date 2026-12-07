---
type: lemma
title: "Extending a cocycle trivialisation from orbit representatives"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_z1, grh_trivialised_cocycles]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DiscreteModule.trivialisedCocycles.exists_mem_of_orbit_reps"
  module: "Lib.ClassField.GaloisCohomology.DiscreteUnits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/DiscreteUnits.lean"
  lines: "187-194"
  statement_hash: "269004d3d78c"
  proof_hash: "31849fd4ceb8"
---

## Statement

Let $`R`$ be a commutative ring, let $`G`$ be a group equipped with a topology, and let $`X`$ be a set with a left $`G`$-action. Let $`I\subseteq G`$, and let $`V`$ be an $`R`$-module with the discrete topology and a representation $`\rho`$ of $`G`$ by $`R`$-linear automorphisms such that $`(g,v)\mapsto\rho(g)v`$ is jointly continuous. Let $`\kappa`$ be an index type and $`x\colon\kappa\to X`$ a map such that $`i\mapsto G\cdot x(i)`$ is a bijection onto the set of $`G`$-orbits in $`X`$.

Let $`z\colon G\to V`$ be continuous and satisfy $`z(gh)=z(g)+\rho(g)z(h)`$ for all $`g,h\in G`$. Assume $`z(g)=0`$ for every $`g\in I`$. Given $`m\colon\kappa\to V`$, assume that for every $`i\in\kappa`$ and $`g\in G`$ with $`g\cdot x(i)=x(i)`$,
```math
z(g)=\rho(g)m(i)-m(i).
```
Then there exists a function $`f\colon X\to V`$ such that $`(f,z)`$ is a [trivialised cocycle](../definitions/grh_trivialised_cocycles.md), that is, $`(f,z)\in\widetilde Z^1_I(X,V)`$, and $`f(x(i))=m(i)`$ for every $`i\in\kappa`$. Here membership in the subgroup $`\widetilde Z^1_I(X,V)`$ of trivialised cocycles means that $`z`$ is continuous, vanishes on $`I`$, and satisfies
```math
\rho(g)f(y)=f(g\cdot y)+z(g)\qquad(g\in G,\ y\in X).
```

## Proof

Every $`y\in X`$ has the form $`s\cdot x(i)`$ for a unique $`i`$, and we put $`f(y)=\rho(s)m(i)-z(s)`$. This is independent of $`s`$: if $`s\cdot x(i)=s'\cdot x(i)`$, then $`t=(s')^{-1}s`$ fixes $`x(i)`$, and the cocycle law together with $`z(t)=\rho(t)m(i)-m(i)`$ gives $`\rho(s)m(i)-z(s)=\rho(s')m(i)-z(s')`$. Taking $`s=1`$ gives $`f(x(i))=m(i)`$, and the cocycle law gives $`f(gs\cdot x(i))=\rho(g)f(s\cdot x(i))-z(g)`$; continuity of $`z`$ and its vanishing on $`I`$ are hypotheses.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/DiscreteUnits.lean#L187-L194)

```lean
/-- Let the x_i represent the G-orbits on X, z be a 1-cocycle vanishing on I, and z(g) = g m_i −
m_i on the stabiliser of x_i. Then some φ with φ(x_i) = m_i makes (φ, z) a trivialised
cocycle. -/
lemma trivialisedCocycles.exists_mem_of_orbit_reps {V : DiscreteModule R G} {κ x} (hx :
  Bijective (Quotient.mk (orbitRel G X) ∘ x)) {z} (hz : z ∈ Z1
  V.ρ) (hI : ∀ g ∈ I, z g = 0) (m : κ → V) (h : ∀ i g, g • x i = x i → z g = V.ρ g (m i) - m i) :
  ∃ f, (f, z) ∈ V.trivialisedCocycles X I ∧ ∀ i, f (x i) = m i := by
  have := (@hx.1 · · <| sound ⟨·, ·⟩)
  choose i s e using (hx.2 ⟦·⟧ |>.imp fun _ ↦ exact ∘ symm)
  use fun y ↦ V.ρ (s y) (m (i y)) - z (s y), ⟨hz.1, fun g y ↦ by grind [mul_inv_cancel_left
    (g * s y) (s _), hz.2, mul_smul, inv_smul_smul, Module.End.mul_apply], hI⟩, by grind
```
