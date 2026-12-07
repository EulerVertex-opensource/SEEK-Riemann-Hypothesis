---
type: lemma
title: "Finite adelic base change in a field basis"
status: draft
source:
  kind: note
depends_on: [lib_adeles_base_change_galois_invariants]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "isHomeomorph_adeleCombination"
  module: "Lib.Adelic.Adeles.IdeleHilbert90"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/IdeleHilbert90.lean"
  lines: "127-141"
  statement_hash: "950b9d82656e"
  proof_hash: "566f42119bd4"
---

## Statement

Let $`K`$ and $`L`$ be number fields, with a specified $`K`$-algebra structure on $`L`$. Let $`I`$ be a finite index set and let $`b=(b_i)_{i\in I}`$ be a $`K`$-basis of $`L`$. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of a number field $`E`$ and $`\iota_{L/K}:\mathbb A_{K,f}\to\mathbb A_{L,f}`$ for the ring map induced by $`K\to L`$. Regard each $`b_i`$ as a diagonal finite adele of $`L`$. Then the linear combination along $`b`$

```math
T_b:\prod_{i\in I}\mathbb A_{K,f}\longrightarrow\mathbb A_{L,f},\qquad (a_i)_{i\in I}\longmapsto\sum_{i\in I}\iota_{L/K}(a_i)b_i
```

is a homeomorphism for the product topology on the source and the finite adelic topology on the target.

## Proof

Write $`\mathbb A_K=\mathbb A_{K,\infty}\times\mathbb A_{K,f}`$ and $`\mathbb A_L=\mathbb A_{L,\infty}\times\mathbb A_{L,f}`$, where the first factors are the products of the archimedean completions. By [the base change of adeles](../library/cassels_global_fields/assets/lib_adeles_base_change_galois_invariants.md), the map $`\Theta\colon\mathbb A_K^I\to\mathbb A_L`$, $`(a_i)_i\mapsto\sum_i a_ib_i`$, is a homeomorphism; this is the natural map $`\mathbb A_K\otimes_KL\to\mathbb A_L`$ in the coordinates given by $`b`$. The cited result is stated for full adeles, while the statement concerns finite adeles only. This does not matter, because the embedding $`\mathbb A_K\subseteq\mathbb A_L`$ is defined place by place: the component of $`\Theta((a_i)_i)`$ at a finite place $`w`$ of $`L`$ depends only on the components of the $`a_i`$ at the place of $`K`$ below $`w`$, and likewise at infinite places. On the finite factor the embedding is the map $`\iota_{L/K}`$, since both send $`(x_v)_v`$ to the adele with component $`x_v`$ at each $`w`$ above $`v`$.

Hence, under the identifications $`\mathbb A_K^I=\mathbb A_{K,\infty}^I\times\mathbb A_{K,f}^I`$ and $`\mathbb A_L=\mathbb A_{L,\infty}\times\mathbb A_{L,f}`$, the map $`\Theta`$ is the product of an archimedean map $`\Theta_\infty\colon\mathbb A_{K,\infty}^I\to\mathbb A_{L,\infty}`$ and the map $`T_b`$. A product of two maps between nonempty spaces is a homeomorphism exactly when both factors are, so $`T_b`$ is a homeomorphism.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/IdeleHilbert90.lean#L127-L141)

```lean
/-- Base change of finite adeles: for a K-basis b of L, (a_i) ↦ ∑ a_i b_i is a homeomorphism onto 𝔸f
L. -/
lemma isHomeomorph_adeleCombination : IsHomeomorph (adeleCombination b) :=
  have hc : Continuous (adeleCombination b) := continuous_finsetSum _ fun _ _ ↦
    .mul_const (by fun_prop) _
  have h := isInducing_iff_nhds_zero.2 ((hc.tendsto' _ _ (by simp)).le_comap.antisymm
    (nhds_pi.substr (Filter.le_pi.2 fun i ↦ (closed_nhds_basis _).tendsto_right_iff.2 fun U k ↦
    (mem_nhds_zero_finAdele_iff.1 k.1).rec fun N h ↦ ⟨_, (isOpen_Ô.preimage (continuous_mul_const
    _)).mem_nhds (by simp), isClosed_property (.piMap fun _ ↦ denseRange_algebraMap_finAdele)
    (isClosed_imp (isOpen_Ô.preimage (hc.mul_const ↑(b.traceDual i / N)))
    (k.2.preimage (by fun_prop))) (b.equivFun.forall_congr_right.1 fun x e ↦ by
    simp_all [adeleCombination_repr, ← map_mul, ← nsmul_eq_mul]
    simpa [↓← map_nsmul, mul_div, ← traceForm_apply, ← Basis.traceDual_repr_apply, *] using
      h.2 _ (algebraMap_mem_Ô.2 (isIntegral_trace e)))⟩)))
  isHomeomorph_iff_isEmbedding_surjective.2 ⟨h.isEmbedding,
    isClosed_property denseRange_algebraMap_finAdele (AddMonoidHom.isUniformInducing_of_isInducing
    h).isComplete_range.isClosed (⟨_, adeleCombination_repr b ·⟩)⟩
```
