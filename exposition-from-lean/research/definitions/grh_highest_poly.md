---
type: definition
title: "Highest polynomial as a product of leading principal minors"
status: draft
depends_on: [grh_tableau_poly, grh_tableau]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "highestPoly"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "110-111"
  statement_hash: "3a82e2ca9962"
  proof_hash: "267b76e440aa"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ and $`N\colon\Phi\to\mathbb N`$. The row set is the disjoint union $`M=\{(\tau,a):\tau\in\Phi,\ a\in\mathbb N,\ a< N(\tau)\}`$. Write $`X_{((\tau,a),b)}`$ for the indeterminate indexed by row $`(\tau,a)\in M`$ and column $`b\in\mathbb N`$ in the polynomial ring $`R[X_{(u,b)}\mid (u,b)\in M\times\mathbb N]`$.

The highest polynomial is the element $`f^+_{\kappa,N}`$ of this ring defined by

```math
f^+_{\kappa,N}
=
\prod_{\tau\in\Phi}
\prod_{0\le h< N(\tau)}
\left(\det\bigl(X_{((\tau,a),b)}\bigr)_{0\le a,b< h}\right)^{\kappa(\tau)(h)}.
```

Here $`h`$ is a natural number, used both as the size of the minor and in $`\kappa(\tau)(h)`$. The determinant uses rows $`(\tau,0),\ldots,(\tau,h-1)`$ and the first $`h`$ natural-number columns, starting at $`0`$. Its exponent counts the identical factors contributed at height $`h`$. The $`0\times0`$ determinant and every empty product equal $`1`$, so height $`0`$, an exponent of $`0`$, and a block with $`N(\tau)=0`$ each contribute a factor of $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L110-L111)

```lean
/-- The polynomial product over places τ and h<N_τ of the leading principal h×h minor of the
variables in block τ raised to κ_τ(h). -/
def highestPoly (N : Φ → ℕ) := ∏ τ,
  tableauPoly R (Sigma.mk τ) (fun h _ ↦ Fin.castLE h.is_le' : Tableau _ (N τ) (κ τ))
```
