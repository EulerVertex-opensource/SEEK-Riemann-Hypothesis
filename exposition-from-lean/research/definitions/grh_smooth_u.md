---
type: definition
title: "Complex subspace of functions on a sign-unitary group admitting a global smooth extension"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SmoothU"
  module: "Lib.DiscreteSeries.FlenstedJensen.RightDerivatives"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RightDerivatives.lean"
  lines: "43-43"
  statement_hash: "f820ac317b65"
  proof_hash: "7ae72d928d33"
uses_definitions: [grh_u_sign]
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times=\{-1,1\}`$, and let $`E`$ be a complex normed vector space. Write $`M_n(\mathbb C)`$ for the space of complex matrices with rows and columns indexed by $`n`$. Let $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$ be the diagonal matrix of signs, with the signs viewed as complex numbers, and let
```math
U(J_\varepsilon)=\{g\in\mathrm{GL}_n(\mathbb C)\mid g^*J_\varepsilon g=J_\varepsilon\}
```
be the indefinite unitary group of $`\varepsilon`$, where $`g^*`$ denotes conjugate transpose. Let $`\iota\colon U(J_\varepsilon)\to M_n(\mathbb C)`$ send each group element to its underlying matrix. We write $`C^\infty(U(J_\varepsilon),E)`$ for the range of the complex-linear restriction map $`F\mapsto F\circ\iota`$ on the complex subspace $`C^\infty(M_n(\mathbb C),E)`$ of globally $`C^\infty`$ maps $`F\colon M_n(\mathbb C)\to E`$, with smoothness taken over $`\mathbb R`$. Explicitly,
```math
C^\infty(U(J_\varepsilon),E)=\bigl\{f\colon U(J_\varepsilon)\to E\mid \exists F\colon M_n(\mathbb C)\to E,\ F\text{ is }C^\infty\text{ over }\mathbb R\text{ and }\forall g\in U(J_\varepsilon),\ f(g)=F(\iota(g))\bigr\}.
```
The zero function, addition, and complex scalar multiplication are inherited pointwise from the ambient function space. They preserve this set by taking the zero extension, adding extensions, and multiplying an extension by a complex scalar, respectively.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RightDerivatives.lean#L43-L43)

```lean
/-- The space of smooth E-valued functions on U(J) for J=diag(ε), ε a vector of signs. -/
abbrev SmoothU := (.funLeft ℂ E (·.1.1 : USign ε → _) ∘ₗ (SmoothMat ..).subtype).range
```
