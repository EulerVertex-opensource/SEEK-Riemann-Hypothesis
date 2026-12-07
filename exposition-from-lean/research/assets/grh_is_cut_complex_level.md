---
type: lemma
title: "Cut Bessel functions at the complex level"
status: draft
source:
  kind: note
depends_on: [grh_exists_norm_le_of_bessel_size_le]
uses_definitions: [grh_is_cut_pair, grh_real_place_sizes, grh_bessel_u, grh_fi_level, grh_is_bessel_function, grh_wave, grh_is_bessel, grh_in_cut, grh_bessel_size]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCutBessel.isCut_complexLevel"
  module: "New.RealPlace.ComplexShells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexShells.lean"
  lines: "28-30"
  statement_hash: "e60903001910"
  proof_hash: "f4d6109cbdc0"
---

## Statement

Let $`s,n\in\mathbb N`$, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set and $`k_0\in\kappa`$, and let $`I`$ be a finite index set. Write $`G_1`$ for the complex unitary group of the form with $`\varrho`$ hyperbolic planes, the identity form on $`X_0=\mathbb C^\kappa`$, and Gram entry $`-1`$ on the line spanned by $`z`$. Let $`F\colon G_1\to\mathbb C^I`$ be continuous, with $`\mathbb C^I`$ given its Euclidean norm. Let $`\rho,b\in\mathbb R`$, let $`\mathrm{rep}\colon U(X_0)\to U(\mathbb C^I)`$ be a monoid homomorphism, and let $`F_0\colon G_1\to\mathbb C^I`$ be continuous. Assume that $`F`$ is a cut Bessel function for $`(\mathrm{rep},\rho,s,b,F_0,n)`$, meaning that the pair with full member $`F_0`$ and cut member $`F`$ is a [cut pair](../definitions/grh_is_cut_pair.md) for $`(b,n,\mathrm{rep})`$ and that $`(\rho,s,b)`$ satisfies the [real-place size conditions](../definitions/grh_real_place_sizes.md) for $`\mathfrak s`$.

Then $`F`$ is a cut Bessel function for the complex level $`L_{\mathbb C}`$ associated with those size data. Explicitly, $`F`$ is strongly measurable, there is a real constant $`C`$ such that $`\|F(x)\|\le C`$ for every $`x\in G_1`$, and for every $`u\in\mathsf U`$ and every $`x\in G_1`$,

```math
F(ux)=\exp\!\bigl(\sigma(u)-\overline{\sigma(u)}\bigr)F(x).
```

Here $`\mathsf U`$ is the [block unitriangular subgroup](../definitions/grh_bessel_u.md) of $`G_1`$, consisting of block upper unitriangular elements for the grading by the [level of an index](../definitions/grh_fi_level.md), and $`\sigma(u)`$ is the sum of the entries immediately above the diagonal in the block indexed by the ordered frame $`(e_1,\ldots,e_{\varrho},z)`$. For every $`x\in G_1`$ with $`F(x)\ne 0`$, there exists $`u\in\mathsf U`$ such that $`\|ux\|_{\mathrm{op}}\le\rho`$, where the operator norm is that of the underlying matrix in the standard coordinates of the whole space.

## Proof

Since $`(F_0,F)`$ is a cut pair, its cut member $`F`$ is a [Bessel function](../definitions/grh_is_bessel_function.md) for $`\mathrm{rep}`$. This gives strong measurability and a single bound for $`\|F(x)\|`$ on all of $`G_1`$. Its transformation law under $`\mathsf U`$ gives the displayed transformation law, since the [wave function](../definitions/grh_wave.md) sends $`c`$ to $`\exp(c-\overline c)`$. The additive character of the complex place $`\mathbb C`$ is this same function $`\mathrm{wave}`$. The unit parameter $`g`$ of the complex level is $`1`$, so its frequency $`g^{-1}`$ is $`1`$. Thus the transformation law and the bounded measurability are precisely the conditions for a [Bessel function of frequency](../definitions/grh_is_bessel.md) $`1`$.

Now fix $`x\in G_1`$ with $`F(x)\ne 0`$. By the cut-pair condition, $`x`$ [lies in the cut](../definitions/grh_in_cut.md) for $`b`$, that is,

```math
\lVert x\rVert_{\mathsf S}\le b^{6(\varrho+1)+2},
```

where $`\lVert x\rVert_{\mathsf S}`$ is the [Bessel size](../definitions/grh_bessel_size.md). The size condition $`\rho=b^{6(\varrho+1)+2}`$ makes the right-hand side equal to $`\rho`$. Applying [the operator-norm bound from Bessel size](grh_exists_norm_le_of_bessel_size_le.md) with threshold $`\rho`$ gives $`u\in\mathsf U`$ with $`\|ux\|_{\mathrm{op}}\le\rho`$. By the definition of $`L_{\mathbb C}`$, this is exactly membership of $`ux`$ in the level's box. The frequency-$`1`$ Bessel property and this implication at every nonzero point are the two conditions for $`F`$ to be cut for $`L_{\mathbb C}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/ComplexShells.lean#L28-L30)

```lean
lemma isCut_complexLevel : hF.complexLevel.IsCut F := have h := hF.isBesselFunction .cut
  ⟨⟨h.1, by simpa using h.2⟩,
    (_root_.exists_norm_le_of_besselSize_le <| hF.rho_eq ▸ hF.inCut_of_ne_zero _ ·)⟩
```
