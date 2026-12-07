---
type: definition
title: "Assembling an adelic GL_n element from infinite components and a finite part"
status: draft
depends_on: [grh_a]
uses_definitions: [grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mkAdelicGL"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "212-214"
  statement_hash: "9aacb489be45"
  proof_hash: "7494acaf95c6"
---

## Statement

Let $`E`$ be a number field and $`n`$ a finite index set, possibly empty. Write $`\mathbb A_{E,f}`$ for the finite adele ring of $`E`$ with respect to $`\mathcal O_E`$, and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for the [ring](grh_a.md) with one complex coordinate for each infinite place of $`E`$ (the adele ring of $`E`$ when $`E`$ is totally complex), with componentwise ring structure. We write $`((a_w)_w,b)`$ for the image of a pair under the monoid homomorphism

```math
\Bigl(\prod_{w\in V_E^\infty}\mathrm{GL}_n(\mathbb C)\Bigr)\times\mathrm{GL}_n(\mathbb A_{E,f})\longrightarrow\mathrm{GL}_n(\mathbb A_E),\qquad (a,b)\longmapsto((a_w)_w,b),
```

where the source is the product group with componentwise multiplication. It is obtained from an auxiliary monoid homomorphism $`\varphi`$ from the source group (not a map on matrix rings) to the multiplicative monoid $`M_n(\mathbb A_E)`$, viewed with values in the units. For $`g=(a,b)`$, with $`a`$ a family $`(a_w)`$ of invertible complex matrices indexed by the infinite places $`w`$ and $`b`$ an invertible finite-adelic matrix, $`\varphi(g)`$ is the matrix whose $`(i,j)`$ entry is

```math
\varphi(g)_{ij}=\bigl((w\mapsto (a_w)_{ij}),\ b_{ij}\bigr)\in\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}.
```

The inverse of the unit $`\varphi(g)`$ is taken to be $`\varphi(g^{-1})`$. So $`((a_w)_w,b)`$ is the invertible matrix with infinite components $`a_w`$ and finite component $`b`$, and its underlying matrix is this entrywise assembled matrix. That $`\varphi`$ is multiplicative and preserves the identity is shown by writing matrix multiplication entrywise as sums and using that sums in a product ring are computed componentwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L212-L214)

```lean
/-- The element of GL_n(𝔸) with components a_w in GL_n(ℂ) at the infinite places and finite part
b. -/
@[simps! apply_val] def mkAdelicGL : (InfinitePlace E → GL n ℂ) × GL n (𝔸f E) →* GL n (𝔸 E) :=
  .toHomUnits (by use! fun g ↦ of fun i j ↦ ((g.1 · i j), g.2 i j) <;>
    simp_all [entrywise, ← prod_mk_sum, funext_iff, apply_ite])
```
