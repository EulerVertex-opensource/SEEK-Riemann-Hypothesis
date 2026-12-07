---
type: definition
title: "Indicator of a translated and scaled finite adelic integral box"
status: draft
source:
  kind: note
  location: "Appendix A, item A.254 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "cosetIndicator"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "50-50"
---

## Statement

For a number field $`E`$, an arbitrary index type $`n`$, a set $`S`$ of finite places of $`E`$, a unit $`t\in\mathbb A_f(E)^\times`$, and vectors $`z,x\in\mathbb A_f(E)^n`$, this is the complex-valued indicator that $`t^{-1}(x-z)`$ is integral at every place in $`S`$.

Here $`\mathbb A_f(E)`$ is the finite adele ring of $`E`$—the restricted product of the completions $`E_v`$ over all finite places $`v`$ of $`E`$ (nonzero prime ideals of the ring of integers $`\mathcal O_E`$) with respect to their local valuation rings $`\mathcal O_v\subseteq E_v`$—and $`\mathbb A_f(E)^n`$ denotes the function space $`n\to\mathbb A_f(E)`$. For $`a\in\mathbb A_f(E)`$, write $`a_v\in E_v`$ for its component at a finite place $`v`$. Define the standard lattice $`L\subseteq\mathbb A_f(E)^n`$ as the set of vectors integral in every coordinate at every finite place,

```math
L=\bigl\{y\in\mathbb A_f(E)^n\mid \forall i\in n,\ \forall v,\ y(i)_v\in\mathcal O_v\bigr\},
```

which is an additive subgroup of $`\mathbb A_f(E)^n`$ since each $`\mathcal O_v`$ is a subring of $`E_v`$ and the component maps $`a\mapsto a_v`$ are ring homomorphisms. Define the idempotent finite adele $`e_S\in\mathbb A_f(E)`$ by

```math
(e_S)_v=
\begin{cases}
1,& v\in S,\\
0,& v\notin S.
\end{cases}
```

Because $`0,1\in\mathcal O_v`$ for every finite place $`v`$, all components of $`e_S`$ are integral, so $`e_S`$ lies in the restricted product $`\mathbb A_f(E)`$. Coordinatewise scalar multiplication $`y\mapsto e_S\cdot y`$ is an additive endomorphism of $`\mathbb A_f(E)^n`$ with $`(e_S\cdot y)(i)_v=(e_S)_v\,y(i)_v`$, so it leaves every component at $`v\in S`$ unchanged and sends every component at $`v\notin S`$ to $`0\in\mathcal O_v`$. Write $`B_{n,S}\subseteq\mathbb A_f(E)^n`$ for the preimage of $`L`$ under $`y\mapsto e_S\cdot y`$; it is therefore the additive subgroup

```math
B_{n,S}=\bigl\{y\in\mathbb A_f(E)^n\mid \forall i\in n,\ \forall v\in S,\ y(i)_v\in\mathcal O_v\bigr\},
```

consisting precisely of the vectors integral in every coordinate at every place in $`S`$. Define the complex-valued indicator $`\mathbf 1_{B_{n,S}}(t^{-1}(x-z))`$ by

```math
\mathbf 1_{B_{n,S}}(t^{-1}(x-z))=
\begin{cases}
1\in\mathbb C,& t^{-1}(x-z)\in B_{n,S},\\
0\in\mathbb C,& t^{-1}(x-z)\notin B_{n,S}.
\end{cases}
```

Here the inverse unit $`t^{-1}\in\mathbb A_f(E)^\times`$ acts via its underlying finite adele in $`\mathbb A_f(E)`$, and subtraction and scalar multiplication are pointwise: the $`i`$th coordinate of $`t^{-1}(x-z)`$ is $`t^{-1}(x(i)-z(i))`$. No finiteness assumption on $`n`$ or $`S`$, and no CM hypothesis on $`E`$, is required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L50-L50)

```lean
abbrev cosetIndicator (t : (𝔸f E)ˣ) z x := boxIndicator n S (t⁻¹.1 • (x - z))
```
