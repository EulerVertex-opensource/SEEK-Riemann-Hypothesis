---
type: definition
title: "Submodule of functions Γ → B^n obeying every relation in R"
status: draft
depends_on: [grh_rel_eval]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "obeying"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "43-43"
  statement_hash: "24448e669f14"
  proof_hash: "922c78d25dde"
---

## Statement

Fix a commutative ring $`O`$, a finite index set $`n`$, an arbitrary index set $`\Gamma`$, an $`O`$-module $`B`$, and a set $`R`$ of finitely supported functions $`f\colon\Gamma\to\mathrm{Mat}_{n\times n}(O)`$ (each $`f`$ assigns to finitely many $`\gamma\in\Gamma`$ an $`n\times n`$ matrix $`f(\gamma)`$ over $`O`$, and to all other $`\gamma`$ the zero matrix).

For such $`f`$, the [evaluation](grh_rel_eval.md) of $`f`$ is the $`O`$-linear map $`c\mapsto f\cdot c`$ from the module $`(B^n)^\Gamma`$ of functions $`\Gamma\to B^n`$ to $`B^n`$, given by $`f\cdot c=\sum_{\gamma\in\mathrm{supp} f}f(\gamma)\,c(\gamma)`$, where $`f(\gamma)\in\mathrm{Mat}_{n\times n}(O)`$ acts on the column vector $`c(\gamma)\in B^n`$ by the usual matrix-vector action, $`(f(\gamma)c(\gamma))_i=\sum_j f(\gamma)_{ij}\,c(\gamma)_j`$. The assignment $`f\mapsto(c\mapsto f\cdot c)`$ is itself linear in $`f`$, with respect to the $`\mathrm{Mat}_{n\times n}(O)`$-module structure on the finitely supported functions $`\Gamma\to\mathrm{Mat}_{n\times n}(O)`$.

We write $`R^\perp_B`$ for the $`O`$-submodule of $`(B^n)^\Gamma`$ given by the intersection over all $`f\in R`$ of the kernels of $`c\mapsto f\cdot c`$. So
$`R^\perp_B=\{c\colon\Gamma\to B^n \mid f\cdot c=\sum_\gamma f(\gamma)\,c(\gamma)=0 \text{ in } B^n \text{ for every } f\in R\}`$.
If $`R`$ is empty, the intersection is the whole space $`(B^n)^\Gamma`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L43-L43)

```lean
/-- The submodule of functions c: Γ → B^n obeying every relation f in R, that is Σ_γ f(γ)c(γ) = 0 in
B^n. -/
def obeying := ⨅ f ∈ R, (relEval B f).ker
```
