---
type: definition
title: "Embedding the unitary group of $X_0$ into $G_1$"
status: draft
depends_on: [grh_to_bessel_h]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "embedH"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "182-182"
  statement_hash: "fd1d7ac43968"
  proof_hash: "5ecd3332e9b1"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Write $`X_0=\mathbb C^\kappa`$. In the block order $`(e_j)_{0\le j<\varrho}`$, the coordinate basis of $`X_0`$, $`z`$, and $`(e_j^*)_{0\le j<\varrho}`$, the full Gram matrix is

```math
J_{T_1}=\begin{pmatrix}
0&0&0&I_{\varrho}\\
0&I_{\kappa}&0&0\\
0&0&-1&0\\
I_{\varrho}&0&0&0
\end{pmatrix}.
```

Here $`I_\kappa`$ is the identity matrix indexed by $`\kappa`$, and $`G_1`$ is the subgroup of invertible complex matrices $`g`$ on this basis satisfying $`g^*J_{T_1}g=J_{T_1}`$, where $`g^*`$ denotes conjugate transpose. For every $`h\in U(I_\kappa)=\{h\in\mathrm{GL}(X_0):h^*h=I_\kappa\}`$, we write $`\iota_{\mathfrak s,1}(h)`$ for the element of $`G_1`$ with underlying matrix

```math
\mathrm{diag}(I_{\varrho},h,1,I_{\varrho}).
```

All off-diagonal blocks are zero. This is the value at $`h`$ of the [block-diagonal embedding](grh_to_bessel_h.md) $`\iota_{\mathfrak s,N}`$ for the shape $`\mathfrak{s}`$ and the form parameter $`N=1\in\mathbb C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L182-L182)

```lean
/-- For h in the unitary group U(κ), the element of G₁ acting as h on X₀ and as the identity on
the other basis vectors. -/
abbrev embedH h := (toBesselH 𝔰 1 h : 𝔰.G₁)
```
