---
type: definition
title: "Split squarefreeness relative to a finite set of places and a finite idele"
status: draft
depends_on: []
uses_definitions: [grh_af, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitSquarefree"
  module: "New.Seesaw.LatticeAndTorsionDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LatticeAndTorsionDefs.lean"
  lines: "58-59"
  statement_hash: "2dc9b189543c"
  proof_hash: "7c6785438e0e"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place. Write $`\mathbb A_{E,f}`$ for its ring of finite adeles. Let $`P`$ be a finite set of finite places of $`E`$, viewed as nonzero prime ideals of its ring of integers. Let $`N\in E`$ and $`\pi\in\mathbb A_{E,f}^{\times}`$, and write $`a`$ for the underlying finite adele of $`\pi`$.

We say that $`\pi`$ is split squarefree for $`P`$ and $`N`$ if

```math
\iota(N)=a\,\overline a \qquad\text{in }\mathbb A_{E,f},
```

and for every finite place $`w`$ both of the following conditions hold.

- The local multiplicative valuation $`v_w`$ on the completion at $`w`$ satisfies

  $`\displaystyle v_w(a_w)= \begin{cases} \mathrm{exp}(-1), & w\in P,\\ 1, & w\notin P. \end{cases}`$

  Here $`a_w`$ is the $`w`$-component of $`a`$, $`\mathrm{exp}(-1)`$ is the element of the multiplicative value group corresponding to the integer $`-1`$ and is the value of a uniformizer, and $`1`$ is the value of a local unit.
- If $`w\in P`$, then $`\overline w\notin P`$.

Here $`\iota`$ is the diagonal map from $`E`$ to its finite adeles, $`\overline a`$ is the image of $`a`$ under the adelic involution induced by CM conjugation, and $`\overline w`$ is the place obtained by taking the inverse image of the prime ideal $`w`$ under CM conjugation on the ring of integers.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LatticeAndTorsionDefs.lean#L58-L59)

```lean
/-- N = π·π̄ for the finite idele π, which is a uniformiser at the places of P and a unit
elsewhere, and P is disjoint from its conjugate. -/
def IsSplitSquarefree (P : Finset (FinPlace E)) (N : E) (π : (𝔸f E)ˣ) := ↑N = π * star π.1 ∧ ∀ w,
  Valued.v (π.1 w) = ite (w ∈ P) (.exp (-1)) 1 ∧ (w ∈ P → star w ∉ P)
```
