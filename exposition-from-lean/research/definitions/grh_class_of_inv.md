---
type: definition
title: "Chosen additive map from rational invariants to second cohomology"
status: draft
depends_on: [grh_is_class_of_inv, grh_h2, grh_cyclic_class, grh_qz_carry, grh_ord_rat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "classOfInv"
  module: "Lib.ClassField.Places.LocalDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/LocalDefs.lean"
  lines: "78-78"
  statement_hash: "dbfd1de3a1ea"
  proof_hash: "0191712a8ebc"
uses_definitions: []
---

## Statement

Let $`\Gamma`$ be a group equipped with a topology, let $`K`$ and $`\Omega`$ be fields with a $`K`$-algebra structure on $`\Omega`$, let $`\Gamma`$ act on $`\Omega`$ by ring automorphisms, and let $`A\subseteq\Omega`$ be a valuation subring. Write $`M=\Omega^\times`$ additively, equip it with the discrete topology, and give it the action induced by the action on $`\Omega`$. Write $`H^2(\Gamma,M)`$ for the [second continuous cohomology](grh_h2.md), the additive group of continuous $`2`$-cocycles modulo those that are coboundaries of continuous $`1`$-cochains. Here the cocycle identity for $`f\colon\Gamma\times\Gamma\to M`$ is $`f(gh,k)=f(g,hk)-f(g,h)+g\cdot f(h,k)`$, and the coboundary of $`c\colon\Gamma\to M`$ is $`(g,h)\mapsto g\cdot c(h)-c(gh)+c(g)`$.

We write $`\mathrm{inv}_A^{-1}\colon\mathbb Q/\mathbb Z\to H^2(\Gamma,M)`$ for a chosen additive homomorphism $`b`$ such that $`b`$ is an [inverse invariant map](grh_is_class_of_inv.md) at $`A`$, the condition described below. If any such homomorphism exists, the chosen one satisfies the condition. If none exists, $`\mathrm{inv}_A^{-1}`$ is an unspecified additive homomorphism $`\mathbb Q/\mathbb Z\to H^2(\Gamma,M)`$.

The condition requires $`b`$ to be injective. It also requires that for every continuous character $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$, with discrete target, that vanishes on the inertia subgroup of $`A`$, for every $`\varphi\in\Gamma`$ satisfying the Frobenius condition below, for every $`w\in M^\Gamma`$, and for every $`n\in\mathbb Z`$, the equality $`\mathrm{ord}_A(w)=n`$ in $`\mathbb Q`$ implies

```math
\delta\chi\cup w=n\,b(\chi(\varphi)).
```

The multiple on the right is taken in the additive cohomology group. The [cyclic class](grh_cyclic_class.md) $`\delta\chi\cup w`$ on the left is represented by the cocycle $`(g,h)\mapsto\mathrm{carry}(\chi(g),\chi(h))\,w`$, where $`\mathrm{carry}`$ is the integer-valued [carry](grh_qz_carry.md) on $`\mathbb Q/\mathbb Z`$. The Frobenius condition is that $`\varphi`$ stabilizes $`A`$ and $`\varphi\cdot x-x^{q_A}`$ lies in the maximal ideal of $`A`$ for every $`x\in A`$, where $`q_A`$ is the cardinality of the residue field of the valuation ring induced on $`K`$ by $`A`$, with $`q_A=0`$ for an infinite residue field. The inertia subgroup is defined by the same condition with exponent $`1`$.

Here $`\mathrm{ord}_A`$ is the [rational order](grh_ord_rat.md), itself a chosen additive homomorphism $`f\colon M\to\mathbb Q`$. Its defining condition requires that for every $`\pi\in K^\times`$ that is a uniformiser for $`A`$, every $`x\in M`$, every $`m\in\mathbb N`$, and every $`a\in\mathbb Z`$, one has

```math
\lvert x^\times\rvert_A^m=\lvert\pi\rvert_A^a
\quad\Longleftrightarrow\quad
m f(x)=a,
```

where $`\lvert\cdot\rvert_A`$ is the valuation of $`A`$, $`x^\times`$ denotes $`x`$ viewed multiplicatively, and on $`K`$ the valuation $`\lvert\pi\rvert_A`$ is the valuation of $`A`$ restricted to $`K`$. The choice of $`f`$ is an unspecified additive homomorphism if its condition has no solution.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/LocalDefs.lean#L78-L78)

```lean
/-- A chosen additive map ℚ/ℤ → H²(Γ, Ω^×) with the property `IsClassOfInv`; for a local field it
sends r to the class of invariant r. -/
def classOfInv := epsilon (IsClassOfInv Γ K A)
```
