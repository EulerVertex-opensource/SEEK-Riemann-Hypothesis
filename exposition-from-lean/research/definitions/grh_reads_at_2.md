---
type: definition
title: "Reading the finite adelic components at a set of places"
status: draft
depends_on: [grh_semilocal_field]
uses_definitions: [grh_af, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ReadsAt"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "44-49"
  statement_hash: "f9ff656bf90c"
  proof_hash: "46971f1de3c1"
---

## Statement

Let $`E`$ be a CM number field and let $`F`$ be a [semilocal field](grh_semilocal_field.md), with its given commutative ring structure, topology, and distinguished subring $`\mathcal O_F`$. Let $`A`$ be any subset of the finite places $`\Sigma_f`$ of $`E`$, and let $`\pi\colon\mathbb A_{E,f}\to F`$ be a unital ring homomorphism from the ring of finite adeles of $`E`$. The finite places are the nonzero prime ideals of the ring of integers of $`E`$. Write $`w^*`$ for the place obtained from $`w`$ by the CM involution, and let $`\widehat{\mathcal O}_E`$ be the subring of adeles integral at every finite place. Let $`e_A`$ be the adele with component $`1`$ at each $`w\in A`$ and $`0`$ at each $`w\notin A`$. Thus $`e_Ax`$ retains the components of $`x`$ at $`A`$ and sets all other components to zero.

We say that $`\pi`$ reads the components at $`A`$ if the following three conditions hold.

- The set $`A`$ is disjoint from its conjugate: $`A\cap\{w:w^*\in A\}=\varnothing`$.
- For every $`x\in\mathbb A_{E,f}`$,

  $`\displaystyle \pi(x)\in\mathcal O_F\quad\Longleftrightarrow\quad e_Ax\in\widehat{\mathcal O}_E.`$

  Equivalently, $`\pi(x)`$ belongs to $`\mathcal O_F`$ exactly when $`x`$ is integral at every place in $`A`$.
- The map $`\pi`$ is continuous and there exists a continuous additive group homomorphism $`\sigma\colon F\to\mathbb A_{E,f}`$ satisfying both identities

  $`\displaystyle \pi(\sigma(y))=y\quad\text{for every }y\in F, \qquad \sigma(\pi(x))=e_Ax\quad\text{for every }x\in\mathbb A_{E,f}.`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L44-L49)

```lean
/-- π reads the components at A: A is disjoint from its conjugate, π is continuous with a
continuous additive section σ, σ(πx) being the A-part of x, and π(x) ∈ O iff x is integral
at A. -/
structure ReadsAt {E : Type} [Field E] [NumberField E] [IsCMField E] {F : Type} [SemilocalField F]
    (A : Set (FinPlace E)) (π : 𝔸f E →+* F) where
  disjoint_star : A.IsConjDisjoint
  mem_iff x : π x ∈ O ↔ idem A * x ∈ Ô E
  exists_section : Continuous π ∧ ∃ σ : _ →+ _, Continuous σ ∧ (∀ y, π (σ y) = y) ∧ ∀ x, σ (π x) =
    idem A * x
```
