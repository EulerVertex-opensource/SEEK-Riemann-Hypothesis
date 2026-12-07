---
type: definition
title: "Classical choice of a valuation subring over a height-one prime"
status: draft
depends_on: []
uses_definitions: [grh_closure_place, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "placeOver"
  module: "Lib.ClassField.Places.LocalDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/LocalDefs.lean"
  lines: "96-96"
  statement_hash: "80e5fe144dab"
  proof_hash: "f206994018ee"
---

## Statement

Fix $`\Omega=\overline{\mathbb Q}`$, the fixed algebraic closure of $`\mathbb Q`$. Let $`K`$ be a field, let $`v`$ be a height-one prime of its ring of integers $`\mathcal O_K`$, with prime ideal $`\mathfrak p_v`$, and equip $`\Omega`$ with a $`K`$-algebra structure with structure map $`\iota:K\to\Omega`$. Write $`\mathrm{Spv}(\Omega)`$ for the set of valuation subrings of $`\Omega`$, including $`\Omega`$ itself with the trivial valuation. For $`A\in\mathrm{Spv}(\Omega)`$, let $`\lvert\cdot\rvert_A`$ be its associated multiplicative valuation. We write $`A_v`$ for the valuation subring

```math
A_v=\varepsilon_{A\in\mathrm{Spv}(\Omega)}\left[\forall x\in\mathcal O_K,\quad \lvert\iota(x)\rvert_A<1\;\Longleftrightarrow\;x\in\mathfrak p_v\right],
```

where $`x`$ is viewed in $`K`$ before applying $`\iota`$. The bracketed condition says that $`A`$ lies over $`v`$. The choice operator $`\varepsilon`$ returns a valuation subring satisfying the displayed condition if one exists, and an arbitrary valuation subring otherwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/LocalDefs.lean#L96-L96)

```lean
/-- For a finite prime v of the number field K, a chosen valuation subring of Ω lying over v. -/
def placeOver [Algebra K _root_.Ω] : ClosurePlace := epsilon (IsPlaceOver · v)
```
