---
type: definition
title: "Weyl Gram matrix of the minor-product kernel"
status: draft
depends_on: [grh_nabla_combination, grh_weyl_kernel, grh_std_tableau, grh_is_std_tableau_set, grh_tableau_poly, grh_highest_poly, grh_tableau]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylGram"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "194-195"
  statement_hash: "850b97f6ebd8"
  proof_hash: "f43bcf375742"
uses_definitions: []
---

## Statement

Let $`\Phi`$ be a finite set, let $`n_\tau`$ be a finite row set for each $`\tau\in\Phi`$, and let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$. Write $`r_\tau=|n_\tau|`$, $`E=\bigsqcup_{\tau\in\Phi}n_\tau`$, and $`D=E\times\mathbb N`$. We write $`G_{n,\kappa}`$ for the Weyl Gram matrix, an integer matrix whose rows and columns are both indexed by

```math
I=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau).
```

Here $`\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau)`$ is the set of [chosen standard tableaux](grh_std_tableau.md): the fillings in the set chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](grh_is_std_tableau_set.md) with those parameters.

For a commutative ring $`S`$, let $`b_i^S(u)\in S[u_d\mid d\in D]`$ be the product over $`\tau\in\Phi`$ of the [tableau polynomials](grh_tableau_poly.md) $`\Delta^{\iota_\tau}_{T_\tau}`$ over $`S`$, where $`T_\tau`$ is the underlying filling of $`i_\tau`$ and the rows are embedded by $`\iota_\tau(a)=(\tau,a)`$. Define the $`S`$-linear map $`C_S`$ on functions $`\xi\colon I\to S`$ by

```math
C_S(\xi)=\sum_{i\in I}\xi(i)b_i^S(u).
```

This is the [linear combination of the indexed products of minors](grh_nabla_combination.md). Take $`A=\mathbb Z[y_d\mid d\in D]`$. Use $`u=y`$ for $`C_{\mathbb Z}`$ and independent variables $`u=x`$ for $`C_A`$. To form the kernel $`K`$, start with the [highest polynomial](grh_highest_poly.md) $`f^+_{\kappa,r}`$ over $`A`$ on the row blocks $`\mathrm{Fin}(r_\tau)`$. This polynomial is the product over $`\tau\in\Phi`$ of the tableau polynomials $`\Delta^{\iota_\tau}_{T^0_\tau}`$ over $`A`$, with row embedding $`\iota_\tau(p)=(\tau,p)`$, where $`T^0_\tau\in\mathcal T(\mathrm{Fin}(r_\tau),r_\tau,\kappa_\tau)`$ is the [tableau](grh_tableau.md) with $`T^0_\tau(h,j,a)=a`$ for every height $`h< r_\tau`$, every copy index $`j`$, and every $`a\in\mathrm{Fin}(h)`$. At each height index $`h`$ and each copy index of that filling, the row map is the canonical inclusion $`\mathrm{Fin}(h)\subseteq\mathrm{Fin}(r_\tau)`$. Apply the $`A`$-algebra substitution that sends the variable $`v_{(\tau,p),q}`$ of $`f^+_{\kappa,r}`$, for $`p\in\mathrm{Fin}(r_\tau)`$ and $`q\in\mathbb N`$, to

```math
\sum_{a\in n_\tau}y_{(\tau,a),p}\,x_{(\tau,a),q},
```

where the $`y`$ column is the natural-number value of $`p`$. The resulting polynomial $`K`$, the [Weyl kernel](grh_weyl_kernel.md) $`f^+_\kappa(y^{\mathsf T}x)`$, lies in $`A[x_d\mid d\in D]`$.

For each ring $`S`$ as above, let $`s_S`$ be a chosen section of $`C_S`$: $`s_S(p)`$ is a preimage of $`p`$ under $`C_S`$ when one exists, and an arbitrary function $`I\to S`$ otherwise. For $`i,j\in I`$, the entry in row $`i`$ and column $`j`$ is

```math
(G_{n,\kappa})_{ij}
=\Bigl(s_{\mathbb Z}\bigl((s_A(K))(i)\bigr)\Bigr)(j).
```

The first selection gives a function $`I\to A`$. The second acts on its value at $`i`$ and gives a function $`I\to\mathbb Z`$, whose value at $`j`$ is the matrix entry.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L194-L195)

```lean
/-- The Gram matrix: the integer matrix G of coefficients of the kernel f(yᵀx) in the
minor-product basis, so that the kernel is Σ G_ij b_i(x) b_j(y). -/
def weylGram := of (invFun (PolyRep.nablaCombination (R := ℤ) κ) ∘ invFun
  (PolyRep.nablaCombination κ) (weylKernel n κ X))
```
