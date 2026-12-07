---
type: lemma
title: "The Weyl kernel evaluates to one on its defining permutation array"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weyl_kernel, grh_perm_array]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.eval_weylKernel_permArray"
  module: "Lib.GLn.SchurModule.Hook"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Hook.lean"
  lines: "59-60"
  statement_hash: "62b42f3078f8"
  proof_hash: "26da1302fe20"
---

## Statement

Let $`\Phi`$ be a finite set and $`R`$ a commutative ring. Let $`(n_\tau)_{\tau\in\Phi}`$ be a family of finite sets, and let $`\kappa\colon\Phi\times\mathbb N\to\mathbb N`$. Put $`N_\tau=|n_\tau|`$ and write $`[d]=\{i\in\mathbb N:i< d\}`$. Let $`e_\tau\colon n_\tau\to[N_\tau]`$ be a bijection for each $`\tau\in\Phi`$. Let $`\delta_e`$ be the [indicator array](../definitions/grh_perm_array.md) on $`(\bigsqcup_{\tau\in\Phi} n_\tau)\times\mathbb N`$, with $`(\delta_e)_{(\tau,a),i}=1_R`$ if the underlying natural number of $`e_\tau(a)`$ equals $`i`$, and $`(\delta_e)_{(\tau,a),i}=0_R`$ otherwise. Then the [Weyl kernel](../definitions/grh_weyl_kernel.md) $`f^+_\kappa(\delta_e^{\mathsf T}x)`$ evaluated at $`\delta_e`$ equals $`1_R`$.

## Proof

Evaluating at $`\delta_e`$ puts in position $`(r,i)`$ of the block for $`\tau`$ the value $`\sum_{a\in n_\tau}(\delta_e)_{(\tau,a),r}(\delta_e)_{(\tau,a),i}`$, which is $`1_R`$ if $`r=i`$ and $`0_R`$ otherwise because $`e_\tau`$ is a bijection. Thus every leading minor in the highest polynomial evaluates to the determinant of an identity matrix, and the kernel evaluates to $`1_R`$, empty minors and empty products included.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Hook.lean#L59-L60)

```lean
lemma PolyRep.eval_weylKernel_permArray : (weylKernel n κ (permArray e)).eval (permArray e) =
  (1 : R) := by simp [reindex_equiv (e _).symm, ← diagonal.eq_1]
```
