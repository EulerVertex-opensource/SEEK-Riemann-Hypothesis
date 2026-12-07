---
type: definition
title: "Inverse image of a Bessel frame vector"
status: draft
depends_on: [grh_bessel_frame, grh_shape_2, grh_bessel_index, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "orbitPoint"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "27-27"
  statement_hash: "ce1b843b2ff2"
  proof_hash: "7295c88b8ad7"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$ is distinguished. Set $`I_{\mathrm{mid}}=\kappa\sqcup\{\ast\}`$ and $`I=I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup(I_{\mathrm{mid}}\sqcup\{0,\ldots,\varrho-1\})`$, the [Bessel index set](grh_bessel_index.md). The two outer copies index $`e_1,\ldots,e_\varrho`$ and $`e_1^*,\ldots,e_\varrho^*`$, respectively. The singleton in $`I_{\mathrm{mid}}`$ indexes $`z`$.

Let $`T`$ be an $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix over $`A`$. Its [split Gram matrix](grh_split_gram.md) $`J_T`$ on $`I`$ has middle block $`T`$, identity blocks pairing the two outer copies, and zero blocks elsewhere. Write $`U(J_T)=\{g\in\mathrm{GL}_I(A)\mid g^{\mathrm H}J_Tg=J_T\}`$, where $`g^{\mathrm H}`$ is the conjugate transpose.

For $`b\in\{0,\dots,\varrho\}`$ and $`g\in U(J_T)`$, let $`j_b=f_{\mathfrak s}(b)\in I`$ be the [Bessel frame](grh_bessel_frame.md) index: the index of $`e_{b+1}`$ if $`b<\varrho`$ and the index of $`z`$ if $`b=\varrho`$. Let $`f_b\in A^I`$ have coordinate $`1`$ at $`j_b`$ and $`0`$ at every other index. We write $`g^{-1}f_b`$ for the moved frame vector

```math
g^{-1}f_b\in A^I.
```

Equivalently, its coordinate at each $`i\in I`$ is $`(g^{-1})_{i,j_b}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L27-L27)

```lean
/-- For b ≤ ϱ and an isometry g, the vector g⁻¹f_{b+1}, where f = (e₁, …, e_ϱ, z) is the frame. -/
def orbitPoint b (g : T.G) := g⁻¹.1.1 *ᵥ Pi.single (𝔰.besselFrame b) 1
```
