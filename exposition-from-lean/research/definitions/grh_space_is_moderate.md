---
type: definition
title: "Moderate growth on the adelic unitary group"
status: draft
depends_on: [grh_space_height, grh_space_2, grh_std_form_2, grh_space_move, grh_base_lattice, grh_arch_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.IsModerate"
  module: "Lib.Adelic.Reduction.MinkowskiSecond"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/MinkowskiSecond.lean"
  lines: "85-85"
  statement_hash: "666145a9baa9"
  proof_hash: "ee5352277454"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set, possibly empty, and let $`s\colon n\to\mathbb Z^\times=\{-1,1\}`$ be a sign assignment. Write $`D_s=\mathrm{diag}(s)`$ and $`\mathbb A_E=\bigl(\prod_{w\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$, where $`w`$ runs over the infinite places of $`E`$. Let $`V`$ be a [space of adelic Gram points](grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Its data are a matrix $`J\in M_n(E)`$, a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and the equation $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is obtained by applying the adelic embedding entrywise and the [standard adelic sign form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ has component $`D_s`$ at every infinite place and the identity matrix at the finite adeles.

Let $`G=\bigl(\prod_{w\mid\infty}U(D_s)\bigr)\times U(I_n,\mathbb A_{E,f})`$, where the complex factors consist of the invertible matrices satisfying $`g_w^*D_sg_w=D_s`$ and the finite adelic factor consists of the invertible matrices satisfying $`g_f^*g_f=I_n`$. For $`g\in G`$, write $`W_g=V\cdot g=(J,xg)`$ for the space obtained by [moving the point](grh_space_move.md). Its [height](grh_space_height.md) is $`\mathrm{ht}_V(g)=\lambda(W_g)^{-1}`$, where

```math
\lambda(W_g)=\inf\Bigl(\{1\}\cup\{\|((xg)^{-1}y)_\infty\|:y\in L_{W_g},\ y\ne0\}\Bigr).
```

Here $`L_{W_g}`$ is the [base lattice](grh_base_lattice.md) of the moved space and $`y\mapsto((xg)^{-1}y)_\infty`$ is its [archimedean coordinate map](grh_arch_coords.md). If there are no nonzero lattice vectors, the infimum is $`1`$. The real inverse uses the convention $`0^{-1}=0`$.

We say that a function $`F\colon G\to\mathbb C`$ has moderate growth relative to $`V`$ if

```math
\exists C\in\mathbb R\;\exists B\in\mathbb N\;\forall g\in G,\qquad |F(g)|\le C\,\mathrm{ht}_V(g)^B.
```

The constant $`C`$ ranges over all real numbers, and $`B`$ may be zero. The zeroth power is $`1`$ even if the base is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L85-L85)

```lean
/-- F on G has moderate growth: |F(g)| ≤ C·ht(g)^B for all g, for some real C and natural number
B. -/
def Space.IsModerate := ∃ C B, ∀ g, ‖F g‖ ≤ C * V.height g ^ B
```
