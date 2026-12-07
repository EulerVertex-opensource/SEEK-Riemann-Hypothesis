---
type: definition
title: "Finite-place integrality and archimedean operator-norm bounds for adelic matrices"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Reduction.IsIntBounded"
  module: "Lib.Adelic.CuspForms.CuspStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/CuspStep.lean"
  lines: "44-45"
  statement_hash: "85c5bed1e64d"
  proof_hash: "45cf49b6f3c0"
---

## Statement

Let $`n`$ be a finite index set, and let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles and set $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$. Given $`r'\in\mathbb R`$ and $`a'\in\mathrm{Mat}_{n\times n}(\mathbb A_E)`$, let $`a'_v`$ be the matrix obtained by projecting each entry to its finite-adele component and evaluating at the finite place $`v`$. Let $`a'_w`$ be the complex matrix obtained by taking the $`w`$-coordinate of the infinite component of each entry. For each finite place $`v`$, write $`\mathcal O_v`$ for the ring of integers of the completion $`E_v`$.

We say that $`a'`$ is integral and $`r'`$-bounded, meaning that $`a'`$ is integral at every finite place and has operator norm at most $`r'`$ at every infinite place, if

```math
\bigl(\forall v\text{ finite},\ \forall i,j\in n,\ (a'_v)_{ij}\in\mathcal O_v\bigr)
\quad\land\quad
\bigl(\forall w\text{ infinite},\ \|a'_w\|_{\mathrm{op}}\le r'\bigr),
```

where $`\|\cdot\|_{\mathrm{op}}`$ is the operator norm on $`\mathbb C^n`$ with its Euclidean norm.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/CuspStep.lean#L44-L45)

```lean
/-- The adelic matrix a is integral at all finite places and has operator norm at most r at each
infinite place. -/
def IsIntBounded := (RingHom.snd ..).mapMatrix a' ∈ (Ô E).matrix ∧ ∀ w, ‖(evalInf w).mapMatrix a'‖ ≤
  r'
```
