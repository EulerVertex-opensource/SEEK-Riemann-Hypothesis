---
type: definition
title: "Finite-part map from the adelic unitary group to the finite adelic unitary group in the lattice basis"
status: draft
depends_on: [grh_filling_g_2, grh_a, grh_filling_g_fin, grh_to_lat_basis, grh_bessel_index, grh_split_gram, grh_rat_middle, grh_middle_gram, grh_lat_middle, grh_lat_middle_gram, grh_bessel_lattice_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.adelicToFin"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "210-211"
  statement_hash: "7089b9da00f2"
  proof_hash: "1c2ff8622714"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type (a complex embedding $`\Phi_w`$ inducing each infinite place $`w`$), let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, and let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$, with level $`N`$ and idele $`\bar\pi`$. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for the [ring attached](grh_a.md) to $`E`$, with the product involution. On $`\mathbb A_{E,f}`$ the involution is $`c_{\mathbb A_f}`$, the map on finite adeles induced by complex conjugation $`c`$ of $`E`$. Let $`I_{\mathrm{Bessel}}=\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\}`$ be the [Bessel index set](grh_bessel_index.md).

For a commutative ring $`R`$ with involution, the [unitary group of the filling form](grh_filling_g_2.md) $`G(R)`$ is $`U(J_{T_{S,R}})`$. It is the subgroup of $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(R)`$ of the $`g`$ with $`g^{\mathsf H}J_Rg=J_R`$. Here $`J_R=J_{T_{S,R}}`$ is the [split Gram matrix](grh_split_gram.md) of $`\varrho`$ hyperbolic pairs plus the middle block $`T_{S,R}=T_N`$, the [standard Gram matrix of the middle summand](grh_rat_middle.md), which is the [block-diagonal middle Gram matrix](grh_middle_gram.md) $`T_N=\mathrm{diag}(I_\kappa,-N)`$, namely the identity on $`\kappa`$ and $`-N`$ at $`z`$, with $`N`$ viewed in $`R`$. The group $`G^{\mathrm{lat}}_f`$ is the same kind of unitary group over $`\mathbb A_{E,f}`$, but of $`J_{T^{\mathrm{lat}}_{S,\mathbb A_{E,f}}}`$ ([finite adelic unitary group in lattice coordinates](grh_filling_g_fin.md)). Here $`T^{\mathrm{lat}}_{S,\mathbb A_{E,f}}`$ is the [middle Gram matrix in the lattice basis](grh_lat_middle.md) $`T^{\mathrm{lat}}_{\mathfrak s}(N)`$ ([lattice-basis middle Gram matrix](grh_lat_middle_gram.md)), in which the $`k_0`$ diagonal entry is $`0`$, the $`k_0`$–$`z`$ entries are $`-1`$, and $`z`$ has $`-N`$.

**Definition.** We write $`g\mapsto g_f`$ for the group homomorphism $`G(\mathbb A_E)\to G^{\mathrm{lat}}_f`$ that is the composition of the following two steps.

Step 1. The entrywise map $`G(\mathbb A_E)\to G(\mathbb A_{E,f})`$ applies the ring projection $`\mathbb A_E\to\mathbb A_{E,f}`$, which keeps the finite-adelic component, to every matrix entry. This is well defined because the projection commutes with the involution, and because the image of $`J_{T_{S,\mathbb A_E}}`$ under the projection is $`J_{T_{S,\mathbb A_{E,f}}}`$, since [the split Gram matrix is preserved by entrywise ring maps](../assets/grh_map_split_gram_rat_middle.md).

Step 2. The [change to the lattice basis](grh_to_lat_basis.md) $`G(\mathbb A_{E,f})\to G^{\mathrm{lat}}_f`$ is the group isomorphism $`g\mapsto(B^{\mathrm{lat}})^{-1}gB^{\mathrm{lat}}`$. Here $`B^{\mathrm{lat}}=B^{\mathrm{lat}}(\bar\pi)\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(\mathbb A_{E,f})`$ is the [Bessel lattice basis matrix](grh_bessel_lattice_basis.md), the change-of-basis matrix. It satisfies $`(B^{\mathrm{lat}})^{\mathsf H}J_{T_{S,\mathbb A_{E,f}}}B^{\mathrm{lat}}=J_{T^{\mathrm{lat}}_{S,\mathbb A_{E,f}}}`$, using $`\bar\pi\,\bar\pi^{*}=N`$. It is the inverse of conjugation by $`B^{\mathrm{lat}}`$, which sends $`g'\mapsto B^{\mathrm{lat}}g'(B^{\mathrm{lat}})^{-1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L210-L211)

```lean
/-- The homomorphism from the adelic unitary group to the finite adelic unitary group in the
lattice basis: take the finite part, then change basis. -/
def adelicToFin : S.G (𝔸 E) →* S.GFin :=
  .comp S.toLatBasis (U.map (.snd ..) (h := map_splitGram_ratMiddle ..))
```
