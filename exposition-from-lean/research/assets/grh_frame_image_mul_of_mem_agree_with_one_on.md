---
type: lemma
title: "Right multiplication preserves the frame columns"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_agree_with_one_on, grh_floor_of, grh_shape_n, grh_frame_image]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameImage_mul_of_mem_agreeWithOneOn"
  module: "Lib.Adelic.Poincare.BesselSubgroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/BesselSubgroup.lean"
  lines: "32-33"
  statement_hash: "1f2fc24e0597"
  proof_hash: "2b5e1f3a3993"
---

## Statement

Let $`R`$ be a commutative ring and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite set, and $`k_0\in\kappa`$. Put $`n=\varrho+1`$. The Bessel index set $`I`$ is the disjoint union of the indices $`e_{a+1}`$ for $`0\le a<\varrho`$, a middle block consisting of $`\kappa`$ and a separate index $`z`$, and the indices $`e^*_{a+1}`$ for $`0\le a<\varrho`$. The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ of $`e_{a+1}`$ and $`e^*_{a+1}`$ is $`a`$, the floor of $`z`$ is $`\varrho`$, and the floor of each index in the $`\kappa`$ block is $`n`$.

Let $`f`$ be the frame $`(e_1,\ldots,e_{\varrho},z)`$. For an $`I\times I`$ matrix $`y`$, let $`y[\ast,f]`$ be the [frame image](../definitions/grh_frame_image.md), the $`I\times\{0,\ldots,n-1\}`$ matrix obtained by retaining the columns of $`y`$ in the order $`(e_1,\ldots,e_{\varrho},z)`$. Let $`g\in\mathrm{GL}_I(R)`$ satisfy $`g_{ij}=\delta_{ij}`$ for every $`i,j\in I`$ with $`\mathrm{fl}(j)< n`$, where $`\delta_{ij}`$ is the $`(i,j)`$ entry of the identity matrix. Then for every $`I\times I`$ matrix $`x`$ over $`R`$,

```math
(xg)[\ast,f]=x[\ast,f].
```

## Proof

The frame indices $`e_1,\ldots,e_\varrho,z`$ have floor less than $`n`$, so the corresponding columns of $`g`$ are identity columns, and hence column $`j`$ of $`xg`$ equals column $`j`$ of $`x`$ for each frame index $`j`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/BesselSubgroup.lean#L32-L33)

```lean
lemma frameImage_mul_of_mem_agreeWithOneOn {g} (h : g ∈ agreeWithOneOn (fun _ j ↦ floorOf j < 𝔰.n)
  R) x : frameImage (x * g.1) = @frameImage _ 𝔰 x := by simp_all [Fin.forall_fin_succ']
```
