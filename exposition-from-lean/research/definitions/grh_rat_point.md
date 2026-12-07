---
type: definition
title: "Scaled adelic point attached to a field element"
status: draft
depends_on: [grh_rat_to_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.ratPoint"
  module: "New.Filling.GlobalSieve"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalSieve.lean"
  lines: "40-40"
  statement_hash: "b6b84161fb5a"
  proof_hash: "b117bc074fbc"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`v`$, with a chosen complex embedding $`\Phi_v:E\to\mathbb C`$ that induces $`v`$. Write $`V_E^\infty`$ for the set of infinite places of $`E`$. Let $`T`$ be a finite set of finite places of $`E`$, and for each $`w\in T`$ let $`E_w`$ be the completion of $`E`$ at $`w`$, with canonical map $`\iota_w:E\to E_w`$.

For any function $`l:V_E^\infty\to\mathbb C`$ and any $`t\in E`$, we write $`(l\Phi(t),t_T)`$ for the scaled adelic point in $`\mathbb C^{V_E^\infty}\times\prod_{w\in T}E_w`$ defined by

```math
(l\Phi(t),t_T)=\left((l(v)\Phi_v(t))_{v\in V_E^\infty},\ (\iota_w(t))_{w\in T}\right).
```

The second component $`t_T=\iota_T(t)`$ is the image of $`t`$ under the diagonal ring homomorphism $`\iota_T`$ to the indicated product of completions. When $`T`$ is empty, this component is the unique empty tuple.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalSieve.lean#L40-L40)

```lean
/-- The element t of E read as the point ((l_v v(t))_v, t) of ℂ^f × ∏_{w ∈ T} E_w, for scales
l_v at the infinite places. -/
noncomputable def ratPoint (l : _ → ℂ) t := (fun v ↦ l v * Φ v t, ratToPlaces T t)
```
