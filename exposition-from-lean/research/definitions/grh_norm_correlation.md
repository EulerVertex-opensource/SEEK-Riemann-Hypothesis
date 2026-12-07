---
type: definition
title: "Normalized Bessel correlation"
status: draft
depends_on: [grh_open_cell_const, grh_shape_k, grh_bessel_correlation, grh_weyl_elem, lib_unitary_group_volume, grh_haar_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "normCorrelation"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "67-69"
  statement_hash: "38aed90fcb0f"
  proof_hash: "da1fee437d86"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`k=|\kappa|`$, the [number of indices](grh_shape_k.md). Let $`J_1`$ be the Hermitian Gram matrix for the space with $`\varrho`$ hyperbolic pairs $`(e_a,e_a^*)`$, indexed by $`0\le a<\varrho`$, an identity block on the summand indexed by $`\kappa`$, and a block $`-1`$ on the line spanned by $`z`$. Let $`G_1`$ be the group of complex invertible matrices $`g`$ satisfying $`g^*J_1g=J_1`$, where $`g^*`$ is the conjugate transpose. Equip $`G_1`$ with the [Cayley-chart measure](grh_haar_u.md) $`\mu=\mu_{J_1}`$, the default measure on this group.

Given $`y\in G_1`$, a finite index set $`I`$, a function $`W\colon G_1\to\mathbb C^I`$ (with the standard Hermitian inner product), and a sequence $`p\colon\mathbb N\to\mathbb C^\times`$, write $`p_a`$ for the underlying nonzero complex number at index $`a`$. Let $`w_p=w_{T_1,\varrho}(p)\in G_1`$ be the [Weyl element](grh_weyl_elem.md) that sends $`e_a`$ to $`p_a e_a^*`$ and $`e_a^*`$ to $`\overline{p_a}^{-1}e_a`$ for $`0\le a<\varrho`$ and fixes the other basis vectors; here $`T_1=\mathrm{diag}(I_\kappa,-1)`$ is the middle block of $`J_1`$. Recall the [volume of the compact unitary group](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md) and the [open-cell constant](grh_open_cell_const.md)

```math
\mathrm{vol}U(m)=\prod_{0\le i< m}\frac{2\pi^{i+1}}{i!},\qquad
c_{G,\mathfrak s}=\frac{\mathrm{vol}U(k)}{\mathrm{vol}U(k+2\varrho+1)}\frac{2\pi^k}{(k-1)!}.
```

For a real number $`t`$, write $`\sqrt{t}_{\mathbb R}=\sqrt{\max(t,0)}`$ for the real square root, extended by $`0`$ to negative arguments. We write $`\mathcal C_{\mathfrak s,I}(y,W,p)`$ for the normalized [Bessel correlation](./grh_bessel_correlation.md): the element of $`\mathbb C^{I\times I}`$ whose coordinate at each $`(i,j)\in I\times I`$ is

```math
\left(
\frac{\sqrt{c_{G,\mathfrak s}}_{\mathbb R}\,\bigl(\sqrt{|p_{\varrho}|^2-1}_{\mathbb R}\bigr)^{k-1}}{|I|}
\prod_{0\le a<\varrho}|p_a|^{k+1+2(\varrho-(a+1))}
\right)
\int_{G_1} W_i(x)\,\overline{W_j\bigl((w_p y)^{-1}x\bigr)}\,d\mu(x).
```

The integral is the $`(i,j)`$ coordinate of the [Bessel correlation](grh_bessel_correlation.md) $`\mathcal C_\mu(W,w_py)`$. The factor in parentheses is a real scalar and $`|I|`$ is taken as a real denominator. The exponent subtractions are in $`\mathbb N`$. They agree with ordinary subtraction because $`k_0\in\kappa`$ and the product only uses $`a<\varrho`$. A zeroth power is $`1`$, including at base zero. Empty products are $`1`$. In particular, when $`\varrho=0`$, $`w_p`$ is the identity and the square-root factor still uses $`p_0`$. Division by zero gives $`0`$, so the scalar is $`0`$ when $`I`$ is empty and the output is the unique vector indexed by $`I\times I`$. A coordinate integral whose integrand is not integrable is defined to be $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L67-L69)

```lean
/-- The tensor J(w_p y) of `besselCorrelation` times √c_G·√(|p_ϱ|² −
1)^(k−1)·|I|⁻¹·∏_{a<ϱ}|p_a|^(k+1+2(ϱ−a−1)), where w_p is the Weyl element of length ϱ, k =
|κ|, c_G = `Shape.openCellConst`. -/
def normCorrelation p := (√𝔰.openCellConst * √(‖(p 𝔰.ϱ).1‖ ^ 2 - 1) ^ (𝔰.k - 1) / card I * ∏ a ∈
  .range 𝔰.ϱ, ‖(p a).1‖ ^ (𝔰.k + 1 + 2 * (𝔰.ϱ - (a + 1)))) • besselCorrelation volume W
  (weylElem 𝔰.ϱ p * y)
```
