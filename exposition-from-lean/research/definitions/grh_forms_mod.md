---
type: definition
title: "Submodule of quotient-valued linear forms evaluated on an indexed family"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "formsMod"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "248-249"
  statement_hash: "4c2163c76089"
  proof_hash: "196bf1d5078d"
---

## Statement

Let $`O`$ and $`R`$ be commutative rings, with $`R`$ an $`O`$-algebra, and let $`G`$, $`n`$, and $`\iota`$ be sets. Write $`O^n`$ and $`R^\iota`$ for the modules of all functions from $`n`$ to $`O`$ and from $`\iota`$ to $`R`$, respectively. Given an $`O`$-linear map $`\Phi\colon O^n\to R^\iota`$, a family $`z\colon G\to O^n`$, an $`R`$-submodule $`N\subseteq R^\iota`$, and an element $`p\in O`$, set $`Q=O/pO`$ (the quotient ring) and let $`\mathbf 1=\{\ast\}`$ denote a one-point set.

We write $`\mathcal M_p(\Phi,z,N)`$ for the $`O`$-submodule of the module of functions $`G\to Q^{\mathbf 1}`$ consisting of the functions $`f`$ for which there exists an $`O`$-linear map $`\Psi\colon O^n\to Q`$ satisfying both

```math
\forall v\in O^n,\quad \Phi(v)\in N\ \Longrightarrow\ \Psi(v)=0
```

and

```math
\forall g\in G,\quad f(g)(\ast)=\Psi(z(g)).
```

In other words, $`N`$ is regarded as an $`O`$-submodule of $`R^\iota`$, and one takes its inverse image $`\Phi^{-1}(N)\subseteq O^n`$. The linear maps $`\Psi\colon O^n\to Q`$ are required to vanish on this inverse image. The module $`\mathcal M_p(\Phi,z,N)`$ is then the image of the module of such maps under the linear map that evaluates at $`z(g)`$ in each coordinate $`g`$, with $`Q`$ identified with $`Q^{\mathbf 1}`$ by evaluation at $`\ast`$. Zero, addition, and $`O`$-scalar multiplication in the resulting submodule are inherited from the ambient function module and are pointwise. Thus $`\mathcal M_p(\Phi,z,N)\subseteq(O/pO)^G`$ after this identification.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L248-L249)

```lean
/-- The module of functions g ↦ Ψ(z_g), for O-linear maps Ψ: O^n → O/p that vanish on Φ⁻¹(N). -/
def formsMod : Submodule O (G → Unit → QuotSpan p) :=
  (((N.restrictScalars O).comap Φ).compatibleMaps ⊥).map (.pi (.applyₗ <| z ·))
```
