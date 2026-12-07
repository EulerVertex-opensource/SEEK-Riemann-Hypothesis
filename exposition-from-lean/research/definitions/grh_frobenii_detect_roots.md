---
type: definition
title: "Detection of roots of fixed-field units by Frobenius elements"
status: draft
depends_on: [grh_split_places, grh_discrete_units]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitPlaces.FrobeniiDetectRoots"
  module: "Lib.ClassField.GreenbergWiles.SelmerBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SelmerBasic.lean"
  lines: "122-123"
  statement_hash: "734651c7a50d"
  proof_hash: "0e95e183ec2e"
uses_definitions: []
---

## Statement

Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`K`$ be a number field with a chosen embedding into $`\Omega`$. Let $`G`$ be a profinite group acting on $`\Omega`$ by field automorphisms as the Galois group of $`\Omega/K`$, with open stabilizers of elements of $`\Omega`$. Let $`m,N\in\mathbb N`$ with $`m\ne 0`$, let $`I\subseteq G`$, let $`U`$ be an open normal subgroup of $`G`$, and let $`\iota`$ be any index set.

Fix $`\mathcal S\in\mathrm{Split}_\iota(m,N,I,U)`$, a [splitting datum of auxiliary Frobenius places](grh_split_places.md). Its data are an injective family of finite places $`v_i`$ of $`K`$, valuation subrings $`A_i`$ of $`\Omega`$ lying over $`v_i`$, and elements $`\phi_i\in U`$ for $`i\in\iota`$. The ideal of each $`v_i`$ does not contain $`N`$. Each $`\phi_i`$ stabilizes $`A_i`$ and acts on its residue field by raising to the power $`q_i`$, the cardinality of the residue field at $`v_i`$. The structure also requires $`m\mid N`$ and that the cyclotomic character modulo $`m`$ be trivial on $`U`$. For each $`g\in G`$, membership $`g\in I`$ is equivalent to the existence of a finite place $`w`$ of $`K`$ whose ideal does not contain $`N`$ and which is outside the image of $`i\mapsto v_i`$, together with a valuation subring $`A`$ of $`\Omega`$ lying over $`w`$ such that $`g`$ belongs to the inertia subgroup at $`A`$. For every finite place of $`K`$ whose ideal does not contain $`N`$, the inertia subgroup at every valuation subring of $`\Omega`$ above that place is contained in $`U`$. For every intermediate number field $`K\subseteq F\subseteq\Omega^U`$, the diagonal image of $`F^\times`$ and the subgroup of finite ideles of $`F`$ with unit components outside the finite places whose ideals contain $`N`$ together generate the full finite idele group of $`F`$.

Write $`\overline{\mathbb Z}[1/N]^\times`$ for the $`N`$-units of $`\Omega`$, the subgroup of $`\Omega^\times`$ consisting of elements that belong to $`B^\times`$ for every valuation subring $`B`$ of $`\Omega`$ with multiplicative valuation $`|N|_B=1`$. This ranges over all valuation subrings, including $`\Omega`$ with the trivial valuation. Set $`\mathcal O_{\Omega^U}[1/N]^\times=\overline{\mathbb Z}[1/N]^\times\cap(\Omega^U)^\times`$, the $`N`$-units of the fixed field of $`U`$. We say that the Frobenii of $`\mathcal S`$ detect $`m`$-th roots of $`N`$-units if

```math
\forall y\in\Omega^\times,\quad y^m\in \mathcal O_{\Omega^U}[1/N]^\times\ \Longrightarrow\ \bigl(\forall i\in\iota,\ \phi_i\cdot y=y\bigr)\ \Longrightarrow\ \bigl(\forall g\in U,\ g\cdot y=y\bigr).
```

Here $`g\cdot y`$ is the induced action $`\rho_{\Omega^\times}`$ on the unit group $`\Omega^\times`$, written multiplicatively; in the additive notation of the [discrete unit module](grh_discrete_units.md), the $`m`$-th multiple of $`y`$ is the power $`y^m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SelmerBasic.lean#L122-L123)

```lean
/-- Every y in Ω^× whose m-th power is an N-unit of the fixed field of U, and which all Frobenii
φ_i fix, is fixed by U. -/
abbrev SplitPlaces.FrobeniiDetectRoots := ∀ y, m • y ∈ fixedSUnits N U →
  (∀ i, unitsRep (s.φ i) y = y) → ∀ g ∈ U, unitsRep g y = y
```
