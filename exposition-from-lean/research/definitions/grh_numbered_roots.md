---
type: definition
title: "Chosen numbering of polynomial roots"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "numberedRoots"
  module: "Lib.Shimura.IntegralModel.NeatLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/IntegralModel/NeatLevel.lean"
  lines: "53-54"
  statement_hash: "13b1dcbb3bc1"
  proof_hash: "aff386bf958f"
---

## Statement

Let $`E`$ be a field and $`n`$ a finite set, possibly empty. Given a unital ring homomorphism $`t\colon E\to\mathbb C`$ and a polynomial $`P\in E[X]`$, let $`P_t\in\mathbb C[X]`$ be obtained by applying $`t`$ to each coefficient of $`P`$. For an injection $`r\colon n\hookrightarrow\mathbb C`$, let $`M_r`$ be the multiset containing one occurrence of $`r(i)`$ for each $`i\in n`$. We write $`\alpha_{t,P}`$ for the chosen numbering of the roots of $`P_t`$:
```math
\alpha_{t,P}
= \varepsilon_{r:\,n\hookrightarrow\mathbb C}
  \bigl(\mathrm{roots}(P_t)=M_r\bigr).
```
Here, by convention, $`\mathrm{roots}(0)`$ is the empty multiset, and for every nonzero polynomial $`Q\in\mathbb C[X]`$, $`\mathrm{roots}(Q)`$ is the finite multiset of roots of $`Q`$ in $`\mathbb C`$ counted with algebraic multiplicities. The choice operator $`\varepsilon`$ returns an injection satisfying the multiset equality if one exists and an arbitrary injection otherwise. Such a fallback exists because $`n`$ is finite and $`\mathbb C`$ is infinite. In particular, when $`P_t=0`$ (equivalently $`P=0`$, since $`t`$ is a unital homomorphism from a field and hence injective), the unique empty injection satisfies the equality if $`n`$ is empty, whereas if $`n`$ is nonempty no injection satisfies it and $`\varepsilon`$ returns its fallback. More generally, if $`n`$ is empty, the result is always the unique empty injection, and the equality holds exactly when $`\mathrm{roots}(P_t)`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/IntegralModel/NeatLevel.lean#L53-L54)

```lean
/-- A chosen injection from n to ℂ that lists the roots of t(P) if these are |n| distinct
numbers, and is arbitrary otherwise. -/
def numberedRoots : n ↪ ℂ := @epsilon _ (mk_le_aleph0.trans (aleph0_le_mk ℂ))
  fun r ↦ (P.map t).roots = Finset.univ.1.map r
```
