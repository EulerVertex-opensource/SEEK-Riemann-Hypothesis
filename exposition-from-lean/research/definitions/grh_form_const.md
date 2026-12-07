---
type: definition
title: "Normalization constant for a cut Bessel pair"
status: draft
depends_on: [lib_unitary_group_volume, grh_shape_k, grh_shape_r, grh_is_cut_pair, grh_bessel_quot_measure, grh_is_bessel_function, grh_in_cut, grh_bessel_u, grh_real_place_sizes, grh_haar_ratio]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCutBessel.formConst"
  module: "New.RealPlace.ComplexShells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexShells.lean"
  lines: "26-26"
  statement_hash: "a383f5f0e0b0"
  proof_hash: "94aa251cd24d"
uses_definitions: []
---

## Statement

Let $`s\in\mathbb N`$, let $`\mathfrak s`$ be a shape consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$, and let $`I`$ be a finite index set. Write $`k=|\kappa|`$ and $`r=2\varrho+k+1`$ for the ranks of $`X_0`$ and the whole space. Let $`G_1`$ be the complex unitary group of the whole space, whose Hermitian form has $`\varrho`$ hyperbolic planes, the identity Gram matrix on $`X_0`$, and Gram entry $`-1`$ on the remaining line spanned by $`z`$.

Let $`F:G_1\to\mathbb C^I`$ be continuous, with $`\mathbb C^I`$ carrying its Euclidean norm. Let $`\rho,b\in\mathbb R`$, let $`\tau:\mathrm U(\mathbf 1_\kappa)\to\mathrm U(\mathbf 1_I)`$ be a monoid homomorphism, let $`F_0:G_1\to\mathbb C^I`$ be continuous, and let $`n\in\mathbb N`$. Here $`\mathrm U(\mathbf 1_J)`$ is the group of invertible complex matrices indexed by $`J\times J`$ that preserve the identity Gram matrix $`\mathbf 1_J`$.

Assume $`h_F`$ witnesses that $`F`$ is a cut Bessel function for $`(\tau,\rho,s,b,F_0,n)`$: it consists of a cut-pair component and a real-place size component. The cut-pair component says that $`(W_{\mathrm{full}},W_{\mathrm{cut}})=(F_0,F)`$ is a [cut pair](grh_is_cut_pair.md). Write $`d\dot g_{\mathfrak s}`$ for the [Bessel quotient measure](grh_bessel_quot_measure.md) and $`\|\cdot\|_e`$ for the norm valued in $`[0,\infty]`$. The cut-pair component requires the following.

- For each side $`t\in\{\mathrm{full},\mathrm{cut}\}`$, $`W_t`$ is a [Bessel function](grh_is_bessel_function.md) for $`\tau`$.
- $`F_0`$ is integrable with respect to $`d\dot g_{\mathfrak s}`$.
- The squared norm integrals satisfy

  $`\displaystyle \int_{G_1}\|F_0(y)\|_e^2\,d\dot g_{\mathfrak s}(y)=|I|, \qquad \int_{G_1}\|F(y)\|_e^2\,d\dot g_{\mathfrak s}(y)\le |I|.`$

- For every $`y\in G_1`$, $`F(y)\ne 0`$ implies that $`y`$ [lies in the cut](grh_in_cut.md) for $`b`$.
- The squared difference satisfies

  $`\displaystyle \int_{G_1}\|F(y)-F_0(y)\|_e^2\,d\dot g_{\mathfrak s}(y) \le \bigl(\max((b^{-1})^{5r^2},0)\bigr)^2|I|.`$

- There exist a measurable function $`A:G_1\to[0,\infty]`$ invariant under left multiplication by the [block unitriangular subgroup](grh_bessel_u.md) $`\mathsf U`$ and a finite measure $`m`$ on $`G_1`$ such that, for every side $`t`$ and every $`y\in G_1`$, $`c(y)\|W_t(y)\|_e\le A(y)`$. Here $`c(y)=1`$ if $`F_0(y)=F(y)`$ and $`c(y)=\max(b^{3r^3n},0)`$ otherwise. For every $`y\in G_1`$, $`A(y)\le m(\{g\in G_1:yg\text{ lies in the cut for }b\})`$, and

  $`\displaystyle m(G_1)\int_{G_1} A(y)\,d\dot g_{\mathfrak s}(y) \le \max(b^{2r^3},0)\,|I|.`$

These are nonnegative extended-real integrals, with $`|I|`$ viewed in $`[0,\infty]`$ and $`\max(x,0)`$ viewed in $`[0,\infty]`$.

The real-place size component of $`h_F`$ states the [numerical size conditions at a real place](grh_real_place_sizes.md), with $`d=\varrho+1`$:

```math
\rho=b^{6d+2},\quad 8r\le\rho,\quad k=s+3d+2,\quad
10^9d^3< s,\quad d^7\le k,\quad 10^8\le\varrho,\quad 2\le b.
```

Let $`\lambda_{\mathrm{Haar}}\in[0,\infty]`$ be the [Haar ratio](grh_haar_ratio.md) of this component. It is a scalar for which the group measure $`\mathsf M`$ of the associated complex level $`L_{\mathbb C}`$ is $`\lambda_{\mathrm{Haar}}`$ times the designated Haar measure on $`G_1`$. Write $`\lambda_{\mathbb R}`$ for the real number underlying $`\lambda_{\mathrm{Haar}}`$, which is the usual real value for finite $`\lambda_{\mathrm{Haar}}`$ and is $`0`$ for $`\lambda_{\mathrm{Haar}}=\infty`$. For $`j\in\mathbb N`$, the [compact unitary volume factor](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md) is

```math
\mathrm{vol}U(j)=\prod_{i=0}^{j-1}\frac{2\pi^{i+1}}{i!},
```

with empty product $`1`$. We write $`c_{\mathrm{cut}}`$ for the real-valued constant

```math
c_{\mathrm{cut}}
=\frac{\mathrm{vol}U(k)/\mathrm{vol}U(r)}{(\lambda_{\mathbb R}\,|I|)^2},
```

where $`|I|`$ is viewed in $`\mathbb R`$ and real division uses the convention $`x/0=0`$. In particular, the formula gives $`0`$ if $`I`$ is empty or $`\lambda_{\mathbb R}=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/ComplexShells.lean#L26-L26)

```lean
/-- The number (vol U(k)/vol U(r))/(λ|I|)², with k, r the ranks of X₀ and the whole space, and λ
= `RealPlaceSizes.haarRatio` the ratio of 𝖬 to the Haar measure of G₁. -/
def formConst := volU 𝔰.k / volU 𝔰.r / (hF.haarRatio.toReal * card I) ^ 2
```
