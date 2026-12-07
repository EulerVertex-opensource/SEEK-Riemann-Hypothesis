---
type: definition
title: "Matrix of the Eichler map"
status: draft
depends_on: [lib_eichler_transformation]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eichlerMap"
  module: "Lib.DiscreteSeries.Bruhat.EichlerMaps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/EichlerMaps.lean"
  lines: "19-19"
  statement_hash: "e006bc167b9b"
  proof_hash: "40559f37a164"
---

## Statement

Let $`A`$ be a commutative ring with involution $`a\mapsto a^*`$, and let $`N`$ be a finite index set. Given a matrix $`J\in A^{N\times N}`$, vectors $`x,u\in A^N`$, and a scalar $`\varsigma\in A`$, we write $`\mathrm{Eich}_J(x,u,\varsigma)\in A^{N\times N}`$ for the matrix of the Eichler map, given by the following formula for every $`i,j\in N`$.

```math
\mathrm{Eich}_J(x,u,\varsigma)_{ij}=\delta_{ij}+x_i\sum_{k\in N}u_k^*J_{kj}-(u_i+\varsigma x_i)\sum_{k\in N}x_k^*J_{kj}.
```

Here $`\delta_{ij}`$ is $`1`$ when $`i=j`$ and $`0`$ otherwise. With $`h_J(w,v)=\sum_{k,j\in N}w_k^*J_{kj}v_j`$, the matrix acts on each column vector $`v\in A^N`$ by $`\mathrm{Eich}_J(x,u,\varsigma)v=v+h_J(u,v)x-h_J(x,v)(u+\varsigma x)`$.

## Relation to the standard definition

When $`h_J`$ is hermitian, $`x`$ is isotropic for $`h_J`$, $`h_J(x,u)=0`$ and $`\varsigma+\varsigma^*=h_J(u,u)`$, the matrix $`\mathrm{Eich}_J(x,u,\varsigma)`$ is the matrix of the Eichler transformation $`E(x,u,\varsigma)`$ of [Eichler transformations](../library/eichler_quadratische_formen/definitions/lib_eichler_transformation.md) on $`V=A^N`$; the formula above is the matrix formula given there. Here the matrix is defined for all $`J`$, $`x`$, $`u`$ and $`\varsigma`$, without these conditions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/EichlerMaps.lean#L19-L19)

```lean
/-- The matrix of the Eichler map v ↦ v + h(u, v)x − h(x, v)(u + ςx), where h is the form of J. -/
noncomputable def eichlerMap := 1 + vecMulVec x (star u ᵥ* J) - vecMulVec (u + ς • x) (star x ᵥ* J)
```
