---
type: lemma
title: "Weyl evaluation at a permutation array has squared Gram norm one"
status: draft
source:
  kind: note
depends_on: [grh_eval_weyl_kernel_perm_array, grh_eval_to_poly, grh_to_poly_weyl_eval]
uses_definitions: [grh_rank_at, grh_weyl_norm_sq, grh_weyl_eval, grh_perm_array, grh_weyl_index_fam, grh_nabla_basis, grh_weyl_gram, grh_to_poly, grh_weyl_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.weylNormSq_weylEval_permArray"
  module: "Lib.GLn.Branching.BranchingVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/BranchingVector.lean"
  lines: "62-64"
  statement_hash: "289cab54fffa"
  proof_hash: "eb11d551e395"
---

## Statement

Let $`\Phi`$ be a finite set, let $`(n_\tau)_{\tau\in\Phi}`$ be a family of finite row sets, and let $`\kappa_\tau\colon\mathbb N\to\mathbb N`$ be given for each $`\tau\in\Phi`$. Set $`N_\tau=|n_\tau|`$. For every family of bijections $`e_\tau\colon n_\tau\to\{0,\ldots,N_\tau-1\}`$, with empty target when $`N_\tau=0`$, let $`y=\delta_e`$ be the complex [indicator array](../definitions/grh_perm_array.md) on $`(\bigsqcup_{\tau\in\Phi} n_\tau)\times\mathbb N`$, given by $`y_{(\tau,a),j}=1`$ if $`j=e_\tau(a)`$ and $`y_{(\tau,a),j}=0`$ otherwise. Let $`I_{n,\kappa}`$ be the index set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md) and let $`b_i=b_i^{\mathbb C,n,\kappa}`$ be the complex [basis minor product](../definitions/grh_nabla_basis.md) indexed by $`i\in I_{n,\kappa}`$. Then the evaluation vector $`v=(b_i(y))_{i\in I_{n,\kappa}}`$ has [Weyl squared norm](../definitions/grh_weyl_norm_sq.md)

```math
\|v\|_{G_{n,\kappa}}^2=\mathrm{Re}(\overline v^{\mathsf T}G_{n,\kappa}v)=1,
```

where $`G_{n,\kappa}`$ is the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md) viewed over $`\mathbb C`$.

## Proof

The array $`\delta_e`$ has entries $`0`$ and $`1`$ in $`\mathbb C`$, so $`\overline{\delta_e}=\delta_e`$. Since each basis minor product $`b_i=b_i^{\mathbb C,n,\kappa}`$ is a polynomial with integer coefficients, evaluation commutes with complex conjugation: $`\overline{b_i(\delta_e)}=b_i(\overline{\delta_e})=b_i(\delta_e)`$ for every $`i\in I_{n,\kappa}`$, whence $`\overline v=v`$. Let $`\mathrm{poly}_\kappa\colon\mathbb C^{I_{n,\kappa}}\to\mathbb C[X_{s,c}\mid s\in\bigsqcup_{\tau\in\Phi} n_\tau,\ c\in\mathbb N]`$ be the [map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md) via $`G_{n,\kappa}`$, defined by $`\mathrm{poly}_\kappa(\xi)=\sum_{i\in I_{n,\kappa}}(G_{n,\kappa}\xi)_i\,b_i`$. Because $`\Phi`$ is finite, $`\mathbb C`$ is a commutative ring, each $`n_\tau`$ is finite, and $`v\in\mathbb C^{I_{n,\kappa}}`$ and $`\delta_e`$ are $`\mathbb C`$-valued, [evaluation of a Weyl polynomial in Gram matrix coordinates](grh_eval_to_poly.md) applies to give

```math
\overline v^{\mathsf T}G_{n,\kappa}v=v^{\mathsf T}G_{n,\kappa}v=\mathrm{ev}_{\delta_e}\bigl(\mathrm{poly}_\kappa(v)\bigr),
```

where $`\mathrm{ev}_{\delta_e}`$ denotes polynomial evaluation at $`\delta_e`$. Moreover, $`v`$ is the Weyl evaluation vector at $`\delta_e`$, so under the same data hypotheses [the Gram polynomial of a Weyl evaluation vector](grh_to_poly_weyl_eval.md) identifies $`\mathrm{poly}_\kappa(v)`$ with the [Weyl kernel](../definitions/grh_weyl_kernel.md) $`f^+_\kappa(\delta_e^{\mathsf T}X)`$. Since $`(n_\tau)_{\tau\in\Phi}`$ is a family of finite sets and $`e_\tau\colon n_\tau\to\{0,\ldots,N_\tau-1\}`$ is a bijection for each $`\tau\in\Phi`$, [the Weyl kernel evaluates to one on its defining permutation array](grh_eval_weyl_kernel_perm_array.md) gives $`\mathrm{ev}_{\delta_e}(f^+_\kappa(\delta_e^{\mathsf T}X))=1`$. Therefore

```math
\|v\|_{G_{n,\kappa}}^2=\mathrm{Re}(\overline v^{\mathsf T}G_{n,\kappa}v)=\mathrm{Re}(1)=1.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/BranchingVector.lean#L62-L64)

```lean
/-- For bijections e_τ from the rows n_τ onto {0, …, |n_τ| − 1}, the evaluation vector at the
permutation array `permArray` of e has squared norm 1 for the Gram form `weylNormSq`. -/
lemma weylNormSq_weylEval_permArray (e : ∀ τ, n τ ≃ Fin (rankAt n τ)) : weylNormSq (weylEval n κ
  (permArray e)) = 1 := by simpa [weylNormSq, ↓star_weylEval, Pi.star_def,
  permArray] using! congr(re $(eval_weylKernel_permArray e))
```
