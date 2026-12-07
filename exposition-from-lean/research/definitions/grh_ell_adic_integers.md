---
type: definition
title: "The valuation ring of the algebraic closure of the ℓ-adic field"
status: draft
source:
  kind: note
  location: "Appendix A, item A.184 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "EllAdicIntegers"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "25-25"
---

## Statement

Let $`\ell\in\mathbb N`$ be prime. Write $`\overline{\mathbb Q}_\ell`$ for the algebraic closure of $`\mathbb Q_\ell`$, and let $`v`$ be the multiplicative valuation on it extending the $`\ell`$-adic valuation. Define $`\mathcal O_{\mathrm{adic}}(\ell)`$ as the valuation subring

```math
\{x\in\overline{\mathbb Q}_\ell : v(x)\le 1\}.
```

It inherits the commutative ring operations from this subring. The inclusion $`x\mapsto x`$ gives $`\overline{\mathbb Q}_\ell`$ its $`\mathcal O_{\mathrm{adic}}(\ell)`$-algebra structure, with scalar action given by multiplication in $`\overline{\mathbb Q}_\ell`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L25-L25)

```lean
def EllAdicIntegers : Type := intQpBar ℓ deriving CommRing, Algebra _ (PadicAlgCl ℓ)
```
