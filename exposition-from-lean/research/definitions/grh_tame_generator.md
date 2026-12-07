---
type: definition
title: "Chosen tame inertia generator"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsPlaceOver.tameGenerator"
  module: "Lib.ClassField.Local.ArtinMapAtPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Local/ArtinMapAtPlace.lean"
  lines: "249-249"
  statement_hash: "a6ccaeffa0b5"
  proof_hash: "a566d1050365"
---

## Statement

Let $`K`$ be a number field, let $`w`$ be a finite place of $`K`$ viewed as a nonzero prime ideal of $`\mathcal O_K`$, and let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$. Equip $`\Omega`$ with a $`K`$-algebra structure with structure map $`\iota:K\to\Omega`$, and assume $`\Omega/K`$ is Galois for this structure. Let $`A`$ be a valuation subring of $`\Omega`$ with multiplicative valuation $`v_A`$. Assume that $`A`$ lies over $`w`$, meaning that for every $`x\in\mathcal O_K`$, $`v_A(\iota(x))<1`$ if and only if $`x\in w`$.

We write $`\tau_A`$ for the element $`\gamma`$ chosen by the existence of an inertia element with primitive tame ratios at every order. This element belongs to the inertia subgroup $`I_A\leq\mathrm{Gal}(\Omega/K)`$, whose elements stabilize $`A`$ and induce the identity on its residue field. The property used to choose $`\gamma=\tau_A`$ is that for every $`n\in\mathbb N`$ with $`v_A(n)=1`$, where $`n`$ is viewed in $`\Omega`$, there exist $`\pi\in K^\times`$ and $`y\in\Omega`$ such that

```math
\bigl(\forall x\in K,\quad v_A(\iota(x))<1\ \Longleftrightarrow\ v_A(\iota(x))\leq v_A(\iota(\pi))\bigr),\qquad y^n=\iota(\pi),\qquad \frac{\gamma(y)}{y}\text{ is a primitive }n\text{-th root of unity in }\Omega.
```

The first condition says that the underlying element of $`\pi`$ is a uniformiser for the valuation induced by $`A`$ on $`K`$. The natural number $`0`$ fails the valuation condition, and $`y^n=\iota(\pi)`$ with $`\pi\in K^\times`$ forces $`y\ne0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Local/ArtinMapAtPlace.lean#L249-L249)

```lean
/-- A chosen generator of tame inertia at the place A above w, as an element of the inertia
group. -/
noncomputable def tameGenerator := h.exists_tameGenerator.choose
```
