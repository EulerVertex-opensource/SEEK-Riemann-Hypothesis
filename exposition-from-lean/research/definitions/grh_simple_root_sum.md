---
type: definition
title: "Simple-root sum: sum of the superdiagonal entries of a unitary element on the frame e₁,…,e_ϱ,z"
status: draft
depends_on: [grh_bessel_frame, grh_shape_2, grh_bessel_index, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "simpleRootSum"
  module: "Lib.Adelic.Poincare.BesselSubgroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/BesselSubgroup.lean"
  lines: "50-50"
  statement_hash: "e616704c201f"
  proof_hash: "a6e6226755a1"
uses_definitions: []
---

## Statement

Setting: $`R`$ is a commutative ring with an involution. $`\mathfrak s`$ is a [shape](grh_shape_2.md), that is, a natural number $`\varrho`$, a finite index set $`\kappa`$, and a chosen index $`k_0\in\kappa`$. $`T`$ is a Gram matrix on the middle space $`V_\varrho=X_0\oplus\langle z\rangle`$, indexed by $`\kappa\sqcup\{*\}`$. The whole space has the [Bessel basis index set](grh_bessel_index.md)
```math
I_{\mathrm{Bessel}}=\{0,\dots,\varrho-1\}\sqcup\bigl((\kappa\sqcup\{*\})\sqcup\{0,\dots,\varrho-1\}\bigr),
```
whose three parts stand for $`e_1,\dots,e_\varrho`$, the basis of $`V_\varrho`$, and $`e^*_1,\dots,e^*_\varrho`$. The group attached to $`T`$ is the unitary group $`U(J_T)`$, where $`J_T`$ is the [split Gram matrix](grh_split_gram.md) with middle block $`T`$. It is the subgroup of $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(R)`$ of those $`g`$ with $`g^{\mathrm H}J_Tg=J_T`$. The matrix $`J_T`$ is the hyperbolic Gram matrix with $`\varrho`$ hyperbolic planes and $`T`$ in the middle block. The [Bessel frame](grh_bessel_frame.md) $`f\colon\{0,\dots,\varrho\}\to I_{\mathrm{Bessel}}`$ is given by $`(f(0),\dots,f(\varrho))=(e_1,\dots,e_\varrho,z)`$: it sends $`a<\varrho`$ to the index $`a`$ of the first summand, and $`\varrho`$ to the index $`z`$, which is $`*`$ in the middle summand.

Definition: we write $`\sigma_T`$ for the function $`U(J_T)\to R`$ given, for $`s\in U(J_T)`$, by
```math
\sigma_T(s)=\sum_{a=0}^{\varrho-1} s\bigl(f(a),f(a+1)\bigr),
```
where $`s(i,j)`$ is the entry of the underlying matrix of $`s`$ in row $`i`$ and column $`j`$. So the summand for $`a`$ is the entry in row $`f(a)`$ and column $`f(a+1)`$. Equivalently,
```math
\sigma_T(s)=\sum_{i=1}^{\varrho-1}s(e_i,e_{i+1})+s(e_\varrho,z)\qquad(\varrho\ge1).
```
This is the sum of the $`\varrho`$ entries just above the diagonal of the $`(\varrho+1)\times(\varrho+1)`$ block of $`s`$ on the frame indices. The last term is the entry in row $`e_\varrho`$ and column $`z`$. When $`\varrho=0`$ the sum is empty and $`\sigma_T(s)=0`$. Unitarity of $`s`$ only fixes the domain and is not used in the formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/BesselSubgroup.lean#L50-L50)

```lean
/-- For s in the unitary group, the sum σ(s) of the entries just above the diagonal of the block
of s on the frame indices e₁,…,e_ϱ,z. -/
def simpleRootSum := ∑ a, s.1 (𝔰.besselFrame (.castSucc a)) (𝔰.besselFrame a.succ)
```
