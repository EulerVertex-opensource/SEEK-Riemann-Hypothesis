---
type: lemma
title: "Invariance of the kernel conjugator count under conjugations with equal images"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_conj_count]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "conjCount_conj"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "47-49"
  statement_hash: "fcb089cf0e40"
  proof_hash: "2afeaba99e42"
---

## Statement

Let $`E`$ be a finite group, let $`\Gamma`$ be a group, and let $`\pi\colon E\to\Gamma`$ be a group homomorphism. For $`s,t\in E`$, let $`\#\{x\in\ker\pi:xtx^{-1}=s\}`$ be the [number of conjugators in the kernel](../definitions/grh_conj_count.md), the cardinality of $`\{x\in E:\pi(x)=1_\Gamma\text{ and }xtx^{-1}=s\}`$, viewed as a complex number. If $`u,y\in E`$ satisfy $`\pi(u)=\pi(y)`$, then for every $`s,t\in E`$,

```math
\#\{x\in\ker\pi:x(utu^{-1})x^{-1}=ysy^{-1}\}=\#\{x\in\ker\pi:xtx^{-1}=s\}.
```

## Proof

The bijection $`x\mapsto yxu^{-1}`$ of $`E`$ preserves $`\ker\pi`$ because $`\pi(u)=\pi(y)`$. It carries the solutions of $`xtx^{-1}=s`$ to the solutions of $`x(utu^{-1})x^{-1}=ysy^{-1}`$, so the two counts agree.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L47-L49)

```lean
lemma conjCount_conj {u y} (e : π u = π y) s t : conjCount π (y * s * y⁻¹) (u * t * u⁻¹) =
  conjCount π s t := .symm
  (sum_equiv (.mulLeft y * .mulRight u⁻¹) (by simp) (by simp [e, ← mul_assoc]; simp [mul_assoc]))
```
