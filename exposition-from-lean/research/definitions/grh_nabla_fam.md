---
type: definition
title: "Borel semi-invariant polynomials for the family of rows indexed by the Sigma type, with the diagram weight of the ranks and multiplicities"
status: draft
depends_on: [grh_nabla_2, grh_diagram_weight, grh_rank_at, grh_borel_mul]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "nablaFam"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "102-102"
  statement_hash: "8792cc7680f5"
  proof_hash: "3c5ecb2a0fb1"
uses_definitions: []
---

## Statement

**Description.** We write $`\nabla_{R,n,\kappa}`$ for the module of Borel semi-invariant polynomials in the rows $`(\tau,a)`$, with $`a\in n_\tau`$ and row colour $`\tau`$, whose weight is the diagram weight built from the ranks $`|n_\tau|`$ and the multiplicities $`\kappa`$.

**Setting.** $`R`$ is a commutative ring and $`\Phi`$ is a finite set. For each $`\tau\in\Phi`$, $`n_\tau`$ is a finite set. Put $`m=\coprod_{\tau\in\Phi} n_\tau`$, with colouring $`c\colon m\to\Phi`$ the projection $`(\tau,a)\mapsto\tau`$. Let $`\kappa:\Phi\to\mathbb N\to\mathbb N`$ and let $`N_\tau=|n_\tau|`$ be the [rank](grh_rank_at.md) at $`\tau`$.

**Definition.**

```math
\nabla_{R,n,\kappa}=\nabla_c(\ell)\subseteq R[y_{a,j}: a\in m,\ j\in\mathbb N],\qquad \ell=\lambda_{N,\kappa}
```

Here $`\nabla_c(\ell)`$ is the [module of Borel semi-invariant polynomials](grh_nabla_2.md) of weight $`\ell`$ over $`R`$, and $`\lambda_{N,\kappa}`$ is the [diagram weight](grh_diagram_weight.md). The weight $`\ell\colon\Phi\times\mathbb N\to\mathbb N`$, finitely supported, is

```math
\ell=\sum_{\tau}\sum_{h< N_\tau}\kappa_\tau(h)\sum_{i< h}\delta_{(\tau,i)},\qquad\text{so}\qquad \ell(\tau,i)=\sum_{i< h< N_\tau}\kappa_\tau(h).
```

For a weight $`\ell`$, the module $`\nabla_c(\ell)`$ is the set of $`f`$ in $`R[y_{a,j}]`$ satisfying the following identity in $`R[\beta_{\tau,i,j}][y_{a,j}]`$. Here $`\beta_{\tau,i,j}`$ are independent variables:

```math
f\Big(y_{a,j}\mapsto \sum_{i=0}^{j} y_{a,i}\,\beta_{c(a),i,j}\Big)=\Big(\prod_{(\tau,i)\in\mathrm{supp}\ell}\beta_{\tau,i,i}^{\ell(\tau,i)}\Big)\, f .
```

The substitution is $`y\mapsto y\beta_\tau`$ with $`\beta_\tau`$ upper triangular, one matrix for each colour $`\tau`$ of the row. It is the $`R`$-algebra homomorphism that sends the variables $`y`$ to the [row-coloured Borel product](grh_borel_mul.md) $`y\cdot_c\beta`$, and $`f`$ on the right-hand side is viewed in the target through the inclusion of $`R[y]`$ that sends each variable to itself.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L102-L102)

```lean
abbrev nablaFam := nabla R (@Sigma.fst _ n) (diagramWeight (rankAt n) κ)
```
