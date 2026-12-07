---
type: definition
title: "Integral box of finite adelic vectors"
status: draft
source:
  kind: note
  location: "Appendix A, item A.252 of the paper"
depends_on: [grh_std_lattice_2]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "integralBox"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "28-28"
---

## Statement

The integral box is the additive subgroup of finite adelic vectors whose coordinates, after multiplication by the idempotent selecting $`S`$, belong to $`\widehat{\mathcal O}_E`$.

Let $`E`$ be a number field, let $`n`$ be any index type, and let $`S\subseteq\Sigma_f(E)`$. Write $`\mathbb A_{E,f}=\mathbb A_f(\mathcal O_E,E)`$ and let $`\widehat{\mathcal O}_E`$ denote the subring of integral finite adeles. Define $`e_S\in\mathbb A_{E,f}`$ by

```math
(e_S)_v=\begin{cases}1,&v\in S,\\0,&v\notin S\end{cases}.
```

Then the integral box, denoted by $`\mathcal B_E(n,S)`$, is given by

```math
\mathcal B_E(n,S)
=\left\{x\in(n\to\mathbb A_{E,f}):\ \forall i\in n,\ e_Sx(i)\in\widehat{\mathcal O}_E\right\}.
```

This is the inverse image of the [standard lattice of finite adelic vectors](grh_std_lattice_2.md) $`\widehat{\mathcal O}^{\,\mathrm{std}}(E,n)`$ under the additive homomorphism $`x\mapsto(i\mapsto e_Sx(i))`$, with addition and negation inherited pointwise. The definition requires neither a CM-field hypothesis nor finiteness of $`n`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L28-L28)

```lean
def integralBox := (stdLattice E n).comap (idem S • .id _)
```
