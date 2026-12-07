---
type: definition
title: "The principal finite idele attached to π"
status: draft
depends_on: [grh_data_pi]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.piIdele"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "62-62"
  statement_hash: "e69db2a5faff"
  proof_hash: "9a261dbdc456"
---

## Statement

For parameters $`P`$ and admissible data $`D`$ for $`P`$, let $`E`$ be the CM field of $`D`$, the number field obtained by adjoining a primitive $`N_1(s)`$-th root of unity to the imaginary quadratic field $`K`$ of $`P`$, where $`s`$ is the exponent of $`D`$. Let $`\pi\in\mathcal O_E`$ be the [chosen algebraic integer](grh_data_pi.md) satisfying $`\pi\overline\pi=N`$, where $`N`$ is the level of $`D`$. View $`\pi`$ in $`E`$, where it is nonzero because $`N`$ is prime. Write $`\mathbb A_{E,f}`$ for the finite adele ring of $`E`$ and let $`\iota_f:E\to\mathbb A_{E,f}`$ be the diagonal ring homomorphism. We write $`\pi\in\mathbb A_{E,f}^{\times}`$ also for the principal finite idele attached to $`\pi`$: the image $`\pi_f`$ of the unit $`\pi\in E^\times`$ under the homomorphism on units $`u\mapsto u_f`$ induced by $`\iota_f`$. Its underlying finite adele is $`\iota_f(\pi)`$, and its inverse is $`\iota_f(\pi^{-1})`$; in particular $`\pi_f\overline{\pi_f}=\iota_f(N)`$ in $`\mathbb A_{E,f}`$. Thus its component at each finite place $`v`$ of $`E`$ is the image of $`\pi`$ in the completion $`E_v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L62-L62)

```lean
/-- The principal finite idele of E given by the nonzero element π. -/
def piIdele := principalIdele (.mk0 D.π (by simp) : D.Eˣ)
```
