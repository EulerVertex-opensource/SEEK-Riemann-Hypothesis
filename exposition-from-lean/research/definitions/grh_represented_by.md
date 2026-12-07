---
type: definition
title: "Representation by a diagonal sign matrix at every infinite place"
status: draft
depends_on: [grh_a]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RepresentedBy"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "167-167"
  statement_hash: "84e9668aeb7c"
  proof_hash: "164bb71ff553"
---

## Statement

Let $`E`$ be a number field, let $`b`$ be a finite index set, and let $`t\colon b\to\mathbb Z^\times=\{1,-1\}`$. Write $`V_E^\infty`$ for the set of infinite places of $`E`$ and $`\mathbb A_{E,f}`$ for its ring of finite adeles. Set $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ (the [ring](grh_a.md) attached to $`E`$), using a complex coordinate at every infinite place, including each real place. For $`T\in\mathrm{Mat}_{b\times b}(\mathbb A_E)`$, let $`T_v\in\mathrm{Mat}_{b\times b}(\mathbb C)`$ be its archimedean component at $`v`$, obtained by taking the $`v`$-coordinate of the first component of each entry of $`T`$. Let $`J_t`$ be the complex diagonal matrix of signs with diagonal entries $`t(i)`$ viewed in $`\mathbb C`$.

We say that $`T`$ is represented by $`\mathrm{diag}(t)`$ at every infinite place if

```math
\forall v\in V_E^\infty,\quad \exists C\in\mathrm{Mat}_{b\times b}(\mathbb C),\qquad C^*J_tC=T_v.
```

Here $`C^*`$ is the conjugate transpose. The matrix $`C`$ may depend on $`v`$ and may be singular.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L167-L167)

```lean
/-- At every infinite place, the component of T has the form c* diag(t) c for some complex
square matrix c. -/
def RepresentedBy t (T : Matrix b b (𝔸 E)) := ∀ v, ∃ c, cᴴ * signMatrix t * c = atRealPlace T v
```
