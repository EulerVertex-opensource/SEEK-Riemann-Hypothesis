---
type: definition
title: "The packet constant of a filling datum"
status: draft
depends_on: [grh_reduced_image, grh_unip_order, grh_filling_classes, grh_siegel_const, grh_filling_g_fin, grh_lat_middle]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.packetConst"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "284-284"
  statement_hash: "c62ec4dd854e"
  proof_hash: "9de9ca27b430"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a shape consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. For a filling datum $`S`$ over $`E`$ of shape $`\mathfrak{s}`$, put $`k=|\kappa|`$, let $`f`$ be the number of infinite places of $`E`$, and put $`g=g_0g_1`$, where $`g_0,g_1`$ are the two level primes of $`S`$. We write $`a_*`$ for the packet constant of $`S`$, the real number

```math
a_*=|\overline{\mathsf S}|\,g^{f\varrho(2k+2\varrho+1)}\,|\mathcal C_S|\,c_*.
```

The cardinalities and the power of $`g`$ (the [unipotent order](grh_unip_order.md)) are taken as natural numbers and viewed as real numbers in the product. Here $`\mathsf S`$ is the Bessel subgroup of the [finite adelic unitary group](grh_filling_g_fin.md) $`G^{\mathrm{lat}}_f`$, consisting of the elements that are unitriangular on the frame $`(e_1,\ldots,e_{\varrho},z)`$. The group $`G^{\mathrm{lat}}_f`$ uses the form with $`\varrho`$ hyperbolic pairs and the [middle Gram matrix in the lattice basis](grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,\mathbb A_f}`$. Let $`K^{\mathrm{lat}}`$ be the subgroup of $`G^{\mathrm{lat}}_f`$ whose matrices in this basis are invertible over the ring of integral finite adeles of $`E`$. Then $`\overline{\mathsf S}`$ is the [reduced image](grh_reduced_image.md) of $`\mathsf S`$, the image of $`\mathsf S\cap K^{\mathrm{lat}}`$ under entrywise reduction at all the chosen places. Its ambient group is

```math
\mathsf G_S=\prod_{i\in\{0,1\}}\prod_{w\in \mathcal P_i}\mathrm{GL}_{2\varrho+k+1}(k_w),
```

where $`\mathcal P_i`$ is the set of chosen places of $`S`$ over $`g_i`$ and $`k_w`$ is the residue field of the completion of $`E`$ at $`w`$. The finite set $`\mathcal C_S=\Gamma_{0,f}\backslash G_{0,f}/K_c`$ is the [double-coset set](grh_filling_classes.md) for the standard Hermitian form on $`E^\kappa`$. Here $`G_{0,f}`$ is its finite adelic unitary group, $`\Gamma_{0,f}`$ is the image of its rational unitary group in $`G_{0,f}`$, and $`K_c`$ is the column level of $`S`$.

Finally, with $`N`$ the natural number of $`S`$, $`D=|\mathrm{disc}E|`$, and $`r_2`$ the number of complex places of $`E`$, the [Siegel factor](grh_siegel_const.md) is

```math
c_*=\left(\frac{\pi^k}{(k-1)!\,N^k}\right)^f\sqrt{\sqrt D}\left(\frac{2^{r_2}}{\sqrt D}\right)^k.
```

The factor $`2^{r_2}/\sqrt D`$ is the volume $`\mathrm{vol}_{\widehat{\mathcal O}}(E)`$ assigned to the ring of integral finite adeles. The distinguished index $`k_0`$ ensures $`k\ge 1`$, so $`(k-1)!`$ uses the ordinary predecessor.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L284-L284)

```lean
/-- The constant a_* = |S̄| · g^(fϱ(2k + 2ϱ + 1)) · (number of classes) · c_*, with S̄ the image
in Gq of the Bessel subgroup, k = |κ|, f the number of infinite places. -/
def packetConst := Nat.card (S.reducedImage besselS) * S.unipOrder * card S.Classes * S.siegelConst
```
