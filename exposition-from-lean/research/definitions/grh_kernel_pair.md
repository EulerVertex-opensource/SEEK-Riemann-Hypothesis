---
type: definition
title: "Archimedean kernel pair for opposite parameters"
status: draft
depends_on: [grh_type_kernel, grh_ds_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "kernelPair"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "357-357"
  statement_hash: "7163349c55b9"
  proof_hash: "6ff8bd1508d3"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given here by a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{1,-1\}`$, and let $`l\colon V_E^\infty\to(n\to\mathbb Z)`$ be any family of integer-valued parameters on the set $`V_E^\infty`$ of infinite places. Put $`J=\mathrm{diag}(s)`$ and $`G_\infty(E,s)=\prod_{w\in V_E^\infty}U(J)`$, where $`U(J)`$ is the complex unitary group preserving the Hermitian form with matrix $`J`$.

We write $`e^{(d)}_{l,s}`$ for the archimedean kernel pair: it assigns to each Boolean $`d`$ a function $`G_\infty(E,s)\to\mathbb C`$. For $`x=(x_w)_w\in G_\infty(E,s)`$, its value is

```math
e^{(d)}_{l,s}(x)=\prod_{w\in V_E^\infty}e_{l_w^{(d)}/2}(x_w),
\qquad
l_w^{(d)}=\begin{cases}
l(w),&d=\mathrm{false},\\
-l(w),&d=\mathrm{true}.
\end{cases}
```

Here negation is pointwise on $`n`$, so $`l_w^{(d)}=(-1)^dl(w)`$ is the conditional negation, and $`e_\lambda`$ is the [discrete-series kernel](grh_ds_kernel.md), the local kernel used in the [product kernel](grh_type_kernel.md) $`e_{l,s}`$; thus $`e^{(d)}_{l,s}=e_{(-1)^dl,s}`$. The product takes one factor for each infinite place, with the empty product equal to $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L357-L357)

```lean
/-- The pair formed by the kernels `typeKernel` of the parameter l (at false) and of −l (at
true). -/
def kernelPair d := typeKernel (negIf d l) s
```
