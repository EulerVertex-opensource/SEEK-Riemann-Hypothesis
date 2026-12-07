---
type: definition
title: "The rational unipotent subgroup at a double-coset class"
status: draft
depends_on: [grh_filling_g_2, grh_filling_h, grh_rat_to_fin, grh_filling_2, grh_filling_classes, grh_filling_g_fin, grh_incl_h_fin, grh_lat_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classUnip"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "240-241"
  statement_hash: "394bc555ac4a"
  proof_hash: "e724f042a5ab"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape, $`S`$ a [filling datum](grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$, and $`c\in\mathcal C_S`$. Here $`\mathcal C_S`$ is the [double-coset set](grh_filling_classes.md) $`\Gamma_f\backslash U(X_0)(\mathbb A_{E,f})/K_c`$ for the standard identity form on $`X_0`$, where $`\Gamma_f`$ is the finite adelic image of the rational unitary group and $`K_c`$ is the column level of $`S`$.

Write $`G_S(E)`$ for the [rational unitary group](grh_filling_g_2.md) of the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$, where $`N`$ is the prime of $`S`$. Let $`\mathsf U(E)\le G_S(E)`$ consist of the block upper triangular matrices with identity diagonal blocks, ordered by the levels $`i`$ on the first hyperbolic indices, $`\varrho`$ on the middle indices, and $`2\varrho-i`$ on the last hyperbolic indices, with $`0\le i<\varrho`$. Let $`B^{\mathrm{lat}}`$ be the [lattice basis matrix](grh_lat_basis.md) of $`S`$ over $`\mathbb A_{E,f}`$: the identity matrix in the standard basis except that the column for the distinguished middle basis vector $`x_{k_0}`$ is replaced by $`(\bar\pi^\star)^{-1}x_{k_0}+N^{-1}z`$, where $`\bar\pi\in\mathbb A_{E,f}^\times`$ is the finite idele of $`S`$ satisfying $`\bar\pi\bar\pi^\star=N`$ and $`\star`$ denotes CM conjugation on $`\mathbb A_{E,f}`$. Let $`u\mapsto u_f`$ be the [homomorphism](grh_rat_to_fin.md) $`G_S(E)\to G^{\mathrm{lat}}_f`$ taking the finite adelic image of $`u`$ and conjugating by $`B^{\mathrm{lat}}`$, where $`G^{\mathrm{lat}}_f`$ is the [finite adelic unitary group in lattice coordinates](grh_filling_g_fin.md). Using the same lattice basis $`B^{\mathrm{lat}}`$, let $`h_c=\mathrm{incl}_{H,f}(r_c)\in G^{\mathrm{lat}}_f`$ be the [image in that basis](grh_filling_h.md) of the chosen representative $`r_c`$ of $`c`$ under the [finite adelic inclusion](grh_incl_h_fin.md). Write $`K(g)`$ for the principal congruence subgroup of $`G^{\mathrm{lat}}_f`$, obtained by including the kernel of reduction on the lattice stabilizer. This reduction is entrywise modulo every chosen place above either of the two level primes.

We write $`\mathsf U_c(g)`$ for the subgroup of $`G_S(E)`$ with carrier

```math
\{u\in \mathsf U(E)\mid h_c^{-1}u_fh_c\in K(g)\}.
```

Its identity, multiplication, and inversion are inherited from $`G_S(E)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L240-L241)

```lean
/-- The group 𝖴_c(g) of rational points u of the unipotent group 𝖴 with h_c⁻¹ u h_c ∈ K(g). -/
def classUnip : Subgroup (S.G E) :=
  besselU ⊓ (S.principalLevel.comap (MulAut.conj (S.h c)⁻¹)).comap S.ratToFin
```
