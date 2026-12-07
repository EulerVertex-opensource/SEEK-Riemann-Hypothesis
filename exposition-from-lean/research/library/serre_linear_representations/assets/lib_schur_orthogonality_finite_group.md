---
type: theorem
title: "Schur orthogonality for matrix coefficients of a finite group"
status: draft
source:
  kind: textbook
  paper_id: serre_linear_representations
  location: "§2.2, Corollary 1 to Proposition 4 (Schur's lemma), p. 13 (PDF p. 21); Corollaries 2 and 3, p. 14 (PDF p. 22)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a finite group of order $`g`$, and let $`\rho^1\colon G\to\mathrm{GL}(V_1)`$ and $`\rho^2\colon G\to\mathrm{GL}(V_2)`$ be irreducible linear representations of $`G`$ on finite-dimensional complex vector spaces. For a linear map $`h\colon V_1\to V_2`$ put

```math
h^0=\frac1g\sum_{t\in G}\rho^2(t)^{-1}\,h\,\rho^1(t).
```

1. If $`\rho^1`$ and $`\rho^2`$ are not isomorphic, then $`h^0=0`$ for every $`h`$.
2. If $`V_1=V_2`$ and $`\rho^1=\rho^2`$ has degree $`n`$, then $`h^0=\frac1n\mathrm{Tr}(h)\cdot\mathrm{Id}`$ for every $`h`$.

In matrix form, let $`\rho^1(t)=(r_{i_1j_1}(t))`$ and $`\rho^2(t)=(s_{i_2j_2}(t))`$ in chosen bases. If $`\rho^1`$ and $`\rho^2`$ are not isomorphic, then for all indices

```math
\frac1g\sum_{t\in G}s_{i_2j_2}(t^{-1})\,r_{j_1i_1}(t)=0,
```

and if $`\rho^1=\rho^2`$ has degree $`n`$ and the same basis is used for both, then

```math
\frac1g\sum_{t\in G}s_{i_2j_2}(t^{-1})\,r_{j_1i_1}(t)=\frac1n\,\delta_{i_2i_1}\,\delta_{j_2j_1}.
```
