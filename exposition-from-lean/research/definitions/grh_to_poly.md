---
type: definition
title: "Linear map from Weyl coordinates to polynomials via the Gram matrix"
status: draft
depends_on: [grh_nabla_combination, grh_weyl_gram, grh_is_std_tableau_set, grh_tableau_poly, grh_weyl_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "toPoly"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "199-199"
  statement_hash: "7c020d3efafc"
  proof_hash: "ce21ac3d4b04"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, let $`n_\tau`$ be a finite set for each $`\tau\in\Phi`$, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. Put $`S=\bigsqcup_{\tau\in\Phi}n_\tau`$ and $`P_A=A[X_{s,c}\mid s\in S,\ c\in\mathbb N]`$ for a commutative ring $`A`$.

For each $`\tau`$, let $`E_\tau`$ be the finite set chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](grh_is_std_tableau_set.md) with row set $`n_\tau`$, height bound $`|n_\tau|`$, and multiplicities $`\kappa(\tau)`$. A filling in this set assigns an ordered $`h`$-tuple of rows to each of the $`\kappa(\tau)(h)`$ columns of height $`0\le h<|n_\tau|`$. The choice is a fixed fallback if no finite set satisfies the condition. Set $`I=\prod_{\tau\in\Phi}E_\tau`$. For $`i=(i_\tau)_\tau\in I`$, define

```math
b_i^{(A)}=\prod_{\tau\in\Phi}\Delta_{i_\tau}^{\iota_\tau},
\qquad \iota_\tau(a)=(\tau,a),
```

where $`\Delta_{i_\tau}^{\iota_\tau}`$ is the [tableau polynomial](grh_tableau_poly.md) over $`A`$, the minor product of the filling $`i_\tau`$ with its rows embedded by $`\iota_\tau`$. Write $`L_A\colon A^I\to P_A`$ for $`L_A(u)=\sum_{i\in I}u_i b_i^{(A)}`$; this is the [linear combination of the indexed products of minors](grh_nabla_combination.md) over $`A`$.

Let $`K=f^+_\kappa(Y^{\mathsf T}X)\in P_{P_{\mathbb Z}}`$ be the [Weyl kernel](grh_weyl_kernel.md) whose coefficient array is the universal array of variables $`Y_{s,c}`$ of the coefficient ring $`P_{\mathbb Z}=\mathbb Z[Y_{s,c}\mid s\in S,\ c\in\mathbb N]`$, while $`X`$ denotes the variables of $`P_{P_{\mathbb Z}}`$. The kernel substitutes $`Y^{\mathsf T}X`$ blockwise into the product of leading minors, using the first $`|n_\tau|`$ columns of the coefficient array $`Y`$ in block $`\tau`$. For each $`A`$, let $`s_A`$ be a chosen section of $`L_A`$: $`s_A(p)`$ is a preimage of $`p`$ under $`L_A`$ when one exists, and a fixed fallback otherwise. The [Weyl Gram matrix](grh_weyl_gram.md) $`G_{n,\kappa}`$ is the integer matrix with entries

```math
(G_{n,\kappa})_{ij}=\bigl(s_{\mathbb Z}((s_{P_{\mathbb Z}}(K))_i)\bigr)_j.
```

We also write $`G_{n,\kappa}`$ for the matrix over $`R`$ obtained by mapping each entry from $`\mathbb Z`$ to $`R`$. We write $`\mathrm{poly}_\kappa\colon R^I\to P_R`$ ($`n`$ implicit) for the $`R`$-linear map given by

```math
\mathrm{poly}_\kappa(\xi)
=L_R(G_{n,\kappa}\xi)
=\sum_{i\in I}\left(\sum_{j\in I}(G_{n,\kappa})_{ij}\,\xi_j\right)b_i^{(R)}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L199-L199)

```lean
/-- The linear map from coordinate vectors ξ to polynomials sending ξ to Σ_i (Gξ)_i b_i, with G
the Gram matrix and b_i the basis minor products. -/
def toPoly := PolyRep.nablaCombination κ ∘ₗ ((weylGram n κ).map (@Int.cast R _)).mulVecLin
```
