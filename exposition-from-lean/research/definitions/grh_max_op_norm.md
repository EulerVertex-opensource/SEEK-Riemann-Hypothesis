---
type: definition
title: "Maximum operator norm over the infinite places"
status: draft
depends_on: [grh_g_inf_2]
uses_definitions: [grh_g_inf_2]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "maxOpNorm"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "89-90"
  statement_hash: "d339c7ad0af2"
  proof_hash: "8f06f106a685"
---

## Statement

Let $`E`$ be a number field, let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times=\{-1,1\}`$ be a sign function. Put $`J=\mathrm{diag}(s(i))_{i\in n}`$, with the signs viewed as complex numbers. Write $`V_E^\infty`$ for the set of infinite places of $`E`$. An element $`u`$ of the [archimedean unitary group](grh_g_inf_2.md) $`G_\infty(E,s)`$ assigns to each infinite place $`v`$ of $`E`$ an invertible complex matrix $`A_v`$ indexed by $`n\times n`$, together with the condition $`A_v^*JA_v=J`$, where $`A_v^*`$ is the conjugate transpose. Define the maximum operator norm by
```math
\lVert u\rVert_{\mathrm{op},\infty}=\max_{v\in V_E^\infty}\|A_v\|_{2\to 2},
\qquad
\|A_v\|_{2\to 2}=\sup_{\substack{x\in\mathbb C^n\\\|x\|_2\le 1}}\|A_vx\|_2.
```
Here $`\|x\|_2=(\sum_{i\in n}|x_i|^2)^{1/2}`$. The result is real-valued and is zero when $`n`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L89-L90)

```lean
/-- For an element u of the archimedean group, the maximum over infinite places of the operator
norm of the matrix of u at that place. -/
noncomputable abbrev maxOpNorm {E n : Type} [Field E] [NumberField E] [Fintype n] {s : n → ℤˣ}
    (u : GInf E s) := ‖(u · |>.1.1)‖
```
